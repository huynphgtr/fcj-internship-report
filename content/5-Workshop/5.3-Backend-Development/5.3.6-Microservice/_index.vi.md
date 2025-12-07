---
title : "Kết nối microservices"
weight : 6
chapter : false
pre : " <b> 5.3.6 </b> "
---
## PHẦN 6: KẾT NỐI MICROSERVICES (AI SERVICE)



Khi Backend cần gọi một Lambda khác (AI Service).



1.  **Nguyên tắc:** Dùng `axios` gọi HTTP request sang API Gateway của AI Service.

2.  **Lưu ý Timeout:**

    *   API Gateway giới hạn 29s.

    *   Cần cấu hình `timeout: 29` trong `serverless.yml` cho cả Backend và AI Service.

    *   Cần tăng RAM cho AI Service (3GB) để xử lý nhanh hơn, tránh lỗi 504.



**Code mẫu gọi AI:**

```typescript

import axios from 'axios';



export const callAI = async (prompt: string) => {

  try {

    const res = await axios.post(process.env.AI_SERVICE_URL, { prompt }, {

      timeout: 25000 // Timeout client < 29s

    });

    return res.data;

  } catch (e) {

    console.error("AI Error:", e.message);

    throw new Error("AI Service unavailable");

  }

};

```



---



