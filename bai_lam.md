# Bài làm DevOps – ShopLite

Họ tên: Cao Chí Thiện
Mã sinh viên: PITI-HN-135
Lớp: HN-KS24-CNTT2
Repository: https://github.com/Thiencc03-07-2006/HN-KS24-CNTT2_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx (đã push tại `c740fee`)  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile (đã push tại `c740fee`)  - [x] 4.2.2 docker-compose (đã push tại `c740fee`)  - [x] 4.2.3 CI (đã push tại `c740fee`, Actions xanh run `46798641556`)

### Tóm tắt nội dung đã hoàn thiện (4.1 & 4.2)

- **4.1.1 Git**: Đã có trên lịch sử `main` gồm merge commit `1ae54f7` gộp `feature/xuat-csv` giữ đủ hai dòng trong `CHANGELOG.md`, revert commit tắt test `1000ebc`, ngừng theo dõi `secrets.properties` tại `2d86230`, annotated tag `v2.0.0`, và cập nhật `.gitignore` bỏ ngoại lệ `!junior/.env` / `!junior/.env.*` tại `bd74a9a`.
- **4.1.2 Nginx (`intern/run_nginx.sh`)**: Sửa tên container từ `nghix-tinh` thành `nginx-tinh`, chạy nền từ image `nginx:1.26-alpine`, `--restart always`, map `8083:80`, gắn `$(pwd)/intern/site:/usr/share/nginx/html:ro`, tự xóa container cũ cùng tên trước khi chạy lại.
- **4.1.3 PostgreSQL (`intern/run_db.sh`)**: Chạy `postgres:15-alpine` tên `pg-csv`, `--restart unless-stopped`, DB/user `baocao`, mật khẩu `csv2026`, cổng `5435:5432`, volume `pgdata-csv:/var/lib/postgresql/data`, tự xóa container cũ trước khi tạo lại.
- **4.2.1 Dockerfile (`app/Dockerfile`, `app/.dockerignore`)**: Multi-stage build dùng `gradle:8.10.2-jdk17-alpine` để build `shoplite.jar` và tạo runtime JRE 17 tinh gọn bằng `jlink`, sau đó chỉ copy `/opt/jre` và `shoplite.jar` sang `alpine:3.21` (không chứa JDK, Gradle, mã nguồn), chạy bằng user thường UID `1001`, hỗ trợ `SPRING_PROFILES_ACTIVE=local` và `ARG APP_VERSION=dev`.
- **4.2.2 Docker Compose (`docker-compose.yml`, `.env.example`)**: Khai báo 2 service `postgres` (`postgres:16-alpine`) và `api` (`build: ./app`), chỉ sử dụng 4 khóa `.env` (`PG_DB`, `PG_USER`, `PG_PASSWORD`, `HTTP_PORT`), ánh xạ sang `DB_HOST=postgres`, `DB_PORT=5432`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, có `restart: unless-stopped`, top-level volume `shoplite-pgdata` và network `shoplite-net`.
- **4.2.3 CI (`.github/workflows/ci.yml`)**: Trigger trên `push` (`main`), `pull_request` (`main`), `workflow_dispatch`; checkout code, cài Temurin JDK 17 kèm `cache: gradle`, cấp quyền `chmod +x gradlew`, chạy `./gradlew test`, `./gradlew bootJar` trong `app/`, upload artifact tên `shoplite-build`.

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d --build` báo không tìm thấy build context `junior/app` (xem tại output lệnh `docker compose`). | `junior/docker-compose.yml` đặt `build: ./app`, đường dẫn tương đối tính từ thư mục `junior/` nên trỏ vào `junior/app` không tồn tại. | Sửa `build: ./app` thành `build: ../app` trong `junior/docker-compose.yml`. | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | `api` không kết nối được tới host `postgres` (lỗi kết nối/DNS trong `docker compose -f junior/docker-compose.yml logs api`). | `postgres` chỉ gắn vào network `data`, còn `api` chỉ gắn vào network `backend`, khiến hai container bị cô lập mạng. | Gắn thêm network `data` cho service `api` (`networks: [data, backend]`), giữ `postgres` ở `data` và `gateway` ở `backend`. | `docker compose -f junior/docker-compose.yml logs api` và `curl -i http://localhost:8090/actuator/health` |
| 3 | `api` kết nối bị từ chối tới `postgres:5433` (xem trong `docker compose -f junior/docker-compose.yml logs api`). | PostgreSQL trong container chạy ở cổng mặc định `5432`, nhưng `api` khai báo `DB_PORT: "5433"`. | Đổi `DB_PORT: "5433"` thành `DB_PORT: "5432"` trong `junior/docker-compose.yml`. | `docker compose -f junior/docker-compose.yml logs api` và `curl -i http://localhost:8090/actuator/health` |
| 4 | Truy cập `http://localhost:8090/api/products` hoặc `/actuator/health` không nhận được phản hồi từ Nginx (lỗi kết nối/Empty reply từ `curl`). | `junior/nginx/default.conf` cấu hình `listen 80;`, nhưng `gateway` trong `junior/docker-compose.yml` map cổng `"8090:8080"`. | Sửa `ports` của `gateway` thành `"8090:80"` để khớp cổng lắng nghe `80` của Nginx. | `curl -i http://localhost:8090/api/products` và `curl -i http://localhost:8090/actuator/health` |
| 5 | Khi volume trống, `api` có thể chạy trước khi PostgreSQL init xong dẫn đến lỗi khởi động lại; không có trạng thái `healthy` ở `docker compose ps`. | Thiếu `healthcheck` cho `postgres` và `api`; `depends_on` chỉ chờ `service_started`; `gateway` cũng không chờ `api` sẵn sàng; thiếu `restart` policy và giới hạn bộ nhớ cho `api`. | Thêm `healthcheck` cho `postgres` (`pg_isready`) và `api` (`wget` `/actuator/health` kiểm tra `"status":"UP"`), đặt `api` `depends_on: postgres: condition: service_healthy`, `gateway` `depends_on: api: condition: service_healthy`, thêm `restart: unless-stopped` cho cả 3 service và `mem_limit: 512m` cho `api`. | `cp junior/.env.example junior/.env && docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build && docker compose -f junior/docker-compose.yml ps && docker inspect shoplite-csv-api-1 --format "{{.RestartCount}} {{.HostConfig.Memory}}"` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai tên runner (`ubuntu-lastest`)**: Gây lỗi không nhận runner trên GitHub Actions -> sửa thành `ubuntu-latest`.
2. **Thiếu `permissions` ghi GHCR**: Không cấp quyền `packages: write` khiến bước đẩy image bằng `GITHUB_TOKEN` có thể bị từ chối (`403`) -> bổ sung `permissions: contents: read, packages: write`.
3. **Bước test chạy sai thư mục (`./gradlew test`)**: `gradlew` nằm trong `app/`, chạy ở root gây lỗi `No such file or directory` -> tách riêng job `test` với `working-directory: app`, `cache: gradle`, `chmod +x gradlew` và cấu hình job `image` dùng `needs: test` để chỉ đẩy image khi test xanh.
4. **Sai địa chỉ registry (`ghcr.com`)**: Đăng nhập nhầm domain -> sửa thành `ghcr.io`.
5. **Sai đường dẫn `file: Dockerfile`**: Với `context: ./app`, `docker/build-push-action@v6` tìm `file` theo workspace root -> sửa thành `file: ./app/Dockerfile` và thêm `docker/setup-buildx-action@v3`.
6. **Tên repository GHCR chứa chữ hoa**: `${{ github.repository_owner }}` (`Thiencc03-07-2006`) có chữ hoa, vi phạm chuẩn OCI/GHCR -> thêm bước chuyển lowercase bằng `tr '[:upper:]' '[:lower:]'` trước khi gắn tag `ghcr.io/<owner-lowercase>/shoplite-api:<tag>` và tag `latest`.
7. **Hỗ trợ `/api/version` theo tên tag**: Truyền `build-args: APP_VERSION=${{ github.ref_name }}` vào `app/Dockerfile` khi build release image.

**Lệnh kiểm chứng pipeline release (chạy sau khi push sửa đổi lên GitHub)**:
- Tạo và đẩy tag thử nghiệm trên `main`: `git tag deploy-1 && git push origin deploy-1`
- Kiểm tra trên tab Actions của repository, chuyển Package visibility thành Public trên GitHub Packages, sau đó kiểm chứng image:
  `docker run --rm -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/thiencc03-07-2006/shoplite-api:deploy-1`
  `curl -i http://localhost:8080/actuator/health`
  `curl -i http://localhost:8080/api/version`

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Khảo sát repository hiện tại, đối chiếu toàn bộ yêu cầu đề 03 và chỉ ra các điểm thiếu hoặc sai. | AI kiểm tra cấu trúc file, lịch sử Git, phát hiện các lỗi: `intern/run_nginx.sh` đặt sai tên `nghix-tinh`, `.gitignore` còn ngoại lệ `!junior/.env`, `app/Dockerfile` rỗng, thiếu `docker-compose.yml` gốc + `.env.example` + `ci.yml`, các lỗi trong `junior/docker-compose.yml` và `.github/workflows/release.yml`. | **Giữ** toàn bộ kết quả đối chiếu đã xác minh trực tiếp từ file thực tế; bỏ qua thao tác chỉnh sửa `.gitignore` vì đã được commit trước đó ở `bd74a9a`. |
| 2 | Thiết kế `app/Dockerfile` multi-stage đạt yêu cầu JRE 17, UID 1001, <= 350 MB và chạy được với profile `local`. | AI ban đầu gợi ý dùng `eclipse-temurin:17-jre-alpine` cho stage runtime; sau khi ghi nhận dung lượng `DISK USAGE` trên Docker Desktop 29 là `365MB` (> `350MB`), AI đề xuất chuyển sang `alpine:3.21` + `apk add openjdk17-jre-headless` rồi chuyển sang dùng `jlink` từ `gradle:8.10.2-jdk17-alpine` sang `alpine:3.21`. | **Loại bỏ** phương án `eclipse-temurin:17-jre-alpine` (do `DISK USAGE` 365 MB vượt 350 MB trên Docker 29) và **loại bỏ** `apk add openjdk17-jre-headless` (do tải chậm từ CDN); **giữ** phương án `jlink` + `alpine:3.21` vì nhỏ gọn (~200 MB disk usage), chỉ có JRE 17, không JDK/Gradle/mã nguồn và chạy bằng UID `1001`. |
| 3 | Hoàn thiện `docker-compose.yml`, `.env.example`, `.github/workflows/ci.yml`, `junior/docker-compose.yml` và `.github/workflows/release.yml` theo đề (gồm cả phần nâng cao). | AI đề xuất: ánh xạ 4 khóa `.env` ở compose gốc; dùng `wget` trong `healthcheck` của `api` ở `junior/docker-compose.yml`, thêm `depends_on` `service_healthy`, `restart: unless-stopped`, `mem_limit: 512m`; tách job `test` và `image` trong `release.yml`, ép lowercase owner, gắn thêm tag `latest` và truyền `build-args: APP_VERSION=${{ github.ref_name }}`. | **Giữ** các cấu hình phù hợp đề; **bỏ** phương án dùng `curl` trong `healthcheck` của `api` vì `alpine:3.21` chỉ có sẵn `wget` (BusyBox), tránh cài thêm gói ngoài. Đã chạy kiểm chứng cục bộ cho Gradle, `intern/`, `app/Dockerfile`, `docker-compose.yml` gốc và `junior/`; riêng `release.yml` cần push tag `deploy-*` để xác nhận trên GitHub Actions. |
| 4 | Audit kỹ thuật toàn diện trước khi đẩy bản hoàn thiện cuối và tag `deploy-*`. | AI rà soát lại tất cả 26 tiêu chí, phát hiện trạng thái checkbox trong `bai_lam.md` chưa đồng bộ với `c740fee`, gợi ý siết chặt kiểm tra `"status":"UP"` trong healthcheck của `api` ở `junior/docker-compose.yml` và chuẩn hóa khoảng trắng/LF ở `intern/run_db.sh`. | **Giữ** đề xuất cập nhật checkbox `bai_lam.md`, siết `grep -q '"status":"UP"'` và chuẩn hóa `intern/run_db.sh`; **bỏ** việc viết lại lịch sử tag `v2.0.0` hay commit `43ed171` để tuân thủ nguyên tắc không force-push và không viết lại lịch sử Git. |
