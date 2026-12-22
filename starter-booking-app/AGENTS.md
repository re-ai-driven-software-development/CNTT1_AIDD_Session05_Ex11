# Quy ước dự án

## Giao diện
- Màu chính `#b3121b`.
- Ngày hiển thị dạng `"Thứ Hai, 14/12"`.
- Xác nhận thao tác hủy/xóa ngay trên giao diện, không dùng hộp `confirm()`.

## Dữ liệu & API
- Hủy lịch không xóa dòng dữ liệu, ghi thời điểm vào cột `cancelled_at`.
- Trùng giờ cùng phòng và ngày trả về mã `409`.
- Không được xóa phòng đã từng có lịch đặt (`bookings`).
