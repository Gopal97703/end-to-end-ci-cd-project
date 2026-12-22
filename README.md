# End-to-End CI/CD Pipeline using Jenkins, Docker & SonarQube

## Project Overview

This project demonstrates the implementation of an End-to-End CI/CD Pipeline using Jenkins to automate the application build, testing, code quality analysis, Docker image creation, and deployment manifest updates.

The pipeline automates the software delivery process by integrating multiple DevOps tools and reducing manual intervention.

## Technologies Used

- **Git & GitHub:** Source code management and version control.
- **Jenkins:** Continuous Integration and Continuous Delivery automation.
- **Maven:** Application build and testing.
- **SonarQube:** Static code analysis and code quality checks.
- **Docker:** Containerization of the application.
- **Docker Hub:** Storing and managing Docker images.
- **Kubernetes:** Application deployment manifests.
- **Argo CD:** GitOps-based continuous deployment integration.

## CI/CD Pipeline Workflow

The pipeline consists of the following stages:

### 1. Git Checkout
- Jenkins fetches the source code from the GitHub repository.
- Checks out the master branch.

### 2. Build and Test
- Uses Maven to build the application.
- Executes `mvn clean package`.
- Generates the application JAR file.

### 3. Code Quality Analysis
- Integrates SonarQube with Jenkins.
- Performs static code analysis.
- Analyzes code quality and potential issues.

### 4. Docker Build and Push
- Builds a Docker image using the Dockerfile.
- Tags the image with the Jenkins BUILD_NUMBER.
- Authenticates with Docker Hub using Jenkins credentials.
- Pushes the Docker image to Docker Hub.

### 5. Update Kubernetes Deployment Manifest
- Updates the Docker image tag in `deployment.yml`.
- Uses the Jenkins BUILD_NUMBER as the new image tag.
- Commits and pushes the updated manifest to GitHub.

### 6. GitOps Deployment Integration
- Argo CD monitors the Git repository for manifest changes.
- Detects the updated deployment configuration.
- Synchronizes the Kubernetes cluster with the desired application state when auto-sync or manual sync is configured.

## CI/CD Pipeline Architecture



![Jenkins Pipeline](images/Screenshot%202026-12-20%20231039.png)

## 1. Project Screenshots

### 2.  SonarQube Code Analysis


![SonarQube Dashboard](images/Screenshot%202026-12-20%20233902.png)

### 3.  Argo CD Dashboard


![Argo CD Dashboard](images/Screenshot%202026-12-20%20234215.png)


### 5. EC2 for jenkins and k8s



![Additional Screenshot](images/Screenshot%202026-12-20%20234909.png)

## Key Highlights

- Automated CI/CD pipeline using Jenkins Declarative Pipeline.
- Integrated Maven for application build and testing.
- Integrated SonarQube for static code analysis.
- Automated Docker image build and push to Docker Hub.
- Implemented dynamic Docker image tagging using Jenkins BUILD_NUMBER.
- Automated Kubernetes deployment manifest updates.
- Integrated GitOps deployment workflow using Argo CD.

## Conclusion

This project helped me understand how different DevOps tools work together to automate the software delivery lifecycle.

It demonstrates practical implementation of CI/CD concepts, containerization, code quality analysis, version control, and GitOps-based deployment.

## Author

**Gopal Tiwari**

GitHub: https://github.com/Gopal97703

LinkedIn: https://linkedin.com/in/gopal-tiwari-6bbaa4256
