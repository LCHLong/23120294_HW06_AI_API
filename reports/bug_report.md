# Báo cáo Lỗi (Bug Report) — EShop SUT (`FR-01`, `FR-09`, `FR-12`)

- **Sinh viên:** Lê Chí Hoàng Long (`23120294`)
- **Hệ thống kiểm thử (SUT):** EShop (`eshop-sut` Backend API)
- **Công cụ thực thi:** Newman `6.2.3` (`newman-reporter-htmlextra@1.23.1`)
- **Bằng chứng thực thi thực tế:**
  - Bộ kiểm thử chính (`postman/HW06_23120294_EShop_API_Collection.json`): `180` requests (`165` AI + `15` mở rộng), `198` assertions (`103` passed, `95` failed), thời gian `4.71s` (`reports/newman_report.html`)
  - Bộ kiểm thử Data-Driven (`postman/HW06_23120294_DataDriven_Collection.json` + `postman/data/data_driven.json`): `3` iterations, `9` requests, `11` assertions (`10` passed, `1` failed) (`reports/newman_datadriven_report.html`)
- **Header bắt buộc trên mọi request:** `X-Student-Id: 23120294`

> **GitHub Issues Đã Tạo trên `https://github.com/KTPM2026/HW06/issues` (HW06 § 6.5 — 1 Issue / 1 Bug, đúng Template)**
>
> - [x] `BUG-01` → Issue #41: https://github.com/KTPM2026/HW06/issues/41 (`reports/screenshots/bugs/BUG-01.png`)
> - [x] `BUG-02` → Issue #42: https://github.com/KTPM2026/HW06/issues/42 (`reports/screenshots/bugs/BUG-02.png`)
> - [x] `BUG-03` → Issue #43: https://github.com/KTPM2026/HW06/issues/43 (`reports/screenshots/bugs/BUG-03.png`)
> - [x] `BUG-04` → Issue #44: https://github.com/KTPM2026/HW06/issues/44 (`reports/screenshots/bugs/BUG-04.png`)
> - [x] `BUG-05` → Issue #45: https://github.com/KTPM2026/HW06/issues/45 (`reports/screenshots/bugs/BUG-05.png`)
> - [x] `BUG-06` → Issue #46: https://github.com/KTPM2026/HW06/issues/46 (`reports/screenshots/bugs/BUG-06.png`)
> - [x] `BUG-07` → Issue #47: https://github.com/KTPM2026/HW06/issues/47 (`reports/screenshots/bugs/BUG-07.png`)
> - [x] `BUG-08` → Issue #48: https://github.com/KTPM2026/HW06/issues/48 (`reports/screenshots/bugs/BUG-08.png`)
> - [x] `BUG-09` → Issue #49: https://github.com/KTPM2026/HW06/issues/49 (`reports/screenshots/bugs/BUG-09.png`)
> - [x] `BUG-10` → Issue #50: https://github.com/KTPM2026/HW06/issues/50 (`reports/screenshots/bugs/BUG-10.png`)
> - [x] `BUG-11` → Issue #51: https://github.com/KTPM2026/HW06/issues/51 (`reports/screenshots/bugs/BUG-11.png`)
> - [x] `BUG-12` → Issue #52: https://github.com/KTPM2026/HW06/issues/52 (`reports/screenshots/bugs/BUG-12.png`)
> - [x] `BUG-13` → Issue #53: https://github.com/KTPM2026/HW06/issues/53 (`reports/screenshots/bugs/BUG-13.png`)
> - [x] `BUG-14` → Issue #54: https://github.com/KTPM2026/HW06/issues/54 (`reports/screenshots/bugs/BUG-14.png`)
> - [x] `BUG-15` → Issue #55: https://github.com/KTPM2026/HW06/issues/55 (`reports/screenshots/bugs/BUG-15.png`)
> - [x] `BUG-16` → Issue #56: https://github.com/KTPM2026/HW06/issues/56 (`reports/screenshots/bugs/BUG-16.png`)
> - [x] `BUG-17` → Issue #57: https://github.com/KTPM2026/HW06/issues/57 (`reports/screenshots/bugs/BUG-17.png`)
> - [x] `BUG-18` → Issue #58: https://github.com/KTPM2026/HW06/issues/58 (`reports/screenshots/bugs/BUG-18.png`)
> - [x] `BUG-19` → Issue #59: https://github.com/KTPM2026/HW06/issues/59 (`reports/screenshots/bugs/BUG-19.png`)
> - [x] Ảnh chụp trang Issues: `reports/screenshots/github_issues_page.png`

---

## Bảng Tổng hợp Các Lỗi Thật Đã Phát hiện

| Mã lỗi | Nhóm API | Mức độ | Endpoint | Tóm tắt lỗi | Test Case thất bại |
|---|---|---|---|---|---|
| `BUG-01` | `FR-01` | Cao | `POST /api/register` | Thiếu kiểm tra hợp lệ đầu vào cho `name`, `email`, `password`, `confirmPassword` và kiểu dữ liệu | `TC-FR01-03`..`16`, `22a`, `30`, `35`–`37` |
| `BUG-02` | `FR-01` | Cao | `POST /api/register` | Thiếu kiểm tra trùng email (cho phép đăng ký lại email đã tồn tại và biến thể chữ hoa/thường) | `TC-FR01-17`, `18`, `19` |
| `BUG-03` | `FR-01` | Nghiêm trọng (`SEC-01`) | `POST /api/register`, `POST /api/login` | Lưu và trả về mật khẩu dạng plaintext trong phản hồi `POST /api/login` (`user.password`) | `TC-FR01-20` |
| `BUG-04` | `FR-01` | Trung bình (`SEC-07`) | `POST /api/forgot-password` | Sinh mã OTP yếu chỉ có 4 chữ số (`resetToken` ví dụ `"4219"`) thay vì >= 6 chữ số | `TC-FR01-33c` |
| `BUG-05` | `FR-01` | Thấp | `POST /api/register` | Body JSON sai cú pháp trả về trang lỗi HTML của Express (`text/html`) thay vì JSON `400` | `TC-FR01-38` |
| `BUG-06` | `FR-09` | Nghiêm trọng | `POST /api/apply-coupon` | Sai công thức tính giảm giá theo phần trăm (`SAVE10` trên `500000` trả về `discount_amount: -4500000`) | `TC-FR09-01`, `23`, `34`, `35`, `DD-01` |
| `BUG-07` | `FR-09` | Trung bình | `POST /api/apply-coupon` | Lỗi biên `min_order_amount` (`>` thay vì `>=`: giá trị bằng đúng ngưỡng bị từ chối `400`) | `TC-FR09-02`, `05` |
| `BUG-08` | `FR-09` | Cao (`SEC-02`) | `POST /api/apply-coupon`, `POST /api/coupon-usage` | Thiếu xác thực JWT (request ẩn danh hoặc JWT giả mạo vẫn trả về `200 OK`) | `TC-FR09-26`, `27`, `33` |
| `BUG-09` | `FR-09` | Cao (`SEC-03`) | `GET /api/coupons` | Thiếu kiểm tra quyền Admin RBAC (token `role='user'` vẫn xem được `200 OK` thay vì `403`) | `TC-FR09-28` |
| `BUG-10` | `FR-09` | Cao (`C5`, `SEC-06`) | `POST /api/apply-coupon`, `POST /api/coupon-usage` | Không thực thi giới hạn `max_uses_per_user`; user đã dùng hết lượt vẫn áp dụng/ghi nhận được | `TC-FR09-21`, `22`, `25`, `31`, `32` |
| `BUG-11` | `FR-09` | Trung bình | `POST /api/apply-coupon` | Mã giảm giá cố định lớn hơn `total_amount` gây ra `final_amount` âm (`-30000`) | `TC-FR09-37` |
| `BUG-12` | `FR-09` | Trung bình | `POST /api/admin/coupons`, `DELETE /api/admin/coupons/:id`, `POST /api/coupon-usage` | Thiếu validation khi tạo coupon, lỗi `500` khi trùng `code`, trả `200` khi xóa `:id` không tồn tại, trả `200` khi ghi nhận usage cho `coupon_id` không tồn tại | `TC-FR09-10`..`17`, `38` |
| `BUG-13` | `FR-12` | Nghiêm trọng (`SEC-03`) | `/api/admin/*`, `POST/PUT /api/products`, `POST /api/categories` | Thiếu kiểm soát quyền Admin RBAC — tài khoản `role='user'` có thể xem/xóa user, import và sửa đổi sản phẩm/danh mục (`200` thay vì `403`) | `TC-FR12-11`..`13`, `27`–`29`, `32`, `35` |
| `BUG-14` | `FR-12` | Nghiêm trọng (`SEC-02`) | `POST /api/products` | Thiếu middleware xác thực — gọi `POST /api/products` không cần JWT vẫn thành công (`200` thay vì `401`) | `TC-FR12-25` |
| `BUG-15` | `FR-12` | Nghiêm trọng (`SEC-06`) | `PUT /api/users/me` | Lỗ hổng leo thang đặc quyền (Mass Assignment) — truyền `{"role":"admin"}` nâng quyền user lên `admin` | `TC-FR12-16` |
| `BUG-16` | `FR-12` | Cao (`FR-19`) | `DELETE /api/admin/users/:id` | Cho phép Admin tự xóa chính mình (`id=1` trả `200`), và xóa `:id` không tồn tại/SQLi (`99999`, `1 OR 1=1`) vẫn trả `200` thay vì `404`/`400` | `TC-FR12-14`, `18`, `31` |
| `BUG-17` | `FR-12` | Cao (`FR-11`) | `GET /api/orders/:id` | Lỗ hổng IDOR đơn hàng — User B đọc được chi tiết đơn hàng của User A (`200` thay vì `403`/`404`) | `TC-FR12-20` |
| `BUG-18` | `FR-12` | Cao (`FR-10`) | `PUT /api/orders/:id/cancel` | Cho phép User hủy đơn hàng đang ở trạng thái `shipping` (`200` thay vì `400`/`403`) | `TC-FR12-22` |
| `BUG-19` | `FR-12` | Thấp (`FR-04`) | `PUT /api/users/me` | Chấp nhận số điện thoại sai định dạng (`"12345"`) với mã `200 OK` | `TC-FR12-39` |

---

## Chi tiết Lỗi & Bản nháp GitHub Issues

### BUG-01 & BUG-02: Thiếu Validation đầu vào & Kiểm tra trùng Email trên `POST /api/register` (`FR-01`)
- **Mức độ:** Cao
- **Test Case liên quan:** `TC-FR01-03` .. `TC-FR01-19`, `TC-FR01-22a`, `TC-FR01-30`, `TC-FR01-35` .. `TC-FR01-37`
- **Các bước tái hiện:**
  1. Gửi `POST http://localhost:3000/api/register` với header `X-Student-Id: 23120294` và body `{}` hoặc `{"name":"","email":"invalidemail.com","password":"123","confirmPassword":"456"}`.
  2. Gửi `POST http://localhost:3000/api/register` với `email: "test@eshop.com"` (đã seed) hoặc `"TEST@ESHOP.COM"`.
- **Kết quả mong đợi:** HTTP `400 Bad Request` (hoặc `409 Conflict` cho trùng email) kèm JSON `{ "error": "..." }`.
- **Kết quả thực tế:** HTTP `200 OK` kèm `{"message": "User registered successfully", "id": ...}`.
- **Tiêu đề GitHub Issue nháp:** `[BUG][FR-01] POST /api/register lacks input validation and duplicate email check`

### BUG-03: Lộ Mật khẩu Plaintext trong `POST /api/login` (`FR-01`, `SEC-01`)
- **Mức độ:** Nghiêm trọng
- **Test Case liên quan:** `TC-FR01-20`
- **Các bước tái hiện:**
  1. Đăng ký tài khoản `long.loginflow@example.com` với mật khẩu `Password123!`.
  2. Gọi `POST http://localhost:3000/api/login` với thông tin hợp lệ.
- **Kết quả mong đợi:** `200 OK` trả về JWT `token` và object `user` không chứa trường `password`.
- **Kết quả thực tế:** `200 OK` trả về `user.password: "Password123!"` dưới dạng plaintext.
- **Tiêu đề GitHub Issue nháp:** `[SECURITY][FR-01][SEC-01] Plaintext password exposed in POST /api/login response`

### BUG-04: Mã OTP 4 chữ số yếu trên `POST /api/forgot-password` (`FR-01`, `SEC-07`)
- **Mức độ:** Trung bình
- **Test Case liên quan:** `TC-FR01-33c`
- **Các bước tái hiện:** Gọi `POST http://localhost:3000/api/forgot-password` với `{"email":"long.otp1@example.com"}`.
- **Kết quả mong đợi:** `resetToken` có >= 6 chữ số (`^\d{6,}$`).
- **Kết quả thực tế:** Trả về `resetToken` chỉ có 4 chữ số (ví dụ `"4219"`).
- **Tiêu đề GitHub Issue nháp:** `[SECURITY][FR-01][SEC-07] Weak 4-digit OTP generated by POST /api/forgot-password`

### BUG-06 & BUG-11: Sai Công thức Giảm giá Phần trăm & Âm Tiền Thanh toán (`FR-09`)
- **Mức độ:** Nghiêm trọng
- **Test Case liên quan:** `TC-FR09-01`, `TC-FR09-23`, `TC-FR09-34`, `TC-FR09-35`, `TC-FR09-37`, `DD-01`
- **Các bước tái hiện:**
  1. Gọi `POST http://localhost:3000/api/apply-coupon` với `{"code":"SAVE10","total_amount":500000}`.
  2. Gọi `POST http://localhost:3000/api/apply-coupon` với mã giảm cố định `50000` trên `total_amount: 20000`.
- **Kết quả mong đợi:** (1) `discount_amount: 50000`, `final_amount: 450000`; (2) `final_amount` được chặn dưới `>= 0`.
- **Kết quả thực tế:** (1) `discount_amount: -4500000`; (2) `final_amount: -30000`.
- **Tiêu đề GitHub Issue nháp:** `[BUG][FR-09] POST /api/apply-coupon computes negative percent discount (-4500000) and negative final_amount (-30000)`

### BUG-07, BUG-08, BUG-09, BUG-10, BUG-12: Lỗi Biên, Xác thực, Phân quyền & Giới hạn Lượt dùng Coupon (`FR-09`)
- **Mức độ:** Cao
- **Test Case liên quan:** `TC-FR09-02`, `05`, `10`–`17`, `21`, `22`, `25`, `26`–`28`, `31`–`33`, `38`
- **Lỗi ghi nhận:**
  - `total_amount === min_order_amount` (`300000` với `SAVE10`, `500000` với `BIGBUY`) bị trả `400` (so sánh `>` thay vì `>=`).
  - `POST /api/apply-coupon` và `POST /api/coupon-usage` cho phép request không có JWT hoặc JWT giả (`200 OK`).
  - `GET /api/coupons` cho phép tài khoản `role='user'` truy cập (`200 OK` thay vì `403`).
  - `max_uses_per_user` không được kiểm tra; user hết lượt vẫn áp dụng và ghi nhận thêm lượt (`200 OK`).
  - `POST /api/admin/coupons` crash `500` khi trùng mã `SAVE10`, đồng thời nhận `type: "cashback"`, `discount_value: 0`, `min_order_amount: -1`, `max_uses_per_user: 0`.
- **Tiêu đề GitHub Issue nháp:** `[BUG][FR-09] Coupon endpoints bypass JWT auth, Admin RBAC, min_order_amount boundary, and max_uses_per_user`

### BUG-13, BUG-14, BUG-15: Lỗ hổng Kiểm soát Truy cập & Leo thang Đặc quyền (`FR-12`)
- **Mức độ:** Nghiêm trọng
- **Test Case liên quan:** `TC-FR12-11`–`13`, `16`, `25`, `27`–`29`, `32`, `35`
- **Lỗi ghi nhận:**
  - JWT `role='user'` gọi được `GET /api/admin/users`, `DELETE /api/admin/users/2`, `POST /api/admin/import-products`, `POST/PUT /api/products`, `POST /api/categories` (`200 OK` thay vì `403`).
  - `POST /api/products` không cần JWT vẫn tạo được sản phẩm (`200 OK` thay vì `401`).
  - `PUT /api/users/me` với `{"role":"admin"}` nâng quyền user lên `admin` trong cơ sở dữ liệu.
- **Tiêu đề GitHub Issue nháp:** `[SECURITY][FR-12] Missing RBAC on /api/admin/* & catalog mutations, unauthenticated POST /api/products, and role mass-assignment`

### BUG-16, BUG-17, BUG-18, BUG-19: Tự xóa Admin, Order IDOR, Hủy đơn đang giao & Validation SĐT (`FR-12`)
- **Mức độ:** Cao
- **Test Case liên quan:** `TC-FR12-14`, `18`, `20`, `22`, `31`, `39`
- **Lỗi ghi nhận:**
  - Admin tự xóa được tài khoản của mình (`DELETE /api/admin/users/1` trả `200 OK`), và `DELETE /api/admin/users/99999` / `1 OR 1=1` trả `200 OK` thay vì `404`/`400`.
  - `GET /api/orders/:id` cho phép User B xem đơn hàng của User A (`200 OK` — IDOR).
  - `PUT /api/orders/:id/cancel` cho phép hủy đơn hàng đã ở trạng thái `shipping` (`200 OK`).
  - `PUT /api/users/me` chấp nhận SĐT `"12345"` (`200 OK`).
- **Tiêu đề GitHub Issue nháp:** `[BUG][FR-12] Admin self-deletion, Order IDOR, shipping-order cancelation, and missing phone validation`
