# Deployment notes

These notes summarize the academic lab configuration and intended validation sequence, rather than providing a guaranteed reproducible deployment. The instructor-provided application and bootstrap script are not distributed.

## 1. Network layout

Region: us-east-1. VPC: 192.168.0.0/16.

| Subnet | CIDR | AZ | Intended tier |
| --- | --- | --- | --- |
| Public 1 | 192.168.0.0/20 | us-east-1a | Load balancer |
| Public 2 | 192.168.16.0/20 | us-east-1b | Load balancer |
| Public 3 | 192.168.32.0/20 | us-east-1a | Application |
| Public 4 | 192.168.48.0/20 | us-east-1b | Application |
| Public 5 | 192.168.64.0/20 | us-east-1a | Database/storage tier |
| Public 6 | 192.168.80.0/20 | us-east-1b | Database/storage tier |

Attach an internet gateway and configure subnet route table associations as required by the lab.

## 2. Persistence and compute

Create the RDS MySQL database and regional EFS file system before launching the test instance. The lab bootstrap script accepts the database endpoint, database name, database username, database password and EFS ID and mounts EFS on the application instance. Use your own authorized copy of the script and never commit configured credentials. Configure EFS mount targets for application Availability Zones as appropriate.

Create the launch template and Auto Scaling group. Integrate the group with the ALB target group and configure health checks and target tracking. Start with desired capacity 3, minimum 2 and maximum 6.

## 3. Security group design

The following is an appropriate least-privilege configuration pattern for this architecture; exact lab rules were not independently verified.

| Destination | Protocol/port | Recommended source |
| --- | --- | --- |
| ALB | TCP 80 (lab HTTP) | Intended client network |
| Application | TCP 80 | ALB security group |
| RDS MySQL | TCP 3306 | Application security group |
| EFS mount targets | TCP 2049 | Application security group |

For production, use HTTPS, private application and database subnets, Secrets Manager or equivalent managed secret storage, and restricted administration access. Never place database passwords in committed user data.

## 4. Validation sequence

1. Inspect load balancer, target group, route tables, database, launch template, EFS, test instance, Auto Scaling group and security groups.
2. Refresh the application through the ALB to observe serving instance IDs.
3. Insert records and upload sample files, then verify visibility from other instances.
4. Apply load to increase CPU utilization and observe CloudWatch alarm and Auto Scaling capacity.
5. Validate database and EFS behavior on newly launched instances.
6. Terminate lab instances in a controlled test and observe replacement activity. Replacement seeks the *current desired capacity*, which may be six after scale-out.
7. Stop load generation and monitor the scale-in policy; exact timing and final capacity depend on metrics and configuration. Minimum capacity is two, not necessarily the initial desired capacity of three.

This is an academic lab workflow; do not run termination or load tests against production infrastructure. Clean up lab resources when finished to avoid unnecessary cost.
