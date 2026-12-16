# AWS Multi-Region Disaster Recovery Architecture for Healthcare Application

A multi-region disaster recovery (DR) implementation for a healthcare patient-record web application (Apache + PHP + MySQL) deployed across **Asia Pacific (Mumbai) (`ap-south-1`)** as the Primary Region and **Asia Pacific (Singapore) (`ap-southeast-1`)** as the Disaster Recovery Region. The architecture combines **Amazon VPC** network isolation, **Amazon EC2**, **Amazon RDS MySQL** cross-region read replicas, **Amazon S3 Cross-Region Replication (CRR)**, and **Amazon Route 53** automated DNS failover.

## 1. Project Objective

Ensure high availability and cross-region resilience for a healthcare web application and its supporting data tier by:

* Hosting the primary application, database, and object storage inside a custom multi-tier VPC in **Mumbai (`ap-south-1`)**.
* Replicating database state via **RDS Cross-Region Read Replica** and sample/backup files via **Amazon S3 Cross-Region Replication (CRR)** to **Singapore (`ap-southeast-1`)**.
* Using **Amazon Route 53** health checks and failover routing to redirect user traffic to the DR Region if the primary Region becomes unhealthy.

## 2. AWS Services Used

* **Amazon VPC:** Provides isolated networking (`10.0.0.0/16`) across multiple Availability Zones with public web subnets, private application subnets, private database subnets, an Internet Gateway, and NAT Gateway support.
* **Amazon EC2:** Hosts the Apache + PHP healthcare web application in the primary Region (`ubuntu@ip-10-0-1-66`) and standby compute in the DR Region.
* **Amazon RDS (MySQL):** Stores structured patient records (synthetic test data) with cross-region read replication to Singapore for promotion during failover.
* **Amazon S3 & S3 Cross-Region Replication (CRR):** Stores source files in the primary bucket and asynchronously replicates versioned objects to the destination bucket in Singapore using an IAM replication role and CloudWatch monitoring.
* **Amazon Route 53:** Monitors primary endpoint health and automates DNS failover routing from Mumbai to Singapore.
* **AWS IAM & Security Groups:** Enforces least-privilege access for S3 replication and restricts network traffic between public web instances and private RDS databases.

## 3. Architecture Overview

![AWS Cross-Region Disaster Recovery Architecture](screenshots/AWS%20Cross-Region%20Disaster%20Recovery%20Architecture.png)

### Supporting Architecture Diagrams

#### Multi-AZ VPC & Routing Design
![Multi-AZ VPC Architecture](screenshots/Screenshot%202026-11-09%20103929.png)

#### S3 Cross-Region Replication (CRR) Flow
![S3 Cross-Region Replication Architecture](screenshots/Screenshot%202026-11-09%20111932.png)

#### Multi-AZ & Cross-Region RDS Replication Topology
![Multi-AZ and Cross-Region RDS Topology](screenshots/Screenshot%202026-11-09%20112250.png)

### Target Recovery Metrics (Design Goals)

* **Target RTO (Recovery Time Objective):** $\le 30\text{ minutes}$
* **Target RPO (Recovery Point Objective):** $\le 5\text{ minutes}$

## 4. Deployed Infrastructure & Configuration

### 4.1 General & Multi-Region Setup

| Component | Configured Value |
| :--- | :--- |
| **Primary Region** | Asia Pacific (Mumbai) — `ap-south-1` |
| **Secondary (DR) Region** | Asia Pacific (Singapore) — `ap-southeast-1` |
| **Primary VPC** | `primary-dr-vpc` (`vpc-09da3a4bee2f2edc9`) — CIDR `10.0.0.0/16` |
| **VPC DNS Settings** | DNS resolution: **Enabled** \| DNS hostnames: **Enabled** |
| **Internet Gateway** | `primary-dr-igw` (`igw-0db553d338026c5ee`) — Attached to `primary-dr-vpc` |
| **NAT Gateway EIP** | `eipalloc-0860e8dc71794ceba` |
| **Primary S3 Bucket** | `[Enter Mumbai S3 bucket name]` (Versioning: Enabled) |
| **Destination S3 Bucket** | `[Enter Singapore S3 bucket name]` (Versioning: Enabled) |
| **S3 Replication Rule** | `[Enter CRR rule name & scope]` |
| **IAM Replication Role** | `[Enter IAM role name]` |

#### Primary VPC Configuration Evidence
![Edit VPC DNS Settings](screenshots/Screenshot%202026-11-09%20120741.png)
![Primary DR VPC Summary](screenshots/Screenshot%202026-11-09%20120834.png)

### 4.2 Subnets (`primary-dr-vpc`)

| Subnet Name | Subnet ID | IPv4 CIDR | Tier / Notes |
| :--- | :--- | :--- | :--- |
| `primary-public-subnet-a` | `subnet-06a4d5f4dd24394a7` | `10.0.1.0/24` | Public (Auto-assign public IPv4 enabled) |
| `primary-public-subnet-b` | `subnet-0445bf344ee9d3823` | `10.0.2.0/24` | Public |
| `primary-private-app-a` | `subnet-06dfc652adc538663` | `10.0.11.0/24` | Private Application tier |
| `primary-private-db-a` | `subnet-003c1dcc50646aa5c` | `10.0.21.0/24` | Private Database tier (AZ A) |
| `primary-private-db-b` | `subnet-0fe4ebbb229f84bca` | `10.0.22.0/24` | Private Database tier (AZ B) |

#### Subnet & Auto-Assign IP Evidence
![Created VPC Subnets](screenshots/Screenshot%202026-11-09%20122257.png)
![Auto-Assign Public IPv4 Setting](screenshots/Screenshot%202026-11-09%20122621.png)

### 4.3 Internet Gateway & Route Table (`primary-public-rt` — `rtb-024584db23a3d023e`)

| Destination | Target | Status | Associated Subnets |
| :--- | :--- | :--- | :--- |
| `10.0.0.0/16` | `local` | Active | `primary-public-subnet-a`, `primary-public-subnet-b` |
| `0.0.0.0/0` | `igw-0db553d338026c5ee` (`primary-dr-igw`) | Active | `primary-public-subnet-a`, `primary-public-subnet-b` |

#### Internet Gateway & Route Table Evidence
![Internet Gateway Attached](screenshots/Screenshot%202026-11-09%20122639.png)
![Public Route Table Routes](screenshots/Screenshot%202026-11-09%20123203.png)
![Public Route Table Subnet Associations](screenshots/Screenshot%202026-11-09%20123732.png)

### 4.4 Security Groups

| Security Group | ID | Inbound Rules | Purpose |
| :--- | :--- | :--- | :--- |
| `primary-web-sg` | `sg-08e176c90967b43d4` | **HTTP (TCP 80):** `0.0.0.0/0`<br>**SSH (TCP 22):** `<ADMIN_IP>/32` | Primary healthcare web server access |
| `primary-db-sg` | `sg-077abb7ba09f32e5f` | **MySQL/Aurora (TCP 3306):** Source `sg-08e176c90967b43d4` (`primary-web-sg`) | Isolates RDS MySQL so only the web tier can connect |

#### Security Group Evidence
![Primary Web Security Group](screenshots/Screenshot%202026-11-09%20123911.png)
![Primary Database Security Group](screenshots/Screenshot%202026-11-09%20124022.png)

## 5. Verification & Testing Evidence

### 5.1 Outbound Network & Internet Connectivity (2026-11-09)
* Verified from EC2 instance `ubuntu@ip-10-0-1-66` in `primary-public-subnet-a`.
* `ping -c 4 8.8.8.8` succeeded with **0% packet loss** (`avg rtt = 1.390 ms`).
* `curl -I https://google.com` returned `HTTP/2 301`, confirming DNS resolution and outbound HTTPS routing through `primary-dr-igw`.

![EC2 Network Connectivity Verification](screenshots/Screenshot%202026-11-09%20125733.png)

### 5.2 Healthcare Web Application & Database Write Test (2026-11-09)
* Tested the **Add Dummy Patient Record** form using synthetic non-PHI test data (`Patient Code: PAT003`, `Full Name: Amit Kumar`, `Age: 25`, `Contact: 9000000003`) and verified record persistence.

![Add Dummy Patient Record Application Test](screenshots/Screenshot%202026-11-09%20125816.png)

### 5.3 Cross-Region Replication Test
* **Source Region:** Mumbai (`ap-south-1`)
* **Destination Region:** Singapore (`ap-southeast-1`)
* **Status:** Successful

## 6. Disaster Recovery Failover Procedure

1. **Detect Primary Failure:** Amazon Route 53 health checks detect an outage or degraded health in `ap-south-1`.
2. **Promote RDS Read Replica:** In `ap-southeast-1`, promote the cross-region RDS MySQL Read Replica to a standalone primary database instance.
3. **Verify S3 Replicated Data:** Confirm required object versions are present in the destination S3 bucket in `ap-southeast-1`.
4. **Switch DNS to DR Region:** Route 53 failover routing directs incoming traffic to the standby EC2 application server in Singapore (`ap-southeast-1`).
5. **Validate Application:** Verify that the standby web tier connects to the promoted RDS database and serves patient records properly.

## 7. Security Best Practices

* **No Secrets in Version Control:** Never commit `.pem` SSH private keys (`primary-healthcare-web.pem`, `medicare-dr-key.pem`), AWS access keys, or database passwords to this repository.
* **Network Least Privilege:** Database security group `primary-db-sg` restricts TCP port `3306` exclusively to `primary-web-sg`; SSH port `22` is restricted to a single administrator IP.
* **Synthetic Data Only:** Only synthetic, dummy patient entries (`PAT003`, etc.) are used for testing and demonstrations—never real Protected Health Information (PHI).
* **S3 Bucket Security:** Keep **Block Public Access** enabled, enforce bucket versioning on both source and destination buckets, and scope the IAM replication role strictly to the source and destination buckets.

## 8. Another Screenshorts
![Add Dummy Patient Record Application Test](screenshots/Screenshot%202026-11-09%20130125.png)
![Add Dummy Patient Record Application Test](screenshots/Screenshot%202026-11-09%20142608.png)
![Add Dummy Patient Record Application Test](screenshots/Screenshot%202026-11-09%20143803.png)
![Add Dummy Patient Record Application Test](screenshots/Screenshot%202026-11-09%20145936.png)
![Add Dummy Patient Record Application Test](screenshots/Screenshot%202026-11-09%20145951.png)
![Add Dummy Patient Record Application Test](screenshots/Screenshot%202026-11-09%20164447.png)