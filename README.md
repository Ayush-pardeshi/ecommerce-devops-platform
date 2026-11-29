# NOVAORA — E-Commerce DevOps Platform

A production-oriented DevOps portfolio project demonstrating how a containerized full-stack application can be tested, secured, deployed, monitored and recovered on AWS.

> **Scope:** This is a portfolio implementation built to demonstrate DevOps practices. It is not a claim of operating an enterprise-scale production service.

## Overview

NOVAORA is a full-stack e-commerce application used as the workload for an end-to-end DevOps implementation.

**Application stack**
- **Frontend:** React, Vite, Nginx
- **Backend:** Python, FastAPI, Uvicorn
- **Database:** PostgreSQL, SQLAlchemy, Alembic

**DevOps and cloud stack**
- **Cloud:** AWS EC2, VPC, IAM, Amazon ECR, CloudWatch
- **Infrastructure as Code:** Terraform
- **Containers:** Docker, Docker Compose
- **CI/CD:** GitHub Actions
- **Quality and security:** SonarQube Cloud, Trivy, OWASP ZAP
- **Web server / reverse proxy:** Nginx

## Architecture

```text
Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions
   |-- Backend and frontend validation
   |-- SonarQube analysis
   |-- Docker image build
   |-- Trivy image scan
   v
Amazon ECR
   |
   v
Staging on AWS EC2
   |-- Smoke tests
   |-- OWASP ZAP dynamic testing
   v
Manual production approval
   |
   v
Production deployment on AWS EC2
   |-- Application health checks
   |-- Automatic rollback on failed validation
   v
CloudWatch monitoring and logs

Terraform provisions the AWS infrastructure.
PostgreSQL backup and restore procedures support database recovery.
```

## Delivery workflow

The GitHub Actions pipeline automates the path from a code change to a validated deployment:

1. **Continuous integration** — checks the React frontend and Python backend, including automated tests and build validation.
2. **Code quality** — runs SonarQube Cloud analysis and evaluates the quality gate.
3. **Container build** — builds frontend and backend Docker images.
4. **Image security** — scans images with Trivy for HIGH and CRITICAL vulnerabilities.
5. **Registry publishing** — authenticates to AWS using GitHub Actions OIDC and IAM, then pushes images to Amazon ECR.
6. **Staging deployment** — deploys the validated images to the staging environment.
7. **Staging validation** — runs smoke checks and OWASP ZAP dynamic application security testing.
8. **Production release** — waits for manual approval before deploying to production.
9. **Post-deployment validation** — checks application health and restores the previous known-working image if deployment validation fails.
10. **Cleanup** — removes disposable Docker resources as part of the workflow.

Frontend test coverage is generated once and passed to the SonarQube job as a workflow artifact, avoiding unnecessary duplicate test execution.

## Infrastructure and operations

### AWS and Terraform
- AWS networking and EC2 infrastructure are defined with Terraform.
- EC2 hosts the containerized application.
- Amazon ECR stores the frontend and backend images.
- IAM and OIDC provide GitHub Actions with AWS authentication without relying on long-lived AWS access keys in the workflow.
- ECR lifecycle policies retain the `latest` image and five recent tagged images, helping control registry storage.

### Containers and Nginx
- Docker packages the frontend, backend and PostgreSQL services.
- Docker Compose manages the multi-container application.
- Nginx serves the frontend and reverse-proxies API requests.
- The frontend container uses an unprivileged Nginx image.

### Monitoring and recovery
- CloudWatch is used for EC2 monitoring and centralized application/container logs.
- Deployment health checks verify application responses rather than relying only on container status.
- The deployment process records the previous production image and can roll back when post-deployment validation fails.
- PostgreSQL backup and restore procedures were tested using a temporary restore database, without replacing the application database.

## Security controls

| Area | Implementation |
|---|---|
| Code quality | SonarQube Cloud analysis and quality gate |
| Container vulnerabilities | Trivy image scanning |
| Running application | OWASP ZAP testing against staging |
| AWS authentication | GitHub Actions OIDC with IAM |
| Web traffic | Nginx reverse proxy and security headers |
| Container execution | Unprivileged frontend Nginx image |
| Release control | Staging validation and manual production approval |

These checks address different parts of the delivery process; no single scanner guarantees that an application is secure.

## Repository contents

The repository includes the application, deployment configuration, CI/CD workflows, infrastructure definitions, security configuration and implementation evidence. Refer to the folders in the repository for the current source layout.

## Running the application

The application is containerized and uses Docker Compose. To run it locally, first review the Compose files and environment-variable examples/configuration included in the repository.

Typical workflow:

```bash
git clone https://github.com/Ayush-pardeshi/ecommerce-devops-platform.git
cd ecommerce-devops-platform

# Review the Compose configuration and required environment variables
docker compose config

# Start the application using the appropriate Compose file/configuration
docker compose up -d --build
```

The exact Compose file and required environment values depend on the deployment scenario. Do not commit credentials, database dumps, generated security reports or local environment files.

## Key engineering decisions

- **Staging before production:** catches deployment and application issues before release.
- **Manual production approval:** keeps a human release checkpoint after automated validation.
- **Immutable image references:** makes it possible to identify and restore a previous application version.
- **Health checks after deployment:** verify that the application is responding, not merely that containers started.
- **Tested database restore:** validates that backups can actually be recovered.
- **Lifecycle policies and cleanup:** reduce unnecessary container-registry and host storage usage.

## Current scope and possible extensions

This implementation is intentionally based on a small EC2-hosted architecture. It does not claim multi-AZ high availability or enterprise-scale traffic handling.

Possible future extensions include an Application Load Balancer, Auto Scaling, managed database deployment, centralized secrets management, advanced alerting, and blue/green or canary releases.

## What this project demonstrates

- Building and operating a containerized application
- Automating CI/CD with GitHub Actions
- Provisioning AWS infrastructure with Terraform
- Integrating code-quality and security checks
- Deploying through staging and controlled production release
- Validating deployments and implementing rollback
- Monitoring infrastructure and application logs
- Testing PostgreSQL backup and restore procedures
- Troubleshooting real deployment and configuration issues

---

**Project:** NOVAORA  
**Repository:** [Ayush-pardeshi/ecommerce-devops-platform](https://github.com/Ayush-pardeshi/ecommerce-devops-platform)
