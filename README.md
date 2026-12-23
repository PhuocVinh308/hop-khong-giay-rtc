# Phòng Họp Không Giấy Trực Tiếp (RTC)

Ứng dụng web tĩnh (không cần backend/database) phục vụ họp không giấy cho BCH Xã đoàn Song Phú:

- **1 máy Chủ tọa (Host)** mở phòng → sinh mã QR & link mời (`?room=SP27-XXXX`).
- **Phát tài liệu PDF trực tiếp qua WebRTC** (file `≤ 5 MB`, tự lưu trên IndexedDB của Host & tự gửi cho đại biểu vào sau) hoặc dán link Google Drive cho file nặng.
- **Điểm danh 10 giây** & **Biểu quyết real-time** (chống vote trùng theo thiết bị).
- **Xuất CSV** danh sách điểm danh và biên bản biểu quyết.
