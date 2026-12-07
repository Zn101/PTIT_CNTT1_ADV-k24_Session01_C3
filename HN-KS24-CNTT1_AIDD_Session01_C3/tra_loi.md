# Trả lời bài C3: Bảng trường hợp cho bộ lọc sắp đến hạn

## 1. Bảng trường hợp thử (`cases`)

| Tên hàng | Thời điểm | Mong đợi |
|---|---|---|
| `A 09:00 07/12` | `new Date(2026, 11, 7, 9, 0)` | `'T2,T4,T6'` |
| `B 06:30 07/12` | `new Date(2026, 11, 7, 6, 30)` | `'T2,T4,T6'` |
| `C 09:00 31/12` | `new Date(2026, 11, 31, 9, 0)` | `'T7'` |
| `D 09:00 15/12` | `new Date(2026, 11, 15, 9, 0)` | `''` |
| `E 23:30 08/12` | `new Date(2026, 11, 8, 23, 30)` | `'T4,T6'` |

## 2. Lý do chọn từng hàng (mỗi hàng một câu)

- **`A 09:00 07/12`**: Hàng cơ sở kiểm tra đúng hai ngày `07/12` và `08/12` để bắt bản quên lọc điều kiện chưa xong (lọt `T5`), bản chỉ lấy hạn hôm nay (thiếu `T4,T6`) hoặc bản chỉ lấy hạn ngày mai (thiếu `T2`).
- **`B 06:30 07/12`**: Thử vào sáng sớm trước 07:00 để bắt bản lấy ngày theo giờ UTC (`toISOString()`) bị lùi 7 tiếng về ngày `06/12` và trả sai thành `'T1,T2'`.
- **`C 09:00 31/12`**: Thử vào ngày cuối tháng và cuối năm để bắt bản tính ngày mai bằng cách cộng 1 trực tiếp vào số ngày (`getDate() + 1` ra `'2026-12-32'`) khiến bỏ sót việc `T7` có hạn `'2027-01-01'`.
- **`D 09:00 15/12`**: Thử thời điểm không có việc nào đến hạn hôm nay hay ngày mai để kiểm tra kết quả rỗng `''`, đồng thời bắt bản thiếu chặn dưới (lọt việc quá hạn), thiếu chặn trên (lọt `T7`) hoặc xử lý sai `due: null` (`T8`).
- **`E 23:30 08/12`**: Thử vào cuối ngày `08/12` khi `T2` đã sang quá hạn để xác nhận các việc hạn hôm nay (`T4,T6`) vẫn được giữ đến hết ngày theo giờ máy và bắt lỗi so sánh trực tiếp mốc mili-giây `new Date(t.due) >= now`.
