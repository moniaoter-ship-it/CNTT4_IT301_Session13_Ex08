# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

| Lần hỏi    | Khóa | Gọi dịch vụ? | _cache sau lần hỏi |
| ------------ | ----- | --------------- | -------------------- |
| Bike 5.2 km  | 5     | Có             | {5: 35400}           |
| Car 5.2 km   | 5     | Không          | {5: 35400}           |
| Bike 5.8 km  | 5     | Không          | {5: 35400}           |
| Bike 5.24 km | 5     | Không          | {5: 35400}           |

## 2. Khóa thiếu loại xe; vì sao không dùng list

Khóa cũ chỉ có quãng đường nên Bike và Car bị dùng chung giá. Cần thêm loại xe vào khóa, ví dụ (5.2, "Car").

Không dùng list làm khóa dict vì list không thể hashable, khi chạy sẽ bị lỗi TypeError.

## 3. int hay round

int() bỏ phần thập phân, còn round() làm tròn số.

- 5.2: int = 5, round = 5.2
- 5.24: int = 5, round = 5.2
- 5.8: int = 5, round = 5.8
- 5.25: int = 5, round = 5.2

Nên dùng round(distance_km, 1) để đúng yêu cầu.

## 4. Gọi dịch vụ với quãng đường nào

Phải gọi dịch vụ bằng quãng đường đã làm tròn.

Nếu dùng quãng đường gốc thì giá lưu sẽ phụ thuộc vào lần hỏi đầu tiên. Ví dụ hỏi 5.24 trước rồi hỏi 5.2 sẽ khác với hỏi 5.2 trước rồi hỏi 5.24.

## 5. clear và clear()

clear chỉ lấy tên phương thức chứ chưa thực hiện xóa dữ liệu. Python không báo lỗi vì câu lệnh vẫn hợp lệ.

Phải viết clear() để xóa toàn bộ dữ liệu trong dict.

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

Sau khi sửa có 4 lần gọi dịch vụ.

Nếu không dùng bộ nhớ đệm thì có 1005 lần gọi.

Mỗi lần gọi mất 300 ms:

- Có cache: 1200 ms.
- Không có cache: 301500 ms.
- Tiết kiệm: 300300 ms, bằng 300,3 giây.

## 7. Kích thước bộ nhớ đệm

Bộ nhớ đệm có thể tăng mãi nếu có nhiều khóa mới.

Quãng đường từ 0.1 đến 50 km có 500 mức. Có 2 loại xe nên tối đa có 1000 khóa.

Bộ nhớ đệm không đáng dùng khi mỗi đầu vào gần như chỉ xuất hiện một lần vì không tiết kiệm được số lần gọi dịch vụ.

## 8. Bộ dữ liệu thử

| Dữ liệu                 | Kết quả mong đợi       | Sau khi sửa  |
| ------------------------- | -------------------------- | ------------- |
| Bike và Car cùng 5.2 km | 35400 và 90700            | Đúng        |
| Bike 5.2 km và 5.24 km   | Cùng giá 35400           | Đúng        |
| Hỏi lại sau reset       | Dịch vụ gọi lại        | Đúng        |
| Đổi surge không reset  | Vẫn lấy giá cũ         | Không đúng |
| Hỏi Car 5.2 km 1000 lần | Chỉ gọi dịch vụ 1 lần | Đúng        |
