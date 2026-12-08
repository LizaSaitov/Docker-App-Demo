# DevOps CI/CD & GitOps Project

## Overview

An end-to-end DevOps project demonstrating infrastructureprovisioning, containerization, CI/CD automation, and GitOps-based deployment of a Python Flask application.

## Repositories

| Repository | Description |
|---|---|
| [Docker-App-Demo](https://github.com/LizaSaitov/Docker-App-Demo) | Flask application, Dockerfile, Jenkins pipeline, and Helm chart |
| [GitOps-Project](https://github.com/LizaSaitov/GitOps-Project) | Kubernetes manifests and Argo CD configuration |
| [Terraform-Project](https://github.com/LizaSaitov/Terraform-Project) | AWS EC2 provisioning, networking, SSH access, and automated Docker installation |

## Project Structure

```text
Docker-App-Demo/
├── app.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
├── helmchart/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml
│       └── configmap.yaml
└── README.md
```

## Workflow

1. **Terraform & AWS:** Terraform creates an AWS EC2 instance named `builder`, configures networking and security, generates SSH access, and automatically installs Docker and Docker Compose.
2. **Jenkins:** A pipeline is triggered to build and deliver the application.
3. **Build & Scan:** Jenkins builds the Docker image and scans it with Trivy.
4. **Test & Publish:** Jenkins tests the container and pushes the image to Docker Hub.
5. **Helm:** Jenkins generates Kubernetes manifests using the Helm chart and the new image tag.
6. **GitOps:** Jenkins commits the generated manifest to the GitOps repository.
7. **Argo CD:** Argo CD detects the GitOps changes and synchronizes the desired state with Kubernetes.
8. **Kubernetes:** The application runs in the cluster and is exposed through a Kubernetes Service.

## Prerequisites

- AWS account and AWS CLI credentials
- Terraform
- Git
- Docker
- Docker Hub account
- Jenkins with the Kubernetes plugin
- Kubernetes cluster (Minikube or another supported cluster)
- Helm and kubectl
- Argo CD installed in the Kubernetes cluster

### Jenkins Kubernetes Agent

The Jenkins pipeline uses a Kubernetes agent pod containing:

| Container | Purpose |
|---|---|
| `jnlp` | Jenkins agent connection |
| `docker` | Docker-in-Docker image building and container operations |
| `helm` | Helm chart rendering and GitOps updates |

**Docker-in-Docker requirements:**
- Kubernetes must allow privileged containers.
- The Docker agent runs `docker:27-dind` in privileged mode.
- Docker TLS is disabled in the current configuration.
- The pipeline waits for the Docker daemon to become ready before executing Docker commands.

## Getting Started

### 1. Provision AWS infrastructure

```bash
git clone https://github.com/LizaSaitov/Terraform-Project.git
cd Terraform-Project

terraform init
terraform plan
terraform apply
```

Configure AWS credentials and required Terraform variables before applying.

Terraform creates the EC2 builder instance and installs Docker automatically.

### 2. Set up Jenkins and Kubernetes

- Start a Kubernetes cluster (for example, Minikube).
- Install Jenkins and the Kubernetes plugin.
- Configure Jenkins to connect to the Kubernetes cluster.
- Create a Jenkins Pipeline job pointing to this repository and its `Jenkinsfile`.

### 3. Configure Argo CD

Install Argo CD in the target Kubernetes cluster and connect it to the GitOps repository.

Apply the ApplicationSet:

```bash
git clone https://github.com/LizaSaitov/GitOps-Project.git
cd GitOps-Project

kubectl apply -f applicationsets/env-applicationset.yaml
```

### 4. Run the pipeline

In Jenkins, open the application pipeline and select **Build with Parameters** (or **Build Now**, depending on job configuration).

The pipeline builds, scans, tests, and publishes the Docker image, then updates the GitOps repository.

## Verify Deployment

Check Argo CD applications:

```bash
kubectl get applications -n argocd
```

Check Kubernetes resources:

```bash
kubectl get pods -A
kubectl get services -A
```

Open the application using the configured Service or Ingress endpoint, depending on the cluster networking configuration.

## Notes

- Terraform provisions AWS infrastructure separately from the Jenkins/Minikube deployment environment.
- Jenkins handles CI and updates the GitOps repository; Argo CD handles deployment to Kubernetes.
- AWS resources may incur charges. Run `terraform destroy` when the infrastructure is no longer needed.
