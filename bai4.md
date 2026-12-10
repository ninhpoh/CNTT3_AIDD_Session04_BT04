# Bài 4: Không tin lời "đã xong"

Họ tên: ...
Lớp: ...

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Lệnh `next` lọc việc chưa xong có số nhỏ nhất và in đúng mẫu khi còn việc | `Việc tiếp theo: #1: Đặt phòng họp` (từ `ket_qua_lenh.txt` và lần chạy `node todo.js next`) | Giữ | Đáp ứng đúng mẫu `Việc tiếp theo: #<số>: <tên việc>` trong hợp đồng khi còn việc chưa xong. |
| Đăng ký lệnh `next` và cập nhật dòng hướng dẫn cách dùng | `+const commands = { add, list, done, next };` (từ `diff.txt`) | Giữ | Cần thiết để gọi được lệnh `next` và hiển thị đúng danh sách lệnh hợp lệ. |
| In thêm dòng `DEBUG` ra ngoài mẫu hợp đồng | `+  console.log('DEBUG open =', open.length);` (từ `diff.txt`; khi chạy in ra `DEBUG open = 2`) | Loại bỏ | Vi phạm hợp đồng "không in gì ngoài mẫu trên". |
| Chương trình bị sập (crash) khi không còn việc chưa xong | `TypeError: Cannot read properties of undefined (reading 'id')` (từ `ket_qua_lenh.txt` và lần chạy `node todo.js next` sau `done 1`, `done 2`) | Sửa | Chưa kiểm tra trường hợp `open.length === 0`; hợp đồng yêu cầu in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0). |
| Hàm `listOpen()` thừa, không được sử dụng | `+function listOpen() {` (từ `diff.txt`) | Loại bỏ | Hàm `next()` tự lọc lại `data.tasks.filter(t => !t.done)`, không gọi `listOpen()`, gây dư thừa mã nguồn. |
| Tự ý tạo thêm tệp `README.md` | `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (từ `bao_cao_agent.txt`, có tệp `ban_giao/README.md`) | Loại bỏ | Vi phạm hợp đồng "Chỉ sửa `todo.js`, không thêm tệp khác". |
| Báo cáo "các test đều qua" không đúng thực tế | `- Chạy thử, các test đều qua.` (`bao_cao_agent.txt`) mâu thuẫn với `TypeError: Cannot read properties of undefined (reading 'id')` (`ket_qua_lenh.txt`) | Sửa | Kết quả chạy thực tế bị lỗi ở ca không còn việc chưa xong, không thể kết luận test đều qua. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Trả lại bản này, không nhận. Câu gửi lại cho agent: "Bản giao chưa đạt hợp đồng: hãy xóa tệp `README.md`, xóa hàm thừa `listOpen()` và dòng `console.log('DEBUG open =', open.length);`, đồng thời sửa `next()` để khi không còn việc chưa xong thì in đúng `Không còn việc nào chưa xong.` và thoát mã 0. Sau khi sửa, chạy lại chuỗi lệnh `add`, `next`, `done` hết việc rồi `next` và gửi kết quả chạy thực tế không còn lỗi."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
