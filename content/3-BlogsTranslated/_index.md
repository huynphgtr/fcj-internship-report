---
title: "Translated blog posts"
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

###  [Blog 1 - Automating employee setup and onboarding with Amazon Connect using PingOne](3.1-Blog1/)

This blog provides a solution that integrates PingOne with Amazon Connect to automate employee onboarding for contact centers, improving efficiency, speed, and security. Automating user provisioning and deprovisioning reduces operational errors, ensures consistent access control, and can save up to 95% of the time compared to manual processes. The deployment is done through AWS CloudFormation, requiring configuration parameters from both PingOne and Amazon Connect (such as Client ID, Environment ID, Connect Instance ID, Routing Profile ID, and Security Profile ID). For production environments, the article recommends using an asynchronous architecture with Amazon SQS to effectively handle high transaction volumes (TPS) and avoid API throttling. This solution enables IT teams to focus on more strategic objectives.

###  [Blog 2 - 24/7 Games expands its user base and device platform using AWS](3.2-Blog2/)

This blog tells the story of John Battagline, founder of 24/7 Games, a company that offers more than 270 free online card, puzzle, and classic word games. Starting in 2007 with a Flash-based Solitaire, the company migrated to the Amazon Web Services (AWS) platform in 2012 to gain scalability and low latency, now attracting 10.5 million players worldwide. A key milestone was consolidating separate games into a single app in June 2025, simplifying the user experience and increasing player traffic by 10%. This move also made it easy to expand to new platforms such as the Amazon Kindle Fire tablet (which took less than two weeks to develop) and soon smart TVs. 24/7 Games primarily uses AWS services like Amazon S3, Amazon Route 53, and Amazon CloudFront to operate their platform, aiming to bring their games to every device on the planet while ensuring a consistent and positive experience.

###  [Blog 3 - Announcing third-party storage integrations for AWS Outposts with Dell and HPE](3.3-Blog3/)

AWS has expanded its third-party storage integration program for AWS Outposts to include Dell PowerStore and HPE Alletra Storage MP B10000 systems, alongside existing integrations with NetApp and Pure Storage. This expansion helps organizations move VMware workloads to AWS, retain existing storage infrastructure, or meet strict data residency requirements by keeping data on-premises while using AWS services. The enhanced integration supports both data and boot drives and offers two boot methods: iSCSI SANboot and Localboot. Customers can easily configure Amazon EC2 instances to use external storage through the AWS Management Console. These integrations are supported on Outposts 2U servers and both generations of Outposts rack form factors, and are offered at no extra cost in all AWS Regions that support Outposts. This announcement reinforces AWS’s commitment to providing flexible, enterprise-grade hybrid cloud solutions.