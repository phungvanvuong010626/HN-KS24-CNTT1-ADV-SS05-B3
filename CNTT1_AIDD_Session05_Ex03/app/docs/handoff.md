# Bàn giao: đổi giờ lịch đặt phòng

> Bản cũ ghi "Đổi giờ: đã xong, build sạch" và chuyển sang ô tìm kiếm. Kiểm lại ngày 11/12/2026 thấy
> **chưa xong**: build sạch nhưng giờ mới không được lưu. Bản này ghi lại đúng sự thật.

## Mục tiêu

Người dùng đổi giờ một lịch ở màn "Lịch của tôi"; giờ mới được lưu vào cơ sở dữ liệu để mọi người
(và chính họ sau khi tải lại trang) đều thấy giờ mới.

## Đã xong (đã kiểm)

- Giao diện đổi giờ ở "Lịch của tôi": nút "Đổi giờ", hai ô Từ/Đến, nút "Lưu giờ"/"Đóng".
- Kiểm phía giao diện: thiếu giờ, hoặc giờ kết thúc ≤ giờ bắt đầu → báo lỗi, không đóng form.
- `npm run build` sạch.

## Chưa xong (đã kiểm và thấy sai)

| # | Hiện trạng | Bằng chứng |
|---|---|---|
| 1 | `saveTimeChange` trong `src/MyBookings.jsx` **chỉ sửa state React**, không gọi API nào. Tải lại trang → giờ quay về cũ. Đồng nghiệp vẫn thấy giờ cũ (đúng lời chị Linh). | `evidence/ex03-01…03` |
| 2 | Server **không có API đổi giờ** (`server/index.js` chỉ có GET/POST bookings và PATCH cancel). | `curl -X PATCH /api/bookings/1/reschedule` → 404 |
| 3 | Dữ liệu không đổi sau khi "đổi giờ": không có dòng cũ bị đánh `cancelled_at`, không có dòng mới. | `npm run show:bookings` trước/sau giống hệt |
| 4 | Không kiểm trùng giờ khi đổi: đổi "Họp nhóm tuần" (Phòng Sen) sang giờ bất kỳ đều "thành công" trên màn hình. Server chưa có chỗ kiểm. | `evidence/ex03-05` |

## Quyết định đã chốt (chị Linh)

- Đổi giờ **phải lưu vào cơ sở dữ liệu**.
- **Không sửa dòng cũ**: đánh dấu hủy lịch cũ (`cancelled_at = thời điểm đổi`) và **tạo lịch mới** cùng phòng, ngày,
  người đặt, nội dung, với giờ mới. Hai thao tác này làm trong **một transaction**.
- Giờ mới **trùng** với lịch đang hiệu lực khác (cùng phòng, cùng ngày, không tính chính lịch đang đổi, không tính lịch
  đã hủy) → báo lỗi `409 {"error": "Phòng đã có người đặt trong giờ này"}`, **không thay đổi dữ liệu**; giao diện hiện lỗi đó.

## Bước tiếp

1. Server: thêm `PATCH /api/bookings/:id/reschedule`, body `{startTime, endTime}`.
   - 400 nếu thiếu giờ hoặc `endTime <= startTime`; 404 nếu không có lịch đang hiệu lực với id đó; 409 nếu trùng.
   - Thành công: 200 `{ok: true, booking: <lịch mới, cùng dạng với GET /api/bookings>}`.
2. Giao diện: `saveTimeChange` gọi API trên; thành công thì thay lịch cũ bằng `booking` trả về (id mới); lỗi thì hiện
   thông báo trong form, giữ form mở.
3. **Sau đó** mới làm việc kế: ô tìm kiếm cho "Lịch của tôi" (chưa bắt đầu, không làm chung lần này).

## Cách kiểm (dữ liệu mẫu: xóa `server/data.db` rồi chạy lại server)

1. `npm run show:bookings` → 3 dòng, `cancelled_at` đều `null`.
2. Đổi "Họp nhóm tuần" (id 1, Phòng Sen, 14/12) từ 09:00–10:00 sang 10:00–11:00 → **F5** → vẫn 10:00–11:00.
3. `show:bookings` → 4 dòng: id 1 giữ 09:00–10:00 và có `cancelled_at`; dòng mới id 4 là 10:00–11:00, `cancelled_at` null.
4. Tạo lịch mới Phòng Sen 14/12 11:00–12:00 rồi đổi lịch id 4 sang 10:30–11:30 → báo "Phòng đã có người đặt trong giờ này";
   `show:bookings` không thêm dòng, id 4 không bị hủy.
5. Đổi lịch sang giờ mà chỉ trùng với lịch **đã hủy** (ví dụ 09:00–10:00 của id 1) → thành công.
6. `npm run build` sạch.
