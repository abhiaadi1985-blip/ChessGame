# Local Development & Scalable Deployment Guide

## Overview

This guide provides comprehensive instructions for running the chess game platform locally for development and testing, followed by a scalable deployment strategy that starts small and grows with your user base.

## Part 1: Local Development Setup

### Prerequisites

- **Docker & Docker Compose** (Latest versions)
- **Node.js 18+** and **npm**
- **Git** for version control
- **VS Code** (recommended) with extensions:
  - Docker
  - MongoDB for VS Code
  - PostgreSQL
  - Thunder Client (for API testing)

### Quick Start Local Development

```bash
# 1. Clone the repository
git clone <your-repository-url>
cd ChessGame

# 2. Start all services with Docker Compose
docker-compose -f docker-compose.local.yml up -d

# 3. Install dependencies
npm install

# 4. Start development servers
npm run dev
```

### Local Development Architecture

```mermaid
graph TB
    subgraph "Local Machine"
        subgraph "Docker Containers"
            POSTGRES[(PostgreSQL)]
            MONGO[(MongoDB)]
            REDIS[(Redis)]
        end
        
        subgraph "Node.js Services"
            API[API Server :8080]
            GAME[Game Service :8081]
            WS[WebSocket Server :8082]
            AUTH[Auth Service :8083]
        end
        
        subgraph "Frontend"
            REACT[React Dev Server :3000]
        end
    end
    
    REACT --> API
    REACT --> WS
    API --> POSTGRES
    API --> MONGO
    API --> REDIS
    GAME --> POSTGRES
    GAME --> REDIS
    AUTH --> POSTGRES
    AUTH --> REDIS
```

## Part 2: Local Docker Compose Configuration

### docker-compose.local.yml
```yaml
version: '3.8'

services:
  # Databases
  postgres:
    image: postgres:15-alpine
    container_name: chess-postgres-local
    environment:
      POSTGRES_DB: chessgame_local
      POSTGRES_USER: chessuser
      POSTGRES_PASSWORD: chesspass123
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./database/init:/docker-entrypoint-initdb.d
    networks:
      - chess-network

  mongodb:
    image: mongo:7.0
    container_name: chess-mongo-local
    environment:
      MONGO_INITDB_ROOT_USERNAME: chessuser
      MONGO_INITDB_ROOT_PASSWORD: chesspass123
      MONGO_INITDB_DATABASE: chessgame_local
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db
    networks:
      - chess-network

  redis:
    image: redis:7.0-alpine
    container_name: chess-redis-local
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - chess-network

  # Backend Services (for local development without containers)
  # You can run these locally with npm run dev

volumes:
  postgres_data:
  mongo_data:
  redis_data:

networks:
  chess-network:
    driver: bridge
```

### Environment Configuration

#### .env.local
```bash
# Database Configuration
DATABASE_URL=postgresql://chessuser:chesspass123@localhost:5432/chessgame_local
MONGODB_URL=mongodb://chessuser:chesspass123@localhost:27017/chessgame_local
REDIS_URL=redis://localhost:6379

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-for-local-development
JWT_REFRESH_SECRET=your-super-secret-refresh-key-for-local-development
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Server Configuration
PORT=8080
NODE_ENV=development

# CORS Configuration
CORS_ORIGIN=http://localhost:3000

# Chess Engine Configuration
STOCKFISH_PATH=./engines/stockfish

# Email Configuration (for development)
EMAIL_SERVICE=mock
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_USER=
SMTP_PASS=

# File Upload Configuration
UPLOAD_DIR=./uploads
MAX_FILE_SIZE=10485760

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# WebSocket Configuration
WS_PORT=8082
WS_CORS_ORIGIN=http://localhost:3000

# Logging
LOG_LEVEL=debug
LOG_FORMAT=dev
```

## Part 3: Package.json Scripts

```json
{
  "scripts": {
    "dev": "concurrently \"npm run dev:api\" \"npm run dev:game\" \"npm run dev:ws\" \"npm run dev:auth\" \"npm run dev:frontend\"",
    "dev:api": "cd services/api && npm run dev",
    "dev:game": "cd services/game && npm run dev",
    "dev:ws": "cd services/websocket && npm run dev",
    "dev:auth": "cd services/auth && npm run dev",
    "dev:frontend": "cd frontend && npm start",
    "build": "npm run build:frontend && npm run build:services",
    "build:frontend": "cd frontend && npm run build",
    "build:services": "npm run build:api && npm run build:game && npm run build:ws && npm run build:auth",
    "build:api": "cd services/api && npm run build",
    "build:game": "cd services/game && npm run build",
    "build:ws": "cd services/websocket && npm run build",
    "build:auth": "cd services/auth && npm run build",
    "test": "npm run test:services && npm run test:frontend",
    "test:services": "npm run test:api && npm run test:game && npm run test:ws && npm run test:auth",
    "test:api": "cd services/api && npm test",
    "test:game": "cd services/game && npm test",
    "test:ws": "cd services/websocket && npm test",
    "test:auth": "cd services/auth && npm test",
    "test:frontend": "cd frontend && npm test",
    "lint": "npm run lint:services && npm run lint:frontend",
    "lint:services": "npm run lint:api && npm run lint:game && npm run lint:ws && npm run lint:auth",
    "lint:api": "cd services/api && npm run lint",
    "lint:game": "cd services/game && npm run lint",
    "lint:ws": "cd services/websocket && npm run lint",
    "lint:auth": "cd services/auth && npm run lint",
    "lint:frontend": "cd frontend && npm run lint",
    "docker:up": "docker-compose -f docker-compose.local.yml up -d",
    "docker:down": "docker-compose -f docker-compose.local.yml down",
    "docker:logs": "docker-compose -f docker-compose.local.yml logs -f",
    "setup:local": "npm install && npm run docker:up && sleep 10 && npm run setup:db",
    "setup:db": "cd database && npm run migrate && npm run seed"
  }
}
```

## Part 4: Scalable Deployment Strategy

### Phase-Based Scaling Approach

#### Phase 1: MVP Deployment (1-100 users)
**Cost**: ~$50-100/month

**Infrastructure**:
- **Single EC2 Instance**: t3.medium (2 vCPU, 4GB RAM)
- **Single RDS Instance**: db.t3.micro (1 vCPU, 1GB RAM)
- **Single Redis Instance**: cache.t3.micro
- **Application Load Balancer**: For SSL termination
- **S3 Bucket**: For static assets

**Deployment Options**:
1. **Docker on EC2**: Simple, cost-effective
2. **ECS Fargate**: Serverless, easier scaling
3. **Heroku**: Quick deployment, higher cost

#### Phase 2: Growth Scaling (100-1000 users)
**Cost**: ~$200-500/month

**Infrastructure**:
- **Auto Scaling Group**: 2-4 EC2 instances (t3.large)
- **RDS with Read Replica**: Primary + 1 replica
- **Redis Cluster**: cache.t3.small cluster
- **CloudFront CDN**: For global content delivery
- **Enhanced Monitoring**: CloudWatch + custom dashboards

#### Phase 3: High Traffic (1000+ users)
**Cost**: ~$500-2000/month

**Infrastructure**:
- **ECS/Kubernetes**: Container orchestration
- **Multi-AZ Deployment**: High availability
- **RDS Multi-AZ**: Database high availability
- **ElastiCache Cluster**: Redis cluster mode
- **Advanced Monitoring**: Full observability stack

## Part 5: Infrastructure as Code Templates

### Terraform for Phase 1 (MVP)

#### main.tf
```hcl
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# VPC Configuration
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"

  name = "chessgame-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["${var.aws_region}a", "${var.aws_region}b"]
  private_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets   = ["10.0.101.0/24", "10.0.102.0/24"]

  enable_nat_gateway = true
  enable_vpn_gateway = false

  tags = {
    Name = "chessgame-vpc"
    Environment = var.environment
  }
}

# EC2 Instance
resource "aws_instance" "chessgame_server" {
  ami                    = "ami-0c02fb55956c7d3165" # Amazon Linux 2
  instance_type          = "t3.medium"
  subnet_id             = module.vpc.public_subnets[0]
  vpc_security_group_ids = [aws_security_group.chessgame_sg.id]

  user_data = templatefile("${path.module}/user_data.sh", {
    environment = var.environment
  })

  tags = {
    Name = "chessgame-server"
    Environment = var.environment
  }
}

# Security Group
resource "aws_security_group" "chessgame_sg" {
  name_prefix = "chessgame-"
  vpc_id      = module.vpc.vpc_id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "HTTPS"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "chessgame-sg"
    Environment = var.environment
  }
}

# RDS Instance
resource "aws_db_instance" "chessgame_db" {
  identifier = "chessgame-db-${var.environment}"

  engine         = "postgres"
  engine_version = "15.4"
  instance_class = "db.t3.micro"

  allocated_storage     = 20
  max_allocated_storage = 100
  storage_type        = "gp2"
  storage_encrypted   = true

  db_name  = "chessgame"
  username = var.db_username
  password = var.db_password

  vpc_security_group_ids = [aws_security_group.rds_sg.id]
  db_subnet_group_name   = aws_db_subnet_group.chessgame_subnet.name

  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "sun:04:00-sun:05:00"

  skip_final_snapshot = true

  tags = {
    Name = "chessgame-db"
    Environment = var.environment
  }
}

# ElastiCache Redis
resource "aws_elasticache_subnet_group" "chessgame_redis_subnet" {
  name       = "chessgame-redis-subnet-${var.environment}"
  subnet_ids = module.vpc.private_subnets
}

resource "aws_elasticache_replication_group" "chessgame_redis" {
  replication_group_id       = "chessgame-redis-${var.environment}"
  description              = "Redis cluster for chessgame"
  node_type               = "cache.t3.micro"
  port                    = 6379
  parameter_group_name     = "default.redis7"
  subnet_group_name       = aws_elasticache_subnet_group.chessgame_redis_subnet.name
  security_group_ids      = [aws_security_group.redis_sg.id]
  automatic_failover_enabled = false
  num_cache_clusters      = 1

  tags = {
    Name = "chessgame-redis"
    Environment = var.environment
  }
}
```

#### variables.tf
```hcl
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "production"
}

variable "db_username" {
  description = "Database username"
  type        = string
  sensitive   = true
}

variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

## Part 6: CI/CD Pipeline for Scalable Deployment

### GitHub Actions Workflow

#### .github/workflows/deploy.yml
```yaml
name: Deploy to Production

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  AWS_REGION: us-east-1
  ECR_REGISTRY: 123456789012.dkr.ecr.us-east-1.amazonaws.com

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      - name: Install dependencies
        run: npm ci
      - name: Run tests
        run: npm test
      - name: Run linting
        run: npm run lint

  build-and-deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      
      - name: Build, tag, and push images
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          # Build and push API service
          docker build -t $ECR_REGISTRY/chessgame-api:$IMAGE_TAG ./services/api
          docker push $ECR_REGISTRY/chessgame-api:$IMAGE_TAG
          
          # Build and push game service
          docker build -t $ECR_REGISTRY/chessgame-game:$IMAGE_TAG ./services/game
          docker push $ECR_REGISTRY/chessgame-game:$IMAGE_TAG
          
          # Build and push websocket service
          docker build -t $ECR_REGISTRY/chessgame-ws:$IMAGE_TAG ./services/websocket
          docker push $ECR_REGISTRY/chessgame-ws:$IMAGE_TAG
          
          # Build and push auth service
          docker build -t $ECR_REGISTRY/chessgame-auth:$IMAGE_TAG ./services/auth
          docker push $ECR_REGISTRY/chessgame-auth:$IMAGE_TAG
      
      - name: Deploy to production
        run: |
          # Update ECS services or deploy to EC2 based on your choice
          # For ECS:
          aws ecs update-service --cluster chessgame-cluster --service api-service --force-new-deployment
          aws ecs update-service --cluster chessgame-cluster --service game-service --force-new-deployment
          aws ecs update-service --cluster chessgame-cluster --service ws-service --force-new-deployment
          aws ecs update-service --cluster chessgame-cluster --service auth-service --force-new-deployment
```

## Part 7: Cost Optimization Strategies

### Auto Scaling Configuration

#### application_auto_scaling.tf
```hcl
resource "aws_appautoscaling_target" "ecs_target" {
  max_capacity       = 10
  min_capacity       = 2
  resource_id        = "service/chessgame-cluster/api-service"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "ecs_policy_cpu" {
  name               = "ecs-cpu-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.ecs_target.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs_target.scalable_dimension
  service_namespace  = aws_appautoscaling_target.ecs_target.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    target_value = 70.0
  }
}

resource "aws_appautoscaling_policy" "ecs_policy_memory" {
  name               = "ecs-memory-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.ecs_target.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs_target.scalable_dimension
  service_namespace  = aws_appautoscaling_target.ecs_target.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageMemoryUtilization"
    }
    target_value = 80.0
  }
}
```

## Part 8: Monitoring and Alerting

### CloudWatch Dashboard Configuration

#### monitoring.tf
```hcl
# CloudWatch Alarms
resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "chessgame-high-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "CPUUtilization"
  namespace          = "AWS/ECS"
  period             = "300"
  statistic          = "Average"
  threshold          = "80"
  alarm_description  = "This metric monitors ecs cpu utilization"
  alarm_actions     = [aws_sns_topic.alerts.arn]

  dimensions = {
    ServiceName = "api-service"
    ClusterName = "chessgame-cluster"
  }
}

resource "aws_cloudwatch_metric_alarm" "high_memory" {
  alarm_name          = "chessgame-high-memory"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "MemoryUtilization"
  namespace          = "AWS/ECS"
  period             = "300"
  statistic          = "Average"
  threshold          = "85"
  alarm_description  = "This metric monitors ecs memory utilization"
  alarm_actions     = [aws_sns_topic.alerts.arn]

  dimensions = {
    ServiceName = "api-service"
    ClusterName = "chessgame-cluster"
  }
}

# SNS Topic for Alerts
resource "aws_sns_topic" "alerts" {
  name = "chessgame-alerts"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alerts.arn
  protocol  = "email"
  endpoint  = "your-email@example.com"
}
```

## Part 9: Scaling Automation Script

### scale_based_on_users.py
```python
#!/usr/bin/env python3
import boto3
import sys
from datetime import datetime

def scale_services(user_count):
    """
    Scale services based on user count
    """
    ecs_client = boto3.client('ecs')
    
    # Define scaling rules based on user count
    if user_count < 50:
        desired_count = 2
    elif user_count < 200:
        desired_count = 4
    elif user_count < 500:
        desired_count = 6
    elif user_count < 1000:
        desired_count = 8
    else:
        desired_count = 10
    
    services = ['api-service', 'game-service', 'ws-service', 'auth-service']
    
    for service in services:
        try:
            response = ecs_client.update_service(
                cluster='chessgame-cluster',
                service=service,
                desiredCount=desired_count
            )
            print(f"Scaled {service} to {desired_count} tasks")
        except Exception as e:
            print(f"Error scaling {service}: {e}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python scale_based_on_users.py <user_count>")
        sys.exit(1)
    
    user_count = int(sys.argv[1])
    scale_services(user_count)
```

## Part 10: Quick Deployment Commands

### Local Development
```bash
# Start everything locally
npm run setup:local

# Start just databases
npm run docker:up

# Stop everything
npm run docker:down

# View logs
npm run docker:logs
```

### Production Deployment
```bash
# Deploy Phase 1 (MVP)
terraform init
terraform apply -var-file="terraform.tfvars.phase1"

# Deploy Phase 2 (Growth)
terraform apply -var-file="terraform.tfvars.phase2"

# Deploy Phase 3 (High Traffic)
terraform apply -var-file="terraform.tfvars.phase3"

# Scale based on users
python scale_based_on_users.py 500
```

## Part 11: Environment-Specific Configurations

### Production Environment
```bash
# Production .env
NODE_ENV=production
DATABASE_URL=postgresql://user:pass@prod-db:5432/chessgame
REDIS_URL=redis://prod-redis:6379
JWT_SECRET=production-jwt-secret
LOG_LEVEL=info
RATE_LIMIT_MAX_REQUESTS=1000
```

### Staging Environment
```bash
# Staging .env
NODE_ENV=staging
DATABASE_URL=postgresql://user:pass@staging-db:5432/chessgame
REDIS_URL=redis://staging-redis:6379
JWT_SECRET=staging-jwt-secret
LOG_LEVEL=debug
RATE_LIMIT_MAX_REQUESTS=500
```

## Conclusion

This guide provides you with:

1. **Complete Local Development Setup**: Run everything locally with Docker
2. **Progressive Scaling Strategy**: Start small, grow as needed
3. **Infrastructure as Code**: Terraform templates for all phases
4. **CI/CD Pipeline**: Automated deployment with GitHub Actions
5. **Cost Optimization**: Auto-scaling and monitoring
6. **Quick Start Commands**: One-command setup and deployment

You can now:
- Develop and test everything locally
- Deploy MVP with minimal cost
- Scale automatically as your user base grows
- Monitor and optimize costs continuously

The architecture is designed to be cost-effective while maintaining high performance and availability at every scale.