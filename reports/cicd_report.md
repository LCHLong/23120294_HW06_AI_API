# Báo cáo CI/CD — GitHub Actions + Newman (HW06)

- **Sinh viên:** Lê Chí Hoàng Long (`23120294`)
- **File cấu hình Workflow:** `.github/workflows/api-tests.yml`
- **Môi trường chạy CI:** `ubuntu-latest` với Node.js 20, `newman` và `newman-reporter-htmlextra`

---

## 1. Mô tả Cấu hình Pipeline

Workflow GitHub Actions (`.github/workflows/api-tests.yml`) được kích hoạt khi `push` / `pull_request` lên nhánh `main` hoặc chạy thủ công (`workflow_dispatch`). Quy trình gồm các bước:
1. Checkout mã nguồn và thiết lập Node.js 20.
2. Cài đặt dependencies của `eshop-sut/backend` cùng `newman` và `newman-reporter-htmlextra`.
3. Khôi phục cơ sở dữ liệu mẫu (`database.sqlite.bak`), khởi chạy `node server.js` ở nền trên `http://localhost:3000` và kiểm tra sẵn sàng bằng `curl`.
4. Thực thi các bộ Postman Collection bằng Newman (tự động chèn header `X-Student-Id: 23120294` qua pre-request script ở cấp Collection).
5. Tải lên báo cáo HTML Newman dưới dạng artifact (`newman-reports-23120294`).

---

## 2. Hai Lượt Chạy Mẫu trên GitHub Actions (Đã hoàn tất — HW06 § 6)

Repository công khai: `https://github.com/LCHLong/23120294_HW06_AI_API`

1. **Lượt chạy 1 (All Passing — Xanh):** Chạy bộ smoke `00_Setup_Auth` trên `ubuntu-latest` với Node.js 20 và `eshop-sut/backend`; toàn bộ assertions đạt (`conclusion: success`).
2. **Lượt chạy 2 (One Failing — Đỏ):** Chạy bộ Data-Driven (`HW06_23120294_DataDriven_Collection.json` + `data_driven.json`, `3` iterations, `11` assertions); `10` assertions đạt và **đúng `1` assertion thất bại** do `BUG-06` (`SAVE10` trả `discount_amount: -4500000` thay vì `50000`), minh họa khả năng phát hiện lỗi hồi quy trên CI (`conclusion: failure`).

| Lượt chạy mẫu | Kết quả thực tế | Commit SHA | Link GitHub Actions Run | Ảnh chụp màn hình |
|---|---|---|---|---|
| **Lượt 1 — Tất cả Pass** | Xanh (`success` — Toàn bộ assertions đạt) | `990403b` | https://github.com/LCHLong/23120294_HW06_AI_API/actions/runs/47388183013 | `reports/screenshots/ci_run1_passing.png` |
| **Lượt 2 — 1 Test Fail** | Đỏ (`failure` — `10/11` pass, `1` fail `BUG-06`) | `8565c47` | https://github.com/LCHLong/23120294_HW06_AI_API/actions/runs/47388833054 | `reports/screenshots/ci_run2_failing.png` |
