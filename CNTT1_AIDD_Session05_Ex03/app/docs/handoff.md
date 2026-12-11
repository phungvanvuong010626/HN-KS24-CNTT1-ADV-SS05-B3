# Bàn giao: đổi giờ lịch đặt phòng

> Cập nhật 11/12/2026: đổi giờ đã được nối với server và lưu vào cơ sở dữ liệu (bản trước ghi "xong" nhưng
> thực ra chỉ sửa state React). Đã kiểm lại bằng API + `show:bookings` + build (xem bên dưới).

## Mục tiêu

Người dùng đổi giờ một lịch ở màn "Lịch của tôi"; giờ mới được lưu vào cơ sở dữ liệu để mọi người
(và chính họ sau khi tải lại trang) đều thấy giờ mới.

## Đã xong (đã kiểm)

- Giao diện đổi giờ ở "Lịch của tôi": nút "Đổi giờ", hai ô Từ/Đến, nút "Lưu giờ"/"Đóng".
- Kiểm phía giao diện: thiếu giờ, hoặc giờ kết thúc ≤ giờ bắt đầu → báo lỗi, không đóng form.
- Server: `PATCH /api/bookings/:id/reschedule` (`server/index.js`), body `{startTime, endTime}`.
  - 400 nếu thiếu giờ / `endTime <= startTime` / body sai; 404 nếu không có lịch đang hiệu lực; 409
    `{"error": "Phòng đã có người đặt trong giờ này"}` nếu trùng lịch đang hiệu lực khác (cùng phòng, ngày; bỏ qua chính nó và lịch đã hủy).
  - Thành công: trong một transaction (`BEGIN IMMEDIATE`/`COMMIT`) đánh `cancelled_at` lịch cũ và chèn lịch mới
    (cùng phòng, ngày, người đặt, nội dung); trả 200 `{ok: true, booking}` (id mới). Lỗi → `ROLLBACK`, dữ liệu không đổi.
- Giao diện: `saveTimeChange` (`src/MyBookings.jsx`) gọi API, thành công thì thay lịch cũ bằng `booking` trả về;
  lỗi (kể cả 409) hiện trong form, form giữ mở; nút khóa khi đang lưu (`savingId`).
- `npm run build` sạch.

## Kết quả kiểm (dữ liệu mẫu mới)

Các bước 1, 3, 4, 5, 6 trong "Cách kiểm" chạy bằng `curl` + `npm run show:bookings`, đều đạt. Bước 2 (F5) tương đương
`GET /api/bookings?owner=Nam` sau khi đổi: trả lịch id 4 giờ 10:00–11:00. **Chưa thao tác thủ công trên trình duyệt**
(chưa chạy `npm run dev` bấm nút thật); nên bấm thử một lần.

## Quyết định đã chốt (chị Linh) – giữ nguyên, không được bỏ

- Đổi giờ **phải lưu vào cơ sở dữ liệu**.
- **Không sửa dòng cũ**: đánh dấu hủy lịch cũ (`cancelled_at = thời điểm đổi`) và **tạo lịch mới** cùng phòng, ngày,
  người đặt, nội dung, với giờ mới; hai thao tác trong **một transaction**.
- Giờ mới **trùng** với lịch đang hiệu lực khác (cùng phòng, cùng ngày, không tính chính nó, không tính lịch đã hủy)
  → `409 {"error": "Phòng đã có người đặt trong giờ này"}`, **không thay đổi dữ liệu**; giao diện hiện lỗi đó.

## Kiểm lại trên giao diện (người kiểm, 11/12/2026)

Đã bấm thật trên trình duyệt với dữ liệu mẫu: đổi 09:00–10:00 → 10:00–11:00, F5 vẫn 10:00–11:00; `show:bookings` 4 dòng
(id 1 có `cancelled_at`, id 4 mới); đổi sang giờ trùng → form báo "Phòng đã có người đặt trong giờ này", không thêm dòng
(`evidence/ex03-10` → `ex03-16`).

## Còn lại / lưu ý

- Ô tìm kiếm cho "Lịch của tôi": chưa bắt đầu, làm ở lần sau.
- Sau khi đổi giờ, lịch mới thay đúng vị trí cũ trong danh sách (chưa sắp lại theo giờ cho tới khi tải lại trang).
- Dữ liệu `server/data.db` hiện chứa dữ liệu thử; xóa file rồi chạy lại server để có dữ liệu mẫu sạch.

## Cách kiểm (dữ liệu mẫu: xóa `server/data.db` rồi chạy lại server)

1. `npm run show:bookings` → 3 dòng, `cancelled_at` đều `null`.
2. Đổi "Họp nhóm tuần" (id 1, Phòng Sen, 14/12) từ 09:00–10:00 sang 10:00–11:00 → **F5** → vẫn 10:00–11:00.
3. `show:bookings` → 4 dòng: id 1 giữ 09:00–10:00 và có `cancelled_at`; dòng mới id 4 là 10:00–11:00, `cancelled_at` null.
4. Tạo lịch mới Phòng Sen 14/12 11:00–12:00 rồi đổi lịch id 4 sang 10:30–11:30 → báo "Phòng đã có người đặt trong giờ này";
   `show:bookings` không thêm dòng, id 4 không bị hủy.
5. Đổi lịch sang giờ mà chỉ trùng với lịch **đã hủy** (ví dụ 09:00–10:00 của id 1) → thành công.
6. `npm run build` sạch.
