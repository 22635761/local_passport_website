# Local Passport Website

Ứng dụng web xác thực bằng **Passport.js (Local Strategy)** với Node.js, Express, MongoDB và EJS.

---

## 🚀 Cách chạy

1. Cài dependencies:
   ```bash
   npm install


Khởi động server:
node app.js

Test
1. Đăng ký

GET /register → Hiển thị form đăng ký.
![alt text](public/img/re_gd.png)


POST /register
Body:

{
  "username": "admin",
  "password": "12345"
}

![alt text](public/img/re_pm.png)

Sau khi thành công → redirect sang /login.
![alt text](public/img/lo_gd.png)

![alt text](public/img/lo_pm.png)


2. Đăng nhập

GET /login → Hiển thị form login.
![alt text](public/img/lo_gd.png)

POST /login → Passport local auth.

Thành công → redirect /profile.
![alt text](public/img/profile.png)

Thất bại → redirect /login.
![alt text](public/img/lo_gd.png)
3. Profile (yêu cầu đăng nhập)

GET /profile
Nếu session hợp lệ → render profile.ejs với thông tin user.
Nếu chưa login → redirect /login.

4. Đăng xuất

GET /logout
→ Xóa session, redirect /login.

![alt text](public/img/lo_gd.png)