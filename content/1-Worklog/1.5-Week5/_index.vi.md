---
title: "Worklog Tuần 5"
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:
*   Hiểu rõ và thực hành quy chuẩn phân loại tài nguyên bằng Tagging, quản lý nhóm tài nguyên tập trung với AWS Resource Groups và thao tác qua AWS CLI.
*   Triển khai kiến trúc Serverless Automation sử dụng AWS Lambda và Amazon EventBridge để tự động hóa quy trình Bật/Tắt hạ tầng nhằm tối ưu chi phí, kết hợp tích hợp thông báo về Slack.
*   Xây dựng hệ thống giám sát trực quan (Monitoring Dashboard) tự chủ bằng Grafana trên EC2, thiết lập kết nối bảo mật tới Amazon CloudWatch thông qua IAM.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | CHỦ ĐỀ: QUẢN LÝ TÀI NGUYÊN HIỆU QUẢ VỚI TAG & RESOURCE GROUPS <br> - Lý thuyết nền tảng: <br>&emsp; + Định nghĩa Tag (Key-Value) và các chiến lược phân loại tài nguyên (Owner, Environment, Cost Center). <br>&emsp; + Cơ chế hoạt động của AWS Resource Groups: Gom nhóm dựa trên Tag hoặc CloudFormation Stack để quản lý tập trung. <br> - **Thực hành:** <br>&emsp; + Thao tác gắn thẻ (Tagging): Khởi tạo EC2 Instance kèm Tag, thực hiện thêm/xóa Tag hàng loạt (Bulk actions) trên Console. <br>&emsp; + Sử dụng AWS CLI: Thực hành lệnh `create-tags` và lọc tài nguyên qua CLI. <br>&emsp; + Quản lý nhóm: Tạo Resource Group (Tag-based) để lọc các Instance theo bộ phận Marketing và dọn dẹp tài nguyên sau Lab. | 06/10/2025 | 06/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | CHỦ ĐỀ: TỰ ĐỘNG HÓA TỐI ƯU CHI PHÍ VỚI AWS LAMBDA (PHẦN 1) <br> - Kiến trúc Serverless Automation: <br>&emsp; + Phân tích mô hình hoạt động: Lambda (Compute) kết hợp EventBridge (Scheduler). <br>&emsp; + Tầm quan trọng của IAM Role trong việc cấp quyền tương tác giữa Lambda và EC2. <br> - **Thực hành:** <br>&emsp; + Chuẩn bị hạ tầng mạng: Thiết lập VPC `lambda-lab`, Public Subnet và Security Group. <br>&emsp; + Khởi tạo tài nguyên mẫu: Launch EC2 Instance và gắn Tag định danh `environment_auto: true` (Critical Step). <br>&emsp; + Thiết lập kênh thông báo: Tạo Slack Workspace và Incoming Webhook để tích hợp vào Code. <br>&emsp; + Cấu hình bảo mật: Tạo IAM Role `dc-common-lambda-role` với quyền truy cập EC2 và CloudWatch. | 07/10/2025 | 07/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | CHỦ ĐỀ: TỰ ĐỘNG HÓA TỐI ƯU CHI PHÍ VỚI AWS LAMBDA (PHẦN 2) <br> - **Thực hành:** <br>&emsp; + Xây dựng Logic (Coding): Viết Python Function sử dụng thư viện `boto3` để xử lý việc Start/Stop Instance dựa trên Tag. <br>&emsp; + Cấu hình Function: Thiết lập biến môi trường (Environment Variables) và Webhook URL. <br>&emsp; + Lên lịch tự động (Scheduling): Tạo Amazon EventBridge Rules để kích hoạt hàm theo chu kỳ (Rate expression). <br>&emsp; + Kiểm thử & Vận hành: Chạy Test Event, xác thực trạng thái Instance thay đổi trên Console và kiểm tra thông báo tại Slack channel. <br>&emsp; + Dọn dẹp tài nguyên Lab (Cleanup). | 08/10/2025 | 08/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | CHỦ ĐỀ: GIÁM SÁT HỆ THỐNG CHUYÊN SÂU VỚI GRAFANA (PHẦN 1) <br> - Tổng quan về Grafana trên AWS: <br>&emsp; + Các tính năng cốt lõi: Visualize, Dynamic Dashboards và Alerting. <br>&emsp; + Best Practices: Bảo mật Instance, quản lý Data Sources và mô hình IAM Role vs IAM User. <br> - **Thực hành:** <br>&emsp; + Chuẩn bị môi trường: Tạo VPC `Grafana-ASG` và Security Group mở port 3000 (Web UI) & SSH. <br>&emsp; + Quản lý định danh: Tạo IAM User (lấy Access Key cho Data Source) và IAM Role (quyền CloudWatch/EC2) để gán cho Grafana Server. | 09/10/2025 | 09/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | CHỦ ĐỀ: GIÁM SÁT HỆ THỐNG CHUYÊN SÂU VỚI GRAFANA (PHẦN 2) <br> - **Thực hành:** <br>&emsp; + Triển khai Grafana: SSH vào EC2, cài đặt qua Yum Repository, kích hoạt và kiểm tra Service status. <br>&emsp; + Cấu hình Monitoring: Đăng nhập Web Interface, kết nối CloudWatch Data Source bằng Credential đã tạo. <br>&emsp; + Thiết kế Dashboard: Tạo biểu đồ theo dõi Metric `CPUUtilization`, tùy chỉnh Dimension theo InstanceID. <br>&emsp; + Tổng kết tuần: Review lại toàn bộ kiến thức về Automation & Monitoring, thực hiện Terminate toàn bộ tài nguyên để tránh phí. | 10/10/2025 | 10/10/2025 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 5:
*   **Về Quản lý hạ tầng (Infrastructure Management):**
    *   Thành thạo kỹ thuật phân loại tài nguyên bằng **Tags (Metadata)** theo chuẩn Key-Value để định danh môi trường (Environment) và chủ sở hữu (Owner).
    *   Vận dụng thành công **AWS CLI** và **Resource Groups** để thao tác, gom nhóm và quản lý hàng loạt tài nguyên thay vì xử lý thủ công từng resource lẻ tẻ.
*   **Về Tự động hóa & Tối ưu chi phí (Automation & Cost Optimization):**
    *   Xây dựng thành công quy trình **Serverless Automation** sử dụng AWS Lambda (Python/Boto3) kết hợp Amazon EventBridge để tự động Bật/Tắt EC2 theo lịch trình, giúp loại bỏ chi phí chạy không tải.
    *   Tích hợp thành công hệ thống cảnh báo vận hành thời gian thực (Real-time Alerting) đẩy thông báo trạng thái Instance về **Slack Channel** qua Webhook.
*   **Về Giám sát hệ thống (System Monitoring):**
    *   Triển khai hoàn chỉnh **Monitoring Dashboard** trên nền tảng Grafana (Self-hosted trên EC2), kết nối thành công Data Source CloudWatch.
    *   Thiết lập được các biểu đồ trực quan hóa metric quan trọng (`CPUUtilization`) để theo dõi sức khỏe hệ thống một cách tập trung.

### BÀI HỌC RÚT RA

*   **Tư duy "Tagging First":** Việc gắn thẻ (Tagging) không chỉ để quản lý mà là nền tảng cốt lõi cho mọi quy trình tự động hóa (Automation) và quản lý chi phí (Cost Allocation). Code tự động hóa nên dựa trên Tag thay vì Hard-code ID tài nguyên để đảm bảo khả năng mở rộng (Scalability).
*   **Nguyên tắc đặc quyền tối thiểu (Least Privilege):** Trong bài Lab có thể dùng `FullAccess` cho tiện, nhưng trong môi trường thực tế (Production), cần tách biệt rõ ràng quyền hạn: Lambda chỉ cần quyền `Start/Stop` và Grafana chỉ cần quyền `ReadMetrics` để đảm bảo an toàn bảo mật.
*   **Kiến trúc Serverless:** Sử dụng Lambda kết hợp EventBridge là giải pháp tối ưu hơn hẳn việc chạy script Cronjob trên một EC2 riêng biệt, giúp giảm gánh nặng quản lý server và tiết kiệm chi phí vận hành.
*   **Cơ chế xác thực (Authentication Strategy):** Hiểu rõ sự khác biệt giữa IAM Role (gán cho Compute Instance để thực thi tác vụ) và IAM User (dùng Access Key cho các ứng dụng bên thứ 3 hoặc Data Source connector), tránh việc lưu trữ Access Key trực tiếp trong Code.
