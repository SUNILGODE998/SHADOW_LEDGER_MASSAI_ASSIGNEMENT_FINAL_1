# AWS Deployment Guide - Shadow Ledger System

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Architecture Overview](#architecture-overview)
3. [Deployment Steps](#deployment-steps)
    - [Build Docker Image Locally](#1-build-docker-image-locally)
    - [Push to Amazon ECR](#2-push-to-amazon-ecr)
    - [Launch EC2 Instance](#3-launch-ec2-instance)
    - [Connect to EC2 and Install Docker](#4-connect-to-ec2-and-install-docker)
    - [Run Container on EC2](#5-run-container-on-ec2)
    - [Verify Deployment](#6-verify-deployment)
4. [Environment Variables Used](#environment-variables-used)
5. [Network Configuration](#network-configuration)
6. [Cost Estimation](#cost-estimation)
7. [Security Best Practices](#security-best-practices)
8. [Cleanup](#cleanup)

---

## Prerequisites
- AWS account with permissions for EC2, ECR, and VPC.
- AWS CLI installed and configured (`aws configure`).
- Docker installed on your local machine.
- Basic knowledge of SSH and Linux commands.
- (Optional) ngrok or similar tool if connecting to local services.

---

## Service Deployed: Shadow Ledger Service

For this demonstration, we deployed the Shadow Ledger Service to AWS EC2 to showcase cloud deployment capabilities.

## Architecture Overview

```
Internet → AWS EC2 (Shadow Ledger Service) → Local Kafka/PostgreSQL
                          ↓
                    Port 8082 (HTTP)
                    Docker Container
```

---

## Deployment Steps

### 1. Build Docker Image Locally

```bash
cd /Users/G.SUNIL/Downloads/FINAL_PROJECT_SHADOW_LEDGER_SERVICE/shadow-ledger-service
# Build the JAR
./mvnw clean package -DskipTests

# Build Docker image
docker build -t shadow-ledger-service:latest .

# Tag for ECR
docker tag shadow-ledger-service:latest \
  your_aws_account_id.dkr.ecr.us-east-1.amazonaws.com/shadow-ledger-service:latest
```

**Tip:** Replace `YOUR_AWS_ACCOUNT_ID` with your actual AWS account ID. **Repository names and tags must be all lowercase.**

### 2. Push to Amazon ECR

```bash
# Authenticate Docker to your ECR registry
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  your_aws_account_id.dkr.ecr.us-east-1.amazonaws.com

# Create ECR repository (if not exists)
aws ecr create-repository \
  --repository-name shadow-ledger-service \
  --region us-east-1

# Push image
docker push your_aws_account_id.dkr.ecr.us-east-1.amazonaws.com/shadow-ledger-service:latest
```

**Screenshot:** ECR Repository showing pushed image (see `outputs/ECR.png`)

### 3. Launch EC2 Instance

#### Instance Configuration
- **AMI**: Amazon Linux 2023
- **Instance Type**: t3.micro (1 vCPU, 1GB RAM) - Free tier eligible
- **Security Group**: 
  - Port 22 (SSH) - Your IP only
  - Port 8082 (HTTP) - 0.0.0.0/0 (for testing)
- **Storage**: 8GB gp3
- **Key Pair**: Create or use existing

```bash
# Create security group
aws ec2 create-security-group \
  --group-name shadow-ledger-sg \
  --description "Security group for Shadow Ledger Service"

# Allow SSH
aws ec2 authorize-security-group-ingress \
  --group-name shadow-ledger-sg \
  --protocol tcp --port 22 \
  --cidr YOUR_IP/32

# Allow HTTP on 8082
aws ec2 authorize-security-group-ingress \
  --group-name shadow-ledger-sg \
  --protocol tcp --port 8082 \
  --cidr 0.0.0.0/0

# Launch instance
aws ec2 run-instances \
  --image-id ami-0c02fb55a192e3127 \
  --instance-type t3.micro \
  --key-name YOUR_KEY_PAIR \
  --security-group-ids sg-xxxxx \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=shadow-ledger-service}]'
```

**Screenshot:** EC2 Console showing running instance (see `outputs/instance.png`)

### 4. Connect to EC2 and Install Docker

```bash
# SSH into EC2
ssh -i YOUR_KEY.pem ec2-user@YOUR_EC2_PUBLIC_IP

# Install Docker
sudo yum update -y
sudo yum install docker -y
sudo service docker start
sudo usermod -a -G docker ec2-user

# Install AWS CLI (already pre-installed on Amazon Linux 2023)
aws --version

# Logout and login again to apply docker group
exit
ssh -i YOUR_KEY.pem ec2-user@YOUR_EC2_PUBLIC_IP
```

**Tip:** If you get a permission error with Docker, make sure you re-login after adding your user to the docker group.

### 5. Run Container on EC2

```bash
# Login to ECR from EC2
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  your_aws_account_id.dkr.ecr.us-east-1.amazonaws.com

# Pull image
docker pull your_aws_account_id.dkr.ecr.us-east-1.amazonaws.com/shadow-ledger-service:latest

# Run container with environment variables
docker run -d \
  --name shadow-ledger-service \
  -p 8082:8082 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://YOUR_RDS_OR_LOCAL_IP:5432/postgres \
  -e SPRING_DATASOURCE_USERNAME=postgres \
  -e SPRING_DATASOURCE_PASSWORD=postgres \
  -e SPRING_KAFKA_BOOTSTRAP_SERVERS=YOUR_KAFKA_IP:9092 \
  your_aws_account_id.dkr.ecr.us-east-1.amazonaws.com/shadow-ledger-service:latest

# Check container status
docker ps

# View logs
docker logs -f shadow-ledger-service
```

**Tip:** Replace environment variable values as needed for your setup.

### 6. Verify Deployment

From your local machine:

```bash
# Test health endpoint
curl http://YOUR_EC2_PUBLIC_IP:8082/actuator/health

# Expected response:
# {"status":"UP"}

# Test shadow balance endpoint
curl http://YOUR_EC2_PUBLIC_IP:8082/accounts/A10/shadow-balance

# Expected response:
# {"accountId":"A10","balance":500.0,"lastEvent":"E1002"}
```

**Screenshot:** Successful API response from EC2-deployed service (see `outputs/Screenshot 2025-12-14 at 10.16.53 PM.png`)

---

## Environment Variables Used

| Variable | Value | Purpose |
|----------|-------|---------|
| SPRING_DATASOURCE_URL | jdbc:postgresql://HOST:5432/postgres | Database connection |
| SPRING_DATASOURCE_USERNAME | postgres | DB username |
| SPRING_DATASOURCE_PASSWORD | postgres | DB password |
| SPRING_KAFKA_BOOTSTRAP_SERVERS | HOST:9092 | Kafka broker address |

---

## Network Configuration

### Option 1: EC2 connects to local Kafka/PostgreSQL
- Use ngrok or similar tunneling service
- Or use public IP with proper security groups
- **Not recommended for production**

### Option 2: Use AWS-managed services (Production approach)
- Amazon RDS for PostgreSQL
- Amazon MSK for Kafka
- VPC with private subnets
- **Recommended but not required for this demonstration**

---

## Cost Estimation

**EC2 t3.micro (Free Tier)**:
- Free for 750 hours/month (first 12 months)
- After free tier: ~$0.0104/hour = ~$7.50/month

**ECR Storage**:
- First 500MB free
- After: $0.10/GB/month
- Estimated: ~$0.02/month

**Data Transfer**:
- First 100GB out free per month
- Minimal for testing

**Total**: $0 (within free tier) or ~$7.50/month after free tier

---

## Security Best Practices
- Restrict SSH (port 22) to your IP only.
- Use strong key pairs and never share private keys.
- Do not expose database/Kafka ports to the public internet.
- Use IAM roles for EC2 where possible.
- Regularly update your AMI and Docker images.

---

## Cleanup

To avoid ongoing charges, remember to delete resources when done:

```bash
# Terminate EC2 instance
aws ec2 terminate-instances --instance-ids YOUR_INSTANCE_ID

# Delete ECR repository
aws ecr delete-repository --repository-name shadow-ledger-service --force

# Delete security group
aws ec2 delete-security-group --group-name shadow-ledger-sg
```

---

**Troubleshooting Tips:**
- If Docker commands fail with permissions, re-login or use `sudo`.
- If you cannot connect to EC2, check your security group and key pair.
- For ECR authentication issues, ensure your AWS CLI is up to date and credentials are correct.

---

**End of Guide**
