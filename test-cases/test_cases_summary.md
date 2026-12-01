# HW06 API Test Cases Summary — EShop SUT (`FR-01`, `FR-09`, `FR-12`)

- **Student:** Lê Chí Hoàng Long (`23120294`)
- **System Under Test (SUT):** EShop (`eshop-sut`, Base URL: `http://localhost:3000`)
- **Authoritative Specification Basis:** `eshop-sut/api_specification.md` & `eshop-sut/README.md`
- **Global Header Requirement:** `X-Student-Id: 23120294` included in every test case request
- **Total AI-Generated Test Cases:** **120** (`40` per assigned API; satisfies `>= 35` per API requirement)
- **Human Extension Templates (`[HUMAN CHECK REQUIRED]`):** **15** (`5` blank templates per API; pending student authoring)

---

## 1. Overall AI Test Case Counts & Generation Step Breakdown

| API_Group | API Description | Step 1: Domain Partition | Step 2: State Transition | Step 3: Security (`SEC-01..07`) | Step 4: Schema Validation | Total AI TCs | Requirement (`>= 35`) | Source File |
|---|---|---|---|---|---|---|---|---|
| `FR-01` | Account Registration | **16** (`TC-FR01-01`..`16`) | **8** (`TC-FR01-17`..`24`) | **9** (`TC-FR01-25`..`33`) | **7** (`TC-FR01-34`..`40`) | **40** | PASS (`40 >= 35`) | `test-cases/FR-01_test_cases.md` |
| `FR-09` | Discount Coupons | **15** (`TC-FR09-01`..`15`) | **10** (`TC-FR09-16`..`25`) | **8** (`TC-FR09-26`..`33`) | **7** (`TC-FR09-34`..`40`) | **40** | PASS (`40 >= 35`) | `test-cases/FR-09_test_cases.md` |
| `FR-12` | Access Control | **15** (`TC-FR12-01`..`15`) | **8** (`TC-FR12-16`..`23`) | **10** (`TC-FR12-24`..`33`) | **7** (`TC-FR12-34`..`40`) | **40** | PASS (`40 >= 35`) | `test-cases/FR-12_test_cases.md` |
| **Total** | **All Assigned APIs (Pools A, B, C)** | **46** | **26** | **27** | **21** | **120** | **PASS (`120 >= 105`)** | `test-cases/HW06_23120294_TestCases.xlsx` |

---

## 2. Security Coverage Matrix (`SEC-01`–`SEC-07`)

| SEC Tag | Security Requirement (`eshop-sut/README.md`) | `FR-01` Count & `TC_ID`s | `FR-09` Count & `TC_ID`s | `FR-12` Count & `TC_ID`s | Total SEC Tag Occurrences |
|---|---|---|---|---|---|
| `SEC-01` | Password hashing & no plaintext/secret leakage | **1**: `TC-FR01-25` | **1**: `TC-FR09-33`* | **3**: `TC-FR12-24`, `TC-FR12-36`, `TC-FR12-37` | **5** |
| `SEC-02` | Authentication enforcement & JWT validation | **1**: `TC-FR01-26` | **2**: `TC-FR09-26`, `TC-FR09-27` | **10**: `TC-FR12-05`, `TC-FR12-06`, `TC-FR12-07`, `TC-FR12-08`, `TC-FR12-09`, `TC-FR12-10`, `TC-FR12-20`, `TC-FR12-25`, `TC-FR12-26`, `TC-FR12-34` | **13** |
| `SEC-03` | Role-based access control (Admin vs User) | **1**: `TC-FR01-27` | **1**: `TC-FR09-28` | **7**: `TC-FR12-11`, `TC-FR12-12`, `TC-FR12-13`, `TC-FR12-27`, `TC-FR12-28`, `TC-FR12-29`, `TC-FR12-35` | **9** |
| `SEC-04` | XSS prevention / output safety | **2**: `TC-FR01-28`, `TC-FR01-29` | **1**: `TC-FR09-29` | **1**: `TC-FR12-30` | **4** |
| `SEC-05` | SQL Injection prevention (parameterized queries) | **2**: `TC-FR01-30`, `TC-FR01-31` | **1**: `TC-FR09-30` | **1**: `TC-FR12-31` | **4** |
| `SEC-06` | Privilege escalation / mass assignment / IDOR | **1**: `TC-FR01-32` | **2**: `TC-FR09-31`, `TC-FR09-32` | **2**: `TC-FR12-16`, `TC-FR12-32` | **5** |
| `SEC-07` | OTP / reset token entropy & isolation | **1**: `TC-FR01-33` | **1**: `TC-FR09-33`* | **1**: `TC-FR12-33` | **3** |
| `None` | Functional / Domain / Schema TCs (non-SEC tag) | **31**: `TC-FR01-01`..`24`, `34`..`40` | **32**: `TC-FR09-01`..`25`, `34`..`40` | **15**: `TC-FR12-01`..`04`, `14`..`15`, `17`..`19`, `21`..`23`, `38`..`40` | **78** |

*\*Note:* On `FR-09`, `TC-FR09-33` carries multi-tag `SEC-01, SEC-07`, so 9 individual `SEC-01`..`SEC-07` tag occurrences map to **8** unique security test cases (`TC-FR09-26`..`TC-FR09-33`), plus `32` `None` test cases = **40** unique `FR-09` test cases. Across all three APIs: `42` unique SEC-tagged TCs (`FR-01`: 9, `FR-09`: 8, `FR-12`: 25) + `78` `None` TCs = **120** unique AI test cases.

---

## 3. Endpoint Coverage Matrix

### 3.1 `FR-01` — Account Registration & Supporting Verification Endpoints

| Endpoint | Role in `FR-01` Scope | Mapped `TC_ID`s | Count |
|---|---|---|---|
| `POST /api/register` | Primary registration endpoint (partitions, BVA, duplicates, XSS, SQLi, mass assignment, schemas) | `TC-FR01-01`, `TC-FR01-02`, `TC-FR01-03`, `TC-FR01-04`, `TC-FR01-05`, `TC-FR01-06`, `TC-FR01-07`, `TC-FR01-08`, `TC-FR01-09`, `TC-FR01-10`, `TC-FR01-11`, `TC-FR01-12`, `TC-FR01-13`, `TC-FR01-14`, `TC-FR01-15`, `TC-FR01-16`, `TC-FR01-17`, `TC-FR01-18`, `TC-FR01-19`, `TC-FR01-25`*, `TC-FR01-28`, `TC-FR01-29`, `TC-FR01-30`, `TC-FR01-31`, `TC-FR01-32`*, `TC-FR01-34`, `TC-FR01-35`, `TC-FR01-36`, `TC-FR01-37`, `TC-FR01-38`, `TC-FR01-39` | 31 |
| `GET /api/register` | Unsupported HTTP method handling | `TC-FR01-40` | 1 |
| `POST /api/login` | Supporting flow (post-registration login, failed-registration rejection, `FR-02` lockout, reset verify) | `TC-FR01-20`, `TC-FR01-22`, `TC-FR01-23`, `TC-FR01-24`*, `TC-FR01-25`*, `TC-FR01-32`* | 6 |
| `GET /api/users/me` | Supporting flow (post-registration profile readback, `SEC-01`, `SEC-02`) | `TC-FR01-21`, `TC-FR01-25`*, `TC-FR01-26` | 3 |
| `POST /api/forgot-password` / `POST /api/reset-password` | Supporting flow (OTP lifecycle & `SEC-07` isolation/single-use) | `TC-FR01-24`*, `TC-FR01-33`* | 2 |
| `GET /api/admin/users` | Supporting flow (`SEC-03` default `role='user'`, `SEC-06` mass-assignment check) | `TC-FR01-27`, `TC-FR01-32`* | 2 |

### 3.2 `FR-09` — Discount Coupons Endpoints

| Endpoint | Role in `FR-09` Scope | Mapped `TC_ID`s | Count |
|---|---|---|---|
| `POST /api/apply-coupon` | Primary coupon calculation & C1–C5 validation (`percent`, `fixed`, boundaries, auth/IDOR/SQLi, schema) | `TC-FR09-01`, `TC-FR09-02`, `TC-FR09-03`, `TC-FR09-04`, `TC-FR09-05`, `TC-FR09-06`, `TC-FR09-07`, `TC-FR09-08`, `TC-FR09-18`, `TC-FR09-19`, `TC-FR09-20`*, `TC-FR09-21`*, `TC-FR09-22`*, `TC-FR09-23`, `TC-FR09-24`*, `TC-FR09-26`, `TC-FR09-27`*, `TC-FR09-30`*, `TC-FR09-31`, `TC-FR09-32`, `TC-FR09-34`, `TC-FR09-35`, `TC-FR09-36`, `TC-FR09-37`, `TC-FR09-40` | 25 |
| `POST /api/coupon-usage` | Usage counter recording & `C1`/`C5`/`SEC-02` enforcement | `TC-FR09-17`, `TC-FR09-21`*, `TC-FR09-22`*, `TC-FR09-24`*, `TC-FR09-25`, `TC-FR09-27`*, `TC-FR09-33`* | 7 |
| `GET /api/coupons` | Admin coupon listing, RBAC (`SEC-03`), schema, no credential leak (`SEC-01`) | `TC-FR09-20`*, `TC-FR09-28`*, `TC-FR09-33`*, `TC-FR09-38` | 4 |
| `POST /api/admin/coupons` | Admin coupon creation (`FR-17` partitions, duplicate `code`, XSS, RBAC, schema) | `TC-FR09-09`, `TC-FR09-10`, `TC-FR09-11`, `TC-FR09-12`, `TC-FR09-13`, `TC-FR09-14`, `TC-FR09-16`, `TC-FR09-20`*, `TC-FR09-28`*, `TC-FR09-29`, `TC-FR09-39`* | 11 |
| `DELETE /api/admin/coupons/:id` | Admin coupon deletion (`404`, lifecycle, RBAC, SQLi, schema) | `TC-FR09-15`, `TC-FR09-20`*, `TC-FR09-28`*, `TC-FR09-30`*, `TC-FR09-39`* | 5 |
| `POST /api/checkout` | Supporting flow (Checkout + Coupon + Usage integration) | `TC-FR09-24`* | 1 |

### 3.3 `FR-12` — Access Control Endpoints

| Endpoint | Role in `FR-12` Scope | Mapped `TC_ID`s | Count |
|---|---|---|---|
| `GET /api/admin/users` | Admin user list (`SEC-01`, `SEC-02`, `SEC-03`, `SEC-06` verify, schema) | `TC-FR12-01`, `TC-FR12-05`, `TC-FR12-07`, `TC-FR12-09`, `TC-FR12-10`, `TC-FR12-11`, `TC-FR12-16`*, `TC-FR12-24`*, `TC-FR12-32`*, `TC-FR12-34`*, `TC-FR12-35`, `TC-FR12-36` | 12 |
| `DELETE /api/admin/users/:id` | Admin user deletion (`FR-19` self-delete guard, RBAC, SQLi, `:id` boundary) | `TC-FR12-14`, `TC-FR12-18`, `TC-FR12-19`*, `TC-FR12-27`*, `TC-FR12-31`* | 5 |
| `GET /api/admin/orders` | Admin all-orders listing (`SEC-02`, `SEC-03`, schema) | `TC-FR12-02`, `TC-FR12-06`, `TC-FR12-28`*, `TC-FR12-38`* | 4 |
| `PUT /api/admin/orders/:id/status` | Admin order status state transitions (`FR-10`, RBAC, `400`/`404` schema) | `TC-FR12-15`, `TC-FR12-22`*, `TC-FR12-23`, `TC-FR12-27`*, `TC-FR12-40` | 5 |
| `POST /api/admin/import-products` | Admin bulk CSV/JSON product import (`SEC-03`) | `TC-FR12-28`* | 1 |
| `POST` / `PUT` / `DELETE /api/products` (`/:id`) | Catalog product mutations (Admin-only RBAC, `SEC-02`, `SEC-03`) | `TC-FR12-03`, `TC-FR12-12`, `TC-FR12-25`, `TC-FR12-29`* | 4 |
| `POST` / `PUT` / `DELETE /api/categories` (`/:id`) | Catalog category mutations (Admin-only RBAC, `SEC-02`, `SEC-03`) | `TC-FR12-04`, `TC-FR12-13`, `TC-FR12-26`*, `TC-FR12-29`* | 4 |
| `GET /api/coupons` | Admin coupon listing access control (`SEC-02`) | `TC-FR12-26`*, `TC-FR12-34`* | 2 |
| `GET /api/users/me` | Authenticated profile access (`SEC-01`, `SEC-02`, schema) | `TC-FR12-08`, `TC-FR12-17`*, `TC-FR12-24`*, `TC-FR12-32`*, `TC-FR12-34`*, `TC-FR12-37` | 6 |
| `PUT /api/users/me` | Profile update & `SEC-06` `role`/`id`/`login_attempts` mass assignment / `SEC-04` XSS | `TC-FR12-16`*, `TC-FR12-17`*, `TC-FR12-30`, `TC-FR12-32`*, `TC-FR12-39` | 5 |
| `GET /api/orders/:id` | Order detail IDOR (`FR-11`, `SEC-02`, `SEC-05`, schema) | `TC-FR12-20`, `TC-FR12-31`*, `TC-FR12-38`* | 3 |
| `PUT /api/orders/:id/cancel` | Order cancel ownership & `FR-10` role/state guard | `TC-FR12-21`, `TC-FR12-22`* | 2 |
| `POST /api/forgot-password` / `POST /api/reset-password` | Cross-user OTP Admin takeover guard (`SEC-07`) | `TC-FR12-33`* | 1 |

*\*Multi-step workflow test cases appear under each endpoint exercised by their sequential chain.*

---

## 4. `[HUMAN CHECK REQUIRED]` Audit & Extension Status Table

> **[HUMAN CHECK REQUIRED] — Do Not Fabricate Human Audit or Execution Results**
>
> Per HW06 § 6.2–6.3, `Human_Audit_Status` (`VALID` / `INVALID` / `INCOMPLETE`), `Human_Audit_Reasoning`, `Human_Corrected_Spec`, and the 15 `Human_Extended_TCs` (`5` per API) MUST be completed manually by the student. Execution Pass/Fail counts will be populated after Milestone 2 (Postman + Newman execution against local `eshop-sut`).

| API_Group | AI TCs Generated | Human Audit: `VALID` | Human Audit: `INVALID` | Human Audit: `INCOMPLETE` | Human Audit: Pending | `Human_Extended_TCs` (Blank Templates) | `Human_Extended_TCs` Completed | Newman Execution (`Pass` / `Fail`) |
|---|---|---|---|---|---|---|---|---|
| `FR-01` | 40 | *(Pending Human Review)* | *(Pending Human Review)* | *(Pending Human Review)* | 40 | 5 (`TC-FR01-EXT-01`..`05`) | 0 / 5 *(Blank)* | *(Pending M2)* |
| `FR-09` | 40 | *(Pending Human Review)* | *(Pending Human Review)* | *(Pending Human Review)* | 40 | 5 (`TC-FR09-EXT-01`..`05`) | 0 / 5 *(Blank)* | *(Pending M2)* |
| `FR-12` | 40 | *(Pending Human Review)* | *(Pending Human Review)* | *(Pending Human Review)* | 40 | 5 (`TC-FR12-EXT-01`..`05`) | 0 / 5 *(Blank)* | *(Pending M2)* |
| **Total** | **120** | **0 (Pending)** | **0 (Pending)** | **0 (Pending)** | **120** | **15** | **0 / 15 *(Blank)*** | **Pending M2** |
