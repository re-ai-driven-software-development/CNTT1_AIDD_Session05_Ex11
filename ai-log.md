# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc `docs/team-notes.md` và mã nguồn `starter-booking-app` (`server/db.js`, `server/index.js`, `src/`), phân loại đủ 14 ghi chép vào 1 trong 5 nơi (`AGENTS.md`, `.agents/rules/`, bản bàn giao, lời giao, không cần ghi), chỉ ra chỗ mâu thuẫn và đề xuất 2 phương án rules để so sánh. | Trả về bảng phân loại đủ 14 mục, chỉ ra 2 cặp mâu thuẫn (màu `#b3121b` vs `#1d4ed8`; trạng thái đổi giờ đã làm API vs chưa lưu) và bảng so sánh Phương án A (`AGENTS.md`) với Phương án B (`.agents/rules/`). | Đối chiếu từng dòng trong `team-notes.md` với `package.json`, `vite.config.js`, `styles.css`, `server/index.js` và `MyBookings.jsx` để đảm bảo không bỏ sót hoặc phân loại nhầm. |
| 2 | Áp dụng Phương án A vào `starter-booking-app/AGENTS.md` (chỉ giữ 6 quy ước ngắn, kiểm được) và tạo `starter-booking-app/docs/handoff.md` cho bước tiếp theo ở mục 14. | Tạo `starter-booking-app/AGENTS.md` (10 dòng) và `starter-booking-app/docs/handoff.md`. | Đọc lại toàn bộ `AGENTS.md` xem có dòng nào chung chung hoặc thừa thông tin code đã kể rõ không. |
| 3 | (Mở hội thoại mới, không nhắc `AGENTS.md`) Hỏi 3 câu kiểm tra về màu chính/định dạng ngày/xác nhận hủy, xử lý DB khi hủy & mã lỗi trùng giờ, và ràng buộc khi xóa phòng họp. | Agent trả lời chính xác cả 3 câu: `#b3121b`, `"Thứ Hai, 14/12"`, không dùng `confirm()`, ghi `cancelled_at`, mã `409`, không xóa phòng từng có lịch. | Kiểm tra chéo câu trả lời của agent với nội dung trong `AGENTS.md` và khởi chạy web tại `http://localhost:5190/` để đối chiếu giao diện thực tế. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không thấy chỗ lệch sau khi kiểm tra 3 câu hỏi ở hội thoại mới.
- Phát hiện bằng cách nào: Mở hội thoại mới hỏi trực tiếp 3 câu phủ cả UI, Dữ liệu và API mà không nhắc agent đọc `AGENTS.md`; đồng thời chạy `npm run server` và `npm run dev` kiểm tra giao diện thực tế trên trình duyệt (`http://localhost:5190/`).
- Đã xử lý và kiểm lại ra sao: Cả 3 câu đều khớp 100% với quy ước đã chốt trong `AGENTS.md`, web hiển thị đúng màu `#b3121b`, định dạng ngày `"Thứ Hai, 14/12"` và có đầy đủ nút xác nhận inline.
