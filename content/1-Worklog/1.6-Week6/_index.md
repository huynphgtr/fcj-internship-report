---
title: "Week 6 Worklog"
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:
*   Architect an advanced IAM permission system, controlling EC2 resource access based on Resource Tags and specific Regions.
*   Deploy large-scale operational management using AWS Systems Manager (SSM), executing Patching and Remote Run Command operations without SSH/RDP.
*   Master Infrastructure as Code (IaC) techniques with AWS CloudFormation from basic to advanced levels (StackSets, Drift Detection) for consistent infrastructure deployment.


### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Source |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **TOPIC: ADVANCED SECURITY - ACCESS CONTROL WITH IAM & TAGS** <br><br>- **Theoretical Understanding:** <br>&emsp; + The "Least Privilege" principle in practice. <br>&emsp; + IAM Policy Conditions mechanism: Restricting permissions based on Resource Tags and Regions. <br><br>- **Implementation (Lab):** <br>&emsp; + **Setup:** Create Admin IAM User/Group and design 5 distinct Policies (List, Create Tags, Run Instances...). <br>&emsp; + **Implementation:** Create IAM Role `ec2-admin-team-alpha` attaching conditional policies (allow actions only if Tag `Team=Alpha`). <br>&emsp; + **Verification:** Perform "Switch Role" and test scenarios: correct/incorrect Tags, unauthorized Region access to validate security logic. | 13/10/2025 | 13/10/2025 | |
| 3 | **TOPIC: AUTOMATED OPERATIONS MANAGEMENT WITH AWS SYSTEMS MANAGER (SSM)** <br><br>- **Theoretical Understanding:** <br>&emsp; + SSM Overview: Infrastructure management without SSH/RDP. <br>&emsp; + Patch Manager: Automating OS and Application patching. <br>&emsp; + Run Command: Secure remote command execution at scale. <br><br>- **Implementation (Lab):** <br>&emsp; + **Setup:** Create VPC, launch 2 Windows Instances. Configure IAM Role with mandatory `AmazonSSMManagedInstanceCore` policy. <br>&emsp; + **Operation:** Check Managed Nodes status in Fleet Manager. Perform manual Patching (Scan & Install). <br>&emsp; + **Remote Command:** Use Run Command to execute PowerShell (`net user`) on multiple instances simultaneously and push logs to S3. | 14/10/2025 | 14/10/2025 | |
| 4 | **TOPIC: INFRASTRUCTURE AS CODE WITH CLOUDFORMATION (BASIC)** <br><br>- **Theoretical Understanding:** <br>&emsp; + IaC concepts and CloudFormation benefits (Consistency, Safety). <br>&emsp; + Template Structure (YAML/JSON): Parameters, Resources, Outputs, Intrinsic Functions (`!Ref`, `!GetAtt`). <br><br>- **Implementation (Lab):** <br>&emsp; + **Environment:** Setup AWS Cloud9 as IDE, install `cfn-lint`. <br>&emsp; + **Deploy:** Write `singleec2instance.yaml` Template to create an EC2 and Security Group. <br>&emsp; + **Validate:** Check template syntax and execute `create-stack` via CLI. Verify results on Console. | 15/10/2025 | 15/10/2025 | |
| 5 | **TOPIC: INFRASTRUCTURE AS CODE WITH CLOUDFORMATION (ADVANCED)** <br><br>- **Theoretical Understanding:** <br>&emsp; + Custom Resources (Lambda integration), Mappings, StackSets (Multi-region/Multi-account). <br>&emsp; + Drift Detection: Identifying configuration deviations. <br><br>- **Implementation (Lab):** <br>&emsp; + **Scenario 1:** Use Custom Resources to auto-generate SSH Key Pairs stored in SSM Parameter Store. <br>&emsp; + **Scenario 2:** Deploy StackSets to provision resources across multiple Regions simultaneously. <br>&emsp; + **Scenario 3:** Perform Drift Detection by manually modifying resources and running checks to visualize discrepancies. | 16/10/2025 | 16/10/2025 | |
| 6 | **WEEKLY REVIEW & RESOURCE CLEANUP** <br><br>- **Review:** Systematize the mindset shift from Manual Management (IAM Tagging) -> Centralized Management (SSM) -> Automated Code (CloudFormation). <br>- **Cleanup:** <br>&emsp; + CloudFormation: Delete all Stacks and StackSets (Important: delete in dependency order). <br>&emsp; + SSM: Terminate Windows EC2 instances and delete log S3 buckets. <br>&emsp; + IAM: Delete experimental Roles and Policies. | 17/10/2025 | 17/10/2025 | |


### Week 6 Achievements:
*   **Security Governance:**
    *   Successfully designed an **ABAC** (Attribute-Based Access Control) model using IAM Policy Conditions. Verified resource isolation between teams (Alpha vs. Beta) and Region Restrictions without needing separate AWS accounts.
*   **System Operations:**
    *   Eliminated dependency on Bastion Hosts/SSH keys by leveraging **AWS Systems Manager (SSM)**.
    *   Successfully executed automated Patching and mass Run Command operations on Windows fleets, demonstrating scalable Fleet Management capabilities.
*   **Infrastructure as Code (IaC):**
    *   Shifted mindset from "ClickOps" to "DevOps" by deploying infrastructure via **CloudFormation**.
    *   Mastered **Drift Detection** to identify unauthorized manual configuration changes (Configuration Drift), ensuring infrastructure integrity in Production.


### LESSONS LEARNED
*   **The Power of IAM Conditions:** Security is not just "Who can do what" but "Where and on Which resources". Integrating Tags into IAM Policies is the optimal strategy for managing Multi-tenant environments.
*   **Immutable Infrastructure Mindset:** With CloudFormation, manual changes on the Console should be strictly avoided. Always modify the Code (Template) and Update Stack. Use Drift Detection regularly to enforce this discipline.
*   **Zero-Trust with SSM:** operating without opening ports 22 (SSH) or 3389 (RDP) to the Internet is a major security upgrade. SSM Session Manager and Run Command should replace traditional access methods entirely.