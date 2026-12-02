# AWS Week 2 – Deploy a Highly Available Web Application

## Project Overview

This project was completed as part of the **IT-Simplera Solutions AWS Cloud Computing Internship – Week 2 Assignment**.

The objective was to deploy a sample web application using two Amazon EC2 instances and an Application Load Balancer (ALB), configure health checks, and test backend failure and recovery.

**Project status:** Deployment, testing and cleanup completed. AWS application resources have been deleted, so this is a project record and not a live deployment.

## AWS Environment

- **Cloud Provider:** Amazon Web Services (AWS)
- **Region:** US East (N. Virginia) – `us-east-1`
- **VPC:** `vpc1-vpc`
- **VPC CIDR:** `10.20.0.0/16`
- **Operating System:** Amazon Linux 2023
- **Web Server:** Nginx

## Architecture

The application used an internet-facing Application Load Balancer to forward HTTP traffic to two EC2 instances across two Availability Zones.

## Network Configuration

| Resource | CIDR          | Availability Zone |
| -------- | ------------- | ----------------- |
| VPC      | 10.20.0.0/16  | us-east-1         |
| publicA  | 10.20.1.0/24  | us-east-1a        |
| publicB  | 10.20.2.0/24  | us-east-1b        |
| appA     | 10.20.11.0/24 | us-east-1a        |
| appB     | 10.20.12.0/24 | us-east-1b        |

The public route table used an Internet Gateway route. The private route table retained the local VPC route.

**Implementation note:** The EC2 instances were deployed in `publicA` and `publicB` during this implementation. The `appA` and `appB` private subnets were created but were not used for the EC2 instances. Using private subnets for application servers is the preferred production architecture.

## EC2 Instances

Two Amazon Linux 2023 EC2 instances hosted the sample web pages.

| Instance   | Availability Zone | Webpage output  |
| ---------- | ----------------- | --------------- |
| WebServer1 | us-east-1a        | `week2 server1` |
| Webserver2 | us-east-1b        | `WEEK2 Server2` |

### Nginx Installation

The following commands were used on both instances:

```bash
sudo dnf install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

Each instance was configured with a different webpage output to identify the responding backend.

## Security Groups

**ALB Security Group**

- Inbound HTTP – TCP port 80
- Source: `0.0.0.0/0`

**EC2 Security Group**

- Inbound HTTP – TCP port 80
- Source restricted to the ALB security group

## Target Group

- **Name:** `week2targetgrup`
- **Target type:** Instances
- **Protocol:** HTTP
- **Port:** 80
- **Health check path:** `/`
- **Success code:** 200

Both EC2 instances were registered as targets.

## Application Load Balancer

- **Name:** `ALB`
- **Scheme:** Internet-facing
- **IP address type:** IPv4
- **Listener:** HTTP – port 80
- **Availability Zones:** us-east-1a and us-east-1b
- **Subnets:** publicA and publicB
- **Forwarding target:** `week2targetgrup`

Historical ALB DNS name used during testing:

`alb-1963576889.us-east-1.elb.amazonaws.com`

The ALB has since been deleted during cleanup. This DNS name is therefore not a live application URL.

## Testing and Results

### Test 1 – Initial Target Health

Both EC2 instances showed **Healthy** in the target group.

### Test 2 – Backend Failure Simulation

Nginx was stopped on WebServer1:

```bash
sudo systemctl stop nginx
```

Observed target health:

- WebServer1 – Unhealthy
- Webserver2 – Healthy

### Test 3 – Backend Recovery

Nginx was restarted on WebServer1:

```bash
sudo systemctl start nginx
```

After the health checks completed, both instances returned to **Healthy** status.

These tests demonstrated target health monitoring and backend recovery.

## Cleanup

After testing, the following resources were deleted to avoid ongoing AWS charges:

- Application Load Balancer
- Target group
- EC2 instances
- Assignment-specific security groups, where no longer required

The VPC, subnets, route tables and Internet Gateway were retained.

## Skills Practised

- Amazon VPC and subnet configuration
- Availability Zones
- Amazon EC2
- Nginx web server setup
- Application Load Balancer
- Target group registration
- Security group configuration
- Health checks and backend recovery
- AWS resource cleanup

## Conclusion

This project provided hands-on experience deploying a sample web application using Amazon EC2 and an Application Load Balancer. It covered network configuration, HTTP traffic forwarding, target health monitoring and backend recovery testing.

**Intern:** Lekshmi A
**Program:** IT-Simplera Solutions – AWS Cloud Computing Internship
**Assignment:** Week 2
