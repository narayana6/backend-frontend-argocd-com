# 🚀 Expense Application – End-to-End CI/CD & GitOps on AWS EKS

<p align="center">
  **Automated application deployment using Jenkins, Amazon ECR, Helm, Argo CD and Amazon EKS**
</p>

<p align="center">
  ![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)
  ![EKS](https://img.shields.io/badge/Amazon-EKS-FF9900?logo=amazoneks)
  ![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker)
  ![Jenkins](https://img.shields.io/badge/Jenkins-CI-D24939?logo=jenkins)
  ![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes)
  ![Helm](https://img.shields.io/badge/Helm-Package_Manager-0F1689?logo=helm)
  ![Argo CD](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D?logo=argo)
  ![GitHub](https://img.shields.io/badge/GitHub-Source_Control-181717?logo=github)
</p>

---

## 📌 1. Project Overview

This project demonstrates an end-to-end CI/CD and GitOps implementation for deploying a containerized Expense application on AWS Elastic Kubernetes Service (EKS).

Jenkins automates application build, testing and Docker image publishing. Argo CD continuously monitors the GitOps repository and deploys application changes to EKS using Helm charts.

### Key objectives

- Automate application build and testing.
- Build and publish Docker images to Amazon ECR.
- Implement GitOps-based continuous delivery.
- Manage Kubernetes deployments using Helm.
- Use Argo CD App-of-Apps to manage multiple applications.
- Deploy backend and frontend independently.
- Monitor application health and deployment status.

## 🏗️ 2. Architecture

```mermaid
flowchart TD
    A[Developer] --> B[Application GitHub Repositories]
    B --> C[Jenkins CI Pipeline]
    C --> D[Build and Test]
    D --> E[Docker Image Build]
    E --> F[Amazon ECR]
    C --> G[Update Helm Image Tag]
    G --> H[GitOps GitHub Repository]
    H --> I[Argo CD]
    I --> J[Parent Application]
    J --> K[Backend Application]
    J --> L[Frontend Application]
    K --> M[Helm Chart]
    L --> N[Helm Chart]
    M --> O[Amazon EKS]
    N --> O
    O --> P[Expense Namespace]
```

### CI and CD responsibilities

| CI – Jenkins | CD – Argo CD |
|---|---|
| Checkout source code | Monitor GitOps repository |
| Build application | Detect Git changes |
| Run tests | Render Helm charts |
| Build Docker image | Synchronize Kubernetes resources |
| Push image to ECR | Deploy application to EKS |
| Update image tag in Git | Monitor application health |

**Design principle:** Git is the source of truth for the desired application deployment state.

## 🛠️ 3. Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Jenkins host / administration |
| AWS EKS | Kubernetes cluster |
| Amazon ECR | Docker image registry |
| IAM | AWS permissions |
| Jenkins | Continuous Integration |
| Docker | Containerization |
| GitHub | Source code and GitOps |
| Helm | Kubernetes packaging |
| Argo CD | Continuous Delivery / GitOps |
| Kubernetes | Container orchestration |

## ☁️ 4. AWS Environment

| Configuration | Value |
|---|---|
| AWS Region | us-east-1 |
| EKS Cluster | expense |
| Kubernetes Namespace | expense |
| Backend ECR | expense-backend |
| Frontend ECR | expense-frontend |
| Container Registry | Amazon ECR |
| Deployment Tool | Argo CD |

## 📂 5. GitHub Repository Structure

The project uses three separate Git repositories.

### Repository 1 – Backend Application

[backend-argocd](https://github.com/narayana6/backend-argocd)

```text
backend-argocd/
├── Dockerfile
├── Jenkinsfile
├── package.json
├── index.js
├── TransactionService.js
├── DbConfig.js
├── schema/
└── helm/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── configmap.yaml
        ├── deployment.yaml
        ├── hpa.yaml
        └── service.yaml
```

### Repository 2 – Frontend Application

[frontend-argocd](https://github.com/narayana6/frontend-argocd)

Contains frontend application source code, Dockerfile, Jenkins pipeline and Helm deployment configuration.

Expected Helm structure:

```text
frontend-argocd/
├── Dockerfile
├── Jenkinsfile
└── helm/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
```

### Repository 3 – Central GitOps Repository

[backend-frontend-agrocd-com](https://github.com/narayana6/backend-frontend-agrocd-com)

```text
backend-frontend-agrocd-com/
├── README.md
└── apps/
    ├── backend.yaml
    └── frontend.yaml
```

This repository contains the Argo CD child Application definitions and central GitOps documentation.

## ⚙️ 6. Prerequisites

Install the following tools:

- AWS CLI
- kubectl
- eksctl
- Helm
- Docker
- Git
- Jenkins
- Argo CD

Verify installations:

```bash
aws --version
kubectl version --client
eksctl version
helm version
docker --version
git --version
```

Verify AWS identity:

```bash
aws sts get-caller-identity
```

Configure Kubernetes access:

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name expense
```

Verify cluster:

```bash
kubectl get nodes
```

## 🔧 7. Argo CD Installation

Create namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply -n argocd \
  --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verify:

```bash
kubectl get pods -n argocd
```

### Access Argo CD UI

Start port forwarding:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8080:443
```

Open:

`https://localhost:8080`

Get initial admin password:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

Login using username `admin` and the retrieved password. Change the initial password after login.

## 🔗 8. App-of-Apps Pattern

This project uses the Argo CD App-of-Apps pattern.

The parent Application monitors the central GitOps repository and automatically discovers child Application manifests under the `apps` directory.

```text
                expense-parent
                      |
             Central GitOps Repo
                      |
                    apps/
                  /       \
                 /         \
       expense-backend   expense-frontend
              |                 |
         Backend Helm       Frontend Helm
              |                 |
              +--------+--------+
                       |
                    AWS EKS
                       |
                 expense namespace
```

### Parent Application configuration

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

Apply the parent:

```bash
kubectl apply -f expense-parent.yaml
```

The parent Application manages the child Applications. Each child points to its own application repository and Helm chart.

## 📦 9. Helm Configuration

Example backend `helm/values.yaml`:

```yaml
deployment:
  imageVersion: "1.2.0"
  replicas: 2
```

The image version must match an existing tag in the backend ECR repository.

The frontend uses its own image repository and image tag. Do not assume both repositories have identical tags.

Helm commands for local validation:

```bash
helm lint helm/
```

```bash
helm template expense-backend helm/
```

These commands validate and render the chart locally. Argo CD performs the actual deployment.

## 🐳 10. Amazon ECR Image Verification

Verify backend image tags:

```bash
aws ecr describe-images \
  --repository-name expense-backend \
  --region us-east-1 \
  --query 'imageDetails[*].imageTags' \
  --output table
```

Verify frontend image tags:

```bash
aws ecr describe-images \
  --repository-name expense-frontend \
  --region us-east-1 \
  --query 'imageDetails[*].imageTags' \
  --output table
```

Ensure that EKS worker node IAM roles have permission to pull images from ECR.

## 🔄 11. Jenkins CI Pipeline

The Jenkins pipeline is responsible for:

1. Checking out the application source code.
2. Installing application dependencies.
3. Running tests.
4. Building the Docker image.
5. Authenticating with Amazon ECR.
6. Pushing the image to ECR.
7. Updating the image version in the GitOps configuration.

Example CI flow:

```text
GitHub Source Code
        |
        v
Jenkins Pipeline
        |
        v
Checkout
        |
        v
Build and Test
        |
        v
Docker Build
        |
        v
Amazon ECR Push
        |
        v
Update Helm Values
        |
        v
GitHub GitOps Repository
```

Use Jenkins credentials or IAM roles securely. Do not hardcode AWS access keys or GitHub tokens in Jenkinsfiles.

## 🚀 12. Argo CD Continuous Delivery

After Jenkins updates the desired image tag in Git, Argo CD detects the repository change.

Argo CD then:

- Retrieves the latest Git revision.
- Renders the Helm chart.
- Compares desired and live Kubernetes resources.
- Synchronizes changes to EKS.
- Monitors application health.

With automated sync enabled, a manual `kubectl apply` is not required for normal GitOps deployments.

## 🔍 13. Deployment Verification

List Argo CD Applications:

```bash
kubectl get applications -n argocd
```

Inspect individual applications:

```bash
kubectl describe application expense-backend -n argocd
kubectl describe application expense-frontend -n argocd
```

Check Kubernetes workloads:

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
kubectl get svc -n expense
```

Check HPA:

```bash
kubectl get hpa -n expense
```

Check application logs:

```bash
kubectl logs <pod-name> -n expense
```

### Expected Argo CD state

| Application | Sync | Health |
|---|---|---|
| expense-parent | Synced | Healthy |
| expense-backend | Synced | Healthy |
| expense-frontend | Synced | Healthy |

These are the target states, not a claim that every workload is currently healthy.

## 🧰 14. Troubleshooting

### ImagePullBackOff

```bash
kubectl describe pod <pod-name> -n expense
```

Possible causes:

- Incorrect ECR repository.
- Image tag does not exist.
- Incorrect image URL.
- EKS node IAM role lacks ECR pull permissions.

### Argo CD OutOfSync

```bash
kubectl get applications -n argocd
```

Check repository URL, branch, Helm path, values file and sync conditions.

### TargetGroupBinding CRD Missing

```bash
kubectl get crd targetgroupbindings.elbv2.k8s.aws
```

Check AWS Load Balancer Controller:

```bash
kubectl get pods -n kube-system | grep aws-load-balancer
```

Install and configure the controller and its CRDs before deploying resources that depend on TargetGroupBinding.

### HPA Degraded

```bash
kubectl describe hpa backend -n expense
```

Check metrics-server and Deployment resource requests:

```bash
kubectl get pods -n kube-system | grep metrics-server
```

### Pod Status

```bash
kubectl get pods -n expense
kubectl describe pod <pod-name> -n expense
kubectl logs <pod-name> -n expense
```

## 📸 15. Project Screenshots

Add actual screenshots to a `screenshots/` directory and link them here.

Suggested screenshots:

| Screenshot | What it demonstrates |
|---|---|
| `argocd-apps.png` | Parent and child Applications |
| `argocd-backend.png` | Backend sync and health |
| `argocd-frontend.png` | Frontend sync and health |
| `jenkins-pipeline.png` | Successful Jenkins build |
| `ecr-images.png` | Images and tags in ECR |
| `eks-workloads.png` | Running EKS workloads |

Example Markdown:

```markdown
![Argo CD Applications](screenshots/argocd-apps.png)
```

Only add genuine screenshots from your own environment.

## 🎯 16. Key Learning Outcomes

Through this project, I practiced:

- AWS EKS cluster administration.
- IAM permissions and ECR integration.
- Docker image creation and publishing.
- Jenkins CI pipeline configuration.
- Helm chart creation and deployment.
- Argo CD installation and configuration.
- GitOps architecture and automated synchronization.
- App-of-Apps pattern.
- Multi-repository application management.
- Kubernetes troubleshooting.
- EKS workload health monitoring.

## 💼 17. Interview Discussion Points

**Q1. What is GitOps?**

GitOps is an operational approach where Git stores the desired state of infrastructure and applications. A controller such as Argo CD continuously reconciles the live environment with that desired state.

**Q2. What is the difference between Jenkins and Argo CD?**

Jenkins primarily handles CI tasks such as build, test and image publishing. Argo CD handles CD by synchronizing Kubernetes resources from Git.

**Q3. Why use Helm?**

Helm packages Kubernetes resources into reusable charts and supports configurable deployments using values files.

**Q4. What is App-of-Apps?**

It is an Argo CD pattern where a parent Application manages multiple child Applications.

**Q5. What happens when a developer changes the image tag in Git?**

Argo CD detects the updated desired state, renders the Helm chart and synchronizes the new image configuration into EKS.

**Q6. Does Argo CD push Docker images to ECR?**

No. Jenkins or another CI system builds and publishes images. Argo CD deploys Kubernetes manifests that reference those images.

## 📚 18. Official Documentation

- [AWS EKS Documentation](https://docs.aws.amazon.com/eks/)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)
- [GitHub Documentation](https://docs.github.com/)

---

## 👨‍💻 Project Summary

**Project:** Expense Application – End-to-End CI/CD and GitOps

**Cloud Platform:** AWS

**Container Orchestration:** Amazon EKS

**CI Tool:** Jenkins

**Container Registry:** Amazon ECR

**CD / GitOps Tool:** Argo CD

**Package Manager:** Helm

**Source Control:** GitHub

**Deployment Pattern:** App-of-Apps

**Environment:** Kubernetes namespace `expense`

