# AWS ECS Fargate Deployment using Amazon ECR and CloudFormation

## Project Overview

This is a beginner-friendly AWS DevOps practice project demonstrating how to deploy a simple web application using **Amazon ECS Fargate, Amazon ECR, Docker, and AWS CloudFormation**.

The application is a basic HTML webpage served using an Nginx Docker container. The Docker image is built locally, pushed to Amazon ECR, and deployed to Amazon ECS Fargate.

The AWS infrastructure is created and managed using a CloudFormation template.

## Architecture

```text
        Local Machine
             |
             |
       Docker Build
             |
             v
       Custom Docker Image
             |
             v
       Amazon ECR
             |
             | Pull Image
             v
       Amazon ECS
        Fargate Cluster
             |
             v
        ECS Service
             |
             v
       Running Container
          (Nginx)
             |
             v
       Simple HTML Page
             |
             v
        Web Browser
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon ECR | Stores the custom Docker image |
| Amazon ECS | Manages container deployment |
| AWS Fargate | Runs containers without managing EC2 instances |
| AWS CloudFormation | Creates AWS infrastructure using YAML |
| AWS IAM | Provides ECS task execution and task roles |
| Amazon CloudWatch | Stores container logs |
| Amazon VPC | Provides networking for the ECS task |
| Security Group | Controls inbound HTTP access |

## Project Structure

```text
aws-ecs-cloudformation-project/
│
├── ecs-cft.yaml
├── Dockerfile
├── index.html
├── screenshots/
└── README.md
```

## Implementation Steps

### 1. Create AWS Infrastructure using CloudFormation

Created a CloudFormation template (`ecs-cft.yaml`) to provision the required AWS resources.

The template creates:

- ECR repository
- ECS Fargate cluster
- ECS task execution role
- ECS task role
- Security group
- CloudWatch log group
- ECS task definition
- ECS service

The template accepts parameters such as VPC ID, public subnet ID, public IP address and Docker image URI.

### 2. Create Docker Image

Created a simple HTML webpage and used Nginx as the web server.

**Dockerfile:**

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

### 3. Build Docker Image

Build the custom Docker image:

```bash
docker build -t ecs-practice .
```

Tag the image for Amazon ECR:

```bash
docker tag ecs-practice:latest \
AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/ecs-practice-repo:v1
```

### 4. Push Image to Amazon ECR

Authenticate Docker with Amazon ECR:

```bash
aws ecr get-login-password --region us-east-1 | \
docker login --username AWS --password-stdin \
AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com
```

Push the image:

```bash
docker push \
AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/ecs-practice-repo:v1
```

Replace `AWS_ACCOUNT_ID` with your AWS account ID.

### 5. Deploy Container using Amazon ECS Fargate

Updated the CloudFormation stack with the custom ECR image URI.

The ECS service uses the task definition to launch the Nginx container on AWS Fargate.

The container runs with:

- CPU: 256 (.25 vCPU)
- Memory: 512 MiB
- Container port: 80
- Desired task count: 1
- Launch type: Fargate

The task receives a public IP address, allowing HTTP access subject to the security group rules.

### 6. Verify Application

After successful deployment, accessed the application using the public IP address of the running ECS task.

**Application Output:**

```text
Welcome to My ECS Fargate Project!

Deployed using Amazon ECR and ECS

My first custom Docker image is running successfully.
```

## Screenshots

Screenshots of the deployment process and successful application execution are included in the `screenshots/` directory.

They demonstrate:

1. Application running in the browser.
2. Docker image stored in Amazon ECR.
3. ECS cluster and service status.
4. Running ECS task configuration.
5. CloudFormation stack deployment status.

## Key Learnings

Through this project, I learned:

- How to create Docker images using a Dockerfile.
- How to push custom Docker images to Amazon ECR.
- How to deploy containers using Amazon ECS Fargate.
- How to create AWS infrastructure using CloudFormation.
- How ECS task definitions and services work.
- How IAM roles are used for ECS tasks.
- How to configure security groups and networking.
- How to verify container deployment and application availability.

## Cleanup

To avoid unnecessary AWS charges, delete the demo resources after completing the practice.

Before deleting the CloudFormation stack, delete the images stored in the ECR repository, as the repository may not be deleted while it contains images.

Then delete the stack:

```bash
aws cloudformation delete-stack \
--stack-name ECS-Practice \
--region us-east-1
```

## Project Status

**Successfully deployed and verified.**

This project was created for hands-on learning and practice with AWS container services and Infrastructure as Code.

---

**Technologies:** AWS | Docker | Amazon ECR | Amazon ECS | AWS Fargate | CloudFormation | Nginx | HTML
