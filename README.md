# three-tier-architecture-project
# AWS Three-Tier Architecture Deployment Using CloudFormation

## Project Overview

This project demonstrates the deployment of a Three-Tier Architecture on AWS using AWS CloudFormation. The infrastructure includes Amazon VPC, EC2 instances, NAT Gateway, Internet Gateway, and Amazon RDS (MySQL).

A Java-based web application is deployed on Apache Tomcat, with Amazon RDS used as the backend database for storing student registration records.

## Architecture

The infrastructure is divided into the following components:

1. **Presentation Tier:** Public EC2 instance acting as the internet-facing entry point.
2. **Application Tier:** Private EC2 instances running the Java web application on Apache Tomcat.
3. **Database Tier:** Amazon RDS MySQL database deployed in private subnets.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Public Subnet | Hosts public EC2 instance |
| Private Subnets | Hosts private EC2 instances and RDS |
| Internet Gateway | Internet connectivity for public subnet |
| NAT Gateway | Outbound internet access for private subnet |
| Elastic IP | Static public IP for NAT Gateway |
| Route Tables | Network traffic routing |
| Amazon EC2 | Compute infrastructure |
| Amazon RDS | Managed MySQL database |
| Security Groups | Network-level access control |
| AWS CloudFormation | Infrastructure as Code |

## Technologies Used

- AWS CloudFormation (YAML)
- Amazon Linux 2023
- Java
- Apache Tomcat 9
- MySQL 8.0
- MySQL Connector/J (JDBC)
- Linux
- Git & GitHub

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| AWS Region | ap-south-1 (Mumbai) |
| VPC CIDR | 10.0.0.0/16 |
| Public Subnet | 10.0.1.0/24 |
| Private Subnet 2 | 10.0.2.0/24 |
| Private Subnet 3 | 10.0.3.0/24 |
| EC2 Instance Type | t3.micro |
| RDS Engine | MySQL 8.0 |
| RDS Instance Class | db.t3.micro |
| Database Name | applicationdb |
| Application Server | Apache Tomcat 9 |

## Project Directory Structure

```text
aws-three-tier-architecture/
│
├── cloudformation/
│   └── three-tier-architecture.yaml
│
├── database/
│   └── schema.sql
│
├── tomcat/
│   └── context.xml.example
│
├── deployment/
│   └── deployment-steps.md
│
├── screenshots/
│   ├── cloudformation-stack.png
│   ├── ec2-instances.png
│   ├── rds-database.png
│   └── application-running.png
│
├── .gitignore
└── README.md
```

## Deployment Steps

### 1. Infrastructure Provisioning

- Created AWS infrastructure using CloudFormation.
- Configured VPC with CIDR block 10.0.0.0/16.
- Created one public subnet and two private subnets.
- Attached Internet Gateway to the VPC.
- Configured NAT Gateway with Elastic IP.
- Created public and private route tables.

### 2. EC2 Configuration

- Launched EC2 instances using Amazon Linux 2023.
- Configured public and private EC2 instances.
- Installed Java and Git on the application server.

### 3. Apache Tomcat Configuration

- Downloaded and installed Apache Tomcat 9.
- Configured Tomcat server.
- Downloaded the Java application repository.
- Copied the WAR file into Tomcat's webapps directory.
- Added MySQL Connector/J to the Tomcat library directory.

### 4. Amazon RDS Configuration

- Created an Amazon RDS MySQL 8.0 instance.
- Configured RDS using private subnets.
- Configured RDS security group to allow MySQL traffic on port 3306 from the EC2 security group.
- Created the applicationdb database.

### 5. Database Configuration

Created a `students` table to store registration details.

**Table: students**

| Column | Data Type |
|---|---|
| student_id | INT (Primary Key, Auto Increment) |
| student_name | VARCHAR(100) |
| student_addr | VARCHAR(100) |
| student_age | VARCHAR(3) |
| student_qual | VARCHAR(20) |
| student_percent | VARCHAR(10) |
| student_year_passed | VARCHAR(10) |

### 6. Application and Database Connectivity

- Configured JDBC DataSource in Tomcat's context.xml.
- Configured MySQL database connectivity using the RDS endpoint.
- Deployed the Java WAR application on Apache Tomcat.
- Tested student registration functionality.

## Application Source Code

The Java WAR application used in this deployment:

[Java WAR Application Repository](https://github.com/harshalfct/jar_and_war)

## Key Learning Outcomes

- Hands-on experience with AWS CloudFormation.
- Infrastructure provisioning using YAML templates.
- VPC networking and subnet configuration.
- Public and private network architecture.
- NAT Gateway and Internet Gateway configuration.
- EC2 instance deployment and Linux administration.
- Java application deployment using Apache Tomcat.
- JDBC connectivity with Amazon RDS MySQL.
- Security Group configuration and database access management.

## Security Considerations

- Database credentials are not included in this repository.
- Private SSH keys are excluded from version control.
- RDS is configured as a private database.
- Database access is restricted through security groups.
- SSH access should be restricted to trusted IP addresses.


GitHub: [Nikitaekhande04](https://github.com/Nikitaekhande04)
