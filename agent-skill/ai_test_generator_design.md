# AI-Driven API Test Generator — Architecture Design & Pseudocode (G9.5)

- **Student:** Lê Chí Hoàng Long (`23120294`)
- **Target SUT:** EShop (`eshop-sut`, `api_specification.md`)
- **Scope Note:** Per HW06 § 7, this document provides the **design pseudocode** and **architecture reference** for the AI-driven API test generator. Optional reusable Agent Skill packaging and YouTube demo video are omitted as requested.

> **[HUMAN CHECK REQUIRED] — Self-Drawn Diagram (HW06 § 7 & § 11)**
>
> Per HW06 § 7 and § 11 (Anti-AI-Cheat Constraints):
> - [ ] You MUST draw the architecture diagram yourself (e.g., using draw.io, Excalidraw, Lucidchart, or pen-and-paper) and save it as `agent-skill/ai_test_generator_diagram.png`.
> - [ ] **Do NOT** submit an AI-generated PNG diagram. Use the architecture stages and Mermaid reference below only as design notes for your own drawing decisions.

---

## 1. Architecture Overview (Reference for Self-Drawn Diagram)

```mermaid
flowchart TD
    A["Input: api_specification.md + Student ID (23120294)"] --> B["Stage 1: Spec Parser & Endpoint Extractor"]
    B --> C["Stage 2: 4-Step Iterative AI Prompt Pipeline"]
    C --> C1["Step 1: Domain Partitions & BVA"]
    C --> C2["Step 2: State Transitions"]
    C --> C3["Step 3: Security Matrix (SEC-01..07)"]
    C --> C4["Step 4: Response Schema Validation"]
    C1 & C2 & C3 & C4 --> D["Stage 3: Human Audit & Extension Gate"]
    D --> E["Stage 4: Postman Collection & Env Exporter"]
    E --> F["Stage 5: Newman Runner & HTML/Bug Reporter"]
```

---

## 2. Pseudocode (`generate_api_tests`)

```python
# Pseudocode: AI-Driven API Test Generator for EShop SUT (HW06 § 7)

function parse_api_spec(spec_markdown_path, readme_path):
    endpoints = extract_endpoints(spec_markdown_path)       # method, path, headers, body schema, expected responses
    security_rules = extract_sec_rules(readme_path)          # SEC-01 .. SEC-07
    state_machines = extract_state_rules(readme_path)        # FR-02 lockout, FR-09 C1-C5, FR-10 order states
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

    assert len(all_test_cases) >= 35, f"{api_group} must have >= 35 AI test cases"
    return all_test_cases

function human_audit_gate(test_cases):
    # [HUMAN CHECK REQUIRED] — Never automated!
    # Student inspects each TC -> sets VALID / INVALID / INCOMPLETE + Reasoning + Corrected Spec
    # Student authors >= 5 extended TCs per API + Why_AI_Missed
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
