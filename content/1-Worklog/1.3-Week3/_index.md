---
title: "Week 3 Worklog"
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:
* Understand and implement a complete multi-tier application infrastructure using Lightsail, EC2, RDS Multi-AZ, and a production-ready VPC networking model.
* Operate Auto Scaling Group combined with Application Load Balancer to ensure high availability, elasticity, and stable application performance.
* Practice all scaling modes — manual, scheduled, dynamic, and predictive — and understand when and why each scaling strategy should be applied.
* Optimize security and cost by applying Static IP management, least-privilege Security Groups, snapshots, and vertical scaling techniques.
* Build a comprehensive monitoring system using Amazon CloudWatch, including metrics analysis, log insights, metric filters, alarms, and fully customized dashboards.


### Tasks to be carried out this week:
| Day     | Work Summary      | Start Date | Completion Date | Source       |
| ------------- | ----------------- | ---------- | --------------- | ----------------------- |
| **Monday**    | **Theory:**<br> - Overview of AWS Lightsail architecture & cost-optimization mechanisms.<br> - Static IP, DNS, Security Groups, and attack surface minimization.<br> - Centralized Database architecture & High Availability.<br><br>**Practice:**<br> - Created Lightsail Managed Database (MySQL) with HA.<br> - Launched initial WordPress, PrestaShop and Akaunting instances using blueprints.                                                                                                                                               | 22/09/2025 | 22/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |
| **Tuesday**   | **Theory:**<br> - Snapshot strategy (manual vs automated) and backup planning.<br> - Vertical Scaling and Lightsail monitoring fundamentals.<br><br>**Practice:**<br> - Configured WordPress using WP-CLI connecting to centralized DB.<br> - Set up PrestaShop & Akaunting, updated credentials and application domain.<br> - Assigned Static IPs to all instances to ensure stable public endpoints.                                                                                                                                            | 23/09/2025 | 23/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |
| **Wednesday** | **Theory:**<br> - Auto Scaling Group, Launch Template, ALB & Target Group fundamentals.<br> - Scaling strategies: Manual, Dynamic, Scheduled & Predictive.<br> - RDS Multi-AZ & High Availability concept.<br><br>**Practice:**<br> - Built VPC Lab with 3 Public and 3 Private Subnets across multiple AZs.<br> - Deployed RDS Multi-AZ + Subnet Group + security groups following least-privilege model.<br> - Launched EC2, installed Node.js, PM2, and connected backend to RDS.                                                              | 24/09/2025 | 24/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |
| **Thursday**  | **Theory:**<br> - ALB & ASG health check mechanisms.<br> - Cost optimization principles in EC2 scaling.<br> - Stateless application model when deploying scalable applications.<br><br>**Practice:**<br> - Created AMI → built Launch Template → created ASG.<br> - Configured ALB & Target Group (port 5000).<br> - Performed scaling tests: Manual, Scheduled, Dynamic, Predictive.<br> - Upgraded WordPress instance using Vertical Scaling + Static IP swap.                                                                                  | 25/09/2025 | 25/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |
| **Friday**    | **Theory:**<br> - CloudWatch Metrics, Logs, Log Insights, Metric Filters, Alarms & Dashboards.<br> - Detecting security events through log patterns.<br> - Log retention strategy & cost optimization.<br><br>**Practice:**<br> - Deployed CloudWatch Workshop Stack using CloudFormation.<br> - Analyzed CPU, EBS metrics, used annotations and search queries.<br> - Created Metric Filter (ERROR) → created SNS-based Alarm.<br> - Built CloudWatch Dashboard aggregating metrics & logs.<br> - Cleaned up all resources used during the week. | 26/09/2025 | 26/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |

### Week 3 Achievements:

* Successfully deployed multi-application architecture on AWS Lightsail: configured WordPress, PrestaShop, and Akaunting to share a centralized database, ensuring stability and scalability.
* Completed the full Vertical Scaling workflow: created snapshots, launched new instances from snapshots, swapped Static IPs, and optimized operational cost.
* Built a production-aligned network foundation: created a multi-AZ VPC with public/private subnets, configured Security Groups with least-privilege access, created a Subnet Group for Multi-AZ RDS, and connected the backend application to RDS successfully.
* Implemented the complete Auto Scaling and Load Balancing pipeline: created AMI → Launch Template → Auto Scaling Group → Target Group → Application Load Balancer; practiced all four scaling strategies (Manual, Scheduled, Dynamic, Predictive).
* Operated a full CloudWatch monitoring stack: analyzed Metrics and Logs, used Log Insights queries, built Metric Filters to detect ERROR events, configured SNS-based Alarms, and created a real-time monitoring Dashboard.


### Lessons Learned:

* Applications must be designed as **stateless** to ensure scalability and seamless scale-out behavior.
* Always validate database connectivity before configuring the application to avoid most deploy-time issues.
* Monitoring is not just observation—annotations, math expressions, and metric filters significantly shorten troubleshooting time.
* Security and cost optimization must go together: disable SSH when not needed, and set proper log retention to avoid silent cost accumulation.
* Naming conventions are critical: a single incorrect character in the ASG or metric namespace can break Predictive Scaling or CloudWatch configurations.
* Cleaning up resources after each practice session is essential to prevent unnecessary cloud charges and maintain a clean environment.
