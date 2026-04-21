# AWS 3-Tier Web Architecture

## Overview
Production-grade 3-tier architecture deployed on AWS featuring 
high availability across 2 availability zones.

## Architecture
<img width="1212" height="938" alt="! Architecture (Screenshot-ResourseMap png)" src="https://github.com/user-attachments/assets/b8cda575-d33f-409a-adf1-3f8912ed4c34" />


## Services Used
- VPC with public and private subnets across 2 AZs
- Application Load Balancer for traffic distribution
- EC2 t3.micro instances with Auto Scaling Group
- Security Groups with least-privilege access
 <img width="2432" height="1258" alt="! Architecture (Screenshot-Instances png)" src="https://github.com/user-attachments/assets/c03a3385-7542-44a3-a661-18a6fead1c1d" />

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
<img width="2432" height="1342" alt="! Architecture (Screenshot-TargetGroup png)" src="https://github.com/user-attachments/assets/fab65018-676f-4cfe-bffa-5d7e714ab4b0" />

## How to Deploy
1. Create VPC with CIDR 10.0.0.0/16
2. Create 6 subnets across 2 AZs
3. Create Internet Gateway and attach to VPC
4. Configure route tables for public subnets
5. Create security groups for ALB and EC2
6. Create Launch Template with Apache web server
7. Create Auto Scaling Group across private app subnets
8. Create Target Group and Application Load Balancer
<img width="2432" height="1342" alt="! Architecture (Screenshot-Subnets png)" src="https://github.com/user-attachments/assets/37232278-5f82-453d-96c0-76adf05d93d1" />

## Cost Estimate
- EC2 t3.micro x2: Free tier eligible
- ALB: ~$5-6/month
- Data transfer: Free tier eligible (1GB/month)
<img width="2432" height="1342" alt="! Architecture (Screenshot-LiveBrowser png)" src="https://github.com/user-attachments/assets/1a8f70d7-6dc2-48de-9f9a-b7f0a29e7dce" />
