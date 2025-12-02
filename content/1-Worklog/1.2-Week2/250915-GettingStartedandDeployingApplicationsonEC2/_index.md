---
title: "Getting Started and Deploying Applications on EC2"
weight: 1
chapter: false
pre: " <b> 1.2.1 </b> "
---
### Introduction

Amazon EC2 provides scalable computing capacity in the AWS Cloud, allowing you to launch virtual servers on demand without investing in hardware upfront. This service forms the foundation for many cloud workloads, from web applications to enterprise databases.

### Amazon Elastic Compute Cloud (EC2)

Amazon Elastic Compute Cloud (Amazon EC2) provides on-demand, scalable computing capacity within the Amazon Web Services (AWS) Cloud. Utilizing Amazon EC2 reduces hardware expenses, enabling faster application development and deployment. It empowers you to:

- Launch as many or as few virtual servers as needed
- Configure security and networking settings
- Manage storage resources
- Scale capacity up or down based on computing requirements

EC2 functions similarly to conventional servers but offers rapid initialization, robust resource scalability, and versatile flexibility. It supports a variety of workloads, including web hosting, applications, databases, authentication services, and other enterprise tasks.

### Amazon EC2 Instance Types

Instance types define the following attributes:

- **Compute**: CPU options include Intel, AMD, AWS Graviton (ARM-based), and GPU processors
- **Memory**: RAM allocation varies by instance family
- **Storage**: Options for local instance storage and network-attached EBS volumes
- **Network Performance**: Bandwidth capabilities from moderate to 100+ Gbps

### Amazon Machine Images (AMI) and Storage Options

- Operating system and its configuration
- Application server and applications
- Launch permissions defining which AWS accounts can use the AMI
- Block device mapping that specifies the volumes to attach

AMI options include:

- AWS-provided AMIs with common operating systems
- AWS Marketplace AMIs with pre-configured software packages
- Custom AMIs created from your existing EC2 instances

Storage options for EC2 include:

- **Amazon EBS volumes**: Persistent, network-attached storage that exists independently of instance lifecycle
- **Instance store volumes**: Temporary storage that’s physically attached to the host computer

### Security and Access Management

🔒 **Security Note**: EC2 instances use multiple security mechanisms:

- **Key pairs**: Public-private key pairs for secure SSH access to instances
- **Security groups**: Virtual firewalls that control inbound and outbound traffic
- **Network ACLs**: Stateless packet filtering at the subnet level
- **IAM roles**: Secure method to grant permissions to applications running on EC2

### Key Features of Amazon EC2

### Elastic Infrastructure (Cơ sở hạ tầng đàn hồi ? )

- Scale capacity up or down automatically with Amazon EC2 Auto Scaling
- Distribute traffic across instances using Elastic Load Balancing
- Attach and detach resources dynamically as needed

### Networking Capabilities

- **Virtual Private Clouds (VPCs)**: Logically isolated networks with complete control over the virtual environment
- **Elastic IP Addresses**: Static IPv4 addresses for dynamic cloud computing
- **Placement Groups**: Control instance placement strategy for performance or availability needs

### High Availability Options

- Deploy across multiple **Availability Zones** for fault tolerance
- Use **Local Zones** for low-latency compute near population centers
- Leverage **AWS Outposts** for hybrid deployments in your own data center
- Utilize **Wavelength Zones** for ultra-low latency applications at the edge of 5G networks

### Resource Management

- **Tags**: Metadata that you can create and assign to your Amazon EC2 resources for organization and billing
- **Resource Groups**: Group related resources for easier management
- **AWS CloudFormation**: Infrastructure as code for repeatable deployments

### Monitoring and Management

- **Amazon CloudWatch**: Monitor performance and set alarms
- **AWS CloudTrail**: Track API calls for security analysis and operational troubleshooting
- **AWS Systems Manager**: Manage EC2 instances at scale with operational insights

### Preparation

- Create VCP for Windows Instance
- Create Security Group For Win Instance

### Amazon EC2 Basic

- Modify Instance Type
- Create And Manage EBS Snapshots
- Create Custom AMI
- Launch Instance from a Custom AMI