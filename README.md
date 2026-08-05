# Production CI/CD Pipeline on AWS

> This repository documents my journey of building a complete production-style DevOps pipeline from scratch. The goal is to learn each tool step-by-step while understanding how they work together in a real-world software delivery workflow.

---

# Project Goal

Build an end-to-end CI/CD pipeline that automatically:

- Provisions infrastructure
    
- Configures servers
    
- Builds a Java application
    
- Runs code quality analysis
    
- Builds a Docker image
    
- Stores artifacts
    
- Deploys to Kubernetes
    
- Monitors the application
    

By the end of this project I will have hands-on experience with:

- AWS
    
- Terraform
    
- Ansible
    
- Jenkins
    
- GitHub
    
- SonarQube
    
- Docker
    
- JFrog Artifactory
    
- Amazon EKS
    
- Kubernetes
    
- Prometheus
    
- Grafana
    

---

# Pipeline Architecture

> **Screenshot Placeholder**
> 
> `images/architecture.png`

```
Developer
    │
    ▼
GitHub Repository
    │
Webhook Trigger
    │
    ▼
Jenkins Pipeline
    │
    ├── Checkout Code
    ├── Build Application
    ├── Run SonarQube Analysis
    ├── Build Docker Image
    ├── Push Image to JFrog
    └── Deploy to Amazon EKS
                │
                ▼
          Kubernetes Cluster
                │
                ▼
      Prometheus + Grafana
```

---

# Technologies Used

- Java
    
- Maven
    
- Git
    
- GitHub
    
- Jenkins
    
- Terraform
    
- AWS EC2
    
- AWS EKS
    
- Docker
    
- Kubernetes
    
- Ansible
    
- SonarQube
    
- JFrog Artifactory
    
- Prometheus
    
- Grafana
    

---

# Learning Journey

This repository is organized exactly how I learned the project.

Each stage contains:

- What I learned
    
- Why it is needed
    
- Commands used
    
- Challenges I encountered
    
- Screenshots
    
- Final result
    

---

# Stage 1 - Infrastructure with Terraform

## Goal

Provision the required AWS infrastructure using Infrastructure as Code.

## What I Learned

- What Infrastructure as Code is
    
- Terraform workflow
    
- Providers
    
- Resources
    
- Variables
    
- Outputs
    
- State files
    

## Commands

```
terraform init
terraform plan
terraform apply
```

## Screenshot Checklist

- Terraform Init
    
- Terraform Plan
    
- Terraform Apply
    
- EC2 Instances
    
- VPC
    
- Security Groups
    

---

# Stage 2 - SSH Configuration

## Goal

Configure secure password-less communication between machines.

## What I Learned

- SSH keys
    
- Public vs Private keys
    
- SSH Agent
    
- Password-less login
    

## Screenshot Checklist

- SSH key generation
    
- Successful SSH login
    

---

# Stage 3 - Configure Jenkins using Ansible

## Goal

Automatically install Jenkins and configure build servers.

## What I Learned

- Ansible Inventory
    
- Playbooks
    
- Roles
    
- Modules
    

## Screenshot Checklist

- Inventory
    
- Playbook
    
- Successful Playbook Run
    
- Jenkins Installed
    

---

# Stage 4 - Jenkins Master & Agent

## Goal

Create a distributed Jenkins environment.

## What I Learned

- Jenkins Nodes
    
- Build Agents
    
- Credentials
    
- Labels
    

## Screenshot Checklist

- Jenkins Dashboard
    
- Agent Connected
    
- Node Online
    

---

# Stage 5 - GitHub Integration

## Goal

Automatically trigger builds whenever code changes.

## What I Learned

- GitHub Webhooks
    
- Personal Access Tokens
    
- Multibranch Pipelines
    

## Screenshot Checklist

- GitHub Repository
    
- Webhook
    
- Pipeline Trigger
    

---

# Stage 6 - SonarQube

## Goal

Analyze code quality before deployment.

## What I Learned

- Static Code Analysis
    
- Quality Gates
    
- Sonar Scanner
    

## Screenshot Checklist

- Sonar Dashboard
    
- Analysis Report
    
- Quality Gate Passed
    

---

# Stage 7 - Docker

## Goal

Package the application into a container.

## What I Learned

- Docker Images
    
- Dockerfile
    
- Containers
    
- Image Layers
    

## Screenshot Checklist

- Docker Build
    
- Docker Images
    
- Running Container
    

---

# Stage 8 - JFrog Artifactory

## Goal

Store Docker images in an artifact repository.

## What I Learned

- Artifact Repositories
    
- Docker Registries
    
- Image Versioning
    

## Screenshot Checklist

- JFrog Repository
    
- Docker Image Uploaded
    

---

# Stage 9 - Amazon EKS

## Goal

Create a managed Kubernetes cluster.

## What I Learned

- Kubernetes
    
- Worker Nodes
    
- kubectl
    
- kubeconfig
    

## Screenshot Checklist

- EKS Cluster
    
- Worker Nodes
    
- kubectl get nodes
    

---

# Stage 10 - Kubernetes Deployment

## Goal

Deploy the application into Kubernetes.

## What I Learned

- Deployments
    
- Services
    
- Pods
    
- Secrets
    
- LoadBalancers
    

## Screenshot Checklist

- Pods Running
    
- Deployment
    
- Service
    
- Application in Browser
    

---

# Stage 11 - Monitoring

## Goal

Monitor the health of the application and infrastructure.

## What I Learned

- Metrics
    
- Prometheus
    
- Grafana Dashboards
    
- Kubernetes Monitoring
    

## Screenshot Checklist

- Prometheus Targets
    
- Grafana Dashboard
    
- CPU Metrics
    
- Memory Metrics
    

---

# Challenges Faced

I will continuously document the problems I encounter and how I solved them.

Examples:

- IAM permission issues
    
- Jenkins plugin problems
    
- Terraform errors
    
- Kubernetes deployment failures
    
- Docker authentication
    
- SonarQube configuration
    
- Webhook troubleshooting
    

---

# Key Skills Demonstrated

- Infrastructure as Code
    
- Configuration Management
    
- CI/CD
    
- Static Code Analysis
    
- Containerization
    
- Kubernetes
    
- Cloud Infrastructure
    
- Monitoring
    
- DevOps Best Practices
    

---

# Future Improvements

- GitOps using ArgoCD
    
- Helm Charts
    
- Blue-Green Deployments
    
- Canary Deployments
    
- Trivy Security Scanning
    
- OWASP Dependency Check
    
- Horizontal Pod Autoscaler
    
- AWS Secrets Manager
    

---

# Acknowledgements

This project was built as part of my DevOps learning journey. The purpose of this repository is to understand each stage of a modern CI/CD pipeline by implementing it step-by-step and documenting the process along the way.
