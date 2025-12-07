---
title : "Thiết lập môi trường"
weight : 2
chapter : false
pre : " <b> 5.3.2 </b> "
---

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







