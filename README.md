````md
# 🚀 Kubernetes MERN Stack + Monitoring (Kind + Helm)

This project demonstrates how to deploy a **MERN stack application on Kubernetes using Kind cluster** with **Prometheus & Grafana monitoring using Helm**.

---

# 🏗️ Architecture Diagram

```mermaid
graph TD;

User[User Browser] --> FE[Frontend Service]
FE --> BE[Backend Service]
BE --> DB[(MongoDB)]

BE --> PROM[Prometheus]
PROM --> GRAF[Grafana Dashboard]

K8S[Kubernetes Kind Cluster] --> FE
K8S --> BE
K8S --> DB
K8S --> PROM
K8S --> GRAF
````

---

# ⚙️ Tech Stack

* Kubernetes (Kind)
* Docker
* MongoDB
* Express.js
* React.js
* Helm
* Prometheus
* Grafana

---

# 📦 1. Create Kubernetes Cluster

```bash
kind create cluster --name=my-cluster --config=config.yml
kubectl get nodes
```

---

# 📁 2. Create Namespace

```bash
kubectl apply -f namespaces.yml
kubectl get ns
```

---

# 🚀 3. Deploy MERN Stack

## MongoDB

```bash
kubectl apply -f mongodb-deployment.yml
```

## Backend

```bash
kubectl apply -f backend-deployment.yml
```

## Frontend

```bash
kubectl apply -f frontend-deployment.yml
```

## Check Pods

```bash
kubectl get pods -n mern
```

---

# 🌐 4. Expose Frontend

```bash
kubectl port-forward svc/frontend-service -n mern 3030:80 --address=0.0.0.0
```

Access:

```
http://<EC2-PUBLIC-IP>:3030
```

---

# 📊 5. Install Helm

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod +x get_helm.sh
./get_helm.sh
```

---

# 📈 6. Install Prometheus + Grafana

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

kubectl create namespace monitoring

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring
```

---

# 🔍 7. Check Monitoring Pods

```bash
kubectl get pods -n monitoring
```

---

# 📡 8. Access Prometheus

```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus \
  -n monitoring 9091:9090 --address=0.0.0.0
```

Access:

```
http://<EC2-PUBLIC-IP>:9091
```

---

# 📊 9. Access Grafana

```bash
kubectl port-forward svc/monitoring-grafana \
  -n monitoring 4000:80 --address=0.0.0.0
```

Access:

```
http://<EC2-PUBLIC-IP>:4000
```

## 🔐 Grafana Login

* Username: `admin`

Get password:

```bash
kubectl get secret monitoring-grafana -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

---

# 📉 10. Useful Prometheus Queries

## CPU Usage per Pod

```promql
sum(rate(container_cpu_usage_seconds_total{namespace="mern"}[5m])) by (pod) * 1000
```

## Memory Usage per Pod

```promql
sum(container_memory_usage_bytes{namespace="mern"}) by (pod)
```

## Network Usage per Pod

```promql
sum(rate(container_network_receive_bytes_total{namespace="mern"}[5m])) by (pod)
```

---

# 🧹 11. Cleanup

```bash
kind delete cluster --name=my-cluster
```

---

# 🎯 Learning Outcomes

* Kubernetes cluster setup using Kind
* Deploy MERN stack on Kubernetes
* Service exposure using port-forward
* Helm package manager usage
* Prometheus monitoring setup
* Grafana dashboards setup
* Real-world DevOps workflow

````
