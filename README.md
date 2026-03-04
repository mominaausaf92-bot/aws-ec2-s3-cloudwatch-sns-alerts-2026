# aws-ec2-s3-cloudwatch-sns-alerts-2026
# AWS Web Server Project (EC2 + S3 + CloudWatch)

## What I built
I deployed a static website on an Amazon Linux EC2 instance using Apache.  
The website file (index.html) is stored in S3 and copied to EC2 using an IAM Role (no access keys stored on the server).  
I also created and tested a CloudWatch CPU alarm with SNS email notifications.

## Live URL
- Public DNS: http://ec2-52-16-122-178.eu-west-1.compute.amazonaws.com
- Public IP: http://52.16.122.178:80

## AWS Services Used
- EC2 
- S3
- IAM Role (EC2 permissions to read S3)
- CloudWatch (Monitoring + alarm)
- SNS (Email notifications)

## Key Steps
1. Launched EC2 (Amazon Linux) and connected via SSH (PowerShell)
2. Installed Apache (httpd) and served a webpage
3. Uploaded index.html to S3
4. Attached IAM role to EC2 for S3 read access
5. Copied file from S3 to /var/www/html/index.html
6. Created and tested CloudWatch CPU alarm + SNS notification

## Evidence (Screenshots)
![EC2](01-ec2.png)
![Security Group](02-securitygroup.png)
![Website](03-website.png)
![S3](04-s3.png)
![Terminal](05-terminal.png)
![CloudWatch](06-cloudwatch.png)
