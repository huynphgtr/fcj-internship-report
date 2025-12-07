---
title : "Quản lí bí mật"
weight : 4
chapter : false
pre : " <b> 5.3.4 </b> "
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



