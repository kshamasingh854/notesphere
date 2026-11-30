# GitHub Actions CI/CD – NoteSphere Project

## 1. Overview

I implemented a CI/CD pipeline using GitHub Actions to automate the build, Docker image creation, Docker Hub push, and Kubernetes deployment 
of my NoteSphere application.

For this project, I configured a **self-hosted GitHub Actions runner** on my AlmaLinux Kubernetes worker node.

Whenever I push code to the `main` branch of my GitHub repository, GitHub Actions automatically starts the pipeline.

### Tools Used

- GitHub – Source code management
- GitHub Actions – CI/CD automation
- Self-hosted Runner – Executes pipeline jobs
- AlmaLinux 9 – Runner operating system
- Java 21 – Application runtime
- Maven – Build and test
- Docker – Containerization
- Docker Hub – Docker image repository
- Kubernetes – Application deployment
- kubectl – Kubernetes cluster management

---

## 2. Project Architecture

The GitHub Actions CI/CD workflow follows this process:

```text
Developer
    |
    v
GitHub Repository
    |
    | Push code to main
    v
GitHub Actions Workflow
    |
    v
Self-Hosted Runner
(AlmaLinux Worker Node)
    |
    |-- Checkout Source Code
    |
    |-- Maven Build and Test
    |
    |-- Docker Build
    |
    |-- Docker Login
    |
    |-- Docker Image Push
    |
    v
Docker Hub
    |
    v
Kubernetes Cluster
    |
    |-- Kubernetes Authentication
    |
    |-- Update Deployment
    |
    |-- Verify Rollout
    |
    v
NoteSphere Application
    |
    v
Access Through Web Browser
```

---

## 3. GitHub Repository

Repository:

https://github.com/kshamasingh854/notesphere

Docker Hub Image:

https://hub.docker.com/r/kshamasingh854/notesphere

Branch used: `main`

---

## 4. Self-Hosted Runner Configuration

Instead of using GitHub-hosted runners, I configured my own self-hosted runner on my AlmaLinux Kubernetes worker node.

### Runner Details

| Configuration | Value |
|---|---|
| Runner Name | worker1 |
| Operating System | AlmaLinux 9 |
| Runner User | actions |
| Runner Directory | /opt/actions-runner |
| Runner Type | Self-hosted |
| Labels | self-hosted, Linux, X64 |

### Software Installed on Worker Node

- Java 21
- Maven 3.9.9
- Docker
- kubectl
- Git

### Runner Setup

Created a separate Linux user:

```bash
useradd actions
```

Created the runner directory:

```bash
mkdir -p /opt/actions-runner
chown -R actions:actions /opt/actions-runner
```

Downloaded and configured the GitHub Actions runner from the GitHub repository settings.

Started the runner as a systemd service:

```bash
./svc.sh install actions
./svc.sh start
```

Verified runner status:

```bash
./svc.sh status
```

The runner successfully connected to GitHub and started listening for jobs.

---

## 5. Docker Hub Configuration

Created a Docker Hub access token with Read and Write permissions.

Configured the following GitHub repository secrets:

| Secret Name | Purpose |
|---|---|
| DOCKERHUB_USERNAME | Docker Hub username |
| DOCKERHUB_TOKEN | Docker Hub access token |

These secrets allow GitHub Actions to authenticate with Docker Hub without storing credentials directly in the workflow file.

---

## 6. Kubernetes Authentication

To allow GitHub Actions to deploy the application, I created a dedicated Kubernetes ServiceAccount.

ServiceAccount:

`github-actions-deployer`

Namespace:

`default`

Created Kubernetes Role and RoleBinding to provide the required deployment permissions.

The permissions allow the pipeline to access and update Kubernetes deployments and check application status.

Generated a Kubernetes kubeconfig using the ServiceAccount credentials.

Stored the encoded kubeconfig in GitHub repository secrets.

Secret name:

`KUBECONFIG_BASE64`

This allows GitHub Actions to authenticate with the Kubernetes API server securely.

**Note:** Never upload your actual kubeconfig, bearer token, or secret values to GitHub or include them in this README.

---

## 7. GitHub Repository Secrets

Configured the following three repository secrets:

| Secret | Description |
|---|---|
| DOCKERHUB_USERNAME | Docker Hub username |
| DOCKERHUB_TOKEN | Docker Hub access token |
| KUBECONFIG_BASE64 | Encoded Kubernetes configuration |

Location:

GitHub Repository → Settings → Secrets and variables → Actions.

---

## 8. GitHub Actions Workflow

Created the workflow file:

`.github/workflows/deploy.yml`

The workflow automatically triggers when code is pushed to the `main` branch.

It can also be started manually using the `workflow_dispatch` option.

### Pipeline Stages

**Stage 1 – Checkout Source Code**

Downloads the latest source code from the GitHub repository.

**Stage 2 – Maven Build and Test**

Runs the following command:

```bash
mvn -B clean verify
```

This compiles the Java application and executes the available tests.

**Stage 3 – Docker Hub Login**

Authenticates with Docker Hub using GitHub repository secrets.

**Stage 4 – Docker Build and Push**

Builds the Docker image and assigns a unique GitHub Actions run number as its tag.

Example:

```text
kshamasingh854/notesphere:3
```

Also tags and pushes the `latest` image.

**Stage 5 – Kubernetes Configuration**

Decodes the Kubernetes configuration stored in GitHub secrets and configures kubectl authentication.

**Stage 6 – Kubernetes Deployment**

Updates the existing NoteSphere deployment using:

```bash
kubectl set image deployment/notesphere \
notesphere=kshamasingh854/notesphere:3 \
-n default
```

The actual workflow uses the current GitHub Actions run number instead of a fixed tag.

**Stage 7 – Deployment Verification**

Checks whether the Kubernetes deployment has completed successfully.

```bash
kubectl rollout status deployment/notesphere \
-n default --timeout=180s
```

Also checks the Kubernetes pods and services.

---

## 9. Kubernetes Deployment Details

| Configuration | Value |
|---|---|
| Application Name | notesphere |
| Deployment Name | notesphere |
| Namespace | default |
| Container Name | notesphere |
| Docker Image | kshamasingh854/notesphere |
| Container Port | 8000 |
| Service Name | notesphere-service |
| Service Type | NodePort |
| NodePort | 30081 |
| Database | MySQL |
| Database Service | db-cont |

### Application Access

The application is deployed on the Kubernetes worker node.

Application URL:

http://192.168.2.238:30081

The application was tested successfully and returned:

```text
HTTP/1.1 200
```

---

## 10. How to Run the Pipeline

1. Make changes to the NoteSphere application source code.
2. Commit the changes.
3. Push the code to the `main` branch.
4. GitHub Actions automatically triggers the workflow.
5. The self-hosted runner receives the job.
6. Maven builds and tests the application.
7. Docker builds the image and pushes it to Docker Hub.
8. GitHub Actions connects to Kubernetes.
9. Kubernetes updates the NoteSphere deployment.
10. The workflow verifies the deployment status.

To check pipeline execution:

GitHub Repository → Actions → NoteSphere CI/CD Pipeline.

---

## 11. Project Screenshots

Add your actual screenshots below to demonstrate the complete CI/CD process.

### 1. GitHub Actions Workflow

Shows the workflow execution and successful pipeline.

![GitHub Actions Workflow](screenshots/github-actions-workflow.png)

### 2. Self-Hosted Runner

Shows the runner connected to GitHub and listening for jobs.

![Self Hosted Runner](screenshots/self-hosted-runner.png)

### 3. Maven Build

Shows the successful Maven build and test execution.

![Maven Build](screenshots/maven-build.png)

### 4. Docker Hub Image

Shows the NoteSphere Docker image pushed to Docker Hub.

![Docker Hub Image](screenshots/dockerhub-image.png)

### 5. Kubernetes Deployment

Shows the NoteSphere deployment and running pods.

![Kubernetes Deployment](screenshots/kubernetes-deployment.png)

### 6. Application Running in Browser

Shows the NoteSphere application accessible through the Kubernetes NodePort.

![NoteSphere Application](screenshots/notesphere-application.png)

---

## 12. Final Result

Successfully implemented GitHub Actions CI/CD using a self-hosted runner.

The pipeline automates:

- Source code checkout
- Java application build and testing
- Docker image creation
- Docker Hub image push
- Kubernetes authentication
- Application deployment
- Deployment verification

**Final Outcome:** Whenever new code is pushed to the main branch, GitHub Actions automatically builds the application, creates and pushes a Docker image, and deploys the updated application to my Kubernetes cluster.

This project helped me gain practical experience with CI/CD automation, self-hosted runners, Docker, Docker Hub, Kubernetes, and deployment management.
