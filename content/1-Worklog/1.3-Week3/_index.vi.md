---
title: "Worklog Tuần 3"
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---


### Mục tiêu tuần 3:
* Nắm vững quy trình triển khai hạ tầng ứng dụng đa tầng bao gồm Lightsail, EC2, RDS Multi-AZ và hệ thống mạng VPC chuẩn Production.
* Vận hành thành thạo Auto Scaling Group kết hợp Application Load Balancer, đảm bảo ứng dụng mở rộng linh hoạt và duy trì tính sẵn sàng cao.
* Thực hành đầy đủ các mô hình scaling: manual, scheduled, dynamic và predictive; hiểu rõ cơ chế hoạt động và tình huống áp dụng.
* Tối ưu hóa bảo mật và chi phí bằng cách triển khai Static IP, Security Group theo nguyên tắc least privilege, snapshot và vertical scaling.
* Thiết lập hệ thống giám sát toàn diện bằng Amazon CloudWatch: theo dõi metrics, logs, tạo metric filter, alarm và xây dựng dashboard theo thời gian thực.

### Các công việc cần triển khai trong tuần này:

| Thứ   | Công việc   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                                                                     |
| ----- | ------------- | ------------ | --------------- | --------------------- |
| **2** | **Lý thuyết:**<br> - Tổng quan kiến trúc Lightsail & cơ chế tối ưu chi phí.<br> - Static IP, DNS, Security Groups và bề mặt tấn công.<br> - Kiến trúc Database tập trung – High Availability.<br><br>**Thực hành:**<br> - Tạo Lightsail Database (MySQL) cấu hình HA.<br> - Tạo instance WordPress/PrestaShop/Akaunting ở mức blueprint.  | 22/09/2025   | 22/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |
| **3** | **Lý thuyết:**<br> - Snapshot (manual/auto) và chiến lược backup.<br> - Khái niệm Vertical Scaling và Monitoring trong Lightsail.<br><br>**Thực hành:**<br> - Cấu hình WordPress bằng WP-CLI kết nối DB tập trung.<br> - Cấu hình PrestaShop & Akaunting, quản lý credentials & domain.<br> - Thiết lập Static IP cho toàn bộ instances.    | 23/09/2025   | 23/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |
| **4** | **Lý thuyết:**<br> - Giới thiệu Auto Scaling Group, Launch Template, ALB & Target Group.<br> - Chiến lược Scaling: Manual, Dynamic, Scheduled, Predictive.<br> - Khái niệm Multi-AZ trong RDS và HA.<br><br>**Thực hành:**<br> - Tạo VPC Lab (3 Public + 3 Private subnet).<br> - Tạo RDS Multi-AZ + Subnet Group + bảo mật SG.<br> - Khởi tạo EC2, cài Node.js, PM2, kết nối RDS.  | 24/09/2025   | 24/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |
| **5** | **Lý thuyết:**<br> - Cơ chế Health Check của ALB & ASG.<br> - Chiến lược tối ưu chi phí khi scaling EC2.<br> - Tư duy stateless khi deploy ứng dụng Web.<br><br>**Thực hành:**<br> - Tạo AMI → Launch Template → ASG.<br> - Tạo ALB & Target Group (port 5000).<br> - Kiểm thử scaling: Manual, Scheduled, Dynamic, Predictive.<br> - Vertical Scaling WordPress (swap Static IP).   | 25/09/2025   | 25/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |
| **6** | **Lý thuyết:**<br> - CloudWatch Metrics, Logs, Log Insights, Metric Filter, Alarm & Dashboard.<br> - Khái niệm giám sát security events qua logs.<br> - Tối ưu chi phí lưu trữ log & quản lý retention.<br><br>**Thực hành:**<br> - Deploy Stack CloudWatch Workshop bằng CloudFormation.<br> - Xem & phân tích CPU, EBS, annotation, search queries.<br> - Tạo Metric Filter (ERROR) → tạo Alarm (SNS).<br> - Tạo Dashboard tổng hợp logs/alarms.<br> - Cleanup tài nguyên toàn bộ tuần. | 26/09/2025   | 26/09/2025      | [https://cloudjourney.awsstudygroup.com/](https://cloudjourney.awsstudygroup.com/) |


### Kết quả đạt được tuần 3:
* Làm chủ triển khai ứng dụng trên AWS Lightsail: đã cấu hình thành công WordPress, PrestaShop và Akaunting sử dụng chung một cơ sở dữ liệu tập trung, đảm bảo tính ổn định và khả năng mở rộng.
* Thực hành đầy đủ quy trình Vertical Scaling: tạo snapshot, khởi tạo instance mới từ snapshot, hoán đổi Static IP và tối ưu chi phí vận hành.
* Xây dựng hạ tầng mạng chuẩn AWS: tạo VPC đa subnet (Public/Private), cấu hình Security Group theo nguyên tắc đặc quyền tối thiểu, thiết lập Subnet Group cho RDS Multi-AZ và kết nối thành công backend với RDS.
* Triển khai hoàn chỉnh cơ chế Auto Scaling & Load Balancing: tạo AMI – Launch Template – Auto Scaling Group – Target Group – Application Load Balancer, thực hành cả 4 mô hình scaling (Manual, Scheduled, Dynamic, Predictive).
* Vận hành CloudWatch toàn diện: đọc & phân tích Metrics, Logs, Log Insights; tạo Metric Filter phát hiện ERROR; thiết lập Alarm gửi email qua SNS; xây dựng Dashboard giám sát ứng dụng theo thời gian thực.


### Bài học rút ra:

* Ứng dụng cần được thiết kế theo mô hình **stateless** để đảm bảo khả năng mở rộng và dễ dàng scale-out.
* Luôn kiểm tra kết nối database trước khi cấu hình ứng dụng giúp tránh phần lớn lỗi phát sinh khi deploy.
* Monitoring không chỉ dùng để quan sát mà còn giúp đưa ra quyết định: annotations, math expressions và metric filters giúp rút ngắn thời gian phân tích lỗi.
* Bảo mật và tối ưu chi phí phải được đặt song song: đóng SSH sau khi cấu hình, thiết lập retention logs hợp lý để tránh phát sinh chi phí ngầm.
* Không được xem nhẹ naming convention: chỉ cần sai một ký tự trong tên ASG hoặc namespace cũng có thể khiến Predictive Scaling hoặc CloudWatch không hoạt động.
* Việc dọn dẹp tài nguyên sau mỗi buổi thực hành là thói quen quan trọng để kiểm soát chi phí cloud và giữ môi trường luôn chuẩn sạch.

