# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: Nguyễn Tiến Lộc
Lớp: ENG_CNTT2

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
| Mục tiêu | Chưa đạt | Agent phải đoán lệnh `count` dùng để đếm cái gì (tổng số việc, số việc chưa xong hay đã xong) và in kết quả theo mẫu nào. |
| Bối cảnh | Chưa đạt | Agent phải đoán phiên bản Node, tệp mã nguồn cần sửa là tệp nào, tệp dữ liệu nằm ở đâu với cấu trúc ra sao, và app hiện có những lệnh nào. |
| Ràng buộc | Chưa đạt | Agent phải đoán những gì không được phép đụng tới hoặc thay đổi (tệp khác, gói npm ngoài, cấu trúc `todos.json`, và hành vi các lệnh cũ). |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán cần chạy lệnh cụ thể nào với dữ liệu mẫu ra sao, thấy đầu ra chính xác nào thì đạt, và những trường hợp biên hay lệnh cũ nào cần kiểm tra. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào app Todo để in ra số việc chưa xong theo mẫu `Còn <số> việc chưa xong.`.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal với cú pháp `node todo.js <lệnh>`. Tệp chính là `todo.js`, hiện đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục (`[ ]` là chưa xong, `[x]` là đã xong).

Ràng buộc: Chỉ sửa `todo.js`, chỉ dùng mô-đun có sẵn của Node và không cài gói npm. Không đổi cách lưu dữ liệu của `todos.json`. Lệnh `count` chỉ đọc dữ liệu, không được ghi đè `todos.json`. Ba lệnh cũ (`add`, `list`, `done`) giữ nguyên hành vi như trước.

Tiêu chí hoàn thành:
- Có 3 việc chưa xong và 1 việc đã xong trong `todos.json`: chạy `node todo.js count` in đúng `Còn 3 việc chưa xong.` và thoát mã 0.
- Chưa có việc nào (`todos.json` chưa tồn tại hoặc danh sách việc rỗng): chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.` và thoát mã 0.
- Mọi việc trong `todos.json` đều đã xong (`done: true`): chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.` và thoát mã 0.
- Sau khi chạy `node todo.js count`, nội dung tệp `todos.json` giữ nguyên không đổi (nếu trước đó chưa có tệp thì không tự tạo tệp mới).
- Ba lệnh cũ giữ nguyên: `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`, `node todo.js list` in `#1 [ ] Đặt phòng họp`, `node todo.js done 1` in `Đã xong #1: Đặt phòng họp`.
```

## Tự kiểm trước khi nộp

- [x] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Có đủ bốn nhãn, đúng thứ tự.
- [x] Mục tiêu chỉ nói một việc.
- [x] Ràng buộc nói rõ cái gì không được đụng tới.
- [x] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
