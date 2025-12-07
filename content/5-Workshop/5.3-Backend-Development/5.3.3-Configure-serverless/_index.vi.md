---
title : "Cấu hình Serverless Framework"
weight : 3
chapter : false
pre : " <b> 5.3.3 </b> "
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



