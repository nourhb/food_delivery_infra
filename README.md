# Food Delivery Infrastructure

## Screenshots

![Home](screenshots/home.png)

![Mobile](screenshots/mobile.png)

Infrastructure repository with no web UI of its own. The screenshot shows the architecture described by the Docker Compose file and Kubernetes manifests in this repo.

Docker Compose and Kubernetes deployment for a food delivery app: a Node.js frontend, a Node.js backend API, and a MongoDB database, with horizontal pod autoscaling on the backend.

The application source is expected in the `Food-Delivery-upstream/` folder (`frontend/` and `backend/`), which the two Dockerfiles build from.

## Docker Compose

```bash
docker compose up --build
# frontend on http://localhost:3002, backend on http://localhost:4001
```

Services: `frontend` (2 replicas, port 3000 in the container), `backend` (2 replicas, port 4000), `db` (mongo:6).

## Kubernetes

```bash
kubectl apply -f db-deployment.yaml -f backend-deployment.yaml -f frontend-deployment.yaml
kubectl apply -f hpa-backend-cpu.yaml -f hpa-backend-memory.yaml
```

- `frontend-deployment.yaml` - Deployment (2 replicas) plus a LoadBalancer Service
- `backend-deployment.yaml` - Deployment (2 replicas) plus a Service
- `db-deployment.yaml` - MongoDB Deployment (1 replica) plus a Service
- `hpa-backend-cpu.yaml` - CPU autoscaling for the backend, 2 to 4 replicas
- `hpa-backend-memory.yaml` - memory autoscaling for the backend, 2 to 5 replicas
- `init_k8s.sh` - kubeadm cluster init, Flannel CNI, then applies the manifests above
