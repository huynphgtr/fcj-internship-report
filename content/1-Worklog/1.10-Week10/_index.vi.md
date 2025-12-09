---
title: "Worklog Tuần 10"
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

## Tuần 10: Tối ưu Hóa và Bảo mật

### Mục tiêu Tuần 10:

  * Tái cấu trúc và tối ưu hóa các Lambda API cốt lõi để cải thiện hiệu suất **Khởi động Nguội (Cold Start)** và chi phí.
  * Triển khai các biện pháp **bảo mật API nâng cao**, bao gồm quản lý Khóa API và xác thực đầu vào.
  * Tích hợp giám sát và cảnh báo sử dụng **CloudWatch** và **SNS**.

### Các công việc sẽ được thực hiện trong tuần này:

| Ngày | Công việc | Ngày Bắt đầu | Ngày Hoàn thành | Nguồn |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **CHỦ ĐỀ: TỐI ƯU HÓA KHỞI ĐỘNG NGUỘI (COLD START OPTIMIZATION)** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Các yếu tố ảnh hưởng đến Cold Start (Kích thước gói, Bộ nhớ, VPC).

[Image of Lambda Cold Start process diagram]
<br>  + Sử dụng **Đồng thời Được cấp Phát (Provisioned Concurrency)** của AWS so với Tăng Bộ nhớ. <br><br>- **Triển khai (Thực hành):** <br>  + Tăng cấp phát bộ nhớ cho `ChatbotAPI` lên 1024MB. <br>  + Triển khai một giải pháp tùy chỉnh để giữ các Lambda quan trọng ở trạng thái "ấm" (ví dụ: sử dụng sự kiện được lập lịch của CloudWatch). | 10/11/2025 | 10/11/2025 | |
| 3 | **CHỦ ĐỀ: XÁC THỰC DỮ LIỆU & LÀM SẠCH ĐẦU VÀO** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Các lỗ hổng **OWASP Top 10** về Injection. <br>  + Thư viện xác thực lược đồ đầu vào (ví dụ: Zod) trong TypeScript. <br><br>- **Triển khai (Thực hành):** <br>  + Triển khai các lược đồ xác thực Zod cho `sendMessage` và `updateProfile`. <br>  + Đảm bảo làm sạch đầu vào người dùng đúng cách trước khi chuyển cho các truy vấn Prisma. | 11/11/2025 | 11/11/2025 | |
| 4 | **CHỦ ĐỀ: GIÁM SÁT & CẢNH BÁO (CloudWatch & SNS)** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Các chỉ số CloudWatch (Số lỗi, Độ trễ, Throttling). <br>  + **SNS** là kênh thông báo cho các cảnh báo quan trọng.  <br><br>- **Triển khai (Thực hành):** <br>  + Định nghĩa Cảnh báo CloudWatch cho `ChatbotAPI` (ví dụ: Tỷ lệ lỗi \> 5% trong 5 phút). <br>  + Cấu hình Chủ đề **SNS** và đăng ký địa chỉ email của nhóm phát triển để nhận cảnh báo tức thì. | 12/11/2025 | 12/11/2025 | |
| 5 | **CHỦ ĐỀ: QUẢN LÝ API KEY & GIỚI HẠN TỐC ĐỘ** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Sử dụng **API Gateway Usage Plans** cho đối tác bên ngoài/người dùng khối lượng lớn. <br>  + Cơ chế điều tiết (Throttling mechanisms) (Giới hạn Đột biến - Burst Limit, Giới hạn Tốc độ - Rate Limit). <br><br>- **Triển khai (Thực hành):** <br>  + Tạo **API Key** trong API Gateway. <br>  + Áp dụng giới hạn **Usage Plan** (điều tiết/hạn ngạch) cho các tuyến đường không được bảo vệ bởi Cognito. | 13/11/2025 | 13/11/2025 | |
| 6 | **TỔNG KẾT TUẦN & DỌN DẸP TÀI NGUYÊN** <br><br>- **Tổng kết:** Hoàn thiện kiểm tra bảo mật. Xác minh cảnh báo được kích hoạt chính xác bằng cách tạo lỗi có chủ đích. <br>- **Dọn dẹp:** <br>  + Xóa logic giữ ấm tạm thời. <br>  + Cập nhật tài liệu với cấu hình bảo mật cuối cùng. | 14/11/2025 | 14/11/2025 | |

### Thành tựu Tuần 10:

  * **Khả năng Phục hồi API được Cải thiện:** Độ trễ **Khởi động Nguội** đã giảm đáng kể bằng cách tăng bộ nhớ Lambda, thể hiện mối liên hệ quan trọng giữa bộ nhớ và tốc độ tính toán/mạng trong Serverless.
  * **Tăng cường Bảo mật:** Đã triển khai **xác thực lược đồ Zod** mạnh mẽ trên các điểm cuối quan trọng, giảm đáng kể nguy cơ Injection và đảm bảo tính toàn vẹn dữ liệu trước các hoạt động cơ sở dữ liệu.
  * **Giám sát Chủ động:** Đã thiết lập **Cảnh báo CloudWatch** hoạt động tích hợp với **SNS**, cung cấp cảnh báo tức thì cho các lỗi nghiêm trọng (lỗi 5xx), chuyển nhóm từ vận hành phản ứng sang chủ động.

### BÀI HỌC KINH NGHIỆM

  * **Bộ nhớ so với Đồng thời Được cấp Phát:** Đối với API Gateway Serverless, việc đơn giản tăng bộ nhớ thường là cách hiệu quả chi phí nhất để chống lại Cold Start cho đến khi khối lượng truy cập đủ lớn để biện minh cho chi phí của Đồng thời Được cấp Phát (Provisioned Concurrency).
  * **Xác thực KHÔNG PHẢI là Làm sạch:** Xác thực đầu vào mạnh mẽ (Zod) là cần thiết nhưng chưa đủ; mã hóa đầu ra và làm sạch đúng cách chống lại XSS/Injection phải được sử dụng ở các bước tiếp theo.

