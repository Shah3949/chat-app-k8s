# 💬 Real-Time Chat Application — Kubernetes Deployment

A full-stack real-time chat application enabling user creation and online user messaging, containerized and deployed on Kubernetes using production-grade DevOps practices.

> **Note:** This repository contains the application source code along with a complete Kubernetes deployment setup added as a DevOps layer. The `k8s/` directory contains all manifests required to deploy the application on any Kubernetes cluster.

---

## 🏗️ Architecture

```
                          ┌─────────────────────────────────────────┐
                          │           Kubernetes Cluster             │
                          │            Namespace: chat-app           │
                          │                                          │
  Browser ──────────────► │  ┌─────────────┐                        │
       :80                │  │   Ingress   │  (Nginx Ingress)        │
                          │  └──────┬──────┘                        │
                          │         │                                │
                          │    ┌────┴─────┐                         │
                          │    │          │                          │
                          │    ▼          ▼                          │
                          │ ┌──────┐  ┌─────────┐                   │
                          │ │React │  │ Node.js │                   │
                          │ │Front │  │ Backend │                   │
                          │ │ :80  │  │  :5001  │                   │
                          │ └──────┘  └────┬────┘                   │
                          │               │                          │
                          │               ▼                          │
                          │         ┌──────────┐                    │
                          │         │ MongoDB  │                    │
                          │         │  :27017  │                    │
                          │         └────┬─────┘                    │
                          │              │                           │
                          │         ┌────┴─────┐                    │
                          │         │  PVC 5Gi │  (Persistent Data) │
                          │         └──────────┘                    │
                          └─────────────────────────────────────────┘
```

**Traffic flow:**

```
User Browser
  → Nginx Ingress Controller (:80)
    → /* → frontend-service (:80) → React Pod
    → /api/* → backend service (:5001) → Node.js Pod
                                           → mongodb service (:27017) → MongoDB Pod
                                                                          → PVC (5Gi persistent storage)
```

---

## 🛠️ Tech Stack

| Layer            | Technology               |
| ---------------- | ------------------------ |
| Frontend         | React                    |
| Backend          | Node.js / Express        |
| Database         | MongoDB                  |
| Containerization | Docker                   |
| Orchestration    | Kubernetes               |
| Ingress          | Nginx Ingress Controller |
| Package Manager  | Helm                     |

---

## 📦 Docker Images

| Service  | Image                               |
| -------- | ----------------------------------- |
| Frontend | `shah73949/chatapp-frontend:latest` |
| Backend  | `shah73949/chatapp-backend:latest`  |
| Database | `mongo:latest` (official)           |

---

## ☸️ Kubernetes Components

| Component             | Kind                  | Purpose                                              |
| --------------------- | --------------------- | ---------------------------------------------------- |
| `chat-app`            | Namespace             | Isolates all resources from other workloads          |
| `frontend-deployment` | Deployment            | Manages React frontend pods                          |
| `backend-deployment`  | Deployment            | Manages Node.js backend pods                         |
| `mongodb-deployment`  | Deployment            | Manages MongoDB database pod                         |
| `frontend-service`    | Service (ClusterIP)   | Internal network access to frontend on port 80       |
| `backend`             | Service (ClusterIP)   | Internal network access to backend on port 5001      |
| `mongodb`             | Service (ClusterIP)   | Internal network access to MongoDB on port 27017     |
| `mongodb-pvc`         | PersistentVolumeClaim | 5Gi persistent storage for MongoDB data              |
| `mysecret`            | Secret (Opaque)       | Stores MongoDB credentials securely                  |
| `app-ingress`         | Ingress               | Routes external HTTP traffic to frontend and backend |

---

## 📁 Repository Structure

```
├── frontend/                  # React application source
├── backend/                   # Node.js application source
├── k8s/                       # Kubernetes manifests
│   ├── namespace.yaml         # Namespace definition
│   ├── mongodb/
│   │   ├── secret.yaml        # MongoDB credentials (Secret)
│   │   ├── pvc.yaml           # 5Gi persistent volume claim
│   │   ├── deployment.yaml    # MongoDB deployment
│   │   └── service.yaml       # ClusterIP service (:27017)
│   ├── backend/
│   │   ├── deployment.yaml    # Node.js deployment
│   │   └── service.yaml       # ClusterIP service (:5001)
│   ├── frontend/
│   │   ├── deployment.yaml    # React deployment
│   │   └── service.yaml       # ClusterIP service (:80)
│   └── ingress.yaml           # Nginx ingress routing rules
└── README.md
```

---

## 🚀 Deployment Guide

### Prerequisites

- Kubernetes cluster (Docker Desktop with K8s enabled, or any cloud cluster)
- `kubectl` configured and connected to your cluster
- `helm` installed
- Docker Hub access (images are public)

### Step 1 — Install Nginx Ingress Controller

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace
```

Verify it's running:

```bash
kubectl get pods -n ingress-nginx
```

### Step 2 — Deploy the application

```bash
# Apply all manifests in order
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/mongodb/
kubectl apply -f k8s/backend/
kubectl apply -f k8s/frontend/
kubectl apply -f k8s/ingress.yaml
```

### Step 3 — Verify all pods are running

```bash
kubectl get pods -n chat-app
```

Expected output:

```
NAME                                    READY   STATUS    RESTARTS   AGE
backend-deployment-xxx                  1/1     Running   0          2m
frontend-deployment-xxx                 1/1     Running   0          2m
mongodb-deployment-xxx                  1/1     Running   0          2m
```

### Step 4 — Access the application

**Option A — Via Ingress (port 80)**

```bash
# If using Docker Desktop
http://localhost
```

**Option B — Via port-forward**

```bash
kubectl port-forward service/ingress-nginx-controller -n ingress-nginx 8080:80
# Then open http://localhost:8080
```

---

## 🔍 Useful kubectl Commands

```bash
# Check all resources in the namespace
kubectl get all -n chat-app

# View logs for a specific service
kubectl logs deployment/backend-deployment -n chat-app
kubectl logs deployment/frontend-deployment -n chat-app
kubectl logs deployment/mongodb-deployment -n chat-app

# Describe a pod for detailed info and events
kubectl describe pod <pod-name> -n chat-app

# Check persistent volume claim
kubectl get pvc -n chat-app

# Check ingress routing
kubectl get ingress -n chat-app

# Shell into a pod for debugging
kubectl exec -it deployment/backend-deployment -n chat-app -- sh
```

---

## 🔐 Secrets & Configuration

MongoDB credentials are stored as a Kubernetes Secret (base64 encoded) and injected into the backend pod as environment variables at runtime. No credentials are hardcoded in the application image or source code.

```bash
# View secret (keys only, values are encrypted)
kubectl describe secret mysecret -n chat-app
```

---

## 💾 Data Persistence

MongoDB data is persisted using a **PersistentVolumeClaim (PVC)** of 5Gi. This ensures chat data and user records survive pod restarts and redeployments.

```bash
# Verify PVC is bound
kubectl get pvc -n chat-app

# Expected: STATUS = Bound
```

---

## 🩺 Health & Reliability

All pods are configured with:

- **Liveness probes** — Kubernetes restarts the container if it becomes unresponsive
- **Readiness probes** — Kubernetes only routes traffic to pods that are fully ready
- **Resource requests & limits** — Prevents any single pod from consuming excessive cluster resources

---

## 📈 Key DevOps Concepts Demonstrated

| Concept               | Implementation                                                   |
| --------------------- | ---------------------------------------------------------------- |
| Namespace isolation   | All resources scoped to `chat-app` namespace                     |
| Secret management     | MongoDB password stored as K8s Secret, never in source code      |
| Persistent storage    | PVC backed by dynamic provisioning for MongoDB                   |
| Internal DNS          | Services communicate via `mongodb.chat-app.svc.cluster.local`    |
| Ingress routing       | Path-based routing via Nginx Ingress Controller                  |
| Rolling updates       | Deployments use RollingUpdate strategy for zero-downtime deploys |
| Pod health management | Liveness and readiness probes on all deployments                 |
| Resource governance   | CPU and memory limits enforced on all containers                 |

---

## 👤 Author

**Shahzeb Salahuddin**

- GitHub: [github.com/Shah3949](https://github.com/Shah3949)
- LinkedIn: [linkedin.com/in/shahzebsalahuddin](https://linkedin.com/in/shahzebsalahuddin)
- Portfolio: [shah349.github.io/portfolio](https://shah349.github.io/portfolio)
