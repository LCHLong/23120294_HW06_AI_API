# AI Audit Log — Phiên làm việc 2 (HW06 - API Testing)

**Tuyên bố sử dụng AI:** *I use AI tools for the following tasks.*

---

## Tương tác 1
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 10:40:14 (+07:00)`
- **Câu lệnh (Prompt):**
  > `/goal /teamwork Thực hiện tất cả công việc bạn cần tôi cần bạn (AI) làm. Để lại những công việc mà đề yêu cầu cần human check cho tôi. Các thông tin cơ bản và FR tôi cần làm ở /Users/macbookpro/Documents/Nam_4/2_HK1/1_KiemThu/Homework/HW6/.agents/rules/hw06-long.md. Nếu có vấn đề gì thì cứ hỏi tôi (/grill-me)`
- **Kết quả do AI tạo ra:**
  - Khởi chạy nhóm subagent `teamwork` (`HW06 Teamwork Lead`) để tiếp nhận yêu cầu theo cấu hình tại `.agents/rules/hw06-long.md`.
  - `teamwork_interviewer` gửi bộ 7 câu hỏi phỏng vấn làm rõ phạm vi (công cụ Postman + Newman, chỉ làm phần bắt buộc, chạy `eshop-sut` local với `X-Student-Id: 23120294`, commit local + tạo workflow CI/CD + chừa `[HUMAN CHECK REQUIRED]`, không chạy script ngoài thay Postman/Newman).

---

## Tương tác 2
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 10:43:24 – 10:46:06 (+07:00)`
- **Câu lệnh (Prompt) (Trả lời phỏng vấn `ask_question`):**
  > `A1: (Recommended) (a) Postman + Newman (mặc định theo đề bài)`
  > `A2: (Recommended) (b) Chỉ làm các phần bắt buộc của đề (thiết kế + pseudocode cho AI test generator)`
  > `A3: (Recommended) (a) Team tự khởi động eshop-sut local, chạy toàn bộ test với X-Student-Id: 23120294, xuất Newman HTML report thật và ghi nhận bug`
  > `A4: (Recommended) (a) Team commit local, tạo workflow GitHub Actions, bản nháp Issues & hướng dẫn CI/CD; việc push lên GitHub cá nhân, chạy 2 runs và chụp ảnh để lại cho bạn`
  > `A5: (Recommended) (a) AI làm phần tự động & tạo khung/checklist [HUMAN CHECK REQUIRED] để bạn tự gán nhãn audit, bổ sung >=5 test case/API, vẽ PNG, viết AI Critique, chụp ảnh, nộp bài`
  > `A6: (d) Cấm chạy script ngoài hoặc ủy quyền thực thi sang công cụ khác ngoài bộ công cụ đã chọn`
  > `A7: (Recommended) (a) Không có — dùng cấu trúc chuẩn theo đề bài 2026.HW06.API Testing_En.pdf và eshop-sut/api_specification.md`
- **Kết quả do AI tạo ra:**
  - Gửi câu trả lời cho `teamwork_interviewer` và tạo artifact bản nháp task prompt tại `teamwork_prompt_16858a23-9413-40d4-940b-0527cbaf102a.md`.

---

## Tương tác 3
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 10:47:35 – 10:47:44 (+07:00)`
- **Câu lệnh (Prompt) (Xác nhận duyệt task prompt):**
  > `A1: (Recommended) Duyệt (Approve) — Bắt đầu thực thi ngay theo bản nháp trong artifact teamwork_prompt_16858a23-9413-40d4-940b-0527cbaf102a.md`
- **Kết quả do AI tạo ra:**
  - Nhóm `teamwork` bắt đầu thực thi và hoàn tất sinh bộ test case từng bước (4 bước: Domain Partition, State Transition, Security `SEC-01`–`SEC-07`, Schema Validation) cho 3 API (`120` AI TCs tổng = `40` TCs/API) kèm `15` mẫu trống `[HUMAN CHECK REQUIRED]`:
    - `test-cases/FR-01_test_cases.md` (`40` TCs: `16` Domain, `8` State, `9` Security, `7` Schema)
    - `test-cases/FR-09_test_cases.md` (`40` TCs: `15` Domain, `10` State, `8` Security, `7` Schema)
    - `test-cases/FR-12_test_cases.md` (`40` TCs: `15` Domain, `8` State, `10` Security, `7` Schema)
    - `test-cases/test_cases_summary.md` và `test-cases/HW06_23120294_TestCases.xlsx`.

---

## Tương tác 4
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 11:25:47 (+07:00)`
- **Câu lệnh (Prompt):**
  > `Dừng teamwork và làm tiếp như bình thường `
- **Kết quả do AI tạo ra:**
  - Dừng subagent `teamwork` (`16858a23-9413-40d4-940b-0527cbaf102a`) và hủy timer theo dõi.
  - Kiểm tra workspace, đọc `2026.HW06.API Testing_En.pdf`, `eshop-sut/setup_guide.md`, `eshop-sut/api_specification.md`, cài đặt dependencies trong `eshop-sut/backend`, tạo `postman/HW06_23120294_Local.postman_environment.json`, `postman/data/data_driven.json`, và `postman/HW06_23120294_DataDriven_Collection.json`.

---

## Tương tác 5
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 11:29:32 (+07:00)`
- **Câu lệnh (Prompt):**
  > `/goal Continue nhưng đừng teamwork`
- **Kết quả do AI tạo ra:**
  - Hoàn thiện `postman/HW06_23120294_EShop_API_Collection.json` (pre-request script chèn `X-Student-Id: 23120294` và `CryptoJS` cho `alg:none` / tampered JWT).
  - Chạy server `eshop-sut/backend/server.js` local trên port `3005` (do port `3000` đang có tiến trình Next.js khác chiếm dụng) và thực thi thật bằng `newman 6.2.3`:
    - Bộ chính: `165` requests, `183` assertions (`98` đạt, `85` thất bại), `5.5s` → xuất `reports/newman_report.html` và `reports/newman_results.json`.
    - Bộ Data-Driven: `3` iterations, `9` requests, `11` assertions (`10` đạt, `1` thất bại) → xuất `reports/newman_datadriven_report.html`.
  - Khôi phục lại `eshop-sut/backend/database.sqlite` từ `database.sqlite.bak` và hoàn nguyên cấu hình `PORT` trong `eshop-sut/backend/server.js`.
  - Tạo `reports/bug_report.md` (`BUG-01`..`BUG-19`), `agent-skill/ai_test_generator_design.md`, `reports/ai_audit_report.md` (+ `.pdf`), `reports/HW06_23120294_Main_Report.md` (+ `.pdf`), `.github/workflows/api-tests.yml`, `reports/cicd_report.md`, `README.md`, tạo `9` local Git commits và xuất `reports/git_commit_log.txt`.

---

## Tương tác 6
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-01 11:43:05 (+07:00)`
- **Câu lệnh (Prompt):**
  > `/goal Cập nhật tất cả tài liệu bằng tiếng Việt cho tôi `
- **Kết quả do AI tạo ra:**
  - Dịch và cập nhật sang tiếng Việt các tài liệu: `README.md`, `reports/HW06_23120294_Main_Report.md`, `reports/ai_audit_report.md`, `reports/bug_report.md`, `reports/cicd_report.md`, `agent-skill/ai_test_generator_design.md`, `test-cases/test_cases_summary.md`, cùng phần hướng dẫn `[HUMAN CHECK REQUIRED]` trong `test-cases/FR-01_test_cases.md`, `FR-09_test_cases.md`, `FR-12_test_cases.md`.
  - Xuất lại `reports/HW06_23120294_Main_Report.pdf` (`258K`) và `reports/ai_audit_report.pdf` (`217K`).
  - Commit (`b80dd58`, `8b45ab0`) và cập nhật `reports/git_commit_log.txt`.

---

## Tương tác 7
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-04 23:01:41 (+07:00)`
- **Câu lệnh (Prompt):**
  > `Các công việc cần con người làm tiếp là gì?`
- **Kết quả do AI tạo ra:**
  - Liệt kê 5 nhóm công việc `[HUMAN CHECK REQUIRED]` cần sinh viên tự thực hiện: (1) audit 120 test case + viết thêm 15 test case mở rộng, (2) tự vẽ sơ đồ `agent-skill/ai_test_generator_diagram.png`, (3) viết đoạn AI Critique 200–300 từ và xuất lại PDF, (4) chạy Postman Desktop chụp Console `X-Student-Id: 23120294`, push GitHub public, tạo Issues kèm ảnh và chạy 2 CI/CD runs, (5) tự chấm điểm và đóng gói `.zip` nộp Moodle.

---

## Tương tác 8
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-04 23:03:52 (+07:00)`
- **Câu lệnh (Prompt):**
  > `Bug là đẩy lên report chung của nhóm đúng không?`
- **Kết quả do AI tạo ra:**
  - Đối chiếu `2026.HW06.API Testing_En.pdf` (Mục 1, 5, 6.5, 14): giải thích HW06 là bài tập cá nhân (`Individual Assignment`), bắt buộc có bug report Markdown cá nhân (`reports/bug_report.md`) và trang GitHub Issues kèm ảnh chụp màn hình.

---

## Tương tác 9
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-04 23:04:35 (+07:00)`
- **Câu lệnh (Prompt):**
  > `Ý là đẩy bug issue lên report chung của nhóm ấy`
- **Kết quả do AI tạo ra:**
  - Kiểm tra `eshop-sut/.git` xác nhận remote hiện tại là `https://github.com/KTPM2026/eshop-sut.git` (repo nhóm có lịch sử commit của `Lan`, `Nhu`, `Phat`) và xác nhận AI chưa tạo Issue nào lên đó (mới tạo bản nháp trong `reports/bug_report.md`).

---

## Tương tác 10
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-04 23:06:14 (+07:00)`
- **Câu lệnh (Prompt):**
  > `Ý tôi là không được đẩy bug lên eshop-sut đúng không? Có thể đẩy lên 1 repo chung chuyển nhận bug-issues của nhóm khong?`
- **Kết quả do AI tạo ra:**
  - Xác nhận không đẩy lên repo gốc của giảng viên (`ttbhanh/eshop-sut`), và hoàn toàn có thể đẩy Bug Issues lên 1 GitHub repository public chung chuyên nhận bug-issues của nhóm (ghi rõ MSSV `23120294`, đính kèm ảnh chụp màn hình và dẫn link trang Issues vào báo cáo).

---

## Tương tác 11
- **Tên công cụ AI:** Antigravity
- **Ngày và giờ:** `2026-12-04 23:07:44 (+07:00)`
- **Câu lệnh (Prompt):**
  > `Tổng hợp lại những gì người cần lmaf`
- **Kết quả do AI tạo ra:**
  - Tổng hợp lại danh sách 5 đầu việc người dùng cần hoàn thiện (đã cập nhật theo phương án đẩy Bug Issues lên repo public chung của nhóm hoặc repo cá nhân).
