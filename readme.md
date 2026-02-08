========================================================================
FILE 1: TUTORIAL INSTRUCTIONS (README)
========================================================================

# Kubernetes (K8s) 101: The Pizza Franchise Tutorial 🍕

A hands-on introduction to Kubernetes core concepts using a simple "Hello World" application. This tutorial demonstrates Deployment, Services, Scaling, Load Balancing, and Self-Healing.

------------------------------------------------------------------------
1. THE CONCEPTS
------------------------------------------------------------------------
* Container  = The Pizza Box (The packaged app)
* Pod        = The Driver (Wraps the container, smallest unit)
* Node       = The Branch (Server running the pods)
* Cluster    = The Franchise (Group of nodes)
* Deployment = The Manager (Ensures X copies are always running)
* Service    = The Dispatcher (Stable network address)

------------------------------------------------------------------------
2. PREREQUISITES
------------------------------------------------------------------------
- Docker (Desktop or Engine)
- Kind (Kubernetes in Docker)
- kubectl (Command-line tool)

------------------------------------------------------------------------
3. START THE CLUSTER
------------------------------------------------------------------------
Run this command in your terminal:
kind create cluster --name k8s-learning

------------------------------------------------------------------------
4. CREATE THE DEPLOYMENT
------------------------------------------------------------------------
1. Create a file named "hello-k8s.yaml" (See FILE 2 below).
2. Run this command to apply it:
   kubectl apply -f hello-k8s.yaml

------------------------------------------------------------------------
5. VERIFY & TEST FEATURES
------------------------------------------------------------------------

TEST A: Check Status (Are they running?)
kubectl get pods

TEST B: Test Load Balancing (The "Internal" Way)
kubectl run -it --rm tester --image=curlimages/curl --restart=Never -- /bin/sh -c "for i in 1 2 3 4 5; do curl -s http://hello-service | grep 'Server&nbsp;name'; done"

(You should see different Pod IDs, proving traffic is being distributed)

TEST C: Test Scaling (Elasticity)
kubectl scale deployment hello-deployment --replicas=5
kubectl get pods

TEST D: Test Self-Healing (Resilience)
# Delete a pod manually
kubectl delete pod [YOUR-POD-NAME]

# Check immediately - a new one is already starting!
kubectl get pods

------------------------------------------------------------------------
6. CLEAN UP
------------------------------------------------------------------------
kubectl delete -f hello-k8s.yaml
kind delete cluster --name k8s-learning