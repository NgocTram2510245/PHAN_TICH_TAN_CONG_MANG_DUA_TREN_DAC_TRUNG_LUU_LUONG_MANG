# Data Conventions – Preprocessing Rules

## 1. Phạm vi

Tài liệu này ghi lại các quy ước tiền xử lý được sử dụng trong BTL với bộ dữ liệu NSL-KDD, gồm `KDDTrain+` và `KDDTest+`.

## 2. Nguyên tắc chung

- Giữ riêng tập Train và Test theo cấu trúc NSL-KDD; không gộp hai tập để tạo một tập dữ liệu phân tích duy nhất.
- Kiểm tra tên cột, kiểu dữ liệu, miền giá trị, giá trị thiếu, NaN và giá trị vô hạn trước khi phân tích.
- Giữ nguyên các trường danh mục theo schema; không chuyển mã danh mục thành số rồi diễn giải như đại lượng liên tục.
- Không tự động loại ngoại lệ chỉ vì giá trị lớn hoặc nằm ngoài ngưỡng IQR.
- Không tự ý sửa giá trị bất thường nếu không có căn cứ từ nguồn dữ liệu hoặc quy tắc đã xác định.

## 3. Các trường hợp được ghi nhận

- `num_outbound_cmds` bằng 0 ở cả Train và Test; đây là biến hằng.
- `duration` có tỷ lệ quan sát bằng 0 cao. Giá trị 0 được xem là giá trị dữ liệu, không mặc định là thiếu.
- `su_attempted` có giá trị 2 ở một số dòng; giữ nguyên giá trị này thay vì ép thành biến nhị phân.
- Có các tổ hợp 41 đặc trưng trùng nhau nhưng nhãn gốc khác nhau; không xóa các dòng chỉ dựa trên sự trùng lặp đặc trưng.

## 4. Ngoại lệ và biến đổi

Ngưỡng IQR có thể được dùng để thăm dò ngoại lệ, nhưng không phải quy tắc tự động xóa dòng. Với `duration`, Q1 và Q3 đều bằng 0 nên quy tắc IQR đánh dấu mọi giá trị dương và không hữu ích để xác định lỗi. Các giá trị lớn của `src_bytes` cũng không đủ căn cứ để tự động loại bỏ.

Trong một số phân tích, báo cáo sử dụng phép biến đổi `ln(1 + x)` cho `src_bytes` và `duration`. Việc biến đổi chỉ áp dụng trong phân tích tương ứng, không đồng nghĩa thay đổi dữ liệu gốc.

## 5. Tái lập

Mọi thay đổi dữ liệu cần được thực hiện bằng mã tiền xử lý có thể chạy lại; ghi rõ đầu vào, đầu ra và quy tắc áp dụng. Không chỉnh sửa thủ công các tệp dữ liệu đã xử lý mà không cập nhật mã và tài liệu liên quan.
