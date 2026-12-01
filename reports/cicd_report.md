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

## 2. `[HUMAN CHECK REQUIRED]` Hai Lượt Chạy Mẫu trên GitHub Actions

> **[HUMAN CHECK REQUIRED] — Push lên GitHub Public Cá nhân & Chạy 2 Lượt Mẫu (HW06 § 6)**
>
> Theo yêu cầu HW06 § 6 ("Integrate into CI/CD"), bạn cần tự thực hiện:
> 1. Push repository này lên **GitHub repository public cá nhân** của bạn (KHÔNG push lên `KTPM2026/eshop-sut`).
> 2. **Lượt chạy 1 (All Passing — Xanh):** Tạo 1 commit sao cho pipeline chạy **đạt toàn bộ** test case (ví dụ: chạy tập test đạt hoặc sửa assertion tương ứng), ghi lại Commit SHA, link GitHub Actions run và đính kèm ảnh chụp màn hình vào bảng dưới.
> 3. **Lượt chạy 2 (One Failing — Đỏ):** Tạo 1 commit cố ý làm **1 test case thất bại** trên CI để minh họa khả năng phát hiện lỗi hồi quy, ghi lại Commit SHA, link GitHub Actions run và đính kèm ảnh chụp màn hình vào bảng dưới.

| Lượt chạy mẫu | Kết quả kỳ vọng | Commit SHA | Link GitHub Actions Run | Ảnh chụp màn hình |
|---|---|---|---|---|
| **Lượt 1 — Tất cả Pass** | Xanh / Toàn bộ assertions đạt | *(Chờ sinh viên push)* | *(Chờ sinh viên chạy)* | *(Đính kèm ảnh)* |
| **Lượt 2 — 1 Test Fail** | Đỏ / Đúng 1 assertion thất bại | *(Chờ sinh viên push)* | *(Chờ sinh viên chạy)* | *(Đính kèm ảnh)* |
