**Faculty of Information Technology (FIT) – Ho Chi Minh City University of Science (HCMUS)**

**CS423 / CSC13003 – Software Testing (AI-augmented · 2026\)**

**AI POLICY · TEMPLATES — 2026 v1.0**

# **AI Audit Report — 5-section Template per Artifact**

*Mandatory appendix for every AI-assisted homework (HW\#01–HW\#06, and Seminar).*

*Adapted from Med Kharbach, PhD (2026) — AI Use Policy Templates for Higher Education. CC BY-NC-SA 4.0. This adaptation is prepared for FIT@HCMUS – CS423 / CSC15003 Software Testing course.*

## **1\. Student Information**

| Field | Value |
| :---- | :---- |
| **Student name (printed):** | Lê Chí Hoàng Long |
| **Student ID:** | 23120294 |
| **Class / Cohort:** | CQ23/31 |
| **Assignment ID (e.g., HW\#00, HW\#02):** | HW06 AI |
| **Assignment date:** | 05/12/2026 |
| **AI tool(s) used:** | Antigravity (4 hydrogen) |
| **AI tool(s) used:** | \[x\] Yes   \[ \] No |

## **2\. Instructions (read before filling)**

* Add one row per AI-generated artifact (test case, script, checklist, OpenAPI spec, JMeter plan, etc.).  
* Paste the verbatim prompt — DO NOT paraphrase.  
* Paste the verbatim AI output (or include a labelled screenshot in the report).  
* Tag the verdict: VALID / INVALID / INCOMPLETE.  
* Reasoning must cite a course slide, ISTQB section, or technical RFC.  
* Show the corrected artifact with the change highlighted.  
* Sample rows are in italic — replace them before submission.

## **3\. Audit Table — one row per artifact**

| (1) Prompt \+ Tool | (2) AI Output | (3) Verdict | (4) Reasoning (ISTQB) | (5) Student Fix |
| :---- | :---- | ----- | :---- | :---- |
| Artifact \#1Công cụ: Antigravity (4 hydrogen)Thời gian: 29/11/2026 00:38–00:43Prompt: "Yêu cầu môn học là gì?", "Là có bắt buộc quay video không?", và đối chiếu bảng phân công 5 thành viên (FR-01, FR-09, FR-12 cho Long). | Tóm tắt đầy đủ yêu cầu bài tập (pipeline 5 bước, \>=35 TC/API, header X-Student-Id, CI/CD, sơ đồ tự vẽ \+ mã giả); xác nhận không bắt buộc quay video; xác nhận phân công 3 API (Pool A/B/C) không trùng lặp và khớp 100% tài liệu gốc. | **VALID** | Khớp chính xác quy định trong đề bài và nguyên tắc lập kế hoạch kiểm thử ISTQB FL § 5.1. | Chấp nhận nguyên bản làm cơ sở triển khai; rà soát lại các endpoint cụ thể tương ứng với từng FR. |
| Artifact \#2Công cụ: Antigravity (4 hydrogen)Thời gian: 01/12/2026 10:31–10:36Prompt: "Tổng hợp lại tất cả những gì tôi phải làm", "Tạo file rules cho tôi luôn. Nhưng chỉ nói về các API tôi phải phụ trách thôi", "chỉ giữ lại phần này thôi và rules của bạn không đúng chuẩn của agent". | Lần đầu AI tạo file RULES.md kèm nội dung thừa chưa đúng chuẩn Antigravity. Sau khi yêu cầu chỉnh sửa, AI tạo .agents/rules/hw06-long.md với frontmatter trigger: always\_on chỉ giữ thông tin sinh viên 23120294 và phạm vi FR-01, FR-09, FR-12. | **INCOMPLETE** | Sản phẩm lần đầu chưa tuân thủ chuẩn cấu hình agent và bao gồm thông tin ngoài phạm vi được giao. | Yêu cầu AI loại bỏ các mục ngoài phạm vi, chuyển sang .agents/rules/hw06-long.md đúng chuẩn và xóa file RULES.md cũ. |
| Artifact \#3Công cụ: Antigravity (4 hydrogen)Thời gian: 01/12/2026 10:55–11:10Prompt: Sinh bộ test case từng bước (Bước 1: Domain Partition & BVA; Bước 2–4: State Transition, Security SEC-01 → 07, Schema) cho FR-01 (Account Registration), gắn X-Student-Id: 23120294, để trống cột Human Audit. | Sinh 40 AI test cases (TC-FR01-01 → 40: 16 Domain, 8 State, 9 Security, 7 Schema) trong test-cases/FR-01\_test\_cases.md và HW06\_23120294\_TestCases.xlsx. | **INCOMPLETE** | Qua kiểm duyệt: 33 VALID, 1 INVALID (TC-FR01-34 ghi 200 or 201 sai chuẩn mã phản hồi 200 OK), 6 INCOMPLETE (TC-FR01-07, 08, 24, 28, 29, 33 gộp payload hoặc thiếu bước kiểm chứng GET /api/users/me; đối chiếu ISTQB FL § 4.2 & § 4.3). | Chuẩn hóa TC-FR01-34 thành 200, tách nhỏ các payload gộp ở 6 TC thiếu, và tự viết thêm 5 TC mở rộng (TC-FR01-EXT-01 → 05). |
| Artifact \#4Công cụ: Antigravity (4 hydrogen)Thời gian: 01/12/2026 10:55–11:10Prompt: Sinh bộ test case từng bước qua 4 giai đoạn (Domain Partition, State Transition C1–C5, Security SEC-01 → 07, Schema) cho FR-09 (Discount Coupons), gắn X-Student-Id: 23120294\. | Sinh 40 AI test cases (TC-FR09-01 → 40: 15 Domain, 10 State, 8 Security, 7 Schema) trong test-cases/FR-09\_test\_cases.md và file Excel. | **INCOMPLETE** | Qua kiểm duyệt: 32 VALID, 2 INVALID (TC-FR09-17 và TC-FR09-25 gọi đường dẫn POST /api/coupon-usage ngoài đặc tả), 6 INCOMPLETE (TC-FR09-02, 05, 06, 08, 19, 35 thiếu user\_id hoặc gộp biên; đối chiếu ISTQB FL § 4.3). | Đánh dấu rõ đường dẫn ngoài đặc tả, bổ sung bước thiết lập đạt giới hạn lượt dùng, tách các phân vùng và tự viết thêm 5 TC mở rộng (TC-FR09-EXT-01 → 05). |
| Artifact \#5Công cụ: Antigravity (4 hydrogen)Thời gian: 01/12/2026 10:55–11:10Prompt: Sinh bộ test case từng bước qua 4 giai đoạn (Domain Partition, State Transition FR-10, Security SEC-01 → 07, Schema) cho FR-12 (Access Control), gắn X-Student-Id: 23120294\. | Sinh 40 AI test cases (TC-FR12-01 → 40: 15 Domain, 8 State, 10 Security, 7 Schema) trong test-cases/FR-12\_test\_cases.md và file Excel. | **INCOMPLETE** | Qua kiểm duyệt: 34 VALID, 3 INVALID (TC-FR12-08/09 kỳ vọng 403 thay vì 401 cho lỗi xác thực JWT theo RFC 9110; TC-FR12-27 xóa chính user id=2 gây lỗi dây chuyền), 3 INCOMPLETE (TC-FR12-13, 14, 31 gộp endpoint). | Chỉnh Expected\_Status của TC-FR12-08/09 thành 401, đổi mục tiêu xóa ở TC-FR12-27 sang tempUserId, tách các request gộp và bổ sung 5 TC mở rộng (TC-FR12-EXT-01 → 05). |
| Artifact \#6Công cụ: Antigravity (4 hydrogen)Thời gian: 01/12/2026 11:25–11:32Prompt: "Dừng teamwork và làm tiếp như bình thường" / "/goal Continue nhưng đừng teamwork" \- Xây dựng Postman Collection v2.1 và Local Environment bao phủ bộ test case với pre-request script X-Student-Id: 23120294\. | Tạo HW06\_23120294\_EShop\_API\_Collection.json (pre-request script chèn X-Student-Id: 23120294 \+ CryptoJS tạo JWT alg:none/tampered) và HW06\_23120294\_Local.postman\_environment.json. | **INCOMPLETE** | Bộ sưu tập ban đầu mới chứa 120 AI TCs (165 requests) và chưa có 15 test case mở rộng của sinh viên; cần đảm bảo cô lập trạng thái tài khoản khi chạy tuần tự. | Tích hợp thêm thư mục 04\_Human\_Extended\_TCs (15 TCs mở rộng), nâng lên 180 requests / 198 assertions và chạy trực tiếp trên Postman Desktop để chụp ảnh Console X-Student-Id: 23120294\. |
| Artifact \#7Công cụ: Antigravity (4 hydrogen)Thời gian: 01/12/2026 11:25–11:32Prompt: Xây dựng bộ Postman Data-Driven và file dữ liệu kiểm thử cho FR-09 (Discount Coupons) kèm header X-Student-Id: 23120294\. | Tạo HW06\_23120294\_DataDriven\_Collection.json và postman/data/data\_driven.json gồm 3 kịch bản coupon chạy qua pm.iterationData.get(...). | **VALID** | Đáp ứng đúng yêu cầu tận dụng tính năng Data-Driven Runner của Postman và kỹ thuật kiểm thử hướng dữ liệu ISTQB FL § 6.1; phát hiện chính xác lỗi công thức giảm giá BUG-06. | Giữ nguyên cấu trúc và sử dụng trực tiếp bộ Data-Driven này cho Lượt chạy CI/CD số 2 (1 failing assertion) trên GitHub Actions. |
| Artifact \#8Công cụ: Antigravity (4 hydrogen)Thời gian: 01/12/2026 11:33–11:37Prompt: Khởi chạy eshop-sut/backend/server.js local, thực thi Newman (htmlextra \+ json) và ghi nhận toàn bộ lỗi thật phát hiện được. | Chạy Newman thực tế (xuất newman\_report.html, newman\_datadriven\_report.html, newman\_results.json) và lập bản nháp reports/bug\_report.md ghi nhận 19 lỗi thật BUG-01 → BUG-19. | **INCOMPLETE** | AI chỉ tạo bản nháp Markdown gộp nhóm lỗi và chưa đẩy lên GitHub Issues hay đính kèm ảnh chụp bằng chứng riêng từng lỗi. | Rà soát toàn bộ 19 lỗi, tự tạo 19 GitHub Issues riêng lẻ (\#41–\#59) trên KTPM2026/HW06/issues đúng template, cắt 19 ảnh bằng chứng Newman HTML (BUG-01 → 19.png) và cập nhật lại báo cáo lỗi. |
| Artifact \#9Công cụ: Antigravity (4 hydrogen)Thời gian: 01/12/2026 11:37–11:45Prompt: Tạo workflow GitHub Actions (.github/workflows/api-tests.yml) và khung báo cáo CI/CD cho 2 lượt chạy mẫu (pass/fail). | Tạo file .github/workflows/api-tests.yml chạy Node.js 20 \+ eshop-sut/backend \+ Newman trên ubuntu-latest và bản nháp reports/cicd\_report.md. | **INCOMPLETE** | AI chỉ dừng ở cấu hình local và để trống phần thực thi 2 commit/run thực tế trên GitHub Actions. | Push lên repo công khai LCHLong/23120294\_HW06\_AI\_API, thực hiện 2 commit chạy thật (Run \#47388183013 Pass và Run \#47388833054 1 Fail BUG-06), chụp ảnh bằng chứng và hoàn thiện báo cáo. |
| Artifact \#10Công cụ: Antigravity (4 hydrogen)Thời gian: 01/12/2026 11:37–11:45 & 04/12/2026 23:01–23:07Prompt: Hoàn thiện mã giả bộ sinh test AI (ai\_test\_generator\_design.md), cập nhật tài liệu sang tiếng Việt và đối chiếu quy định nộp Bug Issues. | Sinh mã giả 5 giai đoạn (parse\_api\_spec, build\_step\_prompt, generate\_tests\_for\_api, human\_audit\_gate, export\_to\_postman\_and\_run), chuyển ngữ tài liệu và xác nhận đẩy Bug Issues lên repo chung KTPM2026/HW06 thay vì repo gốc ttbhanh/eshop-sut. | **VALID** | Mã giả bám sát kiến trúc sinh test tuần tự 4 bước và cổng kiểm duyệt con người; giải đáp đúng quy định bài tập cá nhân và không làm ảnh hưởng repo gốc. | Tự vẽ sơ đồ kiến trúc, viết phần đánh giá AI, điền điểm tự đánh giá 100/100 và hoàn thiện hồ sơ nộp bài. |

## **4\. Summary of AI Accuracy**

Aggregate the verdicts from Section 3 and complete the table below.

| Metric | Count | Percentage |
| :---- | ----- | ----- |
| **Total AI-generated artifacts audited** | 10 | 100% |
| **VALID (correct, accepted as-is)** | 3 | 30% |
| **INVALID (wrong; rejected)** | 0 | 0% |
| **INCOMPLETE (acceptable after edits)** | 7 | 70% |

## **5\. Conclusion — When should AI be used (or not)?**

Write 80–150 words describing patterns you observed. Where did AI shine? Where did AI fail? What is your recommendation for using AI in this kind of work in the future?

Khi kiểm duyệt các sản phẩm AI tạo cho FR-01, FR-09 và FR-12, AI làm tốt việc khởi tạo nhanh khung test case, xây dựng Postman Collection và bộ chạy Data-Driven. Tuy nhiên, AI vẫn mắc lỗi cô lập dữ liệu (xóa nhầm tài khoản mẫu id=2 ở TC-FR12-27 gây lỗi dây chuyền), nhầm mã xác thực 403 thay vì 401, tự suy đoán endpoint ngoài đặc tả và bỏ sót các biên như mã giảm giá bị tắt, giảm quá 100% hay JWT hết hạn. Do đó, nên dùng AI để tăng tốc tạo khung và mở rộng độ phủ, còn con người phải kiểm soát hợp đồng API, cô lập trạng thái và tự bổ sung các ca bảo mật.

**5.1 AI Critique (200-300 từ)**

Khi kiểm duyệt 120 test case do AI sinh và bổ sung 15 test case mở rộng cho FR-01, FR-09 và FR-12, tôi ghi nhận một số sai sót và thiếu sót đáng chú ý của AI. Thứ nhất, AI mắc lỗi phụ thuộc trạng thái và cô lập dữ liệu: ở TC-FR12-27, AI gửi DELETE /api/admin/users/2 bằng token của test@eshop.com; do hệ thống thiếu kiểm tra RBAC (BUG-13), tài khoản id=2 bị xóa thật, gây lỗi dây chuyền cho các test case đọc hồ sơ TC-FR12-30, 32, 35, 37, 39 phía sau. Thứ hai, AI nhầm lẫn hợp đồng đặc tả: TC-FR09-17 và TC-FR09-25 gọi POST /api/coupon-usage không có trong đặc tả công khai, TC-FR12-08 và TC-FR12-09 kỳ vọng 403 thay vì 401 cho lỗi xác thực JWT, còn TC-FR01-34 chấp nhận cả mã 201 dù đặc tả chỉ định 200 OK. Ngoài ra, AI bỏ sót các biên quan trọng như mã giảm giá bị tắt (is\_active \= 0), giảm vượt 100%, JWT hết hạn (exp) và ký tự đặc biệt ngoài danh sách @\$\!%\*?&.

Nguyên nhân gốc rễ là AI sinh từng test case theo ngữ cảnh cục bộ mà không mô phỏng trạng thái cơ sở dữ liệu dùng chung xuyên suốt bộ kiểm thử, đồng thời dễ suy đoán đường dẫn nội bộ thay vì bám chặt đặc tả chính thức. Từ đó, tôi rút ra nguyên tắc cốt lõi khi cộng tác với AI: AI là trợ lý tăng tốc tạo khung và mở rộng độ phủ, còn con người phải kiểm soát hợp đồng API, cô lập trạng thái dữ liệu và chủ động bổ sung các kịch bản biên cùng bảo mật nghịch đảo.

## **6\. Mandatory Disclosure (paste verbatim)**

*"\[Test cases / script / dataset / report\] was initially generated by \[AI tool name\]; I reviewed and modified \[section X\], added \[edge cases Y, Z\]; \[section W\] was written entirely by me. The detailed AI Audit Report is attached as Appendix A. I confirm I did not use AI to generate any artifact listed in the prohibited category."*

"Bộ 120 test case ban đầu, khung Postman Collection v2.1, bộ Data-Driven, file cấu hình workflow CI/CD và bản nháp tài liệu báo cáo ban đầu được sinh bởi Antigravity (4 hydrogen); tôi đã trực tiếp kiểm duyệt toàn bộ 120 test case (chỉnh sửa 6 test case INVALID và 15 test case INCOMPLETE), bổ sung 15 test case mở rộng (TC-FR01-EXT-01 → 05, TC-FR09-EXT-01 → 05, TC-FR12-EXT-01 → 05); phần sơ đồ kiến trúc, đoạn đánh giá kết luận, 19 GitHub Bug Issues (\#41–\#59), bằng chứng Postman Console X-Student-Id: 23120294 và 2 lượt chạy CI/CD thực tế do chính tôi thực hiện. Báo cáo Kiểm toán AI chi tiết được đính kèm theo Phụ lục A. Tôi cam kết không sử dụng AI để tạo bất kỳ sản phẩm nào thuộc danh mục cấm."

## **Signature**

| Student name (printed): | Lê Chí Hoàng Long |
| :---- | :---- |
| **Student ID:** | 23120294 |
| **Class / Cohort:** | CQ23/31 |
| **Course:** | CS423 / CSC13003 – Software Testing |
| **Instructor:** | TS. Lâm Quang Vũ / TS. Trần Duy Hoàng / ThS. Trần Thị Bích Hạnh / ThS. Trương Phước Lộc / ThS. Hồ Tuấn Thành |
| **Date:** | 05/12/2026 |
| **Signature:** | Lê Chí Hoàng Long |

## **References**

* Kharbach, M. (2026). AI Use Policy Templates for Higher Education. CC BY-NC-SA 4.0.  
* ISTQB Foundation Level Syllabus (latest version).  
* Hardman, P. (2025). A Post-AI Learning Taxonomy.  
* Fuster Rabella, M. (2025). OECD Education Working Paper No. 338\.  
* Perkins, M., Roe, J., & Furze, L. (2025). AI Assessment Scale.  
* Anthropic (2025). Building reliable AI test agents — engineering blog.  
* DeepEval & Promptfoo documentation — testing frameworks for LLM systems.