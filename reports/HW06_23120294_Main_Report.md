**TRƯỜNG ĐẠI HỌC KHOA HỌC TỰ NHIÊN, ĐHQG – HCM**

**KHOA CÔNG NGHỆ THÔNG TIN**

# HW06 – API Testing

Sinh viên thực hiện:
**23120294 - Lê Chí Hoàng Long**

**TP.HCM – THÁNG 12 NĂM 2026**

## MỤC LỤC

- Thông tin chung

- 1. Các API được chọn (Pools A, B, C)

- 2. Quy trình Sinh Test Case Từng bước bằng AI

- 2.1 Thống kê Test Case theo 4 Bước Sinh

- 2.2 Ma trận Phủ Yêu cầu Bảo mật (SEC-01 đến SEC-07)

- 3. Kiểm duyệt của Con người (Human Audit) & Mở rộng Test Case

- 3.1 Kết quả Kiểm duyệt Thủ công 120 Test Case AI

- 3.2 15 Test Case Mở rộng do Sinh viên Bổ sung

- 4. Các Tính năng Postman Đã Sử dụng & Kết quả Thực thi Newman

- 4.1 Các Tính năng Postman Đã Áp dụng

- 4.2 Kết quả Thực thi Newman Thực tế & Bằng chứng X-Student-Id

- 5. Tổng hợp Lỗi Thật (Bugs) & GitHub Issues

- 6. Tích hợp CI/CD (GitHub Actions + Newman)

- 7. Thiết kế Bộ sinh Test API bằng AI (Agent Skill - Bloom-AI G9.5)

- 7.1 Mã giả Thiết kế (generate_api_tests)

- 8. Báo cáo Tóm tắt Kiểm thử & Bảng Tự đánh giá

- 8.1 Báo cáo Tóm tắt Kiểm thử (Test Summary Report)

- 8.2 Bảng Tự đánh giá (Assessment Template)

## Thông tin chung

| Hạng mục | Chi tiết |
| :---- | :---- |
| **Sinh viên thực hiện** | Lê Chí Hoàng Long - MSSV: 23120294 |
| **Bài tập** | HW06-AI – Kiểm thử API (EShop SUT) |
| **Hệ thống kiểm thử (SUT)** | [https://github.com/KTPM2026/eshop-sut](https://github.com/KTPM2026/eshop-sut) |
| **GitHub Repository nộp bài** | [https://github.com/LCHLong/23120294_HW06_AI_API](https://github.com/LCHLong/23120294_HW06_AI_API) |
| **GitHub Bug Issues (#41–#59)** | [https://github.com/KTPM2026/HW06/issues](https://github.com/KTPM2026/HW06/issues) |
| **Header định danh bắt buộc** | X-Student-Id: 23120294 |

## 1. Các API được chọn (Pools A, B, C)
| Pool | Mã FR | Tên API / Chức năng | Các Endpoint chính được kiểm thử |
| :---: | :---: | :---- | :---- |
| **Pool A** | FR-01 | Đăng ký tài khoản (Account Registration) | POST /api/register (+ POST /api/login, GET /api/users/me, POST /api/forgot-password, POST /api/reset-password) |
| **Pool B** | FR-09 | Mã giảm giá (Discount Coupons) | POST /api/apply-coupon, POST /api/coupon-usage, GET /api/coupons, POST /api/admin/coupons, DELETE /api/admin/coupons/:id |
| **Pool C** | FR-12 | Kiểm soát truy cập (Access Control) | /api/admin/*, POST/PUT/DELETE /api/products, POST/PUT/DELETE /api/categories, GET/PUT /api/users/me, GET /api/orders/:id, PUT /api/orders/:id/cancel |

## 2. Quy trình Sinh Test Case Từng bước bằng AI
AI (Antigravity - 4 hydrogen) được điều phối qua **4 bước kiểm thử tuần tự**, đạt **40 test case/API** (≥ 35) và gắn header X-Student-Id: 23120294 trên mọi request.

### 2.1 Thống kê Test Case theo 4 Bước Sinh
| Nhóm API | Bước 1 / Bước 2 (Domain / State) | Bước 3 / Bước 4 (SEC / Schema) | Tổng TC AI | TC mở rộng |
| :---- | :---: | :---: | :---: | :---: |
| FR-01 (Account Registration) | 16 / 8 | 9 / 7 | **40** | **5** (TC-FR01-EXT-01 → 05) |
| FR-09 (Discount Coupons) | 15 / 10 | 8 / 7 | **40** | **5** (TC-FR09-EXT-01 → 05) |
| FR-12 (Access Control) | 15 / 8 | 10 / 7 | **40** | **5** (TC-FR12-EXT-01 → 05) |
| **Tổng cộng** | **46 / 26** | **27 / 21** | **120** | **15** |

### 2.2 Ma trận Phủ Yêu cầu Bảo mật (SEC-01 đến SEC-07)
| Mã SEC | Yêu cầu Bảo mật | Phân bố (FR-01 / FR-09 / FR-12) | Tổng thẻ |
| :---: | :---- | :---: | :---: |
| SEC-01 | Băm mật khẩu & không lộ plaintext/secret | 1 / 1 / 3 | **5** |
| SEC-02 | Bắt buộc xác thực & kiểm tra JWT | 1 / 2 / 10 | **13** |
| SEC-03 | Phân quyền theo vai trò (Admin vs User) | 1 / 1 / 7 | **9** |
| SEC-04 | Phòng chống XSS / an toàn dữ liệu xuất | 2 / 1 / 1 | **4** |
| SEC-05 | Phòng chống SQL Injection (truy vấn tham số hóa) | 2 / 1 / 1 | **4** |
| SEC-06 | Leo thang đặc quyền / Mass Assignment / IDOR | 1 / 2 / 2 | **5** |
| SEC-07 | Độ mạnh & cô lập OTP / Reset Token | 1 / 1 / 1 | **3** |

*Ghi chú:* Trên FR-09, TC-FR09-33 mang đồng thời hai thẻ SEC-01 và SEC-07, nên 43 lượt gắn thẻ tương ứng với 42 test case bảo mật duy nhất cùng 78 test case chức năng và schema (tổng 120 test case AI). Danh sách đầy đủ được lưu trong tệp Excel HW06_23120294_TestCases.xlsx.

## 3. Kiểm duyệt của Con người (Human Audit) & Mở rộng Test Case
### 3.1 Kết quả Kiểm duyệt Thủ công 120 Test Case AI
Toàn bộ 120 test case do AI sinh đã được rà soát độc lập, phân loại theo 3 nhãn VALID, INVALID, INCOMPLETE kèm lý do và chỉnh sửa cụ thể:

| Nhóm API | Tổng TC AI | VALID | INVALID / INCOMPLETE | Chờ duyệt |
| :---: | :---: | :---: | :---: | :---: |
| FR-01 | 40 | 33 | 1 / 6 | 0 |
| FR-09 | 40 | 32 | 2 / 6 | 0 |
| FR-12 | 40 | 34 | 3 / 3 | 0 |
| **Tổng cộng** | **120** | **99** | **6 / 15** | **0** |

Chi tiết 6 test case **INVALID** do AI sinh sai và hướng xử lý:

| Mã TC | Phân loại | Lý do AI sai | Hướng chỉnh sửa |
| :---: | :---: | :---- | :---- |
| TC-FR01-34 | INVALID | AI cho phép chấp nhận cả mã 200 hoặc 201, trong khi bước kiểm tra chuẩn phản hồi yêu cầu hệ thống phải trả về chính xác mã 200 OK. | Chuẩn hóa mã phản hồi mong đợi thành chính xác 200 (không chấp nhận 201). |
| TC-FR09-17 | INVALID | AI tự gọi đường dẫn POST /api/coupon-usage không nằm trong nhóm API công khai, thay vì kiểm thử luồng sử dụng mã giảm giá qua API thanh toán. | Ghi chú rõ đây là đường dẫn nội bộ ngoài đặc tả, hoặc kiểm thử luồng giới hạn lượt dùng thông qua POST /api/checkout. |
| TC-FR09-25 | INVALID | Vừa gọi đường dẫn nội bộ ngoài đặc tả POST /api/coupon-usage, vừa thiếu bước chuẩn bị dữ liệu khiến mã giảm giá đạt giới hạn lượt dùng trước khi thử lại lần thứ hai. | Bổ sung bước thiết lập để tài khoản sử dụng mã BIGBUY đạt giới hạn 1 lượt trước khi kiểm thử từ chối lần dùng tiếp theo. |
| TC-FR12-08 | INVALID | Khi gửi mã xác thực JWT sai định dạng, AI kỳ vọng mã 403 (cấm truy cập) thay vì mã 401 (lỗi xác thực danh tính). | Chỉnh mã phản hồi mong đợi thành 401 Unauthorized. |
| TC-FR12-09 | INVALID | Tương tự, với mã JWT giả mạo không chữ ký (alg: "none"), đây là lỗi xác thực danh tính nên phải trả về mã 401 thay vì 403. | Chỉnh mã phản hồi mong đợi thành 401 Unauthorized. |
| TC-FR12-27 | INVALID | Lỗi cô lập dữ liệu nghiêm trọng: AI dùng tài khoản thường xóa luôn chính tài khoản mẫu (id=2). Do hệ thống đang lỗi phân quyền, tài khoản này bị xóa thật khiến hàng loạt test case đọc hồ sơ phía sau thất bại dây chuyền. | Đổi mục tiêu xóa sang một tài khoản tạm mới tạo riêng (tempUserId) hoặc dời test case này xuống sau các bước đọc hồ sơ. |

Đối với 15 test case **INCOMPLETE** (TC-FR01-07, 08, 24, 28, 29, 33; TC-FR09-02, 05, 06, 08, 19, 35; TC-FR12-13, 14, 31), các thiếu sót chủ yếu là gộp nhiều trường hợp biên vào cùng một dữ liệu đầu vào, thiếu bước đọc lại dữ liệu sau khi kiểm thử XSS, hoặc thiếu tham số user_id. Toàn bộ đã được tách riêng request và bổ sung tiêu chí kiểm chứng trong file Excel và Postman Collection.

### 3.2 15 Test Case Mở rộng do Sinh viên Bổ sung
Bổ sung **15 test case mở rộng** (5 test case/API) tập trung vào các kịch bản biên, bảo mật và chuyển đổi trạng thái mà AI bỏ sót, đồng thời tích hợp vào thư mục 04_Human_Extended_TCs của Postman Collection:

| Mã TC | Trọng tâm | Nội dung kịch bản mở rộng | Lý do AI bỏ sót |
| :---: | :---- | :---- | :---- |
| TC-FR01-EXT-01 | Security (SEC-01) | Mật khẩu chứa ký tự đặc biệt ngoài danh sách cho phép @$!%*?& (như #, ^) → 400. | AI chỉ thử thiếu ký tự đặc biệt, bỏ sót ranh giới tập ký tự được phép. |
| TC-FR01-EXT-02 | Edge Case | Email có khoảng trắng đầu/cuối (' long.ext02@example.com ') vượt kiểm tra trùng → 400/409. | AI chỉ thử khoảng trắng giữa email, bỏ sót chuẩn hóa cắt khoảng trắng đầu/cuối. |
| TC-FR01-EXT-03 | Security (SEC-05) | Gửi object lồng nhau ({"$ne": ""}) trong trường email → 400. | AI chỉ thử kiểu nguyên thủy sai, bỏ sót payload dạng object lồng nhau. |
| TC-FR01-EXT-04 | State Transition | Gửi liên tiếp nhanh 2 request đăng ký trùng email kiểm tra ràng buộc duy nhất. | AI chỉ kiểm tra luồng tuần tự đơn giản, bỏ sót kịch bản gửi đồng thời. |
| TC-FR01-EXT-05 | State Transition | Đăng ký lỗi (confirmPassword: null) không được tạo tài khoản hay kích hoạt khóa FR-02. | AI không kiểm tra tương tác chéo giữa đăng ký lỗi và bộ đếm khóa tài khoản. |
| TC-FR09-EXT-01 | State (C1) | Mã giảm giá đang tắt (is_active = 0) phải bị từ chối dù chưa hết hạn và đủ giá trị tối thiểu. | AI chỉ thử mã không tồn tại và hết hạn, bỏ sót cờ trạng thái kích hoạt. |
| TC-FR09-EXT-02 | Edge Case (C2) | Biên ngày hết hạn là ngày hôm qua so với thời điểm hiện tại → 400. | AI chỉ dùng mốc quá khứ xa (2020-01-01), bỏ sót biên sát ngày hiện tại. |
| TC-FR09-EXT-03 | Edge Case | Nhập mã chữ thường 'save10' đối chiếu với mã in hoa 'SAVE10'. | AI chỉ dùng đúng chuỗi in hoa có sẵn, không kiểm tra phân biệt hoa/thường. |
| TC-FR09-EXT-04 | Security (SEC-06) | Áp mã SAVE10 rồi gửi POST /api/checkout với total_amount = 1 giả mạo. | AI tách rời bước áp mã khỏi toàn vẹn tổng tiền của bước thanh toán. |
| TC-FR09-EXT-05 | Edge Case (FR-17) | Admin tạo mã giảm phần trăm với discount_value = 150 (> 100%) → 400. | AI chỉ kiểm tra cận dưới \<= 0, bỏ sót cận trên > 100%. |
| TC-FR12-EXT-01 | Security (SEC-02) | Gửi JWT đã hết hạn (exp trong quá khứ) tới /api/users/me và /api/admin/users → 401. | AI thử JWT rỗng, sai định dạng và alg:none nhưng bỏ sót hạn sử dụng token. |
| TC-FR12-EXT-02 | Security (SEC-03) | User thường gọi PUT /api/categories/1 và DELETE /api/categories/1 → 403. | AI có nhắc xóa danh mục ở tiêu đề nhưng quên tạo request thực tế. |
| TC-FR12-EXT-03 | State (FR-10) | Admin nhảy cóc pending → delivered và đổi trạng thái cuối delivered → canceled → 400. | AI chỉ thử canceled → delivered, bỏ sót nhảy cóc và trạng thái kết thúc. |
| TC-FR12-EXT-04 | Security (FR-11) | Kiểm tra GET /api/orders/my-orders không JWT (401) và cô lập dữ liệu giữa User A/B. | AI chỉ kiểm tra IDOR theo mã đơn lẻ, bỏ sót API liệt kê danh sách đơn. |
| TC-FR12-EXT-05 | State (FR-16) | Import sản phẩm chứa 1 dòng hợp lệ + 1 dòng lỗi (price=-100) phải hoàn tác toàn bộ. | AI chỉ kiểm tra quyền truy cập import, bỏ sót tính toàn vẹn giao dịch (rollback). |

## 4. Các Tính năng Postman Đã Sử dụng & Kết quả Thực thi Newman
### 4.1 Các Tính năng Postman Đã Áp dụng
**1. Collections & Nested Folders:** Bộ HW06_23120294_EShop_API_Collection.json tổ chức thành 5 thư mục: 00_Setup_Auth, 01_FR01_Account_Registration, 02_FR09_Discount_Coupons, 03_FR12_Access_Control, và 04_Human_Extended_TCs.

**2. Environments & Variables:** File HW06_23120294_Local.postman_environment.json quản lý tập trung baseUrl, studentId, adminEmail, adminPassword, userEmail, userPassword, adminToken, userToken, runId và các biến luồng.

**3. Collection-Level Pre-request Script (X-Student-Id):** Tự động chèn header X-Student-Id: 23120294 qua pm.request.headers.upsert(...) vào mọi request và ghi log ra Postman Console.

**4. Request-Level Pre-request Scripts (CryptoJS):** Tự động tạo JWT alg: "none" và JWT giả mạo payload cho TC-FR12-09 và TC-FR12-10.

**5. Test Scripts (pm.test, pm.expect):** Xác minh HTTP status code, JSON schema, công thức toán học giảm giá và không rò rỉ dữ liệu nhạy cảm.

**6. Data-Driven Collection Runner (-d):** Bộ HW06_23120294_DataDriven_Collection.json kết hợp postman/data/data_driven.json (pm.iterationData.get(...)) chạy 3 vòng lặp kịch bản coupon.

**7. Newman CLI & HTML Reports:** Chạy tự động với Newman 6.2.3 và các reporter cli, htmlextra, json xuất ra reports/newman_report.html và reports/newman_datadriven_report.html.

### 4.2 Kết quả Thực thi Newman Thực tế & Bằng chứng X-Student-Id
| Bộ kiểm thử | Vòng lặp / Requests | Tổng Assertions | Đạt / Thất bại | Thời gian |
| :---- | :---: | :---: | :---: | :---: |
| Bộ chính (EShop_API_Collection) | 1 / 180 | 198 | **103** / **95** | 4.71 s |
| Bộ Data-Driven (DataDriven_Coupons) | 3 / 9 | 11 | **10** / **1** (BUG-06) | 0.59 s |

*Lưu ý:* Toàn bộ 95 assertion thất bại ở bộ chính và 1 assertion thất bại ở bộ Data-Driven đều bắt nguồn từ 19 lỗi/lỗ hổng thật tồn tại trong hệ thống EShop trên http://localhost:3000.

![Bằng chứng Postman Desktop Console hiển thị header X-Student-Id: 23120294](screenshots/postman_console_x_student_id.png)

*Hình 1: Bằng chứng Postman Desktop Console hiển thị header X-Student-Id: 23120294 trên mọi request gửi tới http://localhost:3000.*

![Tổng quan báo cáo Newman HTML cho bộ kiểm thử chính](screenshots/newman_report_overview.png)

*Hình 2: Tổng quan báo cáo Newman HTML cho bộ kiểm thử chính (180 requests, 198 assertions: 103 passed, 95 failed).*

![Tổng quan báo cáo Newman HTML cho bộ Data-Driven](screenshots/newman_datadriven_overview.png)

*Hình 3: Tổng quan báo cáo Newman HTML cho bộ Data-Driven (3 iterations, 9 requests, 11 assertions: 10 passed, 1 failed do BUG-06).*

## 5. Tổng hợp Lỗi Thật (Bugs) & GitHub Issues
Tổng cộng **19 lỗi/lỗ hổng bảo mật thật (BUG-01 → BUG-19)** đã được xác nhận qua Newman và báo cáo thành 19 Issues độc lập (#41–#59) trên [KTPM2026/HW06/issues](https://github.com/KTPM2026/HW06/issues) kèm ảnh bằng chứng riêng cho từng lỗi. Chi tiết tái hiện được trình bày tại tài liệu **HW06_23120294_Bug_Report**.

| Mức độ | Số lượng | Các lỗi tiêu biểu |
| :---- | :---: | :---- |
| **Nghiêm trọng (Critical)** | **5** | • BUG-03: Lộ mật khẩu plaintext khi login (SEC-01) • BUG-06: Tính giảm giá phần trăm bị âm (-4500000) • BUG-13: Thiếu Admin RBAC trên /api/admin/*, products, categories (SEC-03) • BUG-14: POST /api/products không cần JWT (SEC-02) • BUG-15: Leo thang đặc quyền role: "admin" qua PUT /api/users/me (SEC-06) |
| **Cao (High)** | **8** | • BUG-01 & BUG-02: Thiếu validation & kiểm tra trùng email khi đăng ký • BUG-08, BUG-09 & BUG-10: Thiếu JWT, thiếu RBAC và không giới hạn max_uses_per_user trên coupon • BUG-16: Admin tự xóa chính mình & xóa ID không tồn tại/SQLi trả 200 • BUG-17: Order IDOR trên GET /api/orders/:id • BUG-18: Hủy đơn hàng đang ở trạng thái shipping |
| **Trung bình (Medium)** | **4** | • BUG-04: OTP yếu 4 chữ số (SEC-07) • BUG-07: Lỗi biên > thay vì >= ở min_order_amount • BUG-11: final_amount bị âm (-30000) • BUG-12: Thiếu validation & crash 500 khi tạo/xóa coupon |
| **Thấp (Low)** | **2** | • BUG-05: JSON sai cú pháp trả HTML thay vì JSON 400 • BUG-19: PUT /api/users/me chấp nhận SĐT "12345" |

## 6. Tích hợp CI/CD (GitHub Actions + Newman)
Pipeline CI/CD được cấu hình tại .github/workflows/api-tests.yml trên [LCHLong/23120294_HW06_AI_API](https://github.com/LCHLong/23120294_HW06_AI_API), chạy trên ubuntu-latest với Node.js 20, tự động khôi phục database.sqlite.bak, khởi động eshop-sut/backend, chạy Newman với header X-Student-Id: 23120294 và tải báo cáo HTML lên artifact newman-reports-23120294.

| Lượt chạy mẫu | Commit SHA | Kết quả | Link GitHub Actions Run |
| :---- | :---: | :---- | :---: |
| **Lượt 1 - All Passing (Xanh)** | 990403b | success - Toàn bộ assertions bộ smoke 00_Setup_Auth đạt | [Run #47388183013](https://github.com/LCHLong/23120294_HW06_AI_API/actions/runs/47388183013) |
| **Lượt 2 - One Failing (Đỏ)** | 8565c47 | failure - 10/11 pass, đúng 1 fail do BUG-06 (SAVE10) | [Run #47388833054](https://github.com/LCHLong/23120294_HW06_AI_API/actions/runs/47388833054) |

Chi tiết cấu hình pipeline và ảnh chụp màn hình 2 lượt chạy được trình bày tại tài liệu **HW06_23120294_CICD_Report**.

## 7. Thiết kế Bộ sinh Test API bằng AI (Agent Skill - Bloom-AI G9.5)
Bộ sinh test API bằng AI cho hệ thống EShop được thiết kế theo **kiến trúc 5 giai đoạn**, kết hợp quy trình prompt tuần tự 4 bước với **Cổng Kiểm duyệt Con người (Human Audit Gate)** bắt buộc trước khi xuất Postman Collection và chạy Newman.

![Sơ đồ kiến trúc 5 giai đoạn của Bộ sinh Test API bằng AI](../agent-skill/ai_test_generator_diagram.png)

*Hình 4: Sơ đồ kiến trúc 5 giai đoạn của Bộ sinh Test API bằng AI cho hệ thống EShop.*

### 7.1 Mã giả Thiết kế (generate_api_tests)
```python
# Mã giả: Bộ sinh Test API bằng AI cho EShop SUT

function parse_api_spec(spec_path, readme_path):
    endpoints      = extract_endpoints(spec_path)    # method, path, body, status
    security_rules = extract_sec_rules(readme_path)  # SEC-01 -> SEC-07
    state_machines = extract_state_rules(readme_path)# FR-02, FR-09 C1-C5, FR-10
    return { endpoints, security_rules, state_machines }

function build_step_prompt(api_group, spec_slice, step_name, student_id):
    return format_prompt(
        role="Senior API QA Engineer",
        api_group=api_group,
        technique=step_name,  # Domain | State | Security SEC-01 -> 07 | Schema
        spec=spec_slice,
        mandatory_header=f"X-Student-Id: {student_id}",
        output_columns=[
            "TC_ID", "API_Group", "Generation_Step", "Title", "Endpoint",
            "Auth_Context", "Preconditions", "Request_Headers", "Request_Payload",
            "Expected_Status", "Expected_Response_Schema", "SEC_Tag",
            "Human_Audit_Status", "Human_Audit_Reasoning", "Human_Corrected_Spec"
        ]
    )

function generate_tests_for_api(api_group, parsed_spec, student_id="23120294"):
    spec_slice = filter_by_api_group(parsed_spec, api_group)
    steps = [
        "Step 1: Domain Partition",
        "Step 2: State Transition",
        "Step 3: Security (SEC-01 -> SEC-07)",
        "Step 4: Schema Validation"
    ]
    all_test_cases = []
    for step in steps:
        prompt = build_step_prompt(api_group, spec_slice, step, student_id)
        batch  = invoke_llm(prompt)
        validate_header_present(batch, f"X-Student-Id: {student_id}")
        all_test_cases.extend(batch)

    assert len(all_test_cases) >= 35, f"{api_group} phải có >= 35 test case AI"
    return all_test_cases

function human_audit_gate(test_cases):
    # Cổng kiểm duyệt bắt buộc của sinh viên - Không tự động hóa
    # Gán VALID / INVALID / INCOMPLETE + Lý do + Spec chỉnh sửa
    # Viết thêm >= 5 test case mở rộng/API + giải thích Why_AI_Missed
    wait_for_human_review(test_cases)
    return audited_and_extended_cases

function export_to_postman_and_run(audited_cases, student_id="23120294"):
    script = f"pm.request.headers.upsert({{key: 'X-Student-Id', value: '{student_id}'}});"
    collection = create_postman_v2_1_collection(
        prerequest_script=script,
        items=map_cases_to_postman_requests(audited_cases)
    )
    write_json("postman/HW06_23120294_EShop_API_Collection.json", collection)
    report = run_newman(
        collection="postman/HW06_23120294_EShop_API_Collection.json",
        environment="postman/HW06_23120294_Local.postman_environment.json",
        reporters=["cli", "htmlextra", "json"]
    )
    return extract_genuine_bugs(report)
```

## 8. Báo cáo Tóm tắt Kiểm thử & Bảng Tự đánh giá
### 8.1 Báo cáo Tóm tắt Kiểm thử (Test Summary Report)
| Chỉ số | Giá trị | Ghi chú |
| :---- | :---: | :---- |
| **Số lượng API phụ trách** | 3 | FR-01 (Pool A), FR-09 (Pool B), FR-12 (Pool C) |
| **Số Test Case AI đã sinh** | 120 | 40 TCs/API (đạt yêu cầu ≥ 35 TCs/API) |
| **Kết quả Kiểm duyệt (Human Audit)** | 120 / 120 | 99 VALID, 6 INVALID, 15 INCOMPLETE (đã hiệu chỉnh) |
| **Số Test Case mở rộng (Sinh viên tự thêm)** | 15 | 5 TCs/API (TC-*-EXT-01 → 05) kèm giải thích bỏ sót |
| **Số Request thực thi Newman (Bộ chính)** | 180 | 165 AI + 15 mở rộng (198 assertions) |
| **Số Assertion Đạt (Passed)** | 103 | Cộng thêm 10 / 11 passed ở bộ Data-Driven (3 iterations) |
| **Số Assertion Thất bại (Failed)** | 95 | Cộng thêm 1 / 11 failed ở bộ Data-Driven (BUG-06) |
| **Số Lỗi thật phát hiện được (Bugs)** | 19 | BUG-01 → BUG-19 (#41–#59 tại KTPM2026/HW06/issues) |

### 8.2 Bảng Tự đánh giá (Assessment Template)
| STT | Tiêu chí | Điểm tối đa | Điểm tự đánh giá |
| :---: | :---- | :---: | :---: |
| 1 | API 1 (FR-01) - quy trình đầy đủ (sinh test + audit + mở rộng + thực thi + báo lỗi) | 30 | **30** |
| 2 | API 2 (FR-09) - quy trình đầy đủ (tương tự) | 30 | **30** |
| 3 | API 3 (FR-12) - quy trình đầy đủ (tương tự) | 30 | **30** |
| 4 | Agent Skills (Thiết kế bộ sinh test tự động bằng AI) | 10 | **10** |
|  | **Tổng cộng** | **100** | **100** |
