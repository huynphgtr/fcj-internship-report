---
title: "Week 5 Worklog"
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:
*   Master resource classification and management using Tagging strategies, AWS Resource Groups, and AWS CLI operations.
*   Implement Serverless Automation architecture using AWS Lambda and Amazon EventBridge to optimize costs via Auto Start/Stop schedules, integrated with Slack notifications.
*   Deploy a self-hosted centralized monitoring system using Grafana on EC2, securely connected to Amazon CloudWatch via IAM.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Source |
| :--- | :--- | :--- | :--- | :--- |
| 2 | TOPIC: EFFICIENT RESOURCE MANAGEMENT WITH TAGS & RESOURCE GROUPS <br> - **Theoretical Foundation:** <br>&emsp; + Define Tags (Key-Value) and resource classification strategies (Owner, Environment, Cost Center). <br>&emsp; + Understand AWS Resource Groups mechanisms: Grouping based on Tags or CloudFormation Stacks for centralized management. <br> - **Implementation:** <br>&emsp; + **Tagging Operations:** Launch EC2 Instances with tags, perform bulk actions (add/remove tags) via Console. <br>&emsp; + **AWS CLI Usage:** Practice `create-tags` command and filter resources using CLI. <br>&emsp; + **Group Management:** Create a Tag-based Resource Group to filter specific Marketing Instances and perform resource cleanup. | 06/10/2025 | 06/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | TOPIC: COST OPTIMIZATION AUTOMATION WITH AWS LAMBDA (PART 1) <br> - **Serverless Automation Architecture:** <br>&emsp; + Analyze the operational model: Lambda (Compute) integrated with EventBridge (Scheduler). <br>&emsp; + Understand the critical role of IAM Roles in authorizing interactions between Lambda and EC2. <br> - **Implementation:** <br>&emsp; + **Infrastructure Prep:** Setup VPC `lambda-lab`, Public Subnet, and Security Group. <br>&emsp; + **Resource Initialization:** Launch EC2 Instance with the critical identification tag `environment_auto: true`. <br>&emsp; + **Notification Setup:** Create a Slack Workspace and Incoming Webhook for code integration. <br>&emsp; + **Security Config:** Create IAM Role `dc-common-lambda-role` with EC2 and CloudWatch permissions. | 07/10/2025 | 07/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | TOPIC: COST OPTIMIZATION AUTOMATION WITH AWS LAMBDA (PART 2) <br> - **Implementation:** <br>&emsp; + **Logic Building (Coding):** Write Python functions using `boto3` library to handle Start/Stop Instance logic based on Tags. <br>&emsp; + **Function Config:** Configure Environment Variables and integrate Webhook URL. <br>&emsp; + **Scheduling:** Create Amazon EventBridge Rules to trigger functions on a schedule (Rate expression). <br>&emsp; + **Testing & Operations:** Run Test Events, verify Instance state changes on Console, and check Slack notifications. <br>&emsp; + **Cleanup:** Remove all Lab resources. | 08/10/2025 | 08/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | TOPIC: ADVANCED SYSTEM MONITORING WITH GRAFANA ON AWS (PART 1) <br> - **Grafana Overview:** <br>&emsp; + Core features: Visualize, Dynamic Dashboards, and Alerting. <br>&emsp; + Best Practices: Instance Security, Data Source management, and IAM Role vs. IAM User models. <br> - **Implementation:** <br>&emsp; + **Environment Prep:** Create VPC `Grafana-ASG` and Security Group allowing Port 3000 (Web UI) & SSH. <br>&emsp; + **Identity Management:** Create IAM User (retrieve Access Key for Data Source) and IAM Role (CloudWatch/EC2 permissions) to attach to Grafana Server. | 09/10/2025 | 09/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | TOPIC: ADVANCED SYSTEM MONITORING WITH GRAFANA ON AWS (PART 2) <br> - **Implementation:** <br>&emsp; + **Deployment:** SSH into EC2, install Grafana via Yum Repository, start and verify Service status. <br>&emsp; + **Monitoring Config:** Access Web Interface, connect CloudWatch Data Source using generated credentials. <br>&emsp; + **Dashboard Design:** Create charts monitoring `CPUUtilization` metric, customizing Dimension by InstanceID. <br>&emsp; + **Weekly Review:** Recap Automation & Monitoring concepts, terminate all resources to avoid costs. | 10/10/2025 | 10/10/2025 | <https://cloudjourney.awsstudygroup.com/> |

### Week 5 Achievements:

*   **Infrastructure Management:**
    *   Mastered resource classification techniques using **Tags (Metadata)** with standard Key-Value pairs to precisely identify Environments and Owners.
    *   Successfully utilized **AWS CLI** and **Resource Groups** to manipulate, group, and manage resources in bulk, effectively eliminating manual, individual resource handling.
*   **Automation & Cost Optimization:**
    *   Built a robust **Serverless Automation** workflow using AWS Lambda (Python/Boto3) and Amazon EventBridge to automate EC2 Start/Stop schedules, eliminating idle running costs.
    *   Successfully integrated a Real-time Alerting system, pushing Instance status notifications directly to a **Slack Channel** via Incoming Webhooks.
*   **System Monitoring:**
    *   Deployed a complete **Monitoring Dashboard** using Grafana (Self-hosted on EC2) with a successful CloudWatch Data Source connection.
    *   Established visualized charts for critical metrics (specifically `CPUUtilization`) to monitor centralized system health effectively.

### LESSONS LEARNED

*   **"Tagging First" Mindset:** Tagging is not merely for organization; it is the foundation for scalable **Automation** and **Cost Allocation**. Automation scripts should always rely on Tags rather than Hard-coded Resource IDs to ensure scalability and flexibility.
*   **Least Privilege Principle:** While `FullAccess` is convenient for Labs, Production environments require strict permission separation. Lambda should only possess `Start/Stop` permissions, and Grafana should be limited to `ReadMetrics` to ensure security compliance.
*   **Serverless Efficiency:** Utilizing Lambda combined with EventBridge is significantly more efficient than running Cronjobs on a dedicated EC2 instance, as it reduces server management overhead and lowers operational costs.
*   **Authentication Strategy:** deeply understood the distinction between **IAM Roles** (attached to Compute Instances for internal task execution) and **IAM Users** (generating Access Keys for 3rd-party connectors like Grafana Data Sources), avoiding the security risk of embedding credentials directly into code.