# DevOps Project 3 – 3-Tier E-Commerce CI/CD on AWS EKS

Configuration repository for the project described in the report:
- Angular frontend served by Nginx
- Spring Boot REST API backend
- Private Amazon RDS for MySQL
- Jenkins + Maven + Docker + Docker Hub
- Amazon EKS, with Jenkins deploying through an SSH-connected management EC2 host

## Structure

```text
.
├── Jenkinsfile
├── backend/Dockerfile
├── frontend/Dockerfile
├── frontend/nginx.conf
└── k8s/
    ├── configmap.yaml
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    ├── frontend-deployment.yaml
    └── frontend-service.yaml
```

The application source repositories are checked out by Jenkins and are not duplicated here.

## Configure before running

In the Jenkins job parameters, set:
- `FRONTEND_REPO`: actual frontend Git URL. The report's multi-tier sample contains a placeholder; replace it.
- `MANAGEMENT_HOST`: current private IP/DNS of EKS-Management-Host-2. Do not reuse a stale EC2 IP.
- `ANGULAR_DIST_PATH`: exact directory containing built `index.html`, determined from `angular.json` and `npm run build`.
- `DOCKERHUB_NAMESPACE`: your Docker Hub namespace.

Backend repo defaults to `https://github.com/suffixscope/01_products_api.git`.

## Jenkins requirements

Install/configure Java 21, Git, Docker, and Maven 3.8.7. In Jenkins Global Tool Configuration, the Maven tool name must be exactly `Maven`.

Create credentials:
| ID | Type | Purpose |
|---|---|---|
| `dockerhub-credentials` | Username/password | Docker Hub username and access token |
| `eks-management-ssh` | SSH username/private key | SSH access to management host |

The Jenkins user must be allowed to run Docker. Add the management host's SSH host key to Jenkins `known_hosts`; the pipeline intentionally uses strict host-key checking.

## Kubernetes / RDS prerequisites

1. Configure the management host with AWS CLI, kubectl, eksctl, IAM role and kubeconfig.
2. Configure VPC peering, both route tables, and security groups to allow EKS worker nodes to reach private RDS on TCP 3306.
3. Edit `k8s/configmap.yaml`, replacing `REPLACE_WITH_PRIVATE_RDS_ENDPOINT`.
4. Create the Kubernetes Secret separately. Do not commit credentials:

```bash
kubectl create secret generic products-db-secret \
  --from-literal=DB_USERNAME='YOUR_DB_USERNAME' \
  --from-literal=DB_PASSWORD='YOUR_DB_PASSWORD' \
  --dry-run=client -o yaml | kubectl apply -f -
```

Run this securely from an authorized terminal; do not put real credentials in shell history or Git.

The pipeline deploys application workloads. It does not provision EKS, RDS, VPC peering, route tables, or the database Secret.

## Pipeline stages

1. Validate parameters
2. Checkout backend
3. Maven build and verify JAR
4. Checkout frontend
5. Build and push backend/frontend images in parallel
6. Copy manifests to management host over SCP
7. Apply manifests and wait for both Kubernetes Deployments to roll out

## Architecture note

The backend Service is `ClusterIP`, so Nginx can reach it internally at `products-api-service:80`. The frontend Service is `LoadBalancer`. The report also records a backend LoadBalancer created manually during testing; that is not needed for the internal Nginx reverse-proxy architecture and can incur an extra AWS load-balancer cost.

## Verify

```bash
kubectl get deployments,pods,services -o wide
kubectl rollout status deployment/products-api-deployment
kubectl rollout status deployment/ecomm-store-deployment
```

Open the external hostname of `ecomm-store-service`; test the storefront and `/api/products`.

## Before pushing to GitHub

- No passwords, access tokens, private keys, PEM files, kubeconfig, `.env`, or Kubernetes Secret YAML.
- No stale IP addresses or personal machine paths.
- Correct frontend repository URL and Angular build output path.
- Correct private RDS endpoint in ConfigMap.
