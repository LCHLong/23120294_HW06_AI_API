# Báo cáo Chính HW06 – Kiểm thử API (EShop SUT)

- **Sinh viên:** Lê Chí Hoàng Long
- **MSSV:** `23120294`
- **Môn học:** Kiểm thử Phần mềm — HW06 (`HW06-AI`)
- **Hệ thống kiểm thử (SUT):** EShop (`https://github.com/ttbhanh/eshop-sut`)
- **Link GitHub Repository công khai:** `[HUMAN CHECK REQUIRED: Điền URL GitHub repository public cá nhân của bạn sau khi push]`

---

## 1. Các API Được Chọn (Pools A, B, C)

| Pool | Mã chức năng | Tên API / Chức năng | Các Endpoint chính được kiểm thử |
|---|---|---|---|
| **Pool A** | `FR-01` | Đăng ký tài khoản (Account Registration) | `POST /api/register` (+ `POST /api/login`, `GET /api/users/me`, `POST /api/forgot-password`, `POST /api/reset-password`) |
| **Pool B** | `FR-09` | Mã giảm giá (Discount Coupons) | `POST /api/apply-coupon`, `POST /api/coupon-usage`, `GET /api/coupons`, `POST /api/admin/coupons`, `DELETE /api/admin/coupons/:id` |
| **Pool C** | `FR-12` | Kiểm soát truy cập (Access Control) | `/api/admin/*`, `POST/PUT/DELETE /api/products`, `POST/PUT/DELETE /api/categories`, `GET/PUT /api/users/me`, `GET /api/orders/:id`, `PUT /api/orders/:id/cancel` |

---

## 2. Tóm tắt Quá trình Sinh Test Case Từng bước bằng AI

AI được điều phối tuần tự qua **4 bước riêng biệt** (không dùng một prompt chung duy nhất) dựa trên `eshop-sut/api_specification.md` và `eshop-sut/README.md`:

| Nhóm API | Bước 1: Phân vùng miền giá trị | Bước 2: Chuyển đổi trạng thái | Bước 3: Bảo mật (`SEC-01`–`07`) | Bước 4: Kiểm tra Schema | Tổng TC AI | TC mở rộng của Sinh viên (`[HUMAN CHECK REQUIRED]`) |
|---|---|---|---|---|---|---|
| `FR-01` | 16 | 8 | 9 | 7 | **40** | `5` mẫu trống (`TC-FR01-EXT-01`..`05`) |
| `FR-09` | 15 | 10 | 8 | 7 | **40** | `5` mẫu trống (`TC-FR09-EXT-01`..`05`) |
| `FR-12` | 15 | 8 | 10 | 7 | **40** | `5` mẫu trống (`TC-FR12-EXT-01`..`05`) |
| **Tổng cộng** | **46** | **26** | **27** | **21** | **120** | **15 mẫu trống** |

- **Tài liệu Markdown:** `test-cases/FR-01_test_cases.md`, `test-cases/FR-09_test_cases.md`, `test-cases/FR-12_test_cases.md`, `test-cases/test_cases_summary.md`
- **File Excel:** `test-cases/HW06_23120294_TestCases.xlsx`

---

## 3. Các Tính năng Postman Đã Sử dụng & Kết quả Thực thi Newman

### 3.1 Các tính năng Postman đã áp dụng
1. **Collections & Thư mục lồng nhau (Nested Folders):** `HW06_23120294_EShop_API_Collection.json` được tổ chức thành `00_Setup_Auth`, `01_FR01_Account_Registration`, `02_FR09_Discount_Coupons`, và `03_FR12_Access_Control`.
2. **Environments & Biến (Variables):** `HW06_23120294_Local.postman_environment.json` (`baseUrl`, `studentId`, `adminEmail`, `adminPassword`, `userEmail`, `userPassword`, `adminToken`, `userToken`, `runId`, và các biến chuỗi luồng).
3. **Collection-Level Pre-request Script (`X-Student-Id`):** Tự động chèn `X-Student-Id: 23120294` qua `pm.request.headers.upsert(...)` vào mọi request và ghi log ra Postman Console.
4. **Request-Level Pre-request Scripts (`CryptoJS`):** Tự động tạo JWT `alg: "none"` và JWT giả mạo payload cho `TC-FR12-09` và `TC-FR12-10`.
5. **Test Scripts (`pm.test`, `pm.expect`):** Kiểm tra HTTP status code, JSON schema, độ chính xác toán học và không rò rỉ thông tin nhạy cảm.
6. **Data-Driven Runner (`-d`):** `HW06_23120294_DataDriven_Collection.json` chạy cùng `postman/data/data_driven.json` (`pm.iterationData.get(...)`) qua 3 kịch bản coupon.
7. **Newman CLI & Xuất Báo cáo HTML:** Chạy bằng `newman run` với các reporter `cli`, `htmlextra`, `json` (`reports/newman_report.html`, `reports/newman_datadriven_report.html`).

### 3.2 Kết quả Thực thi Newman Thực tế
- **Bộ kiểm thử chính (`HW06_23120294_EShop_API_Collection.json`):**
  - Số request đã chạy: `165` | Pre-request scripts: `167` | Test scripts: `165`
  - Assertions: `183` tổng (**98 đạt**, **85 thất bại** do các lỗi thật trong SUT)
  - Thời gian phản hồi trung bình: `6 ms` | Tổng thời gian chạy: `5.5 s`
- **Bộ kiểm thử Data-Driven (`HW06_23120294_DataDriven_Collection.json`):**
  - Số vòng lặp (Iterations): `3` | Requests: `9` | Assertions: `11` (**10 đạt**, **1 thất bại** do `BUG-06`)

> **[HUMAN CHECK REQUIRED] — Ảnh chụp Postman Console (HW06 § 11)**
> - [ ] Chạy collection trên Postman Desktop/Web và đính kèm ảnh chụp màn hình thật hiển thị `X-Student-Id: 23120294` trong Postman Console.

---

## 4. Tổng hợp Lỗi Thật Đã Phát hiện

Tổng cộng **19 lỗi/lỗ hổng bảo mật thật** (`BUG-01` .. `BUG-19`) đã được phát hiện và ghi nhận chi tiết tại `reports/bug_report.md`, nổi bật gồm:
- **Nghiêm trọng (Critical):** Trả về mật khẩu plaintext khi đăng nhập (`BUG-03`), tính giảm giá phần trăm bị âm `-4500000` (`BUG-06`), thiếu kiểm tra quyền Admin RBAC trên `/api/admin/*` và API sản phẩm/danh mục (`BUG-13`), cho phép `POST /api/products` không cần JWT (`BUG-14`), và leo thang đặc quyền `role: "admin"` qua `PUT /api/users/me` (`BUG-15`).
- **Cao (High):** Thiếu validation đăng ký & kiểm tra trùng email (`BUG-01`, `BUG-02`), thiếu xác thực JWT & giới hạn `max_uses_per_user` trên coupon (`BUG-08`, `BUG-09`, `BUG-10`), Admin tự xóa chính mình (`BUG-16`), Order IDOR (`BUG-17`), và hủy đơn hàng đang ở trạng thái `shipping` (`BUG-18`).
- **Trung bình/Thấp:** OTP yếu 4 chữ số (`BUG-04`), lỗi HTML khi JSON sai cú pháp (`BUG-05`), lỗi biên `min_order_amount` (`BUG-07`), `final_amount` bị âm (`BUG-11`), thiếu validation tạo/xóa coupon (`BUG-12`), và thiếu validation SĐT (`BUG-19`).

---

## 5. Thiết kế Bộ sinh Test AI, AI Audit & CI/CD

- **Agent Skill / Thiết kế Bộ sinh Test:** Mã giả và ghi chú kiến trúc tại `agent-skill/ai_test_generator_design.md`. *(Sơ đồ PNG tự vẽ `agent-skill/ai_test_generator_diagram.png` đánh dấu `[HUMAN CHECK REQUIRED]`.)*
- **AI Audit & Critique:** Nhật ký prompt/output đầy đủ theo thời gian thực tại `reports/ai_audit_report.md` (và `.pdf`). *(Đoạn AI Critique 200–300 từ đánh dấu `[HUMAN CHECK REQUIRED]`.)*
- **Tích hợp CI/CD:** Cấu hình GitHub Actions `.github/workflows/api-tests.yml` và bản nháp báo cáo `reports/cicd_report.md`. *(Push lên GitHub public cá nhân và chạy 2 lượt mẫu đánh dấu `[HUMAN CHECK REQUIRED]`.)*
- **Git Commit Log:** Đã xuất ra file văn bản tại `reports/git_commit_log.txt`.

---

## 6. `[HUMAN CHECK REQUIRED]` Danh sách Kiểm tra Trước khi Nộp bài

- [ ] Hoàn tất `Human_Audit_Status` (`VALID`/`INVALID`/`INCOMPLETE`), `Human_Audit_Reasoning`, và `Human_Corrected_Spec` cho toàn bộ 120 TCs trong `test-cases/FR-*_test_cases.md` và `HW06_23120294_TestCases.xlsx`.
- [ ] Tự viết thêm ít nhất 5 test case mở rộng cho mỗi API (`15` TCs tổng) kèm giải thích `Why_AI_Missed`.
- [ ] Tự vẽ sơ đồ kiến trúc `agent-skill/ai_test_generator_diagram.png` (không dùng ảnh AI tạo).
- [ ] Viết đoạn AI Critique (200–300 từ) trong `reports/ai_audit_report.md` và xuất lại file PDF.
- [ ] Push lên GitHub repo public cá nhân, tạo GitHub Issues kèm ảnh chụp màn hình, và chạy 2 lượt GitHub Actions (1 pass toàn bộ, 1 có 1 test fail) rồi cập nhật `reports/cicd_report.md`.
- [ ] Chụp ảnh Postman Console hiển thị `X-Student-Id: 23120294`.
- [ ] Điền điểm tự đánh giá vào `README.md` và đóng gói `23120294_HW06_AI_API_<SelfAssessedGrade>.zip` nộp Moodle.
