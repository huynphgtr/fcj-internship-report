---
title: "Worklog Tuần 7"
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

## Tuần 7: Thiết lập Môi trường Serverless (Backend Foundation)

### Mục tiêu Tuần 7:

  * Hoàn thiện và triển khai cấu trúc Serverless Framework cốt lõi (Provider, Functions, Resources).
  * Nắm vững quy trình triển khai Serverless, bao gồm cấp phát vai trò **IAM** và quản lý biến môi trường qua **SSM**.
  * Thiết lập triển khai Frontend Next.js được đóng gói an toàn (Amplify/App Runner) gọi đến **API Gateway Endpoint**.

### Các công việc sẽ được thực hiện trong tuần này:

| Ngày | Công việc | Ngày Bắt đầu | Ngày Hoàn thành | Nguồn |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **CHỦ ĐỀ: SERVERLESS FRAMEWORK & TỐI ƯU HÓA PRISMA** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Vòng đời Serverless Framework (Package, Deploy). <br>  + Prisma trên Lambda: Giảm thiểu kích thước gói, hiểu về các mục tiêu nhị phân `rhel-openssl-3.0.x`. <br><br>- **Triển khai (Thực hành):** <br>  + Cấu hình `serverless.yml` cho `esbuild` và `package patterns` để chỉ bao gồm các tệp nhị phân Prisma cần thiết. <br>  + Triển khai `src/handler.ts` sử dụng `serverless-http` để gói ứng dụng Express. | 20/10/2025 | 20/10/2025 | |
| 3 | **CHỦ ĐỀ: CẤU HÌNH BẢO MẬT & TRUY CẬP CƠ SỞ DỮ LIỆU** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Tích hợp **SSM Parameter Store** cho các biến môi trường. <br>  + Cấu hình Vai trò **IAM** cho Lambda (Quyền đọc SSM, chiến lược kết nối NeonDB). <br><br>- **Triển khai (Thực hành):** <br>  + Tải lên `DATABASE_URL` (NeonDB) và `JWT_SECRET` dưới dạng `SecureString` lên SSM. <br>  + Cấu hình Vai trò IAM của Lambda trong `serverless.yml` để truy xuất các bí mật này trong quá trình triển khai. | 21/10/2025 | 21/10/2025 | |
| 4 | **CHỦ ĐỀ: THIẾT LẬP API GATEWAY & LUỒNG ĐỒNG BỘ** <br><br>- **Hiểu biết Lý thuyết:** <br>  + API Gateway Proxying (`/{proxy+}`). <br>  + Tích hợp Cognito Authorizer qua API Gateway cho tất cả các tuyến đường (routes). <br><br>- **Triển khai (Thực hành):** <br>  + Định nghĩa các sự kiện `http` cốt lõi trong `serverless.yml` (`/`, `/{proxy+}`). <br>  + Triển khai Lambda `UserAPI` cơ bản với chức năng CRUD giả lập trên mô hình `User` sử dụng Prisma/NeonDB. | 22/10/2025 | 22/10/2025 | |
| 5 | **CHỦ ĐỀ: TÍCH HỢP FRONTEND & CORS** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Cơ chế Chia sẻ Tài nguyên Lintas Nguồn (CORS) và cấu hình trên API Gateway. <br>  + Triển khai App Runner/Amplify liên kết đến API Gateway Endpoint vừa được triển khai. <br><br>- **Triển khai (Thực hành):** <br>  + Cấu hình các tiêu đề CORS thích hợp trong Express `app.ts`. <br>  + Triển khai frontend Next.js đơn giản lên **Amplify** và xác minh các lệnh gọi API thành công đến backend Lambda. | 23/10/2025 | 23/10/2025 | |
| 6 | **TỔNG KẾT TUẦN & DỌN DẸP TÀI NGUYÊN** <br><br>- **Tổng kết:** Hoàn thiện cấu trúc `serverless.yml`. Kiểm tra hiệu suất Cold Start sau khi tối ưu hóa Prisma. <br>- **Dọn dẹp:** <br>  + Xóa các tham số SSM tạm thời. <br>  + Hoàn thiện tất cả các Vai trò IAM đã tạo cho các dịch vụ Lambda. | 24/10/2025 | 24/10/2025 | |

### Thành tựu Tuần 7:

  * **Tối ưu hóa Prisma:** Đã giảm thành công kích thước gói triển khai xuống dưới giới hạn tiêu chuẩn bằng cách chỉ bao gồm tệp nhị phân Linux Prisma cần thiết (`rhel-openssl-3.0.x`).
  * **Triển khai Bảo mật:** Đạt được việc không để lộ bí mật trong mã nguồn bằng cách triển khai tích hợp **SSM Parameter Store** qua `serverless.yml` cho tất cả các biến môi trường.
  * **Nền tảng API:** Đã triển khai Lambda **UserAPI** ban đầu và xác nhận kết nối đầu cuối từ Frontend (Amplify) đến Backend Lambda.

[Image of Serverless Architecture with API Gateway, Lambda, and SSM Parameter Store]

### BÀI HỌC KINH NGHIỆM

  * **Chi phí quá tải của Prisma:** Rào cản lớn nhất trong Serverless với Prisma là kích thước gói; cấu hình `package.patterns` thủ công là bắt buộc để triển khai thành công.
  * **IAM và SSM:** Vai trò **IAM** cho Lambda phải có quyền `ssm:GetParameter` rõ ràng để truy xuất các bí mật đã mã hóa, làm nổi bật tầm quan trọng của **Nguyên tắc Đặc quyền Tối thiểu (Least Privilege Principle)**.

