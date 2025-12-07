---
title: "Blog 1"
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Tự động hóa quy trình thiết lập và hướng dẫn nhân viên với Amazon Connect bằng PingOne
bởi Michael Goligorsky , Manoj Srinivas và Ritesh Choudhary | vào 30 THÁNG 9 NĂM 2025 | trong [Amazon Connect](https://aws.amazon.com/blogs/contact-center/automate-agent-onboarding-with-amazon-connect-using-pingone/) 

Tốc độ và độ chính xác của quy trình on-boarding đóng vai trò quan trọng đối với hiệu suất hoạt động tại các trung tâm liên lạc hiện đại. Do nhu cầu kinh doanh, tính thời vụ và chuyên môn sâu rộng liên tục thay đổi, các tổ chức cần tối ưu hóa quy trình on-boarding này. Bằng cách tự động hóa các quy trình như cấp phát và hủy cấp phát, doanh nghiệp giảm thiểu lỗi vận hành, tăng cường bảo mật dữ liệu và rút ngắn đáng kể thời gian triển khai. Tự động hóa thực thi các biện pháp kiểm soát truy cập nhất quán dựa trên vai trò, xóa ngay lập tức thông tin đăng nhập của nhân viên nghỉ việc và giảm thiểu rủi ro liên quan đến quản trị thủ công. Hơn nữa, việc theo dõi kiểm toán tích hợp và giám sát truy cập theo thời gian thực mang lại tính minh bạch, đảm bảo tuân thủ quy định và phản ứng nhanh chóng với các mối đe dọa bảo mật mới nổi.

Trong các bài viết trước, chúng tôi đã trình bày cách tự động hóa quy trình on-boarding nhân viên bằng [các thao tác API](https://docs.aws.amazon.com/connect/latest/APIReference/API_CreateUser.html) cấp phát người dùng trong [Amazon Connect](https://aws.amazon.com/connect/) và [Okta](https://aws.amazon.com/blogs/contact-center/automate-agent-onboarding-with-amazon-connect-using-okta/) . Trong bài viết này, chúng tôi sẽ khám phá cách nâng cao hiệu quả hoạt động của trung tâm liên lạc trong quy trình onboarding nhân viên bằng cách tích hợp PingOne Event Hooks với Amazon Connect. Sau khi được cấu hình, tích hợp này cho phép tự động tạo mới nhân viên trong Amazon Connect ngay khi chúng được tạo trong PingOne. Tính năng tự động hóa này giúp giảm thiểu lỗi thủ công, hỗ trợ tuân thủ quy định và đẩy nhanh quy trình onboarding.

## Tổng quan về giải pháp

<img src="/images/Blog1_Figure1.jpg" alt="Figure 1" width="50%">

***Hình 1: Kiến trúc giải pháp – Cung cấp agent từ 1 đến 5.***

**Kiến trúc (Hình 1) của giải pháp được hiển thị ở trên.**

1.  Một nhân viên được thêm vào nhóm Amazon Connect trong PingOne.
2.  Việc thêm nhân viên vào nhóm Amazon Connect Agents sẽ kích hoạt Event Hook trong PingOne, gửi ID người dùng (User ID) và ID môi trường (Environment ID) của agent đến [Amazon API Gateway](https://aws.amazon.com/api-gateway/)
3.  Amazon API Gateway gọi [hàm AWS Lambda](https://aws.amazon.com/lambda/) để xử lý yêu cầu.
4.  [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) được sử dụng để lưu trữ thông tin xác thực API.
5.  Hàm AWS Lambda sử dụng ID môi trường (Environment ID) và ID người dùng (User ID) để gọi API người dùng PingOne nhằm truy xuất thông tin người dùng bổ sung, chẳng hạn như tên, họ và ID đăng nhập (login ID) của người dùng.
6.  Hàm Lambda sử dụng thông tin chi tiết về tác nhân để tạo tác nhân trong Amazon Connect bằng [API CreateUser](https://docs.aws.amazon.com/connect/latest/APIReference/API_CreateUser.html) .

## Điều kiện tiên quyết

Đối với hướng dẫn này, bạn cần có những điều kiện tiên quyết sau:

*   Một [tài khoản AWS](https://signin.aws.amazon.com/signin?redirect_uri=https%3A%2F%2Fportal.aws.amazon.com%2Fbilling%2Fsignup%2Fresume&client_id=signup)
*   Tài [khoản PingOne](https://www.pingidentity.com/en/try-ping.html)
*   Một [phiên bản Amazon Connect](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-connect-instances.html)
*   [Cấu hình tích hợp đăng nhập một lần (SSO) giữa Amazon Connect và PingOne](https://catalog.us-east-1.prod.workshops.aws/workshops/33e6d0e7-f927-4531-abb1-f28a86ba0872/en-US/2-sso-amazonconnect-pingone)

Ngoài ra, bạn phải có kiến ​​thức và hiểu biết về các dịch vụ và tính năng sau:

*   [AWS Lambda](https://aws.amazon.com/lambda/)
*   [Cổng API của Amazon](https://aws.amazon.com/api-gateway/)
*   Hiểu biết cơ bản về [API công khai của Amazon Connect](https://docs.aws.amazon.com/connect/latest/APIReference/Welcome.html)
*   Kiến thức cơ bản về [Amazon Connect](https://aws.amazon.com/connect/)
*   Kiến thức cơ bản về [PingOne](https://www.pingidentity.com/en/try-ping.html)
*   Kiến thức cơ bản về [AWS CloudFormation](https://aws.amazon.com/cloudformation/)

## Các bước triển khai

*   Cài đặt [Git](https://git-scm.com/)
*   Sử dụng Git, sao chép kho lưu trữ từ GitHub

```

git clone <https://github.com/aws-samples/sample-automate-agent-onboarding-with-amazon-connect-using-pingone.git>

``` 

*   Trong terminal của bạn, di chuyển vào thư mục gốc

```

cd sample-automate-agent-onboarding-with-amazon-connect-using-pingone

``` 

## Các bước cấu hình PingOne

### Cấu hình Nhóm người dùng và Phân công ứng dụng trong PingOne

*   **Đăng nhập vào Bảng điều khiển quản trị PingOne** – Truy cập bảng điều khiển Bảng điều khiển quản trị PingOne (PingOne Admin Console) bằng thông tin đăng nhập quản trị của bạn.
*   **Điều hướng đến môi trường Amazon Connect**
*   **Điều hướng đến Menu Nhóm (Groups)** – Vào phần **Thư mục (Directory)** và nhấp vào menu **Nhóm** (**Groups)** .
*   **Tạo nhóm mới** – Nhấp vào nút **Tạo nhóm mới (Add Group)** . Trong biểu mẫu xuất hiện:
    *   Nhập tên: **Amazon Connect**
    *   Tùy chọn, thêm **Mô tả (Description)** : Nhóm này chứa các tác nhân Amazon Connect. **( Hình 2 )**

Bạn cũng có thể mở rộng giải pháp này để cấu hình nhiều nhóm phù hợp với nhu cầu kinh doanh của mình. Các nhóm này có thể đại diện cho các vai trò công việc (chẳng hạn như nhân viên, giám sát và quản trị viên) hoặc các ngành nghề kinh doanh khác nhau.

<img src="/images/Blog1_Figure2.png" alt="Figure 2" width="50%">

***Hình 2: Thêm nhóm mới***

*   **Điều hướng đến Ứng dụng (Applications)**
*   Tạo một ứng dụng mới với loại ứng dụng **Worker** và **lưu** cấu hình.
*   Điều hướng đến tab **Resources** và liên kết phạm vi **openid**, **p1:read:user** hoặc **p1:read:users** với ứng dụng. **(Hình 3)**
*   Điều hướng đến tab **Truy cập** (**Access)** và liên kết nhóm **Amazon Connect Agents** đã tạo ở bước trước.

<img src="/images/Blog1_Figure3.png" alt="Figure 3" width="50%">

***Hình 3: Chỉ định phạm vi***

### Cấu hình PingOne Webhook

*   Điều hướng đến menu **Tích hợp** (**Intergrations)** – Đi tới phần **Webhooks** .
*   Chọn nút **Add Webhook** trên trang.
*   Hoàn thành các trường sau: (Hình 4)
    *   **Tên:** Cung cấp tên cho kết nối Webhook của bạn
    *   **URL đích:** Nhập URL đích. Hiện tại, bạn có thể để trống trường này hoặc sử dụng URL tạm thời. Sau khi triển khai ngăn xếp CloudFormation, URL API Gateway chính xác sẽ được cung cấp trong phần Đầu ra.
    *   **Định dạng:** Chọn Định dạng hoạt động Ping (JSON)
    *   **Cho phép kết nối TLS với chứng chỉ không đáng tin cậy**: Chọn hộp kiểm
    *   Trong **Loại sự kiện** , chọn **Thành viên của Nhóm Sự kiện**: **Thành viên của Nhóm đã tạo** và **Thành viên của Nhóm đã xóa** . ( Hình 5 )

<img src="/images/Blog1_Figure4.png" alt="Figure 4" width="50%">

***Hình 4: Tạo Webhook***

<img src="/images/Blog1_Figure5.png" alt="Figure 5" width="50%">

***Hình 5: Bật chế độ lọc sự kiện***

*   Lấy **client ID, client secret, environment ID** từ môi trường PingOne của bạn. **(Hình 6)**

<img src="/images/Blog1_Figure6.png" alt="Figure 6" width="50%">

***Hình 6: Lấy client ID, client secret, và environment ID từ PingOne***

## Triển khai AWS CloudFormation

*   Điều hướng đến trang dịch vụ **CloudFormation** trong **AWS Console** của bạn .
*   Chọn **Create stack with new resources**
*   Chọn **Upload a template file** và **upload the cft.yaml** lấy từ mẫu mã và chọn **Next.**
*   Nhập các tham số **CloudFormation** cho mẫu và chọn **Next** . **(Hình 7)**

<img src="/images/Blog1_Figure7.png" alt="Figure 7" width="50%">

***Hình 7: Cung cấp các tham số CloudFormation***

*   **Tên stack:** Cung cấp tên cho **stack CloudFormation** của bạn.
*   **ID client:** Nhập ID khách hàng lấy được từ PingOne
*   **Client Secret:** Nhập Client Secret lấy được từ PingOne
*   **Connect Instance ID**: Tìm [ID phiên bản Amazon Connect hoặc ARN của bạn](https://docs.aws.amazon.com/connect/latest/adminguide/find-instance-arn.html)
*   **Environment ID:** Nhập **Environment ID** lấy được từ PingOne
*   **Routing Profile ID**: Bạn có thể lấy ID Hồ sơ Định tuyến bằng CLI bằng cách chạy:

```

aws connect list-routing-profiles --instance-id Instance-ID

``` 

*   Thay thế **Instance-ID** bằng **Amazon Connect Instance ID** của bạn . Đầu ra sẽ bao gồm **Routing Profile ID** và **Name**. Chọn **Routing Profile ID** bạn muốn tự động gán cho các agent của mình. **(Hình 8)**

<img src="/images/Blog1_Figure8.png" alt="Figure 8" width="50%">

***Hình 8: Ví dụ về đầu ra của list-routing-profile***

*   **Tên Trình quản lý bí mật (Secret Manager):** Cung cấp tên cho kho lưu trữ Trình [quản lý bí mật](https://aws.amazon.com/secrets-manager/) nơi thông tin đăng nhập PingOne được lưu trữ và truy xuất một cách an toàn.
*   **ID Hồ sơ Bảo mật (Security Profile ID):** Bạn có thể lấy ID Hồ sơ Bảo mật bằng lệnh CLI sau:

```

aws connect list-security-profiles --instance-id Instance-ID

``` 

*   Thay thế **Instance-ID** bằng **Amazon Connect Instance ID** của bạn . Đầu ra sẽ bao gồm **Security Profile ID** và **Name** của từng hồ sơ. Chọn **Security Profile ID** mà bạn muốn tự động gán cho các tác nhân của mình. **(Hình 9)**

<img src="/images/Blog1_Figure9.png" alt="Figure 9" width="50%">

***Hình 9: Ví dụ về đầu ra của list-security-profile***

*   Xác nhận khả năng truy cập cần thiết cho mẫu **CloudFormation** và hoàn tất việc triển khai.

## Kiểm tra giải pháp

*   **Đăng nhập vào Bảng điều khiển quản trị PingOne** – Truy cập **Bảng điều khiển quản trị PingOne (PingOne Admin Console)** bằng thông tin đăng nhập quản trị của bạn.
*   Điều hướng đến **môi trường Amazon Connect**
*   Điều hướng đến phần **Thư mục (Directory)** và nhấp vào menu **Người dùng (Users)** .
*   Nhấp vào nút **Thêm người dùng (Add User)**, hoàn tất biểu mẫu **Thêm người dùng (Add User form)** , sau đó nhấp vào **Lưu (Save)** . **(Hình 10)**

<img src="/images/Blog1_Figure10.png" alt="Figure 10" width="50%">

***Hình 10: Thêm tác nhân mới***

*   Điều hướng đến **Tab Nhóm (Groups Tab)** . Chọn **Quản lý Nhóm** .
*   Chọn nhóm **Amazon Connect Agents** và nhấp vào nút **Lưu** . **(Hình 11)**

<img src="/images/Blog1_Figure11.png" alt="Figure 11" width="50%">

***Hình 11: Gán người dùng vào nhóm***

*   Đăng nhập vào phiên bản **Amazon Connect** của bạn .
*   Trong ngăn điều hướng bên trái, hãy vào mục **Người dùng (Users)** và chọn **Quản lý Người dùng (User Management)** . Bây giờ bạn sẽ thấy agent được tạo trong PingOne đã được tự động cung cấp trong Amazon Connect. **(Hình 12)**

<img src="/images/Blog1_Figure12.png" alt="Figure 12" width="50%">

***Hình 12: Các tác nhân Amazon Connect***

## Cân nhắc quan trọng về mặt kiến ​​trúc cho khối lượng công việc sản xuất

Amazon Connect áp dụng giới hạn Giao dịch mỗi giây (TPS) cho API để đảm bảo độ tin cậy và sử dụng công bằng cho tất cả khách hàng. Khi các ứng dụng vượt quá giới hạn này, chúng có thể bị điều tiết, dẫn đến các lệnh gọi API không thành công. Để xử lý TPS cao một cách trơn tru, chúng tôi khuyên bạn nên sử dụng các kiến ​​trúc không đồng bộ, tách rời với các dịch vụ như [Amazon SQS](https://aws.amazon.com/sqs/) (Dịch vụ Hàng đợi Đơn giản - Simple Queue Service). Ví dụ: các yêu cầu đến có thể được đẩy đến hàng đợi SQS, nơi chúng được xử lý với tốc độ được kiểm soát bởi các trình xử lý back-end, ngăn ngừa tình trạng TPS tăng đột biến.

## Phần kết luận

Bài viết này minh họa cách tích hợp PingOne với Amazon Connect giúp tự động hóa việc cấp quyền cho các nhân viên trung tâm liên hệ, từ đó nâng cao hiệu quả vận hành. Bằng cách tự động hóa quy trình onboarding cho nhân viên, các tổ chức có thể tiết kiệm lên đến 95% thời gian, đồng thời giảm bớt gánh nặng hành chính và chi phí. Khi thêm một nhân viên mới vào nhóm trong PingOne, họ sẽ tự động được cấp quyền phù hợp trong Amazon Connect, loại bỏ các thao tác thủ công và giảm thiểu sai sót. Sự kết hợp giữa PingOne và Amazon Connect không chỉ tăng hiệu suất làm việc, mà còn củng cố tính tuân thủ và bảo mật, giúp cải thiện năng suất tổng thể. Điều này cho phép đội ngũ IT tập trung vào các mục tiêu chiến lược, đồng thời đảm bảo quy trình onboarding của agent diễn ra trơn tru và an toàn.

## Về các tác giả

Michael Goligorsky là Kiến trúc sư Giải pháp Cấp cao tại Amazon Web Services, với hơn 25 năm kinh nghiệm trong lĩnh vực CNTT doanh nghiệp tại các công ty nằm trong danh sách Fortune 100. Ông tâm huyết với việc hợp tác với khách hàng để thiết kế các giải pháp đám mây sáng tạo, có khả năng mở rộng và hiệu quả, đáp ứng những thách thức phức tạp nhất của họ. Ngoài thời gian thiết kế kiến ​​trúc trên nền tảng đám mây, ông dành thời gian khám phá những điểm đến mới trên toàn cầu cùng gia đình.

Manoj Srinivas là Giám đốc Sản phẩm Cấp cao tại AWS, có trụ sở tại Dallas, Texas. Ông chuyên hỗ trợ các doanh nghiệp hiện đại hóa trải nghiệm khách hàng thông qua Amazon Connect. Ông tâm huyết với Quản lý Danh tính, Bảo mật và Truyền thông Hợp nhất, tập trung vào việc thúc đẩy việc áp dụng công nghệ đám mây cho các tổ chức. 

Ritesh Choudhary Ritesh Choudhary là Kiến trúc sư Giải pháp Chuyên biệt tại AWS. Ritesh hợp tác với khách hàng của chúng tôi để cung cấp dịch vụ khách hàng xuất sắc thông qua Amazon Connect. 
