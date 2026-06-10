# M2.01 - Launch Your First EC2 Instance

## Learning Objectives
- Launch an EC2 instance using the AWS Console
- Configure a security group with appropriate rules
- Create and secure an SSH key pair
- Connect to your EC2 instance via SSH
- Verify the instance is running and accessible

## Description
This lab covers the fundamentals of launching and connecting to an EC2 instance on AWS. A Linux server was configured with a security group, SSH key pair, and Apache web server installed automatically via user data.

## Instance Details
- **Instance ID:** i-0f23069efacb37c6a
- **Instance Type:** t3.micro
- **AMI:** Amazon Linux 2 (ami-0c02fb55956c7d316)
- **Public IP:** 44.192.42.248
- **Availability Zone:** us-east-1a
- **Key Pair:** claveoreja

## Security Group Configuration
- **Name:** week2-web-server-sg
- **SSH:** Port 22 from 46.25.214.175/32 (my IP only)
- **HTTP:** Port 80 from 0.0.0.0/0 (public)

## Architecture
```mermaid
graph LR
    A[My IP] -->|SSH port 22| B[EC2 Instance]
    C[Internet] -->|HTTP port 80| B
    B --> D[Apache Web Server]
```

## Steps Completed
1. Created security group with SSH and HTTP rules
2. Launched EC2 instance with Apache via user data
3. Connected via SSH
4. Verified web server accessible at http://44.192.42.248

## Screenshots
- `01-instance-running.png` — EC2 instance in running state
- `02-security-group-rules.png` — Security group inbound rules
- `03-ssh-connection.png` — Successful SSH connection
- `04-web-server-browser.png` — Apache web server in browser
- `05-instance-details.png` — Instance details page