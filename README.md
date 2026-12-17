# Drive Assist cho Geely EX2

**Drive Assist** là màn hình chính và ứng dụng thống kê lái xe / sạc cho **Geely EX2** (đầu xe IHU629G, Android 9). App đọc dữ liệu trực tiếp từ xe (số, tốc độ, % pin, quãng đường còn, ODO, cắm sạc, ắc quy 12V, cửa...), tự ghi lại từng chuyến đi và phiên sạc, và cập nhật OTA ngay trong app.

Repo này là **kênh phát hành**: chỉ chứa file cài đặt, bản cập nhật và kho ứng dụng, không có mã nguồn.

![Home](docs/screenshots/dashboard_vi_dark.png)

---

## Tính năng

### Home (Đầy đủ)
- Đồng hồ lớn kèm thứ, ngày và **ngày âm lịch**; thời tiết hiện tại, giờ tới, khả năng mưa, UV; điện áp **ắc quy 12V**; đổi ngôn ngữ **EN / VI**.
- Thẻ **Lái xe & Pin**: số P/R/N/D, tốc độ, ảnh xe EX2, quãng đường còn, ODO, % pin (1 số lẻ) với thanh pin đổi màu theo mức pin và **hiệu ứng khi đang sạc**.
- Thẻ **Âm lượng**, **Hôm nay**, **Tháng này**, **Trip A/B** (quãng đường, kWh/100km, điện đã dùng, đã sạc, bấm Đặt lại) và **Nhắc sạc đầy 100%** cho pin LFP.
- Thẻ **Ứng dụng**: ghim app hay dùng, **Apple CarPlay** luôn ở ô đầu (mở giống launcher gốc, vẫn giữ thanh dock).
- **Sắp xếp** lại các thẻ theo ý thích.

| Sáng | Đang sạc |
|---|---|
| ![Home sáng](docs/screenshots/dashboard_light.png) | ![Đang sạc](docs/screenshots/dashboard_charging_vi_dark.png) |

### Home "Tinh Tế" (tự bật khi vào số D)
Giao diện tối giản khi lái: đồng hồ lớn, thời tiết theo giờ, tốc độ, pin, âm lượng và app. Cảnh báo cửa mở và ắc quy 12V yếu hiện ngay trên màn hình. Về số P tự quay lại giao diện Đầy đủ.

| Khi lái | Cảnh báo |
|---|---|
| ![Tinh Tế](docs/screenshots/tinhte_driving.png) | ![Cảnh báo](docs/screenshots/tinhte_warnings.png) |

### Thời tiết
Bấm vào ô thời tiết để xem chi tiết: dự báo theo giờ, các ngày tới, độ ẩm, gió, UV.

![Thời tiết](docs/screenshots/weather_panel_dark.png)

### Thống kê ngày
Quãng đường, mức tiêu thụ kWh/100km, pin, sạc theo ngày / tuần / tháng, danh sách chuyến đi và phiên sạc.

![Thống kê ngày](docs/screenshots/daily_day_dark.png)

### Lịch sử sạc
Từng phiên sạc AC/DC: kWh, % pin trước/sau, công suất, chi phí (AC tự tính theo giá/kWh, DC nhập tay), chi phí trên 100 km.

![Lịch sử sạc](docs/screenshots/charging_dark.png)

### Xu hướng
So sánh quãng đường và tiền sạc theo ngày / tuần / tháng, kèm % thay đổi so với kỳ trước và tổng kết tháng.

![Xu hướng](docs/screenshots/trends_months_dark.png)

### Kho ứng dụng
Cài, cập nhật, mở, gỡ app (VietMap Live, Waze...) ngay trên xe, không cần cắm USB. File được kiểm tra SHA-256 và chữ ký trước khi cài.

![Ứng dụng](docs/screenshots/apps_dark.png)

### Cập nhật OTA
Tab **Cập nhật** → **Check for updates** → xem changelog → **Update now**. Chỉ cài khi xe ở **P** và không sạc; dữ liệu thống kê được giữ nguyên.

![Cập nhật](docs/screenshots/update_available_dark.png)

---

## Cài đặt lần đầu

Cần ADB tới đầu xe (USB hoặc Wi-Fi).

```bash
adb connect <ip-xe>:5555
adb install install/drive_assist_installer.apk
adb shell monkey -p com.geely.installer 1     # hoặc mở "Drive Assist Setup" trên xe
```

Bộ cài tự cài **ModeHelper-lite** (cài app im lặng) và **Drive Assist**, mở app rồi tự gỡ chính nó. Sau đó mọi bản mới đều cập nhật qua OTA.

## Gỡ cài đặt

Trong app: tab **Cập nhật** → **Uninstall all** (xe ở P). Hoặc qua ADB:

```bash
adb uninstall com.geely.drivemem && adb uninstall com.geely.modehelper
```

## Nội dung repo

| Đường dẫn | Nội dung |
|---|---|
| `update/version.json`, `update/drive_assist.apk` | Bản app mới nhất, app trên xe kiểm tra cập nhật ở đây |
| `install/` | Bộ cài ban đầu + ModeHelper-lite |
| `apps/catalog.json`, `apps/icons/`, Release `apps` | Kho ứng dụng |
| `docs/screenshots/` | Ảnh màn hình cho README |

Giấy phép: GNU GPL v3, dựa trên Drive Assist gốc.
