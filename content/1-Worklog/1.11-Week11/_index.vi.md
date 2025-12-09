---
title: "Worklog Tuần 11"
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

## Tuần 11: CI/CD & Sẵn sàng Sản xuất (Production Readiness)

### Mục tiêu Tuần 11:

  * Hoàn thiện quy trình **CI/CD tự động** sử dụng **GitHub Actions** và **Serverless Framework**.
  * Triển khai thử nghiệm **đầu cuối (end-to-end testing)** và mô phỏng **kiểm tra tải (load testing)**.
  * Thiết lập chiến lược triển khai Sản xuất (**Môi trường Thử nghiệm (Staging)** so với **Môi trường Sản xuất (Production)**).

-----

### Các công việc sẽ được thực hiện trong tuần này:

| Ngày | Công việc | Ngày Bắt đầu | Ngày Hoàn thành | Nguồn |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **CHỦ ĐỀ: TÍCH HỢP GITHUB ACTIONS** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Cấu trúc quy trình làm việc GitHub Actions (`deploy.yml`). <br>  + Sử dụng thông tin xác thực AWS một cách an toàn (Nguyên tắc Đặc quyền Tối thiểu IAM). <br><br>- **Triển khai (Thực hành):** <br>  + Cấu hình **Người dùng IAM** với quyền triển khai tối thiểu. <br>  + Tạo quy trình làm việc `deploy.yml`, tích hợp `npm ci`, `prisma generate` và `serverless deploy`. | 17/11/2025 | 17/11/2025 | |
| 3 | **CHỦ ĐỀ: TRIỂN KHAI STAGING & PRODUCTION** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Triển khai đa giai đoạn (`sls deploy --stage prod`). <br>  + Quản lý cấu hình dành riêng cho từng môi trường (ví dụ: API keys prod so với API keys dev). <br><br>- **Triển khai (Thực hành):** <br>  + Tái cấu trúc `serverless.yml` để sử dụng biến giai đoạn (`${self:provider.stage}`). <br>  + Triển khai toàn bộ stack lên môi trường **`staging`**. | 18/11/2025 | 18/11/2025 | |
| 4 | **CHỦ ĐỀ: KIỂM THỬ ĐẦU CUỐI (E2E)** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Các công cụ Kiểm thử E2E (ví dụ: Cypress/Jest supertest). <br>  + Tự động hóa các bài kiểm thử E2E trong quy trình CI/CD. <br><br>- **Triển khai (Thực hành):** <br>  + Viết một bài kiểm thử E2E đơn giản để xác minh đầu ra RAG và các thao tác ghi cơ sở dữ liệu. <br>  + Tích hợp việc thực thi kiểm thử E2E vào quy trình làm việc GitHub Actions trước lệnh `sls deploy` cuối cùng. | 19/11/2025 | 19/11/2025 | |
| 5 | **CHỦ ĐỀ: KIỂM TRA TẢI & KHẢ NĂNG MỞ RỘNG** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Chiến lược kiểm tra tải (ví dụ: sử dụng Artillery/Locust). <br>  + Xác định các điểm nghẽn (DynamoDB Throughput, Lambda Memory). <br><br>- **Triển khai (Thực hành):** <br>  + Chạy mô phỏng kiểm tra tải đối với API Gateway endpoint của staging. <br>  + Phân tích các chỉ số CloudWatch để xác nhận hiệu suất mở rộng và Cold Start tối ưu. | 20/11/2025 | 20/11/2025 | |
| 6 | **TỔNG KẾT TUẦN & DỌN DẸP TÀI NGUYÊN** <br><br>- **Tổng kết:** Kiểm tra CI/CD cuối cùng và xác thực môi trường Staging. Xác nhận tất cả các dịch vụ hoạt động chính xác. <br>- **Dọn dẹp:** <br>  + Xóa các hiện vật Staging không cần thiết. <br>  + Chuẩn bị tài liệu cuối cùng. | 21/11/2025 | 21/11/2025 | |

-----

### Thành tựu Tuần 11:

  * **CI/CD Tự động hóa hoàn toàn:** Đã triển khai thành công một quy trình **GitHub Actions** mạnh mẽ có khả năng tự động triển khai stack Serverless phức tạp, bao gồm cả thiết lập Prisma, sau mỗi lần commit lên nhánh chính.
  * **Triển khai Đa Giai đoạn:** Đã thiết lập các môi trường **Staging** và **Production** riêng biệt, cho phép kiểm thử an toàn các tính năng mới trước khi đẩy đến người dùng trực tiếp.
  * **Thiết lập Đường cơ sở Hiệu suất:** Đã hoàn thành sơ bộ **Kiểm tra Tải** và tối ưu hóa cấu hình tài nguyên (bộ nhớ DynamoDB/Lambda) dựa trên các mẫu lưu lượng mô phỏng, đảm bảo sẵn sàng cho việc ra mắt.

-----

### BÀI HỌC KINH NGHIỆM

  * **Bảo mật CI/CD:** Bảo mật của quy trình CI/CD phụ thuộc vào việc chỉ định **quyền IAM tối thiểu tuyệt đối** cho người dùng GitHub Actions, tuân thủ nghiêm ngặt **nguyên tắc đặc quyền tối thiểu**.
  * **Quản lý Thời gian Triển khai:** Thời gian triển khai được quyết định bởi các cập nhật stack **CloudFormation**; cấu trúc `serverless.yml` để tạo các tài nguyên độc lập giúp giảm thiểu thời gian cập nhật tổng thể.