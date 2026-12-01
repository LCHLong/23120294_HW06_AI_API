# HW06 AI Audit Report & AI Critique

- **Student:** Lê Chí Hoàng Long (`23120294`)
- **Course:** Software Testing — HW06: API Testing
- **SUT:** EShop (`eshop-sut`) — `FR-01`, `FR-09`, `FR-12`

---

## 1. Mandatory AI Declaration (HW06 § 9)

> **I use AI tools for the following tasks:**
> - Step-by-step API test case generation from `eshop-sut/api_specification.md` and `eshop-sut/README.md` across 4 stages (Domain Partition, State Transition, Security `SEC-01`–`SEC-07`, Schema Validation) for `FR-01`, `FR-09`, and `FR-12`.
> - Constructing the Postman v2.1 Collection (`HW06_23120294_EShop_API_Collection.json`), Environment, and Data-Driven JSON files with `X-Student-Id: 23120294` pre-request script.
> - Executing Newman against the local `eshop-sut` server (`localhost`), parsing real failures, and drafting the Bug Report, CI/CD workflow configuration, and documentation scaffolds.

---

## 2. Chronological AI Interaction Log

### Interaction 1 — Step 1: Domain Partition Test Generation (`FR-01`, `FR-09`, `FR-12`)
- **AI Tool:** Antigravity Multi-Agent Assistant (Gemini)
- **Date & Time:** `2026-12-01 10:55 – 11:01 (+07:00)`
- **Prompt (Summary):** *"Using `eshop-sut/api_specification.md` and `eshop-sut/README.md`, perform Step 1 (Domain Partition & BVA) ONLY for `FR-01` (Account registration), `FR-09` (Discount coupons), and `FR-12` (Access control). Include `X-Student-Id: 23120294` in every request and leave `Human_Audit_Status`, `Human_Audit_Reasoning`, and `Human_Corrected_Spec` blank."*
- **AI Output:** Generated `16` TCs for `FR-01` (`TC-FR01-01`..`16`), `15` TCs for `FR-09` (`TC-FR09-01`..`15`), and `15` TCs for `FR-12` (`TC-FR12-01`..`15`) in `test-cases/FR-*_test_cases.md`.

### Interaction 2 — Steps 2–4: State Transition, Security (`SEC-01`–`SEC-07`), and Schema Validation
- **AI Tool:** Antigravity Multi-Agent Assistant (Gemini)
- **Date & Time:** `2026-12-01 11:02 – 11:10 (+07:00)`
- **Prompt (Summary):** *"Continue step-by-step for `FR-01`, `FR-09`, and `FR-12`: Step 2 (State Transitions: duplicate email, `FR-02` lockout, `FR-03` reset, `C1`–`C5` coupon usage, `FR-10` order states), Step 3 (Security `SEC-01`–`SEC-07`), and Step 4 (Response Schema Validation). Reach >= 35 TCs per API."*
- **AI Output:** Expanded each API suite to `40` AI test cases (`120` total) and created `test-cases/test_cases_summary.md` and `test-cases/HW06_23120294_TestCases.xlsx` with `15` blank `[HUMAN CHECK REQUIRED]` extension rows.

### Interaction 3 — Postman Collection, Environment, & Data-Driven Setup
- **AI Tool:** Antigravity Multi-Agent Assistant (Gemini)
- **Date & Time:** `2026-12-01 11:27 – 11:32 (+07:00)`
- **Prompt (Summary):** *"Build a Postman v2.1 collection (`HW06_23120294_EShop_API_Collection.json`), local environment, and data-driven collection/data file covering all 120 test cases with a collection-level pre-request script injecting `X-Student-Id: 23120294` on every request."*
- **AI Output:** Created `postman/HW06_23120294_EShop_API_Collection.json`, `postman/HW06_23120294_Local.postman_environment.json`, `postman/HW06_23120294_DataDriven_Collection.json`, and `postman/data/data_driven.json`.

### Interaction 4 — Local Newman Execution & Bug Analysis
- **AI Tool:** Antigravity Multi-Agent Assistant (Gemini)
- **Date & Time:** `2026-12-01 11:33 – 11:37 (+07:00)`
- **Prompt (Summary):** *"Start local `eshop-sut/backend/server.js`, execute both Newman collections (`htmlextra` + `json` reporters), and document every genuine bug discovered."*
- **AI Output:** Executed `165` main requests (`183` assertions: `98` passed, `85` failed) and `3` data-driven iterations (`9` requests, `11` assertions: `10` passed, `1` failed); exported `reports/newman_report.html` and `reports/newman_datadriven_report.html`; authored `reports/bug_report.md` (`BUG-01`..`BUG-19`).

### Interaction 5 — Supporting Reports, Design Pseudocode, & CI/CD Scaffolding
- **AI Tool:** Antigravity Multi-Agent Assistant (Gemini)
- **Date & Time:** `2026-12-01 11:37 – 11:45 (+07:00)`
- **Prompt (Summary):** *"Produce the AI test-generator pseudocode (`agent-skill/ai_test_generator_design.md`), AI Audit Report, Main Report (Markdown + PDF), GitHub Actions CI/CD workflow + report draft, `README.md`, and step-by-step local Git commits."*
- **AI Output:** Generated all required documentation and local Git/CI artifacts while keeping all mandatory `[HUMAN CHECK REQUIRED]` sections unfabricated.

---

## 3. `[HUMAN CHECK REQUIRED]` AI Critique (200–300 words, Mandatory — HW06 § 10)

> **[HUMAN CHECK REQUIRED] — Student Must Write/Complete This Section**
>
> Per HW06 § 10, write **one paragraph of 200–300 words** critiquing the AI after completing your manual audit of the 120 test cases and authoring your 15 extended test cases. Address all three questions:
> 1. *Where did the AI get something wrong, biased, or incomplete?* (e.g., cascading side-effects in `TC-FR12-27` deleting `id=2` before `TC-FR12-37`, or `TC-FR01-20` assertion ordering).
> 2. *Why did it fail to catch the issue?*
> 3. *What principle have you learned about collaborating with AI during this assignment?*

```text
[HUMAN CHECK REQUIRED: Replace this placeholder with your 200–300 word AI Critique paragraph.]
```
