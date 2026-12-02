# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Menu phụ dạng chuỗi, chọn 1 hoặc 2 | Mỗi nhân viên một dòng có số thứ tự. Chọn 1 thì theo thứ tự bảng, chọn 2 thì xếp hạng doanh số giảm dần | Bảng rỗng báo chưa có nhân viên nào. Menu phụ sai báo lựa chọn không hợp lệ |
| 2 (2 thao tác) | Menu phụ dạng chuỗi, chọn 1 hoặc 2. Chọn 1 thì nhập mã và doanh số đơn mới. Chọn 2 thì nhập mã | Chọn 1 thì báo đã cập nhật nhân viên. Chọn 2 thì báo xóa mã và tên nhân kèm số nhân viên còn lại | Lỗi: Không có nhân viên, Lỗi: Doanh số phải là số nguyên dương. Menu phụ sai báo lựa chọn không hợp lệ và giữ nguyên |
| 3 | Không | Trả kết quả nhân viên cao nhất và nhân viên thấp nhất | Bằng nhau lấy người đứng trước còn bảng rỗng thì thông báo chưa có nhân viên nào |
| 4 (2 thống kê) | Menu phụ dạng chuỗi, chọn 1 hoặc 2. Chọn 1 thì nhập ngưỡng KPI | Chọn 1 thì tra kết quả số nhân viên đạt KPI. Chọn 2 thì trả thống kê doanh số trung bình | Lỗi: Ngưỡng KPI phải là số nguyên dương. Bảng rỗng thì báo chưa có nhân viên nào. Menu phụ sai báo lựa chọn không hợp lệ |
| Menu chính, menu phụ | Lựa chọn dạng chuỗi | Chọn 1 đến 4 thì chạy chức năng, chọn 5 thì báo chốt bảng doanh số và thoát chương trình | Menu chính sai báo lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. Menu phụ sai báo lựa chọn không hợp lệ. |

## 2. Luồng chương trình

1. In menu chính, đọc lựa chọn.
2. Chọn 1, 3 hoặc 4 mà bảng rỗng thì in Chưa có nhân viên nào.
3. Chọn 1, 2 hoặc 4 thì hiện menu phụ, đọc lựa chọn rồi gọi hàm tương ứng.
4. Nếu hàm báo lỗi thì in lỗi ra và giữ nguyên bảng.
5. Chọn 5 thì in lời chào và thoát. Chọn sai thì báo và hỏi lại.
6. Quay lại bước 1.

## 3. Xếp hạng: sort() hay sorted()

-Bảng gốc dùng để chấm công nên thứ tự không được đổi, nên chọn sorted() vì sort() sắp xếp ngay trên bảng gốc nên làm đổi thứ tự bảng, và không tốn thêm bộ nhớ đáng kể còn sorted() tạo list mới nên bảng gốc giữ nguyên, nhưng tốn thêm O(n) bộ nhớ. Nó cũng giữ thứ tự bảng khi doanh số bằng nhau.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) |
