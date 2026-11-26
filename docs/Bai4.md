# Bài 4. Bảo mật ứng dụng đám mây

## Phần A - Quản lý bí mật

- Đã kiểm tra lịch sử Git, chưa phát hiện bí mật thật trong kết quả kiểm tra.
- Đã tạo 4 Codespaces Secrets.
- Đã bật Push protection và Dependabot alerts.
- API hoạt động trên Windows mà không cần file .env.
- Chưa Rebuild Codespaces do hết hạn mức lưu trữ miễn phí.

## Phần B - Xác thực và phân quyền

| Kiểm thử | Kết quả | Đánh giá |
|---|---|---|
| Không có JWT | 401 | PASS |
| Đăng ký tài khoản | 201 | PASS |
| Đăng nhập | 200 | PASS |
| Truy cập bằng JWT | 200 | PASS |
| Tạo ghi chú có owner | 201 | PASS |
| SV2 đọc ghi chú SV1 | 404 | PASS |
| NoSQL Injection | 401 | PASS |
| Yêu cầu đăng nhập thứ 21 | 429 | PASS |

## Phần C - Quét lỗ hổng

Ngày kiểm tra: 26/11/2026.
Trivy: 0.76.2.

| Image | Kích thước (Disk usage) | HIGH | CRITICAL |
|---|---:|---:|---:|
| node:22-alpine | 289 MB | 10 | 0 |
| node:22 | 1.67 GB | 479 | 20 |

- npm audit: 0 vulnerabilities.
- Dependabot: 0 cảnh báo đang mở trước khi push bài 4.
- Ưu tiên Alpine vì kích thước nhỏ và ít lỗ hổng được báo cáo.
- Tiếp tục theo dõi và cập nhật các bản vá bảo mật.

## Phần D - Phân tích rủi ro

| Nội dung | Phân tích |
|---|---|
| Cấu hình | Network Access 0.0.0.0/0 |
| Rủi ro | Mọi địa chỉ IPv4 có thể thử kết nối, tăng nguy cơ dò mật khẩu và truy cập trái phép |
| Phân quyền | notes_app chỉ có quyền readWrite trên database notes |
| Mật khẩu | Nên sử dụng mật khẩu mạnh, ngẫu nhiên |
| Mã hóa | MongoDB Atlas sử dụng TLS |
| Bí mật | Lưu trong Codespaces Secrets, không ghi trực tiếp vào mã nguồn |
| Giải pháp tốt hơn | Sử dụng IP tĩnh và giới hạn IP Access List |
| Khi có ngân sách | Private Endpoint hoặc VPC Peering trên gói hỗ trợ |

Cấu hình 0.0.0.0/0 chỉ nên sử dụng tạm thời
trong môi trường thực hành.

## Câu hỏi phản biện

### Câu 1

JWT bị lộ có thể bị sử dụng cho đến khi hết hạn.
Có thể dùng Redis để lưu danh sách token bị thu hồi.
Chi phí là tài nguyên lưu trữ, vận hành Redis
và kiểm tra token trên mỗi request.

### Câu 2

Alpine có ít gói phần mềm nên giảm bề mặt tấn công.
Ít lỗ hổng được báo cáo không đồng nghĩa với an toàn
tuyệt đối. Cần đánh giá khả năng khai thác và cập nhật
bản vá thường xuyên.

### Câu 3

MongoDB Atlas và Supabase chịu trách nhiệm bảo mật
hạ tầng và nền tảng dịch vụ.

Nhóm phát triển chịu trách nhiệm quản lý bí mật,
cấu hình quyền truy cập, JWT, phân quyền dữ liệu,
cấu hình mạng và cập nhật thư viện ứng dụng.
