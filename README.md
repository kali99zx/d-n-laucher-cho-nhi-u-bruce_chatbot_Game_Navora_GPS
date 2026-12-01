[README_BRUCE_MOD_.md](https://github.com/user-attachments/files/35686541/README_BRUCE_MOD_NAOYA_AI_BAN_GIAO.md)
<div align="center">

<<img width="1672" height="941" alt="Bruce Mod – Naoya AI Neon Cyberpunk" src="https://github.com/user-attachments/assets/7b33f376-1c29-4f39-ab87-59bad5003100" />


[![Firmware shown](https://img.shields.io/badge/Firmware%20shown-Bruce%201.7.0-1677ff?style=for-the-badge)](#thong-tin-du-an)
[![Platform](https://img.shields.io/badge/Platform-ESP32--S3-24292e?style=for-the-badge&logo=espressif)](#phan-cung-va-pinout)
[![Display](https://img.shields.io/badge/Display-ST7789-0b8f87?style=for-the-badge)](#phan-cung-va-pinout)
[![Wireless](https://img.shields.io/badge/Wireless-BLE-7c3aed?style=for-the-badge&logo=bluetooth)](#menu-bo-cong-cu-ble)
[![Status](https://img.shields.io/badge/Status-Prototype-orange?style=for-the-badge)](#kiem-thu-va-trang-thai)

# BRUCE MOD 

### Firmware tùy biến, giao diện riêng và tài liệu phần cứng ESP32

**Custom UI · BLE diagnostics · Hardware handover · ESP32-S3 pinout**

</div>

---

## Tổng quan nhanh

| Hạng mục | Thông tin |
|---|---|
| Tên dự án | **BRUCE MOD I** |
| Tên hiển thị | **NAOYA AI** |
| Firmware hiển thị trong ảnh | **BRUCE 1.7.0** |
| Nền tảng theo cấu hình chân | **ESP32-S3**; model PCB chưa xác nhận |
| Màn hình theo pinout | **ST7789** |
| Không dây | Menu có trang **BỘ CÔNG CỤ BLE** |
| Ngoại vi theo pinout | MicroSD, CC1101, NRF24, loa/micro I2S, ADC pin, LED, USB, UART |
| Trạng thái | **Prototype** – một số chức năng chưa có log kiểm thử |

> [!IMPORTANT]
> Tài liệu này được viết theo cấu trúc bàn giao kỹ thuật: cấu trúc gói, chuẩn bị phần cứng, quy trình cài đặt, thao tác, bảo toàn dữ liệu, build và kiểm thử. Các thông số cụ thể chỉ được ghi khi có căn cứ từ ảnh hoặc pinout do người phát triển cung cấp. **Không áp dụng địa chỉ Flash, partition, lệnh nạp, phím tắt hay quy trình của board TanDev/Retro-Go cho cấu hình BRUCE MOD này.**

## Điều hướng

- [1. Giới thiệu dự án](#1-gioi-thieu-du-an)
- [2. Hình ảnh thiết bị](#2-hinh-anh-thiet-bi)
- [3. Cấu trúc gói bàn giao](#3-cau-truc-goi-ban-giao)
- [4. Phần cứng và pinout](#4-phan-cung-va-pinout)
- [5. Chuẩn bị trước khi cài đặt](#5-chuan-bi-truoc-khi-cai-dat)
- [6. Quy trình cài đặt và nạp firmware](#6-quy-trinh-cai-dat-va-nap-firmware)
- [7. Điều hướng và thao tác nút](#7-dieu-huong-va-thao-tac-nut)
- [8. Bảo toàn dữ liệu và khôi phục](#8-bao-toan-du-lieu-va-khoi-phuc)
- [9. Build từ mã nguồn](#9-build-tu-ma-nguon)
- [10. Kiểm thử và xử lý lỗi](#10-kiem-thu-va-xu-ly-loi)
- [11. An toàn phần cứng và quyền riêng tư](#11-an-toan-phan-cung-va-quyen-rieng-tu)
- [12. Giấy phép và ghi công](#12-giay-phep-va-ghi-cong)
- [13. Lộ trình phát triển](#13-lo-trinh-phat-trien)

### Tài liệu đi kèm

- [Pinout phần cứng](docs/HARDWARE_PINOUT.md)
- [Hướng dẫn cài đặt](docs/INSTALL.md)
- [Build từ mã nguồn](docs/BUILD.md)
- [Checklist kiểm thử](docs/TESTING.md)
- [Thông tin firmware](firmware/README.md)

---

## 1. Giới thiệu dự án

**BRUCE MOD – NAOYA AI** là dự án tùy biến giao diện và tổ chức lại trải nghiệm firmware Bruce trên thiết bị ESP32 có màn hình. Dự án sử dụng nhận diện riêng **NAOYA AI**, đồng thời tài liệu hóa cấu hình phần cứng để thuận tiện cho lắp ráp, bảo trì và kiểm tra.

Mục tiêu:

1. Tạo giao diện riêng, dễ quan sát trên màn hình nhỏ.
2. Ghi lại chính xác chân nút bấm, màn hình, bus SPI, âm thanh và các tín hiệu hệ thống.
3. Chuẩn hóa quy trình bàn giao, cài đặt, kiểm thử và khôi phục.
4. Thực hành lập trình nhúng và chẩn đoán BLE trong phạm vi thiết bị được phép kiểm tra.

## 2. Hình ảnh thiết bị

### Màn hình khởi động NAOYA AI

<div align="center">
  <img src="assets/naoya-ai-boot-screen.jpg" alt="Màn hình khởi động Bruce với nhãn NAOYA AI" width="620">
  <br>
  <sub>Ảnh thiết bị thực tế do người phát triển cung cấp.</sub>
</div>

### Menu bộ công cụ BLE

<div align="center">
  <img src="assets/ble-tools-menu.jpg" alt="Menu Bộ công cụ BLE trên thiết bị" width="620">
  <br>
  <sub>Ảnh chụp trang menu. Một số dòng chữ nhỏ chưa đủ rõ để xác nhận.</sub>
</div>

## 3. Cấu trúc gói bàn giao

```text
BRUCE_MOD_NAOYA_AI/
├── README.md
├── assets/
│   ├── bruce-mod-naoya-banner.svg
│   ├── naoya-ai-boot-screen.jpg
│   └── ble-tools-menu.jpg
├── docs/
│   ├── HARDWARE_PINOUT.md
│   ├── INSTALL.md
│   ├── BUILD.md
│   └── TESTING.md
├── firmware/
│   └── README.md
└── source/
    └── README.md
```

> **Lưu ý bàn giao:** Gói tài liệu hiện có README, hình ảnh và bảng pinout. Chưa có binary firmware được xác nhận, mã nguồn BRUCE MOD đầy đủ, sơ đồ partition hoặc checksum phát hành. Không xem cấu trúc thư mục là bằng chứng rằng các file firmware đã được đóng gói.

## 4. Phần cứng và pinout

Thông tin chân dưới đây được chép theo cấu hình người phát triển cung cấp. Model PCB, điện áp từng module và kết quả đo thông mạch chưa được xác nhận độc lập. Đọc bảng đầy đủ tại [docs/HARDWARE_PINOUT.md](docs/HARDWARE_PINOUT.md).

### 4.1. Nút bấm – Active-LOW

Khi nhấn, chân tín hiệu được kéo xuống GND. Cấu hình đầu vào cần pull-up phù hợp.

| Nút | GPIO | Vai trò / lưu ý |
|---|---:|---|
| UP | `GPIO48` | Di chuyển lên |
| DOWN | `GPIO21` | Di chuyển xuống |
| LEFT | `GPIO47` | Di chuyển trái |
| RIGHT | `GPIO14` | Di chuyển phải |
| A | `GPIO0` | OK / chọn; không giữ khi cấp nguồn hoặc reset |
| B | `GPIO9` | Back / thoát; giữ khi bật nguồn để vào Recovery Launcher theo cấu hình dự án |

### 4.2. Màn hình ST7789

| Tín hiệu | GPIO |
|---|---:|
| MOSI / SDA | `GPIO42` |
| SCLK / SCL | `GPIO41` |
| CS | `GPIO2` |
| DC | `GPIO43` |
| RST | `GPIO44` |
| BL | `GPIO1` |

### 4.3. MicroSD và bus SPI dùng chung (HSPI)

| Bus chung | GPIO |
|---|---:|
| MOSI | `GPIO17` |
| MISO | `GPIO40` |
| SCK | `GPIO38` |

| Thiết bị | Tín hiệu riêng | GPIO |
|---|---|---:|
| MicroSD | CS | `GPIO39` |
| CC1101 | CS | `GPIO10` |
| CC1101 | GDO0 | `GPIO11` |
| NRF24 | CS | `GPIO12` |
| NRF24 | CE | `GPIO13` |

### 4.4. Âm thanh I2S

| Khối | Tín hiệu | GPIO |
|---|---|---:|
| Loa | BCK | `GPIO15` |
| Loa | WS / WCLK | `GPIO16` |
| Loa | DATA / DOUT | `GPIO7` |
| Micro | CLK / BCK | `GPIO5` |
| Micro | WS | `GPIO4` |
| Micro | DATA | `GPIO6` |

### 4.5. Pin, sạc, LED, USB và UART

| Chức năng | GPIO | Ghi chú |
|---|---:|---|
| Đo pin (ADC) | `GPIO8` | Hệ số chia áp phụ thuộc mạch thực tế |
| Báo sạc | `GPIO18` | Active-LOW |
| LED trạng thái | `GPIO3` | Tín hiệu trạng thái |
| USB D− | `GPIO19` | Đường dữ liệu USB |
| USB D+ | `GPIO20` | Đường dữ liệu USB |
| UART TX ngoài | `GPIO45` | TX |
| UART RX ngoài | `GPIO46` | RX |

### 4.6. Sơ đồ khối kết nối

```mermaid
flowchart TB
    MCU[ESP32-S3 theo cấu hình dự án]
    BTN[Nút Active-LOW\nGPIO48 / 21 / 47 / 14 / 0 / 9]
    LCD[ST7789\nMOSI 42 · SCLK 41 · CS 2\nDC 43 · RST 44 · BL 1]
    BUS[HSPI dùng chung\nMOSI 17 · MISO 40 · SCK 38]
    SD[MicroSD · CS 39]
    CC[CC1101 · CS 10 · GDO0 11]
    NRF[NRF24 · CS 12 · CE 13]
    AUDIO[I2S loa 15/16/7\nI2S micro 5/4/6]
    SYS[Pin ADC 8 · Sạc 18 · LED 3\nUSB 19/20 · UART 45/46]
    MCU --> BTN
    MCU --> LCD
    MCU --> BUS
    BUS --> SD
    BUS --> CC
    BUS --> NRF
    MCU --> AUDIO
    MCU --> SYS
```

## 5. Chuẩn bị trước khi cài đặt

Trước khi nạp firmware, xác nhận các mục sau:

- [ ] Đúng model PCB và đúng biến thể ESP32-S3.
- [ ] Đối chiếu pinout với PCB thật và sơ đồ phần cứng.
- [ ] Xác định dung lượng Flash / PSRAM.
- [ ] Xác nhận loại màn hình ST7789, kích thước, độ phân giải và hướng hiển thị.
- [ ] Kiểm tra nguồn cấp và mức logic tương thích của MicroSD, CC1101, NRF24, I2S.
- [ ] Sao lưu firmware gốc và dữ liệu cần giữ.
- [ ] Có đúng file firmware dành riêng cho board này.
- [ ] Có partition table, địa chỉ nạp và checksum do bản build phát hành cung cấp.

Không cắm đồng thời nhiều module chưa rõ mức điện áp. Với bus SPI dùng chung, xác nhận các đường CS riêng hoạt động đúng trước khi kiểm tra từng thiết bị.

## 6. Quy trình cài đặt và nạp firmware

### 6.1. Tình trạng gói cài đặt hiện tại

Hiện chưa có file `.bin` được xác nhận dành riêng cho model PCB này và chưa có sơ đồ partition. Vì vậy, tài liệu **không đưa ra lệnh `esptool`, offset Flash hoặc thao tác ESP Web Flasher cụ thể**.

### 6.2. Quy trình phát hành cần hoàn thiện

1. Xác nhận model board, Flash / PSRAM và sơ đồ partition.
2. Build firmware trên đúng cấu hình board.
3. Kiểm thử khởi động, màn hình, nút bấm và các ngoại vi.
4. Tạo gói phát hành, ghi rõ phiên bản và ngày build.
5. Tạo `SHA256SUMS.txt` cho binary.
6. Viết lệnh nạp đúng offset, baud và chế độ flash đã được thử nghiệm.
7. Kèm hướng dẫn backup và khôi phục firmware gốc.

> Không dùng file Launcher, Retro-Go hoặc Bruce build cho TanDev N16R8 trong tài liệu tham khảo để nạp vào board ST7789 này. Hai cấu hình phần cứng và quy trình cài đặt chưa được xác nhận là tương thích.

Xem [docs/INSTALL.md](docs/INSTALL.md) để biết checklist cài đặt và thông tin còn thiếu.

## 7. Điều hướng và thao tác nút

| Nút | Thao tác theo pinout |
|---|---|
| UP / DOWN | Di chuyển lên / xuống |
| LEFT / RIGHT | Di chuyển trái / phải |
| A | OK / chọn |
| B | Back / thoát |
| Giữ B lúc bật nguồn | Vào Recovery Launcher theo mô tả cấu hình |

**Lưu ý khởi động:** Không giữ nút A (`GPIO0`) khi cấp nguồn hoặc reset. Chức năng giữ nút B khi bật nguồn cần được kiểm thử trên firmware và PCB thực tế trước khi phát hành hướng dẫn cho người dùng cuối.

## 8. Bảo toàn dữ liệu và khôi phục

Chưa có partition table hoặc mô tả vị trí lưu cấu hình, vì vậy chưa thể khẳng định firmware lưu dữ liệu ở NVS, LittleFS, SPIFFS hay thẻ microSD theo cấu trúc cụ thể nào.

Trước khi cập nhật:

- Sao lưu thẻ microSD nếu thiết bị có sử dụng dữ liệu trên thẻ.
- Sao lưu firmware gốc và các cấu hình có thể xuất được.
- Không xóa hoặc format phân vùng khi chưa biết chức năng của phân vùng đó.
- Ghi lại phiên bản firmware trước và sau khi cập nhật.
- Chỉ khôi phục bằng firmware đúng model và đúng sơ đồ partition.

## 9. Build từ mã nguồn

Repository hiện chưa có mã nguồn BRUCE MOD hoàn chỉnh, file cấu hình build, framework version hoặc commit nền đã xác nhận. Vì vậy chưa công bố lệnh build.

Cần bổ sung trước khi tài liệu hóa quy trình build:

1. Repository Bruce nền và tag / commit được dùng.
2. Các thay đổi tùy biến của NAOYA AI.
3. Model board và cấu hình build tương ứng.
4. Framework, toolchain và phiên bản thư viện.
5. Cấu hình màn hình ST7789, nút bấm, HSPI và I2S.
6. Partition table và các tuỳ chọn flash.
7. Lệnh build đã chạy thành công và vị trí binary đầu ra.

Khi công bố source, đặt mã nguồn trong `source/` và ghi lại patch hoặc commit để người khác có thể tái tạo bản build.

## 10. Kiểm thử và xử lý lỗi

| Hạng mục | Bằng chứng hiện có | Trạng thái |
|---|---|---|
| Màn hình khởi động NAOYA AI | Ảnh thiết bị | Đã ghi nhận qua ảnh |
| Bruce 1.7.0 hiển thị | Ảnh thiết bị | Đã ghi nhận qua ảnh |
| Menu BỘ CÔNG CỤ BLE | Ảnh thiết bị | Đã ghi nhận qua ảnh |
| Sáu nút bấm | Pinout do người phát triển cung cấp | Cần kiểm tra |
| ST7789 | Pinout do người phát triển cung cấp | Cần kiểm tra |
| MicroSD / HSPI | Pinout do người phát triển cung cấp | Cần kiểm tra đọc/ghi và CS |
| CC1101 / NRF24 | Pinout do người phát triển cung cấp | Cần kiểm tra nhận diện module |
| Loa / micro I2S | Pinout do người phát triển cung cấp | Cần kiểm tra thu/phát |
| ADC pin / báo sạc / LED / UART | Pinout do người phát triển cung cấp | Cần kiểm tra từng tín hiệu |
| Các công cụ BLE | Chưa có log hoặc video kiểm thử | Chưa xác minh |
| Build và nạp firmware | Chưa có quy trình được xác nhận | Chưa tài liệu hóa |

### Checklist trước mỗi bản phát hành

- [ ] Kiểm tra nguồn và dòng tiêu thụ khi khởi động.
- [ ] Kiểm tra từng nút và tổ hợp khởi động.
- [ ] Kiểm tra ST7789: màu, hướng, vùng hiển thị và đèn nền.
- [ ] Kiểm tra thẻ SD trước, sau đó kiểm tra CC1101 và NRF24 riêng biệt.
- [ ] Kiểm tra loa và micro I2S.
- [ ] Kiểm tra ADC, báo sạc, LED và UART.
- [ ] Kiểm tra các chức năng BLE trên thiết bị thử nghiệm được cho phép.
- [ ] Ghi lại phiên bản, model board, kết quả và checksum.

## 11. An toàn phần cứng và quyền riêng tư

- Chỉ kiểm tra thiết bị của mình hoặc thiết bị đã được chủ sở hữu cho phép.
- Không sử dụng công cụ để gây gián đoạn, giả mạo hoặc truy cập trái phép thiết bị hay mạng của người khác.
- Không chia sẻ dữ liệu nhận dạng cá nhân trong log kiểm thử.
- Xác nhận điện áp cấp và logic của module trước khi đấu nối.
- Không dùng USB D− / D+ làm GPIO thông thường.
- Với bus SPI dùng chung, chỉ chọn một thiết bị tại một thời điểm; giữ các CS còn lại ở trạng thái không được chọn.
- Đo pin ADC phải theo đúng mạch chia áp thực tế; không đưa điện áp pin trực tiếp vào GPIO nếu mạch chưa được thiết kế cho việc đó.

## 12. Giấy phép và ghi công

BRUCE MOD – NAOYA AI là dự án tùy biến độc lập, không phải bản phát hành chính thức hoặc sản phẩm được BruceDevices bảo trợ. Trước khi phân phối source hoặc binary có thành phần Bruce, cần kiểm tra giấy phép và tuân thủ đầy đủ nghĩa vụ áp dụng cho phiên bản mã nguồn thực tế được sử dụng.

- Dự án gốc: [BruceDevices/firmware](https://github.com/BruceDevices/firmware)
- Giấy phép dự án gốc: [AGPL-3.0](https://github.com/BruceDevices/firmware/blob/main/LICENSE)

Tên **BRUCE** và các thành phần của dự án gốc thuộc về chủ sở hữu tương ứng. **NAOYA AI** là nhãn tùy biến do người phát triển sử dụng.

## 13. Lộ trình phát triển

- [x] Ghi nhận ảnh màn hình khởi động.
- [x] Ghi nhận ảnh menu BLE.
- [x] Tài liệu hóa pinout nút bấm, ST7789, HSPI, I2S, pin, USB và UART.
- [x] Tạo cấu trúc tài liệu bàn giao.
- [ ] Xác nhận model PCB và dung lượng Flash / PSRAM.
- [ ] Đối chiếu pinout với sơ đồ mạch và kiểm tra thông mạch.
- [ ] Hoàn thiện quy trình cài đặt, backup và recovery.
- [ ] Bổ sung source, cấu hình build và lệnh build có thể tái lập.
- [ ] Phát hành binary đúng model kèm SHA-256.
- [ ] Hoàn thiện log kiểm thử cho từng ngoại vi và công cụ BLE.

---

<div align="center">

**BRUCE MOD · NAOYA AI**  
*ESP32 · Custom UI · BLE diagnostics · Hardware handover*

</div>
