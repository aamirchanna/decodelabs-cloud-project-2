# Project 2: The Server Commander

## Objective
Provision a cloud VM, secure it, and deploy a custom web server.

## Tools Used
- AWS EC2
- Amazon Linux 2
- Nginx
- SSH

## Steps Performed
1. Launched EC2 instance (t2.micro, Amazon Linux 2)
2. Configured Security Groups (SSH:22, HTTP:80)
3. Connected via SSH using .pem key
4. Installed Nginx: `sudo yum install nginx -y`
5. Started Nginx: `sudo systemctl start nginx`
6. Deployed custom HTML page in `/usr/share/nginx/html/`
7. Verified via browser: `http://<public-ip>/`

## Commands Used
```bash
ssh -i key.pem ec2-user@<public-ip>
sudo yum install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo nano /usr/share/nginx/html/index.html
sudo systemctl restart nginx


<img width="1366" height="728" alt="Instances _ EC2 _ us-east-1 - Google Chrome 7_28_2026 11_03_16 PM" src="https://github.com/user-attachments/assets/5edfa5f8-63aa-44ea-8943-ad6f21657a44" />

<img width="1366" height="728" alt="S3 buckets _ S3 _ us-east-1 - Google Chrome 7_28_2026 11_02_11 PM" src="https://github.com/user-attachments/assets/d580cae8-73e8-4424-bfd9-b7cb954ffb09" />
