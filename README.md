# 🛒 Evershop · Production Deployment on AWS

**Taking a single-server e-commerce app to a secure, self-healing, globally cached AWS deployment.**

![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white) ![EC2](https://img.shields.io/badge/EC2-FF9900?logo=amazonec2&logoColor=white) ![RDS](https://img.shields.io/badge/RDS-527FFF?logo=amazonrds&logoColor=white) ![S3](https://img.shields.io/badge/S3-569A31?logo=amazons3&logoColor=white) ![CloudFront](https://img.shields.io/badge/CloudFront-8C4FFF?logo=amazonwebservices&logoColor=white) ![Route 53](https://img.shields.io/badge/Route_53-8C4FFF?logo=amazonroute53&logoColor=white) ![ALB](https://img.shields.io/badge/Load_Balancer-8C4FFF?logo=awselasticloadbalancing&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

### 🚀 Overview
This repository documents the complete cloud deployment lifecycle of the **Evershop e-commerce platform**, implemented as part of my **Nullclass Cloud Internship**.  
The goal was to architect, deploy, and scale a production-like web application using **AWS services**, ensuring reliability, scalability, and cost efficiency — all within the AWS Free Tier.

---

### ⚡ At a Glance
| | What was built | Why it matters |
|---|---|---|
| 🏗️ | **Three-tier, two-AZ design.** Separate web, app and database subnets across two Availability Zones, with an internet-facing load balancer for the web tier and an internal one for the app tier. | One AZ going down doesn't take the store down, and each tier only talks to the one next to it. |
| 🔒 | **Private database tier.** RDS has no public access, and its security group accepts port 3306 only from the app tier's security group. | The database can't be reached from the internet, even if an IP leaks. |
| 🔁 | **Self-healing app tier.** An Auto Scaling Group built from a Launch Template, behind an Application Load Balancer with health checks. | Unhealthy instances are replaced automatically, and traffic only reaches healthy ones. |
| 🔐 | **HTTPS end to end.** An ACM certificate on the ALB, with every HTTP request redirected to HTTPS on `evershopintern.com`. | No plain-text traffic and a real custom domain, as in production. |
| 🌍 | **Private S3 behind CloudFront.** Origin Access Control means images load only through the CDN, never straight from the bucket. | Image loads dropped from ~1–2 s (direct S3) to under 1 s, and the bucket stays private. |

---

### 🧩 Project Objectives
- Design and deploy a **multi-tier e-commerce application** architecture.
- Implement **database hosting, application deployment, storage integration, scaling, and content delivery** using AWS cloud services.
- Configure **domain management and SSL** for secure, production-ready access.
- Optimize performance with **CloudFront caching** and **Auto Scaling**.

---

### ☁️ AWS Architecture Summary
The final architecture consists of:

- **VPC** with public and private subnets for isolation.  
- **RDS (MySQL)** for reliable, managed database hosting.  
- **EC2 (App Tier)** for running the Evershop Node.js-based web application.  
- **S3** for storing and serving static product images.  
- **Application Load Balancer (ALB)** for distributing traffic evenly.  
- **Auto Scaling Group (ASG)** for high availability and elasticity.  
- **Route 53** for custom domain management (`evershopintern.com`).  
- **AWS Certificate Manager (ACM)** for HTTPS/SSL encryption.  
- **CloudFront** CDN for faster global content delivery.

---

### 🧱 Implementation Flow

1. **Database Layer:**  
   Set up a private **RDS MySQL** instance within the VPC, secured to allow inbound connections only from the application tier EC2 instance.

2. **Application Layer:**  
   Deployed the **Evershop** platform on EC2 using Docker containers (Node.js app + PostgreSQL). Configured the app for database connectivity and accessibility through the instance’s public IP.

3. **Storage Layer:**  
   Migrated product images to an **S3 bucket** and reconfigured the app’s product table to fetch image URLs from S3.

4. **Scalability & Reliability:**  
   Implemented an **Auto Scaling Group** using a **Launch Template** and connected it to an **Application Load Balancer** for high availability.

5. **Secure Custom Access:**  
   Registered and configured a custom domain `evershopintern.com` in **Route 53**, issued an **SSL certificate via ACM**, and enforced **HTTPS redirection** through the ALB.

6. **Performance Optimization:**  
   Integrated **CloudFront** with the S3 bucket, enabled **Origin Access Control (OAC)** for security, and tested caching and latency improvements globally.

---

### 🧠 Key Learnings
- End-to-end understanding of **AWS cloud architecture design** and service integration.  
- Hands-on experience with **networking, IAM, security groups, and scaling policies**.  
- Best practices for **deploying production-ready applications** with resilience and performance optimization.  
- Skills in **cost-effective cloud resource management** using AWS Free Tier.

---

### 🛠️ Tech Stack
| Layer | Service / Tool | Purpose |
|-------|----------------|----------|
| Database | Amazon RDS (MySQL) | Managed relational database |
| Backend | Node.js (Docker on EC2) | Evershop application hosting |
| Storage | Amazon S3 | Product image storage |
| Networking | VPC, Subnets, Security Groups | Secure network configuration |
| Load Balancing | Application Load Balancer | Traffic distribution |
| Scaling | Auto Scaling Group | Dynamic instance scaling |
| Domain | Route 53 | Custom domain management |
| Security | ACM | SSL certificate management |
| CDN | CloudFront | Global content delivery & caching |

---

### 🏗️ Architecture Diagram
![E-commerce Deployment Architecture](architecture-diagram.png)

---

### 🗂️ Repository Guide
Each task folder has the exact commands, notes and console screenshots that prove that stage.

| Stage | Folder | What it proves |
|---|---|---|
| 1 | [`Task1_RDS_EC2`](Task1_RDS_EC2) | Private RDS instance, SG-to-SG access, connection verified from EC2 |
| 2 | [`Task2_Evershop_Deployment`](Task2_Evershop_Deployment) | Evershop running in Docker on EC2 |
| 3 | [`Task3_Evershop_App`](Task3_Evershop_App) | Product images moved to S3 and served from S3 URLs |
| 4 | [`Task4_AutoScaling_LoadBalancer`](Task4_AutoScaling_LoadBalancer) | Launch Template, Auto Scaling Group, healthy target group behind the ALB |
| 5 | [`Task5_Route53_SSL`](Task5_Route53_SSL) | Hosted zone, ACM certificate issued, HTTPS redirect |
| 6 | [`Task6_CloudFront_S3`](Task6_CloudFront_S3) | CloudFront + OAC, direct S3 access blocked, cache invalidation, latency comparison |

---

### 🧭 Design Notes & Next Steps
**Trade-offs made**
- Everything was built inside the AWS Free Tier, so instance sizes were kept small on purpose.
- Task 1 provisions and validates the managed RDS tier. The Evershop app in Task 2 runs with its bundled PostgreSQL container.

**What I'd do next at production scale**
- 🧱 **Infrastructure as Code:** define the whole stack in Terraform so it can be rebuilt and reviewed like code.
- 🗄️ **Managed database for the app:** move Evershop onto RDS PostgreSQL with automated backups and point-in-time recovery.
- 📈 **Smarter scaling:** target-tracking policies on CPU and request count, plus CloudWatch alarms and dashboards.
- 🛡️ **Edge protection:** AWS WAF on the load balancer and CloudFront to block bad traffic before it reaches the app.
- 🚀 **CI/CD:** build the Docker image in a pipeline and roll it out to the Auto Scaling Group with zero downtime.


---

### 🏁 Outcome
The deployment successfully transformed a standalone e-commerce app into a **scalable, secure, and globally optimized cloud application**.  
Each AWS service was configured with security and efficiency in mind, aligning with real-world cloud deployment standards.

---

### 📚 Acknowledgement
This project was completed as part of the **Nullclass Cloud Internship Program**, providing valuable exposure to **real AWS infrastructure design and DevOps practices**.

---

### 👩‍💻 Author
**Hemalatha M**  
*I build AI that people rely on, and the systems that keep it honest.*

[GitHub](https://github.com/hemalatha-0307) · [LinkedIn](https://www.linkedin.com/in/hemalatha-m07)
