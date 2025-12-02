---
title: "Create AWS Account"
weight: 1
chapter: false
pre: " <b> 1.1.1 </b> "
---

### Overview

In this first lab, you will create your new **AWS** account and use Multi-Factor Authentication (**MFA**) to enhance your account security. Next, you will create an **Administrator Group** and **Admin User** to manage access to resources in your account instead of using the root user. Finally, we will guide you through account authentication with **AWS Support** in case you encounter authentication issues.

### AWS Account

**An AWS account** is the fundamental container for all the AWS resources you can create as an AWS customer. By default, each AWS account includes a *root user*. The *root user* has full access within your AWS account, and root user permissions cannot be restricted. When you first create your AWS account, you will access it as the *root user*.

As a best practice, avoid using the AWS account *root user* for any task where it’s not necessary. Instead, create a new IAM user for each person requiring administrator access. Subsequently, users in the administrators user group should set up the user groups, users, and so on, for the AWS account. All future interactions should be through the AWS account’s users and their own keys instead of the root user. However, to perform certain account and service management tasks, you must log in using the root user credentials.

### Multi-Factor Authentication (MFA)

**MFA** adds an extra layer of security by requiring users to provide unique authentication from an AWS-supported MFA mechanism in addition to their regular sign-in credentials when accessing AWS websites or services.

### IAM User Group

An **IAM User Group** is a collection of IAM users. User groups allow you to specify permissions for multiple users, simplifying the management of those users’ permissions. Any user in that user group automatically inherits the permissions assigned to the user group.

### IAM User

An **IAM User** is an entity you create in AWS to represent the person or application that interacts with AWS. A user in AWS consists of a name and credentials. Note that an IAM user with administrator permissions is not the same as the AWS account root user.

### AWS Support

AWS Basic Support offers all AWS customers access to our Resource Center, Service Health Dashboard, Product FAQs, Discussion Forums, and Support for Health Checks – at no additional charge. Customers seeking a deeper level of support can subscribe to AWS Support at the Developer, Business, or Enterprise level.

Customers who choose AWS Support receive one-on-one, fast-response support from AWS engineers. The service assists customers in using AWS’s products and features. With pay-by-the-month pricing and unlimited support cases, customers are freed from long-term commitments. Customers with operational issues or technical questions can contact a team of support engineers and receive predictable response times and personalized support.

### AWS Management Console

The **AWS Management Console** provides a simple web interface for AWS users.

### Main Content

1. [Creating a New AWS Account](https://000001.awsstudygroup.com/1-create-new-aws-account/)
2. [Setting Up MFA for the AWS Account Root User](https://000001.awsstudygroup.com/2-mfa-setup-for-aws-user-root/)
3. [Creating Administrator Accounts and Groups](https://000001.awsstudygroup.com/3-create-admin-user-and-group/)
4. [Getting Support for Account Authentication](https://000001.awsstudygroup.com/4-verify-new-account/)
5. [Explore and Configure the AWS Management Console](https://000001.awsstudygroup.com/5-explore-and-configure-the-aws-management-console/)
6. [Creating Support Case](https://000001.awsstudygroup.com/6-support-cases/)

### Creating new AWS Account

Account ID: 313712213904

Canonical user ID: 8013fa0019d9c6a0eab0353744e0397612a6253336ccc66eb8f15510e36993a1

### Important

The following AWS Identity and **Access Management (IAM) actions will reach the end of standard support on July 2023**: `aws-portal:ModifyAccount` and `aws-portal:ViewAccount`. See the [Using fine-grained AWS Billing actions](https://000001.awsstudygroup.com/1-create-new-aws-account/link_to_documentation) to replace these actions with fine-grained actions so you have access to AWS Billing, AWS Cost Management, and AWS accounts consoles.

If you created your AWS account or AWS Organizations Management account before March 6, 2023, the fine-grained actions will be effective starting July 2023. We recommend you to add the fine-grained actions, but not remove your existing permissions with `aws-portal` or `purchase-orders` prefixes.

If you created your AWS account or AWS Organizations Management account on or after March 6, 2023, the fine-grained actions are effective immediately.

AWS assigns the following unique identifiers to each AWS account:

- **AWS account ID**: A 12-digit number, such as `012345678901`, that uniquely identifies an AWS account. Many AWS resources include the account ID in their Amazon Resource Names (ARNs). The account ID portion distinguishes resources in one account from the resources in another account. If you’re an AWS Identity and Access Management (IAM) user, you can sign in to the AWS Management Console using either the account ID or account alias. While account IDs, like any identifying information, should be used and shared carefully, they are not considered secret, sensitive, or confidential information.
- **Canonical user ID**: An alpha-numeric identifier, such as `79a59df900b949e55d96a1e698fbacedfd6e09d98eacf8f8d5218e7cd47ef2be`, that is an obfuscated form of the AWS account ID. You can use this ID to identify an AWS account when granting cross-account access to buckets and objects using Amazon Simple Storage Service (Amazon S3). You can retrieve the canonical user ID for your AWS account as either the root user or an IAM user.

You must be authenticated with AWS to view these identifiers.

### Warning

**Do not provide your AWS credentials** (including passwords and access keys) to a third party that needs your AWS account identifiers to share AWS resources with you. Doing so would give them the same access to the AWS account that you have.

### **MFA for AWS Accounts**

**Multi-Factor Authentication (MFA): Xác thực đa yếu tố**

- [1. Setup with Virtual MFA Device](https://000001.awsstudygroup.com/2-mfa-setup-for-aws-user-root/#1-setup-with-virtual-mfa-device)
    
    By setting up Multi-Factor Authentication, you add an extra layer of security to your AWS account, helping to protect your valuable resources and data.
    

- [2. Setup with U2F Security Key](https://000001.awsstudygroup.com/2-mfa-setup-for-aws-user-root/#2-setup-with-u2f-security-key)
    
    U2F Security Key is an open authentication protocol that allows users to access online services with a unique security key without using any software.
- [3. Setup with Other Hardware MFA Device](https://000001.awsstudygroup.com/2-mfa-setup-for-aws-user-root/#3-setup-with-other-hardware-mfa-device)

### Create admin group and admin user

- Create admin group

- Create IAM user

- Create Access key

### Account Authenticate Support

Support when there no SMS or calls from AWS will be received

### Explore and Configure AWS Management Console

The [AWS Management Console](https://console.aws.amazon.com/) is a web-based application that contains and provides centralized access to all individual AWS service consoles. You can use Unified Navigation in the AWS Management Console to search for services, view notifications, access AWS CloudShell, access account and billing information, and customize your general console settings. The home page of the AWS Management Console is called AWS Console Home. From AWS Console Home, you can manage your AWS applications and access all other individual service consoles. You can also customize AWS Console Home to show other helpful information about AWS and your resources by using widgets. You can add, remove, and rearrange widgets such as **Recently visited**, **AWS Health**, and more.

- Set up default region: Singapore
- Search with AWS Management Console
- Add and Remove Favorite Service
- Create and use Dashboard Widget

### Creating Support Case

Introduction and Guide to create a support case when needed, have also available form to fill 

---

## Summary of Today's Learning: Creating and Securing an AWS Account

Today I learned about the process of creating and securing an AWS account, with a focus on best practices for account management and security. Here's a summary of the key points covered:

### 1. AWS Account Creation

I set up a new AWS account with my account ID (313712213904) and learned about unique identifiers like the AWS account ID and Canonical user ID that AWS assigns to each account.

### 2. Account Security with Multi-Factor Authentication (MFA)

I implemented MFA to enhance the security of my AWS account, exploring different options including:

- Virtual MFA Device using authenticator apps
- U2F Security Key authentication (physical security key option)
- Other hardware MFA device options

### 3. Administrative Access Management

I created an Administrator Group and Admin User instead of using the root user for day-to-day operations, following AWS best practices for access management. This included:

- Setting up an admin IAM group with appropriate permissions
- Creating an IAM user with admin privileges
- Generating access keys for programmatic access

### 4. AWS Management Console Exploration

I learned how to navigate and customize the AWS Management Console, including:

- Setting Singapore as my default region
- Using the search functionality
- Adding and removing favorite services
- Creating and using dashboard widgets

### 5. Support Resources

I learned about account authentication support options and how to create support cases when needed.

### Key Takeaways

The importance of securing AWS accounts with MFA

Following the principle of least privilege by using IAM users instead of the root account

Effectively navigating and customizing the AWS Management Console

Understanding AWS account identifiers and their purposes

Knowing how to access AWS support when needed