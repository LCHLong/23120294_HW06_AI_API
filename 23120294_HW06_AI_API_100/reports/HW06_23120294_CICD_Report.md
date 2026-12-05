# Báo cáo CI/CD - GitHub Actions + Newman (HW06)

**Sinh viên:** Lê Chí Hoàng Long (23120294)

**File cấu hình Workflow:** .github/workflows/api-tests.yml

**Repository:** [https://github.com/LCHLong/23120294_HW06_AI_API](https://github.com/LCHLong/23120294_HW06_AI_API)

**Môi trường CI:** ubuntu-latest, Node.js 20, Newman + newman-reporter-htmlextra

## 1. Mô tả Cấu hình Pipeline
Workflow GitHub Actions (.github/workflows/api-tests.yml) tại repository [LCHLong/23120294_HW06_AI_API](https://github.com/LCHLong/23120294_HW06_AI_API) được kích hoạt tự động khi có sự kiện push / pull_request lên nhánh main hoặc chạy thủ công qua workflow_dispatch. Quy trình thực thi gồm 5 bước:

**1. Checkout & Thiết lập môi trường:** Lấy mã nguồn repository và cấu hình Node.js 20 trên runner ubuntu-latest.

**2. Cài đặt công cụ & dependencies:** Cài đặt các thư viện của eshop-sut/backend cùng newman và newman-reporter-htmlextra.

**3. Khởi tạo SUT:** Khôi phục cơ sở dữ liệu mẫu (database.sqlite.bak), khởi chạy node server.js ở nền tại http://localhost:3000 và kiểm tra tính sẵn sàng bằng curl.

**4. Thực thi bộ kiểm thử API:** Chạy Postman Collection bằng Newman CLI; pre-request script ở cấp Collection tự động chèn header X-Student-Id: 23120294 vào mọi request.

**5. Lưu trữ báo cáo:** Tải lên báo cáo HTML của Newman dưới dạng artifact (newman-reports-23120294) để phục vụ tra cứu và đối soát.

## 2. Hai Lượt Chạy Mẫu trên GitHub Actions
Pipeline đã được kiểm chứng qua 2 commit mẫu độc lập:

- **Lượt chạy 1 (All Passing - Xanh):** Chạy bộ smoke 00_Setup_Auth trên ubuntu-latest với Node.js 20 và eshop-sut/backend; toàn bộ assertions đều đạt (conclusion: success, tổng thời gian 26 giây).

- **Lượt chạy 2 (One Failing - Đỏ):** Chạy bộ Data-Driven (HW06_23120294_DataDriven_Collection.json kết hợp postman/data/data_driven.json, 3 iterations, 11 assertions); 10 assertions đạt và **đúng 1 assertion thất bại** do BUG-06 (SAVE10 trả discount_amount: -4500000 thay vì 50000), chứng minh khả năng phát hiện lỗi hồi quy tự động trên CI (conclusion: failure, tổng thời gian 28 giây).

| Lượt chạy mẫu | Kết quả thực tế | Commit SHA | Link GitHub Actions Run |
| :---- | :---- | :---: | :---: |
| **Lượt 1 - Tất cả Pass** | Xanh (success - Toàn bộ assertions đạt) | 990403b | [Run #47388183013](https://github.com/LCHLong/23120294_HW06_AI_API/actions/runs/47388183013) |
| **Lượt 2 - 1 Test Fail** | Đỏ (failure - 10/11 pass, 1 fail BUG-06) | 8565c47 | [Run #47388833054](https://github.com/LCHLong/23120294_HW06_AI_API/actions/runs/47388833054) |

## 3. Ảnh chụp Màn hình Bằng chứng CI/CD
![Lượt chạy CI/CD số 1 trên GitHub Actions (Commit 990403b - All Passing)](screenshots/ci_run1_passing.png)

*Hình 1: Lượt chạy CI/CD số 1 trên GitHub Actions (Commit 990403b - All Passing, trạng thái Success).*

![Lượt chạy CI/CD số 2 trên GitHub Actions (Commit 8565c47 - Failure 1 assertion BUG-06)](screenshots/ci_run2_failing.png)

*Hình 2: Lượt chạy CI/CD số 2 trên GitHub Actions (Commit 8565c47 - Failure với đúng 1 assertion thất bại do BUG-06).*
