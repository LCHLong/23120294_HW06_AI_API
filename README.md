# HW06 – API Testing (`23120294` — Lê Chí Hoàng Long)

- **Student:** Lê Chí Hoàng Long (`23120294`)
- **System Under Test (SUT):** EShop (`https://github.com/ttbhanh/eshop-sut`)
- **Assigned APIs:** `FR-01` (Account registration), `FR-09` (Discount coupons), `FR-12` (Access control)
- **Public GitHub Repository:** `[HUMAN CHECK REQUIRED: Add your public GitHub repository URL here]`

---

## Test Summary Report (HW06 § 14)

| Metric | Value | Notes |
|---|---|---|
| **Number of APIs** | `3` | `FR-01` (Pool A), `FR-09` (Pool B), `FR-12` (Pool C) |
| **AI Test Cases Generated** | `120` | `40` per API (`>= 35` required) |
| **Human Extended Test Cases Added** | `0 / 15` *(Pending Human Check)* | `[HUMAN CHECK REQUIRED]`: Add `>= 5` per API (`TC-*-EXT-01..05`) |
| **Newman Requests Executed (Main Suite)** | `165` | Includes setup/teardown chain requests (`183` assertions) |
| **Newman Assertions Passed** | `98` | Plus `10 / 11` passed in Data-Driven suite (`3` iterations) |
| **Newman Assertions Failed** | `85` | Plus `1 / 11` failed in Data-Driven suite (`BUG-06`) |
| **Genuine Bugs Discovered** | `19` | `BUG-01` .. `BUG-19` documented in `reports/bug_report.md` |

---

## Assessment Template (`[HUMAN CHECK REQUIRED]` — HW06 § 15)

| No. | Criteria | Grade | Self-Assessed Grade |
|---|---|---|---|
| 1 | API 1 (`FR-01`) — full pipeline (generate + audit + extend + execute + bugs) | 30 | *(Pending Human Check)* |
| 2 | API 2 (`FR-09`) — full pipeline (same criteria) | 30 | *(Pending Human Check)* |
| 3 | API 3 (`FR-12`) — full pipeline (same criteria) | 30 | *(Pending Human Check)* |
| 4 | Agent Skills (AI-driven test generator) | 10 | *(Pending Human Check)* |
| | **Total** | **100** | *(Pending Human Check)* |

---

## Deliverable Directory Structure

- `test-cases/`: `FR-01_test_cases.md`, `FR-09_test_cases.md`, `FR-12_test_cases.md`, `test_cases_summary.md`, `HW06_23120294_TestCases.xlsx`
- `postman/`: `HW06_23120294_EShop_API_Collection.json`, `HW06_23120294_Local.postman_environment.json`, `HW06_23120294_DataDriven_Collection.json`, `data/data_driven.json`
- `reports/`: `HW06_23120294_Main_Report.md` (+ `.pdf`), `ai_audit_report.md` (+ `.pdf`), `bug_report.md`, `cicd_report.md`, `newman_report.html`, `newman_datadriven_report.html`, `newman_results.json`, `git_commit_log.txt`
- `agent-skill/`: `ai_test_generator_design.md` *(place self-drawn `ai_test_generator_diagram.png` here)*
- `.github/workflows/`: `api-tests.yml`

---

## Moodle Packaging (`[HUMAN CHECK REQUIRED]`)

After completing all `[HUMAN CHECK REQUIRED]` items, package the deliverables into:
`23120294_HW06_AI_API_<SelfAssessedGrade>.zip` (where `<SelfAssessedGrade>` is a 3-digit number in `[000, 100]`, e.g., `23120294_HW06_AI_API_090.zip`).
