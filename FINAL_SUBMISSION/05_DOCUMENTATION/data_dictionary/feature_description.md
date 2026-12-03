# Feature Description – NSL-KDD

## 1. Mục đích

Tài liệu này mô tả cách tổ chức và ý nghĩa tổng quát của các nhóm thuộc tính trong bộ dữ liệu NSL-KDD được sử dụng trong BTL. Danh sách tên cột và mô tả chi tiết từng thuộc tính được lưu trong `data_dictionary.csv`; file Markdown này bổ sung hướng dẫn đọc và phân nhóm thuộc tính.

## 2. Đơn vị quan sát

Mỗi dòng dữ liệu đại diện cho một bản ghi kết nối mạng (connection record), không phải một gói tin riêng lẻ. Bản ghi được mô tả bằng các đặc trưng về thời lượng, giao thức, dịch vụ, lưu lượng, nội dung và hành vi kết nối.

## 3. Các nhóm thuộc tính

| Nhóm | Nội dung | Ví dụ |
|---|---|---|
| Basic connection features | Thông tin cơ bản của kết nối | `duration`, `protocol_type`, `service`, `flag` |
| Content features | Đặc trưng liên quan đến nội dung và hành vi đăng nhập/kết nối | `hot`, `num_failed_logins`, `logged_in`, `su_attempted` |
| Traffic features | Thống kê kết nối trong cửa sổ thời gian hoặc theo máy đích/nguồn | `count`, `srv_count`, `serror_rate`, `srv_rerror_rate` |
| Label fields | Nhãn gốc và nhãn được chuẩn hóa phục vụ phân tích | `attack_name`, `attack_category`, `label_binary` |

## 4. Các trường nhãn

- `attack_name`: tên tấn công gốc trong dữ liệu.
- `attack_category`: nhóm nhãn gồm `Normal`, `DoS`, `Probe`, `R2L`, `U2R`.
- `label_binary`: nhãn nhị phân, trong đó `0` biểu thị `Normal` và `1` biểu thị `Attack`.

Không xem các trường danh mục như `protocol_type`, `service`, `flag` là đại lượng số có thứ tự hoặc có khoảng cách để tính trung bình. Khi phân tích, cần chọn phương pháp phù hợp với kiểu biến.

## 5. Lưu ý khi sử dụng

- `num_outbound_cmds` là biến hằng bằng 0 trong cả hai tập Train và Test theo kết quả khảo sát của báo cáo.
- `duration` có tỷ lệ giá trị bằng 0 rất lớn; giá trị 0 không mặc nhiên được xem là dữ liệu thiếu.
- `su_attempted` có xuất hiện giá trị 2. Giá trị này được giữ nguyên thay vì tự ý ép về 0/1.
- Một số tổ hợp đặc trưng có thể trùng nhau nhưng đi kèm nhãn gốc khác nhau; không tự động gộp hoặc xóa các dòng chỉ dựa trên đặc trưng.

## 6. Tài liệu liên quan

Tham khảo `data_dictionary.csv` để tra cứu đầy đủ tên cột và mô tả tương ứng. Tham khảo `label_mapping.md` để biết quy tắc chuẩn hóa nhãn.
