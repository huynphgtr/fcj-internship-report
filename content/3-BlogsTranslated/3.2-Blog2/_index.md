---
title: "Blog 2"
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# Game 24/7 mở rộng tệp người dùng và nền tảng thiết bị thông qua AWS

bởi John D'Eufemia và Max Menestrier | vào 30 THÁNG 9 NĂM 2025 | [Chia sẻ](https://aws.amazon.com/blogs/gametech/24-7-games-reaches-new-audiences-and-devices-with-aws/#)

Theo “truyền thuyết Internet”, phiên bản kỹ thuật số đầu tiên của trò Solitaire được tạo ra bởi một thực tập sinh vào năm 1990, và nhanh chóng trở thành trò chơi kinh điển gắn liền với hệ điều hành PC. Tương tự, vào năm 2007, John Battagline, một thực tập sinh có chút thời gian rảnh, phát hiện ra máy tính của mình chỉ có những chương trình cơ bản, hoàn toàn không có trò chơi nào. Vì thế, anh đã tự xây dựng một phiên bản [Solitaire](https://www.247solitaire.com/) dựa trên Flash, có thể chạy trực tiếp trong trình duyệt web. Sau khi chia sẻ đường link cho bạn bè, trò chơi bất ngờ trở nên cực kỳ phổ biến.

Thành công này đã thúc đẩy ông thành lập công ty [24/7 Games](https://www.247games.com/) , sau này cung cấp các trò chơi bài, giải đố và chữ cổ điển cho người chơi trực tuyến. Hiện nay, 24/7 Games sở hữu hơn 270 trò chơi trực tuyến miễn phí, dựa trên HTML5 và có nền tảng chạy trên Amazon Web Services (AWS) từ năm 2012. Nền tảng của họ thu hút 10,5 triệu người chơi trên toàn cầu, với lượng người chơi trung bình hàng ngày là 500.000 và con số này vẫn đang tiếp tục tăng.

<img src="/images/Blog2_Figure1.png" alt="Figure 1" width="50%">

“Nếu không có AWS, chúng tôi không thể hoạt động ở quy mô lớn”, Battagline, CEO kiêm Nhà sáng lập của 24/7 Games, cho biết. “Tất cả trò chơi của chúng tôi đều được lưu trữ tại một địa điểm, với dịch vụ rất đơn giản và nhất quán, điều này rất quan trọng khi bạn muốn tạo ra những trò chơi kinh điển vượt thời gian.”

Ngoài khả năng truy cập qua trình duyệt, các tựa game trên 24/7 Games còn có sẵn trên các hệ điều hành Android và iOS. Gần đây nhất, công ty đã bổ sung hỗ trợ máy tính bảng Amazon Kindle Fire và dự định triển khai các ứng dụng trên TV thông minh trong tương lai. Với nền tảng AWS có khả năng mở rộng và độ trễ thấp, 24/7 Games có thể đóng gói ứng dụng một cách trực quan cho các nền tảng giải trí mới để mở rộng phạm vi tiếp cận người chơi. Trên thực tế, thách thức lớn nhất đối với nhóm phát triển là điều chỉnh cơ chế điều khiển từ bàn phím và chuột sang màn hình cảm ứng, và sắp tới là điều khiển từ xa.

## Phát triển thống nhất

Việc đưa 24/7 Games lên Kindle Fire đánh dấu bước tiến tiếp theo trong quá trình phát triển mới nhất của công ty. Trước đây, mỗi trò chơi được cung cấp dưới dạng một ứng dụng riêng biệt. Vào tháng 6, công ty đã hợp nhất các trò chơi thành một ứng dụng duy nhất để đơn giản hóa trải nghiệm của người chơi. Do tính đơn giản của trò chơi, việc này có phần tẻ nhạt hơn là phức tạp.

Giờ đây, các nhà phát triển có thể áp dụng các thay đổi nền tảng cho toàn bộ trò chơi, thay vì phải xử lý từng bản cập nhật riêng lẻ. Đồng thời, các trò chơi cũng có thể được điều chỉnh riêng biệt mà không ảnh hưởng đến trải nghiệm tổng thể của ứng dụng. Động thái này đã mang lại hiệu quả, với lưu lượng người chơi tăng 10% trong năm nay. Nó cũng giúp đơn giản hóa cách người mua quảng cáo bảo mật kho quảng cáo, giúp tăng tiềm năng doanh thu.

“Lúc mới bắt đầu, tôi chỉ muốn tiếp tục tạo nội dung. Mỗi trang web tôi tạo ra đều tốt hơn một chút, nhưng theo thời gian, việc quản lý hàng trăm tên miền và các sản phẩm riêng biệt trở thành một cơn ác mộng. Chúng tôi đã hợp nhất mọi thứ về mặt công nghệ để có thể tiếp tục phát triển. Điều này cũng giúp ích cho việc xây dựng thương hiệu, giúp người chơi dễ dàng tìm thấy trò chơi của chúng tôi và người mua quảng cáo dễ dàng mua hàng tồn kho hơn”, Battagline giải thích.

Sau khi hợp nhất ứng dụng, Battagline tiếp tục tập trung vào việc ra mắt trên Kindle Fire, một lựa chọn phát triển vừa mang tính chiến lược vừa mang tính cá nhân. Anh chia sẻ: “Nguồn cảm hứng chính của tôi là tạo ra các phiên bản trực tuyến của những trò chơi kinh điển mà tôi từng chơi với bà, và thiết bị ưa thích của bà là máy tính bảng Kindle Fire, vì vậy việc ra mắt trên nền tảng này cũng rất quan trọng đối với tôi. Trước đây, chúng tôi có các trò chơi riêng lẻ trên Kindle Fire, nhưng bản chất sản phẩm quá rộng khiến việc duy trì chúng trở nên khó khăn. Giờ đây, khi ứng dụng của chúng tôi đã được hợp nhất, việc hỗ trợ trên nhiều nền tảng trở nên dễ dàng hơn nhiều và chúng tôi có thể cung cấp trò chơi ở bất cứ nơi nào người chơi muốn truy cập.”

## Mở rộng khả năng tiếp cận

Vì ứng dụng đã chạy trên Android, việc xây dựng ứng dụng 24/7 Games cho máy tính bảng Kindle Fire chỉ mất chưa đầy hai tuần. Sau đó, nhóm kỹ thuật dành thêm vài tuần để thử nghiệm và gỡ lỗi để đảm bảo hiệu suất đạt tiêu chuẩn và đồ họa chạy mượt mà. Hiện tại, họ đang tập trung vào việc chuẩn bị ứng dụng cho các nền tảng và thiết bị giải trí khác, chẳng hạn như TV thông minh và màn hình giao thông công cộng.

“Chúng tôi đang hướng tới một tương lai mà các tựa game 24/7 có thể chơi trên mọi thiết bị trên hành tinh. Bạn không cần phải tái tạo những trò chơi kinh điển như Solitaire, cờ vua, poker hay Scrabble, nhưng bạn phải mang đến trải nghiệm tích cực và nhất quán, điều mà chúng tôi không thể làm được nếu không có AWS. Họ hỗ trợ chúng tôi trên toàn cầu và tiếp tục cung cấp cho chúng tôi công nghệ đáng tin cậy cần thiết để vận hành và phát triển các trò chơi của mình”, Battagline giải thích. “Hiện tại, chúng tôi gần như đã gắn bó với AWS. Trước hết, dịch vụ khách hàng rất tuyệt vời, chúng tôi có thể tin tưởng các công cụ và dịch vụ, và hiệu suất chi phí của chúng tôi rất phi thường. Điều này cho chúng tôi sự tự tin để tiếp tục phát triển. Bằng chứng nằm ở thực tế.”

## Dịch vụ AWS đang được sử dụng

24/7 Games chủ yếu sử dụng Amazon Simple Storage Service ( [Amazon S3](https://aws.amazon.com/s3/) ), [Amazon Route 53](https://aws.amazon.com/route53/) và [Amazon CloudFront](https://aws.amazon.com/cloudfront/) để vận hành nền tảng. Trò chơi được lưu trữ trên Amazon S3, truy cập thông qua định tuyến DNS của Amazon Route 53 và được phân phối thông qua mạng phân phối nội dung (CDN) Amazon CloudFront. 24/7 Games đã sử dụng các thành phần cốt lõi này kể từ khi chuyển sang AWS vào năm 2012, thực hiện các điều chỉnh nhỏ hoặc thêm mã tùy chỉnh vào thiết lập khi cần thiết.

Ban đầu, Battagline xây dựng trò chơi của mình bằng giải pháp lưu trữ web trọn gói, và trong một thời gian, giải pháp này đã đáp ứng được nhu cầu của anh. Khi trò chơi của anh ngày càng phổ biến, độ trễ và khả năng mở rộng trở thành vấn đề. Sau đó, một trong những trang web, cũng do nhà cung cấp lưu trữ, bị tấn công DDoS (Tấn công Từ chối Dịch vụ Phân tán) và máy chủ đó ngừng hoạt động. Điều này đồng nghĩa với việc các trò chơi không còn được tìm thấy thông qua công cụ tìm kiếm và trở thành yếu tố quyết định trong việc tìm kiếm một phương pháp tiếp cận mới.

“Chúng tôi đã áp dụng các trang web của mình lên AWS, và nó hoàn toàn phù hợp. Chúng tôi cung cấp các trang tĩnh có độ trễ thấp và giờ đây có thể thực hiện lưu trữ đệm biên trên toàn cầu. Gần như chỉ sau một đêm, lưu lượng truy cập của chúng tôi tăng vọt. Chúng tôi muốn trò chơi của mình tải nhanh nhất có thể. Trên AWS, chúng tôi đạt điểm 100%”, Battagline chia sẻ. “Là một chủ doanh nghiệp nhỏ, tôi phải xoay sở rất nhiều việc, nên thật tuyệt khi có một giải pháp "cài đặt và quên" mà vẫn cho phép chúng tôi kiểm soát việc tùy chỉnh và điều chỉnh.”

## Lời kết truyền cảm hứng

Battagline kết luận bằng lời khuyên dành cho các nhà phát triển game casual mới nổi. Ông nói: "Hãy làm điều bạn yêu thích. Mọi người thường cố gắng nhồi nhét vào trào lưu, nhưng điều đó không phải lúc nào cũng thú vị. Hãy theo đuổi những gì bạn thấy thú vị, và mặc dù vất vả, nhưng nó cũng mang lại rất nhiều niềm vui."

[Tìm hiểu thêm](https://aws.amazon.com/gametech/) về cách xây dựng, vận hành và phát triển trò chơi bằng AWS hoặc [liên hệ](https://pages.awscloud.com/Media-and-Entertainment-Contact-Us.html) với đại diện AWS for Games.

**Đọc thêm**

  * [Xây dựng hệ thống trò chơi an toàn và linh hoạt với Amazon CloudFront](https://aws.amazon.com/blogs/gametech/building-resilient-and-secure-game-backends-with-amazon-cloudfront/)
  * [Cách mạng hóa trò chơi với người bạn đồng hành AI mô hình ngôn ngữ nhỏ](https://aws.amazon.com/blogs/gametech/revolutionizing-games-with-small-language-model-ai-companions/)
  * [Triển khai ứng dụng web đầu tiên của bạn với Amazon GameLift Streams](https://aws.amazon.com/blogs/gametech/deploy-your-first-web-application-with-amazon-gamelift-streams/)


## Về các tác giả

John D'Eufemia John D'Eufemia là Trưởng phòng quản lý tài khoản tại AWS, chuyên hỗ trợ khách hàng trong lĩnh vực Truyền thông, Giải trí, Trò chơi và Thể thao.

Max Menestrier Max Menestrier là Kiến trúc sư giải pháp tại AWS, chuyên hỗ trợ khách hàng trong ngành công nghiệp trò chơi.

