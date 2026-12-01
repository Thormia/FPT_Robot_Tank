# FPT Robot Tank – Xe tăng FPV mini

Xe tăng bánh xích in 3D, điều khiển qua WiFi bằng **Seeed Studio XIAO ESP32S3 Sense**. Mở trình duyệt trên điện thoại hoặc máy tính là vừa xem được camera trực tiếp (FPV) vừa lái được xe.

> **Lưu ý:** Đây **không phải** sản phẩm do tôi thiết kế. Mã nguồn, file STL, sơ đồ mạch và ảnh trong repo đều lấy từ dự án gốc [Robu-In/FPV-ROBO-TANK](https://github.com/Robu-In/FPV-ROBO-TANK). Tôi chỉ tải về, lắp ráp và chạy thử lại. Mã nguồn có sửa một số chỗ cho tương thích với thư viện và phiên bản board ESP32 hiện tại. Phần do tôi tự làm là **video chạy thực tế** bên dưới.

![Robot Tank](Images/IMG_9673.JPG)

*Ảnh: nguồn từ dự án gốc [Robu-In/FPV-ROBO-TANK](https://github.com/Robu-In/FPV-ROBO-TANK).*

## Video chạy thực tế

[![Video demo](Videos/demo.gif)](Videos/demo.mp4)

▶️ Bấm vào ảnh để xem video gốc có âm thanh.

*Video: do tôi tự quay khi chạy thử lại dự án.*

## Video gốc của tác giả

[![Video gốc trên YouTube](https://img.youtube.com/vi/SI4YrXcu4fI/hqdefault.jpg)](https://www.youtube.com/watch?v=SI4YrXcu4fI)

▶️ Bấm vào ảnh để xem trên YouTube: https://www.youtube.com/watch?v=SI4YrXcu4fI

## Tính năng

- ESP32S3 tự phát WiFi (Access Point), không cần router
- Truyền hình ảnh camera trực tiếp (MJPEG) lên trình duyệt
- Điều khiển tiến / lùi / trái / phải / dừng bằng nút trên giao diện web
- Bật/tắt đèn LED
- Toàn bộ khung xe, bánh và xích đều in 3D (file STL kèm theo)

## Cấu trúc thư mục

| Thư mục | Nội dung |
|---|---|
| `Mini_FPV_Robotank/` | Mã nguồn Arduino (`.ino`, web server `app_httpd.cpp`, giao diện `camera_index.h`) |
| `ROBO_Tank_STL/` | File STL để in 3D: khung, bánh chủ động, bánh bị động, xích, giá đỡ, vỏ cảm biến siêu âm |
| `Circuit_diagram/` | Sơ đồ nối dây |
| `Images/` | Ảnh xe hoàn thiện |
| `Videos/` | Video xe chạy thực tế |

## Linh kiện

- 1 × Seeed Studio XIAO ESP32S3 Sense (có module camera)
- 1 × Mạch điều khiển động cơ L293D mini
- 2 × Động cơ giảm tốc N20
- 1 × Pin LiPo 3.7V (nuôi ESP32S3)
- 1 × Pin 9V (nuôi động cơ)
- 2 × Công tắc gạt
- Dây nối, các chi tiết in 3D

## Sơ đồ nối dây

![Circuit Diagram](Circuit_diagram/Robo_Tank_circuit.png)

*Sơ đồ mạch: nguồn từ dự án gốc [Robu-In/FPV-ROBO-TANK](https://github.com/Robu-In/FPV-ROBO-TANK).*

| XIAO ESP32S3 | Mạch L293D | Chức năng |
|---|---|---|
| D0 | IN1 | Động cơ trái – lùi |
| D1 | IN2 | Động cơ trái – tiến |
| D2 | IN3 | Động cơ phải – lùi |
| D3 | IN4 | Động cơ phải – tiến |
| D4 | – | Đèn LED |
| 3V3 / GND | VCC logic / GND | Cấp nguồn logic |

Pin 9V cấp cho động cơ qua cổng nguồn của L293D, còn pin LiPo cấp cho XIAO. Mỗi nguồn có một công tắc riêng. **Nhớ nối GND chung giữa hai nguồn.**

## Nạp code

1. Cài [Arduino IDE](https://www.arduino.cc/en/software), sau đó thêm board **esp32 của Espressif** trong Boards Manager.
2. Mở `Mini_FPV_Robotank/Mini_FPV_Robotank.ino`.
3. Chọn board **XIAO_ESP32S3** và bật **Tools → PSRAM → OPI PSRAM**.
4. (Tuỳ chọn) Đổi tên và mật khẩu WiFi trong file `.ino`:
   ```cpp
   const char* ssid = "esp32";
   const char* password = "123456789A";
   ```
5. Bấm Upload.

## Sử dụng

1. Bật nguồn xe.
2. Trên điện thoại hoặc máy tính, kết nối vào WiFi `esp32` (mật khẩu `123456789A`).
3. Mở trình duyệt và vào `http://192.168.4.1`.
4. Giữ nút để xe chạy, thả ra là xe dừng.

### Các endpoint HTTP

| URL | Chức năng |
|---|---|
| `http://192.168.4.1/` | Giao diện điều khiển |
| `/go`, `/back`, `/left`, `/right`, `/stop` | Điều khiển động cơ |
| `/ledon`, `/ledoff` | Bật / tắt đèn |
| `http://192.168.4.1:81/stream` | Luồng video MJPEG |

## Nguồn gốc & bản quyền

Mọi công sức thiết kế thuộc về tác giả dự án gốc **[Robu-In/FPV-ROBO-TANK](https://github.com/Robu-In/FPV-ROBO-TANK)**. Video hướng dẫn gốc: [YouTube](https://www.youtube.com/watch?v=SI4YrXcu4fI).

| Nội dung | Nguồn |
|---|---|
| Mã nguồn (`Mini_FPV_Robotank/`) | Dự án gốc. Tôi có sửa một số chỗ cho tương thích với thư viện và phiên bản board ESP32 hiện tại, đồng thời chỉnh cho hợp với mạch của mình (tên/mật khẩu WiFi, chân LED, độ phân giải camera) |
| File in 3D (`ROBO_Tank_STL/`) | Dự án gốc |
| Sơ đồ mạch (`Circuit_diagram/`) | Dự án gốc |
| Ảnh (`Images/`) | Dự án gốc |
| Video (`Videos/`) | **Tự quay** |
