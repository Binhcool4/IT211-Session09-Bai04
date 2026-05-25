# Phân tích sự khác biệt giữa môi trường Dev và Prod

## 1. Môi trường Development (Dev)

### Mục tiêu
- Hỗ trợ lập trình viên debug nhanh.
- Quan sát log trực tiếp trên console khi chạy ứng dụng.

### Cấu hình
- Sử dụng ConsoleAppender.
- Log level là DEBUG.
- Hiển thị đầy đủ thông tin chi tiết phục vụ debug.

### Lý do
- Dev cần xem ngay log khi code chạy.
- Không cần lưu log lâu dài.
- DEBUG giúp theo dõi chi tiết luồng xử lý và lỗi.

---

## 2. Môi trường Production (Prod)

### Mục tiêu
- Đảm bảo hiệu năng và ổn định hệ thống.
- Lưu log lâu dài để phục vụ monitoring và điều tra lỗi.

### Cấu hình
- Sử dụng RollingFileAppender.
- Ghi log vào file logs/app.log.
- Chỉ ghi từ mức INFO trở lên.
- Tự động rotate khi file vượt quá 10MB.
- Tự động nén file log cũ thành .gz.
- Giữ log tối đa 30 ngày.
- Giới hạn tổng dung lượng log archive là 2GB.

### Lý do
- Tránh đầy ổ cứng server.
- Dễ dàng backup và quản lý log.
- Không bật DEBUG để tránh log rác và giảm tải hệ thống.

---

## 3. So sánh Dev và Prod

| Tiêu chí | Dev | Prod |
|---|---|---|
| Nơi ghi log | Console | File |
| Log Level | DEBUG | INFO |
| Mục đích | Debug | Monitoring |
| Lưu log lâu dài | Không | Có |
| Rotate log | Không cần | Có |
| Nén log | Không | Có (.gz) |
| Giới hạn dung lượng | Không | 2GB |