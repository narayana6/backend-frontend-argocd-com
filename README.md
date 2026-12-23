# Expense Project – GitOps Deployment on AWS EKS using Argo CD

## 1. Project Overview

This project demonstrates an end-to-end GitOps deployment of the Expense application on Amazon EKS using:

- **AWS EKS** – Kubernetes container orchestration
- **Amazon ECR** – Docker image registry
- **Helm** – Kubernetes application packaging
- **Argo CD** – GitOps continuous delivery
- **GitHub** – Source code and GitOps configuration
- **Jenkins** – Continuous integration (build, test, and push images)

The deployment uses separate Git repositories for the backend, frontend, and central GitOps configuration.

## 2. Architecture

```text
              Developer
                  |
                  v
          Application GitHub
           /             \
          v               v
      Backend           Frontend
          |               |
          +-------+-------+
                  |
                  v
               Jenkins
                  |
          Build and Test
                  |
                  v
          Push Docker Images
                  |
                  v
             Amazon ECR
                  |
                  v
       Update Helm Image Tags
                  |
                  v
        GitOps GitHub Repository
                  |
                  v
                Argo CD
                  |
             App of Apps
              /       \
             v         v
          Backend   Frontend
          Helm       Helm
             \         /
              \       /
                  v
              AWS EKS
              Namespace:
                expense
```

### GitOps deployment flow

1. Developer pushes application code to GitHub.
2. Jenkins checks out the source code.
3. Jenkins builds and tests the application.
4. Jenkins builds Docker images.
5. Jenkins pushes images to Amazon ECR.
6. Jenkins updates the image tag in the Helm values file in Git.
7. Argo CD detects the Git change.
8. Argo CD synchronizes the Helm chart with EKS.
9. Kubernetes deploys the updated application.

**Important:** Jenkins handles CI and image publishing. Argo CD handles CD and Kubernetes deployment. Jenkins does not need to run `kubectl apply` for application deployment.

## 3. AWS Environment

| Component | Configuration |
|---|---|
| Cloud provider | AWS |
| Region | us-east-1 |
| EKS cluster | expense |
| Kubernetes namespace | expense |
| Container registry | Amazon ECR |
| Backend ECR repository | expense-backend |
| Frontend ECR repository | expense-frontend |
| Git provider | GitHub |
| Deployment tool | Argo CD |
| Package manager | Helm |

## 4. GitHub Repository Structure

### Central GitOps repository

Repository:

`https://github.com/narayana6/backend-frontend-agrocd-com.git`

```text
backend-frontend-agrocd-com/
|
├── README.md
|
└── apps/
    ├── backend.yaml
    └── frontend.yaml
```

This repository contains the parent Application configuration and child Argo CD Application definitions.

### Backend repository

Repository:

`https://github.com/narayana6/backend-argocd.git`

```text
backend-argocd/
|
├── Dockerfile
├── Jenkinsfile
├── index.js
├── package.json
├── TransactionService.js
|
└── helm/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── configmap.yaml
        ├── deployment.yaml
        ├── hpa.yaml
        └── service.yaml
```

### Frontend repository

Repository:

`https://github.com/narayana6/frontend-argocd.git`

The frontend repository contains its application source code and Helm chart.

Expected Helm chart path:

```text
frontend-argocd/
|
├── Dockerfile
├── Jenkinsfile
|
└── helm/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
```

## 5. Prerequisites

Install or configure the following:

- AWS CLI
- kubectl
- eksctl
- Helm
- Docker
- Git
- Jenkins
- Argo CD

Verify the tools:

```bash
aws --version
kubectl version --client
eksctl version
helm version
docker --version
git --version
```

Configure AWS credentials and verify the account:

```bash
aws sts get-caller-identity
```

Configure EKS access:

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name expense
```

Verify cluster access:

```bash
kubectl get nodes
```

## 6. Install Argo CD

Create the namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply -n argocd \
  --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verify installation:

```bash
kubectl get pods -n argocd
```

Wait until the Argo CD pods are running.

## 7. Access Argo CD UI

Use port forwarding:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

Retrieve the initial admin password:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

Login:

```text
Username: admin
Password: <retrieved-password>
```

Change the initial password after login.

## 8. Configure GitHub Repositories

Argo CD must be able to access the following repositories:

1. Central GitOps repository
2. Backend application repository
3. Frontend application repository

Public repositories can be accessed without credentials.

For private repositories, configure repository authentication in Argo CD using the UI or CLI.

Do not commit GitHub Personal Access Tokens or passwords into Git.

## 9. Configure Backend Application

The backend child Application is stored in:

```text
apps/backend.yaml
```

Example configuration:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: expense-backend
  namespace: argocd
spec:
  project: default

  source:
    repoURL: https://github.com/narayana6/backend-argocd.git
    targetRevision: main
    path: helm
    helm:
      valueFiles:
        - values.yaml

  destination:
    server: https://kubernetes.default.svc
    namespace: expense

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

## 10. Configure Frontend Application

The frontend child Application is stored in:

```text
apps/frontend.yaml
```

Example configuration:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: expense-frontend
  namespace: argocd
spec:
  project: default

  source:
    repoURL: https://github.com/narayana6/frontend-argocd.git
    targetRevision: main
    path: helm
    helm:
      valueFiles:
        - values.yaml

  destination:
    server: https://kubernetes.default.svc
    namespace: expense

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Ensure that both Helm charts and their referenced values files exist in the specified repositories.

## 11. Configure Parent Application – App of Apps

The parent Application manages the backend and frontend child Applications.

Example `expense-parent.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: expense-parent
  namespace: argocd
spec:
  project: default

  source:
    repoURL: https://github.com/narayana6/backend-frontend-agrocd-com.git
    targetRevision: main
    path: apps
    directory:
      recurse: true

  destination:
    server: https://kubernetes.default.svc
    namespace: argocd

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Apply the parent Application:

```bash
kubectl apply -f expense-parent.yaml
```

Argo CD discovers the child Application manifests in the `apps/` directory and manages them.

## 12. Verify Argo CD Applications

List all Applications:

```bash
kubectl get applications -n argocd
```

Expected Applications:

```text
NAME               SYNC STATUS   HEALTH STATUS
expense-backend    Synced        Healthy
expense-frontend   Synced        Healthy
expense-parent     Synced        Healthy
```

Check an individual Application:

```bash
kubectl describe application expense-backend -n argocd
```

```bash
kubectl describe application expense-frontend -n argocd
```

## 13. Configure Helm Image Version

Backend values file:

```text
backend-argocd/helm/values.yaml
```

Example:

```yaml
deployment:
  imageVersion: "1.2.0"
  replicas: 2
```

Frontend values file:

```text
frontend-argocd/helm/values.yaml
```

Set its image version to a tag that actually exists in the frontend ECR repository.

The image repository and tag must match the image published by Jenkins.

## 14. Verify ECR Images

Backend:

```bash
aws ecr describe-images \
  --repository-name expense-backend \
  --region us-east-1 \
  --query 'imageDetails[*].imageTags' \
  --output table
```

Frontend:

```bash
aws ecr describe-images \
  --repository-name expense-frontend \
  --region us-east-1 \
  --query 'imageDetails[*].imageTags' \
  --output table
```

Verify that the EKS worker node IAM role has permission to pull images from ECR.

## 15. Verify Kubernetes Deployment

Check namespace:

```bash
kubectl get namespace expense
```

Check all resources:

```bash
kubectl get all -n expense
```

Check pods:

```bash
kubectl get pods -n expense -o wide
```

Check deployments:

```bash
kubectl get deployments -n expense
```

Check services:

```bash
kubectl get services -n expense
```

Check Horizontal Pod Autoscalers:

```bash
kubectl get hpa -n expense
```

Check pod logs:

```bash
kubectl logs <pod-name> -n expense
```

## 16. Troubleshooting

### A. ImagePullBackOff

Check the pod events:

```bash
kubectl describe pod <pod-name> -n expense
```

Check ECR image tags:

```bash
aws ecr describe-images \
  --repository-name expense-backend \
  --region us-east-1
```

Common causes:

- Image tag does not exist.
- Incorrect ECR repository name.
- Incorrect image URL.
- EKS node IAM role lacks ECR pull permissions.

### B. Argo CD OutOfSync

Check:

```bash
kubectl get applications -n argocd
```

Describe the Application:

```bash
kubectl describe application expense-frontend -n argocd
```

Check:

- Git repository URL.
- Branch name.
- Helm chart path.
- Values file name.
- Manifest differences.
- Sync errors.

### C. TargetGroupBinding CRD Missing

If the frontend chart creates a TargetGroupBinding resource, verify the CRD:

```bash
kubectl get crd targetgroupbindings.elbv2.k8s.aws
```

Check the AWS Load Balancer Controller:

```bash
kubectl get pods -n kube-system | grep aws-load-balancer
```

Install and configure the AWS Load Balancer Controller and its CRDs before deploying resources that depend on them.

### D. Backend HPA Degraded

Check:

```bash
kubectl describe hpa backend -n expense
```

Verify metrics-server:

```bash
kubectl get pods -n kube-system | grep metrics-server
```

Check resource requests and limits in the backend Deployment.

### E. Repository Authentication Failed

Verify the repository URL and GitHub repository permissions.

For private repositories, configure credentials in Argo CD.

## 17. GitOps Continuous Delivery Test

Perform a test to confirm automatic deployment.

1. Change the backend image tag in `helm/values.yaml`.
2. Commit and push the change to the backend Git repository.
3. Wait for Argo CD to detect the new Git revision.
4. Check the backend Application sync status.
5. Verify that Kubernetes creates the updated Deployment/Pods.
6. Confirm that the new pods are running.

Example:

```bash
git add helm/values.yaml

git commit -m "Update backend image version"

git push origin main
```

Verify:

```bash
kubectl get applications -n argocd

kubectl get pods -n expense -w
```

## 18. Useful Argo CD Commands

```bash
# List applications
kubectl get applications -n argocd

# Get parent application
kubectl get application expense-parent -n argocd

# Describe backend application
kubectl describe application expense-backend -n argocd

# Describe frontend application
kubectl describe application expense-frontend -n argocd

# Get Argo CD pods
kubectl get pods -n argocd

# Get application resources
kubectl get all -n expense
```

If the Argo CD CLI is installed:

```bash
argocd app list

argocd app get expense-backend

argocd app get expense-frontend

argocd app sync expense-backend
```

## 19. Cleanup

**Warning:** Deleting an Argo CD Application can have different effects depending on cascading deletion and finalizer configuration. Review the resources and dependencies before cleanup.

To remove the parent Application:

```bash
kubectl delete application expense-parent -n argocd
```

Inspect child Applications and workloads before deleting them.

To remove the Argo CD installation itself, use the official Argo CD uninstall instructions. Destroying EKS infrastructure is a separate Terraform operation.

## 20. Project Outcome

This project demonstrates:

- GitOps architecture using Argo CD.
- App-of-Apps pattern for managing multiple applications.
- Helm-based Kubernetes deployments.
- AWS EKS application deployment.
- Amazon ECR image management.
- Jenkins CI integration.
- Automated deployment using Git-based configuration changes.
- Kubernetes health and sync status monitoring.
- Troubleshooting image pull, CRD, and HPA issues.

## 21. Official Documentation

- Argo CD: https://argo-cd.readthedocs.io/
- Argo CD Getting Started: https://argo-cd.readthedocs.io/en/stable/getting_started/
- Argo CD Declarative Setup: https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/
- Argo CD Automated Sync: https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/
- Argo CD Helm: https://argo-cd.readthedocs.io/en/stable/user-guide/helm/
- Kubernetes: https://kubernetes.io/docs/
- Amazon EKS: https://docs.aws.amazon.com/eks/
- Amazon ECR: https://docs.aws.amazon.com/ecr/

---

**Project:** Expense Application  
**Cloud:** AWS  
**Container Orchestration:** Amazon EKS  
**GitOps:** Argo CD  
**Packaging:** Helm  
**CI:** Jenkins  
**Container Registry:** Amazon ECR  
**Source Control:** GitHub
