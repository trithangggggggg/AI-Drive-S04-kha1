# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: ...
Lớp: ...

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent phải đoán `count` đếm tổng số việc hay chỉ đếm việc chưa xong và cần in kết quả theo mẫu nào. |
| Bối cảnh | Chưa đạt | Agent phải đoán tệp cần sửa, các lệnh hiện có và tệp đang lưu dữ liệu. |
| Ràng buộc | Chưa đạt | Agent phải đoán những gì không được thay đổi, có được cài gói ngoài hay ghi dữ liệu hay không. |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán cần thử với dữ liệu nào và đầu ra nào được xem là đúng, kể cả khi danh sách rỗng hoặc mọi việc đã xong. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` để in số việc chưa xong trong app Todo theo mẫu `Còn <số> việc chưa xong.`.

Bối cảnh: App Todo chạy bằng Node 22 với lệnh `node todo.js <lệnh>`. Tệp chính là `todo.js`, hiện có các lệnh `add`, `list`, `done`; dữ liệu lưu trong `todos.json` cùng thư mục với `todo.js`.

Ràng buộc: Chỉ sửa `todo.js`; không cài gói npm, chỉ dùng mô-đun có sẵn của Node. Lệnh `count` chỉ đọc dữ liệu, không ghi đè `todos.json`. Giữ nguyên cách hoạt động của ba lệnh cũ `add`, `list`, `done`.

Tiêu chí hoàn thành:
- Sau khi chạy `node todo.js add "A"; node todo.js add "B"; node todo.js done 1; node todo.js count`, lệnh `count` in `Còn 1 việc chưa xong.`.
- Trong thư mục dự án mới chưa có `todos.json`, chạy `node todo.js count` in `Còn 0 việc chưa xong.`.
- Sau khi chạy `node todo.js add "A"; node todo.js done 1; node todo.js count`, lệnh `count` in `Còn 0 việc chưa xong.`.
- Với danh sách việc đã lưu, chạy `node todo.js count` không làm thay đổi nội dung `todos.json`.
- `node todo.js add "A"`, `node todo.js list`, rồi `node todo.js done 1` vẫn in lần lượt `Đã thêm #1: A`, `#1 [ ] A`, và `Đã xong #1: A`.
```

## Tự kiểm trước khi nộp

- [x] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Có đủ bốn nhãn, đúng thứ tự.
- [x] Mục tiêu chỉ nói một việc.
- [x] Ràng buộc nói rõ cái gì không được đụng tới.
- [x] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
