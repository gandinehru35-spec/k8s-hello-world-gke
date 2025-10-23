# Day 1: Kubernetes Hello World on GKE

**Project Overview**
This project demonstrates deploying a Dockerized Python Flask application to a Google Kubernetes Engine (GKE) cluster using Kubernetes manifests. It covers building a container image, creating a cluster, deploying workloads, and exposing a scalable web service using GKE cloud load balancer.

---

## How to Deploy

1. Build the Docker image and push to Google Artifact Registry.
2. Create a GKE cluster using the Google Cloud Console or `gcloud` CLI.
3. Apply Kubernetes manifests from the `k8s/` folder (Deployment, Service).
4. Access the application via the external IP provided by the Kubernetes LoadBalancer Service.

---

## Technologies Used
- Python 3.9, Flask
- Docker
- Google Cloud Platform: Artifact Registry, Kubernetes Engine (GKE)
- Kubernetes core resources: Deployment, Service

---

## Directory Structure
k8s-hello-world-gke/
├── app/
│ ├── app.py
│ └── Dockerfile
├── k8s/
│ ├── deployment.yaml
│ └── service.yaml
├── README.md

text

---

## Screenshots
Add here browser output, or `kubectl get svc`/`kubectl get pods` command screenshots/walkthrough.

---

## Example Kubernetes Manifests

k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
name: hello-deployment
spec:
replicas: 3
selector:
matchLabels:
app: hello
template:
metadata:
labels:
app: hello
spec:
containers:
- name: hello
image: us-central1-docker.pkg.dev/PROJECT_ID/hello-repo/hello-app:v1
ports:
- containerPort: 8080

text
undefined
k8s/service.yaml
apiVersion: v1
kind: Service
metadata:
name: hello-service
spec:
selector:
app: hello
type: LoadBalancer
ports:

port: 80
targetPort: 8080

text

---

## Real-World Learning
- Container orchestration basics
- Kubernetes manifest management
- GKE integration with Google Cloud products
- Scalable cloud deployment workflow

---

## Next Steps
- Add CI/CD workflow (
GitHub Actions
)
- Try scaling pods (`kubectl scale`) and observe
- Continue with Day 2: Workload Management & ReplicaSets
