# Kanban Dashboard - Automated CI/CD Pipeline

## Project Overview

This project demonstrates an automated CI/CD pipeline
for deploying a React-based Kanban Task Manager using
Jenkins, Docker, Docker Hub and AWS EC2.

## Project Objectives

- Automate application build and deployment.
- Build secure and lightweight Docker images.
- Scan images for security vulnerabilities.
- Publish versioned images to Docker Hub.
- Automate deployments using GitHub webhooks.
- Validate container health and support rollback.

## Architecture

Developer -> GitHub -> GitHub Webhook
-> Cloudflare Tunnel -> Nginx Proxy -> Jenkins
-> Docker Build -> Trivy Security Scan
-> Docker Hub -> AWS EC2 -> Docker Container

## Technologies Used

- AWS EC2
- Ubuntu 24.04
- Git and GitHub
- Jenkins
- Docker
- Docker Hub
- Trivy
- Nginx
- Cloudflare Tunnel
- React, TypeScript and Vite

## AWS Infrastructure

- Region: us-east-1
- Instance Type: t3.micro
- Storage: 25 GB gp3
- Swap Memory: 2 GB
- Operating System: Ubuntu 24.04

### Network Configuration

- Port 22: Restricted SSH access
- Port 8080: Restricted Jenkins access
- Port 80: Public application access
- Port 8082: Local webhook reverse proxy

## Local Application Setup

```bash
npm ci
npm run dev
npm run build
```

Development port: 5173

No application-specific environment variables were
identified during the source inspection.

## Docker Configuration

- Multi-stage Docker build
- Node.js 22 Alpine build environment
- Lightweight Nginx Alpine runtime
- Non-root container user: UID 101
- Container port: 8080
- Host port: 80
- Memory limit: 256 MB
- CPU limit: 0.5 vCPU
- Container health checks enabled
- Sensitive files excluded using .dockerignore

Resource limits were selected to reduce resource
contention on the small EC2 instance.

## Jenkins Pipeline Stages

1. Checkout source code from GitHub.
2. Build the Docker image.
3. Scan for vulnerabilities and secrets using Trivy.
4. Authenticate securely with Docker Hub.
5. Push the versioned Docker image.
6. Pull and deploy the image on AWS EC2.
7. Validate container health and HTTP response.
8. Restore the previous container if deployment fails.

## Security Implementation

- Jenkins Credentials Binding for Docker Hub.
- GitHub webhook secret authentication.
- SHA-256 webhook signature verification.
- Restricted SSH and Jenkins access.
- Non-root Docker container.
- Trivy HIGH and CRITICAL vulnerability scanning.
- No hardcoded credentials in deployment configuration.
- Temporary Docker authentication configuration.

## Automated Deployment

GitHub push events trigger Jenkins automatically
through an HTTPS Cloudflare Quick Tunnel.

Jenkins builds, scans, publishes and deploys the
application without manual build initiation.

The Quick Tunnel URL is temporary and must be
updated in GitHub if the tunnel URL changes.

## Rollback Testing

A separate Jenkins rollback test pipeline simulated
a failed container deployment and automatically
restored the previous healthy test container.

The production application remained accessible
during the isolated rollback test.

## Validation Results

- Jenkins Build #2: SUCCESS
- Automated Jenkins Build #3: SUCCESS
- GitHub Webhook: Successful delivery
- Docker Container: Healthy
- Application HTTP Response: 200 OK
- Separate EC2 Image Pull Test: SUCCESS
- Isolated Automatic Rollback Test: SUCCESS

## Deployment Commands

```bash
docker pull satyaprakash19/kanban-dashboard:3

docker run -d \
  --name kanban-app \
  --restart unless-stopped \
  --memory 256m \
  --memory-swap 256m \
  --cpus 0.5 \
  -p 80:8080 \
  satyaprakash19/kanban-dashboard:3
```

## Verification Commands

```bash
docker ps
docker logs kanban-app
docker inspect kanban-app
curl -I http://localhost/
```

## Project Links

- GitHub:
  https://github.com/satyaprakashksk/kanban-dashboard

- Docker Hub:
  https://hub.docker.com/r/satyaprakash19/kanban-dashboard

- Application:
  http://32.202.242.80/

The application URL depends on the EC2 instance
running with its current public IP address.

## Conclusion

Successfully implemented an automated CI/CD pipeline
with containerization, security scanning, versioned
image publishing, automated deployment, health checks
and isolated rollback validation.

## Author

Satya Prakash

GUVI - DevOps with AI

