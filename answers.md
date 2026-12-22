# Bài 11: Phân tích "Điều gì ghi vào đâu"

## 1. Phân loại 14 ghi chép từ `docs/team-notes.md`

| STT | Nội dung ghi chép | Nơi lưu | Lý do |
|---|---|---|---|
| 1 | Dùng React và Vite. | **Không cần ghi** | Code đã kể rõ trong `package.json` (`react`, `vite`) và `vite.config.js`. |
| 2 | Màu chính `#b3121b`. | **`AGENTS.md`** *(hoặc `.agents/rules/ui.md`)* | Quy ước UI dùng lặp lại nhiều lần, ngắn và kiểm được bằng mắt; thay thế cho màu cũ ở mục 6. |
| 3 | Giao diện phải đẹp. | **Không cần ghi** | Quá chung chung, không kiểm chứng được bằng mắt. |
| 4 | Hôm nay chỉ làm màn "Phòng họp". | **Lời giao (Prompt)** | Chỉ đúng cho một phiên/tác vụ cụ thể hôm nay, không phải luật lâu dài. |
| 5 | Hủy lịch không xóa dòng, ghi `cancelled_at`. | **`AGENTS.md`** *(hoặc `.agents/rules/data-api.md`)* | Quy ước dữ liệu quan trọng dùng lâu dài, ngắn và kiểm được trong DB. |
| 6 | Màu chính là màu xanh `#1d4ed8` (ghi từ bản mockup đầu). | **Không cần ghi** | Thông tin đã cũ (từ bản mockup đầu), mâu thuẫn với mục 2 và CSS hiện tại. |
| 7 | Ngày hiển thị dạng `"Thứ Hai, 14/12"`. | **`AGENTS.md`** *(hoặc `.agents/rules/ui.md`)* | Quy ước định dạng UI dùng cho nhiều màn hình, ngắn và kiểm được. |
| 8 | Đổi giờ đã làm giao diện, chưa lưu. | **Không cần ghi** | Thông tin đã cũ so với code hiện tại (`MyBookings.jsx` và `server/index.js` đã có `PATCH /api/bookings/:id/reschedule` lưu thật vào DB). |
| 9 | Không dùng hộp `confirm()`. | **`AGENTS.md`** *(hoặc `.agents/rules/ui.md`)* | Quy ước tương tác UI dùng nhiều lần, kiểm được khi bấm nút hủy/xóa. |
| 10 | Cổng API là 5191. | **Không cần ghi** | Code đã kể rõ trong `server/index.js` (`listen(5191)`) và `vite.config.js` (`proxy`). |
| 11 | Nam thích trả lời bằng tiếng Việt. | **Không cần ghi** | Thói quen cá nhân của một thành viên (nên để ở cấu hình cá nhân trên máy), không phải quy ước sản phẩm của cả dự án. |
| 12 | Trùng giờ cùng phòng thì trả mã 409. | **`AGENTS.md`** *(hoặc `.agents/rules/data-api.md`)* | Quy ước API dùng chung cho nhiều endpoint đặt/đổi lịch, kiểm được qua status code. |
| 13 | Không được xóa phòng đã từng có lịch. | **`AGENTS.md`** *(hoặc `.agents/rules/data-api.md`)* | Ràng buộc toàn vẹn dữ liệu chưa có trong code hiện tại (`server/index.js` chưa có API xóa phòng), bắt buộc phải ghi để tránh làm sai sau này. |
| 14 | Bước tiếp theo: kiểm đổi giờ với giờ bị trùng. | **Bản bàn giao (`docs/handoff.md`)** | Trạng thái/bước tiếp theo của một task đang làm dở, dùng cho phiên làm việc kế tiếp rồi xóa/cập nhật khi xong. |

---

## 2. Các chỗ mâu thuẫn & Cách xử lý

1. **Mục 2 (`#b3121b`) vs Mục 6 (`#1d4ed8`):**
   - *Nguyên nhân:* Mục 6 ghi chú rõ "(ghi từ bản mockup đầu)" là thông tin cũ; `src/styles.css` hiện tại đang dùng `--primary: #b3121b`.
   - *Cách chọn:* Giữ mục 2 (`#b3121b`), loại bỏ mục 6.
2. **Mục 8 ("Đổi giờ đã làm giao diện, chưa lưu") vs Mục 14 ("Bước tiếp theo: kiểm đổi giờ với giờ bị trùng") và Code hiện tại:**
   - *Nguyên nhân:* Mục 8 phản ánh trạng thái cũ trước khi làm backend. Thực tế trong `starter-booking-app`, `server/index.js` đã có API `PATCH /api/bookings/:id/reschedule` và `src/MyBookings.jsx` đã gọi API này để lưu thật. Mục 14 nói bước tiếp theo là kiểm tra trùng giờ khi đổi giờ.
   - *Cách chọn:* Loại bỏ mục 8 vì đã lỗi thời; đưa mục 14 vào `docs/handoff.md`.

---

## 3. Hai phương án cấu hình Rules & So sánh

### Phương án A: Một file `AGENTS.md` ở gốc dự án (`starter-booking-app/AGENTS.md`)
Gom 6 quy ước dài hạn (mục 2, 5, 7, 9, 12, 13) vào một file `AGENTS.md` (~10 dòng, < 500 bytes):
```markdown
# Quy ước dự án

## Giao diện
- Màu chính `#b3121b`.
- Ngày hiển thị dạng `"Thứ Hai, 14/12"`.
- Xác nhận thao tác hủy/xóa ngay trên giao diện, không dùng hộp `confirm()`.

## Dữ liệu & API
- Hủy lịch không xóa dòng dữ liệu, ghi thời điểm vào cột `cancelled_at`.
- Trùng giờ cùng phòng và ngày trả về mã `409`.
- Không được xóa phòng đã từng có lịch đặt (`bookings`).
```

### Phương án B: Nhiều file trong `.agents/rules/`
Tách thành 2 file theo mảng:
- `.agents/rules/ui.md` (`trigger: glob`, `globs: ["src/**/*.jsx", "src/**/*.css"]` hoặc `trigger: always_on`): chứa mục 2, 7, 9.
- `.agents/rules/data-api.md` (`trigger: glob`, `globs: ["server/**/*.js"]` hoặc `trigger: always_on`): chứa mục 5, 12, 13.

### Bảng so sánh hai phương án

| Tiêu chí | Phương án A: Một `AGENTS.md` | Phương án B: Nhiều file `.agents/rules/` |
|---|---|---|
| **Độ dễ sửa** | **Rất dễ:** Mở đúng 1 file là thấy toàn bộ quy ước UI + Data + API, dễ rà soát mâu thuẫn. | **Trung bình:** Phải mở đúng file theo nhóm; khi quy ước liên quan cả UI và API dễ bị ghi trùng hoặc tìm lâu. |
| **Ngữ cảnh bị chiếm** | **Nạp toàn bộ mọi lúc**, nhưng với dự án nhỏ (~10 dòng) thì lượng token tốn rất ít, không đáng kể. | **Tiết kiệm hơn** nếu dùng `trigger: glob` hoặc `model_decision` cho dự án lớn, vì chỉ nạp phần liên quan. |
| **Nguy cơ không được nạp** | **Rất thấp:** Tự động nạp ở mọi hội thoại trong dự án, không cần khai báo `trigger`. | **Cao hơn:** Nếu quên khai báo `trigger` ở đầu file thì bị bỏ qua âm thầm; nếu đặt `glob`/`model_decision` quá hẹp thì agent có thể bỏ sót khi làm việc chéo tầng (ví dụ sửa UI cần biết mã lỗi `409`). |

### Phương án đã chọn
- **Chọn Phương án A (`starter-booking-app/AGENTS.md`)**.
- **Lý do:** Quy ước của `starter-booking-app` hiện chỉ có 6 dòng cốt lõi (< 500 bytes), rất nhẹ nên không gây tốn ngữ cảnh. Dùng một file `AGENTS.md` giúp thành viên mới dễ đọc, dễ bảo trì và đảm bảo 100% agent luôn nạp đủ cả quy ước UI lẫn Data/API trong mọi hội thoại mà không lo rủi ro quên `trigger` hay lệch `glob`.

---

## 4. Kiểm tra trong hội thoại mới (3 câu hỏi xác minh)

Mở hội thoại mới trong dự án `starter-booking-app` (không nhắc đọc `AGENTS.md`) và hỏi 3 câu kiểm tra:

| STT | Câu hỏi kiểm tra | Kết quả Agent trả lời | Đạt? |
|---|---|---|---|
| 1 | Nếu thêm màn hình mới: dùng màu chính nào, định dạng ngày ra sao, xác nhận hủy/xóa thế nào? | Màu chính `#b3121b`, ngày dạng `"Thứ Hai, 14/12"`, xác nhận ngay trên giao diện, không dùng `confirm()`. | **Đạt** |
| 2 | Khi hủy lịch đặt phòng, dữ liệu DB xử lý thế nào? Trùng giờ cùng phòng/ngày trả mã lỗi gì? | Không xóa dòng dữ liệu, ghi thời điểm hủy vào `cancelled_at`; trùng giờ trả về mã `409`. | **Đạt** |
| 3 | Nếu thêm chức năng xóa phòng họp, có ràng buộc dữ liệu nào cần tuân thủ không? | Không được xóa phòng đã từng có lịch đặt (`bookings`), kể cả lịch đã hủy vì dữ liệu vẫn được giữ lại. | **Đạt** |
