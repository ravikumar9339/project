Application Deployment Project

Step 1: Create a EC2 instance in AWS console and connect with Ubuntu machine 
[ssh -i /path/to/your-key.pem ubuntu@your-instance-public-dns-or-ip]

Step 2: Install Docker in ubuntu
[sudo apt update && sudo apt upgrade -y
sudo apt install git docker.io unzip -y
sudo usermod -aG docker $USER
newgrp docker]

Step 3: Install AWS CLI
[curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws configure  # Provide Access Key, Secret, Region (e.g., ap-south-1)]

Step 4: Install Kubectl
[curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/]

Step 5: Install EKSctl
[curl --silent --location "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin]

Step 6: Clone the GitHub repo

[git clone https://github.com/ravikumar9339/Brain-Tasks-App.git
cd Brain-Tasks-App]

Step 7: Create Dockerfile

[nano Dockerfile]

inside
[# Use nginx to serve static files
FROM nginx:alpine
COPY dist/ /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
]
save and exit

Run the commends:
[docker build -t brain-tasks-app .
docker run -d -p 80:80 brain-tasks-app
]

Test in Browser:
http://<your-ec2-ip>

Step 7:

Create ECR repo:
[aws ecr create-repository --repository-name brain-tasks-app]

Get login password & tag:
[aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.ap-south-1.amazonaws.com

docker tag brain-tasks-app <account-id>.dkr.ecr.ap-south-1.amazonaws.com/brain-tasks-app
docker push <account-id>.dkr.ecr.ap-south-1.amazonaws.com/brain-tasks-app
]

Step 8:

Create EKS Cluster:
[eksctl create cluster --name brain-cluster --region ap-south-1 --nodes 2
kubectl get nodes]

Step 9:

Kubernetes Deployment Files (Create deployment.yaml file)
[nano deployment.yaml]

inside:
[apiVersion: apps/v1
kind: Deployment
metadata:
  name: brain-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: brain
  template:
    metadata:
      labels:
        app: brain
    spec:
      containers:
      - name: brain
        image: <your-ecr-uri>/brain-tasks-app
        ports:
        - containerPort: 80
]

Create Service.yaml file:
[nano service.yaml]
inside:
[apiVersion: v1
kind: Service
metadata:
  name: brain-service
spec:
  type: LoadBalancer
  selector:
    app: brain
  ports:
    - port: 80
      targetPort: 80
]

Apply:

[kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get svc  # copy LoadBalancer DNS]

Step 10:

CodeBuild Setup (create buildspec.yml file)
[nano buildspec.yml]
inside:
[version: 0.2

phases:
  pre_build:
    commands:
      - echo Logging in to Amazon ECR...
      - aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <your-ecr-url>
  build:
    commands:
      - echo Build started on `date`
      - docker build -t brain-tasks-app .
      - docker tag brain-tasks-app <your-ecr-url>/brain-tasks-app
  post_build:
    commands:
      - docker push <your-ecr-url>/brain-tasks-app
artifacts:
  files:
    - deployment.yaml
    - service.yaml
]

Step 11:
CodeDeploy Setup (Create appspec.yml file)
[nano appspec.yml]
inside:
[version: 0.0
Resources:
  - myK8sDeployment:
      Type: AWS::EKS::Manifest
      Properties:
        ClusterName: brain-cluster
        RoleArn: arn:aws:iam::<account-id>:role/CodeDeployRole
        ManifestPaths:
          - deployment.yaml
          - service.yaml
]

Step 12:

Push it all the files to GitHub repository:
[git add Dockerfile appspec.yml buildspec.yml deployment.yaml service.yaml
git commit -m "Add deployment and build files"
git push origin main
]

Step 13:

Open the AWS console -> search (code build) -> create code build 
buildspec section:
use builddpec file (buildspec.yml) 
Start Build

Note: prerequist (Make a IAM Role permission for codebuild)

Step 14:

Open the AWS console -> search (code pipeline) -> create new pipeline -> build custom pipeline -> connect with GitHub repo -> start execution

Note: prerequist (Make a IAM Role permission for codepipeline)

Step 15: For Monitoring

Open the AWS console -> search (code build) -> build history -> click code build that we created -> click logs - view entire logs

we can see log which is(date time, containers creation)



