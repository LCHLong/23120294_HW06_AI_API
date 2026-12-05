# Tổng hợp Bộ Test Case API HW06 — EShop SUT (`FR-01`, `FR-09`, `FR-12`)

- **Sinh viên:** Lê Chí Hoàng Long (`23120294`)
- **Hệ thống kiểm thử (SUT):** EShop (`eshop-sut`, Base URL: `http://localhost:3000`)
- **Tài liệu đặc tả gốc:** `eshop-sut/api_specification.md` & `eshop-sut/README.md`
- **Header bắt buộc toàn cục:** `X-Student-Id: 23120294` được gắn vào mọi request
- **Tổng số Test Case AI đã sinh:** **120** (`40` TCs/API; đạt yêu cầu `>= 35` TCs/API)
- **Test Case mở rộng do Sinh viên bổ sung:** **15** (`5` TCs mở rộng cho mỗi API: `TC-FR01-EXT-01..05`, `TC-FR09-EXT-01..05`, `TC-FR12-EXT-01..05`)

---

## 1. Thống kê Số lượng Test Case AI theo Từng bước

| Nhóm API | Mô tả API | Bước 1: Phân vùng miền giá trị | Bước 2: Chuyển đổi trạng thái | Bước 3: Bảo mật (`SEC-01..07`) | Bước 4: Kiểm tra Schema | Tổng TC AI | Yêu cầu (`>= 35`) | File nguồn |
|---|---|---|---|---|---|---|---|---|
| `FR-01` | Đăng ký tài khoản | **16** (`TC-FR01-01`..`16`) | **8** (`TC-FR01-17`..`24`) | **9** (`TC-FR01-25`..`33`) | **7** (`TC-FR01-34`..`40`) | **40** | ĐẠT (`40 >= 35`) | `test-cases/FR-01_test_cases.md` |
| `FR-09` | Mã giảm giá | **15** (`TC-FR09-01`..`15`) | **10** (`TC-FR09-16`..`25`) | **8** (`TC-FR09-26`..`33`) | **7** (`TC-FR09-34`..`40`) | **40** | ĐẠT (`40 >= 35`) | `test-cases/FR-09_test_cases.md` |
| `FR-12` | Kiểm soát truy cập | **15** (`TC-FR12-01`..`15`) | **8** (`TC-FR12-16`..`23`) | **10** (`TC-FR12-24`..`33`) | **7** (`TC-FR12-34`..`40`) | **40** | ĐẠT (`40 >= 35`) | `test-cases/FR-12_test_cases.md` |
| **Tổng** | **Tất cả API (Pools A, B, C)** | **46** | **26** | **27** | **21** | **120** | **ĐẠT (`120 >= 105`)** | `test-cases/HW06_23120294_TestCases.xlsx` |

---

## 2. Ma trận Phủ Bảo mật (`SEC-01`–`SEC-07`)

| Mã SEC | Yêu cầu Bảo mật (`eshop-sut/README.md`) | `FR-01` | `FR-09` | `FR-12` | Tổng lượt gắn thẻ |
|---|---|---|---|---|---|
| `SEC-01` | Băm mật khẩu & không lộ plaintext/secret | **1**: `TC-FR01-25` | **1**: `TC-FR09-33`* | **3**: `TC-FR12-24`, `TC-FR12-36`, `TC-FR12-37` | **5** |
| `SEC-02` | Bắt buộc xác thực & kiểm tra JWT | **1**: `TC-FR01-26` | **2**: `TC-FR09-26`, `TC-FR09-27` | **10**: `TC-FR12-05`..`10`, `20`, `25`, `26`, `34` | **13** |
| `SEC-03` | Phân quyền theo vai trò (Admin vs User) | **1**: `TC-FR01-27` | **1**: `TC-FR09-28` | **7**: `TC-FR12-11`..`13`, `27`–`29`, `35` | **9** |
| `SEC-04` | Phòng chống XSS / an toàn dữ liệu xuất | **2**: `TC-FR01-28`, `TC-FR01-29` | **1**: `TC-FR09-29` | **1**: `TC-FR12-30` | **4** |
| `SEC-05` | Phòng chống SQL Injection (truy vấn tham số hóa) | **2**: `TC-FR01-30`, `TC-FR01-31` | **1**: `TC-FR09-30` | **1**: `TC-FR12-31` | **4** |
| `SEC-06` | Leo thang đặc quyền / Mass Assignment / IDOR | **1**: `TC-FR01-32` | **2**: `TC-FR09-31`, `TC-FR09-32` | **2**: `TC-FR12-16`, `TC-FR12-32` | **5** |
| `SEC-07` | Độ mạnh & cô lập OTP / Reset Token | **1**: `TC-FR01-33` | **1**: `TC-FR09-33`* | **1**: `TC-FR12-33` | **3** |
| `None` | Test Chức năng / Miền giá trị / Schema | **31** | **32** | **15** | **78** |

---

## 3. Bảng Trạng thái Kiểm duyệt & Thực thi (Đã hoàn tất)

> **Kết quả Kiểm duyệt Thủ công (HW06 § 6.2–6.3):** Đã hoàn tất kiểm duyệt toàn bộ `120` test case AI (`99 VALID`, `6 INVALID`, `15 INCOMPLETE` kèm lý do & bản chỉnh sửa) và bổ sung `15` test case mở rộng (`5`/API) kèm giải thích `Why_AI_Missed`.

| Nhóm API | TC AI đã sinh | Audit: `VALID` | Audit: `INVALID` | Audit: `INCOMPLETE` | Chờ duyệt | Mẫu TC mở rộng (`5`/API) | Đã hoàn thành | Kết quả Newman (`Pass` / `Fail` assertions) |
|---|---|---|---|---|---|---|---|---|
| `FR-01` | 40 | 33 | 1 | 6 | 0 | 5 (`TC-FR01-EXT-01`..`05`) | 5 / 5 | Đã chạy (`reports/newman_report.html`) |
| `FR-09` | 40 | 32 | 2 | 6 | 0 | 5 (`TC-FR09-EXT-01`..`05`) | 5 / 5 | Đã chạy (`reports/newman_report.html`) |
| `FR-12` | 40 | 34 | 3 | 3 | 0 | 5 (`TC-FR12-EXT-01`..`05`) | 5 / 5 | Đã chạy (`reports/newman_report.html`) |
| **Tổng** | **120** | **99** | **6** | **15** | **0** | **15** | **15 / 15** | **103 Pass / 95 Fail (Main) + 10/1 (DD)** |
