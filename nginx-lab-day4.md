# Nginx Lab - Day 4

## Goal
Install Nginx on EC2 and serve a live webpage to the public internet

## Steps I took
1. Discovered original SSH key (.pem) was missing on my Mac
2. Created a new key pair (cloud-key) in AWS
3. Launched a fresh t3.micro EC2 instance with the new key
4. Configured security group: SSH (port 22) from my IP, HTTP (port 80) from anywhere
5. Installed Nginx: sudo dnf install nginx -y
6. Started and enabled Nginx: sudo systemctl start nginx / enable nginx
7. Debugged "site can't be reached" by checking:
   - Security group inbound rules
   - Network ACL inbound/outbound rules
   - Server's own public IP via instance metadata
   - curl from inside the server (localhost) vs from my Mac
8. Confirmed live webpage with curl -I and in browser

## Commands used
sudo dnf install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
curl http://localhost
curl -I http://<public-ip>

## What I learned
- A missing SSH key means you may need a fresh instance with a new key pair
- Security groups control AWS-level firewall rules; Network ACLs are a separate layer
- chmod 400 locks down a key file so SSH will accept it
- systemctl status confirms a service is running, but doesn't guarantee external access
- curl from inside the server vs from outside helps isolate where a connection problem lives

## Next steps
- Customize the Nginx default page with my own content
- Start planning cloud-resume project (S3-hosted resume)