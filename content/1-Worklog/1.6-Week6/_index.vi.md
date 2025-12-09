---
title: "Worklog Tuần 6"
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:
*   Xây dựng hệ thống phân quyền nâng cao (Advanced IAM), kiểm soát truy cập tài nguyên EC2 dựa trên Resource Tags và Region.
*   Triển khai quản lý vận hành quy mô lớn với AWS Systems Manager (SSM), thực hiện vá lỗi (Patching) và chạy lệnh từ xa (Run Command) không cần SSH/RDP.
*   Làm chủ kỹ thuật Infrastructure as Code (IaC) với AWS CloudFormation từ cơ bản đến nâng cao (StackSets, Drift Detection) để triển khai hạ tầng nhất quán.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **CHỦ ĐỀ: BẢO MẬT NÂNG CAO - KIỂM SOÁT TRUY CẬP VỚI IAM & TAGS** <br><br>- **Tìm hiểu lý thuyết:** <br>&emsp; + Nguyên tắc "Least Privilege" (Đặc quyền tối thiểu) trong thực tế. <br>&emsp; + Cơ chế IAM Policy Conditions: Giới hạn quyền dựa trên Resource Tags và Region. <br><br>- **Thực hành (Lab):** <br>&emsp; + **Setup:** Tạo IAM User/Group quản trị và thiết kế 5 Policy riêng biệt (List, Create Tags, Run Instances...). <br>&emsp; + **Implementation:** Tạo IAM Role `ec2-admin-team-alpha` gắn các policy điều kiện (chỉ cho phép thao tác nếu Tag `Team=Alpha`). <br>&emsp; + **Verification:** Thực hiện "Switch Role" và kiểm thử các kịch bản: tạo đúng/sai Tag, truy cập sai Region để xác thực tính bảo mật. | 13/10/2025 | 13/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | **CHỦ ĐỀ: QUẢN LÝ VẬN HÀNH TỰ ĐỘNG VỚI AWS SYSTEMS MANAGER (SSM)** <br><br>- **Tìm hiểu lý thuyết:** <br>&emsp; + Tổng quan SSM: Quản lý hạ tầng không cần SSH/RDP. <br>&emsp; + Patch Manager: Tự động hóa vá lỗi OS và App. <br>&emsp; + Run Command: Thực thi lệnh từ xa an toàn trên quy mô lớn. <br><br>- **Thực hành (Lab):** <br>&emsp; + **Setup:** Tạo VPC, khởi tạo 2 Windows Instances. Cấu hình IAM Role với policy bắt buộc `AmazonSSMManagedInstanceCore`. <br>&emsp; + **Operation:** Sử dụng Fleet Manager kiểm tra trạng thái Managed Nodes. Thực hiện Patching thủ công (Scan & Install). <br>&emsp; + **Remote Command:** Dùng Run Command chạy PowerShell (`net user`) trên nhiều máy cùng lúc và đẩy log ra S3. | 14/10/2025 | 14/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | **CHỦ ĐỀ: INFRASTRUCTURE AS CODE VỚI CLOUDFORMATION (CƠ BẢN)** <br><br>- **Tìm hiểu lý thuyết:** <br>&emsp; + Khái niệm IaC và lợi ích của CloudFormation (Consistency, Safety). <br>&emsp; + Cấu trúc Template (YAML/JSON): Parameters, Resources, Outputs, Intrinsic Functions (`!Ref`, `!GetAtt`). <br><br>- **Thực hành (Lab):** <br>&emsp; + **Environment:** Thiết lập AWS Cloud9 làm IDE, cài đặt `cfn-lint`. <br>&emsp; + **Deploy:** Viết Template `singleec2instance.yaml` để tạo EC2, Security Group. <br>&emsp; + **Validate:** Kiểm tra cú pháp template và thực hiện `create-stack` qua CLI. Verify kết quả trên Console. | 15/10/2025 | 15/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | **CHỦ ĐỀ: INFRASTRUCTURE AS CODE VỚI CLOUDFORMATION (NÂNG CAO)** <br><br>- **Tìm hiểu lý thuyết:** <br>&emsp; + Custom Resources (kết hợp Lambda), Mappings, StackSets (Multi-region/Multi-account). <br>&emsp; + Drift Detection: Phát hiện sai lệch cấu hình. <br><br>- **Thực hành (Lab):** <br>&emsp; + **Scenario 1:** Sử dụng Custom Resources để tự động tạo SSH Key Pair lưu vào SSM Parameter Store. <br>&emsp; + **Scenario 2:** Triển khai StackSets để tạo tài nguyên đồng loạt trên nhiều Region. <br>&emsp; + **Scenario 3:** Thực hiện Drift Detection bằng cách sửa tay tài nguyên và chạy kiểm tra để thấy sự sai lệch. | 16/10/2025 | 16/10/2025 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | **TỔNG KẾT TUẦN & DỌN DẸP TÀI NGUYÊN** <br><br>- **Review:** Hệ thống hóa lại tư duy từ quản lý thủ công (IAM Tagging) -> Quản lý tập trung (SSM) -> Tự động hóa code (CloudFormation). <br>- **Cleanup:** <br>&emsp; + CloudFormation: Xóa toàn bộ Stacks và StackSets (quan trọng: xóa theo đúng thứ tự phụ thuộc). <br>&emsp; + SSM: Terminate các EC2 Windows và xóa S3 bucket lưu logs. <br>&emsp; + IAM: Xóa các Role và Policy thử nghiệm. | 17/10/2025 | 17/10/2025 | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 6:
*   **Về Kiểm soát Bảo mật (Security Governance):**
    *   Thiết kế thành công mô hình phân quyền dựa trên thuộc tính (**ABAC** - Attribute-Based Access Control) sử dụng IAM Policy Conditions. Đã kiểm chứng việc cô lập quyền hạn giữa các team (Alpha vs Beta) và giới hạn địa lý (Region Restriction) mà không cần tạo nhiều tài khoản AWS riêng biệt.
*   **Về Vận hành Hệ thống (System Operations):**
    *   Loại bỏ sự phụ thuộc vào Bastion Host/SSH keys nhờ sử dụng **AWS Systems Manager (SSM)**.
    *   Thực hiện thành công quy trình vá lỗi (Patching) và chạy lệnh (Run Command) đồng loạt trên nhiều máy chủ Windows, chứng minh khả năng quản lý hạm đội (Fleet Management) quy mô lớn.
*   **Về Tự động hóa Hạ tầng (Infrastructure as Code):**
    *   Chuyển đổi tư duy từ "ClickOps" (thao tác chuột) sang "DevOps" bằng việc triển khai hạ tầng qua **CloudFormation**.
    *   Thành thạo việc sử dụng **Drift Detection** để phát hiện các thay đổi cấu hình trái phép (Configuration Drift), đảm bảo tính toàn vẹn của môi trường Production.

### Bài học rút ra
*   **Sức mạnh của IAM Conditions:** Bảo mật không chỉ là "Ai được làm gì" mà còn là "Làm ở đâu và trên cái gì". Việc kết hợp Tags vào IAM Policy là phương pháp tối ưu nhất để quản lý môi trường Multi-tenant (nhiều team dùng chung account).
*   **Tư duy "Immutable Infrastructure":** Với CloudFormation, hạn chế tối đa việc sửa tay (Manual changes) trên Console. Nếu cần thay đổi, hãy sửa Code (Template) và Update Stack. Sử dụng Drift Detection thường xuyên để duy trì kỷ luật này.
*   **Zero-Trust với SSM:** Không cần mở port 22 (SSH) hay 3389 (RDP) ra Internet là một bước tiến lớn về bảo mật. Hãy tận dụng SSM Session Manager và Run Command thay thế hoàn toàn cho các phương thức truy cập truyền thống.
