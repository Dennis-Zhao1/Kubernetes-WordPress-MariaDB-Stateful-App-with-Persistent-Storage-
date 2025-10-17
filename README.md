# Kubernetes-WordPress-MariaDB-Stateful-App-with-Persistent-Storage-
# WordPress + MariaDB on Kubernetes

Production-style deployment of WordPress (stateless web) + MariaDB (stateful DB) on Kubernetes.  
Includes Secrets for DB creds and persistent storage via PVC/StorageClass.

## Architecture

- **MariaDB**: `StatefulSet` with `volumeClaimTemplates` → one PVC per Pod  
- **WordPress**: `Deployment` (replicas configurable)  
- **Services**:  
  - `mariadb-service` (ClusterIP, 3306)  
  - `wordpress-service` (NodePort or LoadBalancer, 80)  
- **Secrets**: `my-mariadb-secret` (rootPassword / username / password)  
- **Storage**: RWO PVC (local hostPath via minikube; cloud via CSI)


[ Client ]
|
[ NodePort / LB ] --> wordpress-service --> WordPress Pods (Deployment)
|
v
mariadb-service (ClusterIP)
|
v
MariaDB Pod(s) (StatefulSet)
| (volumeClaimTemplates)
v
PVC -> PV (via StorageClass)


> MariaDB StatefulSet & Service manifest provided in `mariadb-statefulset.yaml`. （StatefulSet 使用 `volumeClaimTemplates` 自动为每个 Pod 创建 PVC。）  
> （参考：本仓库中的 MariaDB StatefulSet 与 Service 清单。）  

Prerequisites

Kubernetes cluster (minikube/kind/EKS/GKE/AKS)

kubectl + access to the cluster

Container runtime (for local dev, Docker Desktop or minikube driver=docker)

Quickstart (minikube, local)

Start cluster

minikube start --driver=docker


(Optional, local-only) Mount a host dir into the node for testing hostPath-like behavior:

# left = your machine path; right = path inside minikube node
minikube mount /path/on/your/machine:/hostdata
# keep this terminal open; use another terminal for the next steps


Create DB secret

kubectl create secret generic my-mariadb-secret \
  --from-literal=rootPassword='StrongRoot!' \
  --from-literal=username='wpuser' \
  --from-literal=password='StrongPass!'


Apply manifests (MariaDB first, then WordPress)

# DB (StatefulSet + Service)
kubectl apply -f mariadb-statefulset.yaml

# WordPress (Deployment + Service)
kubectl apply -f wordpress-deployment.yaml
kubectl apply -f wordpress-service.yaml


Verify

kubectl get pods -o wide
kubectl get svc
kubectl logs -l app=mariadb --tail=100
kubectl logs -l app=wordpress --tail=100


Access WordPress

Port-forward (works everywhere):

kubectl port-forward svc/wordpress-service 8080:80
# open http://localhost:8080


minikube NodePort:

minikube service wordpress-service --url
# open the printed URL (or: minikube ip + nodePort)

Storage
Local dev (minikube)

Use the default standard StorageClass (dynamic PVC), or

Use minikube mount and a hostPath/static PV for quick experiments (NOT recommended for production).

MariaDB mounts its data at /var/lib/mysql (via volumeMounts).

For WordPress, prefer mounting /var/www/html/wp-content (plugins/themes/uploads) instead of the whole /var/www/html.

Cloud (EKS example)

Create or reuse a CSI StorageClass (e.g., gp3, reclaimPolicy: Delete, volumeBindingMode: WaitForFirstConsumer, allowVolumeExpansion: true).

Set your PVCs to storageClassName: gp3.

Use Service type LoadBalancer for external access.

Troubleshooting

Pods Pending (PVC stuck)
kubectl describe pvc <name> → ensure StorageClass exists and supports your access mode/size.

WordPress page errors / blank page
Check WP logs and that DB env variables resolve to the mariadb-service DNS; verify that DB is Ready.

StatefulSet rescheduling / AZ issues (cloud)
Use WaitForFirstConsumer in your StorageClass to avoid cross-AZ binding.

HostPath doesn’t show files on your machine (minikube)
hostPath is evaluated inside the node. Use minikube mount /host/path:/hostdata and point your PV to /hostdata.

Clean up
kubectl delete -f wordpress-service.yaml
kubectl delete -f wordpress-deployment.yaml
kubectl delete -f mariadb-statefulset.yaml
kubectl delete secret my-mariadb-secret

Files

mariadb-statefulset.yaml — MariaDB StatefulSet + Service

wordpress-deployment.yaml — WordPress Deployment (env from Secrets)

wordpress-service.yaml — NodePort or LoadBalancer Service