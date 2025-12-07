---
title : "Tổng kết quy trình làm việc"
weight : 8
chapter : false
pre : " <b> 5.3.8 </b> "
---


## TỔNG KẾT QUY TRÌNH LÀM VIỆC 

1.  **Dev:** Code tại máy -> Test bằng `serverless offline` (dùng file `.env` local).

2.  **Database:** Nếu sửa DB, chạy `npx prisma db push` từ máy local lên NeonDB.

3.  **Commit:** `git push origin main`.

4.  **CI/CD:** GitHub Actions tự động:

    *   Build code.

    *   Tạo Prisma Client (Linux).

    *   Đăng nhập AWS lấy bí mật từ SSM.

    *   Deploy lên Lambda.

5.  **Monitor:** Nếu có lỗi, dùng `serverless logs -f api -t` để xem log thời gian thực.




