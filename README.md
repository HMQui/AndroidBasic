# Báo cáo Bài tập Lập trình Di động - Ứng dụng Đăng nhập (BasicApp)

## 1. Thông tin Sinh viên
- **Họ và tên - 1:** Huỳnh Minh Quí
- **MSSV - 1:** 23521298
- **Họ và tên - 2:** Huỳnh Hoàng Huy
- **MSSV - 2:** 23520606
- **Lớp:** Bảo mật web và ứng dụng
- **Môn học:** NT213.Q12.ANTT

## 2. Giới thiệu Ứng dụng
Đây là ứng dụng Android cơ bản thực hiện chức năng quản lý người dùng thông qua cơ sở dữ liệu nội bộ SQLite. Ứng dụng cho phép người dùng đăng ký tài khoản mới, đăng nhập vào hệ thống và đăng xuất.

## 3. Các tính năng chính (Features)
Ứng dụng bao gồm các chức năng sau theo yêu cầu của đồ án:

### a. Quản lý Tài khoản (SQLite)
- **Cơ sở dữ liệu:** Sử dụng `SQLiteOpenHelper` để lưu trữ thông tin User cục bộ trên thiết bị.
- **Đăng ký:** - Người dùng nhập Tên đăng nhập, Mật khẩu và Xác nhận mật khẩu.
    - Hệ thống kiểm tra: Không được để trống, mật khẩu xác nhận phải khớp.
    - Nếu hợp lệ, lưu vào bảng `users` trong SQLite.
- **Đăng nhập:** - Kiểm tra thông tin User/Pass với dữ liệu trong SQLite.
    - Chuyển hướng sang màn hình trang chủ (Home) nếu đúng.
- **Đăng xuất:** Xóa phiên làm việc và quay lại màn hình đăng nhập.

### b. Bảo mật & Tối ưu hóa (ProGuard)
- Đã cấu hình **ProGuard** (R8) trong file `build.gradle.kts` để:
    - **Minify:** Thu gọn code, giảm dung lượng APK.
    - **Obfuscate:** Làm rối code (đổi tên lớp/biến) để bảo vệ mã nguồn.
    - **Shrink Resources:** Loại bỏ các tài nguyên thừa không sử dụng.

## 4. Công nghệ sử dụng
- **Ngôn ngữ:** Java
- **IDE:** Android Studio (Ladybug/Koala...)
- **Cấu trúc:** Activity, Layout XML (Linear Layout).
- **Database:** SQLite.

## 5. Cấu trúc thư mục
- `LoginActivity`: Màn hình đăng nhập.
- `RegisterActivity`: Màn hình đăng ký (có xác nhận mật khẩu).
- `HomeActivity`: Màn hình chính sau khi đăng nhập.
- `DBHelper`: Class xử lý các truy vấn SQL (Create table, Insert, Select).