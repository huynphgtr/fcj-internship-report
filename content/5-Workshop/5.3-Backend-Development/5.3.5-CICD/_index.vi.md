---
title : "Tự động hóa CI/CD"
weight : 5
chapter : false
pre : " <b> 5.3.5 </b> "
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



