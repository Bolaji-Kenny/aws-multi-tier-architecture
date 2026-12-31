# AWS Multi-Tier Cloud Architecture

**Amazon VPC · EC2 · Application Load Balancer · EC2 Auto Scaling · RDS MySQL · EFS · CloudWatch**

Individual academic project — CLO745 Cloud Architecture, Seneca Polytechnic, Fall 2026.

## Overview

This project demonstrates the infrastructure behind a multi-instance web application in an AWS Academy Learner Lab. The application uses a common relational database and shared file system so that its data is independent of the EC2 instance serving a request. The infrastructure uses load balancing, automated capacity management and monitoring to demonstrate scalability and recovery.

The application and bootstrap script were provided as part of the course. My project focused on configuring the AWS infrastructure, integrating the services and demonstrating their behavior. This repository is a portfolio case study, not an independently authored application or a production-ready infrastructure-as-code deployment.

## Architecture

![AWS multi-tier architecture](architecture.png)

The network design specifies a VPC (192.168.0.0/16) with six public subnets across us-east-1a and us-east-1b. The diagram summarizes logical service relationships and subnet assignments (not exact resource placement); it does not imply private subnets or a multi-AZ RDS deployment.

| Component | Purpose |
| --- | --- |
| VPC, subnets, internet gateway and route tables | Network segmentation and routing |
| Application Load Balancer and target group | Distribute incoming HTTP requests to eligible EC2 targets |
| EC2 launch template and Auto Scaling group | Manage application server capacity across two zones |
| RDS for MySQL | Centralized persistent application records |
| Amazon EFS | Shared file storage mounted by application servers |
| CloudWatch | CPU monitoring and target-tracking scaling alarms |
| Security groups | Control traffic between application, database and storage tiers |

## Scaling configuration

- Minimum capacity: 2 instances
- Initial desired capacity: 3 instances
- Maximum capacity: 6 instances
- Target tracking: average CPU utilization; the recorded high alarm shows a threshold above 50% for three datapoints within three minutes.

## Demonstrated results

- An available encrypted regional EFS file system and an application view showing mounted shared files.
- Database records associated with different EC2 instance IDs and visible from another serving instance.
- CloudWatch CPU utilization increased during the load test, triggering the high alarm.
- Auto Scaling group reached a desired capacity of six with instances in both Availability Zones. A later view shows terminating instances alongside in-service instances during replacement activity.
- A later CloudWatch view shows both scaling alarms in OK state.

See [validation notes](evidence/README.md) for video timestamps and limitations. The source recording is not included because it displays personal and lab resource identifiers.

## Lessons and next steps

- Shared persistent storage allows application servers to be treated as replaceable compute capacity.
- An Auto Scaling group replaces instances to maintain its current desired capacity; scale-in is a separate policy decision.
- For a production design, place application and database tiers in private subnets, restrict security group sources, use managed secrets and HTTPS, and evaluate multi-AZ database resilience. These are recommendations, not claims about the lab deployment.

See [deployment notes](docs/deployment-notes.md) for the configuration sequence and security considerations.

## Attribution

CLO745 individual final project, Seneca Polytechnic (Fall 2026). Course-provided topology and application/user-data materials informed the lab. The architecture illustration and this portfolio summary are documentation of the project. No instructor-supplied code, credentials, account IDs, endpoint values or raw recordings are distributed here.
