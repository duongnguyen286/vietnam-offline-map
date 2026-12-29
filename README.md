# Vietnam Offline Map

Triển khai bản đồ Việt Nam offline bằng TileServer GL và Docker.

## Tải bộ cài đặt

[Download bản đồ offline đầy đủ](https://github.com/duongnguyen286/vietnam-offline-map/releases/latest/download/TileServer-GL-Viet-Nam.zip)

## Công nghệ sử dụng

- Docker
- TileServer GL
- MBTiles
- PMTiles
- OpenGIS.VN

# Cài bản đồ Việt Nam với TileServer GL trên Docker

Gói TileServer-GL-Viet-Nam.zip chạy một container để tạo ảnh bản đồ PNG trên máy của bạn. Gói đã có dữ liệu Việt Nam và image Docker cho Linux x86-64. Máy đích cần có Docker Engine và Docker Compose v2. Trên Windows, dùng Docker Desktop ở chế độ Linux containers.

## 1. Giải nén và kiểm tra Docker

Giải nén toàn bộ tệp ZIP. Mở PowerShell hoặc terminal trong thư mục TileServer-GL-Viet-Nam chứa compose.yaml. Không chạy lệnh bên trong cửa sổ xem tệp nén.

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

Gói ZIP đã có đủ các tệp dưới đây. Nếu chỉ muốn cài và xem bản đồ, giữ nguyên cấu trúc này. Khi cập nhật bản đồ, dùng bảng để đối chiếu đúng nguồn với đúng tệp.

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

Mặc định chỉ máy cài đặt truy cập được dịch vụ. Để đổi cổng, tạo tệp .env cạnh compose.yaml, nhập MAP_PORT=8791, lưu lại và chạy lệnh khởi động ở mục 2. Thay 8790 bằng 8791 trong toàn bộ địa chỉ và lệnh kiểm tra.

Nếu đã có quyền SSH vào máy chủ Linux, dùng [chuyển tiếp cổng SSH](https://man.openbsd.org/ssh.1) trên máy cá nhân. Thay ten_dang_nhap và may_chu bằng thông tin thực tế. Giữ terminal mở trong lúc xem bản đồ.

```
ssh -N -L 127.0.0.1:8790:127.0.0.1:8790 ten_dang_nhap@may_chu
```

Mở liên kết ở mục 3 trên máy cá nhân. Gói này cho phép đọc cả dữ liệu vector phục vụ xem thử. Trước khi mở cho mạng cơ quan, nên đặt sau cổng truy cập có HTTPS và xác thực, giới hạn đường dẫn và quyền truy cập.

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

Khi tích hợp với Leaflet, thay {z}, {x}, {y} theo [quy ước ảnh PNG của TileServer GL](https://tileserver.readthedocs.io/en/latest/endpoints.html). Đường dẫn dưới áp dụng khi trình duyệt và máy chủ ở cùng máy hoặc đã nối SSH.

```
http://127.0.0.1:8790/styles/vietnam/{z}/{x}/{y}.png
```

Giữ ghi nguồn © OpenGIS.VN — maps.opengis.vn và © OpenStreetMap contributors (ODbL). Giữ nguyên nhãn và đường viền các quần đảo. Đối chiếu bản đồ tham khảo với nguồn được đơn vị phê duyệt trước khi sử dụng chính thức.
