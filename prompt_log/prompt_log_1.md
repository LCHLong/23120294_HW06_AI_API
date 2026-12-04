# AI Audit Log — Phiên làm việc 1 (HW06 - API Testing)

**Tuyên bố sử dụng AI:** *I use AI tools for the following tasks.*

---

## Tương tác 1
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-11-29 00:38:47 (+07:00)`
- **Câu lệnh (Prompt):**
  > Yêu cầu môn học là gì?
- **Kết quả do AI tạo ra:**
  - Đọc file `2026.HW06.API Testing_En.pdf` trong thư mục làm việc.
  - Tóm tắt toàn bộ yêu cầu của bài tập `HW06-AI – API Testing`: thông tin chung (bài tập cá nhân, SUT EShop `https://github.com/ttbhanh/eshop-sut`), quy định chọn 3 API (mỗi Pool A, B, C chọn 1 API, không trùng nhóm), pipeline 5 bước cho mỗi API (Generate $\ge 35$ test cases, Audit `VALID`/`INVALID`/`INCOMPLETE`, Extend $\ge 5$ test cases, Execute bằng Postman + Newman với header `X-Student-Id`, Report Bugs lên Markdown + GitHub Issues), tích hợp CI/CD (2 commit pass/fail), thiết kế AI Test Generator / Agent Skill (sơ đồ tự vẽ + pseudocode), và danh sách hồ sơ nộp bài `.zip` cùng các quy định chống gian lận.

---

## Tương tác 2
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-11-29 00:41:08 (+07:00)`
- **Câu lệnh (Prompt):**
  > Là có bắt buộc quay video không? Hay chỉ cần sơ đồ là đuọcw?
- **Kết quả do AI tạo ra:**
  - Xác nhận **không bắt buộc quay video** (đề bài chỉ ghi *encouraged* ở Mục 7).
  - Chỉ bắt buộc nộp **Sơ đồ tự vẽ** (PNG hoặc Mermaid, không để AI vẽ hộ) và **Mã giả (Pseudocode)** (`.md` hoặc `.py`).

---

## Tương tác 3
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-11-29 00:43:54 (+07:00)`
- **Câu lệnh (Prompt):**
  > Pool A — Authentication, Categories, and Products: FR-01 (Long), FR-02 (Như), FR-04 (Lân), FR-05 (Phát), FR-06 (Hùng)
  > Pool B — Shopping Cart and Checkout: FR-07 (Lân), FR-08 (Như), FR-09 (Long), FR-10 (Phát), FR-11 (Hùng)
  > Pool C — Web Admin: FR-12 (Long), FR-16 (Lân), FR-17 (Hùng), FR-18 (Phát), FR-19 (Như)
  > Có cái nào khác với tài liệu không?/
- **Kết quả do AI tạo ra:**
  - Đối chiếu với Mục 4 & Mục 5 trong `2026.HW06.API Testing_En.pdf`, xác nhận mã và tên các FR khớp 100% với tài liệu gốc.
  - Xác nhận phân công 5 thành viên hợp lệ (mỗi người 3 API thuộc 3 Pool khác nhau, không trùng lặp).
  - Lưu ý khi thực hiện cần chọn 1 API endpoint cụ thể tương ứng với từng FR trong `api_specification.md`.

---

## Tương tác 4
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 10:31:45 (+07:00)`
- **Câu lệnh (Prompt):**
  > Tổng hợp lại tất cả những gì tôi phải làm
- **Kết quả do AI tạo ra:**
  - Tổng hợp checklist đầy đủ các việc cần làm cho HW06:
    1. Chuẩn bị & chọn 3 API endpoint.
    2. Thực hiện pipeline 5 bước cho từng API (`Generate`, `Audit`, `Extend`, `Execute`, `Report Bugs`) kèm commit riêng từng bước.
    3. Tích hợp CI/CD (GitHub Actions chạy Newman với 2 commit mẫu pass/fail).
    4. Thiết kế AI Test Generator / Agent Skill (sơ đồ tự vẽ + pseudocode).
    5. Hoàn thiện tài liệu AI (`AI Audit Report`, `AI Critique` 200–300 từ, `git_commit_log.txt`).
    6. Đóng gói file `<StudentID>_HW06_AI_API_<SelfAssessedGrade>.zip` và nộp lên Moodle.

---

## Tương tác 5
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 10:34:50 (+07:00)`
- **Câu lệnh (Prompt):**
  > Viết cho tôi require  mà tôi: Long - 23120294 phải làm thành 1 rules
- **Kết quả do AI tạo ra:**
  - Soạn thảo nội dung Markdown rule cho sinh viên Long (`23120294`) bao gồm phạm vi 3 API (`FR-01`, `FR-09`, `FR-12`), quy tắc cộng tác AI, quy trình 5 bước, quy tắc Git/CI/CD và quy cách nộp bài.

---

## Tương tác 6
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 10:35:58 (+07:00)`
- **Câu lệnh (Prompt):**
  > Lê Chí Hoàng Long. Tạo file rules cho tôi luôn. Nhưng chỉ nói về các API tôi phải phụ trách thôi
- **Kết quả do AI tạo ra:**
  - Tạo file `RULES.md` tại `/Users/macbookpro/Documents/Nam_4/2_HK1/1_KiemThu/Homework/HW6/RULES.md` tập trung vào thông tin sinh viên Lê Chí Hoàng Long (`23120294`), 3 API phụ trách (`FR-01`, `FR-09`, `FR-12`) và quy trình 5 bước cho 3 API đó.

---

## Tương tác 7
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 10:36:51 (+07:00)`
- **Câu lệnh (Prompt):**
  > ## 1. Thông tin sinh viên & Phạm vi API phụ trách ... là chỉ giữ lại phần này thôi và rules của bạn không đúng chuẩn của agent
- **Kết quả do AI tạo ra:**
  - Tạo file rule đúng chuẩn Antigravity tại `/Users/macbookpro/Documents/Nam_4/2_HK1/1_KiemThu/Homework/HW6/.agents/rules/hw06-long.md` với frontmatter `trigger: always_on`, chỉ giữ lại thông tin sinh viên Lê Chí Hoàng Long (`23120294`) và 3 API phụ trách (`FR-01`, `FR-09`, `FR-12`).
  - Xóa file `RULES.md` cũ.
