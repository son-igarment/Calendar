# Simple Calendar Pro

<img alt="Logo" src="graphics/icon.png" width="120" />

**Tác giả: Phạm Lê Ngọc Sơn**

---

## Giới thiệu

Simple Calendar Pro là ứng dụng lịch Android được tùy chỉnh cao, hoạt động hoàn toàn offline. Ứng dụng được thiết kế để làm chính xác những gì một ứng dụng lịch cá nhân cần làm: đơn giản, không quảng cáo, không quyền truy cập không cần thiết. Hỗ trợ đồng bộ sự kiện qua Google Calendar và các dịch vụ CalDAV khác.

## Tính năng chính

### Trải nghiệm người dùng tốt nhất
- Không quảng cáo, không popup phiền phức, trải nghiệm thực sự tuyệt vời
- Không cần kết nối internet — bảo mật và ổn định hơn
- Giao diện Material Design với hỗ trợ dark theme mặc định

### Linh hoạt và năng suất
- Hỗ trợ xuất/nhập sự kiện qua file `.ics`
- Xuất cài đặt ra file `.txt` để chuyển sang thiết bị khác
- Tạo sự kiện linh hoạt: thời gian, thời lượng, nhắc nhở, quy tắc lặp lại mạnh mẽ
- Hỗ trợ CalDAV đồng bộ sự kiện với Google Calendar, Microsoft Outlook, Nextcloud, Exchange

### Cá nhân hóa theo ý bạn
- Tùy chỉnh âm thanh, rung, vòng lặp nhắc nhở
- Widget lịch đa màu với nhiều giao diện tùy chỉnh
- Mã nguồn mở, hỗ trợ hơn 45 ngôn ngữ
- Chia sẻ sự kiện nhanh qua mạng xã hội, email
- Sao chép sự kiện dễ dàng, quản lý thời gian hiệu quả

### Tổ chức và quản lý thời gian
- Xem lịch theo ngày, tuần, tháng, năm hoặc danh sách sự kiện
- Nhập ngày lễ, sinh nhật liên hệ và ngày kỷ niệm
- Lọc sự kiện nhanh theo loại sự kiện
- Hiển thị vị trí sự kiện trên bản đồ
- Lên lịch cuộc họp và sự kiện công việc

## Thông tin kỹ thuật

| Mục | Chi tiết |
|---|---|
| Ngôn ngữ lập trình | Kotlin |
| Nền tảng | Android |
| Min SDK | 23 (Android 6.0 Marshmallow) |
| Target SDK | 34 (Android 14) |
| Compile SDK | 34 |
| Hệ thống build | Gradle với Kotlin DSL |
| Kiến trúc | Android App + Room Database |
| Thư viện phụ thuộc | AndroidX, Room, ConstraintLayout, SwipeRefreshLayout, Print, MultiDex |

## Cấu trúc dự án

```
Calendar/
├── app/
│   ├── build.gradle.kts              # Cấu hình build module app
│   ├── src/
│   │   ├── main/
│   │   │   ├── AndroidManifest.xml   # Khai báo ứng dụng Android
│   │   │   ├── assets/               # File .ics ngày lễ các quốc gia
│   │   │   ├── kotlin/               # Mã nguồn Kotlin chính
│   │   │   │   └── com/simplemobiletools/calendar/pro/
│   │   │   │       ├── activities/    # Các màn hình (Activity)
│   │   │   │       ├── adapters/      # Adapter cho RecyclerView/ListView
│   │   │   │       ├── databases/     # Room Database
│   │   │   │       ├── dialogs/       # Các hộp thoại
│   │   │   │       ├── extensions/    # Kotlin extension functions
│   │   │   │       ├── fragments/     # Các Fragment hiển thị lịch
│   │   │   │       ├── helpers/       # Các lớp trợ giúp và Widget Provider
│   │   │   │       ├── jobs/          # Background jobs (đồng bộ CalDAV)
│   │   │   │       ├── models/        # Các mô hình dữ liệu
│   │   │   │       ├── objects/       # Kotlin objects
│   │   │   │       ├── receivers/     # BroadcastReceiver
│   │   │   │       ├── services/      # Android Services
│   │   │   │       └── views/         # Custom Views
│   │   │   └── res/                   # Tài nguyên (layout, strings, drawable...)
│   │   └── debug/                     # Cấu hình debug build
│   └── schemas/                       # Room database schemas
├── fastlane/                          # Fastlane metadata và ảnh chụp màn hình
├── gradle/
│   └── libs.versions.toml            # Quản lý phiên bản thư viện
├── build.gradle.kts                   # Cấu hình build gốc
├── settings.gradle.kts                # Cấu hình Gradle settings
├── LICENSE                            # Giấy phép GPL v3
├── CHANGELOG.md                       # Lịch sử thay đổi
└── README.md                          # File này
```

## Hướng dẫn build

### Yêu cầu hệ thống
- **Android Studio** Hedgehog (2023.1.1) trở lên
- **JDK 17** trở lên
- **Android SDK 34**

### Các bước build

1. Clone repository:

```bash
git clone <repository-url>
cd Calendar
```

2. Mở dự án trong Android Studio

3. Đồng bộ Gradle (Android Studio sẽ tự động thực hiện)

4. Chọn Build Variant:
   - `coreDebug` — Phiên bản debug cơ bản
   - `fdroidDebug` — Phiên bản F-Droid debug
   - `prepaidDebug` — Phiên bản prepaid debug

5. Chạy ứng dụng trên thiết bị hoặc emulator

### Build APK từ dòng lệnh

```bash
./gradlew assembleCoreDebug
```

File APK sẽ nằm tại: `app/build/outputs/apk/core/debug/`

## Các chế độ xem lịch

- **Xem theo ngày** — Chi tiết sự kiện trong ngày
- **Xem theo tuần** — Tổng quan lịch tuần
- **Xem theo tháng** — Lịch tháng truyền thống
- **Xem tháng + ngày** — Kết hợp cả hai chế độ xem
- **Xem theo năm** — Toàn cảnh cả năm
- **Danh sách sự kiện** — Danh sách đơn giản các sự kiện sắp tới

## Widget

Ứng dụng cung cấp 3 loại widget cho màn hình chính:

1. **Widget Lịch Tháng** — Hiển thị lịch tháng thu nhỏ
2. **Widget Danh Sách Sự Kiện** — Danh sách sự kiện sắp diễn ra
3. **Widget Ngày Hôm Nay** — Hiển thị ngày hiện tại

## Đồng bộ CalDAV

Hỗ trợ đồng bộ sự kiện với các dịch vụ:
- Google Calendar
- Microsoft Outlook / Exchange
- Nextcloud
- Bất kỳ dịch vụ nào hỗ trợ giao thức CalDAV

## Ảnh chụp màn hình

<div style="display:flex;">
<img alt="Ảnh ứng dụng" src="fastlane/metadata/android/en-US/images/phoneScreenshots/1_en-US.jpeg" width="30%">
<img alt="Ảnh ứng dụng" src="fastlane/metadata/android/en-US/images/phoneScreenshots/2_en-US.jpeg" width="30%">
<img alt="Ảnh ứng dụng" src="fastlane/metadata/android/en-US/images/phoneScreenshots/4_en-US.jpeg" width="30%">
</div>

## Giấy phép

Dự án này được phân phối theo giấy phép **GNU General Public License v3.0**.
Xem file [LICENSE](LICENSE) để biết chi tiết.

---

**Copyright (C) 2026 Phạm Lê Ngọc Sơn. Bảo lưu mọi quyền.**
