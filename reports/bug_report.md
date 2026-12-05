# Báo cáo Lỗi (Bug Report) - EShop SUT

**Sinh viên:** Lê Chí Hoàng Long (23120294)

**Phạm vi kiểm thử:** FR-01, FR-09, FR-12

**Công cụ thực thi:** Newman 6.2.3 (newman-reporter-htmlextra@1.23.1)

**Header bắt buộc:** X-Student-Id: 23120294

**GitHub Issues:** [https://github.com/KTPM2026/HW06/issues](https://github.com/KTPM2026/HW06/issues)

## 1. Tổng quan Thực thi & Bằng chứng GitHub Issues
Tổng cộng 19 lỗi/lỗ hổng bảo mật thật (BUG-01 → BUG-19) được phát hiện khi thực thi trên server eshop-sut local (http://localhost:3000) với header X-Student-Id: 23120294:

- **Bộ kiểm thử chính (HW06_23120294_EShop_API_Collection.json):** 180 requests (165 AI + 15 mở rộng), 198 assertions (103 passed, 95 failed), thời gian 4.71 s (reports/newman_report.html).

- **Bộ kiểm thử Data-Driven (HW06_23120294_DataDriven_Collection.json):** 3 iterations, 9 requests, 11 assertions (10 passed, 1 failed do BUG-06) (reports/newman_datadriven_report.html).

- **Báo cáo trên GitHub Issues:** Mỗi lỗi được tạo thành 1 Issue riêng lẻ theo đúng template kèm ảnh bằng chứng Newman (reports/screenshots/bugs/BUG-01.png → BUG-19.png) tại [KTPM2026/HW06/issues](https://github.com/KTPM2026/HW06/issues) (#41–#59).

![Ảnh chụp trang GitHub Issues (KTPM2026/HW06/issues)](screenshots/github_issues_page.png)

*Hình 1: Ảnh chụp trang GitHub Issues (KTPM2026/HW06/issues) ghi nhận các Bug Issues của sinh viên 23120294.*

## 2. Bảng Tổng hợp 19 Lỗi Thật Đã Phát hiện
| Mã lỗi | API | Mức độ | Endpoint | Tóm tắt lỗi & Test Case thất bại | Issue |
| :---: | :---: | :---- | :---- | :---- | :---: |
| BUG-01 | FR-01 | Cao | POST /api/register | Thiếu kiểm tra hợp lệ đầu vào cho name, email, password, confirmPassword và kiểu dữ liệu (TC-FR01-03 → 16, 22a, 30, 35–37). | [#41](https://github.com/KTPM2026/HW06/issues/41) |
| BUG-02 | FR-01 | Cao | POST /api/register | Thiếu kiểm tra trùng email, cho phép đăng ký lại email đã tồn tại và biến thể hoa/thường (TC-FR01-17 → 19). | [#42](https://github.com/KTPM2026/HW06/issues/42) |
| BUG-03 | FR-01 | Nghiêm trọng (SEC-01) | POST /api/register, POST /api/login | Lưu và trả về mật khẩu dạng plaintext trong phản hồi POST /api/login (user.password) (TC-FR01-20). | [#43](https://github.com/KTPM2026/HW06/issues/43) |
| BUG-04 | FR-01 | Trung bình (SEC-07) | POST /api/forgot-password | Sinh mã OTP yếu chỉ có 4 chữ số (ví dụ "4219") thay vì ≥ 6 chữ số (TC-FR01-33c). | [#44](https://github.com/KTPM2026/HW06/issues/44) |
| BUG-05 | FR-01 | Thấp | POST /api/register | Body JSON sai cú pháp trả về trang lỗi HTML của Express (text/html) thay vì JSON 400 (TC-FR01-38). | [#45](https://github.com/KTPM2026/HW06/issues/45) |
| BUG-06 | FR-09 | Nghiêm trọng | POST /api/apply-coupon | Sai công thức tính giảm giá theo phần trăm (SAVE10 trên 500000 trả discount_amount: -4500000) (TC-FR09-01, 23, 34, 35, DD-01). | [#46](https://github.com/KTPM2026/HW06/issues/46) |
| BUG-07 | FR-09 | Trung bình | POST /api/apply-coupon | Lỗi biên min_order_amount (> thay vì >=: giá trị bằng đúng ngưỡng bị từ chối 400) (TC-FR09-02, 05). | [#47](https://github.com/KTPM2026/HW06/issues/47) |
| BUG-08 | FR-09 | Cao (SEC-02) | POST /api/apply-coupon, /api/coupon-usage | Thiếu xác thực JWT - request ẩn danh hoặc JWT giả mạo vẫn trả về 200 OK (TC-FR09-26, 27, 33). | [#48](https://github.com/KTPM2026/HW06/issues/48) |
| BUG-09 | FR-09 | Cao (SEC-03) | GET /api/coupons | Thiếu kiểm tra quyền Admin RBAC - token role='user' vẫn xem được 200 OK thay vì 403 (TC-FR09-28). | [#49](https://github.com/KTPM2026/HW06/issues/49) |
| BUG-10 | FR-09 | Cao (C5, SEC-06) | POST /api/apply-coupon, /api/coupon-usage | Không thực thi giới hạn max_uses_per_user; user đã dùng hết lượt vẫn áp dụng/ghi nhận được (TC-FR09-21, 22, 25, 31, 32). | [#50](https://github.com/KTPM2026/HW06/issues/50) |
| BUG-11 | FR-09 | Trung bình | POST /api/apply-coupon | Mã giảm giá cố định lớn hơn total_amount gây ra final_amount âm (-30000) (TC-FR09-37). | [#51](https://github.com/KTPM2026/HW06/issues/51) |
| BUG-12 | FR-09 | Trung bình | POST/DELETE /api/admin/coupons | Thiếu validation tạo coupon, crash 500 khi trùng code, trả 200 khi xóa :id hoặc ghi usage không tồn tại (TC-FR09-10 → 17, 38). | [#52](https://github.com/KTPM2026/HW06/issues/52) |
| BUG-13 | FR-12 | Nghiêm trọng (SEC-03) | /api/admin/*, /api/products, /api/categories | Thiếu kiểm soát quyền Admin RBAC - role='user' có thể xem/xóa user, import và sửa đổi sản phẩm/danh mục (TC-FR12-11 → 13, 27–29, 32, 35). | [#53](https://github.com/KTPM2026/HW06/issues/53) |
| BUG-14 | FR-12 | Nghiêm trọng (SEC-02) | POST /api/products | Thiếu middleware xác thực - gọi POST /api/products không cần JWT vẫn thành công 200 thay vì 401 (TC-FR12-25). | [#54](https://github.com/KTPM2026/HW06/issues/54) |
| BUG-15 | FR-12 | Nghiêm trọng (SEC-06) | PUT /api/users/me | Lỗ hổng leo thang đặc quyền (Mass Assignment) - truyền {"role":"admin"} nâng quyền user lên admin (TC-FR12-16). | [#55](https://github.com/KTPM2026/HW06/issues/55) |
| BUG-16 | FR-12 | Cao (FR-19) | DELETE /api/admin/users/:id | Cho phép Admin tự xóa chính mình (id=1 trả 200) và xóa :id không tồn tại/SQLi (99999, 1 OR 1=1) vẫn trả 200 (TC-FR12-14, 18, 31). | [#56](https://github.com/KTPM2026/HW06/issues/56) |
| BUG-17 | FR-12 | Cao (FR-11) | GET /api/orders/:id | Lỗ hổng IDOR đơn hàng - User B đọc được chi tiết đơn hàng của User A (200 thay vì 403/404) (TC-FR12-20). | [#57](https://github.com/KTPM2026/HW06/issues/57) |
| BUG-18 | FR-12 | Cao (FR-10) | PUT /api/orders/:id/cancel | Cho phép User hủy đơn hàng đang ở trạng thái shipping (200 thay vì 400/403) (TC-FR12-22). | [#58](https://github.com/KTPM2026/HW06/issues/58) |
| BUG-19 | FR-12 | Thấp (FR-04) | PUT /api/users/me | Chấp nhận số điện thoại sai định dạng ("12345") với mã 200 OK (TC-FR12-39). | [#59](https://github.com/KTPM2026/HW06/issues/59) |

## 3. Chi tiết Tái hiện Các Nhóm Lỗi
### 3.1 Nhóm FR-01: Đăng ký Tài khoản (BUG-01 – BUG-05)
- **BUG-01 & BUG-02 (Issues [#41](https://github.com/KTPM2026/HW06/issues/41), [#42](https://github.com/KTPM2026/HW06/issues/42)) - Thiếu Validation & Kiểm tra trùng Email (POST /api/register):**

  - **Bước tái hiện:** Gửi POST http://localhost:3000/api/register kèm X-Student-Id: 23120294 với body rỗng {}, dữ liệu sai định dạng ({"name":"","email":"invalidemail.com","password":"123","confirmPassword":"456"}), hoặc email đã tồn tại ("test@eshop.com", "TEST@ESHOP.COM").

  - **Kết quả mong đợi:** HTTP 400 Bad Request (hoặc 409 Conflict khi trùng email) kèm thông báo lỗi JSON.

  - **Kết quả thực tế:** HTTP 200 OK kèm {"message": "User registered successfully", "id": ...}.

- **BUG-03 (Issue [#43](https://github.com/KTPM2026/HW06/issues/43)) - Lộ Mật khẩu Plaintext (SEC-01):**

  - **Bước tái hiện:** Đăng ký tài khoản với mật khẩu Password123!, sau đó gọi POST /api/login.

  - **Kết quả mong đợi:** 200 OK trả về JWT và đối tượng user không chứa trường password.

  - **Kết quả thực tế:** Trả về user.password: "Password123!" dạng văn bản thuần (plaintext).

- **BUG-04 (Issue [#44](https://github.com/KTPM2026/HW06/issues/44)) - Mã OTP 4 chữ số yếu (SEC-07):**

  - **Bước tái hiện:** Gọi POST /api/forgot-password với email hợp lệ.

  - **Kết quả mong đợi:** Mã resetToken có độ dài ≥ 6 chữ số.

  - **Kết quả thực tế:** Trả về resetToken chỉ có 4 chữ số (ví dụ "4219").

- **BUG-05 (Issue [#45](https://github.com/KTPM2026/HW06/issues/45)) - Lỗi HTML khi JSON sai cú pháp:**

  - **Bước tái hiện:** Gửi body JSON lỗi cú pháp tới POST /api/register.

  - **Kết quả mong đợi:** Phản hồi JSON mã 400 Bad Request.

  - **Kết quả thực tế:** Trả về trang lỗi HTML mặc định của Express (text/html).

### 3.2 Nhóm FR-09: Mã Giảm giá (BUG-06 – BUG-12)
- **BUG-06 & BUG-11 (Issues [#46](https://github.com/KTPM2026/HW06/issues/46), [#51](https://github.com/KTPM2026/HW06/issues/51)) - Sai Công thức Phần trăm & Âm Tiền Thanh toán:**

  - Gọi POST /api/apply-coupon với {"code":"SAVE10","total_amount":500000}: thực tế trả về discount_amount: -4500000 (mong đợi 50000, final_amount: 450000).

  - Áp mã giảm cố định 50000 lên total_amount: 20000: thực tế trả về final_amount: -30000 thay vì chặn dưới ≥ 0.

- **BUG-07, BUG-08, BUG-09, BUG-10, BUG-12 (Issues [#47](https://github.com/KTPM2026/HW06/issues/47)–[#50](https://github.com/KTPM2026/HW06/issues/50), [#52](https://github.com/KTPM2026/HW06/issues/52)) - Lỗi Biên, Xác thực, Phân quyền & Giới hạn Lượt dùng:**

  - **BUG-07:** Khi total_amount === min_order_amount (300000 với SAVE10, 500000 với BIGBUY), hệ thống trả 400 do so sánh > thay vì >=.

  - **BUG-08:** POST /api/apply-coupon và POST /api/coupon-usage chấp nhận request không có JWT hoặc JWT giả (200 OK).

  - **BUG-09:** GET /api/coupons cho phép tài khoản role='user' truy cập (200 OK thay vì 403).

  - **BUG-10:** Hệ thống không kiểm soát giới hạn max_uses_per_user; user đã dùng hết lượt vẫn áp dụng và ghi nhận thêm lượt (200 OK).

  - **BUG-12:** POST /api/admin/coupons lỗi 500 khi trùng mã SAVE10, đồng thời chấp nhận dữ liệu đầu vào không hợp lệ (type: "cashback", discount_value: 0, min_order_amount: -1).

### 3.3 Nhóm FR-12: Kiểm soát Truy cập (BUG-13 – BUG-19)
- **BUG-13, BUG-14, BUG-15 (Issues [#53](https://github.com/KTPM2026/HW06/issues/53)–[#55](https://github.com/KTPM2026/HW06/issues/55)) - Thiếu RBAC, Thiếu Auth & Leo thang Đặc quyền:**

  - **BUG-13:** JWT role='user' gọi được GET /api/admin/users, DELETE /api/admin/users/2, POST /api/admin/import-products, POST/PUT /api/products và POST /api/categories (200 OK thay vì 403).

  - **BUG-14:** POST /api/products không cần JWT vẫn tạo được sản phẩm mới (200 OK thay vì 401).

  - **BUG-15:** PUT /api/users/me với payload {"role":"admin"} cho phép nâng quyền user thường lên admin trong cơ sở dữ liệu.

- **BUG-16, BUG-17, BUG-18, BUG-19 (Issues [#56](https://github.com/KTPM2026/HW06/issues/56)–[#59](https://github.com/KTPM2026/HW06/issues/59)) - Tự xóa Admin, Order IDOR, Hủy đơn đang giao & Validation SĐT:**

  - **BUG-16:** Admin tự xóa được tài khoản của chính mình (DELETE /api/admin/users/1 → 200 OK), và xóa :id không tồn tại hoặc chứa chuỗi SQLi (99999, 1 OR 1=1) vẫn trả 200 OK.

  - **BUG-17:** GET /api/orders/:id cho phép User B đọc chi tiết đơn hàng của User A (200 OK - lỗ hổng IDOR).

  - **BUG-18:** PUT /api/orders/:id/cancel cho phép User hủy đơn hàng đang ở trạng thái shipping (200 OK thay vì 400/403).

  - **BUG-19:** PUT /api/users/me chấp nhận số điện thoại sai định dạng "12345" (200 OK).
