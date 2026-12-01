# HW06 Bug Report — EShop SUT (`FR-01`, `FR-09`, `FR-12`)

- **Student:** Lê Chí Hoàng Long (`23120294`)
- **System Under Test (SUT):** EShop (`eshop-sut` Backend API)
- **Test Execution Tool:** Newman `6.2.3` (`newman-reporter-htmlextra@1.23.1`)
- **Execution Evidence:**
  - Main Suite (`postman/HW06_23120294_EShop_API_Collection.json`): `165` requests, `183` assertions (`98` passed, `85` failed), duration `5.5s` (`reports/newman_report.html`)
  - Data-Driven Suite (`postman/HW06_23120294_DataDriven_Collection.json` + `postman/data/data_driven.json`): `3` iterations, `9` requests, `11` assertions (`10` passed, `1` failed) (`reports/newman_datadriven_report.html`)
- **Global Header Used:** `X-Student-Id: 23120294`

> **[HUMAN CHECK REQUIRED] — GitHub Issues & Screenshots (HW06 § 6.5)**
>
> Per HW06 § 6.5, please:
> - [ ] Create these issues on your **personal public GitHub repository** Issues page.
> - [ ] Attach a **real screenshot** of the Postman/Newman response or console to each GitHub Issue.
> - [ ] Record the live GitHub Issue URLs and screenshots in your final submission.

---

## Summary of Genuine Bugs Discovered

| Bug ID | API Group | Severity | Endpoint(s) | Summary | Failing TCs |
|---|---|---|---|---|---|
| `BUG-01` | `FR-01` | High | `POST /api/register` | Missing input validation on `name`, `email`, `password`, `confirmPassword`, and data types | `TC-FR01-03`..`16`, `22a`, `30`, `35`–`37` |
| `BUG-02` | `FR-01` | High | `POST /api/register` | Missing duplicate email check (allows re-registering existing and case-variant emails) | `TC-FR01-17`, `18`, `19` |
| `BUG-03` | `FR-01` | Critical (`SEC-01`) | `POST /api/register`, `POST /api/login` | Plaintext password stored and returned in `POST /api/login` response (`user.password`) | `TC-FR01-20` |
| `BUG-04` | `FR-01` | Medium (`SEC-07`) | `POST /api/forgot-password` | Weak 4-digit OTP (`resetToken` e.g. `"4219"`) instead of >= 6 digits | `TC-FR01-33c` |
| `BUG-05` | `FR-01` | Low | `POST /api/register` | Malformed JSON body returns `text/html` Express stack/error page instead of JSON `400` | `TC-FR01-38` |
| `BUG-06` | `FR-09` | Critical | `POST /api/apply-coupon` | Incorrect percentage discount calculation (`SAVE10` on `500000` returns `discount_amount: -4500000`) | `TC-FR09-01`, `23`, `34`, `35`, `DD-01` |
| `BUG-07` | `FR-09` | Medium | `POST /api/apply-coupon` | Off-by-one `min_order_amount` boundary (`>` instead of `>=`: exact equality rejected `400`) | `TC-FR09-02`, `05` |
| `BUG-08` | `FR-09` | High (`SEC-02`) | `POST /api/apply-coupon`, `POST /api/coupon-usage` | Missing JWT authentication enforcement (anonymous & forged JWT requests return `200 OK`) | `TC-FR09-26`, `27`, `33` |
| `BUG-09` | `FR-09` | High (`SEC-03`) | `GET /api/coupons` | Missing Admin RBAC check (regular `user` token returns `200 OK` instead of `403`) | `TC-FR09-28` |
| `BUG-10` | `FR-09` | High (`C5`, `SEC-06`) | `POST /api/apply-coupon`, `POST /api/coupon-usage` | `max_uses_per_user` limit not enforced; exhausted user can still apply/record coupon | `TC-FR09-21`, `22`, `25`, `31`, `32` |
| `BUG-11` | `FR-09` | Medium | `POST /api/apply-coupon` | Fixed discount exceeding `total_amount` produces negative `final_amount` (`-30000`) | `TC-FR09-37` |
| `BUG-12` | `FR-09` | Medium | `POST /api/admin/coupons`, `DELETE /api/admin/coupons/:id`, `POST /api/coupon-usage` | Missing validation on coupon creation, `500` crash on duplicate `code`, `200` on deleting non-existent `:id`, `200` on usage for non-existent `coupon_id` | `TC-FR09-10`..`17`, `38` |
| `BUG-13` | `FR-12` | Critical (`SEC-03`) | `/api/admin/*`, `POST/PUT /api/products`, `POST /api/categories` | Missing Admin RBAC enforcement — regular `user` role can read/delete users, import products, and mutate catalog (`200` instead of `403`) | `TC-FR12-11`..`13`, `27`–`29`, `32`, `35` |
| `BUG-14` | `FR-12` | Critical (`SEC-02`) | `POST /api/products` | Missing authentication middleware — unauthenticated `POST /api/products` succeeds (`200` instead of `401`) | `TC-FR12-25` |
| `BUG-15` | `FR-12` | Critical (`SEC-06`) | `PUT /api/users/me` | Mass assignment privilege escalation — sending `{"role":"admin"}` elevates user to `admin` | `TC-FR12-16` |
| `BUG-16` | `FR-12` | High (`FR-19`) | `DELETE /api/admin/users/:id` | Admin self-deletion (`id=1`) allowed (`200`); non-existent/SQLi `:id` (`99999`, `1 OR 1=1`) returns `200` instead of `404`/`400` | `TC-FR12-14`, `18`, `31` |
| `BUG-17` | `FR-12` | High (`FR-11`) | `GET /api/orders/:id` | Order IDOR — User B can read User A's order (`200` instead of `403`/`404`) | `TC-FR12-20` |
| `BUG-18` | `FR-12` | High (`FR-10`) | `PUT /api/orders/:id/cancel` | User can cancel an order already in `shipping` state (`200` instead of `400`/`403`) | `TC-FR12-22` |
| `BUG-19` | `FR-12` | Low (`FR-04`) | `PUT /api/users/me` | Invalid phone format (`"12345"`) accepted with `200 OK` | `TC-FR12-39` |

---

## Detailed Bug Reports & Draft GitHub Issues

### BUG-01 & BUG-02: Missing Input Validation & Duplicate Email Check on `POST /api/register` (`FR-01`)
- **Severity:** High
- **Related Test Cases:** `TC-FR01-03` .. `TC-FR01-19`, `TC-FR01-22a`, `TC-FR01-30`, `TC-FR01-35` .. `TC-FR01-37`
- **Steps to Reproduce:**
  1. Send `POST http://localhost:3000/api/register` with header `X-Student-Id: 23120294` and body `{}` or `{"name":"","email":"invalidemail.com","password":"123","confirmPassword":"456"}`.
  2. Send `POST http://localhost:3000/api/register` with `email: "test@eshop.com"` (already seeded) or `"TEST@ESHOP.COM"`.
- **Expected Result:** HTTP `400 Bad Request` (or `409 Conflict` for duplicate email) with JSON `{ "error": "..." }`.
- **Actual Result:** HTTP `200 OK` with `{"message": "User registered successfully", "id": ...}`.
- **Draft GitHub Issue Title:** `[BUG][FR-01] POST /api/register lacks input validation and duplicate email check`

### BUG-03: Plaintext Password Returned in `POST /api/login` (`FR-01`, `SEC-01`)
- **Severity:** Critical
- **Related Test Cases:** `TC-FR01-20`
- **Steps to Reproduce:**
  1. Register a user `long.loginflow@example.com` with password `Password123!`.
  2. Call `POST http://localhost:3000/api/login` with valid credentials.
- **Expected Result:** `200 OK` with JWT `token` and `user` object omitting `password`.
- **Actual Result:** `200 OK` returns `user.password: "Password123!"` in plaintext.
- **Draft GitHub Issue Title:** `[SECURITY][FR-01][SEC-01] Plaintext password exposed in POST /api/login response`

### BUG-04: Weak 4-Digit OTP in `POST /api/forgot-password` (`FR-01`, `SEC-07`)
- **Severity:** Medium
- **Related Test Cases:** `TC-FR01-33c`
- **Steps to Reproduce:** Call `POST http://localhost:3000/api/forgot-password` with `{"email":"long.otp1@example.com"}`.
- **Expected Result:** `resetToken` has >= 6 digits (`^\d{6,}$`).
- **Actual Result:** Returned 4-digit `resetToken: "4219"`.
- **Draft GitHub Issue Title:** `[SECURITY][FR-01][SEC-07] Weak 4-digit OTP generated by POST /api/forgot-password`

### BUG-06 & BUG-11: Broken Percentage Math & Negative Final Amount on `POST /api/apply-coupon` (`FR-09`)
- **Severity:** Critical
- **Related Test Cases:** `TC-FR09-01`, `TC-FR09-23`, `TC-FR09-34`, `TC-FR09-35`, `TC-FR09-37`, `DD-01`
- **Steps to Reproduce:**
  1. Call `POST http://localhost:3000/api/apply-coupon` with `{"code":"SAVE10","total_amount":500000}`.
  2. Call `POST http://localhost:3000/api/apply-coupon` with fixed coupon `50000` on `total_amount: 20000`.
- **Expected Result:** (1) `discount_amount: 50000`, `final_amount: 450000`; (2) `final_amount` clamped to `>= 0`.
- **Actual Result:** (1) `discount_amount: -4500000`; (2) `final_amount: -30000`.
- **Draft GitHub Issue Title:** `[BUG][FR-09] POST /api/apply-coupon computes negative percent discount (-4500000) and negative final_amount (-30000)`

### BUG-07, BUG-08, BUG-09, BUG-10, BUG-12: Coupon Boundary, Auth, RBAC, and Usage Limit Bypass (`FR-09`)
- **Severity:** High
- **Related Test Cases:** `TC-FR09-02`, `05`, `10`–`17`, `21`, `22`, `25`, `26`–`28`, `31`–`33`, `38`
- **Observed Failures:**
  - Exact `total_amount === min_order_amount` (`300000` for `SAVE10`, `500000` for `BIGBUY`) returns `400` (`>` instead of `>=`).
  - `POST /api/apply-coupon` and `POST /api/coupon-usage` accept unauthenticated requests and forged JWTs (`200 OK`).
  - `GET /api/coupons` allows `role='user'` (`200 OK` instead of `403`).
  - `max_uses_per_user` is not enforced; exhausted users can repeatedly apply and record usage (`200 OK`).
  - `POST /api/admin/coupons` crashes with `500` on duplicate `code` (`SAVE10`) and accepts invalid `type: "cashback"`, `discount_value: 0`, `min_order_amount: -1`, `max_uses_per_user: 0`.
- **Draft GitHub Issue Title:** `[BUG][FR-09] Coupon endpoints bypass JWT auth, Admin RBAC, min_order_amount boundary, and max_uses_per_user`

### BUG-13, BUG-14, BUG-15: Critical Access Control & Privilege Escalation Vulnerabilities (`FR-12`)
- **Severity:** Critical
- **Related Test Cases:** `TC-FR12-11`–`13`, `16`, `25`, `27`–`29`, `32`, `35`
- **Observed Failures:**
  - Regular `user` JWT can call `GET /api/admin/users`, `DELETE /api/admin/users/2`, `POST /api/admin/import-products`, `POST/PUT /api/products`, `POST /api/categories` (`200 OK` instead of `403`).
  - Unauthenticated `POST /api/products` succeeds (`200 OK` instead of `401`).
  - `PUT /api/users/me` with `{"role":"admin"}` escalates the user's role to `admin` in the database.
- **Draft GitHub Issue Title:** `[SECURITY][FR-12] Missing RBAC on /api/admin/* & catalog mutations, unauthenticated POST /api/products, and role mass-assignment`

### BUG-16, BUG-17, BUG-18, BUG-19: Self-Delete, Order IDOR, State Machine, & Phone Validation (`FR-12`)
- **Severity:** High
- **Related Test Cases:** `TC-FR12-14`, `18`, `20`, `22`, `31`, `39`
- **Observed Failures:**
  - Admin can delete own account (`DELETE /api/admin/users/1` returns `200 OK`), and `DELETE /api/admin/users/99999` / `1 OR 1=1` returns `200 OK` instead of `404`/`400`.
  - `GET /api/orders/:id` allows User B to read User A's order (`200 OK` IDOR).
  - `PUT /api/orders/:id/cancel` allows canceling an order in `shipping` state (`200 OK`).
  - `PUT /api/users/me` accepts invalid phone `"12345"` (`200 OK`).
- **Draft GitHub Issue Title:** `[BUG][FR-12] Admin self-deletion, Order IDOR, shipping-order cancelation, and missing phone validation`
