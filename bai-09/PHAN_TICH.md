# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` |str |int |sai định dạng trả về None |
| `count_by_hour(times)` | danh sách chuỗi thời gian đặt hàng | | Gặp phần tử không hợp lệ parse_hour trả về None|
| `peak_hour_message(times)` |danh sách times (list) |chuỗi thông báo kết quả cho người bán |Danh sách rỗng hoặc toàn lỗi => "Chưa có đơn hàng hợp lệ. Bỏ qua X dòng lỗi." |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử
Một ngày có đúng 24 khung giờ tròn cố định (từ 0 đến 23). Bài toán chỉ cần tìm tổng số đơn mỗi giờ để chọn giờ cao điểm chứ không cần lưu chi tiết từng đơn
| Giờ | Số đơn |
|---|---|
| 09 | 1|
| 13 | 1|
| 20 | 3|
| 21 | 1|

## 3. Các bước kiểm tra trong parse_hour
1 kiểm tra đầu vào là chuỗi và xóa khoảng trắng 2 đầu 
2 kiểm tra độ dài chuỗi sau khi cắt
3 kiểm tra ký tự ở giữa phải là dấu :
4 kiểm tra 2 ký tự giờ và 2 ký tự phút đều là chữ số từ 0 - 9
5 ép kiểu dữ liệu thành int
## 4. Mã giả của peak_hour_message
def peak_hour_message(times):
    counts, invalid_count = count_by_hour(times)

    best_hour = 0
    max_orders = counts[0]

    for hour in range(1, 24):
        # Dùng '>' thay vì '>=' để giữ nguyên giờ sớm hơn khi số đơn bằng nhau
        if counts[hour] > max_orders:
            max_orders = counts[hour]
            best_hour = hour

    if max_orders == 0:
        return f"Chưa có đơn hàng hợp lệ. Bỏ qua {invalid_count} dòng lỗi."

    return f"Giờ cao điểm: {best_hour:02d}:00 - {best_hour:02d}:59 ({max_orders} đơn). Bỏ qua {invalid_count} dòng lỗi."
## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` |O(n) |O(1) |
| `peak_hour_message` |O(n) |O(1) |

So với cách lưu tất cả các giờ rồi sắp xếp:
Nhanh hơn vì chỉ duyệt qua danh sách 1 lượt duy nhất, không mất công sắp xếp lại toàn bộ đơn
## 6. Thêm khung giờ vắng nhất
Không cần thêm cấu trúc dữ liệu mới, vẫn dùng mảng 24 ô đếm counts hiện tại.
Độ phức tạp Không thay đổi. Vẫn chỉ duyệt qua mảng 24 phần tử trong cùng một vòng lặp cố định