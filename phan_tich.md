| Tình huống | Cấp độ hiện tại | Cấp độ đúng | Lý do |
|------------|----------------|-------------|-------|
| Áp dụng thành công (code = "VIP") | INFO | **INFO** | Đây là hành vi bình thường của hệ thống, thành công theo đúng luồng xử lý. |
| Mã giảm giá đã hết hạn (code = "EXPIRED") | WARN | **WARN** | Lỗi do người dùng nhập sai/nhập mã không hợp lệ, không ảnh hưởng đến hệ thống, chỉ cần ghi nhận để phân tích hành vi người dùng. |
| Lỗi mất kết nối DB | ERROR | **ERROR** | Đây là lỗi hệ thống nghiêm trọng, cần cảnh báo ngay để DevOps/Dev xử lý khẩn cấp. |

