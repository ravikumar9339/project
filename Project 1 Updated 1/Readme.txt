Launch EC2 (Ubuntu)
1. [# Update
sudo apt-get update -y

# Docker
sudo apt-get install -y docker.io
sudo usermod -aG docker $USER
newgrp docker

# Git, unzip, jq, curl
sudo apt-get install -y git unzip jq curl

# AWS CLI v2
curl -sSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip -q awscliv2.zip
sudo ./aws/install

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# eksctl
curl -sSL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$( uname -s )_amd64.tar.gz" | sudo tar xz -C /usr/local/bin

# Confirm
aws --version; kubectl version --client=true --output=yaml; eksctl version
]

[aws configure]

2. Create ECR repository
[aws ecr create-repository --repository-name brain-tasks-app --region us-east-1
]

3. Clone repo
[git clone https://github.com/<your-account>/<your-repo>.git
cd <your-repo>
]

4. Create Dockerfile at the repo root:

[# Use NGINX from Amazon ECR Public to avoid DockerHub rate limits
FROM public.ecr.aws/nginx/nginx:alpine
COPY dist/ /usr/share/nginx/html
EXPOSE 80
CMD ["nginx","-g","daemon off;"] ]

5. Build locally once and push to ECR (sanity check)
[ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=us-east-1
REPO=brain-tasks-app
ECR_URI=$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/$REPO
IMAGE_TAG=v1

aws ecr get-login-password --region $REGION | docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com

docker build -t $REPO:$IMAGE_TAG .
docker tag  $REPO:$IMAGE_TAG $ECR_URI:$IMAGE_TAG
docker push $ECR_URI:$IMAGE_TAG
]

6. Create an EKS cluster
[eksctl create cluster --name brain-cluster --region us-east-1 --nodes 2
aws eks update-kubeconfig --name brain-cluster --region us-east-1
kubectl get nodes
]

7. Kubernetes manifests

Create deployment.yaml:

[apiVersion: apps/v1
kind: Deployment
metadata:
  name: brain-deploy
  labels:
    app: brain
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
        - name: brain-container
          image: ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/brain-tasks-app:v1 # replaced in CI/CD later
          ports:
            - containerPort: 80 ]

8. Create service.yaml:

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
      targetPort: 80 ]

Apply once to verify:

[ kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get svc brain-service -o wide ]

9. IAM for CI/CD
9.1 CodeBuild service role

Create a role codebuild-brain-role (IAM → Roles → Create role → CodeBuild).
Attach these policies:

AmazonEC2ContainerRegistryPowerUser (or scoped ECR CRUD),

CloudWatchLogsFullAccess (or scoped logs),

AmazonS3FullAccess (for artifacts; scope if you use an artifacts bucket),

SecretsManagerReadWrite (or at least GetSecretValue for your GitHub connection secret),

An inline policy to talk to your EKS cluster:
[{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["eks:DescribeCluster","eks:ListClusters"], "Resource": "*" }
  ]
}
]

9.2 CodePipeline service role

Create role codepipeline-brain-role (service: CodePipeline).
Attach:

AWSCodePipelineFullAccess (or scope it),

CloudWatchLogsFullAccess

AmazonS3FullAccess (artifacts)

and allow it to start CodeBuild builds (AWSCodeBuildDeveloperAccess or scoped).

(You can scope these later; this is to move fast and unblock.)

10. buildspec.yml (for static files in dist/)
[version: 0.2

phases:
  install:
    commands:
      - echo "Skipping npm install because only static files exist."

  build:
    commands:
      - echo "No build step required. Using prebuilt dist/ files."

artifacts:
  files:
    - '**/*'
  base-directory: dist
  discard-paths: no ]

11. Create CodeBuild (Build & Deploy in one project)

Console → CodeBuild → Create build project

Name: brain-tasks-build

Source: GitHub (your repo)

Environment: Managed image, Amazon Linux 2, small

Privileged: ON

Service role: codebuild-brain-role

Buildspec: use the file in source (buildspec.yml)

Create.

 press Start build once to confirm it ends with:

image pushed,

rollout completed,

and it prints the LoadBalancer DNS.

12. Create CodePipeline (Source → Build)

Console → CodePipeline → Create pipeline

Name: brain-pipeline

Service role: codepipeline-brain-role

Source stage: GitHub (use connection), your repo & branch

Build stage: select your brain-tasks-build project

(Optional) Add a separate “Deploy” stage as another CodeBuild action if you want distinct build/deploy; the single-project approach above already does both.

If you get an error like “Service role does not have permissions to create CloudWatch log streams”, attach logs:CreateLogGroup, logs:CreateLogStream, logs:PutLogEvents to the pipeline service role.

Run the pipeline. On success you should see in build logs:

kubectl rollout status … succeeded

a final line echoing the LoadBalancer DNS.

13. Where to see the Load Balancer

Quick: kubectl get svc brain-service -o wide

Just DNS:
kubectl get svc brain-service -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'; echo

ELBv2 ARN (NLB/ALB created):

[ DNS=$(kubectl get svc brain-service -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
aws elbv2 describe-load-balancers --names "$DNS" || true ]

14. Add CodeDeploy for EKS
[# Create CodeDeploy application for Kubernetes
aws deploy create-application \
  --application-name brain-eks-app \
  --compute-platform Kubernetes \
  --region us-east-1

# Service role for CodeDeploy (minimal)
# Create role "CodeDeployEKSRole" (service: CodeDeploy) and attach an inline policy that allows eks:DescribeCluster and S3 read as you had.

# Create deployment group targeting your EKS Service
aws deploy create-deployment-group \
  --application-name brain-eks-app \
  --deployment-group-name brain-eks-dg \
  --service-role-arn arn:aws:iam::${ACCOUNT_ID}:role/CodeDeployEKSRole \
  --eks-services "brain-cluster:default:brain-service" \
  --region us-east-1
]

15. [ kubectl get svc ]

