# Bàn giao: Kiểm thử chức năng đổi giờ

## Mục tiêu
- Xác nhận chức năng đổi giờ lịch đặt phòng hoạt động đúng khi gặp trường hợp trùng giờ.

## Đã xong
- Giao diện đổi giờ (`src/MyBookings.jsx`) và API `PATCH /api/bookings/:id/reschedule` (`server/index.js`) đã được cài đặt.

## Bước tiếp theo
1. Kiểm thử đổi giờ sang khung giờ bị trùng với lịch khác cùng phòng, cùng ngày và xác nhận API trả về mã `409` cùng thông báo lỗi trên giao diện.
