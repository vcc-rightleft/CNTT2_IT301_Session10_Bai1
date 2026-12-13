# Phân tích lỗi: hoàn tác, làm lại trong trình soạn mô tả

## 1. Chạy tay kịch bản (mã hiện tại)

Quy ước: A = Tai nghe, B = không dây, C = chống ồn, D = pin 30 giờ.

| Thao tác | parts | undo_stack | redo_stack |
|---|---|---|---|
| Khởi tạo | [] | [] | [] |
| write(A) | [A] | [A] | [] |
| write(B) | [A,B] | [A,B] | [] |
| write(C) | [A,B,C] | [A,B,C] | [] |
| undo() | [A,B] | [A,B] | [C] |
| redo() | [A,B,C] | [A,B] | [] |
| undo() | [A,B] | [A] | [B] |
| write(D) | [A,B,D] | [A,D] | [B] |
| redo() | [A,B,D,B] | [A,D] | [] |
| undo() lần 1 | [A,B,D] | [A] | [D] |
| undo() lần 2 | [A,B] | [] | [D,A] |
| undo() lần 3 | [A,B] | [] | [D,A] |

Lần undo thứ 3 gây IndexError. Nguyên nhân là redo không đưa phần tử trở lại undo_stack, khiến hai danh sách mất đồng bộ.

## 2. Sửa redo; kiểm tra lại

Thêm dòng `self.undo_stack.append(part)` vào redo.

Kiểm tra:

- write(A), write(B): [A,B]
- undo(): [A]
- redo(): [A,B]
- undo(): [A]

Kết quả đúng.

## 3. Viết mới rồi làm lại; sửa write

Chuỗi thao tác: write(A), write(B), undo(), write(X), redo().

- Trước khi sửa: A X B.
- Mong đợi: A X.
- Nguyên nhân: redo_stack vẫn chứa B.
- Cách sửa: thêm `self.redo_stack.clear()` vào write.

## 4. Sửa undo; vì sao không bao try/except

Thêm điều kiện kiểm tra `if self.undo_stack:` trước khi thực hiện pop.

Không nên dùng try/except bao quanh toàn bộ hàm vì có thể che giấu lỗi khác và làm trạng thái các stack mất đồng bộ.

Hai stack phù hợp hơn hàng đợi vì stack hoạt động theo LIFO, thao tác thực hiện gần nhất được hoàn tác trước.

## 5. Big-O

| Phương thức | Big-O | Lý do |
|---|---|---|
| write() | O(n) | Xóa redo_stack |
| undo() | O(1) | Thêm, xóa cuối stack |
| redo() | O(1) | Thêm, xóa cuối stack |
| text() | O(n) | Nối các cụm từ |

Trong đó n là số cụm trong lịch sử thao tác; append có thời gian O(1) khấu hao, độ dài mỗi cụm được giả định là giới hạn.

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| undo() khi rỗng | "" | "" |
| write(A), redo() | A | A |
| write(A,B), undo 2 lần, redo 2 lần | A B | A B |
| write(A,B), undo(), write(X), redo() | A X | A X |
