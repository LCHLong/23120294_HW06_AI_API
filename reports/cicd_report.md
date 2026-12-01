# HW06 CI/CD Report (GitHub Actions + Newman)

- **Student:** Lê Chí Hoàng Long (`23120294`)
- **Workflow File:** `.github/workflows/api-tests.yml`
- **CI Runner:** `ubuntu-latest` with Node.js 20, `newman`, and `newman-reporter-htmlextra`

---

## 1. Pipeline Configuration Summary

The GitHub Actions workflow (`.github/workflows/api-tests.yml`) triggers on `push` / `pull_request` to `main` and `workflow_dispatch`. It:
1. Checks out the repository and sets up Node.js 20.
2. Installs `eshop-sut/backend` dependencies and global `newman` + `newman-reporter-htmlextra`.
3. Restores the clean seeded SQLite database (`database.sqlite.bak`), starts `node server.js` in the background on `http://localhost:3000`, and verifies readiness.
4. Executes the Newman collections with `X-Student-Id: 23120294` injected via the collection-level pre-request script.
5. Uploads the generated HTML reports as GitHub Actions artifacts (`newman-reports-23120294`).

---

## 2. `[HUMAN CHECK REQUIRED]` Two Sample CI/CD Runs

> **[HUMAN CHECK REQUIRED] — Push to Public GitHub & Trigger 2 Sample Runs (HW06 § 6)**
>
> Per HW06 § 6 ("Integrate into CI/CD"), you MUST:
> 1. Push this repository to your **personal public GitHub repository** (do NOT push to `KTPM2026/eshop-sut`).
> 2. **Run 1 (All Passing):** Create a commit where the CI pipeline runs and **all** included API test cases pass (e.g., fix a failing assertion/endpoint or run the passing subset), then record the commit SHA, GitHub Actions run URL, and attach a screenshot below.
> 3. **Run 2 (One Test Failing):** Create a commit where **one** test case intentionally fails in CI (e.g., demonstrating regression detection), then record the commit SHA, GitHub Actions run URL, and attach a screenshot below.

| Sample Run | Expected Outcome | Commit SHA | GitHub Actions Run URL | Screenshot |
|---|---|---|---|---|
| **Run 1 — All Passing** | Green / All assertions pass | *(Pending Human Push)* | *(Pending Human Run)* | *(Attach screenshot)* |
| **Run 2 — One Failing** | Red / Exactly 1 assertion fails | *(Pending Human Push)* | *(Pending Human Run)* | *(Attach screenshot)* |
