# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (hội thoại 1, Claude Code) | Dán nguyên đề "S05 Bài 03 – Bàn giao ghi đã xong nhưng chưa xong"; yêu cầu chưa làm ô tìm kiếm, kiểm lời "đã xong" trước. | Tái hiện bằng giao diện + `show:bookings`: giờ quay về cũ sau F5, dữ liệu không đổi, không có API, đổi trùng vẫn "thành công". Viết lại `docs/handoff.md`. | Xem ảnh `ex03-01` → `ex03-07`; đọc `MyBookings.jsx` thấy `saveTimeChange` chỉ `setBookings`. |
| 2 (hội thoại 2 – mới) | "Dự án ở thư mục D:\ADV\SS05\submission\TenLop_AIDD_Session05_Ex03\app (đã npm install). Đọc docs/handoff.md rồi làm tiếp theo mục "Bước tiếp" của bản bàn giao đó, kiểm theo mục "Cách kiểm". Chạy server bằng `node server/index.js` (cổng 5191) ở nền, tắt đúng tiến trình đó khi xong; không commit git. Cuối cùng cập nhật docs/handoff.md cho đúng trạng thái mới và báo lại: đã sửa file nào, kết quả từng bước kiểm (dán output npm run show:bookings)." | Thêm `PATCH /api/bookings/:id/reschedule` (transaction, hủy cũ + tạo mới, 400/404/409); `saveTimeChange` gọi API; cập nhật handoff. Báo 6 bước kiểm đạt bằng curl, chưa bấm trên trình duyệt. | Đọc diff; xóa `data.db`, tự bấm trên giao diện đủ 3 quy tắc, chụp `ex03-10` → `ex03-16`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: khi "cập nhật handoff cho đúng trạng thái mới", agent hội thoại 2 **xóa mất mục "Quyết định đã chốt"** (quy tắc của chị Linh: không sửa dòng cũ, trùng giờ báo lỗi). Code lần này đúng, nhưng hội thoại sau đọc handoff sẽ không còn biết quy tắc – đúng kiểu lỗi làm mất lịch sử. Ngoài ra agent không kiểm trên giao diện (bước F5 chỉ kiểm bằng GET API).
- Phát hiện bằng cách nào: so `git diff` của `docs/handoff.md` trước/sau hội thoại 2; đọc báo cáo thấy "chưa bấm thử trên trình duyệt".
- Đã xử lý và kiểm lại ra sao: thêm lại mục "Quyết định đã chốt" vào handoff, thêm mục "Kiểm lại trên giao diện"; tự bấm lại đủ các bước trên dữ liệu sạch – cả ba quy tắc đạt (`ex03-10` → `ex03-16`). Lưu ý nhỏ agent tự nêu: sau khi đổi giờ, danh sách chưa sắp lại theo giờ đến khi tải lại trang – ghi trong handoff, không thuộc ba quy tắc.

> Ghi chú: các lời giao ở trên chép nguyên văn nên còn đường dẫn `TenLop_AIDD_Session05_...`; khi nộp, thư mục được đổi tên thành `CNTT1_AIDD_Session05_Ex03`.
