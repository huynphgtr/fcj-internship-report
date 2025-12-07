---
title : "Phần phát triển Backend"
weight : 3
chapter : false
pre : " <b> 5.3. </b> "
---

Bài hướng dẫn này tổng hợp toàn bộ quá trình từ lúc viết code cho đến khi tự động hóa quy trình triển khai (CI/CD), dựa trên các vấn đề thực tế mà chúng ta đã giải quyết (Express, TypeScript, Prisma, NeonDB, Serverless V4, GitHub Actions).

## PHẦN 1: TỔNG QUAN KIẾN TRÚC

**Công nghệ sử dụng:**
*   **Ngôn ngữ:** TypeScript (Node.js 20).
*   **Framework:** Express.js (được bọc bởi `serverless-http`).
*   **Hạ tầng (IaC):** Serverless Framework V4.
*   **Compute:** AWS Lambda (Chạy code).
*   **API Gateway:** AWS API Gateway (Cổng giao tiếp HTTP).
*   **Database:** NeonDB (Serverless PostgreSQL).
*   **ORM:** Prisma.
*   **Bảo mật:** AWS SSM Parameter Store (Lưu biến môi trường).
*   **CI/CD:** GitHub Actions.


## PHẦN 2: THIẾT LẬP MÔI TRƯỜNG LOCAL

### Bước 1: Khởi tạo Project

Tạo thư mục và cài đặt các thư viện cốt lõi.

```bash

mkdir my-serverless-backend && cd my-serverless-backend

npm init -y

npm install express cors dotenv @prisma/client axios serverless-http

npm install -D typescript @types/node @types/express serverless-offline prisma serverless-dotenv-plugin

npx tsc --init

```


### Bước 2: Cấu trúc lại Code (Express -> Lambda)

Khác với server truyền thống, Lambda không "lắng nghe" cổng.

**File `src/app.ts`:**

```typescript

import express from 'express';

import cors from 'cors';

import routes from './routes'; 

const app = express();

app.use(cors({ origin: process.env.FRONTEND_URL || '*' }));

app.use(express.json());

app.use('/api', routes);

// QUAN TRỌNG: Không dùng app.listen()

export default app;

```



**File `src/handler.ts` (Cầu nối):**

```typescript

import serverless from "serverless-http";

import app from "./app";

export const handler = serverless(app);

```



### Bước 3: Cấu hình Prisma (Quan trọng)

Để Prisma chạy được trên AWS Lambda (Linux), cần cấu hình `binaryTargets`.



**File `prisma/schema.prisma`:**

```prisma

generator client {

  provider      = "prisma-client-js"

  // native: Cho máy dev (Mac/Win)

  // rhel-openssl-3.0.x: Cho AWS Lambda (Node 20)

  binaryTargets = ["native", "rhel-openssl-3.0.x"]

}

// ... model definitions

```

*Chạy lệnh:* `npx prisma generate`



---



## PHẦN 3: CẤU HÌNH SERVERLESS FRAMEWORK (V4)



Đây là bước quan trọng nhất để tối ưu dung lượng và kết nối hạ tầng.



**File `serverless.yml`:**



```yaml

org: ten_org_cua_ban # Lấy từ dashboard.serverless.com

service: my-backend



provider:

  name: aws

  runtime: nodejs20.x

  region: ap-southeast-1 # Singapore

  timeout: 29 # Tối đa của API Gateway

  environment:

    # Lấy bí mật từ AWS SSM (Bảo mật cao)

    DATABASE_URL: ${ssm:/my-app/prod/database_url, env:DATABASE_URL}

    JWT_SECRET: ${ssm:/my-app/prod/jwt_secret, env:JWT_SECRET}

    FRONTEND_URL: ${ssm:/my-app/prod/frontend_url, env:FRONTEND_URL}

    PRISMA_CLI_BINARY_TARGETS: rhel-openssl-3.0.x

  

  # Bảo vệ chống DDoS/Spam tiền

  apiGateway:

    usagePlan:

      quota:

        limit: 5000000

        period: MONTH

      throttle:

        burstLimit: 200

        rateLimit: 100



# Tối ưu dung lượng gói (< 250MB)

build:

  esbuild:

    bundle: true

    minify: true

    sourcemap: false

    external:

      - 'aws-sdk'

      - '@prisma/client/runtime/library'



package:

  individually: true

  patterns:

    - '!./**' # Xóa tất cả rác

    - '!node_modules/**'

    # Chỉ lấy file binary Linux cần thiết

    - 'node_modules/.prisma/client/libquery_engine-rhel-openssl-3.0.x.so.node'

    - 'node_modules/.prisma/client/schema.prisma'



plugins:

  - serverless-offline # Để test local

  - serverless-dotenv-plugin # Để đọc .env khi test local



functions:

  api:

    handler: src/handler.handler

    events:

      - http: { path: /, method: ANY }

      - http: { path: /{proxy+}, method: ANY }

```



---



## PHẦN 4: QUẢN LÝ BÍ MẬT (AWS SSM)



Thay vì lưu file `.env` lên server, chúng ta lưu vào két sắt AWS.



**Chạy lệnh CLI để lưu Key:**

```bash

# Lưu Connection String của NeonDB

aws ssm put-parameter --name "/my-app/prod/database_url" --value "postgresql://user:pass@ep-xyz.aws.neon.tech/neondb?sslmode=require" --type "SecureString"



# Lưu JWT Secret

aws ssm put-parameter --name "/my-app/prod/jwt_secret" --value "super_secret_key" --type "SecureString"

```



---



## PHẦN 5: TỰ ĐỘNG HÓA CI/CD (GITHUB ACTIONS)



Không cần deploy thủ công từ máy cá nhân. Push code là lên mây.



**1. Chuẩn bị Secret trên GitHub Repo:**

Vào Settings -> Secrets -> Actions, thêm:

*   `AWS_ACCESS_KEY_ID`: Key của user IAM (Admin).

*   `AWS_SECRET_ACCESS_KEY`: Secret Key tương ứng.

*   `SERVERLESS_ACCESS_KEY`: Key lấy từ Serverless Dashboard (để login V4).



**2. Tạo file Workflow `.github/workflows/deploy.yml`:**



```yaml

name: Deploy Backend



on:

  push:

    branches: [ main ]

  workflow_dispatch:



jobs:

  deploy:

    runs-on: ubuntu-latest

    steps:

    - uses: actions/checkout@v3



    - name: Setup Node 20

      uses: actions/setup-node@v3

      with: { node-version: '20' }



    - name: Install Deps

      run: npm ci



    # Bước quan trọng để Prisma chạy được trên Linux

    - name: Generate Prisma

      run: npx prisma generate



    - name: Install Serverless

      run: npm install -g serverless



    # Đăng nhập AWS để Serverless có quyền lấy SSM Parameter

    - name: Configure AWS Credentials

      uses: aws-actions/configure-aws-credentials@v4

      with:

        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}

        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

        aws-region: ap-southeast-1



    - name: Deploy

      run: serverless deploy

      env:

        SERVERLESS_ACCESS_KEY: ${{ secrets.SERVERLESS_ACCESS_KEY }}

        # Biến giả để pass qua bước check syntax (giá trị thật lấy từ SSM)

        DATABASE_URL: "placeholder"

```



---



## PHẦN 6: KẾT NỐI MICROSERVICES (AI SERVICE)



Khi Backend cần gọi một Lambda khác (AI Service).



1.  **Nguyên tắc:** Dùng `axios` gọi HTTP request sang API Gateway của AI Service.

2.  **Lưu ý Timeout:**

    *   API Gateway giới hạn 29s.

    *   Cần cấu hình `timeout: 29` trong `serverless.yml` cho cả Backend và AI Service.

    *   Cần tăng RAM cho AI Service (3GB) để xử lý nhanh hơn, tránh lỗi 504.



**Code mẫu gọi AI:**

```typescript

import axios from 'axios';



export const callAI = async (prompt: string) => {

  try {

    const res = await axios.post(process.env.AI_SERVICE_URL, { prompt }, {

      timeout: 25000 // Timeout client < 29s

    });

    return res.data;

  } catch (e) {

    console.error("AI Error:", e.message);

    throw new Error("AI Service unavailable");

  }

};

```



---



## PHẦN 7: EMAIL & DOMAIN (AWS SES)



Để gửi email không bị vào Spam:



1.  **Mua Domain riêng:** Không dùng Gmail để gửi. Mua domain `.com` hoặc `.xyz`.

2.  **Verify Domain trong AWS SES:**

    *   Vào SES -> Verified Identities -> Create Identity (Domain).

3.  **Cấu hình DNS (Bắt buộc):**

    *   Thêm 3 bản ghi CNAME (DKIM) mà AWS cung cấp vào trang quản lý DNS.

    *   Thêm bản ghi TXT cho SPF: `v=spf1 include:amazonses.com ~all`.

    *   Thêm bản ghi DMARC: `v=DMARC1; p=none;`.

4.  **Request Production Access:** Gửi ticket cho AWS để thoát khỏi chế độ Sandbox (để gửi được cho người lạ).



---



## TỔNG KẾT QUY TRÌNH LÀM VIỆC (WORKFLOW)



1.  **Dev:** Code tại máy -> Test bằng `serverless offline` (dùng file `.env` local).

2.  **Database:** Nếu sửa DB, chạy `npx prisma db push` từ máy local lên NeonDB.

3.  **Commit:** `git push origin main`.

4.  **CI/CD:** GitHub Actions tự động:

    *   Build code.

    *   Tạo Prisma Client (Linux).

    *   Đăng nhập AWS lấy bí mật từ SSM.

    *   Deploy lên Lambda.

5.  **Monitor:** Nếu có lỗi, dùng `serverless logs -f api -t` để xem log thời gian thực.




