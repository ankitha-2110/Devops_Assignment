# BoardgameListing WebApp

## Technologies Used

* **CI/CD**: Azure DevOps Pipelines
* **Code Quality & Security**: SonarQube
* **Artifact Repository**: Nexus
* **Container Security**: Trivy
* **Container Registry**: Azure Container Registry (ACR)
* **Orchestration**: AKS (Azure Kubernetes Service)
* **Monitoring**: Prometheus & Grafana
* **Language & Build**: Java 21, Maven
* **Containerization**: Docker

## Architecture Overview

1. **Azure DevOps**

   * Git Repo for source code
   * Pipelines for build, test, Docker image build, push, and deploy

2. **Docker & ACR**

   * Docker image built from Maven package
   * Image tagged with build number
   * Pushed to Azure Container Registry

3. **AKS Cluster**

   * Private cluster hosting application
   * Kubernetes manifests (deployment + service) used for deployment

4. **Monitoring Layer**

   * Prometheus: Metrics collection
   * Grafana: Dashboards (installed via Helm)

5. **SonarQube & Trivy**

   * SonarQube: Code quality, security, bugs, code smells
   * Trivy: Container image vulnerability scan

## Pipeline Overview (Azure DevOps YAML)

1. **Trigger**: `main` branch

2. **Build Stage**:

   * Maven: `compile`, `test`, `package`
   * Docker: Build & push to ACR
   * Trivy: Scan image

3. **Deploy Stage**:

   * Kubernetes manifest update with build number
   * Deploy to AKS using `kubectl apply`

## Setup Summary

* Created AKS cluster and Azure Container Registry (ACR)
* Configured RBAC to provide access to service principal
* Created a VM inside cluster's VNET
* Installed: Docker, Java 21, Maven, kubectl, Azure CLI, Trivy, Nexus, SonarQube, Prometheus & Grafana (via Helm)
* Opened required ports in NSG from `myIP`