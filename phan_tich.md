# Phân tích lỗi JwtAuthenticationFilter

## Vấn đề chính
Sau khi triển khai JwtAuthenticationFilter, người dùng vẫn không thể truy cập API được bảo vệ dù đã gửi JWT hợp lệ. Hệ thống trả về 403 Forbidden.

## Nguyên nhân lỗi

### Lỗi 1: Truyền null vào phương thức validateToken
if (StringUtils.hasText(jwt) && tokenProvider.validateToken(jwt, null)) // Lỗi

Phương thức validateToken của JwtTokenProvider cần 2 tham số: String token và UserDetails userDetails để so sánh username. Khi truyền null, validateToken sẽ trả về false hoặc ném NullPointerException, khiến điều kiện luôn false và code bên trong không bao giờ được thực thi.

### Lỗi 2: Thiếu lệnh tạo và set Authentication
Dù có vào được bên trong, code vẫn thiếu:
- Tạo UsernamePasswordAuthenticationToken từ UserDetails
- Gọi SecurityContextHolder.getContext().setAuthentication()

### Lỗi 3: Xử lý ngoại lệ không đúng
Khi JWT không hợp lệ, catch block vẫn cho request đi tiếp thay vì trả về 401 Unauthorized.

## Quy trình ĐÚNG
1. Lấy JWT từ Header Authorization
2. Lấy username từ JWT
3. Load UserDetails từ database bằng username
4. Validate JWT với UserDetails vừa tải
5. Tạo Authentication object
6. Set vào SecurityContextHolder
7. Cho phép request tiếp tục

## Quy trình SAI (trong code)
1. Lấy JWT từ Header
2. Gọi validateToken(jwt, null) → FAIL
3. Bỏ qua code bên trong
4. Request vẫn tiếp tục (không có Authentication)
5. → 403 Forbidden

## Kết luận
Ba lỗi chính cần sửa:
1. Không truyền null vào validateToken - phải load UserDetails trước khi validate
2. Thêm lệnh tạo và set Authentication vào SecurityContextHolder
3. Sửa xử lý ngoại lệ - trả về 401 thay vì cho request đi tiếp