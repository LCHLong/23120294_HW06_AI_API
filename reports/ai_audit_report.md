# Báo cáo Kiểm toán AI (AI Audit Report) & Đánh giá AI (AI Critique)

- **Sinh viên:** Lê Chí Hoàng Long (`23120294`)
- **Môn học:** Kiểm thử Phần mềm — HW06: Kiểm thử API
- **Hệ thống kiểm thử (SUT):** EShop (`eshop-sut`) — `FR-01`, `FR-09`, `FR-12`

---

## 1. Khai báo Sử dụng AI Bắt buộc (HW06 § 9)

> *"I use AI tools for the following tasks:"* (Tôi sử dụng công cụ AI cho các tác vụ sau:)
> - Sinh test case API từng bước từ `eshop-sut/api_specification.md` và `eshop-sut/README.md` qua 4 giai đoạn (Phân vùng miền giá trị, Chuyển đổi trạng thái, Bảo mật `SEC-01`–`SEC-07`, Kiểm tra Schema) cho `FR-01`, `FR-09`, và `FR-12`.
> - Xây dựng Postman Collection v2.1 (`HW06_23120294_EShop_API_Collection.json`), Environment, và file dữ liệu Data-Driven với pre-request script tự động chèn `X-Student-Id: 23120294` trên mọi request.
> - Thực thi Newman trên server `eshop-sut` local (`localhost`), tổng hợp kết quả thật, soạn thảo Bug Report, cấu hình CI/CD GitHub Actions và các tài liệu báo cáo.

---

## 2. Nhật ký Tương tác AI Theo Thời gian Thực

### Tương tác 1 — Bước 1: Sinh Test Case Phân vùng Miền giá trị (`FR-01`, `FR-09`, `FR-12`)
- **Công cụ AI:** Antigravity Multi-Agent Assistant (Gemini)
- **Ngày & Giờ:** `2026-12-01 10:55 – 11:01 (+07:00)`
- **Prompt (Tóm tắt):** *"Dựa trên `eshop-sut/api_specification.md` và `eshop-sut/README.md`, chỉ thực hiện Bước 1 (Domain Partition & BVA) cho `FR-01` (Đăng ký tài khoản), `FR-09` (Mã giảm giá), và `FR-12` (Kiểm soát truy cập). Gắn header `X-Student-Id: 23120294` vào mọi request và để trống các cột `Human_Audit_Status`, `Human_Audit_Reasoning`, `Human_Corrected_Spec`."*
- **Kết quả AI (Output):** Sinh `16` TCs cho `FR-01` (`TC-FR01-01`..`16`), `15` TCs cho `FR-09` (`TC-FR09-01`..`15`), và `15` TCs cho `FR-12` (`TC-FR12-01`..`15`) trong `test-cases/FR-*_test_cases.md`.

### Tương tác 2 — Bước 2–4: Chuyển đổi Trạng thái, Bảo mật (`SEC-01`–`SEC-07`) & Kiểm tra Schema
- **Công cụ AI:** Antigravity Multi-Agent Assistant (Gemini)
- **Ngày & Giờ:** `2026-12-01 11:02 – 11:10 (+07:00)`
- **Prompt (Tóm tắt):** *"Tiếp tục từng bước cho `FR-01`, `FR-09`, `FR-12`: Bước 2 (Chuyển đổi trạng thái: trùng email, khóa tài khoản `FR-02`, đặt lại mật khẩu `FR-03`, quy tắc coupon `C1`–`C5`, trạng thái đơn hàng `FR-10`), Bước 3 (Bảo mật `SEC-01`–`SEC-07`), và Bước 4 (Kiểm tra Schema phản hồi). Đạt >= 35 TCs mỗi API."*
- **Kết quả AI (Output):** Mở rộng mỗi bộ lên `40` AI test cases (`120` tổng), đồng thời tạo `test-cases/test_cases_summary.md` và `test-cases/HW06_23120294_TestCases.xlsx` với `15` dòng mẫu trống `[HUMAN CHECK REQUIRED]`.

### Tương tác 3 — Xây dựng Postman Collection, Environment & Data-Driven
- **Công cụ AI:** Antigravity Multi-Agent Assistant (Gemini)
- **Ngày & Giờ:** `2026-12-01 11:27 – 11:32 (+07:00)`
- **Prompt (Tóm tắt):** *"Xây dựng Postman Collection v2.1 (`HW06_23120294_EShop_API_Collection.json`), local environment và bộ data-driven bao phủ toàn bộ 120 test cases với pre-request script ở cấp Collection tự động chèn `X-Student-Id: 23120294`."*
- **Kết quả AI (Output):** Tạo `postman/HW06_23120294_EShop_API_Collection.json`, `postman/HW06_23120294_Local.postman_environment.json`, `postman/HW06_23120294_DataDriven_Collection.json`, và `postman/data/data_driven.json`.

### Tương tác 4 — Thực thi Newman Local & Phân tích Lỗi
- **Công cụ AI:** Antigravity Multi-Agent Assistant (Gemini)
- **Ngày & Giờ:** `2026-12-01 11:33 – 11:37 (+07:00)`
- **Prompt (Tóm tắt):** *"Khởi chạy `eshop-sut/backend/server.js` local, chạy cả hai bộ Newman (`htmlextra` + `json` reporters), và ghi nhận toàn bộ lỗi thật phát hiện được."*
- **Kết quả AI (Output):** Thực thi `165` requests bộ chính (`183` assertions: `98` đạt, `85` thất bại) và `3` iterations bộ data-driven (`9` requests, `11` assertions: `10` đạt, `1` thất bại); xuất `reports/newman_report.html` và `reports/newman_datadriven_report.html`; lập `reports/bug_report.md` (`BUG-01`..`BUG-19`).

### Tương tác 5 — Báo cáo Hỗ trợ, Mã giả Thiết kế & CI/CD Local
- **Công cụ AI:** Antigravity Multi-Agent Assistant (Gemini)
- **Ngày & Giờ:** `2026-12-01 11:37 – 11:45 (+07:00)`
- **Prompt (Tóm tắt):** *"Hoàn thiện mã giả thiết kế bộ sinh test AI (`agent-skill/ai_test_generator_design.md`), Báo cáo AI Audit, Báo cáo chính (Markdown + PDF), workflow CI/CD GitHub Actions + báo cáo nháp, `README.md` và các Git commit từng bước ở local (bằng tiếng Việt)."*
- **Kết quả AI (Output):** Tạo đầy đủ các tài liệu tiếng Việt và artifact Git/CI local, giữ nguyên vẹn toàn bộ các mục `[HUMAN CHECK REQUIRED]` chưa điền giả mạo.

---

## 3. Đánh giá & Phản biện AI (AI Critique — HW06 § 10)

Trong quá trình kiểm duyệt 120 test case do AI sinh và bổ sung 15 test case mở rộng cho `FR-01`, `FR-09`, `FR-12`, tôi phát hiện một số sai sót và thiếu sót đáng chú ý của AI. **Thứ nhất, AI mắc lỗi phụ thuộc trạng thái và rò rỉ dữ liệu:** ở `TC-FR12-27`, AI gửi `DELETE /api/admin/users/2` bằng token của `test@eshop.com`; vì SUT thiếu kiểm tra RBAC (`BUG-13`), tài khoản `id=2` bị xóa thật, gây lỗi dây chuyền cho các test case đọc hồ sơ `TC-FR12-30`, `32`, `35`, `37`, `39` phía sau. **Thứ hai, AI nhầm lẫn hợp đồng đặc tả:** `TC-FR09-17` và `TC-FR09-25` gọi endpoint `POST /api/coupon-usage` không có trong `api_specification.md`, `TC-FR12-08`/`09` kỳ vọng `403` thay vì `401` cho JWT lỗi xác thực, còn `TC-FR01-34` chấp nhận cả mã `201` dù đặc tả chỉ định `200 OK`. Ngoài ra, AI bỏ sót các biên quan trọng như `is_active = 0` (`C1`), `discount_value > 100%`, JWT hết hạn (`exp`), và ký tự đặc biệt ngoài danh sách `@$!%*?&`.

Nguyên nhân gốc rễ là mô hình AI sinh từng dòng test case theo ngữ cảnh cục bộ mà không mô phỏng trạng thái cơ sở dữ liệu dùng chung xuyên suốt collection, đồng thời có xu hướng suy đoán endpoint từ mã nguồn thay vì bám chặt đặc tả chính thức. Từ đó, tôi rút ra nguyên tắc cốt lõi khi cộng tác với AI: **AI là trợ lý tăng tốc tạo khung và mở rộng độ phủ, nhưng con người phải giữ vai trò kiểm soát hợp đồng (contract), cô lập trạng thái dữ liệu giữa các bước chạy, và bổ sung các kịch bản biên/bảo mật nghịch đảo trước khi kết luận.**
