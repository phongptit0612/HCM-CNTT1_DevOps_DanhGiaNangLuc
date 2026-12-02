# Bài làm DevOps – ShopLite

Họ tên: Trần Hữu Trung Phong
Mã sinh viên: 101116
Lớp: KS24-CNTT1
Repository: https://github.com/phongptit0612/HCM-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d --build` báo không tìm thấy thư mục build `./app` | Trong `junior/docker-compose.yml`, đường dẫn `build: ./app` được hiểu là `junior/app` không tồn tại | Đổi `build: ./app` thành `build: ../app` | `docker compose -f junior/docker-compose.yml build api` |
| 2 | Log của `api` (`docker compose logs api`) báo `UnknownHostException: postgres` không phân giải được host DB | `postgres` nằm ở network `data`, còn `api` chỉ nằm ở network `backend` nên hai container không thông nhau | Gắn thêm network `data` cho service `api` (giữ `postgres` chỉ ở `data`, `gateway` chỉ ở `backend`) | `docker compose -f junior/docker-compose.yml logs api` |
| 3 | `api` báo `Connection refused` khi kết nối PostgreSQL trong log | `api` cấu hình sai biến môi trường `DB_PORT: "5433"` trong khi PostgreSQL mặc định nghe cổng `5432` trong container | Đổi `DB_PORT` thành `"5432"` | `curl http://localhost:8090/actuator/health` thấy `db: UP` |
| 4 | Gọi `curl http://localhost:8090/api/products` báo `Empty reply from server` / `Connection reset` | `gateway` ánh xạ cổng `8090:8080`, nhưng `junior/nginx/default.conf` cấu hình `listen 80;` | Đổi `ports` của `gateway` thành `"8090:80"` | `curl -i http://localhost:8090/api/products` trả HTTP `200` |
| 5 | Khởi động lần đầu trên volume trống, `api` bị lỗi kết nối DB và khởi động lại; `docker compose ps` không hiện trạng thái `healthy` | `depends_on: [postgres]` chỉ chờ container start chứ chưa chờ PostgreSQL sẵn sàng; thiếu `healthcheck` cho `postgres` và `api` | Thêm `healthcheck` (`pg_isready` cho `postgres`, `wget /actuator/health` cho `api`), dùng `depends_on: condition: service_healthy`, thêm `restart: unless-stopped` và `mem_limit: 512m` cho `api` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` thấy `postgres` và `api` đều `healthy`, `api` không restart |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai tên runner:** `runs-on: ubuntu-lastest` (gõ nhầm chính tả) → sửa thành `ubuntu-latest`.
2. **Thiếu quyền push package lên GHCR:** Thiếu khối `permissions` → thêm `contents: read` và `packages: write`.
3. **Sai thư mục chạy Gradle test:** Chạy `./gradlew test` ở thư mục gốc gây lỗi không tìm thấy file → cấu hình `working-directory: app` và thêm `gradle/actions/setup-gradle@v4`.
4. **Sai địa chỉ registry:** `registry: ghcr.com` → sửa thành `ghcr.io`.
5. **Sai đường dẫn Dockerfile:** `file: Dockerfile` (tính từ thư mục gốc) → sửa thành `./app/Dockerfile`.
6. **Chặn phát hành khi test lỗi & chuẩn hóa tag/version:** Tách thành 2 job `test` và `image` (`needs: test`), chuẩn hóa chữ thường cho `owner`, gắn thêm tag `latest`, và truyền `build-args: APP_VERSION=${{ github.ref_name }}` kết hợp `ARG`/`ENV APP_VERSION` trong `app/Dockerfile` để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Giải thích vì sao `api` không kết nối được tới `postgres` trong `junior/docker-compose.yml` | Gộp tất cả 3 service (`postgres`, `api`, `gateway`) vào chung 1 network `backend` | **Sửa:** Chỉ thêm network `data` cho `api`, giữ `postgres` riêng ở `data` và `gateway` ở `backend` để tách biệt tầng mạng an toàn hơn |
| 2 | Cách viết `healthcheck` cho container Spring Boot chạy trên image `eclipse-temurin:17-jre-alpine` | Dùng `curl -f http://localhost:8080/actuator/health` | **Sửa:** Image Alpine mặc định không cài sẵn `curl` nhưng có sẵn `wget`, nên đổi sang `wget -qO- http://localhost:8080/actuator/health \| grep -q '"status":"UP"'` |
| 3 | Cách đảm bảo `api` không bị crash khi PostgreSQL chưa khởi tạo xong trên volume trống | Dùng `healthcheck` với `pg_isready` cho `postgres` và `depends_on` với `condition: service_healthy` cho `api` | **Giữ:** Giải quyết triệt để lỗi race condition mà không cần viết script `wait-for-it` phức tạp |
| 4 | Tại sao workflow `release.yml` bị lỗi khi đăng nhập và đẩy image lên GHCR | Chỉ ra 4 lỗi: `ubuntu-lastest`, thiếu `permissions: packages: write`, `ghcr.com` thay vì `ghcr.io`, và đường dẫn `file: ./app/Dockerfile` | **Giữ:** Đối chiếu trực tiếp với log lỗi Actions và tài liệu GitHub Packages đều chính xác |
| 5 | Cách giới hạn RAM cho service `api` trong Docker Compose | Dùng `deploy.resources.limits.memory: 256M` | **Sửa:** Tăng lên `mem_limit: 512m` vì ứng dụng Spring Boot + JVM cần đủ bộ nhớ để chạy ổn định, tránh bị OOMKilled khi khởi động |
| 6 | Cách để `GET /api/version` của image phát hành trả về đúng tên tag Git (`deploy-1`) | Truyền `--build-arg APP_VERSION=${{ github.ref_name }}` trong `release.yml` và khai báo `ARG APP_VERSION=dev` + `ENV APP_VERSION=${APP_VERSION}` trong `app/Dockerfile` | **Giữ:** Giữ nguyên giá trị mặc định `dev` khi chạy bình thường và tự động gắn đúng tên tag khi build release |
