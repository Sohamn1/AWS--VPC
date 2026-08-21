# AWS VPC Networking — Hands-On Project

A custom Amazon VPC built from scratch across 2 Availability Zones, with public/private subnet segregation, an Internet Gateway, route tables, a Security Group, an S3 Gateway VPC Endpoint, and an EC2 instance serving a custom Apache website.

This project focuses on **networking fundamentals** — not just clicking through the console, but understanding *why* a subnet is public or private, and how traffic actually flows.

---

## Architecture

```
                         AWS VPC — 10.0.0.0/16
                                  │
        ┌─────────────────────────┴─────────────────────────┐
        │                                                    │
   eu-west-1a                                           eu-west-1b
        │                                                    │
  ┌─────┴─────┐                                       ┌──────┴──────┐
  │  Public   │                                       │   Public    │
  │  Subnet 1 │                                       │  Subnet 2   │
  │           │                                       │  EC2 +      │
  │           │                                       │  Apache     │
  └───────────┘                                       └─────────────┘
  ┌───────────┐                                       ┌─────────────┐
  │  Private  │                                       │   Private   │
  │  Subnet 1 │                                       │  Subnet 2   │
  └───────────┘                                       └─────────────┘
```

**Traffic flow:**

```
Public subnet  → Internet Gateway → Internet
Private subnet → NAT Gateway → Internet Gateway → Internet   (not deployed — see Design Decisions)
```

---

## Components Built

| Component | Details |
|---|---|
| Custom VPC | `10.0.0.0/16` |
| Availability Zones | 2 (`eu-west-1a`, `eu-west-1b`) |
| Public Subnets | 2 |
| Private Subnets | 2 |
| Internet Gateway | Attached to VPC, routed from public subnets |
| Public Route Table | `0.0.0.0/0 → IGW`, associated with public subnets |
| Private Route Table | No internet route (isolated) |
| S3 Gateway VPC Endpoint | Private route to S3 without traversing the IGW |
| Security Group | SSH (22) → My IP only, HTTP (80) → `0.0.0.0/0` |
| EC2 Instance | Launched in public subnet, Apache + custom HTML site |

---

## Steps

1. Created custom VPC (`10.0.0.0/16`)
2. Created 4 subnets across 2 AZs (2 public, 2 private)
3. Created and attached an Internet Gateway
4. Created a public route table with `0.0.0.0/0 → IGW`, associated it with both public subnets
5. Created a private route table (no internet route), associated it with both private subnets
6. Created an S3 Gateway VPC Endpoint and attached it to the private route table
7. Created a Security Group — SSH restricted to my IP, HTTP open to the world
8. Launched EC2 in the public subnet, installed Apache, deployed a custom HTML page
9. SSH'd into the instance and verified the site with `curl localhost`
10. Verified the site was reachable over the internet via the EC2 public IP

---

## Design Decisions

**Why no NAT Gateway:**
A NAT Gateway would let instances in the private subnets reach the internet (e.g. for OS updates) while remaining unreachable from outside. It was left out here because it costs ~$0.045/hr plus per-GB data processing charges — not worth it for a learning project with no workload actually running in the private subnets. In a production setup, I'd add one per AZ for high availability.

**Why an S3 Gateway Endpoint:**
Without it, an EC2 instance talking to S3 routes traffic out through the IGW (or NAT, for private subnets) and back in over the public internet — even though both endpoints are AWS services. A Gateway Endpoint adds a route so that traffic to S3 stays inside the AWS network. This is both a security improvement (no public internet exposure for that traffic) and a cost improvement (no NAT/data transfer charges for that path).

**Why SSH is restricted to my IP, not `0.0.0.0/0`:**
Opening port 22 to the world means every bot scanning the internet will find and hammer it with brute-force login attempts. Scoping the inbound rule to my IP/32 keeps the attack surface to just me.

---

## Troubleshooting — What Actually Went Wrong

**The core lesson: a public IP does not make a subnet public.**

I launched an EC2 instance and assigned it a public IP, expecting SSH to work. It timed out. After digging in, the issue wasn't the Security Group or the instance — it was that the subnet's route table had no `0.0.0.0/0 → Internet Gateway` route. The instance was sitting in what I'd built as a *private* subnet, so no matter what IP was attached to it, there was no path in or out.

**What actually defines a public subnet:** its route table has a route to an Internet Gateway. That's it. Not the IP, not the subnet name, not anything else.

Fix: relaunched the instance in the subnet whose route table actually pointed `0.0.0.0/0` at the IGW. SSH and HTTP worked immediately.

This is the one thing from this whole project I'd bet money comes up in an interview.

---

## Tech Stack

- AWS VPC, Subnets, Route Tables, Internet Gateway, Security Groups
- AWS EC2, S3 Gateway VPC Endpoint
- Apache HTTP Server
- Tested via `curl` and browser

---

## Part of a Series

This is project 4 in an AWS hands-on series building toward the Solutions Architect Associate certification:

1. IAM
2. EC2
3. EBS / Snapshots / AMI
4. **VPC** (this repo)
5. S3 *(next — will use the S3 endpoint built here from a private-subnet instance)*

---

#AWS #VPC #CloudComputing #CloudEngineering #CloudSecurity #Networking #DevOps #AWSCertified #SolutionsArchitect #EC2 #InfrastructureAsCode #TechCommunity #100DaysOfCloud #CloudLearning #AWSCommunity
