# Evidence and validation notes

Source: the student's CLO745 project demonstration recording (December 2026). Selected frames were reviewed; no raw video or screenshots containing account identifiers, student details, database endpoints or instance IDs are included.

| Approximate video time | Observed evidence |
| --- | --- |
| 0:34 | EFS console displays an available encrypted regional file system. |
| 3:03 | Application EFS page shows the file system mounted and shared files listed, served by an instance in us-east-1b. |
| 4:51 | CloudWatch high CPU alarm in ALARM state; CPU utilization rises above the displayed 50% threshold. |
| 5:56 | RDS-backed registration page shows records inserted by distinct instance IDs, served by a different instance than some of the insertions. |
| 6:57 | EFS application view displays a file upload operation and existing shared files. |
| 8:31 | Auto Scaling group shows desired capacity 6, scaling limits 2–6, and in-service and terminating instances across two Availability Zones. |
| 9:16 | CloudWatch alarm list shows high and low alarms in OK state. |

## Scope and limitations

The brief required load distribution across three initial instances, scale-out to six, shared RDS and EFS access, instance replacement and subsequent scale-in. The selected frames support the observed evidence above, but do not establish every requested test outcome. In particular, the final scale-in instance count and elapsed recovery time were not verified. No uptime or performance guarantees are claimed.

For additional public evidence, use only screenshots reviewed and redacted for personal information, AWS account/resource identifiers, endpoints, IPs and credentials. Follow course rules regarding publication of graded material.
