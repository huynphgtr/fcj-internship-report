---
title: "Worklog Tuần 8"
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

## Tuần 8: Triển khai Lõi RAG (Tích hợp Lõi AI)

### Mục tiêu Tuần 8:

  * Tích hợp thành công **Amazon Bedrock** để thực hiện cả nhiệm vụ **Tạo Vector nhúng (Embedding)** và **Tạo phản hồi LLM (LLM generation)**.
  * Thiết lập quy trình **RAG (Retrieval-Augmented Generation)** sử dụng **Pinecone/NeonDB** làm **Kho Vector (Vector Store)**.
  * Phát triển **`ChatbotAPI`** để quản lý luồng hội thoại đồng bộ.

### Các công việc sẽ được thực hiện trong tuần này:

| Ngày | Công việc | Ngày Bắt đầu | Ngày Hoàn thành | Nguồn |
| :--- | :--- | :--- | :--- | :--- |
| 2 | **CHỦ ĐỀ: AMAZON BEDROCK & TẠO VECTOR NHÚNG (EMBEDDING)** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Các khái niệm về Bedrock (Foundation Models, Anthropic Claude, Titan). <br>  + Quy trình Tạo Vector nhúng văn bản (Text Embedding) và vai trò của nó trong RAG. <br><br>- **Triển khai (Thực hành):** <br>  + Tạo **Vai trò IAM** để truy cập Bedrock. <br>  + Phát triển một Lambda tiện ích để chuyển đổi văn bản thô thành một vector bằng mô hình **Titan Embedding**. | 27/10/2025 | 27/10/2025 | |
| 3 | **CHỦ ĐỀ: THIẾT LẬP KHO VECTOR (Pinecone/NeonDB)** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Vai trò của Cơ sở dữ liệu Vector trong tìm kiếm độ tương đồng. <br>  + Điền dữ liệu vào Kho Vector bằng các đoạn kiến thức (knowledge chunks) RAG. <br><br>- **Triển khai (Thực hành):** <br>  + Thiết lập một **Chỉ mục Pinecone (Pinecone Index)** (hoặc kích hoạt `pgvector` trên NeonDB). <br>  + Viết một script để lấy các tài liệu kiến thức ban đầu (từ S3) và lưu trữ vector cùng siêu dữ liệu của chúng trong cơ sở dữ liệu. | 28/10/2025 | 28/10/2025 | |
| 4 | **CHỦ ĐỀ: CHATBOTAPI & QUY TRÌNH RAG (Luồng Đồng bộ)** <br><br>- **Hiểu biết Lý thuyết:** <br>  + Luồng RAG 3 giai đoạn: **Truy xuất (Tìm kiếm Vector)**, **Tăng cường Ngữ cảnh (Context Augmentation)**, **Tạo phản hồi (Gọi LLM)**.

[Image of 3 stage RAG pipeline flow diagram]
<br><br>- **Triển khai (Thực hành):** <br>  + Phát triển trình xử lý `ChatbotAPI`. **Thực hiện bước Truy xuất (Retrieval):** lấy lời nhắc của người dùng, chuyển đổi thành vector, tìm kiếm ngữ cảnh liên quan trong Pinecone/NeonDB. | 29/10/2025 | 29/10/2025 | |
| 5 | **CHỦ ĐỀ: TẠO PHẢN HỒI & PHẢN HỒI (GENERATION & RESPONSE)** <br><br>- **Hiểu biết Lý thuyết:** <br>  + **Kỹ thuật Lập trình Prompt (Prompt Engineering):** Cấu trúc Lời nhắc Hệ thống (System Prompt) (Ngữ cảnh + Hướng dẫn) cho LLM. <br>  + Xử lý phân tích cú pháp đầu ra LLM và chiến lược truyền tải phản hồi (response streaming). <br><br>- **Triển khai (Thực hành):** <br>  + **Thực hiện bước Tạo phản hồi (Generation):** Xây dựng prompt cuối cùng và gọi Bedrock (Claude) để tạo câu trả lời. <br>  + Xác minh chất lượng phản hồi và sự căn cứ (grounding) dựa trên ngữ cảnh đã truy xuất. | 30/10/2025 | 30/10/2025 | |
| 6 | **TỔNG KẾT TUẦN & DỌN DẸP TÀI NGUYÊN** <br><br>- **Tổng kết:** Kiểm tra độ trễ luồng RAG đầu cuối. Xem xét các chính sách truy cập Bedrock. <br>- **Dọn dẹp:** <br>  + Xóa các chỉ mục Pinecone không cần thiết hoặc dữ liệu thử nghiệm vector. <br>  + Đảm bảo các bucket S3 RAG được bảo mật đúng cách. | 31/10/2025 | 31/10/2025 | |

### Thành tựu Tuần 8:

  * **Lõi RAG Hoạt động:** Đã triển khai thành công quy trình RAG 3 giai đoạn, chuyển đổi văn bản người dùng thành vector, truy xuất dữ liệu ngữ cảnh từ Pinecone/NeonDB và tạo phản hồi có căn cứ thông qua Bedrock.
  * **Tích hợp Bedrock:** Đã thực hiện thành công các lệnh gọi API tới cả mô hình Titan Embedding và LLM Claude, thể hiện năng lực AI cơ bản.
  * **Thiết lập Kho Vector:** Đã thiết lập lược đồ cơ sở dữ liệu để lưu trữ và truy vấn vector nhúng cùng với siêu dữ liệu (sử dụng Pinecone hoặc `pgvector`), điều này rất quan trọng cho việc truy xuất ngữ cảnh.

### BÀI HỌC KINH NGHIỆM

  * **Quản lý Độ trễ LLM:** Các lệnh gọi đến Bedrock có thể gây ra độ trễ đáng kể; giới hạn 29 giây của API Gateway là một ràng buộc cứng, đòi hỏi phải tối ưu hóa cẩn thận (tăng bộ nhớ Lambda) và thiết kế bất đồng bộ cho các tác vụ nặng.
  * **Prompt Engineering là Chìa khóa:** Chất lượng đầu ra RAG tỷ lệ thuận với hiệu quả của **Lời nhắc Hệ thống (System Prompt)** được sử dụng để kết hợp ngữ cảnh đã truy xuất và truy vấn của người dùng.