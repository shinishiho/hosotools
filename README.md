# Hồ Sơ Tools

Tổng hợp bộ tool:

- **Chèn CAD**: đặt từng trang PDF bản vẽ CAD (in từ AutoCAD) vào ba khung hình trên sheet bản vẽ của file TSSR.
- **Lọc file**: lọc file theo danh sách mã.
- **Xóa trang**: xóa các trang đã chọn khỏi từng file PDF.
- **In Word ra PDF**: in file Word ra PDF bằng Microsoft Word.
- **Nén scan**: nén file scan PDF và đóng gói thành các file zip giới hạn dung lượng.
- **Chuyển đổi địa chỉ**: chuyển địa chỉ cũ trong file Excel (63 tỉnh, trước 1/7/2025) sang địa chỉ mới hai cấp, và kiểm tra địa chỉ với tọa độ trạm.
- **Địa chỉ từ tọa độ**: tìm địa chỉ mới của trạm từ tọa độ: phường/xã và tỉnh theo bản đồ hành chính, khu phố/ấp và tên đường theo OpenStreetMap.

Nổi bật:

- Tất cả tính năng đều được xử lí cục bộ. Kết nối Internet dùng để tải bản đồ.
- File kết quả luôn được lưu mới: file gốc không bị thay đổi.
- App tự cập nhật: khi có bản mới, app tự tải về (cần Internet) và dùng bản mới từ lần mở sau. Không cần tải lại.

## Tải về và chạy

1. Tải **[HoSoTools.zip](https://github.com/shinishiho/hosotools/releases/latest/download/HoSoTools.zip)** (bản mới nhất).
2. Giải nén cả thư mục `HoSoTools` vào một thư mục của bạn, ví dụ `D:\HoSoTools`. Không để trong `C:\Program Files`: app tự cập nhật vào chính thư mục này.
3. Chạy `HoSoTools.exe`. Lần đầu, Windows có thể báo **Windows protected your PC** (Windows đã bảo vệ PC của bạn): bấm **More info** (Thông tin thêm) → **Run anyway** (Vẫn chạy).

Yêu cầu: Windows 10 hoặc 11 (64-bit). **In Word ra PDF** cần Microsoft Word.

Windows chặn hẳn, không có nút **Run anyway**: máy đang bật **Smart App Control** (Windows 11), chặn mọi app chưa có chữ ký số và không cho mở riêng một app nào. Tắt nó trong **Windows Security** → **App & browser control** → **Smart App Control** (máy công ty: hỏi IT), hoặc báo người làm tool.

Gặp lỗi: gửi file `errors.log` trong thư mục `%LOCALAPPDATA%\HoSoTools` (dán đường dẫn này vào thanh địa chỉ của File Explorer để mở thư mục), kèm phiên bản app và việc đang làm.

Giấy phép: Hồ Sơ Tools có phần mềm và dữ liệu của bên khác (trong đó dữ liệu © OpenStreetMap contributors). Danh sách và giấy phép của chúng ở `app\THIRD-PARTY\THIRD-PARTY.txt`. Mã nguồn của các phần mềm GPL, LGPL và MPL trong đó là file `third-party-sources.tar`, đính kèm cùng bản phát hành với `HoSoTools.zip` (không cần tải để dùng app). Dùng app là đồng ý với điều khoản trong `app\THIRD-PARTY\TERMS.txt`.
