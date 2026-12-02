# Bài làm DevOps – ShopLite

Họ tên: Phạm Thanh Phong
Mã sinh viên: N24DTCN120
Lớp: HCM-KS24-CNTT1
Repository: https://github.com/PhamThanhPhongPN/HCM-KS24-CNTT1_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d --build` báo lỗi không tìm thấy thư mục build context `junior/app` (xem trực tiếp ở output lệnh `docker compose up`). | `junior/docker-compose.yml` khai báo `build: ./app`, trong khi đường dẫn tương đối tính theo thư mục chứa tệp compose (`junior/`), còn thư mục `app/` nằm ở thư mục gốc (`../app`). | Sửa `build: ./app` thành `build: ../app` trong `junior/docker-compose.yml`. | `docker compose -f junior/docker-compose.yml build api` |
| 2 | Container `api` không kết nối được tới PostgreSQL, log báo lỗi không phân giải được tên host `postgres` (`UnknownHostException` trong `docker compose -f junior/docker-compose.yml logs api`). | Dịch vụ `postgres` chỉ gắn vào network `data`, trong khi `api` chỉ gắn vào network `backend`; hai container nằm ở hai bridge network tách biệt nên không giao tiếp được. | Thêm network `data` cho dịch vụ `api` (`networks: [data, backend]`) để `api` nối được với cả `postgres` lẫn `gateway`, đồng thời vẫn cô lập `gateway` với `postgres`. | `docker compose -f junior/docker-compose.yml logs api` và `curl http://localhost:8090/actuator/health` |
| 3 | Sau khi thông network, `api` vẫn báo `Connection refused` tới `postgres:5433` (xem trong `docker compose -f junior/docker-compose.yml logs api`). | Biến môi trường `DB_PORT` của dịch vụ `api` đang khai báo sai là `"5433"`, trong khi container `postgres:16-alpine` lắng nghe ở cổng mặc định `5432`. | Đổi `DB_PORT: "5433"` thành `DB_PORT: "5432"` trong `junior/docker-compose.yml`. | `curl http://localhost:8090/actuator/health` (xác nhận `components.db.status` là `UP`) |
| 4 | Gọi `curl http://localhost:8090/api/products` báo lỗi kết nối bị ngắt (`Empty reply from server` / `Connection reset`), dù 3 container đều chạy (`docker compose ps`). | `junior/docker-compose.yml` ánh xạ cổng gateway là `"8090:8080"`, trong khi tệp `junior/nginx/default.conf` cấu hình Nginx `listen 80;`. | Đổi ánh xạ cổng của `gateway` từ `"8090:8080"` thành `"8090:80"`. | `curl -i http://localhost:8090/api/products` (trả HTTP 200) và `curl http://localhost:8090/actuator/health` |
| 5 | Khi chạy lần đầu trên volume trống (`down -v` rồi `up -d`), `api` khởi động trước khi PostgreSQL kịp khởi tạo xong CSDL nên gặp lỗi kết nối; `postgres` và `api` chưa có trạng thái `healthy` trong `docker compose ps`. | Chưa khai báo `healthcheck` cho `postgres` và `api`; `depends_on` của `api` chỉ chờ container `postgres` ở trạng thái started chứ chưa chờ sẵn sàng (`service_healthy`). | Thêm `healthcheck` dùng `pg_isready` cho `postgres`, `healthcheck` dùng `wget` gọi `/actuator/health` cho `api`, đặt `depends_on` với `condition: service_healthy` cho `api` và `gateway`. Bổ sung thêm `restart: unless-stopped` cho cả 3 dịch vụ và `mem_limit: 512m` cho `api` (chỉ `gateway` mở cổng). | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps` và `docker inspect --format '{{.Name}} Health={{.State.Health.Status}} Restart={{.RestartCount}} Mem={{.HostConfig.Memory}}' shoplite-csv-api-1` (ra `healthy`, `Restart=0`, `Mem=536870912`) |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai tên runner (`ubuntu-lastest`)**:
   - *Hiện tượng*: Job bị treo ở hàng đợi Actions không có runner nhận.
   - *Nguyên nhân*: Sai chính tả `lastest`.
   - *Cách sửa*: Sửa thành `runs-on: ubuntu-latest`.
2. **Thiếu quyền `permissions` đẩy package lên GHCR**:
   - *Hiện tượng*: Bước push image báo lỗi `403 Forbidden` / `permission_denied: write_package` trên tab Actions.
   - *Nguyên nhân*: `GITHUB_TOKEN` mặc định không có quyền ghi package.
   - *Cách sửa*: Thêm `permissions: { contents: read, packages: write }`.
3. **Chạy `./gradlew test` ở sai thư mục**:
   - *Hiện tượng*: Bước `Test` lỗi `./gradlew: No such file or directory`.
   - *Nguyên nhân*: Script `gradlew` nằm trong thư mục `app/`, không phải thư mục gốc repository.
   - *Cách sửa*: Thiết lập `working-directory: app` cho job `test` và bổ sung `gradle/actions/setup-gradle@v4`.
4. **Sai tên miền registry (`ghcr.com`)**:
   - *Hiện tượng*: Bước `Login GHCR` đăng nhập sai host hoặc bước push tới `ghcr.io` bị từ chối xác thực.
   - *Nguyên nhân*: Địa chỉ đúng của GitHub Container Registry là `ghcr.io`, không phải `ghcr.com`.
   - *Cách sửa*: Đổi `registry: ghcr.com` thành `registry: ghcr.io`.
5. **Sai đường dẫn `file: Dockerfile` trong `docker/build-push-action@v6`**:
   - *Hiện tượng*: Build báo `open Dockerfile: no such file or directory`.
   - *Nguyên nhân*: Tham số `file` tính tương đối từ gốc repository, không tính từ `context`.
   - *Cách sửa*: Đổi `file: Dockerfile` thành `file: ./app/Dockerfile`.
6. **Tên tài khoản GitHub có chữ hoa trong tên image**:
   - *Hiện tượng*: `github.repository_owner` là `PhamThanhPhongPN` chứa ký tự viết hoa khiến Docker từ chối tên image.
   - *Nguyên nhân*: Chuẩn tên repository Docker/GHCR bắt buộc viết thường toàn bộ.
   - *Cách sửa*: Thêm bước chuyển `github.repository_owner` về chữ thường (`tr '[:upper:]' '[:lower:]'`) rồi gắn vào tag.
7. **Nâng cao (4.3.4 c, d)**:
   - Tách thành 2 job `test` và `image` (`needs: test`) để chỉ đẩy image khi test xanh, đẩy kèm tag `latest`, và truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `/api/version` trả đúng tên tag.
   - Chuyển Package `shoplite-api` trên GitHub sang chế độ **Public**.
   - *Kiểm chứng*: Workflow **Deploy image** trên tag `deploy-1` chạy xanh; chạy cục bộ `docker pull ghcr.io/phamthanhphongpn/shoplite-api:deploy-1`, `docker manifest inspect ghcr.io/phamthanhphongpn/shoplite-api:latest`, và `docker run -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/phamthanhphongpn/shoplite-api:deploy-1` kiểm tra `/actuator/health` trả `UP` và `/api/version` trả `{"version":"deploy-1"}`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích lỗi trong `junior/docker-compose.yml` và `junior/nginx/default.conf` khiến `docker compose up` không chạy được. | AI chỉ ra 4 lỗi (`build: ./app`, lệch network `data`/`backend`, sai `DB_PORT: 5433`, sai cổng `8090:8080`) và gợi ý có thể gộp chung về 1 network hoặc cho `api` nối cả 2 network. | **Giữ** việc sửa 4 lỗi; **bỏ** phương án gộp 1 network, **chọn** cho `api` nối cả `data` và `backend` để giữ cô lập giữa `gateway` và `postgres`. |
| 2 | Cách viết `healthcheck` cho `postgres` và `api` (Spring Boot chạy trên `eclipse-temurin:17-jre-alpine`) và chờ DB sẵn sàng trên volume trống. | AI gợi ý dùng `pg_isready -U shoplite -d shoplite` cho `postgres`, dùng `curl` hoặc `wget` gọi `/actuator/health` cho `api`, và dùng `depends_on` với `condition: service_healthy`. | **Sửa** lệnh `postgres` sang dùng biến `$${POSTGRES_USER}` và `$${POSTGRES_DB}` để linh hoạt hơn; **bỏ** phương án cài thêm `curl` vào Dockerfile, **giữ** `wget -qO- ... \| grep -q '"status":"UP"'` vì `wget` có sẵn trong Alpine giúp image nhẹ; **thêm** `depends_on: api: condition: service_healthy` cho `gateway`. |
| 3 | Cách giới hạn bộ nhớ cho dịch vụ `api` trong Docker Compose. | AI gợi ý dùng `deploy.resources.limits.memory: 512m` hoặc `mem_limit: 512m`. | **Chọn** `mem_limit: 512m` và kiểm chứng thực tế bằng `docker inspect` thấy `HostConfig.Memory = 536870912` (512 MB), đảm bảo tương thích trực tiếp với Docker Compose không cần chế độ Swarm. |
| 4 | Rà soát lỗi trong `.github/workflows/release.yml` và cách gắn thêm tag `latest`, truyền `APP_VERSION` theo tên tag khi build. | AI chỉ ra các lỗi (`ubuntu-lastest`, thiếu `permissions`, sai thư mục chạy `gradlew`, `ghcr.com`, `file: Dockerfile`, viết hoa owner) và gợi ý tách job `test` → `image` (`needs: test`), dùng `build-args: APP_VERSION=${{ github.ref_name }}` và 2 tag (`ref_name` + `latest`). | **Giữ** toàn bộ bản sửa lỗi và cấu trúc 2 job; **kiểm chứng** trực tiếp sau khi push tag `deploy-1` và bật Public trên GHCR bằng `docker pull` và `docker run` gọi `/actuator/health` (`UP`) và `/api/version` (`{"version":"deploy-1"}`). |
