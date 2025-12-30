# Chapter 11: Introduction to Kubernetes

## Prerequisites

Before diving into Kubernetes, you should have:

**Required Knowledge:**
- Strong understanding of Docker containers (Chapters 1-5)
- Experience with Docker Compose for multi-container applications (Chapter 8)
- Familiarity with networking concepts (Chapter 6)
- Understanding of container orchestration needs

**Tools You'll Need:**
- Docker Desktop (includes Kubernetes) or Minikube
- kubectl command-line tool
- A text editor for YAML files
- Basic understanding of YAML syntax

**Recommended Experience:**
- Deployed applications using Docker Compose
- Managed multiple containers simultaneously
- Encountered scaling or availability challenges
- Understanding of production deployment requirements

This chapter introduces Kubernetes as the natural evolution from Docker and Docker Compose, preparing you for production-grade container orchestration.

---

## Introduction

You've mastered Docker. You can containerize applications, manage networks, persist data with volumes, and orchestrate multi-container applications with Docker Compose. Your development workflow is smooth, and everything works perfectly on your local machine. But then comes the inevitable question: **How do we run this in production?**

### The Production Challenge

Imagine deploying your containerized application to production. Everything is running smoothly when suddenly:

- **Scenario 1**: A container crashes at 3 AM. Your application goes down until someone manually restarts it.
- **Scenario 2**: Black Friday hits. Traffic increases 100x. Your single container can't handle the load, and customers face timeouts.
- **Scenario 3**: You need to update your application. Taking it down for deployment means downtime and lost revenue.
- **Scenario 4**: Your application runs on multiple servers across different data centers. Managing containers manually on each server becomes a nightmare.

This is where **Kubernetes** enters the picture.

### What Kubernetes Solves

Kubernetes (often abbreviated as K8s) is a container orchestration platform that manages Docker containers at scale. While Docker handles individual containers and Docker Compose manages containers on a single machine, Kubernetes manages containers across multiple machines with features like:

- **Auto-healing**: Automatically restarts crashed containers
- **Auto-scaling**: Adds or removes containers based on demand
- **Load balancing**: Distributes traffic across multiple container instances
- **Rolling updates**: Updates applications with zero downtime
- **Self-healing infrastructure**: Replaces failed containers automatically
- **Service discovery**: Containers can find and communicate with each other
- **Storage orchestration**: Automatically mounts storage systems

### The "It Works on My Machine" Problem - Solved

Remember the classic developer excuse: "It works on my machine!" Docker solved this by packaging applications with their dependencies. Kubernetes takes it further: "It works on my machine, **and it will work on any machine, at any scale, with high availability.**"

### When Do You Need Kubernetes?

**You Need Kubernetes When:**
- Running production workloads that require high availability
- Applications need to scale automatically based on traffic
- Managing multiple services that need to communicate
- Deploying across multiple data centers or cloud regions
- Zero-downtime deployments are critical
- Running microservices architectures

**You Don't Need Kubernetes When:**
- Running simple applications with low traffic
- Deploying to a single server
- Just getting started with containers
- Docker Compose meets all your needs
- Your team lacks container orchestration experience

---

## Concept Overview

### From Docker to Kubernetes: The Evolution

Let's understand how we got here:

**Stage 1: Docker (Individual Container Management)**
```bash
docker run -d -p 80:80 my-app
```
- Manages single containers
- Manual container lifecycle management
- No automatic recovery from failures
- Suitable for development

**Stage 2: Docker Compose (Single-Host Multi-Container)**
```yaml
services:
  app:
    image: my-app
  database:
    image: mysql
```
- Manages multiple containers on one machine
- Automatic container dependencies
- Easy local development
- Limited to single host

**Stage 3: Kubernetes (Multi-Host Container Orchestration)**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
```
- Manages containers across multiple machines
- Automatic scaling and healing
- Production-ready features
- Complex but powerful

### The Kubernetes Architecture

Kubernetes follows a master-worker architecture:

```
┌─────────────────────────────────────────────────────┐
│                 Kubernetes Cluster                   │
│                                                       │
│  ┌───────────────────────────────────────────────┐  │
│  │           Control Plane (Master)              │  │
│  │                                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐   │  │
│  │  │   API    │  │Scheduler │  │Controller│   │  │
│  │  │  Server  │  │          │  │ Manager  │   │  │
│  │  └──────────┘  └──────────┘  └──────────┘   │  │
│  │                                               │  │
│  │  ┌──────────────────────────────────┐        │  │
│  │  │       etcd (Cluster State)       │        │  │
│  │  └──────────────────────────────────┘        │  │
│  └───────────────────────────────────────────────┘  │
│                         │                            │
│        ┌────────────────┼────────────────┐          │
│        │                │                │          │
│  ┌─────▼─────┐   ┌─────▼─────┐   ┌─────▼─────┐   │
│  │  Worker   │   │  Worker   │   │  Worker   │   │
│  │  Node 1   │   │  Node 2   │   │  Node 3   │   │
│  │           │   │           │   │           │   │
│  │  ┌─────┐  │   │  ┌─────┐  │   │  ┌─────┐  │   │
│  │  │ Pod │  │   │  │ Pod │  │   │  │ Pod │  │   │
│  │  │ ├─┤ │  │   │  │ ├─┤ │  │   │  │ ├─┤ │  │   │
│  │  │ │C│ │  │   │  │ │C│ │  │   │  │ │C│ │  │   │
│  │  └─────┘  │   │  └─────┘  │   │  └─────┘  │   │
│  └───────────┘   └───────────┘   └───────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
C = Container
```

**Control Plane Components:**
- **API Server**: Gateway for all Kubernetes operations
- **Scheduler**: Decides which node runs which pod
- **Controller Manager**: Maintains desired state
- **etcd**: Distributed database storing cluster state

**Worker Node Components:**
- **Kubelet**: Agent running on each node
- **Container Runtime**: Docker or containerd
- **Kube-proxy**: Network proxy for services

### Core Kubernetes Concepts

**1. Pod**
- Smallest deployable unit in Kubernetes
- Contains one or more containers
- Shares network and storage
- Think: "A pod is a wrapper around your Docker container(s)"

**2. Deployment**
- Manages multiple pod replicas
- Ensures desired number of pods are running
- Handles updates and rollbacks
- Think: "Blueprint for your application"

**3. Service**
- Provides stable network endpoint
- Load balances traffic across pods
- Enables service discovery
- Think: "Load balancer for your pods"

**4. Namespace**
- Virtual cluster within a cluster
- Isolates resources
- Useful for multi-tenancy
- Think: "Folders for organizing resources"

---

## Core Theory

### How Kubernetes Works: The Control Loop

Kubernetes operates on a simple but powerful principle: **reconciliation loop**.

```
┌──────────────────────────────────────────────────┐
│                                                   │
│  You Declare:        "I want 3 replicas"         │
│       │                                           │
│       ▼                                           │
│  Kubernetes Observes: "Only 2 are running"       │
│       │                                           │
│       ▼                                           │
│  Kubernetes Acts:    "Creating 1 more replica"   │
│       │                                           │
│       ▼                                           │
│  Repeat Forever                                   │
│                                                   │
└──────────────────────────────────────────────────┘
```

**Declarative vs Imperative:**

**Imperative (Docker):**
```bash
docker run nginx
docker run nginx
docker run nginx
```
You tell Docker exactly what to do.

**Declarative (Kubernetes):**
```yaml
replicas: 3
image: nginx
```
You declare what you want; Kubernetes figures out how to achieve it.

### Pod Lifecycle

```
┌──────────┐
│ Pending  │  ← Pod created, waiting for scheduling
└────┬─────┘
     │
     ▼
┌──────────┐
│ Running  │  ← Containers are running
└────┬─────┘
     │
     ├──→ ┌──────────┐
     │    │Succeeded │  ← All containers terminated successfully
     │    └──────────┘
     │
     └──→ ┌──────────┐
          │  Failed  │  ← At least one container failed
          └──────────┘
```

**Pod States:**
- **Pending**: Pod accepted but not yet scheduled
- **Running**: Pod bound to node, containers created
- **Succeeded**: All containers terminated successfully
- **Failed**: At least one container terminated with error
- **Unknown**: State cannot be determined

### Deployments and ReplicaSets

**Deployment** → **ReplicaSet** → **Pods**

```yaml
Deployment (my-app)
  └── ReplicaSet (my-app-6d89c4b5f7)
       ├── Pod (my-app-6d89c4b5f7-abc12)
       ├── Pod (my-app-6d89c4b5f7-def34)
       └── Pod (my-app-6d89c4b5f7-ghi56)
```

**Deployment**: High-level resource that manages ReplicaSets
**ReplicaSet**: Ensures specified number of pod replicas are running
**Pod**: Actual container instances

When you update a Deployment, Kubernetes:
1. Creates a new ReplicaSet with new configuration
2. Gradually scales up new ReplicaSet
3. Gradually scales down old ReplicaSet
4. Achieves zero-downtime deployment

### Services and Load Balancing

Pods are ephemeral—they can be created and destroyed. Services provide stable endpoints:

```
Client Request
     │
     ▼
┌─────────────┐
│   Service   │  (Stable IP: 10.96.0.1)
│ (my-app-svc)│
└──────┬──────┘
       │
       │ Load Balances To:
       ├──→ Pod 1 (IP: 10.244.1.5)
       ├──→ Pod 2 (IP: 10.244.2.8)
       └──→ Pod 3 (IP: 10.244.3.2)
```

**Service Types:**
- **ClusterIP**: Internal access only (default)
- **NodePort**: Exposes on each node's IP at a static port
- **LoadBalancer**: Exposes using cloud provider's load balancer
- **ExternalName**: Maps service to DNS name

### Auto-Scaling Mechanisms

**1. Horizontal Pod Autoscaler (HPA)**
```
Traffic Low  → 2 Pods
Traffic High → 10 Pods
Traffic Low  → 2 Pods
```

Scales number of pod replicas based on:
- CPU utilization
- Memory utilization
- Custom metrics (requests per second, queue length, etc.)

**2. Vertical Pod Autoscaler (VPA)**
Adjusts CPU and memory requests/limits for pods.

**3. Cluster Autoscaler**
Adds or removes worker nodes based on pod scheduling needs.

### Self-Healing in Action

**Scenario: Container Crashes**
```
1. Container crashes in Pod
2. Kubelet detects failure
3. Kubelet restarts container
4. If restart fails repeatedly → Pod marked as Failed
5. Deployment controller detects missing Pod
6. Creates new Pod to maintain replica count
```

**Scenario: Node Failure**
```
1. Node becomes unreachable
2. Control plane marks Node as NotReady
3. After timeout, Pods on failed Node are evicted
4. Deployment controller schedules Pods on healthy Nodes
5. Application continues running
```

### Kubernetes vs Docker Compose

| Feature | Docker Compose | Kubernetes |
|---------|---------------|------------|
| **Scope** | Single host | Multi-host cluster |
| **Scaling** | Manual | Automatic |
| **Healing** | None | Automatic |
| **Load Balancing** | Basic | Advanced |
| **Rolling Updates** | Manual | Built-in |
| **Production Ready** | No | Yes |
| **Complexity** | Simple | Complex |
| **Learning Curve** | Easy | Steep |

---

## Step-by-Step Walkthrough

### Setting Up Kubernetes Locally

**Option 1: Docker Desktop (Easiest)**
```bash
# Enable Kubernetes in Docker Desktop
# Settings → Kubernetes → Enable Kubernetes

# Verify installation
kubectl version
kubectl cluster-info
```

**Option 2: Minikube**
```bash
# Install Minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start cluster
minikube start

# Verify
kubectl get nodes
```

### Your First Kubernetes Deployment

**Step 1: Create a Simple Nginx Deployment**

Create `nginx-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

**Step 2: Apply the Deployment**
```bash
kubectl apply -f nginx-deployment.yaml
# Output: deployment.apps/nginx-deployment created

# Verify deployment
kubectl get deployments
# NAME               READY   UP-TO-DATE   AVAILABLE   AGE
# nginx-deployment   3/3     3            3           10s

# Check pods
kubectl get pods
# NAME                               READY   STATUS    RESTARTS   AGE
# nginx-deployment-6d89c4b5f7-abc12  1/1     Running   0          15s
# nginx-deployment-6d89c4b5f7-def34  1/1     Running   0          15s
# nginx-deployment-6d89c4b5f7-ghi56  1/1     Running   0          15s
```

**Step 3: Expose with a Service**

Create `nginx-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```

Apply the service:
```bash
kubectl apply -f nginx-service.yaml

# Check service
kubectl get services
# NAME            TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
# nginx-service   LoadBalancer   10.96.123.45    localhost     80:31234/TCP   5s
```

**Step 4: Access Your Application**
```bash
# If using Docker Desktop
curl http://localhost

# If using Minikube
minikube service nginx-service --url
# Then curl the returned URL
```

### Scaling Your Application

**Scale Up:**
```bash
kubectl scale deployment nginx-deployment --replicas=5

kubectl get pods
# Now shows 5 pods running
```

**Scale Down:**
```bash
kubectl scale deployment nginx-deployment --replicas=2

kubectl get pods
# Shows 2 pods running, 3 terminated
```

**Auto-scaling:**
```bash
# Create HPA
kubectl autoscale deployment nginx-deployment --min=2 --max=10 --cpu-percent=80

# View HPA
kubectl get hpa
```

### Testing Self-Healing

**Experiment 1: Delete a Pod**
```bash
# List pods
kubectl get pods
# NAME                               READY   STATUS    RESTARTS   AGE
# nginx-deployment-6d89c4b5f7-abc12  1/1     Running   0          5m

# Delete one pod
kubectl delete pod nginx-deployment-6d89c4b5f7-abc12

# Immediately check again
kubectl get pods
# A new pod is already being created to replace it!
# nginx-deployment-6d89c4b5f7-xyz99  0/1     ContainerCreating   0          2s
```

**Experiment 2: Simulate Container Crash**
```bash
# Execute into a pod
kubectl exec -it nginx-deployment-6d89c4b5f7-abc12 -- /bin/bash

# Kill the nginx process
kill 1

# Exit and watch
kubectl get pods -w
# The container restarts automatically!
```

### Updating Your Application

**Rolling Update:**
```bash
# Update image to newer version
kubectl set image deployment/nginx-deployment nginx=nginx:1.21

# Watch rollout
kubectl rollout status deployment/nginx-deployment
# Waiting for deployment "nginx-deployment" rollout to finish...
# deployment "nginx-deployment" successfully rolled out

# View rollout history
kubectl rollout history deployment/nginx-deployment
```

**Rollback:**
```bash
# Rollback to previous version
kubectl rollout undo deployment/nginx-deployment

# Rollback to specific revision
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

### Viewing Logs

```bash
# Logs from a specific pod
kubectl logs nginx-deployment-6d89c4b5f7-abc12

# Follow logs in real-time
kubectl logs -f nginx-deployment-6d89c4b5f7-abc12

# Logs from all pods in deployment
kubectl logs -l app=nginx

# Previous container logs (if container restarted)
kubectl logs nginx-deployment-6d89c4b5f7-abc12 --previous
```

### Debugging Pods

```bash
# Describe pod (shows events, status, conditions)
kubectl describe pod nginx-deployment-6d89c4b5f7-abc12

# Execute command in pod
kubectl exec nginx-deployment-6d89c4b5f7-abc12 -- ls /usr/share/nginx/html

# Interactive shell
kubectl exec -it nginx-deployment-6d89c4b5f7-abc12 -- /bin/bash

# Port forwarding for local testing
kubectl port-forward nginx-deployment-6d89c4b5f7-abc12 8080:80
# Access via http://localhost:8080
```

---

## Practical Examples

### Example 1: Deploying a Python Flask Application

**app.py:**
```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello from Kubernetes!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**Dockerfile:**
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app.py .
CMD ["python", "app.py"]
```

**requirements.txt:**
```
flask==2.0.1
```

**Build and Push:**
```bash
docker build -t yourusername/flask-k8s:v1 .
docker push yourusername/flask-k8s:v1
```

**flask-deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: flask
  template:
    metadata:
      labels:
        app: flask
    spec:
      containers:
      - name: flask
        image: yourusername/flask-k8s:v1
        ports:
        - containerPort: 5000
        env:
        - name: FLASK_ENV
          value: "production"
---
apiVersion: v1
kind: Service
metadata:
  name: flask-service
spec:
  selector:
    app: flask
  ports:
  - port: 80
    targetPort: 5000
  type: LoadBalancer
```

**Deploy:**
```bash
kubectl apply -f flask-deployment.yaml
kubectl get services
# Access via LoadBalancer IP
```

### Example 2: Multi-Tier Application (Frontend + Backend + Database)

**backend-deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: yourusername/backend:v1
        ports:
        - containerPort: 8080
        env:
        - name: DB_HOST
          value: "mysql-service"
        - name: DB_PORT
          value: "3306"
---
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
  - port: 8080
    targetPort: 8080
  type: ClusterIP
```

**mysql-deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        ports:
        - containerPort: 3306
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: "root123"
        - name: MYSQL_DATABASE
          value: "appdb"
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-storage
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: mysql-service
spec:
  selector:
    app: mysql
  ports:
  - port: 3306
    targetPort: 3306
  type: ClusterIP
```

**frontend-deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: yourusername/frontend:v1
        ports:
        - containerPort: 3000
        env:
        - name: BACKEND_URL
          value: "http://backend-service:8080"
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 3000
  type: LoadBalancer
```

**Deploy All:**
```bash
kubectl apply -f mysql-deployment.yaml
kubectl apply -f backend-deployment.yaml
kubectl apply -f frontend-deployment.yaml

# Verify
kubectl get all
```

### Example 3: ConfigMaps and Secrets

**ConfigMap for Application Configuration:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_NAME: "My Kubernetes App"
  LOG_LEVEL: "info"
  API_URL: "https://api.example.com"
```

**Secret for Sensitive Data:**
```bash
# Create secret from literal
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=secretpass123

# Or from YAML (base64 encoded)
```

**app-with-config.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-config
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: yourusername/myapp:v1
        envFrom:
        - configMapRef:
            name: app-config
        env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: username
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
```

---

## Deep Dive

### Kubernetes Networking Model

Every pod gets its own IP address, and all pods can communicate with each other without NAT.

```
┌──────────────────────────────────────┐
│           Cluster Network             │
│                                       │
│  ┌────────┐         ┌────────┐       │
│  │ Pod A  │────────▶│ Pod B  │       │
│  │10.1.1.2│         │10.1.1.3│       │
│  └────────┘         └────────┘       │
│      │                                │
│      └────────▶┌──────────┐          │
│                │ Service  │          │
│                │10.96.0.1 │          │
│                └────┬─────┘          │
│                     │                │
│              Load Balances           │
│                     │                │
│        ┌────────────┼────────────┐   │
│        ▼            ▼            ▼   │
│    ┌────┐      ┌────┐      ┌────┐   │
│    │Pod1│      │Pod2│      │Pod3│   │
│    └────┘      └────┘      └────┘   │
└──────────────────────────────────────┘
```

**Network Policies:**
Control traffic flow between pods:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

### Persistent Volumes

Unlike Docker volumes, Kubernetes separates storage provisioning from usage:

**PersistentVolume (PV)**: Cluster-level storage resource
**PersistentVolumeClaim (PVC)**: Request for storage by pod

```yaml
# PersistentVolume
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/mysql
---
# PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
# Using in Pod
apiVersion: v1
kind: Pod
metadata:
  name: mysql-pod
spec:
  containers:
  - name: mysql
    image: mysql:8.0
    volumeMounts:
    - name: mysql-storage
      mountPath: /var/lib/mysql
  volumes:
  - name: mysql-storage
    persistentVolumeClaim:
      claimName: mysql-pvc
```

### Resource Management

**Requests vs Limits:**
- **Requests**: Guaranteed resources
- **Limits**: Maximum resources allowed

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

**Resource Units:**
- CPU: 1 = 1 CPU core, 100m = 0.1 core
- Memory: 256Mi = 256 mebibytes, 1Gi = 1 gibibyte

### Health Checks

**Liveness Probe**: Is container alive?
**Readiness Probe**: Is container ready to serve traffic?
**Startup Probe**: Has container started successfully?

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: health-check-pod
spec:
  containers:
  - name: app
    image: myapp:v1
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
    startupProbe:
      httpGet:
        path: /startup
        port: 8080
      failureThreshold: 30
      periodSeconds: 10
```

### Namespaces for Isolation

```bash
# Create namespace
kubectl create namespace development
kubectl create namespace production

# Deploy to specific namespace
kubectl apply -f app.yaml -n development

# Set default namespace
kubectl config set-context --current --namespace=development

# List resources in namespace
kubectl get pods -n production

# List all namespaces
kubectl get namespaces
```

### Labels and Selectors

Labels enable grouping and selecting resources:

```yaml
metadata:
  labels:
    app: backend
    environment: production
    version: v1.2.0
    team: platform
```

**Select by labels:**
```bash
# Get pods with specific label
kubectl get pods -l app=backend

# Multiple conditions
kubectl get pods -l 'app=backend,environment=production'

# Not equal
kubectl get pods -l 'environment!=development'

# Set-based
kubectl get pods -l 'environment in (staging, production)'
```

---

## Trade-offs & Pitfalls

### Common Mistakes

**1. Not Setting Resource Limits**
```yaml
# Bad: No limits
containers:
- name: app
  image: myapp

# Good: With limits
containers:
- name: app
  image: myapp
  resources:
    requests:
      memory: "128Mi"
      cpu: "100m"
    limits:
      memory: "256Mi"
      cpu: "200m"
```

**Impact**: Without limits, a single pod can consume all node resources, affecting other pods.

**2. Using `latest` Tag**
```yaml
# Bad
image: nginx:latest

# Good
image: nginx:1.21.3
```

**Impact**: `latest` changes over time, causing unpredictable behavior and failed rollbacks.

**3. Running as Root**
```yaml
# Bad: Default (often root)
containers:
- name: app
  image: myapp

# Good: Non-root user
containers:
- name: app
  image: myapp
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
```

**Impact**: Security risk if container is compromised.

**4. No Health Checks**
```yaml
# Bad: No probes
containers:
- name: app
  image: myapp

# Good: With probes
containers:
- name: app
  image: myapp
  livenessProbe:
    httpGet:
      path: /health
      port: 8080
  readinessProbe:
    httpGet:
      path: /ready
      port: 8080
```

**Impact**: Kubernetes can't detect unhealthy containers, leading to traffic being sent to broken pods.

**5. Ignoring Pod Disruption Budgets**
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: myapp
```

**Impact**: Without PDBs, cluster maintenance can take down all replicas simultaneously.

### Performance Considerations

**Over-provisioning:**
- Setting limits too high wastes cluster resources
- Costs increase in cloud environments
- Reduces node utilization

**Under-provisioning:**
- Pods get evicted due to OOMKilled errors
- CPU throttling degrades performance
- Applications become unstable

**Best Practice:**
Start with reasonable estimates, monitor actual usage, and adjust based on metrics.

### Complexity Cost

Kubernetes adds significant complexity:
- Steeper learning curve than Docker
- More components to monitor and maintain
- YAML management can become overwhelming
- Debugging is more difficult

**When complexity isn't worth it:**
- Simple applications with low traffic
- Single-server deployments
- Teams without Kubernetes expertise
- Prototypes and proof-of-concepts

---

## Mental Models & Analogies

### Kubernetes as an Orchestra Conductor

Think of Kubernetes as an orchestra conductor:

- **Musicians (Containers)**: Play instruments (run code)
- **Music Stands (Pods)**: Hold sheet music for musicians
- **Sections (Deployments)**: Groups of similar instruments (string section, brass section)
- **Conductor (Control Plane)**: Ensures everyone plays in harmony
- **Concert Hall (Cluster)**: The venue where everything happens

When a musician is sick (container crashes), the conductor quickly finds a replacement. When the audience is large (high traffic), more musicians join. When playing a different piece (updating version), musicians smoothly transition.

### Desired State vs Actual State

Imagine a thermostat:

```
You Set: 72°F (Desired State)
Current: 68°F (Actual State)
Action: Turn on heater
Result: Temperature rises to 72°F
```

Kubernetes works the same way:

```
You Declare: 3 replicas (Desired State)
Observed: 1 replica running (Actual State)
Action: Create 2 more pods
Result: 3 replicas running
```

The system continuously monitors and adjusts to match your desired state.

### Services as Load Balancers at a Restaurant

A Service is like a restaurant host:

- **Customers (Requests)** arrive at the entrance
- **Host (Service)** has a consistent location (stable IP)
- **Tables (Pods)** may change (pods come and go)
- **Host** always knows which tables are available and seats customers accordingly
- Even if specific tables change, customers always find the host at the same location

### Namespaces as Apartment Buildings

Think of a Kubernetes cluster as an apartment building:

- **Building (Cluster)**: The entire structure
- **Floors (Namespaces)**: Separate levels (dev, staging, prod)
- **Apartments (Pods)**: Individual units where tenants (containers) live
- **Mailboxes (Services)**: Each apartment has an address for deliveries

Resources on different floors are isolated but share the same infrastructure (plumbing, electricity = cluster resources).

---

## Troubleshooting Guide

### Pod Won't Start

**Symptoms:**
```bash
kubectl get pods
# NAME      READY   STATUS             RESTARTS   AGE
# my-pod    0/1     ImagePullBackOff   0          2m
```

**Common Causes & Solutions:**

**1. Image Not Found**
```bash
# Check events
kubectl describe pod my-pod
# Events:
#   Failed to pull image "myapp:v999": not found

# Solution: Verify image exists
docker pull myapp:v999  # Test locally
# Fix image name/tag in deployment
```

**2. Image Pull Authentication**
```bash
# Create secret for private registry
kubectl create secret docker-registry regcred \
  --docker-server=myregistry.com \
  --docker-username=myuser \
  --docker-password=mypass

# Use in deployment
spec:
  imagePullSecrets:
  - name: regcred
```

**3. Insufficient Resources**
```bash
kubectl describe pod my-pod
# Events:
#   0/3 nodes are available: insufficient memory

# Solution: Reduce resource requests or add nodes
```

### Pod Keeps Crashing

**Symptoms:**
```bash
kubectl get pods
# NAME      READY   STATUS             RESTARTS   AGE
# my-pod    0/1     CrashLoopBackOff   5          5m
```

**Debugging Steps:**

**1. Check Logs**
```bash
# Current logs
kubectl logs my-pod

# Previous container logs
kubectl logs my-pod --previous

# Common errors:
# - Port already in use
# - Missing environment variables
# - Database connection failed
```

**2. Check Container Command**
```bash
kubectl describe pod my-pod
# Check if CMD/ENTRYPOINT is correct
# Ensure application doesn't exit immediately
```

**3. Execute Into Container**
```bash
# If container stays up long enough
kubectl exec -it my-pod -- /bin/sh
# Check file permissions, environment, etc.
```

### Service Not Accessible

**Symptoms:**
```bash
# Service exists but can't access application
kubectl get svc
# NAME         TYPE           EXTERNAL-IP   PORT(S)
# my-service   LoadBalancer   <pending>     80:31234/TCP
```

**Debugging:**

**1. Check Endpoints**
```bash
kubectl get endpoints my-service
# NAME         ENDPOINTS
# my-service   10.1.1.2:80,10.1.1.3:80  # Should list pod IPs

# If empty, selector doesn't match pods
kubectl get pods --show-labels
# Verify service selector matches pod labels
```

**2. Check Pod Readiness**
```bash
kubectl get pods
# NAME      READY   STATUS    RESTARTS   AGE
# my-pod    0/1     Running   0          2m  # Not ready!

# Check readiness probe
kubectl describe pod my-pod
# Readiness probe failed: HTTP probe failed
```

**3. Test Service Internally**
```bash
# Create test pod
kubectl run test --image=busybox -it --rm -- sh

# Inside test pod
wget -O- http://my-service
# If this works, issue is with external access
# If fails, issue is with service/pod configuration
```

### Deployment Not Updating

**Symptoms:**
```bash
kubectl set image deployment/my-app app=myapp:v2
kubectl get pods
# Pods still running old version
```

**Solutions:**

**1. Check Rollout Status**
```bash
kubectl rollout status deployment/my-app
# Waiting for deployment "my-app" rollout to finish...

kubectl describe deployment my-app
# Check for errors in events
```

**2. Force Recreate**
```bash
# Delete old pods manually
kubectl delete pods -l app=my-app

# Or restart deployment
kubectl rollout restart deployment/my-app
```

**3. Check Image Pull**
```bash
kubectl describe pod my-app-xyz
# Verify new image is being pulled
# Check for ImagePullBackOff errors
```

### Node Issues

**Symptoms:**
```bash
kubectl get nodes
# NAME    STATUS     ROLES    AGE
# node1   NotReady   <none>   10d
```

**Debugging:**

```bash
# Describe node
kubectl describe node node1
# Check Conditions and Events sections

# Common issues:
# - Disk pressure
# - Memory pressure
# - Network unavailable
# - Kubelet not running

# SSH into node (if accessible)
systemctl status kubelet
journalctl -u kubelet -f
```

### Resource Quota Exceeded

**Symptoms:**
```bash
kubectl apply -f deployment.yaml
# Error: exceeded quota
```

**Check Quotas:**
```bash
kubectl get resourcequota
kubectl describe resourcequota my-quota

# See current usage
kubectl describe namespace my-namespace
```

---

## FAQs

**Q: Do I need to learn Kubernetes if I know Docker?**
A: For production deployments, yes. Docker is great for development, but Kubernetes is the industry standard for production container orchestration.

**Q: Can I use Docker Compose files with Kubernetes?**
A: Not directly, but tools like Kompose can convert Docker Compose files to Kubernetes manifests:
```bash
kompose convert -f docker-compose.yml
```

**Q: How much does Kubernetes cost?**
A: Kubernetes itself is free and open-source. Costs come from:
- Infrastructure (cloud instances, storage)
- Managed services (EKS, GKE, AKS) charge for control plane
- Additional tools and monitoring
- Engineering time for learning and maintenance

**Q: What's the difference between kubectl and Docker commands?**
```bash
# Docker
docker run nginx                    # Run container
docker ps                           # List containers
docker logs container-id            # View logs
docker exec -it container-id bash   # Execute command

# Kubernetes
kubectl run nginx --image=nginx     # Create pod
kubectl get pods                    # List pods
kubectl logs pod-name               # View logs
kubectl exec -it pod-name -- bash   # Execute command
```

**Q: Can I run Windows containers in Kubernetes?**
A: Yes, Kubernetes supports Windows containers (starting from v1.14), but you need Windows worker nodes.

**Q: How do I choose between ClusterIP, NodePort, and LoadBalancer?**
- **ClusterIP**: Internal communication only (default, most common)
- **NodePort**: Expose on each node's IP (testing, direct access)
- **LoadBalancer**: Production external access (requires cloud provider)

**Q: What happens if the control plane goes down?**
A: Existing workloads continue running, but you can't make changes or deploy new applications until it's restored. This is why control plane is usually highly available in production.

**Q: How many pods can run on a node?**
A: Default is 110 pods per node, but can be configured. Actual limit depends on:
- Node resources (CPU, memory)
- Network limits
- kubelet configuration

**Q: Should every microservice be a separate pod?**
A: Generally yes. Each microservice should have its own deployment with its own pods. This enables independent scaling and updates.

**Q: How is Kubernetes different from Docker Swarm?**
- Kubernetes: More features, larger ecosystem, steeper learning curve
- Docker Swarm: Simpler, easier to learn, fewer features
- Industry trend: Kubernetes has won the orchestration war

**Q: Can I run Kubernetes on a single server?**
A: Yes, using:
- Minikube (local development)
- Kind (Kubernetes in Docker)
- K3s (lightweight Kubernetes)
- Docker Desktop (includes Kubernetes)

Great for learning, but not for production.

---

## Key Takeaways

1. **Kubernetes is Container Orchestration**
   - Manages Docker containers at scale across multiple machines
   - Provides auto-scaling, self-healing, and zero-downtime deployments

2. **Declarative Configuration**
   - You declare desired state, Kubernetes maintains it
   - Continuous reconciliation loop ensures actual state matches desired state

3. **Core Concepts Hierarchy**
   ```
   Cluster → Nodes → Pods → Containers
   Deployment → ReplicaSet → Pods
   Service → Load Balances → Pods
   ```

4. **Kubernetes Solves Production Problems**
   - Auto-healing: Restarts crashed containers
   - Auto-scaling: Adjusts replicas based on load
   - Load balancing: Distributes traffic evenly
   - Rolling updates: Zero-downtime deployments
   - Service discovery: Containers find each other

5. **When to Use Kubernetes**
   - Production workloads requiring high availability
   - Applications needing automatic scaling
   - Microservices architectures
   - Multi-datacenter deployments

6. **When NOT to Use Kubernetes**
   - Simple applications with low traffic
   - Single-server deployments
   - Development environments (Docker Compose is simpler)
   - Teams without container orchestration experience

7. **Essential kubectl Commands**
   ```bash
   kubectl get pods              # List pods
   kubectl describe pod <name>   # Detailed info
   kubectl logs <pod>            # View logs
   kubectl exec -it <pod> bash   # Shell access
   kubectl apply -f <file>       # Deploy
   kubectl delete -f <file>      # Remove
   ```

8. **Resource Management is Critical**
   - Always set resource requests and limits
   - Monitor actual usage and adjust
   - Prevents pods from consuming all resources

9. **Health Checks are Essential**
   - Liveness probes: Detect and restart unhealthy containers
   - Readiness probes: Don't send traffic to unready pods
   - Startup probes: Give containers time to start

10. **Kubernetes Ecosystem is Vast**
    - Helm: Package manager for Kubernetes
    - Prometheus: Monitoring and alerting
    - Istio: Service mesh for microservices
    - ArgoCD: GitOps continuous delivery

---

## Practice Exercises

### Exercise 1: Deploy Your First Application

**Objective**: Deploy a simple web application with 3 replicas.

**Steps:**
1. Create a Deployment for nginx with 3 replicas
2. Create a Service to expose it
3. Scale to 5 replicas
4. Update to a newer nginx version
5. Rollback to previous version

**Solution Template:**
```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-first-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.20
        ports:
        - containerPort: 80
```

### Exercise 2: Configure Application with ConfigMap and Secret

**Objective**: Deploy an application that uses configuration from ConfigMap and credentials from Secret.

**Steps:**
1. Create a ConfigMap with application settings
2. Create a Secret with database credentials
3. Deploy an application that uses both
4. Verify environment variables are injected correctly

### Exercise 3: Implement Health Checks

**Objective**: Add liveness and readiness probes to an application.

**Requirements:**
- Liveness probe: Check /health endpoint every 10 seconds
- Readiness probe: Check /ready endpoint every 5 seconds
- Initial delay: 30 seconds for liveness, 10 seconds for readiness

### Exercise 4: Multi-Tier Application

**Objective**: Deploy a complete stack with frontend, backend, and database.

**Requirements:**
- Frontend: 3 replicas, exposed via LoadBalancer
- Backend: 2 replicas, internal ClusterIP service
- Database: 1 replica, persistent volume for data
- Frontend communicates with backend
- Backend communicates with database

### Exercise 5: Troubleshooting Challenge

**Scenario**: You've deployed an application, but it's not accessible.

**Given:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: frontend  # Bug!
    spec:
      containers:
      - name: app
        image: nginx:latest
---
apiVersion: v1
kind: Service
metadata:
  name: app-service
spec:
  selector:
    app: web  # Doesn't match!
  ports:
  - port: 80
    targetPort: 8080  # Wrong port!
```

**Tasks:**
1. Identify all issues
2. Fix the configuration
3. Deploy and verify it works

---

## Next Steps

**After mastering Kubernetes basics:**

1. **Helm Charts**: Learn to package applications
2. **Persistent Storage**: Deep dive into StatefulSets and volume management
3. **Security**: RBAC, Pod Security Policies, Network Policies
4. **Monitoring**: Prometheus, Grafana, logging solutions
5. **CI/CD**: Integrate Kubernetes with Jenkins, GitLab CI, or ArgoCD
6. **Service Mesh**: Istio or Linkerd for advanced networking
7. **Cloud Providers**: EKS (AWS), GKE (Google), AKS (Azure)

**Recommended Resources:**
- Official Kubernetes documentation
- Kubernetes patterns book
- CNCF training courses
- Hands-on labs (Katacoda, Play with Kubernetes)

**Certification Path:**
- Certified Kubernetes Application Developer (CKAD)
- Certified Kubernetes Administrator (CKA)
- Certified Kubernetes Security Specialist (CKS)

---

**Congratulations!** You've completed your introduction to Kubernetes. You now understand how Kubernetes orchestrates Docker containers at scale, providing the foundation for production-ready container deployments. In the next chapters, we'll apply these concepts in real-world projects!
