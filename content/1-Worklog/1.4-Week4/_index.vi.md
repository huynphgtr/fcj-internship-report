---
title: "Worklog Tuần 4"
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:
*   Làm chủ kỹ năng quản trị hạ tầng và thao tác với các dịch vụ cốt lõi (IAM, VPC, EC2, S3) hoàn toàn thông qua giao diện dòng lệnh **AWS CLI v2**, hướng tới tư duy tự động hóa trong vận hành.
*   Thiết kế và triển khai chiến lược bảo vệ dữ liệu toàn diện với **AWS Backup**, tích hợp cơ chế thông báo (SNS) và tự động kiểm thử khả năng khôi phục (Restore) để đảm bảo tính sẵn sàng của hệ thống.
*   Nắm vững quy trình và thực hiện thành công việc di chuyển máy ảo (Migration) hai chiều giữa môi trường On-premise và AWS thông qua dịch vụ **VM Import/Export**, bao gồm việc xử lý định dạng image và phân quyền bảo mật chuyên sâu.
*   
### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | CHỦ ĐỀ: QUẢN TRỊ HẠ TẦNG VỚI AWS CLI (PHẦN 1) <br> - **Tìm hiểu lý thuyết:** <br>&emsp; + Tổng quan AWS CLI v2: Lợi ích trong tự động hóa và quản lý đa nền tảng. <br>&emsp; + Cơ chế xác thực: Quản lý Access Key/Secret Key an toàn và sử dụng Profiles cho nhiều môi trường. <br>&emsp; + Các định dạng đầu ra (JSON, Table, Text) và cách sử dụng Auto Prompt. <br> - **Thực hành:** <br>&emsp; + Setup môi trường: Cài đặt CLI, cấu hình `aws configure` (Region: ap-southeast-1). <br>&emsp; + Quản lý IAM: Tạo Group, User và xử lý Access Key qua dòng lệnh. <br>&emsp; + Triển khai mạng: Tạo VPC, Subnet, Internet Gateway và cấu hình Route Table hoàn toàn bằng lệnh. | 29/09/2025 | 29/09/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | CHỦ ĐỀ: AWS CLI (PHẦN 2) & TƯ DUY BACKUP CHIẾN LƯỢC <br> - **Thực hành AWS CLI:** <br>&emsp; + Compute & Security: Tạo Key Pair, Security Group (SSH Port 22) và khởi chạy EC2 Instance. <br>&emsp; + Storage & Messaging: Thao tác với S3 Bucket và gửi thông báo test qua SNS. <br>&emsp; + Cleanup: Dọn dẹp tài nguyên (Terminate EC2, Del VPC/S3) để tránh phát sinh chi phí. <br> - **Tìm hiểu lý thuyết AWS Backup:** <br>&emsp; + Định nghĩa RTO (Recovery Time Objective) và RPO (Recovery Point Objective). <br>&emsp; + Kiến trúc AWS Backup: Backup Plan, Vault Lock và cơ chế quản lý tập trung. | 30/09/2025 | 30/09/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | CHỦ ĐỀ: TRIỂN KHAI TỰ ĐỘNG HÓA AWS BACKUP <br> - **Thực hành - Giai đoạn chuẩn bị:** <br>&emsp; + Khởi tạo S3 Bucket lưu source code và triển khai hạ tầng mẫu (EC2, SNS, Lambda) bằng CloudFormation. <br> - **Thực hành - Cấu hình Backup:** <br>&emsp; + Tạo Backup Vault và thiết lập Backup Plan (Tần suất: Daily). <br>&emsp; + Gán tài nguyên tự động (Resource Assignment) thông qua cơ chế Tags. <br> - **Thực hành - Giám sát:** <br>&emsp; + Sử dụng CLI `put-backup-vault-notifications` để gửi Event backup tới SNS Topic quản trị. | 01/10/2025 | 01/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | CHỦ ĐỀ: KIỂM THỬ KHÔI PHỤC (RESTORE) & TỔNG QUAN VM IMPORT <br> - **Thực hành - Testing & Verification:** <br>&emsp; + Tạo On-Demand Backup và kích hoạt quy trình tự động hóa. <br>&emsp; + Kiểm chứng luồng: Backup Complete -> SNS Alert -> Lambda Trigger -> Auto Restore -> Check App Health. <br>&emsp; + Phân tích Log trong CloudWatch và dọn dẹp Stack Backup. <br> - **Tìm hiểu lý thuyết VM Import/Export:** <br>&emsp; + Các định dạng hỗ trợ (OVA, VMDK, VHD) và giới hạn kỹ thuật (Encryption, Boot mode). <br>&emsp; + Yêu cầu về S3 Bucket và IAM Role (vmimport). <br> - **Thực hành - Chuẩn bị:** <br>&emsp; + Cài đặt máy ảo Ubuntu (OpenSSH) trên VMware/VirtualBox và Export file image. | 02/10/2025 | 02/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | CHỦ ĐỀ: THỰC HIỆN MIGRATION (VM IMPORT/EXPORT) <br> - **Thực hành - Import to AWS:** <br>&emsp; + Upload Image lên S3 và cấu hình `trust-policy`, `role-policy` cho IAM Role. <br>&emsp; + Thực thi lệnh `aws ec2 import-image`, theo dõi tiến độ và Launch Instance từ AMI mới. <br> - **Thực hành - Export from AWS:** <br>&emsp; + Cấu hình ACL cho S3 (cấp quyền Write cho AWS Service). <br>&emsp; + Thực thi lệnh `create-instance-export-task` hoặc `export-image`. <br> - **Tổng kết tuần:** <br>&emsp; + Rà soát và Terminate toàn bộ tài nguyên (EC2, AMI, S3, Snapshot) của tuần học. | 03/10/2025 | 03/10/2025 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 4:
*   **Làm chủ kỹ năng quản trị qua dòng lệnh (AWS CLI):**
    *   Đã thoát ly khỏi tư duy "Click-ops" (thao tác thủ công trên Console), chuyển sang quản lý tài nguyên (IAM, VPC, EC2, S3) hoàn toàn bằng lệnh.
    *   Thành thạo việc cấu hình đa môi trường (Profiles), xử lý Output định dạng JSON/Table và sử dụng `Auto-prompt` để tăng tốc độ thao tác.
    *   Xây dựng được kiến trúc mạng VPC hoàn chỉnh (Subnet, Internet Gateway, Route Table) mà không cần giao diện đồ họa.

*   **Xây dựng chiến lược Bảo vệ dữ liệu toàn diện (Data Protection):**
    *   Thiết lập thành công quy trình **AWS Backup** tự động với cơ chế thông báo qua SNS.
    *   Triển khai mô hình **"Test-Restores" tự động hóa**: Sử dụng Lambda function để tự động kích hoạt restore và kiểm tra tính toàn vẹn của dữ liệu ngay khi backup hoàn tất – đảm bảo RTO/RPO luôn trong tầm kiểm soát.

*   **Thực thi quy trình Hybrid Cloud Migration:**
    *   Nắm vững quy trình đóng gói máy ảo (VM) từ môi trường On-premise (VMware/VirtualBox) chuẩn định dạng .vmdk/.ova.
    *   Thực hiện thành công việc **Import** máy ảo lên AWS thành AMI và **Export** ngược lại về môi trường local.
    *   Cấu hình chính xác các quyền IAM Role và S3 ACL phức tạp để cấp phép cho dịch vụ VM Import/Export hoạt động.


### BÀI HỌC RÚT RA
**Tư duy "Backup là chưa đủ, Restore mới là đích đến":**
    Một bản backup chưa bao giờ được thử khôi phục (Restore test) thì chỉ là một tệp tin rác tiềm năng. Việc tự động hóa quy trình kiểm tra sau khi backup (như bài lab dùng Lambda) là tiêu chuẩn bắt buộc cho hệ thống Production để tránh rủi ro "backup thành công nhưng restore thất bại".

**Sức mạnh của CLI trong Vận hành diện rộng:**
    Console rất tốt để học, nhưng CLI mới là công cụ để làm việc chuyên nghiệp. Khả năng script hóa các thao tác lặp lại (như tạo hàng loạt user, tắt mở server định kỳ) giúp tiết kiệm 80% thời gian vận hành và giảm thiểu lỗi do con người.

**Bảo mật trong Di chuyển (Migration Security):**
    Việc di chuyển dữ liệu giữa On-premise và Cloud (Import/Export) là thời điểm nhạy cảm nhất về bảo mật. Cần kiểm soát chặt chẽ quyền truy cập S3 (tránh public access), mã hóa dữ liệu đường truyền và xóa sạch các thông tin nhạy cảm (hard-coded credentials) trong máy ảo trước khi đóng gói.