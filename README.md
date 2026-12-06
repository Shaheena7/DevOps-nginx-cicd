# Automated CI/CD Pipeline for Containerized Nginx Web App

## Project Overview
This project automates building and pushing a Dockerized Nginx web application whenever code is pushed to the `main` branch using GitHub Actions.

## Architecture Flow
1. Developer pushes code to the `main` branch on GitHub.
2. GitHub Actions triggers an Ubuntu runner and checks out the code.
3. Authenticates securely with DockerHub using GitHub Encrypted Secrets.
4. Builds a lightweight `nginx:alpine` Docker image and pushes it to DockerHub tagged with `latest` and the commit SHA.

## Local Verification
```bash
docker build -t devops-nginx-app:v1 .
docker run -d -p 8080:80 devops-nginx-app:v1
curl http://localhost:8080
