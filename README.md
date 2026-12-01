# HW06 – Kiểm thử API (`23120294` — Lê Chí Hoàng Long)

- **Sinh viên:** Lê Chí Hoàng Long (`23120294`)
- **Hệ thống kiểm thử (SUT):** EShop (`https://github.com/ttbhanh/eshop-sut`)
- **3 API phụ trách:** `FR-01` (Đăng ký tài khoản), `FR-09` (Mã giảm giá), `FR-12` (Kiểm soát truy cập)
- **Link GitHub Repository công khai:** `[HUMAN CHECK REQUIRED: Điền URL GitHub repository public cá nhân của bạn sau khi push]`

---

## Báo cáo Tóm tắt Kiểm thử (Test Summary Report — HW06 § 14)

| Chỉ số | Giá trị | Ghi chú |
|---|---|---|
| **Số lượng API phụ trách** | `3` | `FR-01` (Pool A), `FR-09` (Pool B), `FR-12` (Pool C) |
| **Số Test Case AI đã sinh** | `120` | `40` TCs/API (đạt yêu cầu `>= 35` TCs/API) |
| **Số Test Case mở rộng (Người dùng tự thêm)** | `0 / 15` *(Chờ Human Check)* | `[HUMAN CHECK REQUIRED]`: Tự bổ sung `>= 5` TCs/API (`TC-*-EXT-01..05`) |
| **Số Request đã thực thi qua Newman (Bộ chính)** | `165` | Bao gồm các request setup/chuỗi liên hoàn (`183` assertions) |
| **Số Assertion Đạt (Passed)** | `98` | Cộng thêm `10 / 11` passed ở bộ Data-Driven (`3` iterations) |
| **Số Assertion Thất bại (Failed)** | `85` | Cộng thêm `1 / 11` failed ở bộ Data-Driven (`BUG-06`) |
| **Số Lỗi thật phát hiện được (Bugs)** | `19` | `BUG-01` .. `BUG-19` được ghi nhận chi tiết tại `reports/bug_report.md` |

---

## Bảng Tự đánh giá (`[HUMAN CHECK REQUIRED]` — HW06 § 15)

| STT | Tiêu chí | Điểm tối đa | Điểm tự đánh giá |
|---|---|---|---|
| 1 | API 1 (`FR-01`) — quy trình đầy đủ (sinh test + audit + mở rộng + thực thi + báo lỗi) | 30 | *(Chờ Human Check)* |
| 2 | API 2 (`FR-09`) — quy trình đầy đủ (tương tự) | 30 | *(Chờ Human Check)* |
| 3 | API 3 (`FR-12`) — quy trình đầy đủ (tương tự) | 30 | *(Chờ Human Check)* |
| 4 | Agent Skills (Thiết kế bộ sinh test tự động bằng AI) | 10 | *(Chờ Human Check)* |
| | **Tổng cộng** | **100** | *(Chờ Human Check)* |

---

## Cấu trúc Thư mục Nộp bài

- `test-cases/`: `FR-01_test_cases.md`, `FR-09_test_cases.md`, `FR-12_test_cases.md`, `test_cases_summary.md`, `HW06_23120294_TestCases.xlsx`
- `postman/`: `HW06_23120294_EShop_API_Collection.json`, `HW06_23120294_Local.postman_environment.json`, `HW06_23120294_DataDriven_Collection.json`, `data/data_driven.json`
- `reports/`: `HW06_23120294_Main_Report.md` (+ `.pdf`), `ai_audit_report.md` (+ `.pdf`), `bug_report.md`, `cicd_report.md`, `newman_report.html`, `newman_datadriven_report.html`, `newman_results.json`, `git_commit_log.txt`
- `agent-skill/`: `ai_test_generator_design.md` *(đặt file sơ đồ tự vẽ `ai_test_generator_diagram.png` vào đây)*
- `.github/workflows/`: `api-tests.yml`

---

## Quy cách Đóng gói Nộp Moodle (`[HUMAN CHECK REQUIRED]`)

Sau khi hoàn thành toàn bộ các mục `[HUMAN CHECK REQUIRED]`, nén các tài liệu thành file:
`23120294_HW06_AI_API_<SelfAssessedGrade>.zip` (trong đó `<SelfAssessedGrade>` là số có 3 chữ số trong `[000, 100]`, ví dụ: `23120294_HW06_AI_API_090.zip`).
