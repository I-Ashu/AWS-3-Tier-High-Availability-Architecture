# 🚀 AWS 3-Tier High Availability Architecture

A hands-on implementation of a **highly available, fault-tolerant 3-tier architecture on AWS**, designed to simulate real-world production behavior under failure conditions.

---

## 🧠 Architecture Overview

- **VPC:** 10.0.0.0/16  
- **Multi-AZ Design (High Availability)**  
- **6 Subnets:**
  - Public Subnets (ALB)
  - Private App Subnets (EC2 via ASG)
  - Private DB Subnets (RDS)

### Core Components:
- Internet Gateway (IGW)
- NAT Gateway (per AZ)
- Application Load Balancer (ALB)
- Target Group
- Auto Scaling Group (ASG)
- EC2 Instances (Private)
- Amazon RDS (MySQL)
- AWS Systems Manager (SSM)

---

## 🏗️ Architecture Diagram

 <img width="1024" height="1536" alt="AWS 3-Tier High Availability Architecture" src="https://github.com/user-attachments/assets/9bc0c0a3-1356-4848-8382-9fbe60eed2df" />


---

## ⚙️ Key Design Principles

- **High Availability:** Multi-AZ deployment across all tiers  
- **Security First:** No direct SSH access, private EC2 instances  
- **Scalability:** Auto Scaling Group maintains desired capacity  
- **Fault Tolerance:** ALB routes traffic only to healthy instances  
- **Controlled Access:** NAT Gateway handles outbound traffic  

---

## 🔄 Traffic Flow
User → Internet → IGW → ALB (Public Subnet)
ALB → Target Group → EC2 (Private App Subnet)
EC2 → RDS (Private DB Subnet)
EC2 → NAT Gateway → IGW → Internet (Outbound)
Admin → SSM Session Manager → EC2 (No SSH)


---

## 🧪 Validation Performed

- Terminated EC2 → ASG auto-launched replacement instances  
- Simulated unhealthy targets → ALB stopped routing traffic  
- Verified multi-AZ failover behavior  
- Tested secure access via SSM (no port 22 exposure)  
- Confirmed end-to-end connectivity across tiers  

---

## 🛠️ Tech Stack

- **Compute:** EC2, Auto Scaling  
- **Networking:** VPC, Subnets, Route Tables, IGW, NAT Gateway  
- **Load Balancing:** Application Load Balancer  
- **Database:** Amazon RDS (MySQL)  
- **Security:** IAM, Security Groups  
- **Access:** AWS Systems Manager (SSM)  

---

## 🎯 Key Learnings

- High availability depends on **correct health checks + scaling behavior**  
- NAT Gateway placement is critical for **resilient outbound traffic**  
- SSM is a **better alternative to SSH** for secure access  
- Real understanding comes from **breaking and debugging the system**  

---

## 👤 Author

**Ashutosh Chaudhary**  
AWS Cloud Engineer  

---


