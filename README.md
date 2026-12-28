# Pet Shop – Automated CI/CD & GitOps on AWS EKS

## Project Overview

This project demonstrates an end-to-end CI/CD and GitOps workflow for deploying a containerized application to Amazon Elastic Kubernetes Service (EKS).

The pipeline uses **GitHub Actions** to automate Docker image building and publishing, while **Argo CD** continuously monitors the Git repository and reconciles the Kubernetes deployment with the desired configuration.

The goal was to understand how modern DevOps tools work together to automate application delivery and Kubernetes deployments.

## Architecture

Developer
    |
    | Push code changes
    v
GitHub Repository
    |
    v
GitHub Actions (CI)
    |
    | Build Docker Image
    | Push Image
    v
Docker Hub
    |
    | Update image tag
    v
Kubernetes Deployment YAML
    |
    | Commit updated manifest
    v
GitHub Repository
    |
    v
Argo CD (GitOps)
    |
    | Detect Git changes
    | Reconcile desired state
    v
Amazon EKS
    |
    v
Pet Shop Application
```

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EKS | Managed Kubernetes cluster |
| AWS EC2 | Kubernetes worker nodes |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| GitHub | Source code and configuration management |
| GitHub Actions | CI pipeline automation |
| Kubernetes | Application deployment and orchestration |
| Argo CD | GitOps-based continuous delivery |
| YAML | Kubernetes configuration |

## CI/CD Workflow

1. Application code changes are pushed to the GitHub repository.
2. GitHub Actions automatically triggers the CI workflow.
3. The workflow builds a Docker image.
4. The generated image is published to Docker Hub.
5. The workflow updates the Docker image tag in the Kubernetes Deployment manifest.
6. The updated manifest is committed back to GitHub.
7. Argo CD monitors the Git repository and detects the configuration change.
8. Argo CD reconciles the Kubernetes deployment running on Amazon EKS with the desired state defined in Git.

## Key Implementation Areas

- Automated Docker image builds using GitHub Actions.
- Publishing container images to Docker Hub.
- Updating Kubernetes Deployment manifests through CI automation.
- Deploying containerized applications on Amazon EKS.
- Managing Kubernetes deployments through Argo CD.
- Understanding the separation between Continuous Integration (CI) and GitOps-based Continuous Delivery (CD).

## What I Learned

- How CI and CD fit together in a practical DevOps workflow.
- How GitHub Actions can automate Docker image builds and registry publishing.
- How Kubernetes manifests define the desired application state.
- How Argo CD uses Git as the source of truth for Kubernetes deployments.
- How application delivery can be automated without manually applying every deployment change.

## Future Improvements

- Add automated testing and code quality checks.
- Introduce Helm charts for Kubernetes deployment management.
- Implement monitoring using Prometheus and Grafana.
- Improve security through secrets management and image scanning.

---

**Project Focus:** AWS | Kubernetes | Docker | GitHub Actions | Argo CD | GitOps
