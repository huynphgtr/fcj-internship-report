---
title: "Week 11 Worklog"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---
## Week 11: CI/CD & Production Readiness

### Week 11 Objectives:

  * Finalize the automated CI/CD pipeline using GitHub Actions and the Serverless Framework.
  * Implement end-to-end testing and load testing simulations.
  * Establish Production deployment strategy (Staging vs. Production stages).

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Source |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **TOPIC: GITHUB ACTIONS INTEGRATION** <br><br>- **Theoretical Understanding:** <br>  + GitHub Actions workflow structure (`deploy.yml`). <br>  + Securely using AWS credentials (IAM Least Privilege Principle). <br><br>- **Implementation (Lab):** <br>  + Configure IAM User with minimal deployment rights. <br>  + Create `deploy.yml` workflow, integrating `npm ci`, `prisma generate`, and `serverless deploy`. | 17/11/2025 | 17/11/2025 | |
| 3 | **TOPIC: STAGING & PRODUCTION DEPLOYMENT** <br><br>- **Theoretical Understanding:** <br>  + Multi-stage deployment (`sls deploy --stage prod`). <br>  + Managing environment-specific configurations (e.g., prod API keys vs. dev API keys). <br><br>- **Implementation (Lab):** <br>  + Refactor `serverless.yml` to use stage variables (`${self:provider.stage}`). <br>  + Deploy the entire stack to the `staging` environment. | 18/11/2025 | 18/11/2025 | |
| 4 | **TOPIC: END-TO-END (E2E) TESTING** <br><br>- **Theoretical Understanding:** <br>  + E2E Testing tools (e.g., Cypress/Jest supertest). <br>  + Automating E2E tests within the CI/CD pipeline. <br><br>- **Implementation (Lab):** <br>  + Write a simple E2E test to verify RAG output and database writes. <br>  + Integrate E2E test execution into the GitHub Actions workflow before the final `sls deploy`. | 19/11/2025 | 19/11/2025 | |
| 5 | **TOPIC: LOAD TESTING & SCALING** <br><br>- **Theoretical Understanding:** <br>  + Load testing strategy (e.g., using Artillery/Locust). <br>  + Identifying bottlenecks (DynamoDB Throughput, Lambda Memory). <br><br>- **Implementation (Lab):** <br>  + Run a load test simulation against the staging API Gateway endpoint. <br>  + Analyze CloudWatch metrics to confirm optimal scaling and Cold Start performance. | 20/11/2025 | 20/11/2025 | |
| 6 | **WEEKLY REVIEW & RESOURCE CLEANUP** <br><br>- **Review:** Final CI/CD testing and Staging environment validation. Confirm all services function correctly. <br>- **Cleanup:** <br>  + Delete unnecessary Staging artifacts. <br>  + Prepare final documentation. | 21/11/2025 | 21/11/2025 | |

### Week 11 Achievements:

  * **CI/CD Fully Automated:** Successfully implemented a robust GitHub Actions pipeline capable of automatically deploying the complex Serverless stack, including Prisma setup, upon every commit to the main branch.
  * **Multi-Stage Deployment:** Established separate **Staging** and **Production** environments, allowing for safe testing of new features before pushing to live users.
  * **Performance Baseline:** Completed preliminary **Load Testing** and optimized resource configurations (DynamoDB/Lambda memory) based on simulated traffic patterns, ensuring readiness for launch.

### LESSONS LEARNED

  * **CI/CD Security:** The security of the CI/CD pipeline hinges on assigning the **absolute minimum IAM permissions** to the GitHub Actions user, adhering strictly to the principle of least privilege.
  * **Deployment Time Management:** Deployment time is dictated by **CloudFormation** stack updates; structuring the `serverless.yml` to create independent resources minimizes overall update time.


