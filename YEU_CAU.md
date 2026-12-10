# Yêu cầu cho lệnh `rename`

Họ tên: ...
Lớp: ...

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 của `../CAC_BUOC.md`.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách, thiếu tên mới, tên mới rỗng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` để đổi tên một việc đã có trong app Todo và báo tên cũ cùng tên mới.

Bối cảnh: App chạy bằng Node 22; tệp chính là `todo.js`, đang có các lệnh `add`, `list`, `done`. Dữ liệu nằm trong `todos.json` cùng thư mục với `todo.js`; mỗi việc có số, tên và trạng thái xong hoặc chưa xong.

Ràng buộc: Chỉ sửa `todo.js`; không cài gói npm và không đổi cách lưu `todos.json`. Giữ nguyên số, trạng thái của việc được đổi tên và dữ liệu các việc khác. Tên mới nhận đủ nhiều từ không cần dấu nháy. Khi không làm được, in đúng một dòng nêu lý do, thoát mã 1 và không đổi dữ liệu. Ba lệnh cũ `add`, `list`, `done` phải giữ nguyên cách chạy.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp": `node todo.js rename 1 "Đặt phòng lớn"` in `Đã đổi tên #1: Đặt phòng họp -> Đặt phòng lớn` và thoát mã 0.
- Có việc #1 đã xong tên "A" và #2 chưa xong tên "B": `node todo.js rename 2 "B mới"` rồi `node todo.js list` cho thấy `#1 [x] A` và `#2 [ ] B mới`; số và trạng thái giữ nguyên.
- Có việc #1 tên "A": `node todo.js rename 1 Gửi lịch demo` rồi `node todo.js list` cho thấy `#1 [ ] Gửi lịch demo`.
- Với dữ liệu có việc #1 tên "A", `node todo.js rename abc X` và `node todo.js rename 99 X` mỗi lệnh in một dòng lý do, thoát mã 1 và giữ nguyên dữ liệu.
- Với dữ liệu có việc #1 tên "A", `node todo.js rename 1` và `node todo.js rename 1 "   "` mỗi lệnh in một dòng lý do, thoát mã 1 và giữ nguyên dữ liệu.
- `node todo.js add "A"`, `node todo.js done 1` và `node todo.js list` vẫn lần lượt in `Đã thêm #1: A`, `Đã xong #1: A` và `#1 [x] A`.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
