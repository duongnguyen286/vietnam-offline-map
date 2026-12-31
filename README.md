# Bản đồ Việt Nam ngoại tuyến với TileServer GL

**[Tải bộ cài TileServer-GL-Viet-Nam.zip · v1.0.1](https://github.com/duongnguyen286/vietnam-offline-map/releases/download/v1.0.1/TileServer-GL-Viet-Nam.zip)**

Chỉ cần chuyển **một tệp ZIP** đến máy đã cài Docker. Gói có sẵn image TileServer GL, `compose.yaml`, dữ liệu bản đồ, phông chữ, biểu tượng và hướng dẫn Word. Máy chủ có thể chạy khi không có Internet. Trên GitHub, hãy chọn đúng tệp ZIP ở liên kết trên vì mục `Source code` chỉ chứa mã nguồn và tài liệu.

Docker mở cổng TCP `8790` trên mọi giao diện IPv4 của máy chủ (`0.0.0.0`). **Không cần đặt `MAP_IP` hay tạo `.env`.** TileServer GL tạo đường dẫn ảnh theo địa chỉ mà trình duyệt dùng để truy cập.

> Dịch vụ cho phép đọc cả ảnh và dữ liệu vector mà không cần đăng nhập. Hãy giới hạn cổng theo mạng được phép trước khi chạy. Trên Ubuntu, [cổng Docker có thể bỏ qua quy tắc UFW](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw).

## 1. Cài đặt trên Ubuntu

Máy chủ cần Docker Engine cho Linux x86-64, Docker Compose v2 có hỗ trợ `--wait` và công cụ giải nén ZIP. Nếu đã chạy bản cũ, xem [cách nâng cấp](#nang-cap) trước khi giải nén.

Mở terminal tại thư mục chứa tệp vừa tải.

```sh
unzip TileServer-GL-Viet-Nam.zip
cd TileServer-GL-Viet-Nam
docker version
docker compose version
```

Khi `docker version` hiển thị cả Client và Server, nạp image từ tệp và khởi động dịch vụ.

```sh
docker image load --input tileserver-gl.tar
docker compose config --quiet
docker compose up -d --wait --wait-timeout 120 --pull never
docker compose ps
docker compose port tiles 8080
curl -fsS http://localhost:8790/health
```

Kết quả mong đợi là dịch vụ `tiles` ở trạng thái `healthy`, cổng `0.0.0.0:8790` và phản hồi `OK`. Cổng `8080` nằm trong container. Nếu cổng `8790` đã có dịch vụ khác dùng, xem [cách đổi cổng](#doi-cong).

Trên Windows, chọn Linux containers trong Docker Desktop, giải nén bằng File Explorer rồi mở PowerShell trong thư mục có `compose.yaml`. Dùng các lệnh Docker như trên và thay `curl` bằng `curl.exe`.

## 2. Mở bản đồ từ máy khác

Trên Ubuntu, chạy `hostname -I` hoặc `ip -br -4 addr`. Chọn IP của card mạng mà máy khách có thể kết nối, hoặc dùng tên miền đã trỏ đến máy chủ. Bỏ qua địa chỉ của cầu mạng Docker.

Thay `<may-chu>` trong các địa chỉ dưới đây bằng IP hoặc tên miền đó, bỏ cả hai dấu ngoặc. Dùng `localhost` khi trình duyệt chạy ngay trên máy chủ. `0.0.0.0` chỉ cho biết Docker đang lắng nghe trên mọi giao diện IPv4.

| Mục cần kiểm tra | Địa chỉ mở trong trình duyệt |
| --- | --- |
| Trạng thái trả về `OK` | `http://<may-chu>:8790/health` |
| Trang chủ, chọn **Raster** ở mục **Viet Nam** | `http://<may-chu>:8790/` |
| Việt Nam, Hoàng Sa và Trường Sa | `http://<may-chu>:8790/styles/vietnam/?raster#6/15.5/109.5` |
| Khu vực Hồ Hoàn Kiếm | `http://<may-chu>:8790/styles/vietnam/?raster#16/21.0288/105.8510` |
| Một ảnh PNG để kiểm tra kết xuất | `http://<may-chu>:8790/styles/vietnam/13/6504/3606.png` |

<a id="doi-cong"></a>
## 3. Đổi cổng nếu cần

Để chuyển sang cổng `9000`, tạo hoặc sửa tệp `.env` cạnh `compose.yaml`. Thêm hoặc cập nhật dòng sau.

```dotenv
MAP_PORT=9000
```

Chạy các lệnh sau trong thư mục cài đặt để Docker tạo lại container với cổng mới.

```sh
docker compose config --quiet
docker compose up -d --force-recreate --wait --wait-timeout 120 --pull never tiles
docker compose port tiles 8080
```

Khi lệnh cuối trả về `0.0.0.0:9000`, kiểm tra `http://<may-chu>:9000/health` từ máy khách. Cập nhật cổng trong quy tắc mạng và ứng dụng. Lệnh `docker compose restart` giữ nguyên ánh xạ cổng cũ.

<a id="nang-cap"></a>
## 4. Nâng cấp máy đang chạy

1. Sao lưu thư mục cũ, đặc biệt là `.env`, kiểu bản đồ và dữ liệu đã tùy chỉnh. Giải nén **toàn bộ ZIP mới vào một thư mục riêng**.
2. Nếu đã đổi cổng, đặt lại `MAP_PORT` trong `.env` của thư mục mới. Kiểm tra các tùy chỉnh cần giữ. Có thể chạy `sha256sum -c SHA256SUMS.txt --quiet` trong thư mục mới trước khi sửa tệp để kiểm tra gói.
3. Trong thư mục cũ, chạy `docker compose down` khi có thể tạm dừng dịch vụ.
4. Trong thư mục mới có `compose.yaml`, chạy các lệnh từ `docker image load` ở mục 1. Nếu cổng đã thay đổi, thay `8790` trong lệnh kiểm tra. Kiểm tra lại từ máy khách theo mục 2.

Để quay lại, chạy `docker compose down` trong thư mục mới rồi chạy `docker compose up -d --pull never` trong thư mục cũ.

## 5. Tích hợp với Leaflet

Dùng [mẫu URL ảnh PNG](https://tileserver.readthedocs.io/en/latest/endpoints.html) sau, thay `<may-chu>` và cổng theo nơi triển khai. Leaflet tự điền `{z}`, `{x}` và `{y}`.

```text
http://<may-chu>:8790/styles/vietnam/{z}/{x}/{y}.png
```

Nếu ứng dụng dùng HTTPS, hãy đặt bản đồ sau proxy HTTPS, ưu tiên cùng tên miền. Giới hạn truy cập trực tiếp vào cổng Docker. Có thể cấu hình `TILESERVER_GL_ALLOWED_HOSTS` trong `.env` để kiểm soát tên máy dùng khi tạo URL. Biến này không xác thực người dùng.

Giữ đầy đủ ghi nguồn trong trường `attribution` của `/styles/vietnam.json`, bao gồm © OpenGIS.VN — maps.opengis.vn và © OpenStreetMap contributors (ODbL). Giữ nguyên nhãn, đường viền các quần đảo và đối chiếu với nguồn được đơn vị phê duyệt trước khi sử dụng chính thức.

## 6. Vận hành và xử lý lỗi

| Hiện tượng hoặc nhu cầu | Cách kiểm tra và xử lý |
| --- | --- |
| Chỉ máy chủ mở được bản đồ | Kiểm tra `docker compose port tiles 8080`, IP, định tuyến, tường lửa và quy tắc mạng của máy chủ. Thử đường dẫn `/health` từ máy khách. |
| Dịch vụ chưa sẵn sàng hoặc ảnh trả lỗi 500, 503 | Xem `docker compose logs --tail 60 tiles`. Kiểm tra RAM, tệp dữ liệu và thư mục `server/fonts/` nếu có lỗi phông chữ. |
| Cần dừng hoặc bật lại | Chạy `docker compose stop` hoặc `docker compose start`. |
| Đã cập nhật nội dung trong `server/` | Chạy `docker compose restart tiles`. Khi khởi động, container sao chép dữ liệu vào ổ lưu trữ của Docker. Chờ `healthy` rồi tải lại trang. |
| Phóng to nhưng không thấy thêm đường | Dữ liệu Việt Nam có mức 3–13. Các mức 14–19 vẽ phóng lớn từ mức 13. |

## 7. Thành phần trong bộ cài

| Tệp hoặc thư mục | Vai trò |
| --- | --- |
| `compose.yaml` và `.env.example` | Cấu hình chạy dịch vụ và mẫu tùy chọn nếu cần đổi cổng. |
| `tileserver-gl.tar` | Image `maptiler/tileserver-gl:v5.8.0` cho Linux x86-64, hỗ trợ kết xuất PNG. |
| `server/mbtiles/vietnam.mbtiles` | Dữ liệu vector Việt Nam. |
| `server/pmtiles/world-z0-6.pmtiles` | Nền thế giới khi thu nhỏ. |
| `server/config.json` và `server/styles/vietnam.json` | Nguồn dữ liệu, kiểu hiển thị và nhãn bản đồ. |
| `server/fonts/` và `server/sprites/` | Phông chữ và biểu tượng cục bộ. |
| `SHA256SUMS.txt` | Mã kiểm tra cho từng tệp trong gói. |

Khi cần cập nhật dữ liệu, xem [nguồn OpenGIS.VN](https://maps.opengis.vn/download/) và điều kiện sử dụng. Sao lưu `server/`, kiểm tra các lớp dữ liệu có tương thích với kiểu hiển thị hiện tại và giữ đường dẫn tài nguyên cục bộ để chạy ngoại tuyến.
