# AWS EC2 Personal Website Deployment

## Project Overview

This project documents the deployment of a publicly accessible website using Amazon Web Services (AWS), Ubuntu Linux, NGINX and Cloudflare DNS.

The objective was to provision a cloud-based Linux server, configure a web server, connect a custom domain and secure the website using HTTPS.

Live website: https://sakina-k.co.uk

Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud virtual machine hosting |
| Ubuntu 26.04 LTS | Server operating system |
| NGINX | Web server |
| Cloudflare | Domain registration and DNS management |
| Let's Encrypt / Certbot | SSL/TLS certificate |
| GitHub | Source control and documentation |

Architecture

The deployment follows this architecture:

1. A user visits `sakina-k.co.uk`.
2. Cloudflare DNS resolves the domain to the EC2 public IPv4 address.
3. Traffic reaches the AWS EC2 instance.
4. NGINX handles incoming HTTP/HTTPS requests.
5. HTTPS traffic is secured using an SSL/TLS certificate issued through Let's Encrypt.

## Implementation Steps

### 1. Domain Registration

Registered the custom domain `sakina-k.co.uk` through Cloudflare Registrar.

### 2. EC2 Instance Provisioning

Created an EC2 instance using Ubuntu 26.04 LTS.

Configured:
- Instance type: t3.micro
- Operating system: Ubuntu 26.04 LTS
- Storage: 8 GiB
- AWS Region: Europe (London), eu-west-2

### 3. Security Group Configuration

Configured inbound traffic rules to control access to the server.

| Protocol | Port | Source | Purpose |
|---|---|---|---|
| SSH | 22 | My IP | Secure server administration |
| HTTP | 80 | 0.0.0.0/0 | Web traffic |
| HTTPS | 443 | 0.0.0.0/0 | Secure web traffic |

SSH access was restricted to my public IP address rather than being exposed to the internet.

### 4. NGINX Installation

Connected to the EC2 instance using AWS EC2 Instance Connect.

Updated Ubuntu packages:

```bash
sudo apt update
```

Installed NGINX:

```bash
sudo apt install nginx -y
```

Enabled NGINX to start automatically:

```bash
sudo systemctl enable nginx
```

Started the NGINX service:

```bash
sudo systemctl start nginx
```

Verified the service:

```bash
sudo systemctl status nginx
```

Confirmed that the default NGINX welcome page was accessible through the EC2 public IPv4 address.

### 5. Cloudflare DNS Configuration

Configured DNS records to point the custom domain to the EC2 instance.

| Type | Name | Target |
|---|---|---|
| A | @ | EC2 public IPv4 address |
| CNAME | www | sakina-k.co.uk |

Initially configured both records as DNS only while testing connectivity.

### 6. HTTPS Configuration

Installed and configured Certbot to obtain a free SSL/TLS certificate from Let's Encrypt.

Configured the certificate for:

- sakina-k.co.uk
- www.sakina-k.co.uk

Command used:

```bash
sudo certbot --nginx -d sakina-k.co.uk -d www.sakina-k.co.uk
```

Configured the AWS security group to allow inbound HTTPS traffic on port 443.

Verified that the website was accessible over HTTPS.

## Final Outcome

Successfully deployed a publicly accessible website using AWS EC2 and NGINX.

The project demonstrates practical experience with:

- Cloud infrastructure provisioning
- Linux server administration
- Web server installation and configuration
- AWS security groups and network access
- DNS configuration
- SSL/TLS certificate deployment
- HTTPS connectivity

## Future Improvements

- Replace the default NGINX page with a custom personal website.
- Automate deployment using GitHub Actions.
- Configure a static public IP using an AWS Elastic IP.
- Implement infrastructure as code using Terraform.
- Add monitoring and automated backups.

## Lessons Learned

Figured out that EC2 wasn't connecting as I had a cookie blocker extension installed on my browser.
This deployment provided hands-on experience troubleshooting cloud connectivity, configuring AWS inbound rules, understanding VPC networking, and connecting a custom domain to a cloud-hosted web server.


Author: Sakina  
Project: AWS EC2 Personal Website Deployment  
Website: https://sakina-k.co.uk
