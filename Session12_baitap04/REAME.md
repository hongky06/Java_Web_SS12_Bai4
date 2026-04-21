# Phần 1 – Phân tích Default Properties trong Spring Boot

Spring Boot cung cấp sẵn các cấu hình mặc định (Default Properties) như:

- server.port = 8080
- context-path = /
- logging, encoding,...

Các cấu hình này được quản lý thông qua cơ chế **Auto Configuration**.

---

## Cách override

Spring Boot cho phép ghi đè cấu hình bằng:

- application.properties
- application.yml
- biến môi trường

→ application.properties có độ ưu tiên cao hơn mặc định

---

## Tìm danh sách cấu hình ở đâu?

- Tài liệu chính thức của Spring Boot
- Gợi ý trực tiếp trong IDE (gõ server. sẽ hiện ra)

---

## Kết luận

- Có sẵn config mặc định
- Có thể override dễ dàng
- Không cần sửa code Java