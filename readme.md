# Kubernetes (K8s) 101: The Pizza Franchise Tutorial 🍕

This guide uses a "Hello World" application to demonstrate core Kubernetes features: **Deployments**, **Services**, **Scaling**, and **Self-Healing**.

---

## 🧠 Concepts at a Glance

| Kubernetes Term | Pizza Analogy | What it actually is |
| :--- | :--- | :--- |
| **Container** | The Pizza Box | Your app packaged with all its dependencies. |
| **Pod** | The Delivery Driver | The smallest unit in K8s; runs your container. |
| **Node** | The Branch Office | The physical or virtual server where Pods live. |
| **Cluster** | The Whole Franchise | The entire set of Nodes working together. |
| **Deployment** | The Manager | Ensures the right number of Pods are running. |
| **Service** | The Dispatcher | A stable entry point (IP/DNS) to reach your Pods. |

---

## 🛠 Prerequisites
* **Docker** installed and running.
* **kind** (Kubernetes in Docker) installed.
* **kubectl** installed.

---

## 🚀 Getting Started

### 1. Create your cluster
```bash
kind create cluster --name k8s-learning
```

### 2. Create the Configuration File
Save the following as `hello-k8s.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello-app
  template:
    metadata:
      labels:
        app: hello-app
    spec:
      containers:
      - name: hello-container
        image: nginxdemos/hello
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: hello-service
spec:
  type: ClusterIP
  selector:
    app: hello-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

### 3. Deploy to Kubernetes
```bash
kubectl apply -f hello-k8s.yaml
```

---

## 🧪 Testing Key Features

### Feature A: Internal Load Balancing
Because `kubectl port-forward` sticks to one pod, use a temporary "tester" pod to see traffic moving between replicas:

```bash
kubectl run -it --rm tester --image=curlimages/curl --restart=Never -- /bin/sh -c "for i in 1 2 3 4 5; do curl -s http://hello-service | grep 'Server&nbsp;name'; done"
```

### Feature B: Scaling
Need more power? Scale to 5 replicas instantly:
```bash
kubectl scale deployment hello-deployment --replicas=5
kubectl get pods
```

### Feature C: Self-Healing
Kill a pod and watch Kubernetes revive it:
```bash
# Get your pod names
kubectl get pods

# Delete one
kubectl delete pod [INSERT-POD-NAME]

# See the replacement starting immediately
kubectl get pods
```

---

## 🧹 Cleanup
```bash
kubectl delete -f hello-k8s.yaml
kind delete cluster --name k8s-learning
```
