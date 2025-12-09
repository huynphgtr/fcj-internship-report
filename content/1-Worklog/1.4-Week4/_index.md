---
title: "Week 4 Worklog"
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:
*   Master infrastructure administration and interact with core services (IAM, VPC, EC2, S3) entirely via the **AWS CLI v2**, fostering an automation-first mindset in operations.
*   Design and deploy a comprehensive data protection strategy using **AWS Backup**, integrating notification mechanisms (SNS) and automated restore testing to guarantee system recoverability.
*   Master the workflow and successfully execute bidirectional virtual machine migration between On-premise environments and AWS using **VM Import/Export**, covering image format handling and advanced security permission configurations.


### Tasks to be carried out this week:
| Day | Task | Start Date | End Date | Source |
| :--- | :--- | :--- | :--- | :--- |
| Mon | **TOPIC: INFRASTRUCTURE MANAGEMENT WITH AWS CLI (PART 1)** <br> - **Theoretical Insights:** <br>&emsp; + AWS CLI v2 Overview: Benefits in automation and cross-platform management. <br>&emsp; + Authentication Mechanisms: Securing Access Keys/Secret Keys and managing environments via **Profiles**. <br>&emsp; + Output Formats (JSON, Table, Text) and utilizing Auto Prompt features. <br> - **Practice:** <br>&emsp; + Environment Setup: Install CLI, execute `aws configure` (Region: ap-southeast-1). <br>&emsp; + IAM Management: Create Groups, Users, and handle Access Keys via command line. <br>&emsp; + Network Deployment: Provision VPC, Subnets, Internet Gateways, and Route Tables purely via CLI commands. | 29/09/2025 | 29/09/2025 | <https://cloudjourney.awsstudygroup.com/> |
| Tue | **TOPIC: AWS CLI (PART 2) & STRATEGIC BACKUP CONCEPTS** <br> - **AWS CLI Practice:** <br>&emsp; + Compute & Security: Create Key Pairs, Security Groups (SSH Port 22), and launch EC2 Instances. <br>&emsp; + Storage & Messaging: Interact with S3 Buckets and publish test messages via SNS. <br>&emsp; + Resource Cleanup: Terminate EC2 and delete VPC/S3 components via CLI to prevent costs. <br> - **AWS Backup Theory:** <br>&emsp; + Defining **RTO** (Recovery Time Objective) and **RPO** (Recovery Point Objective). <br>&emsp; + AWS Backup Architecture: Understanding Backup Plans, Vault Lock, and centralized management. | 30/09/2025 | 30/09/2025 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | **TOPIC: IMPLEMENTING AWS BACKUP AUTOMATION** <br> - **Practice - Preparation Phase:** <br>&emsp; + Initialize S3 Bucket for source code and deploy infrastructure (EC2, SNS, Lambda) using **CloudFormation**. <br> - **Practice - Backup Configuration:** <br>&emsp; + Create **Backup Vault** and define **Backup Plan** (Frequency: Daily). <br>&emsp; + Implement Automatic Resource Assignment via **Tags**. <br> - **Practice - Monitoring:** <br>&emsp; + Use CLI command `put-backup-vault-notifications` to route Backup Events to an SNS Topic. | 01/10/2025 | 01/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| Thu | **TOPIC: RESTORE VERIFICATION & VM IMPORT OVERVIEW** <br> - **Practice - Testing & Verification:** <br>&emsp; + Generate On-Demand Backup and trigger the automation workflow. <br>&emsp; + Verify Pipeline: Backup Complete -> SNS Alert -> Lambda Trigger -> Auto Restore -> App Health Check. <br>&emsp; + Analyze Logs in **CloudWatch** and clean up the Backup Stack. <br> - **VM Import/Export Theory:** <br>&emsp; + Supported Formats (OVA, VMDK, VHD) and technical constraints (Encryption, Boot mode). <br>&emsp; + Prerequisites for S3 Buckets and IAM Roles (vmimport). <br> - **Practice - VM Preparation:** <br>&emsp; + Setup Ubuntu VM (OpenSSH enabled) on VMware/VirtualBox and export the disk image. | 02/10/2025 | 02/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| Fri | **TOPIC: EXECUTING MIGRATION (VM IMPORT/EXPORT)** <br> - **Practice - Import to AWS:** <br>&emsp; + Upload Image to S3 and configure `trust-policy`, `role-policy` for IAM Role. <br>&emsp; + Execute `aws ec2 import-image`, monitor progress, and Launch Instance from the new AMI. <br> - **Practice - Export from AWS:** <br>&emsp; + Configure S3 ACLs (Grant 'Write' permissions to AWS Service). <br>&emsp; + Execute `create-instance-export-task` or `export-image`. <br> - **Weekly Conclusion:** <br>&emsp; + Review and Terminate all resources (EC2, AMIs, S3, Snapshots) created during the week. | 03/10/2025 | 03/10/2025 | <https://cloudjourney.awsstudygroup.com/> |

### Week 4 Achievements:
*   **Mastered Infrastructure Management via CLI (AWS CLI v2):**
    *   Successfully transitioned from a "Click-ops" mindset (manual Console operations) to full resource management (IAM, VPC, EC2, S3) using command lines.
    *   Proficient in configuring multi-environment contexts (**Profiles**), handling JSON/Table outputs, and utilizing `Auto-prompt` to accelerate operations.
    *   Constructed a complete Network Architecture (VPC, Subnets, Internet Gateway, Route Tables) without relying on the Graphical User Interface (GUI).

*   **Architected a Comprehensive Data Protection Strategy:**
    *   Established an automated **AWS Backup** workflow integrated with SNS notifications.
    *   Deployed an **Automated "Test-Restore" Pattern**: implemented Lambda functions to automatically trigger a restore and verify data integrity immediately after backup completion—ensuring RTO/RPO targets are practically valid, not just theoretical.

*   **Executed Hybrid Cloud Migration Workflows:**
    *   Grasped the end-to-end process of packaging On-premise VMs (VMware/VirtualBox) into standard formats (.vmdk/.ova).
    *   Successfully performed **Import** operations (VM to AMI) and **Export** operations (AWS to Local).
    *   Correctly configured complex permissions, including IAM Roles and S3 ACLs, to authorize the VM Import/Export service.


### LESSONS LEARNED
**"Backup is insufficient; Restore is the goal":**
    A backup that has never been tested is potentially just a large corrupted file. Automating the post-backup verification process (as demonstrated with Lambda) is a mandatory standard for Production systems to avoid the "Backup Success, Restore Failed" nightmare.

**The Scalability of CLI:**
    While the Console is excellent for learning, the CLI is the tool for professional engineering. The ability to script repetitive tasks (like bulk user creation or scheduled instance toggling) reduces operational time by 80% and significantly minimizes human error.

**Security in Migration:**
    Moving data between On-premise and Cloud (Import/Export) is the most vulnerable phase for security. It is critical to strictly control S3 access (blocking public access), encrypt data in transit, and sanitize the VM (remove hard-coded credentials) before packaging for migration.