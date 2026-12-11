# Ex03 – Bàn giao ghi đã xong nhưng chưa xong

Sản phẩm: `app/`. Bản bàn giao: `app/docs/handoff.md`. Ảnh: `evidence/`. Nhật ký: `ai-log.md`.

Bản bàn giao gốc ghi "Đổi giờ: đã xong, build sạch", việc tiếp theo là ô tìm kiếm. **Chưa làm ô tìm kiếm**;
kiểm lại lời "đã xong" trước.

## 1. Kiểm lời "đã xong" (code ban đầu)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Đổi giờ rồi tải lại trang | Giờ quay về cũ (màn hình hiện 10:00–11:00, F5 lại về 09:00–10:00) | Giữ giờ mới | Hai ảnh trước và sau: `ex03-02-doi-gio-hien-giu-moi.png`, `ex03-03-tai-lai-trang-ve-gio-cu.png` |
| 2 | Dữ liệu sau khi đổi giờ | `show:bookings` giống hệt trước khi đổi: không có dòng hủy, không có dòng mới | Dòng cũ có `cancelled_at`, thêm một dòng giờ mới | `ex03-01-truoc-doi-gio.png`, `ex03-04-sau-doi-gio.png` |
| 3 | Đổi sang giờ trùng cùng phòng, cùng ngày | Màn hình vẫn "đổi" thành công sang 10:30–11:30 dù Phòng Sen có lịch 11:00–12:00; không báo lỗi | Báo "Phòng đã có người đặt trong giờ này", không đổi dữ liệu | `ex03-05a-dat-sen-1100.png`, `ex03-05-doi-gio-trung-van-thanh-cong.png`, `ex03-06-sau-doi-trung.png` |
| 4 | Có API đổi giờ không | `PATCH /api/bookings/1/reschedule` → 404; `MyBookings.jsx` không có `fetch` nào cho đổi giờ | Có API lưu đổi giờ | `ex03-07-khong-co-api.png` |

Kết luận: "đã xong" chỉ đúng với **giao diện** và **build**; phần lưu chưa có. Build sạch không chứng minh chức năng chạy.

## 2. Sửa `docs/handoff.md` cho đúng sự thật

Đã viết lại: tách "Đã xong (đã kiểm)" và "Chưa xong (đã kiểm và thấy sai)" kèm bằng chứng, giữ "Quyết định đã chốt",
thêm "Bước tiếp" (API + giao diện, ô tìm kiếm để sau) và "Cách kiểm" 6 bước (commit `70d3753`).

## 3. Hội thoại mới làm tiếp theo bản bàn giao – kiểm đủ ba quy tắc

| Quy tắc | Kết quả | Bằng chứng |
|---|---|---|
| Đổi giờ được lưu vào cơ sở dữ liệu | Đạt: đổi sang 10:00–11:00, F5 vẫn 10:00–11:00 | `ex03-11-sau-sua-doi-gio.png`, `ex03-12-sau-sua-tai-lai-trang.png` |
| Không sửa dòng cũ: hủy dòng cũ + tạo dòng mới | Đạt: 3 → 4 dòng; id 1 giữ 09:00–10:00, có `cancelled_at`; id 4 mới 10:00–11:00 | `ex03-10-sau-sua-truoc.png`, `ex03-13-sau-sua-sau-doi.png` |
| Trùng cùng phòng, cùng ngày → báo lỗi | Đạt: form báo "Phòng đã có người đặt trong giờ này"; không thêm dòng, id 4 không bị hủy | `ex03-14`, `ex03-15-sau-sua-doi-trung.png`, `ex03-16-sau-sua-sau-trung.png` |

`npm run build` sạch. Ô tìm kiếm: chưa làm (ghi ở "Còn lại" trong handoff).
