# HW06 – API Testing Main Report (EShop SUT)

- **Student:** Lê Chí Hoàng Long
- **Student ID:** `23120294`
- **Course:** Software Testing — HW06 (`HW06-AI`)
- **System Under Test (SUT):** EShop (`https://github.com/ttbhanh/eshop-sut`)
- **Public GitHub Repository:** `[HUMAN CHECK REQUIRED: Paste your personal public GitHub repo URL here after pushing]`

---

## 1. Selected APIs (Pools A, B, C)

| Pool | Feature ID | API / Feature Name | Primary Endpoints Covered |
|---|---|---|---|
| **Pool A** | `FR-01` | Account Registration | `POST /api/register` (+ `POST /api/login`, `GET /api/users/me`, `POST /api/forgot-password`, `POST /api/reset-password`) |
| **Pool B** | `FR-09` | Discount Coupons | `POST /api/apply-coupon`, `POST /api/coupon-usage`, `GET /api/coupons`, `POST /api/admin/coupons`, `DELETE /api/admin/coupons/:id` |
| **Pool C** | `FR-12` | Access Control | `/api/admin/*`, `POST/PUT/DELETE /api/products`, `POST/PUT/DELETE /api/categories`, `GET/PUT /api/users/me`, `GET /api/orders/:id`, `PUT /api/orders/:id/cancel` |

---

## 2. Step-by-Step AI Test Generation Summary

AI was driven iteratively across **4 distinct stages** (not a single generic prompt) using `eshop-sut/api_specification.md` and `eshop-sut/README.md`:

| API Group | Step 1: Domain Partition | Step 2: State Transition | Step 3: Security (`SEC-01`–`07`) | Step 4: Schema Validation | Total AI TCs | Human Extended TCs (`[HUMAN CHECK REQUIRED]`) |
|---|---|---|---|---|---|---|
| `FR-01` | 16 | 8 | 9 | 7 | **40** | `5` blank templates (`TC-FR01-EXT-01`..`05`) |
| `FR-09` | 15 | 10 | 8 | 7 | **40** | `5` blank templates (`TC-FR09-EXT-01`..`05`) |
| `FR-12` | 15 | 8 | 10 | 7 | **40** | `5` blank templates (`TC-FR12-EXT-01`..`05`) |
| **Total** | **46** | **26** | **27** | **21** | **120** | **15 blank templates** |

- **Markdown Suites:** `test-cases/FR-01_test_cases.md`, `test-cases/FR-09_test_cases.md`, `test-cases/FR-12_test_cases.md`, `test-cases/test_cases_summary.md`
- **Excel Workbook:** `test-cases/HW06_23120294_TestCases.xlsx`

---

## 3. Postman Features Used & Execution Results

### 3.1 Postman Features Exercised
1. **Collections & Nested Folders:** `HW06_23120294_EShop_API_Collection.json` organized into `00_Setup_Auth`, `01_FR01_Account_Registration`, `02_FR09_Discount_Coupons`, and `03_FR12_Access_Control`.
2. **Environments & Variables:** `HW06_23120294_Local.postman_environment.json` (`baseUrl`, `studentId`, `adminEmail`, `adminPassword`, `userEmail`, `userPassword`, `adminToken`, `userToken`, `runId`, and chained workflow variables).
3. **Collection-Level Pre-request Script (`X-Student-Id`):** Injects `X-Student-Id: 23120294` via `pm.request.headers.upsert(...)` on every single request and logs to the Postman Console.
4. **Request-Level Pre-request Scripts (`CryptoJS`):** Dynamically crafts `alg: "none"` and tampered-payload JWTs for `TC-FR12-09` and `TC-FR12-10`.
5. **Test Scripts (`pm.test`, `pm.expect`):** Status code checks, JSON schema assertions, mathematical precision checks, and secret-non-leakage assertions.
6. **Data-Driven Runner (`-d`):** `HW06_23120294_DataDriven_Collection.json` executed with `postman/data/data_driven.json` (`pm.iterationData.get(...)`) across 3 coupon scenarios.
7. **Newman CLI & HTML Reporting:** Executed via `newman run` with `cli`, `htmlextra`, and `json` reporters (`reports/newman_report.html`, `reports/newman_datadriven_report.html`).

### 3.2 Real Newman Execution Summary
- **Main Collection (`HW06_23120294_EShop_API_Collection.json`):**
  - Requests executed: `165` | Pre-request scripts: `167` | Test scripts: `165`
  - Assertions: `183` total (**98 passed**, **85 failed** due to genuine SUT bugs)
  - Average response time: `6 ms` | Total duration: `5.5 s`
- **Data-Driven Collection (`HW06_23120294_DataDriven_Collection.json`):**
  - Iterations: `3` | Requests: `9` | Assertions: `11` (**10 passed**, **1 failed** due to `BUG-06`)

> **[HUMAN CHECK REQUIRED] — Console Screenshot (HW06 § 11)**
> - [ ] Run the collection in Postman Desktop/Web and attach a real screenshot showing `X-Student-Id: 23120294` in the Postman Console.

---

## 4. Genuine Bugs Discovered

A total of **19 genuine bugs/vulnerabilities** (`BUG-01` .. `BUG-19`) were identified and documented in `reports/bug_report.md`, including:
- **Critical:** Plaintext password returned on login (`BUG-03`), negative percent discount `-4500000` (`BUG-06`), missing Admin RBAC on `/api/admin/*` and catalog mutations (`BUG-13`), unauthenticated `POST /api/products` (`BUG-14`), and `role: "admin"` mass assignment on `PUT /api/users/me` (`BUG-15`).
- **High:** Missing registration validation & duplicate email checks (`BUG-01`, `BUG-02`), missing JWT auth & `max_uses_per_user` enforcement on coupons (`BUG-08`, `BUG-09`, `BUG-10`), Admin self-deletion (`BUG-16`), Order IDOR (`BUG-17`), and canceling `shipping` orders (`BUG-18`).
- **Medium/Low:** Weak 4-digit OTP (`BUG-04`), HTML error on malformed JSON (`BUG-05`), `min_order_amount` off-by-one (`BUG-07`), negative `final_amount` clamping (`BUG-11`), coupon creation/deletion validation (`BUG-12`), and missing phone validation (`BUG-19`).

---

## 5. AI-Driven Test Generator Design, AI Audit, & CI/CD

- **Agent Skill / Generator Design:** Pseudocode and architecture notes in `agent-skill/ai_test_generator_design.md`. *(Self-drawn PNG diagram `agent-skill/ai_test_generator_diagram.png` marked `[HUMAN CHECK REQUIRED]`.)*
- **AI Audit & Critique:** Full chronological prompt/output log in `reports/ai_audit_report.md` (and `.pdf`). *(200–300 word AI Critique marked `[HUMAN CHECK REQUIRED]`.)*
- **CI/CD Integration:** Local GitHub Actions workflow `.github/workflows/api-tests.yml` and CI/CD report draft `reports/cicd_report.md`. *(Pushing to personal public GitHub repo and capturing 2 CI/CD runs marked `[HUMAN CHECK REQUIRED]`.)*
- **Git Commit Log:** Exported to `reports/git_commit_log.txt`.

---

## 6. `[HUMAN CHECK REQUIRED]` Final Submission Checklist

- [ ] Complete `Human_Audit_Status` (`VALID`/`INVALID`/`INCOMPLETE`), `Human_Audit_Reasoning`, and `Human_Corrected_Spec` for all 120 TCs in `test-cases/FR-*_test_cases.md` and `HW06_23120294_TestCases.xlsx`.
- [ ] Author at least 5 extended TCs per API (`15` total) with `Why_AI_Missed`.
- [ ] Draw `agent-skill/ai_test_generator_diagram.png` yourself (no AI-generated image).
- [ ] Write the 200–300 word AI Critique in `reports/ai_audit_report.md` (and re-export PDF).
- [ ] Push to your personal public GitHub repo, create GitHub Issues with screenshots, and run 2 GitHub Actions workflows (1 all-passing, 1 with 1 failing test) + update `reports/cicd_report.md`.
- [ ] Capture Postman Console screenshot showing `X-Student-Id: 23120294`.
- [ ] Fill Self-Assessed Grade in `README.md` and package `23120294_HW06_AI_API_<SelfAssessedGrade>.zip` for Moodle.
