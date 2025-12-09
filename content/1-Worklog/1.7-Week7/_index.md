---
title: "Week 7 Worklog"
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

## Week 7: Setup Environment Serverless (Backend Foundation)

### Week 7 Objectives:

  * Finalize and deploy the core Serverless Framework structure (Provider, Functions, Resources).
  * Master the Serverless deployment pipeline, including IAM role provisioning and environment variable management via SSM.
  * Establish secure, containerized deployment of the Next.js Frontend (Amplify/App Runner) calling the API Gateway Endpoint.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Source |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **TOPIC: SERVERLESS FRAMEWORK & PRISMA OPTIMIZATION** <br><br>- **Theoretical Understanding:** <br>  + Serverless Framework Lifecycle (Package, Deploy). <br>  + Prisma on Lambda: Minimizing package size, understanding `rhel-openssl-3.0.x` binary targets. <br><br>- **Implementation (Lab):** <br>  + Configure `serverless.yml` for `esbuild` and `package patterns` to include only necessary Prisma binaries. <br>  + Implement `src/handler.ts` using `serverless-http` to wrap the Express app. | 20/10/2025 | 20/10/2025 | |
| 3 | **TOPIC: SECURE CONFIGURATION & DATABASE ACCESS** <br><br>- **Theoretical Understanding:** <br>  + SSM Parameter Store integration for environment variables. <br>  + IAM Role Configuration for Lambda (SSM Read access, NeonDB connection strategy). <br><br>- **Implementation (Lab):** <br>  + Upload `DATABASE_URL` (NeonDB) and `JWT_SECRET` as `SecureString` to SSM. <br>  + Configure Lambda IAM Role in `serverless.yml` to retrieve these secrets during deployment. | 21/10/2025 | 21/10/2025 | |
| 4 | **TOPIC: API GATEWAY & SYNCHRONOUS FLOW SETUP** <br><br>- **Theoretical Understanding:** <br>  + API Gateway Proxying (`/{proxy+}`). <br>  + Integrating Cognito Authorizer via API Gateway for all routes. <br><br>- **Implementation (Lab):** <br>  + Define core `http` events in `serverless.yml` (`/`, `/{proxy+}`). <br>  + Implement basic `UserAPI` Lambda with mock CRUD functionality on the `User` model using Prisma/NeonDB. | 22/10/2025 | 22/10/2025 | |
| 5 | **TOPIC: FRONTEND INTEGRATION & CORS** <br><br>- **Theoretical Understanding:** <br>  + Cross-Origin Resource Sharing (CORS) mechanism and configuration on API Gateway. <br>  + App Runner/Amplify deployment linking to the newly deployed API Gateway Endpoint. <br><br>- **Implementation (Lab):** <br>  + Configure appropriate CORS headers in the Express `app.ts`. <br>  + Deploy a simple Next.js frontend to **Amplify** and verify successful API calls to the Lambda backend. | 23/10/2025 | 23/10/2025 | |
| 6 | **WEEKLY REVIEW & RESOURCE CLEANUP** <br><br>- **Review:** Finalize `serverless.yml` structure. Test cold start performance after Prisma optimization. <br>- **Cleanup:** <br>  + Delete temporary SSM parameters. <br>  + Finalize all IAM Roles created for the Lambda services. | 24/10/2025 | 24/10/2025 | |

### Week 7 Achievements:

  * **Prisma Optimization:** Successfully reduced deployment package size below the standard limit by including only the necessary Linux Prisma binary (`rhel-openssl-3.0.x`).
  * **Secure Deployment:** Achieved zero exposure of secrets in the codebase by implementing **SSM Parameter Store** integration via `serverless.yml` for all environment variables.
  * **API Foundation:** Deployed the initial **UserAPI** Lambda and confirmed end-to-end connectivity from the Frontend (Amplify) to the Backend Lambda.

### LESSONS LEARNED

  * **Prisma Overhead:** The largest hurdle in Serverless with Prisma is package size; manual `package.patterns` configuration is mandatory for successful deployment.
  * **IAM and SSM:** The IAM Role for Lambda must have explicit `ssm:GetParameter` permission to retrieve encrypted secrets, highlighting the importance of the **Least Privilege Principle**.

-----

