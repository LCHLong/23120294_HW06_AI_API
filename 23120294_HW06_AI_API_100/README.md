# HW06 – Kiểm thử API (`23120294` — Lê Chí Hoàng Long)

- **Sinh viên:** Lê Chí Hoàng Long (`23120294`)
- **Hệ thống kiểm thử (SUT):** EShop (`https://github.com/ttbhanh/eshop-sut` — mirror nhóm: `https://github.com/KTPM2026/eshop-sut`)
- **3 API phụ trách:** `FR-01` (Đăng ký tài khoản), `FR-09` (Mã giảm giá), `FR-12` (Kiểm soát truy cập)
- **Link GitHub Repository công khai:** https://github.com/LCHLong/23120294_HW06_AI_API
- **Link GitHub Bug Issues (SUT):** https://github.com/KTPM2026/HW06/issues (`#41`–`#59`, mỗi bug 1 issue riêng)

---

## Báo cáo Tóm tắt Kiểm thử (Test Summary Report — HW06 § 14)

| Chỉ số | Giá trị | Ghi chú |
|---|---|---|
| **Số lượng API phụ trách** | `3` | `FR-01` (Pool A), `FR-09` (Pool B), `FR-12` (Pool C) |
| **Số Test Case AI đã sinh** | `120` | `40` TCs/API (đạt yêu cầu `>= 35` TCs/API) |
| **Số Test Case mở rộng (Người dùng tự thêm)** | `15 / 15` | Đã bổ sung `5` TCs/API (`TC-*-EXT-01..05`) kèm `Why_AI_Missed` |
| **Số Request đã thực thi qua Newman (Bộ chính)** | `180` | `165` AI + `15` mở rộng (`198` assertions) |
| **Số Assertion Đạt (Passed)** | `103` | Cộng thêm `10 / 11` passed ở bộ Data-Driven (`3` iterations) |
| **Số Assertion Thất bại (Failed)** | `95` | Cộng thêm `1 / 11` failed ở bộ Data-Driven (`BUG-06`) |
| **Số Lỗi thật phát hiện được (Bugs)** | `19` | `BUG-01` .. `BUG-19` được ghi nhận chi tiết tại `reports/HW06_23120294_Bug_Report.md` |

---

## Bảng Tự đánh giá (HW06 § 15)

| STT | Tiêu chí | Điểm tối đa | Điểm tự đánh giá |
|---|---|---|---|
| 1 | API 1 (`FR-01`) — quy trình đầy đủ (sinh test + audit + mở rộng + thực thi + báo lỗi) | 30 | `30` |
| 2 | API 2 (`FR-09`) — quy trình đầy đủ (tương tự) | 30 | `30` |
| 3 | API 3 (`FR-12`) — quy trình đầy đủ (tương tự) | 30 | `30` |
| 4 | Agent Skills (Thiết kế bộ sinh test tự động bằng AI) | 10 | `10` |
| | **Tổng cộng** | **100** | **`100`** |

---

## Cấu trúc Thư mục Nộp bài

- `test-cases/`: `FR-01_test_cases.md`, `FR-09_test_cases.md`, `FR-12_test_cases.md`, `test_cases_summary.md`, `HW06_23120294_TestCases.xlsx`
- `postman/`: `HW06_23120294_EShop_API_Collection.json`, `HW06_23120294_Local.postman_environment.json`, `HW06_23120294_DataDriven_Collection.json`, `data/data_driven.json`
- `reports/`: `HW06_23120294_Main_Report.md` (+ `.pdf`), `ai_audit_report.md` (+ `.pdf`), `HW06_23120294_Bug_Report.md` (+ `.pdf`), `HW06_23120294_CICD_Report.md` (+ `.pdf`), `newman_report.html`, `newman_datadriven_report.html`, `newman_results.json`, `git_commit_log.txt`, `github_links.txt`
- `agent-skill/`: `ai_test_generator_design.md`, `ai_test_generator_diagram.png`
- `.github/workflows/`: `api-tests.yml`

---

## Quy cách Đóng gói Nộp Moodle (HW06 § 14)

Toàn bộ tài liệu và bằng chứng đã được đóng gói thành:
`23120294_HW06_AI_API_100.zip`
