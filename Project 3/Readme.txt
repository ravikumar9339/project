Application Deployment Project

1. Create a EC2 instance in AWS console and connect with Ubuntu machine 
[ssh -i /path/to/your-key.pem ubuntu@your-instance-public-dns-or-ip]

2. [# Update packages
sudo apt update -y && sudo apt upgrade -y

# Install Docker
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu

# Install Docker Compose
sudo apt install docker-compose -y

# Install Git
sudo apt install git -y

# Install AWS CLI
sudo apt install unzip curl -y
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version ]

3. clone the repo
[git clone https://github.com/ravikumar9339/devops-build.git
cd devops-build/build]

4. create Dockerfile [nano Dockerfile]
[FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
]
5. create docker-compose.yml [nano docker-compose.yml]
[version: '3'
services:
  react-app:
    build: .
    ports:
      - "80:80"
]
6. Create build.sh [nano build.sh]
[#!/bin/bash
docker build -t react-app:latest .
]
7. Create deploy.sh [nano deploy.sh]
[#!/bin/bash
docker run -d -p 80:80 react-app:latest
]
8. make it executable
[chmod +x build.sh deploy.sh
]
9. Initialize Git repo
[git init
git checkout -b dev
]
10.Add .dockerignore and .gitignore
[nano .dockerignore] = [node_modules
*.log
.git
]
[nano .gitignore
] = [node_modules
*.log
.env
]
10. Push code to GitHub
[git remote add origin ravikumar9339
git add .
git commit -m "Initial commit with Dockerfile and scripts"
git push origin dev
]
11. docker login in ubuntu
[docker login] and create a repo

12. install Jenkins
[
sudo apt install openjdk-11-jre -y
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update -y
sudo apt install jenkins -y
sudo systemctl start jenkins
sudo systemctl enable jenkins
]
Open Jenkins: http://<EC2-Public-IP>:8080
Get admin password: [sudo cat /var/lib/jenkins/secrets/initialAdminPassword]
and install in plugins and make it dashboard in browser

13. Configure Jenkins jobs
Manage Jenkins → Plugins → Available plugins
Install:

Git plugin (to pull code from GitHub)

Docker Pipeline (to work with Docker)

Pipeline (to run pipeline jobs)

14. Go to Manage Jenkins → Credentials → Global → Add Credentials

For GitHub (if repo is private):

Username: your GitHub username

Password/Token: GitHub Personal Access Token

For Docker Hub:

Username: your Docker Hub username

Password: your Docker Hub password

15. Create Job for Dev Branch

Go to Jenkins Dashboard → New Item

Enter name: dev-branch-job

Choose Pipeline → OK

In Pipeline section, choose Pipeline script and paste this:
[pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')  // ID from Jenkins credentials
        DOCKER_REPO = "your-dockerhub-username/react-app-dev"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'dev', url: 'https://github.com/<your-username>/devops-build.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_REPO:latest ./build'
            }
        }

        stage('Push to Docker Hub (Dev)') {
            steps {
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker push $DOCKER_REPO:latest'
            }
        }
    }
}
]

Replace your-dockerhub-username with your Docker Hub username.
Replace dockerhub-creds with the ID of the credentials you created in Jenkins.

16. Create Job for Master Branch

Jenkins Dashboard → New Item → name: master-branch-job

Choose Pipeline → OK

Paste this script: [
pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        DOCKER_REPO = "your-dockerhub-username/react-app-prod"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'master', url: 'https://github.com/<your-username>/devops-build.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_REPO:latest ./build'
            }
        }

        stage('Push to Docker Hub (Prod)') {
            steps {
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker push $DOCKER_REPO:latest'
            }
        }
    }
}
]

17. final Jenkinsfile
[pipeline {
    agent any

    environment {
        DOCKERHUB = credentials('dockerhub-creds')   // Your Docker Hub creds stored in Jenkins
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: "${env.BRANCH_NAME}",
                    credentialsId: 'github-creds',   // Your GitHub creds stored in Jenkins
                    url: 'https://github.com/ravikumar9339/devops-build.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'dev') {
                        IMAGE_NAME = "ravimccullum/devops-build:dev-${BUILD_NUMBER}"
                    } else if (env.BRANCH_NAME == 'master') {
                        IMAGE_NAME = "ravimccullum/devops-build:prod-${BUILD_NUMBER}"
                    } else {
                        error("This pipeline only supports dev and master branches!")
                    }
                    sh "docker build -t ${IMAGE_NAME} ."
                }
            }
        }

        stage('Login to DockerHub') {
            steps {
                sh "echo ${DOCKERHUB_PSW} | docker login -u ${DOCKERHUB_USR} --password-stdin"
            }
        }

        stage('Push Docker Image') {
            steps {
                sh "docker push ${IMAGE_NAME}"
            }
        }
    }
}
]

18. nano deploy.sh
[#!/bin/bash

# Variables
IMAGE_NAME="ravimccullum/devops-build"
IMAGE_TAG="dev-7"   # change to latest build tag from Jenkins

# Stop old container (if running)
docker stop react-app || true
docker rm react-app || true

# Pull latest image
docker pull $IMAGE_NAME:$IMAGE_TAG

# Run new container
docker run -d -p 80:80 --name react-app $IMAGE_NAME:$IMAGE_TAG
]
19. test i browser
http://<EC2-Public-IP>
20. monitoring nano docker-compose.yml
[version: "3.8"

services:
  react-app:
    image: ravimccullum/devops-build:dev-7
    ports:
      - "80:80"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3
]
[docker-compose up -d
]
[docker ps
]

