# Nhật ký Bài 5: lệnh `rename`

- Họ tên: ...
- Lớp: ...
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Không áp dụng; không mở được Antigravity trong phiên này.
- Cài đặt hỏi trước đã bật: Không áp dụng; Computer Use bị từ chối nên không thao tác được Settings.
- Ngày làm: 10/12/2026

## 1. Ba nguồn bằng chứng (Chặng 6)

| Nguồn | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js` sau khi tự triển khai | 9/9 đạt; không có tình huống hỏng. Không có kết quả agent để kiểm tra vì chưa giao được cho Antigravity. |
| Diff | `git status --short`, `git diff --stat` | Trước khi ghi nhật ký: chỉ `todo.js` thay đổi; `git diff --stat` báo 1 tệp, 18 dòng thêm, 2 dòng xóa. Không có thay đổi nào do agent tạo. |
| Chạy thật | `node todo.js rename 2 "Gửi lịch demo cho khách"`, `node todo.js list` | In `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`; danh sách là `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách`. |
| So bản lưu | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Chỉ dòng việc #2 đổi từ `#2 [ ] Gửi lịch demo` thành `#2 [ ] Gửi lịch demo cho khách`; việc #1 giữ nguyên. Mã thoát 1 là do hai tệp có khác biệt. |

## 2. Quyết định (Chặng 7)

Mỗi điều đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không giao được khung cho Antigravity vì không bật được Computer Use trong phiên này. | Sửa | Không ghi nhận đây là kết quả agent; tự triển khai theo khung đã commit và kiểm chứng bằng bộ test, diff, chạy thật. |
| Phần `rename` trong `todo.js` | Giữ | Bộ kiểm tra đạt 9/9; lệnh thật đổi tên đúng, giữ nguyên số và trạng thái, diff chỉ có thay đổi được yêu cầu. |
| Không thấy tệp thừa hoặc thay đổi ngoài phạm vi | Giữ | `git status --short` và `git diff --stat` cho thấy phần mã chỉ chạm `todo.js`. |

## 3. Số liệu

- Số lượt em gửi cho agent: 0 (không thể mở Antigravity).
- Bộ kiểm tra ngay khi agent báo xong: Không áp dụng; agent chưa chạy.
- Bộ kiểm tra sau khi em xử lý: 9/9.
- Agent có sửa tệp nào ngoài `todo.js` không: Không có agent; phần mã tự triển khai chỉ sửa `todo.js`.
- Em đã sửa khung yêu cầu sau khi commit không (đáng ra không): Không.

## 4. Kết quả `git log --oneline`

Sau commit cuối, dán kết quả `git log --oneline` tại đây.
