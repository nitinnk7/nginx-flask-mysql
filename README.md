# Three-Tier Web Application Deployment Using Docker, Kubernetes, Helm & GitHub Actions

## Overview

This project demonstrates the end-to-end containerization and automated deployment of a three-tier web application consisting of **Nginx, Flask, and MySQL**.

The application components are containerized using Docker, and the resulting images are pushed to Docker Hub. Helm is used to package and deploy the application to Kubernetes, while GitHub Actions automates the CI/CD workflow.

The primary objective is to establish a repeatable deployment process that reduces manual intervention and demonstrates practical DevOps skills in containerization, orchestration, package management, and CI/CD automation.

## Architecture

```text
                 Developer
                     |
                     v
                GitHub Repo
                     |
                     v
             GitHub Actions
                     |
           +---------+----------+
           |                    |
           v                    v
      Build Images        CI/CD Validation
           |
           v
       Docker Hub
           |
           v
     Helm Deployment
           |
           v
        Kubernetes
           |
           v
       +-----------+
       |   Nginx   |  Presentation Tier
       +-----+-----+
             |
             v
       +-----------+
       |   Flask   |  Application Tier
       +-----+-----+
             |
             v
       +-----------+
       |   MySQL   |  Data Tier
       +-----------+
```

### Application Tiers

| Component | Technology | Responsibility |
|---|---|---|
| Presentation tier | Nginx | Handles incoming HTTP requests and forwards them to the application. |
| Application tier | Python / Flask | Processes application requests and implements application logic. |
| Data tier | MySQL | Stores and retrieves application data. |

The application components are deployed as containerized workloads, with Kubernetes managing their lifecycle and Helm managing the deployment configuration.

## Technology Stack

| Technology | Purpose |
|---|---|
| Docker | Containerizing application components |
| Docker Hub | Hosting and distributing container images |
| Kubernetes | Container orchestration |
| Helm | Packaging and deploying Kubernetes resources |
| GitHub Actions | Automating the CI/CD workflow |
| Nginx | Web server and reverse proxy |
| Python / Flask | Application backend |
| MySQL | Relational database |
| Git / GitHub | Source control and version management |

## CI/CD Workflow

The deployment workflow connects source control, container image management, and Kubernetes deployment.

### 1. Source Code Management

Application code, Dockerfiles, Helm chart configurations, and workflow definitions are maintained in GitHub.

Changes pushed to the repository can trigger the configured GitHub Actions workflow.

### 2. Containerization with Docker

Dockerfiles define how the application components are packaged into container images.

Containerization provides consistent application packaging and reduces differences between development and deployment environments.

### 3. Publishing Images to Docker Hub

The CI/CD workflow builds the required container images and pushes them to Docker Hub.

Docker Hub acts as the container image registry from which Kubernetes can retrieve the images during deployment.

### 4. Deployment Using Helm

The application is deployed to Kubernetes using a Helm chart.

Helm templates Kubernetes resources and allows deployment configuration to be managed through chart values instead
