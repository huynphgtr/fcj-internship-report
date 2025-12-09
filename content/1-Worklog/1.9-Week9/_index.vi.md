---
title: "Worklog Tuần 9"
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

## Tuần 9: Luồng Bất đồng bộ & Lưu trữ Dữ liệu

### Mục tiêu Tuần 9:

  * Thiết kế và triển khai luồng Nhắc nhở Bất đồng bộ sử dụng **EventBridge**, **SQS** và **SES**.
  * Triển khai các chiến lược **lưu trữ dữ liệu bền vững** (Prisma CRUD) cho dữ liệu có tần suất cao (lịch sử trò chuyện).
  * Hoàn thiện triển khai dịch vụ **`UsageStats`** để giới hạn tốc độ truy cập (rate limiting).

### Các công việc sẽ được thực hiện trong tuần này:

| Ngày | Công việc | Ngày Bắt đầu | Ngày Hoàn thành | Nguồn |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **CHỦ ĐỀ: BỘ ĐỊNH THỜI BẤT ĐỒNG BỘ & THIẾT LẬP SQS** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Kiến trúc Fan-out (Một-đến-Nhiều).  <br>  + **EventBridge Scheduler** (cú pháp `cron`) cho các tác vụ định kỳ. <br><br>- **Triển khai (Thực hành):** <br>  + Định nghĩa tài nguyên Hàng đợi **SQS** trong `serverless.yml`. <br>  + Cấu hình **EventBridge Scheduler** để kích hoạt Lambda `DailyEmailJob` hàng ngày. | 03/11/2025 | 03/11/2025 | |
| 3 | **CHỦ ĐỀ: LAMBDA KÍCH HOẠT NHẮC NHỞ (REMINDER TRIGGER)** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Xử lý theo lô (Batch processing) (`SQS SendMessageBatch`). <br>  + Tuân thủ **ACID** (đảm bảo cập nhật `last_sent` sau khi xếp hàng). <br><br>- **Triển khai (Thực hành):** <br>  + Phát triển `ReminderService.findUsersToRemind()` (truy vấn Prisma). <br>  + Triển khai trình xử lý `DailyEmailJob`: Truy vấn RDS, đẩy tin nhắn vào SQS và cập nhật trạng thái `last_sent`. | 04/11/2025 | 04/11/2025 | |
| 4 | **CHỦ ĐỀ: GỬI EMAIL (SQS & SES)** <br><br>- **Hiểu biết Lý thuyết:** <br>  + SQS là trình kích hoạt Lambda (Consumer). <br>  + Xác minh **SES** và thiết lập DKIM/SPF. <br><br>- **Triển khai (Thực hành):** <br>  + Cấu hình `SendReminderLambda` để được kích hoạt bởi hàng đợi SQS. <br>  + Triển khai trình xử lý để gọi **API SES** để phân phối email. | 05/11/2025 | 05/11/2025 | |
| 5 | **CHỦ ĐỀ: LỊCH SỬ TRÒ CHUYỆN & THỐNG KÊ SỬ DỤNG** <br><br>- **Hiểu biết Lý thuyết:** <br>  + **DynamoDB** so với **RDS** cho dữ liệu khối lượng lớn, độ trễ thấp. <br>  + Triển khai logic giới hạn tốc độ (`chat_messages_today`) sử dụng mô hình `UsageStats`. <br><br>- **Triển khai (Thực hành):** <br>  + Sửa đổi `ChatbotAPI` để thực hiện `Write` vào DynamoDB (không chặn). <br>  + Triển khai `VIPService.incrementUsage()` để kiểm tra giới hạn trước khi xử lý các yêu cầu trò chuyện. | 06/11/2025 | 06/11/2025 | |
| 6 | **TỔNG KẾT TUẦN & DỌN DẸP TÀI NGUYÊN** <br><br>- **Tổng kết:** Kiểm tra luồng gửi nhắc nhở đầu cuối. Kiểm tra cài đặt dung lượng thông lượng DynamoDB (throughput capacity). <br>- **Dọn dẹp:** <br>  + Xóa email thử nghiệm/các hiện vật Hàng đợi Thư Chết SQS (SQS Dead Letter Queue artifacts). <br>  + Xem xét các chính sách **IAM** cho việc truy cập SQS/SES. | 07/11/2025 | 07/11/2025 | |

### Thành tựu Tuần 9:

  * **Luồng Bất đồng bộ Hoạt động:** Đã triển khai thành công luồng mạnh mẽ **EventBridge** $\rightarrow$ **SQS** $\rightarrow$ **Lambda (SendReminder)** $\rightarrow$ **SES**, cho phép gửi thông báo email hàng ngày đáng tin cậy và có khả năng mở rộng.
  * **Phân tách Dữ liệu:** Đã thiết lập chiến lược lưu trữ bền vững bằng cách sử dụng **DynamoDB** cho các hoạt động có độ trễ thấp, khối lượng lớn (Lịch sử Trò chuyện) và **NeonDB** cho dữ liệu quan hệ, có cấu trúc (Hồ sơ Người dùng, Nhắc nhở).
  * **Giới hạn Tốc độ được Thực thi:** Đã phát triển và tích hợp dịch vụ **`UsageStats`**, thực thi thành công logic giới hạn tốc độ (ví dụ: số lần trò chuyện miễn phí tối đa hàng ngày), điều này rất quan trọng đối với mô hình kinh doanh cấp VIP.

### BÀI HỌC KINH NGHIỆM

  * **Giá trị của Việc Tách rời SQS:** Sử dụng SQS ngăn chặn tác vụ đã lên lịch (TriggerReminder) bị tắc nghẽn bởi tốc độ gửi email (SES), cải thiện đáng kể khả năng phục hồi và khả năng mở rộng của hệ thống thông báo.
  * **Tính Toàn vẹn Giao dịch trong Thống kê Sử dụng:** Khi thực thi giới hạn tốc độ, hoạt động ghi của DynamoDB để tăng mức sử dụng phải được xử lý cẩn thận (hoặc sử dụng ghi có điều kiện) để ngăn ngừa các điều kiện tranh chấp (race conditions) khi các yêu cầu đồng thời xảy ra.