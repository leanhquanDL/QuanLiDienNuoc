# Quản Lý Điện Nước Khu Phố

Ứng dụng Flutter quản lý và giám sát tiêu thụ điện nước cho các hộ gia đình trong khu phố, sử dụng giao thức MQTT để kết nối với các thiết bị IoT.

## Mô tả

Ứng dụng cho phép quản lý và giám sát tiêu thụ điện nước của nhiều khu phố và hộ gia đình. Dữ liệu được thu thập từ các cảm biến thông qua giao thức MQTT và hiển thị theo thời gian thực trên giao diện ứng dụng.

## Tính năng chính

- Đăng nhập xác thực người dùng
- Quản lý nhiều khu phố và hộ gia đình
- Giám sát tiêu thụ điện nước theo thời gian thực qua MQTT
- Cảnh báo khi vượt ngưỡng tiêu thụ cho phép
- Điều khiển bật/tắt thiết bị điện và nước từ xa
- Cài đặt ngưỡng cảnh báo tùy chỉnh
- Hiển thị trạng thái kết nối MQTT

## Cấu trúc thư mục

```
lib/
├── main.dart                    # File khởi chạy ứng dụng
├── screens/
│   ├── login_screen.dart       # Màn hình đăng nhập
│   ├── main_screen.dart        # Màn hình chính hiển thị khu phố
│   ├── household_screen.dart   # Màn hình chi tiết hộ gia đình
│   └── settings_screen.dart    # Màn hình cài đặt
├── services/
│   └── mqtt_service.dart       # Dịch vụ kết nối và xử lý MQTT
└── process/
    ├── dien_card.dart          # Component hiển thị thông tin điện
    ├── nuoc_card.dart          # Component hiển thị thông tin nước
    └── sensor_card.dart        # Component hiển thị thông tin cảm biến
```

## Công nghệ sử dụng

- Flutter SDK (>=3.8.1)
- Dart
- mqtt_client (^10.11.1) - Kết nối và giao tiếp MQTT
- Material Design 3

## MQTT Topics

Ứng dụng sử dụng các topic sau để giao tiếp với thiết bị IoT:

- `khuPho/{id}/ho/{id}/dien` - Nhận dữ liệu tiêu thụ điện
- `khuPho/{id}/ho/{id}/nuoc` - Nhận dữ liệu tiêu thụ nước
- `khuPho/{id}/ho/{id}/cmd_dien` - Điều khiển bật/tắt điện
- `khuPho/{id}/ho/{id}/cmd_nuoc` - Điều khiển bật/tắt nước
- `khuPho/{id}/ho/{id}/canhbao_dien` - Nhận cảnh báo vượt ngưỡng điện
- `khuPho/{id}/ho/{id}/canhbao_nuoc` - Nhận cảnh báo vượt ngưỡng nước
- `khuPho/{id}/ho/{id}/set_limit_dien` - Cài đặt ngưỡng cảnh báo điện
- `khuPho/{id}/ho/{id}/set_limit_nuoc` - Cài đặt ngưỡng cảnh báo nước

## Cài đặt

1. Clone project về máy

2. Cài đặt dependencies:
```bash
flutter pub get
```

3. Chạy ứng dụng:
```bash
flutter run
```

## Đăng nhập

Thông tin đăng nhập mặc định:
- Username: `admin`
- Password: `123456`

## Cấu hình MQTT

MQTT Broker mặc định: `broker.hivemq.com`

Có thể thay đổi cấu hình trong file `lib/services/mqtt_service.dart`

## Yêu cầu hệ thống

- Flutter SDK 3.8.1 hoặc mới hơn
- Android Studio / VS Code
- Android SDK (cho build Android)
- Xcode (cho build iOS trên macOS)
