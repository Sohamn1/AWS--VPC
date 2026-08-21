# AWS VPC Networking & Web Infrastructure Lab

Hands-on AWS VPC project demonstrating custom network architecture design across multiple Availability Zones, public and private subnet isolation, route table configuration, Internet Gateway attachment, S3 VPC Gateway Endpoint routing, Security Group rules, and deploying an Apache web server on EC2.

---

## Architecture Overview

```
                        AWS Custom VPC: 10.0.0.0/16
                                     │
       ┌─────────────────────────────┴─────────────────────────────┐
       │                                                           │
Availability Zone: eu-west-1a                               Availability Zone: eu-west-1b
       │                                                           │
       ├─ Public Subnet 1 (eu-west-1a)                             ├─ Public Subnet 2 (eu-west-1b)
       │    └─ Route: 0.0.0.0/0 → project-igw                      │    ├─ Route: 0.0.0.0/0 → project-igw
       │                                                           │    └─ EC2 Instance (Apache Web Server)
       │                                                           │
       └─ Private Subnet 1 (eu-west-1a)                            └─ Private Subnet 2 (eu-west-1b)
            └─ Route: s3-prefix-list → project-vpce-s3                  └─ Route: s3-prefix-list → project-vpce-s3
```

---

## Components Configured

| Component | Configuration / Name | Description |
|---|---|---|
| **VPC** | `10.0.0.0/16` | Custom IPv4 VPC addressing space |
| **Availability Zones** | `eu-west-1a`, `eu-west-1b` | Multi-AZ high availability setup |
| **Public Subnets** | `project-subnet-public1-eu-west-1a`<br>`project-subnet-public2-eu-west-1b` | Subnets configured with routes to Internet Gateway |
| **Private Subnets** | `project-subnet-private1-eu-west-1a`<br>`project-subnet-private2-eu-west-1b` | Isolated subnets for internal/backend workloads |
| **Internet Gateway** | `project-igw` | Gateway attached to custom VPC for public internet connectivity |
| **Public Route Table** | `project-rtb-public` | Directs `0.0.0.0/0` traffic to `project-igw` |
| **Private Route Tables**| `project-rtb-private1-eu-west-1a`<br>`project-rtb-private2-eu-west-1b` | Directs AWS S3 service traffic via VPC Endpoint |
| **VPC Endpoint** | `project-vpce-s3` (Gateway) | Allows direct private communication to Amazon S3 |
| **Security Group** | Custom Inbound & Outbound Rules | • **SSH (22)**: Restricted to `My IP`<br>• **HTTP (80)**: Open to `0.0.0.0/0` |
| **EC2 Instance** | Amazon Linux (Public Subnet 2) | Hosts the Apache HTTP Server with custom web page |

---

## Commands Executed

```bash
# Enable Apache HTTP Server to start automatically on system boot
sudo systemctl enable httpd

# Start the Apache service
sudo systemctl start httpd

# Verify that the service is active and running
sudo systemctl status httpd

# Deploy custom web content to the document root
echo '<h1> created a vpc which contains instance which will be configured for website deployment </h1>' | sudo tee /var/www/html/index.html
```

---

## Key Troubleshooting & Learnings

### 💡 Core Takeaway: Public IP ≠ Public Subnet

During initial testing, an EC2 instance was launched into a private subnet with a public IP assigned, but SSH connection attempts consistently timed out.

#### Root Cause Analysis:
- A subnet is only truly **public** if its associated route table includes a default route targeting an **Internet Gateway**:
  ```
  0.0.0.0/0 → Internet Gateway (IGW)
  ```
- Simply assigning an IPv4 Public IP to an instance in a private subnet does not grant internet access because outbound and return packets have no gateway route to leave or enter the VPC.

#### Resolution:
- Relaunched the EC2 instance into `project-subnet-public2-eu-west-1b` (associated with `project-rtb-public`), restoring immediate SSH access and HTTP web reachability.

---

### 🌐 Subnet Routing Model

- **Public Subnet:**
  `Traffic` $\longrightarrow$ `Internet Gateway (IGW)` $\longrightarrow$ `Public Internet`

- **Private Subnet (Standard Outbound Pattern):**
  `Private Resource` $\longrightarrow$ `NAT Gateway (in Public Subnet)` $\longrightarrow$ `IGW` $\longrightarrow$ `Public Internet`
  *(NAT Gateway was deliberately not provisioned in this lab to avoid recurring AWS hourly charges).*

- **Private Subnet (Direct AWS Service Access):**
  `Private Resource` $\longrightarrow$ `VPC Gateway Endpoint (S3)` $\longrightarrow$ `Amazon S3`

---

## Screenshots

| Screenshot | Description |
|---|---|
| `vpc-resource-map.png` | AWS VPC Resource Map showing Subnets, Route Tables, Internet Gateway, and S3 VPC Endpoint |
| `web-server-verification.png` | EC2 terminal showing Apache service configuration alongside browser verification of the custom website |

### Visual Documentation

#### 1. AWS VPC Resource Map
![AWS VPC Resource Map](screenshots/vpc-resource-map.png)

#### 2. Apache Web Server & CLI Verification
![Apache Web Server & CLI Verification](screenshots/web-server-verification.png)

---

## Cloud Learning Roadmap

- [x] Cloud Fundamentals
- [x] AWS IAM
- [x] AWS EC2
- [x] AWS VPC & Networking
- [ ] AWS S3 *(Next Up)*