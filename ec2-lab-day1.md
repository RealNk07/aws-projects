# EC2 lab - Day 1
## Goal 
Launch an EC@ instance and connect to it via SSH
## Steps I took
1. Logged into AWS Console 
2. Launched a t3.micro EC2 instance 
3. Configured security group to allow SSH (port 22)
4. Debugged IP configuration issue
5. Successfully connected via SSH 
## Commands used
Ssh -I my-key.pem ec2-user@<my-instance-ip>
## What I learned 
-t3.micro is part of AWS free tier
- Security Groups act like a firewall - you must allow port 22 for SSH access 
- EC2 instances needs a public IP to be reachable from outside AWS 
## Next steps 
- Install Nginx
_ Configure port 80
Serve a live webpage