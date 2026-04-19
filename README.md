\# AWS Task 3 - Application Load Balancer Setup



\## 📌 Objective

\- Create S3 bucket (private)

\- Upload files \& monitor using CloudWatch

\- Launch 2 EC2 instances

\- Configure Application Load Balancer

\- Verify traffic distribution



\---



\## 🧱 Architecture



\- VPC with subnets

\- 2 EC2 instances (Apache installed)

\- Target Group

\- Application Load Balancer



\---



\## ⚙️ Steps



\### 1. S3 Setup

\- Created bucket (no public access)

\- Uploaded files

\- Enabled CloudWatch logging



\### 2. EC2 Setup

\- Launched 2 instances

\- Allowed HTTP (port 80)



\### 3. Apache Setup

```bash

sudo yum update -y

sudo yum install -y httpd

sudo systemctl start httpd

sudo systemctl enable httpd

