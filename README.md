# aws-ec2-amazon-Linux cloud support lab

Hands-on AWS EC2 project demonstrating Amazon server setup ,Linux administration, Nginx configuration,securitygroups and cloud troubleshooting.

## What I Did
1. Launched an Amazon Linux 2023 instance
2. Created a key pair and connected via sshfrom ubuntu(WSL)
3. Installed and started Nginx
4. Configured the security group to allow SSH (22) and HTTP(80)
5. Verified the web server in a browser.

## Commands Used
'''bash
chmod 400 ~/cloud support-key.pem
ssh -i ~/cloud-support-key.pem ec2-user@<public-dns
sudo dnf install -y nginx
sudo systemctl start nginx 
sudo systemctl enable nginx
systemctl status nginx.