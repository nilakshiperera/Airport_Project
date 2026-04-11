# AWS Cloud-Based Infrastructure for Efficient Mid-Sized Airport

## Project Overview
A comprehensive cloud infrastructure design and implementation project 
for a mid-sized airport, built on Amazon Web Services (AWS). This 
project focuses on scalability, security, GDPR compliance, and 
cost-effectiveness while migrating from on-premises to cloud.

## Key Features
- ☁️ Three-tier cloud architecture (Web, Application, Database)
- 🔐 GDPR compliant security architecture
- 🚀 CI/CD Pipeline using AWS CodePipeline and CodeBuild
- 📊 Real-time monitoring with AWS CloudWatch
- 💰 Cost optimized — estimated $15,263/month for full production

## AWS Services Used
- **Compute:** EC2, AWS Lambda, Auto Scaling Groups
- **Storage:** Amazon S3, Amazon RDS (MySQL, Multi-AZ)
- **Networking:** VPC, Route 53, CloudFront, AWS Direct Connect, 
  Site-to-Site VPN, Application Load Balancer
- **Security:** IAM, AWS WAF, AWS KMS, Security Groups, 
  AWS Managed Active Directory
- **Monitoring:** CloudWatch Logs
- **DevOps:** AWS CloudFormation (IaC), AWS CodePipeline, 
  AWS CodeBuild
- **Other:** API Gateway, AWS Backup, AWS Session Manager, 
  AWS Kinesis, AWS IoT Core

## Architecture Highlights
- **Hybrid Cloud** — On-premises to AWS migration using 
  AWS Direct Connect + Site-to-Site VPN
- **High Availability** — Multi-AZ RDS deployment with 
  automatic failover
- **Infrastructure as Code** — AWS CloudFormation templates 
  for consistent deployments
- **CI/CD Pipeline** — Automated build and deployment using 
  AWS CodePipeline and CodeBuild
- **GDPR Compliance** — End-to-end encryption using AWS KMS, 
  IAM role-based access control

## Implementation
- ✅ EC2 Instance provisioned and running
- ✅ RDS MySQL Instance deployed
- ✅ S3 Bucket configured with versioning
- ✅ Lambda Function deployed and connected to API Gateway
- ✅ Security Groups configured
- ✅ CI/CD Pipeline successfully executed

## Cost Analysis
| Service | Monthly Cost |
|---------|-------------|
| Amazon EC2 | $81.54 |
| AWS Lambda | $1,115.81 |
| Amazon RDS | $11,814.36 |
| Amazon S3 | $16.80 |
| CloudFront | $932.34 |
| **Total** | **$15,263.72** |

## Team
SLTC Research University — BSc Cybersecurity
Group Members: 22UG2-0123, 22UG2-0085, 22UG2-0584, 22UG2-0178

## Date
February 2025
