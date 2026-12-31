# Vietnam Offline Map

TileServer GL chạy trong một container Docker, đọc dữ liệu MBTiles và PMTiles trên đĩa và trả ảnh bản đồ Việt Nam cho trình duyệt.

**Truy cập qua mạng:** Docker công bố cổng TCP `8790` trên tất cả giao diện IPv4 của máy chủ. Bạn không cần khai báo `MAP_IP` hay tạo tệp `.env`. Dùng IP hoặc tên miền của máy chủ để truy cập, ví dụ `http://192.168.1.50:8790/`.

> Dịch vụ không có đăng nhập và cho phép đọc cả dữ liệu vector. Trước khi khởi động, giới hạn luồng vào theo mạng được phép. Các cổng Docker công bố [có thể bỏ qua quy tắc UFW](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw). Nếu chỉ dùng trên máy cài, thay `0.0.0.0` bằng `127.0.0.1` trong mục `ports`.

## Tải bộ cài đặt

1. [Tải dữ liệu và Docker image trong bộ cài offline](https://github.com/duongnguyen286/vietnam-offline-map/releases/latest/download/TileServer-GL-Viet-Nam.zip). Bản sao Git chỉ có cấu hình và tài liệu.
2. [Tải compose.yaml từ nhánh main](https://raw.githubusercontent.com/duongnguyen286/vietnam-offline-map/main/compose.yaml) và dùng thay bản trong ZIP **v1.0.0**. Bản trong ZIP này chỉ mở cổng trên `127.0.0.1`. Nếu cài ngoại tuyến, chuyển cả hai tệp sang máy đích.

**Đã cài bản cũ trên Ubuntu?** Trong thư mục triển khai, sao lưu cấu hình đã tùy chỉnh. Nếu dùng Git, chạy `git pull --ff-only`. Nếu cài từ ZIP, chỉ thay `compose.yaml` như trên. Sau đó làm theo [mục 6](#6-đổi-cổng-và-xem-từ-máy-khác). Giữ nguyên `server/` và Docker image đang có.

## 1. Giải nén và kiểm tra Docker

Máy đích cần Docker Engine chạy Linux x86-64 và Docker Compose v2. Trên Windows, dùng Docker Desktop ở chế độ Linux containers. Giải nén toàn bộ tệp ZIP, cập nhật `compose.yaml` rồi mở terminal trong thư mục có `compose.yaml`, `server/` và `tileserver-gl.tar`.

```
docker version
docker compose version
docker info --format "{{.OSType}}/{{.Architecture}}"
```

Lệnh đầu phải có cả Client và Server. Kiến trúc thử nghiệm là linux/x86_64. Nếu Docker chưa chạy, mở Docker Desktop hoặc khởi động dịch vụ Docker trên Linux.

## 2. Nạp image và khởi động máy chủ

Chạy lần lượt bốn lệnh dưới đây. Không cần tài khoản dịch vụ bản đồ hay API key. Lệnh đầu nạp image từ ổ đĩa. Lệnh kiểm tra cấu hình sẽ không in gì khi thành công.

```
docker image load --input tileserver-gl.tar
docker compose config --quiet
docker compose up -d --wait --wait-timeout 120 --pull never
docker compose ps
```

Chờ dịch vụ tiles báo healthy. Docker ánh xạ cổng 8790 của máy đang cài sang cổng 8080 trong container. Nếu cổng đã được dùng, xem mục 6.

## 3. Xem bản đồ ngay trên máy cài

Mở [http://127.0.0.1:8790/](http://127.0.0.1:8790/) rồi chọn nút Raster của mục Viet Nam. Bạn cũng có thể mở trực tiếp các liên kết sau khi máy chủ chạy.

[Bản đồ Việt Nam mức 6](http://127.0.0.1:8790/styles/vietnam/?raster#6/15.5/109.5) để kiểm tra nhãn Hoàng Sa, Trường Sa và Biển Đông.

[Hồ Hoàn Kiếm](http://127.0.0.1:8790/styles/vietnam/?raster#16/21.0288/105.8510) để kiểm tra đường phố, hồ nước và tên tiếng Việt.

[Trạng thái máy chủ](http://127.0.0.1:8790/health) phải trả về OK. Kiểm tra thêm ảnh ở địa chỉ dưới đây để xác nhận bộ kết xuất hoạt động.

```
http://127.0.0.1:8790/styles/vietnam/13/6504/3606.png
```

Nếu Docker chạy trên máy chủ từ xa, hãy xem mục 6. Địa chỉ 127.0.0.1 luôn chỉ máy đang mở trình duyệt.

## 4. Chuẩn bị dữ liệu và cấu hình bản đồ

Giữ nguyên cấu trúc bên dưới khi cập nhật dữ liệu. Dùng phiên bản `compose.yaml` và tài liệu đi kèm trên nhánh `main` để truy cập qua mạng.

| Tệp hoặc thư mục | Vai trò |
| --- | --- |
| compose.yaml | Chạy một container maptiler/tileserver-gl:v5.8.0 với hai CPU và giới hạn bộ nhớ 1.200 MiB. |
| tileserver-gl.tar | Image TileServer GL đầy đủ để cài khi máy không có Internet. Bản light không kết xuất ảnh PNG. |
| server/mbtiles/vietnam.mbtiles | Nguồn vector Việt Nam. Tệp trong gói có mức thu phóng từ 3 đến 13. |
| server/pmtiles/world-z0-6.pmtiles | Nền thế giới khi thu nhỏ bản đồ. |
| server/config.json | Khai báo hai nguồn dữ liệu vn và world, đường dẫn tài nguyên và kiểu hiển thị vietnam. |
| server/styles/vietnam.json | Quy tắc vẽ đường, nước, địa danh và nhãn biển đảo. |
| server/fonts/ và server/sprites/ | Phông chữ và biểu tượng được lưu tại máy. |

## 5. Nếu cần dựng lại gói trên máy có Internet

Tải đúng image theo [hướng dẫn chính thức của TileServer GL](https://tileserver.readthedocs.io/en/latest/installation.html). Nếu máy cài không có Internet, chạy cả hai lệnh trên máy Linux x86-64 hoặc Docker Desktop dùng Linux x86-64, sau đó chuyển tệp TAR cùng thư mục server/ và compose.yaml.

```
docker pull maptiler/tileserver-gl:v5.8.0
docker image save -o tileserver-gl.tar maptiler/tileserver-gl:v5.8.0
```

Tại [trang tải dữ liệu OpenGIS.VN](https://maps.opengis.vn/download/), đọc điều kiện sử dụng rồi chọn MBTiles Việt Nam và PMTiles nền thế giới. Giữ bản sao thư mục server/ trước khi thay hai tệp theo bảng trên. Không tải hàng loạt ảnh từ API công cộng.

Giữ kiểu hiển thị cục bộ nếu lớp dữ liệu tương thích. Nguồn Việt Nam dùng mbtiles://{vn}, nền thế giới dùng pmtiles://{world}. Kiểm tra đường dẫn fonts và sprites trước khi đổi kiểu. Tệp định dạng mặc định của nhà cung cấp có thể còn trỏ tới dịch vụ bên ngoài.

## 6. Đổi cổng và xem từ máy khác

Mặc định `0.0.0.0:8790` trên máy chủ chuyển tới cổng `8080` trong container. Để dùng cổng khác, thêm hoặc sửa dòng sau trong tệp `.env` cạnh `compose.yaml`. Ví dụ với cổng 9000:

```dotenv
MAP_PORT=9000
```

Sau khi đổi cổng hoặc nâng cấp từ bản cũ, chạy trong thư mục dự án. Compose sẽ tạo lại container trong thời gian ngắn. Chỉ chạy `docker compose restart` sẽ không cập nhật ánh xạ cổng.

```sh
docker compose config --quiet
docker compose up -d --force-recreate --wait --wait-timeout 120 --pull never tiles
docker compose port tiles 8080
```

Kết quả dự kiến là `0.0.0.0:9000` với ví dụ trên, hoặc `0.0.0.0:8790` khi dùng mặc định. Trên Ubuntu, dùng `hostname -I` để tìm địa chỉ máy chủ mà máy khách truy cập được. Từ máy khác, thay IP và cổng mẫu bên dưới rồi kiểm tra:

```sh
curl -fsS http://192.168.1.50:9000/health
curl -fsS http://192.168.1.50:9000/styles/vietnam.json
```

Lệnh đầu trả về `OK`. Kiểm tra trường `tiles` của lệnh thứ hai và mở `http://192.168.1.50:9000/` trên trình duyệt. Nếu chỉ truy cập được tại máy chủ, kiểm tra định tuyến và luật cho phép TCP từ mạng máy khách.

TileServer GL tạo URL theo địa chỉ mà máy khách gọi. Khi dùng reverse proxy, cấu hình proxy ghi đè các header chuyển tiếp bằng giá trị tin cậy. Có thể đặt `TILESERVER_GL_ALLOWED_HOSTS` trong `.env` theo [.env.example](.env.example) để [giới hạn tên máy dùng khi tạo URL tuyệt đối](https://github.com/maptiler/tileserver-gl/blob/v5.8.0/README.md). Tùy chọn này không kiểm soát quyền truy cập. Với dịch vụ công khai, dùng HTTPS, xác thực và giới hạn truy cập trực tiếp vào cổng Docker.

## 7. Vận hành và xử lý lỗi

| Nhu cầu | Lệnh hoặc thao tác |
| --- | --- |
| Kiểm tra dịch vụ | docker compose ps |
| Xem 60 dòng nhật ký | docker compose logs --tail 60 tiles |
| Dừng và mở lại | docker compose stop rồi docker compose start |
| Áp dụng thay đổi dữ liệu | docker compose restart tiles, chờ healthy rồi nhấn Ctrl+F5. Mỗi lần khởi động, thư mục server/ được sao chép vào ổ dữ liệu Docker. |
| Lỗi 500 hoặc 503 | Kiểm tra log. Với Font load error, khôi phục server/fonts/. Nếu quá thời gian, kiểm tra RAM của Docker, tệp dữ liệu và kiểu bản đồ. |
| Thiếu chi tiết đường phố | Mức 14–19 dùng dữ liệu mức 13 để vẽ phóng lớn. Muốn thêm đối tượng cần nguồn có mức chi tiết cao hơn. |

## 8. Đường dẫn ảnh cho ứng dụng

Trong mẫu [đường dẫn ảnh PNG của TileServer GL](https://tileserver.readthedocs.io/en/latest/endpoints.html), thay địa chỉ và cổng bằng thông tin máy chủ thực tế. Leaflet tự điền `{z}`, `{x}`, `{y}`. Nếu giao diện dùng HTTPS, phục vụ bản đồ qua HTTPS, ưu tiên cùng tên miền.

```
http://192.168.1.50:8790/styles/vietnam/{z}/{x}/{y}.png
```

Giữ ghi nguồn © OpenGIS.VN — maps.opengis.vn và © OpenStreetMap contributors (ODbL). Giữ nguyên nhãn và đường viền các quần đảo. Đối chiếu bản đồ tham khảo với nguồn được đơn vị phê duyệt trước khi sử dụng chính thức.
