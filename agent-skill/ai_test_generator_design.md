# Thiết kế & Mã giả Bộ Sinh Test API Tự động bằng AI (G9.5)

- **Sinh viên:** Lê Chí Hoàng Long (`23120294`)
- **Hệ thống mục tiêu (SUT):** EShop (`eshop-sut`, `api_specification.md`)
- **Phạm vi:** Theo HW06 § 7, tài liệu này cung cấp **mã giả (pseudocode)** và **tài liệu tham chiếu kiến trúc** cho bộ sinh test API bằng AI. Phần đóng gói Agent Skill chạy thực tế và video demo YouTube được lược bỏ theo phạm vi đã thống nhất.

> **[HUMAN CHECK REQUIRED] — Sơ đồ Tự vẽ PNG (HW06 § 7 & § 11)**
>
> Theo quy định chống gian lận AI (HW06 § 7 & § 11):
> - [ ] Bạn **BẮT BUỘC tự vẽ sơ đồ kiến trúc** (bằng draw.io, Excalidraw, Lucidchart hoặc vẽ tay) và lưu tại `agent-skill/ai_test_generator_diagram.png`.
> - [ ] **Không được** nộp ảnh PNG do AI tạo ra. Chỉ sử dụng các giai đoạn kiến trúc và sơ đồ Mermaid dưới đây làm tài liệu tham khảo để tự ra quyết định thiết kế khi vẽ.

---

## 1. Tổng quan Kiến trúc (Tham chiếu để Tự vẽ PNG)

```mermaid
flowchart TD
    A["Đầu vào: api_specification.md + MSSV (23120294)"] --> B["Giai đoạn 1: Phân tích Đặc tả & Trích xuất Endpoint"]
    B --> C["Giai đoạn 2: Quy trình Prompt AI 4 Bước Tuần tự"]
    C --> C1["Bước 1: Phân vùng Miền giá trị & BVA"]
    C --> C2["Bước 2: Chuyển đổi Trạng thái"]
    C --> C3["Bước 3: Ma trận Bảo mật (SEC-01..07)"]
    C --> C4["Bước 4: Kiểm tra Schema Phản hồi"]
    C1 & C2 & C3 & C4 --> D["Giai đoạn 3: Cổng Kiểm duyệt & Mở rộng bởi Con người"]
    D --> E["Giai đoạn 4: Xuất Postman Collection & Environment"]
    E --> F["Giai đoạn 5: Chạy Newman & Xuất Báo cáo HTML/Bug"]
```

---

## 2. Mã giả (Pseudocode — `generate_api_tests`)

```python
# Mã giả: Bộ sinh Test API bằng AI cho EShop SUT (HW06 § 7)

function parse_api_spec(spec_markdown_path, readme_path):
    endpoints = extract_endpoints(spec_markdown_path)       # method, path, headers, body schema, expected responses
    security_rules = extract_sec_rules(readme_path)          # SEC-01 .. SEC-07
    state_machines = extract_state_rules(readme_path)        # FR-02 khóa tài khoản, FR-09 C1-C5, FR-10 trạng thái đơn hàng
    return { endpoints, security_rules, state_machines }

function build_step_prompt(api_group, spec_slice, step_name, student_id):
    return format_prompt(
        role="Senior API QA Engineer",
        api_group=api_group,
        technique=step_name,         # Domain Partition | State Transition | Security SEC-01..07 | Schema Validation
        spec=spec_slice,
        mandatory_header=f"X-Student-Id: {student_id}",
        output_columns=[
            "TC_ID", "API_Group", "Generation_Step", "Title", "Endpoint",
            "Auth_Context", "Preconditions", "Request_Headers", "Request_Payload",
            "Expected_Status", "Expected_Response_Schema_And_Assertions", "SEC_Tag",
            "Human_Audit_Status", "Human_Audit_Reasoning", "Human_Corrected_Spec"
        ]
    )

function generate_tests_for_api(api_group, parsed_spec, student_id="23120294"):
    spec_slice = filter_by_api_group(parsed_spec, api_group)
    steps = [
        "Step 1: Domain Partition",
        "Step 2: State Transition",
        "Step 3: Security (SEC-01..07)",
        "Step 4: Schema Validation"
    ]
    all_test_cases = []

    for step in steps:
        prompt = build_step_prompt(api_group, spec_slice, step, student_id)
        batch = invoke_llm(prompt)
        validate_header_present(batch, f"X-Student-Id: {student_id}")
        all_test_cases.extend(batch)

    assert len(all_test_cases) >= 35, f"{api_group} phải có >= 35 test case AI"
    return all_test_cases

function human_audit_gate(test_cases):
    # [HUMAN CHECK REQUIRED] — Không bao giờ tự động hóa!
    # Sinh viên kiểm tra từng TC -> gán VALID / INVALID / INCOMPLETE + Lý do + Spec chỉnh sửa
    # Sinh viên tự viết thêm >= 5 test case mở rộng/API + giải thích Why_AI_Missed
    wait_for_human_review(test_cases)
    return audited_and_extended_cases

function export_to_postman_and_run(audited_cases, student_id="23120294"):
    collection = create_postman_v2_1_collection(
        prerequest_script=f"pm.request.headers.upsert({{ key: 'X-Student-Id', value: '{student_id}' }});",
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
