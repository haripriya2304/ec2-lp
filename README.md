# Hosting a Static Web Page on AWS EC2

A simple AWS project where I launched and configured an EC2 instance to host a static HTML page using Apache.

## Project Summary
- Launched an EC2 instance with Amazon Linux
- Instance type: t3.micro
- Connected using EC2 Instance Connect
- Installed Apache (httpd)
- Deployed a custom HTML page under /var/www/html
- Allowed HTTP access via Security Groups

## Tech Stack
- AWS EC2
- Amazon Linux
- Apache (httpd)
- HTML / CSS

## Architecture
User → Internet → EC2 (Amazon Linux + Apache) → HTML Page

## Setup Steps
1. Launch EC2 with Amazon Linux and t3.micro  
2. Allow inbound: HTTP (80), SSH (22 from your IP)  
3. Connect via EC2 Instance Connect  
4. Install Apache  
5. Create and deploy index.html  
6. Access site via Public IP

## What I Learned
- EC2 as a virtual server
- Basic Linux server configuration
- Hosting static websites on AWS
- Security Group configuration

## Future Enhancements
- Add Application Load Balancer
- Enable Auto Scaling
- Use VPC with Public & Private Subnets
- Enable HTTPS

## Author
Haripriya Venkatesh

## License
Educational / Learning Project
