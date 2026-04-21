# AWS 3-Tier Web Architecture

## Overview
Production-grade 3-tier architecture deployed on AWS featuring 
high availability across 2 availability zones.

## Architecture
[paste your screenshot here]

## Services Used
- VPC with public and private subnets across 2 AZs
- Application Load Balancer for traffic distribution
- EC2 t3.micro instances with Auto Scaling Group
- Security Groups with least-privilege access

## Design Decisions
- EC2 instances placed in public subnets with ALB restricting 
  access — only port 80 traffic from the ALB security group 
  is allowed in
- Auto Scaling configured with min=1, desired=2, max=4 to 
  handle traffic spikes
- Two availability zones used for high availability — if one 
  AZ goes down the other keeps serving traffic
- Security groups follow least privilege — each tier only 
  accepts traffic from the tier directly above it

## How to Deploy
1. Create VPC with CIDR 10.0.0.0/16
2. Create 6 subnets across 2 AZs
3. Create Internet Gateway and attach to VPC
4. Configure route tables for public subnets
5. Create security groups for ALB and EC2
6. Create Launch Template with Apache web server
7. Create Auto Scaling Group across private app subnets
8. Create Target Group and Application Load Balancer

## Cost Estimate
- EC2 t3.micro x2: Free tier eligible
- ALB: ~$5-6/month
- Data transfer: Free tier eligible (1GB/month)
