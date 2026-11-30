# Highly Available 3-Tier AWS Architecture

## 📌 Project Overview
This project demonstrates the deployment of a production-grade, highly available web application on AWS. The architecture is designed for security, fault tolerance, and scalability. It uses a custom VPC, separating public-facing resources from backend servers.

*(Note: All AWS resources were successfully terminated after testing to ensure zero ongoing billing charges, demonstrating proper FinOps and resource cleanup practices).*

## 🏗️ Architecture Diagram

```mermaid
graph TD
    User((Internet User)) -->|HTTP Port 80| IGW[Internet Gateway]
    
    subgraph VPC [Custom VPC 10.0.0.0/16]
        IGW --> ALB[Application Load Balancer]
        
        subgraph PublicSubnet [Public Subnets - Multi AZ]
            ALB
            NAT[NAT Gateway]
        end
        
        subgraph PrivateSubnet [Private Subnets - Multi AZ]
            TG[Target Group]
            EC2_1[EC2 Instance 1 - Apache]
            EC2_2[EC2 Instance 2 - Apache]
            
            ASG[Auto Scaling Group] -.->|Manages| EC2_1
            ASG -.->|Manages| EC2_2
        end
        
        ALB -->|Routes Traffic| TG
        TG --> EC2_1
        TG --> EC2_2
        
        EC2_1 -.->|Outbound Updates| NAT
        EC2_2 -.->|Outbound Updates| NAT
        NAT --> IGW
    end
    
    style User fill:#f9f,stroke:#333,stroke-width:2px
    style ALB fill:#ff9900,stroke:#333,stroke-width:2px
    style EC2_1 fill:#ff9900,stroke:#333,stroke-width:2px
    style EC2_2 fill:#ff9900,stroke:#333,stroke-width:2px
    style NAT fill:#3b48cc,stroke:#333,stroke-width:2px,color:#fff
    style IGW fill:#3b48cc,stroke:#333,stroke-width:2px,color:#fff

## 📸 Proof of Success
Here is the live web page served by the Auto Scaling EC2 instances through the Application Load Balancer:

![Success Page](Success.png)
