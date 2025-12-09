---
title: "Week 9 Worklog"
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

## Week 9: Asynchronous Flow & Data Persistence

### Week 9 Objectives:

  * Design and deploy the Asynchronous Reminder flow using EventBridge, SQS, and SES.
  * Implement robust data persistence strategies (Prisma CRUD) for high-frequency data (chat history).
  * Finalize implementation of the `UsageStats` service for rate limiting.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Source |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **TOPIC: ASYNC SCHEDULER & SQS SETUP** <br><br>- **Theoretical Understanding:** <br>  + Fan-out architecture (One to Many). <br>  + EventBridge Scheduler (`cron` syntax) for recurring tasks. <br><br>- **Implementation (Lab):** <br>  + Define SQS Queue resource in `serverless.yml`. <br>  + Configure EventBridge Scheduler to trigger the `DailyEmailJob` Lambda daily. | 03/11/2025 | 03/11/2025 | |
| 3 | **TOPIC: REMINDER TRIGGER LAMBDA** <br><br>- **Theoretical Understanding:** <br>  + Batch processing (SQS `SendMessageBatch`). <br>  + ACID compliance (ensuring `last_sent` update after queuing). <br><br>- **Implementation (Lab):** <br>  + Develop `ReminderService.findUsersToRemind()` (Prisma query). <br>  + Implement `DailyEmailJob` handler: Query RDS, push messages to SQS, and update `last_sent` status. | 04/11/2025 | 04/11/2025 | |
| 4 | **TOPIC: EMAIL DELIVERY (SQS & SES)** <br><br>- **Theoretical Understanding:** <br>  + SQS as a Lambda trigger (Consumer). <br>  + SES verification and DKIM/SPF setup. <br><br>- **Implementation (Lab):** <br>  + Configure `SendReminderLambda` to be triggered by the SQS queue. <br>  + Implement the handler to call **SES API** for email distribution. | 05/11/2025 | 05/11/2025 | |
| 5 | **TOPIC: CHAT HISTORY & USAGE STATS** <br><br>- **Theoretical Understanding:** <br>  + DynamoDB vs. RDS for high-volume, low-latency data. <br>  + Implementing rate limiting logic (`chat_messages_today`) using the `UsageStats` model. <br><br>- **Implementation (Lab):** <br>  + Modify `ChatbotAPI` to perform `Write` to DynamoDB (non-blocking). <br>  + Implement `VIPService.incrementUsage()` to check limits before processing chat requests. | 06/11/2025 | 06/11/2025 | |
| 6 | **WEEKLY REVIEW & RESOURCE CLEANUP** <br><br>- **Review:** Test end-to-end reminder delivery flow. Check DynamoDB throughput capacity settings. <br>- **Cleanup:** <br>  + Delete test emails/SQS Dead Letter Queue artifacts. <br>  + Review IAM policies for SQS/SES access. | 07/11/2025 | 07/11/2025 | |

### Week 9 Achievements:

  * **Async Flow Operational:** Successfully implemented the robust EventBridge $\rightarrow$ SQS $\rightarrow$ Lambda (SendReminder) $\rightarrow$ SES flow, enabling reliable, scalable daily email notifications.
  * **Data Segregation:** Established the persistence strategy by using **DynamoDB** for low-latency, high-volume operations (Chat History) and **NeonDB** for structured, relational data (User Profiles, Reminders).
  * **Rate Limiting Implemented:** Developed and integrated the `UsageStats` service, successfully enforcing rate limiting logic (e.g., maximum daily free chats) crucial for the VIP tier business model.

### LESSONS LEARNED

  * **SQS Decoupling Value:** Using SQS prevents the scheduled job (TriggerReminder) from being bottlenecked by the email delivery speed (SES), dramatically improving the resilience and scalability of the notification system.
  * **Transactionality in Usage Stats:** When enforcing rate limits, the DynamoDB write operation to increment usage must be handled carefully (or use conditional writes) to prevent race conditions when concurrent requests occur.

-----

