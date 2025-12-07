---
title: "Blog 3"
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# Công bố tích hợp lưu trữ của bên thứ ba AWS Outposts với Dell và HPE

bởi Micah Walter | vào 30 THÁNG 9 NĂM 2025 | [Chia sẻ](https://aws.amazon.com/blogs/aws/announcing-aws-outposts-third-party-storage-integration-with-dell-and-hpe/#)

[Công bố tích hợp lưu trữ của bên thứ ba AWS Outposts với Dell và HPE.mp3](https://drive.google.com/file/d/15nyTBIdT7wNysfbQ74ONW-FnNivnbeL9/view?usp=drive_link)

Kể từ khi [công bố giá đỡ AWS Outposts thế hệ thứ hai](https://aws.amazon.com/blogs/aws/announcing-second-generation-aws-outposts-racks-with-breakthrough-performance-and-scalability-on-premises/) vào tháng 4 với hiệu suất và khả năng mở rộng đột phá, chúng tôi đã liên tục đổi mới vì lợi ích của khách hàng tại biên giới đám mây. Hôm nay, chúng tôi đang mở rộng chương trình tích hợp lưu trữ của bên thứ ba [AWS Outposts để bao gồm các hệ thống ](https://aws.amazon.com/outposts/)[Dell PowerStore](https://www.dell.com/en-us/shop/storage-servers-and-networking-for-business/sf/power-store) và [HPE Alletra Storage MP B10000](https://www.hpe.com/us/en/storage/alletra.html) , gia nhập danh sách các tích hợp hiện có của chúng tôi với [mảng lưu trữ doanh nghiệp tại chỗ NetApp](https://www.netapp.com/data-management/ontap-data-management-software/) và [Pure Storage FlashArray](https://www.purestorage.com/products/nvme/flasharray-x.html) . Chương trình này giúp khách hàng dễ dàng sử dụng AWS Outposts với mảng lưu trữ của bên thứ ba thông qua công cụ gốc của AWS. Việc tích hợp giải pháp này đặc biệt quan trọng đối với các tổ chức di chuyển khối lượng công việc VMware sang AWS, những tổ chức cần duy trì cơ sở hạ tầng lưu trữ hiện có trong quá trình chuyển đổi và đối với những tổ chức phải đáp ứng các yêu cầu nghiêm ngặt về lưu trữ dữ liệu bằng cách giữ dữ liệu tại chỗ trong khi sử dụng các dịch vụ AWS.

<img src="/images/Blog3_Figure1.png" alt="Figure 1">


Thông báo này được xây dựng dựa trên hai cột mốc quan trọng về tích hợp lưu trữ mà chúng tôi đã đạt được trong năm qua. Vào tháng 12 năm 2024, chúng tôi đã giới thiệu [khả năng gắn khối dữ liệu từ](https://aws.amazon.com/blogs/compute/new-simplifying-the-use-of-third-party-block-storage-with-aws-outposts/) các mảng lưu trữ của bên thứ ba vào các phiên bản Amazon EC2 trên Outposts trực tiếp thông qua AWS Management Console. Sau đó, vào tháng 7 năm 2025, chúng tôi đã cho phép [khởi động các phiên bản Amazon EC2 trực tiếp](https://aws.amazon.com/blogs/compute/deploying-external-boot-volumes-with-aws-outposts/) từ các mảng lưu trữ ngoài này. Giờ đây, với sự bổ sung của Dell và HPE, khách hàng có nhiều lựa chọn hơn về cách tích hợp các khoản đầu tư lưu trữ tại chỗ của mình với [AWS Outposts](https://aws.amazon.com/outposts/) .

## Khả năng tích hợp lưu trữ nâng cao

Tích hợp lưu trữ của bên thứ ba của chúng tôi hỗ trợ cả dữ liệu và ổ đĩa khởi động, cung cấp hai phương thức khởi động: iSCSI SANboot và Localboot. Tùy chọn iSCSI SANboot cho phép cả ổ đĩa khởi động chỉ đọc và đọc-ghi, trong khi Localboot hỗ trợ ổ đĩa khởi động chỉ đọc sử dụng giao thức iSCSI hoặc NVMe-over-TCP. Với phương pháp toàn diện này, khách hàng có thể quản lý tập trung tài nguyên lưu trữ của mình trong khi vẫn duy trì trải nghiệm kết hợp nhất quán mà Outposts cung cấp.

Thông qua Trình hướng dẫn Khởi chạy Phiên bản [Amazon EC2](https://aws.amazon.com/ec2/) trong AWS Management Console, khách hàng có thể cấu hình phiên bản của mình để sử dụng bộ nhớ ngoài từ bất kỳ đối tác nào được chúng tôi hỗ trợ. Đối với ổ đĩa khởi động, chúng tôi cung cấp [các AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) đã được AWS xác minh cho [Windows Server 2022](https://www.microsoft.com/en-us/windows-server) và [Red Hat Enterprise Linux 9](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux) , với các tập lệnh tự động hóa có sẵn thông qua [AWS Samples](https://github.com/aws-samples/sample-outposts-third-party-storage-integration) để đơn giản hóa quy trình thiết lập.

## Hỗ trợ nhiều cấu hình Outposts khác nhau

Tất cả các tính năng tích hợp lưu trữ của bên thứ ba đều được hỗ trợ trên máy chủ Outposts 2U và cả hai thế hệ tủ rack Outposts. Việc hỗ trợ tủ rack Outposts thế hệ thứ hai cho phép khách hàng kết hợp hiệu suất nâng cao của các phiên bản EC2 mới nhất của chúng tôi trên Outposts—bao gồm gấp đôi vCPU, bộ nhớ và băng thông mạng—với các giải pháp lưu trữ ưa thích của họ. Việc tích hợp này hoạt động liền mạch với cả khả năng mở rộng mạng được đơn giản hóa mới của chúng tôi và các phiên bản Amazon EC2 chuyên dụng được thiết kế cho khối lượng công việc có độ trễ cực thấp và thông lượng cao.

## Những điều cần biết

Khách hàng có thể bắt đầu sử dụng các tính năng này ngay hôm nay với các triển khai Outposts hiện có hoặc khi đặt hàng Outposts mới thông qua [Bảng điều khiển Quản lý AWS](https://aws.amazon.com/console/) . Nếu bạn đang sử dụng tích hợp lưu trữ của bên thứ ba với máy chủ Outposts, bạn có thể nhờ nhân viên tại chỗ hoặc nhà cung cấp CNTT bên thứ ba cài đặt máy chủ cho bạn. Sau khi máy chủ Outposts được kết nối với mạng của bạn, AWS sẽ cung cấp tài nguyên tính toán và lưu trữ từ xa để bạn có thể bắt đầu khởi chạy ứng dụng. Đối với việc triển khai tủ rack Outposts, quy trình bao gồm việc thiết lập, trong đó các kỹ thuật viên AWS sẽ xác minh tình trạng cơ sở và kết nối mạng trước khi lắp đặt và kích hoạt tủ rack. Các đối tác lưu trữ sẽ hỗ trợ triển khai các thành phần lưu trữ của bên thứ ba.

Việc tích hợp lưu trữ của bên thứ ba cho Outposts với tất cả các nhà cung cấp lưu trữ tương thích đều được cung cấp miễn phí tại tất cả các Khu vực AWS hỗ trợ Outposts. Xem phần Câu hỏi thường gặp về [máy chủ Outposts](https://aws.amazon.com/outposts/servers/faqs/) và [tủ rack Outposts](https://aws.amazon.com/outposts/rack/faqs/) để biết danh sách mới nhất các Khu vực được hỗ trợ.

Việc mở rộng chương trình tích hợp lưu trữ của bên thứ ba Outposts thể hiện cam kết liên tục của chúng tôi trong việc cung cấp các giải pháp đám mây lai linh hoạt, cấp doanh nghiệp, đáp ứng mọi nhu cầu của khách hàng trong hành trình chuyển đổi lên đám mây. Để tìm hiểu thêm về khả năng này và các nhà cung cấp lưu trữ được chúng tôi hỗ trợ, vui lòng truy cập [trang đối tác AWS Outposts](https://aws.amazon.com/outposts/partners) và tài liệu kỹ thuật của chúng tôi dành cho [máy chủ Outposts](https://docs.aws.amazon.com/outposts/latest/server-userguide/outpost-third-party-block-storage.html) , [tủ rack Outposts thế hệ thứ hai](https://docs.aws.amazon.com/outposts/latest/network-userguide/outpost-third-party-block-storage.html) và [tủ rack Outposts thế hệ đầu tiên.](https://docs.aws.amazon.com/outposts/latest/userguide/outpost-third-party-block-storage.html) Để tìm hiểu thêm về các giải pháp đối tác, vui lòng xem [bài viết về tích hợp Dell PowerStore với AWS Outposts](https://www.dell.com/en-us/blog/unleashing-hybrid-cloud-power-dell-powerstore-now-validated-for-aws-outposts/) và [bài viết về tích hợp HPE Alletra Storage MP B10000 với AWS Outposts](https://community.hpe.com/t5/around-the-storage-block/hpe-and-aws-extend-the-value-of-aws-outposts-with-hpe-alletra-mp/ba-p/7255845) .

## Về tác giả

Micah Walter  Micah Walter là Kiến trúc sư Giải pháp Cấp cao, chuyên hỗ trợ khách hàng doanh nghiệp tại khu vực Thành phố New York và các khu vực lân cận. Anh tư vấn cho các giám đốc điều hành, kỹ sư và kiến ​​trúc sư trong từng bước trên hành trình chuyển đổi sang điện toán đám mây, với trọng tâm sâu sắc vào tính bền vững và thiết kế thực tế. Trong thời gian rảnh rỗi, Micah thích hoạt động ngoài trời, chụp ảnh và chơi đùa cùng con cái trong nhà.

