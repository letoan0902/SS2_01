# Bài tập 1: Lý thuyết tổng quan về Web Service và định dạng dữ liệu

**Mục tiêu:** Ôn lại khái niệm Web Service, sự khác biệt giữa SOAP và REST, so sánh JSON và XML.

---

## Câu hỏi

### Câu 1: Trình bày khái niệm Web Service. Cho ví dụ thực tế.

**Khái niệm:**

Web Service là một hệ thống phần mềm được thiết kế để hỗ trợ tương tác giữa các máy tính (machine-to-machine) qua mạng. Nó cung cấp một giao diện (interface) cho phép các ứng dụng khác nhau giao tiếp với nhau, bất kể chúng được viết bằng ngôn ngữ lập trình nào hay chạy trên nền tảng nào.

Đặc điểm chính:
- Giao tiếp qua mạng (thường là HTTP/HTTPS)
- Độc lập nền tảng và ngôn ngữ lập trình
- Sử dụng các định dạng dữ liệu chuẩn (XML, JSON)
- Có thể được mô tả, phát hiện và gọi tự động

**Ví dụ thực tế:**

- **Cổng thanh toán (Payment Gateway):** Khi bạn mua hàng trên Shopee, ứng dụng Shopee gọi Web Service của VNPay/Momo để xử lý thanh toán.
- **Đăng nhập bằng Google/Facebook:** Các website sử dụng Web Service OAuth của Google/Facebook để xác thực người dùng.
- **Dự báo thời tiết:** Ứng dụng thời tiết trên điện thoại gọi Web Service của OpenWeatherMap API để lấy dữ liệu thời tiết.

---

### Câu 2: Hoàn thành bảng so sánh giữa SOAP và REST

| Tiêu chí | SOAP | REST |
|---|---|---|
| Giao thức truyền tải | HTTP, SMTP, TCP, UDP (hỗ trợ nhiều giao thức) | Chủ yếu sử dụng HTTP/HTTPS |
| Định dạng dữ liệu chính | XML (bắt buộc) | JSON, XML, HTML, Plain Text (linh hoạt, phổ biến nhất là JSON) |
| Trạng thái (stateful/stateless) | Có thể Stateful hoặc Stateless | Stateless (không lưu trạng thái giữa các request) |
| Tính dễ dàng triển khai | Phức tạp, cần tuân thủ nhiều tiêu chuẩn (WSDL, WS-Security...) | Đơn giản, nhẹ, dễ triển khai và sử dụng |

---

### Câu 3: Chuyển đổi JSON sang XML

**Dữ liệu JSON gốc:**

```json
{
  "sinhvien": {
    "maso": "SV001",
    "hoten": "Nguyễn Văn A",
    "diem": [8.5, 7.0, 9.0]
  }
}
```

**Chuyển đổi sang XML tương ứng:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sinhvien>
  <maso>SV001</maso>
  <hoten>Nguyễn Văn A</hoten>
  <diem>
    <item>8.5</item>
    <item>7.0</item>
    <item>9.0</item>
  </diem>
</sinhvien>
```

---

### Câu 4: Nêu ưu điểm của JSON so với XML trong truyền tải dữ liệu qua Web Service (ít nhất 2 điểm)

1. **Nhẹ hơn, tiết kiệm băng thông:** JSON có cú pháp ngắn gọn hơn XML (không cần thẻ đóng/mở dài dòng), giúp giảm kích thước dữ liệu truyền tải qua mạng. Ví dụ cùng một dữ liệu, JSON thường nhỏ hơn XML khoảng 30-50%.

2. **Dễ đọc và dễ parse:** JSON có cấu trúc đơn giản (key-value), dễ đọc với con người và dễ dàng parse bằng hầu hết các ngôn ngữ lập trình. JavaScript có thể parse JSON trực tiếp bằng `JSON.parse()` mà không cần thư viện bên ngoài.

3. **Tương thích tốt với JavaScript và các ứng dụng web hiện đại:** JSON là định dạng native của JavaScript, giúp việc tích hợp với các ứng dụng front-end (React, Angular, Vue) trở nên tự nhiên và hiệu quả hơn.

4. **Tốc độ xử lý nhanh hơn:** Do cấu trúc đơn giản, việc serialize/deserialize JSON nhanh hơn so với XML, giúp cải thiện hiệu suất của Web Service.

---
