# Deploying Prometheus, Grafana, and a Dummy App on Minikube


## Prerequisites

Make sure you have:
- Minikube installed and running
- kubectl configured to work with your Minikube cluster
- Docker (if using Docker driver for Minikube)

## Step 1: Start Minikube

```bash
minikube start
kubectl get nodes
```

## Step 2: Create Namespace

```bash
kubectl create namespace monitoring
```

## Step 3: Deploy the Dummy Application

First, let's create a simple application that exposes metrics:

### Create the dummy app deployment:

```yaml
# dummy-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dummy-app
  namespace: monitoring
  labels:
    app: dummy-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: dummy-app
  template:
    metadata:
      labels:
        app: dummy-app
    spec:
      containers:
      - name: dummy-app
        image: prom/node-exporter:latest
        ports:
        - containerPort: 9100
          name: metrics
---
apiVersion: v1
kind: Service
metadata:
  name: dummy-app-service
  namespace: monitoring
  labels:
    app: dummy-app
spec:
  selector:
    app: dummy-app
  ports:
  - port: 9100
    targetPort: 9100
    name: metrics
  type: ClusterIP
```

Deploy the dummy app:
```bash
kubectl apply -f dummy-app.yaml
```

## Step 4: Deploy Prometheus

### Create Prometheus ConfigMap:

```yaml
# prometheus-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
  namespace: monitoring
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
    scrape_configs:
    - job_name: 'prometheus'
      static_configs:
      - targets: ['localhost:9090']
    - job_name: 'dummy-app'
      static_configs:
      - targets: ['dummy-app-service:9100']
      scrape_interval: 5s
```

### Create Prometheus Deployment:

```yaml
# prometheus-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      containers:
      - name: prometheus
        image: prom/prometheus:latest
        ports:
        - containerPort: 9090
        volumeMounts:
        - name: prometheus-config
          mountPath: /etc/prometheus/
        args:
          - '--config.file=/etc/prometheus/prometheus.yml'
          - '--storage.tsdb.path=/prometheus/'
          - '--web.console.libraries=/etc/prometheus/console_libraries'
          - '--web.console.templates=/etc/prometheus/consoles'
          - '--web.enable-lifecycle'
      volumes:
      - name: prometheus-config
        configMap:
          name: prometheus-config
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus-service
  namespace: monitoring
spec:
  selector:
    app: prometheus
  ports:
  - port: 9090
    targetPort: 9090
  type: ClusterIP
```

Deploy Prometheus:
```bash
kubectl apply -f prometheus-config.yaml
kubectl apply -f prometheus-deployment.yaml
```

## Step 5: Deploy Grafana

### Create Grafana Deployment:

```yaml
# grafana-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
      - name: grafana
        image: grafana/grafana:latest
        ports:
        - containerPort: 3000
        env:
        - name: GF_SECURITY_ADMIN_PASSWORD
          value: "admin"
---
apiVersion: v1
kind: Service
metadata:
  name: grafana-service
  namespace: monitoring
spec:
  selector:
    app: grafana
  ports:
  - port: 3000
    targetPort: 3000
  type: ClusterIP
```

Deploy Grafana:
```bash
kubectl apply -f grafana-deployment.yaml
```

## Step 6: Verify Deployments

Check that all pods are running:
```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
```

You should see all three services (dummy-app, prometheus, and grafana) running.

## Step 7: Port Forwarding

Since you're using Minikube, you'll need to port-forward to access the services:

### Access Prometheus:
```bash
kubectl port-forward -n monitoring service/prometheus-service 9090:9090
```
Open browser to `http://localhost:9090`

### Access Grafana (in a new terminal):
```bash
kubectl port-forward -n monitoring service/grafana-service 3000:3000
```
Open browser to `http://localhost:3000`
- Username: `admin`
- Password: `admin`

### Access Dummy App Metrics (optional):
```bash
kubectl port-forward -n monitoring service/dummy-app-service 9100:9100
```
Open browser to `http://localhost:9100/metrics`

## Step 8: Configure Grafana

1. **Login to Grafana** using admin/admin
2. **Add Prometheus as Data Source:**
   - Go to Configuration → Data Sources
   - Click "Add data source"
   - Select "Prometheus"
   - URL: `http://prometheus-service:9090`
   - Click "Save & Test"

3. **Create a Dashboard:**
   - Click "+" → Dashboard
   - Add Panel
   - In the query field, try: `up` or `node_cpu_seconds_total`
   - Click "Apply"

## Step 9: Verify Everything Works

1. **Check Prometheus targets:**
   - Go to `http://localhost:9090/targets`
   - You should see both prometheus and dummy-app targets as "UP"

2. **Check Grafana:**
   - Create panels with queries like:
     - `up` - shows which targets are up
     - `node_memory_MemAvailable_bytes` - memory metrics
     - `rate(node_cpu_seconds_total[5m])` - CPU usage rate

## Troubleshooting Tips

- **Pods not starting:** Check logs with `kubectl logs -n monitoring <pod-name>`
- **Services not accessible:** Verify port-forward is running and check service endpoints with `kubectl get endpoints -n monitoring`
- **Prometheus not scraping:** Check the Prometheus UI targets page and verify service names match the configuration
- **Connection issues:** Ensure all services are in the same namespace and service names in configs match actual service names

## Cleanup

When you're done, you can clean up with:
```bash
kubectl delete namespace monitoring
```

