---
title: "Grant application permissions to access AWS services through IAM Role"
weight: 2
chapter: false
pre: " <b> 1.2.2 </b> "
---

## Preparation

### Create EC2 Instance

Previous session guide

![Screenshot(348).png](images/1-worklog/1.2-Week2/250916-GrantapplicationpermissionstoaccessAWSservicesthroughIAM/Screenshot_(348).png/)

### Create S3

use command line

aws s3 mb s3://my-bucket-111122223333-ap-southeast-1 --region ap-southeast-1

aws s3 ls

## Use Access Key

### Generate IAM user and access key

![Screenshot (340).png](Screenshot_(340).png)

### User access key

Download csv file to use 

![Screenshot (335).png](Screenshot_(335).png)

![Screenshot (337).png](Screenshot_(337).png)

![Screenshot (345).png](Screenshot_(345).png)

![Screenshot 2025-09-16 103115.png](Screenshot_2025-09-16_103115.png)

error: fill the wrong format access key and bucket name with <>

![Screenshot (346).png](Screenshot_(346).png)

## IAM Role on EC2

Create role and test code on putty follow the instruction of learning materials

![Screenshot (351).png](Screenshot_(351).png)
