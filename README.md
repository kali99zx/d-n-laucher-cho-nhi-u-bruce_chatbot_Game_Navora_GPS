[README_BRUCE_MOD_NAOYA_AI (2).md](https://github.com/user-attachments/files/35685803/README_BRUCE_MOD_NAOYA_AI.2.md)
<div align="center">

<img src="assets/bruce-mod-naoya-banner.svg" alt="BRUCE MOD - NAOYA AI" width="100%">

[![Firmware](https://img.shields.io/badge/Firmware-Bruce%201.7.0-1769aa?style=for-the-badge)](#thong-tin-du-an)
[![Platform](https://img.shields.io/badge/Platform-ESP32--S3-24292e?style=for-the-badge&logo=espressif)](#phan-cung-va-pinout)
[![Display](https://img.shields.io/badge/Display-ST7789-0a8f84?style=for-the-badge)](#man-hinh-st7789)
[![Status](https://img.shields.io/badge/Status-Prototype-orange?style=for-the-badge)](#trang-thai-du-an)

**Giao diện tùy biến NAOYA AI và tài liệu phần cứng cho thiết bị ESP32**

</div>

---

## ⚡ Tổng quan nhanh

| Hạng mục | Thông tin |
|---|---|
| Tên dự án | **BRUCE MOD · NAOYA AI** |
| Firmware hiển thị trên ảnh | **Bruce 1.7.0** |
| Nền tảng | ESP32; pinout theo cấu hình ESP32-S3 do dự án cung cấp |
| Màn hình | ST7789 |
| Giao tiếp ngoại vi | HSPI dùng chung, I2S, USB, UART |
| Module được bố trí chân | MicroSD, CC1101, NRF24 |
| Giao diện quan sát được | Màn hình khởi động NAOYA AI và menu “BỘ CÔNG CỤ BLE” |
| Trạng thái | Bản tùy biến / prototype; cần kiểm thử từng chức năng |

> **Lưu ý về xác minh:** Ảnh thiết bị cho thấy dòng Bruce 1.7.0, màn hình khởi động mang nhãn Naoya AI và trang menu “BỘ CÔNG CỤ BLE”. Bảng GPIO bên dưới được chép theo pinout người phát triển cung cấp. Model PCB chính xác, cấu hình build và trạng thái vận hành của từng ngoại vi cần được xác minh trên thiết bị thực tế.

## 📸 Hình ảnh thực tế

### Màn hình khởi động NAOYA AI

<p align="center">
  <img src="assets/naoya-ai-boot-screen.jpg" alt="Màn hình khởi động NAOYA AI trên thiết bị" width="76%">
</p>

### Menu bộ công cụ BLE

<p align="center">
  <img src="assets/ble-tools-menu.jpg" alt="Menu bộ công cụ BLE trên thiết bị" width="76%">
</p>

## 🧭 Mục lục

- [Tổng quan nhanh](#-tong-quan-nhanh)
- [Hình ảnh thực tế](#-hinh-anh-thuc-te)
- [Mục tiêu dự án](#muc-tieu-du-an)
- [Phần cứng và pinout](#phan-cung-va-pinout)
  - [Nút bấm](#1-nut-bam)
  - [Màn hình ST7789](#2-man-hinh-st7789)
  - [MicroSD và bus SPI dùng chung](#3-microsd-va-bus-spi-dung-chung-hspi)
  - [Âm thanh I2S](#4-am-thanh-i2s)
  - [Pin, sạc, LED, USB và UART](#5-pin-sac-led-usb-va-uart)
- [Sơ đồ khối kết nối](#so-do-khoi-ket-noi)
- [Lưu ý phần cứng](#luu-y-phan-cung)
- [Build và nạp firmware](#build-va-nap-firmware)
- [Kiểm thử](#kiem-thu)
- [An toàn và sử dụng có trách nhiệm](#an-toan-va-su-dung-co-trach-nhiem)
- [Giấy phép và ghi công](#giay-phep-va-ghi-cong)
- [Lộ trình](#lo-trinh)

## Mục tiêu dự án

**BRUCE MOD – NAOYA AI** là bản tùy biến giao diện và cấu hình phần cứng dành cho thiết bị ESP32. Dự án tập trung vào nhận diện riêng NAOYA AI, bố cục menu trên màn hình nhỏ và tài liệu hóa các ngoại vi được nối với bo mạch.

Các mục tiêu chính:

- Tạo màn hình khởi động có nhận diện **NAOYA AI**.
- Tài liệu hóa pinout để việc lắp ráp, kiểm tra và bảo trì nhất quán.
- Tổ chức các giao tiếp màn hình, thẻ nhớ, âm thanh và module mở rộng.
- Ghi nhận trạng thái kiểm thử thay vì mặc định mọi chức năng trong menu đều đã hoạt động.

## Phần cứng và pinout

### 1. Nút bấm

Tất cả nút bấm dùng kiểu **Active-LOW**: khi nhấn, chân GPIO được kéo xuống **GND**. Khi nhả, đầu vào cần được giữ ở mức logic HIGH bằng cấu hình pull-up phù hợp.

| Nút | GPIO | Chức năng / lưu ý |
|---|---:|---|
| UP | `GPIO48` | Di chuyển lên |
| DOWN | `GPIO21` | Di chuyển xuống |
| LEFT | `GPIO47` | Di chuyển sang trái |
| RIGHT | `GPIO14` | Di chuyển sang phải |
| A | `GPIO0` | OK / Chọn. **Không giữ khi cắm nguồn hoặc reset.** |
| B | `GPIO9` | Back / Thoát. Theo cấu hình dự án, giữ khi bật nguồn để vào Recovery Launcher. |

### 2. Màn hình ST7789

| Tín hiệu màn hình | GPIO |
|---|---:|
| LCD MOSI (SDA) | `GPIO42` |
| LCD SCLK (SCL) | `GPIO41` |
| LCD CS | `GPIO2` |
| LCD DC | `GPIO43` |
| LCD RST | `GPIO44` |
| LCD BL (đèn nền) | `GPIO1` |

### 3. MicroSD và bus SPI dùng chung (HSPI)

MicroSD, CC1101 và NRF24 dùng chung các đường bus dữ liệu SPI; mỗi thiết bị có chân CS riêng theo pinout dưới đây.

| Đường bus chung | GPIO |
|---|---:|
| SPI MOSI (SD / CC1101 / NRF24) | `GPIO17` |
| SPI MISO (SD / CC1101 / NRF24) | `GPIO40` |
| SPI SCK (SD / CC1101 / NRF24) | `GPIO38` |

| Thiết bị | Tín hiệu | GPIO |
|---|---|---:|
| MicroSD | CS | `GPIO39` |
| CC1101 | CS | `GPIO10` |
| CC1101 | GDO0 | `GPIO11` |
| NRF24 | CS | `GPIO12` |
| NRF24 | CE | `GPIO13` |

> Các thiết bị trên dùng chung MOSI/MISO/SCK nhưng không dùng chung CS. Khi tích hợp firmware, cần bảo đảm chỉ chọn thiết bị cần giao tiếp và các CS còn lại ở trạng thái không được chọn. Kiểm tra mức logic và sơ đồ module thực tế trước khi cấp nguồn.

### 4. Âm thanh I2S

| Khối âm thanh | Tín hiệu | GPIO |
|---|---|---:|
| Loa | BCK | `GPIO15` |
| Loa | WS / WCLK | `GPIO16` |
| Loa | DATA / DOUT | `GPIO7` |
| Micro | CLK / BCK | `GPIO5` |
| Micro | WS | `GPIO4` |
| Micro | DATA | `GPIO6` |

### 5. Pin, sạc, LED, USB và UART

| Chức năng | GPIO | Ghi chú |
|---|---:|---|
| Đo pin (ADC) | `GPIO8` | Đọc tín hiệu đo pin theo mạch chia áp của board |
| Báo sạc | `GPIO18` | Active-LOW |
| LED trạng thái | `GPIO3` | LED báo trạng thái |
| USB D− | `GPIO19` | Đường dữ liệu USB |
| USB D+ | `GPIO20` | Đường dữ liệu USB |
| UART TX ngoài | `GPIO45` | TX từ thiết bị |
| UART RX ngoài | `GPIO46` | RX vào thiết bị |

## Sơ đồ khối kết nối

```mermaid
flowchart TB
    MCU[ESP32 / cấu hình GPIO của dự án]
    BTN[Nút bấm Active-LOW\nGPIO48, 21, 47, 14, 0, 9]
    LCD[Màn hình ST7789\nMOSI 42 · SCLK 41 · CS 2\nDC 43 · RST 44 · BL 1]
    SPI[Bus HSPI dùng chung\nMOSI 17 · MISO 40 · SCK 38]
    SD[MicroSD\nCS 39]
    CC[CC1101\nCS 10 · GDO0 11]
    NRF[NRF24\nCS 12 · CE 13]
    I2S[Âm thanh I2S\nLoa: 15/16/7 · Mic: 5/4/6]
    SYS[Pin / Sạc / LED / USB / UART\n8 · 18 · 3 · 19/20 · 45/46]
    MCU --> BTN
    MCU --> LCD
    MCU --> SPI
    SPI --> SD
    SPI --> CC
    SPI --> NRF
    MCU --> I2S
    MCU --> SYS
```

## Lưu ý phần cứng

1. **GND chung:** các module ngoại vi cần tham chiếu chung GND với bo mạch, trừ khi thiết kế có cách ly riêng.
2. **Mức logic:** xác nhận module tương thích mức logic của bo mạch trước khi kết nối; không mặc định mọi module đều chịu được 5 V ở chân tín hiệu.
3. **Nút A / GPIO0:** không nhấn giữ khi cấp nguồn hoặc reset theo quy tắc khởi động của dự án.
4. **Nút B / GPIO9:** thao tác Recovery Launcher theo mô tả cấu hình; chỉ thực hiện khi cần khôi phục.
5. **Bus SPI:** SD, CC1101 và NRF24 có đường bus chung, mỗi module dùng CS riêng. Kiểm tra xung đột CS và tốc độ SPI trong cấu hình firmware.
6. **USB D− / D+:** giữ nguyên đường USB theo thiết kế của board; tránh đấu tải ngoại vi tùy tiện vào hai đường này.
7. **Pin ADC:** hệ số chia áp và giới hạn điện áp ADC phụ thuộc mạch thực tế; cần xác minh trước khi đọc pin.

## Build và nạp firmware

README hiện chưa có mã nguồn BRUCE MOD, file firmware `.bin`, cấu hình partition hoặc tên board chính xác. Vì vậy chưa đưa lệnh build/nạp cụ thể để tránh nạp sai firmware hoặc sai địa chỉ Flash.

Trước khi phát hành bản build, cần bổ sung:

- Tên/model bo mạch và biến thể ESP32 chính xác.
- Phiên bản Bruce nền và commit/tag được tùy biến.
- Framework / toolchain và phiên bản đã dùng để build.
- Cấu hình màn hình ST7789, nút bấm và các ngoại vi.
- Sơ đồ partition và địa chỉ nạp đã kiểm thử.
- File firmware, checksum SHA-256 và hướng dẫn khôi phục.

## Kiểm thử

| Hạng mục | Dữ liệu hiện có | Trạng thái |
|---|---|---|
| Màn hình khởi động NAOYA AI | Có ảnh thực tế | Đã ghi nhận qua ảnh |
| Firmware Bruce 1.7.0 | Dòng phiên bản xuất hiện trong ảnh | Đã ghi nhận qua ảnh |
| Menu BỘ CÔNG CỤ BLE | Có ảnh menu | Đã ghi nhận qua ảnh |
| Nút UP/DOWN/LEFT/RIGHT/A/B | Có pinout do dự án cung cấp | Cần kiểm tra từng nút |
| Màn hình ST7789 | Có pinout do dự án cung cấp | Cần kiểm tra hiển thị / cảm ứng nếu có |
| MicroSD / HSPI | Có pinout do dự án cung cấp | Cần kiểm tra đọc/ghi và xung đột bus |
| CC1101 / NRF24 | Có pinout do dự án cung cấp | Cần xác minh module và driver |
| Loa / Micro I2S | Có pinout do dự án cung cấp | Cần kiểm tra thu/phát âm thanh |
| Đo pin / báo sạc / LED / USB / UART | Có pinout do dự án cung cấp | Cần kiểm tra từng tín hiệu |

## An toàn và sử dụng có trách nhiệm

Bruce là firmware có các công cụ kiểm thử bảo mật và giao tiếp không dây. Chỉ sử dụng thiết bị trong môi trường thử nghiệm hợp pháp, với phần cứng và hệ thống do mình sở hữu hoặc được cho phép kiểm tra. Không dùng firmware để gây nhiễu, làm gián đoạn, truy cập trái phép hoặc thu thập dữ liệu riêng tư của người khác.

Khi chia sẻ ảnh, log hoặc bản build, hãy xóa thông tin cá nhân, mã định danh thiết bị và thông tin mạng riêng tư không cần thiết.

## Giấy phép và ghi công

BRUCE MOD là bản tùy biến độc lập, không phải bản phát hành chính thức của Bruce. Dự án gốc Bruce công bố mã nguồn firmware theo **GNU Affero General Public License v3.0 (AGPL-3.0)**. Nếu bản MOD có phân phối mã nguồn hoặc binary có thành phần bắt nguồn từ Bruce, cần giữ thông báo bản quyền và tuân thủ đầy đủ các nghĩa vụ của giấy phép áp dụng; đồng thời kiểm tra giấy phép của thư viện/thành phần bên thứ ba.

- Dự án gốc: [BruceDevices/firmware](https://github.com/BruceDevices/firmware)
- Giấy phép: [AGPL-3.0](https://github.com/BruceDevices/firmware/blob/main/LICENSE)
- Wiki / tài liệu Bruce: [Bruce Wiki](https://github.com/BruceDevices/firmware/wiki)

**BRUCE** là tên dự án gốc. **NAOYA AI** là nhãn tùy biến được hiển thị trong ảnh thiết bị; không hàm ý được BruceDevices chứng nhận hoặc bảo trợ.

## Lộ trình phát triển

- [x] Ghi nhận ảnh màn hình khởi động NAOYA AI.
- [x] Ghi nhận ảnh menu BỘ CÔNG CỤ BLE.
- [x] Tài liệu hóa pinout nút bấm, ST7789, HSPI, I2S, pin, USB và UART.
- [ ] Xác nhận tên/model bo mạch và thông số Flash / PSRAM.
- [ ] Đối chiếu pinout với sơ đồ mạch và kiểm tra thông mạch.
- [ ] Kiểm thử từng nút và chức năng Recovery Launcher.
- [ ] Kiểm thử màn hình, thẻ SD và từng ngoại vi trên bus SPI.
- [ ] Kiểm thử âm thanh I2S, ADC pin, LED và UART.
- [ ] Bổ sung quy trình build, nạp và checksum cho bản phát hành.

---

<div align="center">

**BRUCE MOD · NAOYA AI**  
*Custom ESP32 interface · Hardware documentation · Responsible diagnostics*

</div>
