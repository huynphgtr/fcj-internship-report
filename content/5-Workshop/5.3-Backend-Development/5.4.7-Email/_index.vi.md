---
title : "Thiết lập Email"
weight : 7
chapter : false
pre : " <b> 5.3.7 </b> "
---

## PHẦN 7: EMAIL & DOMAIN (AWS SES)



Để gửi email không bị vào Spam:



1.  **Mua Domain riêng:** Không dùng Gmail để gửi. Mua domain `.com` hoặc `.xyz`.

2.  **Verify Domain trong AWS SES:**

    *   Vào SES -> Verified Identities -> Create Identity (Domain).

3.  **Cấu hình DNS (Bắt buộc):**

    *   Thêm 3 bản ghi CNAME (DKIM) mà AWS cung cấp vào trang quản lý DNS.

    *   Thêm bản ghi TXT cho SPF: `v=spf1 include:amazonses.com ~all`.

    *   Thêm bản ghi DMARC: `v=DMARC1; p=none;`.

4.  **Request Production Access:** Gửi ticket cho AWS để thoát khỏi chế độ Sandbox (để gửi được cho người lạ).



---



