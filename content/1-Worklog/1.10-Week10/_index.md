---
title: "Week 10 Worklog"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---
## Week 10: Optimization and Security

### Week 10 Objectives:

  * Refactor and optimize core API Lambdas for improved Cold Start performance and cost.
  * Implement advanced API security, including API Key management and input validation.
  * Integrate monitoring and alerting using CloudWatch and SNS.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Source |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **TOPIC: COLD START OPTIMIZATION** <br><br>- **Theoretical Understanding:** <br>  + Factors influencing Cold Start (Package Size, Memory, VPC). <br>  + Using AWS Provisioned Concurrency vs. Memory Increase. <br><br>- **Implementation (Lab):** <br>  + Increase memory allocation for `ChatbotAPI` to 1024MB. <br>  + Implement a custom solution to keep critical Lambdas "warm" (e.g., using a CloudWatch scheduled event). | 10/11/2025 | 10/11/2025 | |
| 3 | **TOPIC: DATA VALIDATION & INPUT SANITIZATION** <br><br>- **Theoretical Understanding:** <br>  + OWASP Top 10 injection vulnerabilities. <br>  + Input schema validation libraries (e.g., Zod) in TypeScript. <br><br>- **Implementation (Lab):** <br>  + Implement Zod validation schemas for `sendMessage` and `updateProfile`. <br>  + Ensure proper sanitization of user input before passing to Prisma queries. | 11/11/2025 | 11/11/2025 | |
| 4 | **TOPIC: MONITORING & ALERTING (CloudWatch & SNS)** <br><br>- **Theoretical Understanding:** <br>  + CloudWatch Metrics (Error Count, Latency, Throttling). <br>  + SNS as a notification channel for critical alarms. <br><br>- **Implementation (Lab):** <br>  + Define CloudWatch Alarms for `ChatbotAPI` (e.g., Error Rate \> 5% for 5 mins). <br>  + Configure SNS Topic and subscribe the development team's email addresses for immediate alerts. | 12/11/2025 | 12/11/2025 | |
| 5 | **TOPIC: API KEY MANAGEMENT & RATE LIMITING** <br><br>- **Theoretical Understanding:** <br>  + Using API Gateway Usage Plans for external partners/high-volume users. <br>  + Throttling mechanisms (Burst Limit, Rate Limit). <br><br>- **Implementation (Lab):** <br>  + Create an API Key in API Gateway. <br>  + Apply Usage Plan limits (throttle/quota) to non-Cognito protected routes. | 13/11/2025 | 13/11/2025 | |
| 6 | **WEEKLY REVIEW & RESOURCE CLEANUP** <br><br>- **Review:** Finalize security checks. Verify alerts fire correctly by generating intentional errors. <br>- **Cleanup:** <br>  + Remove temporary warming logic. <br>  + Update documentation with final security configurations. | 14/11/2025 | 14/11/2025 | |

### Week 10 Achievements:

  * **API Resiliency Improved:** Cold Start latency was significantly reduced by increasing Lambda memory, demonstrating the critical link between memory and compute/network speed in Serverless.
  * **Security Hardening:** Implemented robust **Zod schema validation** across key endpoints, drastically reducing the risk of injection and ensuring data integrity before database operations.
  * **Proactive Monitoring:** Established functional **CloudWatch Alarms** integrated with **SNS**, providing immediate alerts for critical failures (5xx errors), shifting the team from reactive to proactive operations.

### LESSONS LEARNED

  * **Memory vs. Provisioned Concurrency:** For Serverless API Gateways, simply increasing memory is often the most cost-effective way to fight Cold Start until volume justifies the cost of Provisioned Concurrency.
  * **Validation is NOT Sanitization:** Strong input validation (Zod) is necessary but not sufficient; proper output encoding and sanitization against XSS/Injection must be used downstream.

-----



