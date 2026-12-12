# Huawei-Cloud-Computing-and-Storage-Lab
Deployed a Discuz! Forum on Huawei Cloud using ECS, IMS (Images), SFS (Scalable File Service), and Security Groups.

# Huawei Cloud: Computing and Storage Architecture Lab

## 📌 Overview
This repository contains a comprehensive hands-on lab demonstrating the deployment of a scalable, secure, and highly available web application architecture on Huawei Cloud (Region: AP-Singapore). The primary objective of this project was to understand how to utilize custom Images (IMS) for rapid server provisioning, deploy a database securely, and configure shared storage using Scalable File Service (SFS).

The environment hosts a live **Discuz! Forum** application. To ensure strict security and separation of duties, the architecture is segmented into a Web Subnet and a Database Subnet, each protected by dedicated Security Groups. Shared storage is mounted to the web server to handle dynamic file uploads, while the database is initialized using a pre-configured custom Image.

## 🏗️ Architecture Diagram
![Architecture Diagram](architecture.png)
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/73c033ae-5c3d-40a9-920f-716c58e18415" />


## 🌐 Network Design and Infrastructure
The entire infrastructure is built within a custom Virtual Private Cloud (VPC) named `vpc-primary`. To ensure security and logical isolation, the network is divided into two distinct subnets:
*   **subnet-web:** Hosts the public-facing web server (`ecs-web`) and is accessible from the internet via an Elastic IP (EIP).
*   **subnet-db:** Hosts the MySQL database server (`ecs-db`) and is completely isolated from direct internet access.

  <img width="1459" height="471" alt="image" src="https://github.com/user-attachments/assets/990af21f-3cbf-4c2b-ad0f-20d8072102b5" />


Security is enforced using two dedicated Security Groups. The `sg-web` allows HTTP and SSH traffic from the internet, while `sg-db` is strictly configured to only allow MySQL traffic (Port 3306) originating from the `sg-web` security group.

<img width="1416" height="563" alt="image" src="https://github.com/user-attachments/assets/6353474d-b0fb-43d7-be5a-e4bb7d3707f0" />


## 🚦 Key Implementations & Configurations

### 1. Custom Image Management (IMS)
To streamline the deployment of the database tier, a custom Image was created using Huawei Cloud's Image Management Service (IMS). A base ECS instance was configured with MySQL, and an image (`ecs-db-img`) was generated. This image was then used to rapidly launch the production database server (`ecs-db`), ensuring consistency and reducing manual configuration time.

<img width="1239" height="645" alt="image" src="https://github.com/user-attachments/assets/b11d263f-f619-4ced-93f1-04c3df63e2cc" />


### 2. Scalable File Service (SFS) Integration
To handle shared storage requirements for the forum's uploaded files, an SFS Turbo file system was provisioned. A dedicated directory was created on the web server (`ecs-web`), and the SFS file system was mounted using the Linux CLI. This ensures that storage can scale independently of the compute resources, and provides a centralized location for web assets.

<img width="1632" height="489" alt="image" src="https://github.com/user-attachments/assets/60602030-31ee-416a-910a-525428bcc94d" />


### 3. Web Server & Application Deployment
The web server (`ecs-web`) was deployed using a custom Bash script. This script automated the installation of the Apache HTTP server, deployed the Discuz! Forum application files, and configured the necessary permissions. The application was then successfully connected to the backend MySQL database using the private IP address.

## 🧪 Connectivity & Verification Tests

To validate the architecture, the following tests were conducted and documented:
1.  **Database Connection Test:** The Discuz! Forum installation was successfully completed by connecting to the `ecs-db` server, proving that the Security Group rules and subnet routing were functioning correctly.

<img width="1459" height="660" alt="image" src="https://github.com/user-attachments/assets/ec17666b-0e25-46ba-9f21-0d0a79632fd4" />

  
2.  **SFS Mount Verification:** The `mount -l` command was executed on the web server to confirm that the SFS Turbo file system was successfully attached and accessible by the application.
3.  **Public Access Test:** The Elastic IP (EIP) was accessed via a web browser (`http://<EIP>/forum.php`), and the Discuz! Forum loaded successfully, proving internet connectivity and web server configuration.

   <img width="1194" height="668" alt="image" src="https://github.com/user-attachments/assets/f0c05369-8cd6-4f5a-ab2b-69edbd03c301" />


## 🚀 Deployment Steps Summary
1.  Created VPC, subnets, and configured Security Groups.
2.  Provisioned an ECS instance, installed MySQL, and created a custom image via IMS.
3.  Deployed the database server (`ecs-db`) using the custom image.
4.  Created an SFS Turbo file system and mounted it to the web server.
5.  Launched the web server (`ecs-web`) and deployed the Discuz! Forum via a Bash script.
6.  Bound an Elastic IP (EIP) to the web server for public access.

## 🧹 Cleanup Steps
After completing the lab and capturing the necessary evidence, all resources were properly cleaned up to avoid unnecessary billing:
1.  Unbound and released the Elastic IP (EIP).
2.  Deleted the SFS Turbo file system.
3.  Deleted the custom IMS Image.
4.  Terminated the ECS instances (`ecs-web` and `ecs-db`).
5.  Deleted the Security Groups and the VPC.

## 👨‍💻 Author
**Oshaque Ali**
- Cloud & DevOps Enthusiast
- GitHub: [oshaqueali2003-eng](https://github.com/oshaqueali2003-eng)
