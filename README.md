Automated CI/CD Deployment Using Jenkins, Ansible & Docker

Project Overview

This project demonstrates an automated CI/CD deployment workflow using Jenkins, Ansible and Docker in a Linux environment.

The application is built as a Docker image and deployed automatically through an Ansible playbook executed by a Jenkins pipeline.

Technologies Used

- Linux Ubuntu (WSL2)
- Jenkins
- Ansible
- Docker
- Docker Compose
- Nginx
- Git & GitHub
- CI/CD Pipeline

Project Architecture

GitHub → Jenkins → Ansible → Docker → Nginx Application

Project Structure

jenkins-ansible-docker-cicd/
│
├── app/
│   ├── Dockerfile
│   └── index.html
│
├── jenkins/
│   └── Dockerfile
│
├── ansible/
│   └── deploy.yml
│
├── Jenkinsfile
├── docker-compose.yml
├── .gitignore
└── README.md

Project Workflow

1. Source Code Management

Application source code is maintained in GitHub.

2. Jenkins Pipeline

Jenkins retrieves the source code and executes the CI/CD pipeline.

3. Ansible Automation

Ansible validates the deployment playbook, builds the Docker image and manages the application container.

4. Docker Deployment

Docker runs the application inside an Nginx container.

5. Deployment Verification

The pipeline checks the running container and verifies the application response.

Jenkins Pipeline Stages

1. Checkout
2. Ansible Validation
3. Build and Deploy
4. Verify Deployment

Ansible Automation

The Ansible playbook performs:

- Docker image building
- Container deployment
- Container recreation
- Application deployment automation

Application Access

Jenkins Dashboard: http://localhost:8080

Deployed Application: http://localhost:8081

How to Run

Step 1: Clone Repository

git clone https://github.com/tehzimkhan09-cell/jenkins-ansible-docker-cicd.git

cd jenkins-ansible-docker-cicd

Step 2: Start Jenkins

docker compose up -d --build

Step 3: Configure Jenkins

- Open Jenkins dashboard.
- Create a Pipeline job.
- Select Pipeline script from SCM.
- Select Git.
- Add your GitHub repository URL.
- Set branch to "*/main".
- Set script path to "jenkinsfile".

Step 4: Run Pipeline

Click Build Now in Jenkins.

Step 5: Verify Deployment

Open:

http://localhost:8081

Expected Result

The application should be successfully deployed using the automated Jenkins, Ansible and Docker workflow.

## Project Screenshots

### 01 Jenkins Pipline
![01 Jenkins Pipeline](screenshots/01-jenkins-pipeline.png)

### 02 Ansible Deployment
![02 Ansible Deployment](screenshots/02-ansible-deployment.png)

### 03 Docker Container 
![03 Docker Container](screenshots/03-docker-container.png)

### 04 Application Deployment
![04 Deployed Application](screenshots/04-deployed-application.png)

Skills Demonstrated

- CI/CD pipeline fundamentals
- Jenkins pipeline automation
- Ansible playbook creation
- Docker image and container management
- Linux administration
- Git version control
- Application deployment
- Deployment troubleshooting

Author

Tehzim Khan
https://github.com/tehzimkhan09-cell
