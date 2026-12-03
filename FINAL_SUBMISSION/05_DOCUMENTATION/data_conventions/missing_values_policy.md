# Data Conventions – Missing Values Policy

## 1. Kết quả kiểm tra trong nghiên cứu

Theo báo cáo BTL, dữ liệu được khảo sát không phát hiện giá trị thiếu. Báo cáo cũng ghi nhận không có lỗi kiểu số hoặc giá trị âm cần xử lý bằng cách điền khuyết hay loại dòng.

## 2. Quy tắc xử lý

- Trước mỗi phân tích, kiểm tra giá trị thiếu theo từng cột.
- Kiểm tra riêng `NaN`, `+inf` và `-inf` đối với các cột số.
- Không điền trung bình, trung vị, mode hoặc giá trị giả định khi không có giá trị thiếu.
- Không loại dòng chỉ vì một giá trị hợp lệ bằng 0.
- Nếu một phiên bản dữ liệu mới xuất hiện giá trị thiếu, không tự động áp dụng một cách xử lý chung; cần xác định cột, nguyên nhân và ảnh hưởng đến phân tích trước khi quyết định.

## 3. Phân biệt giá trị 0 và dữ liệu thiếu

Giá trị 0 có thể là một quan sát hợp lệ trong NSL-KDD. Ví dụ, `duration = 0` xuất hiện với tần suất cao và được phân tích như một đặc điểm của dữ liệu, không được xem mặc định là missing value.

Tương tự, các giá trị bất thường nhưng có trong dữ liệu nguồn, chẳng hạn `su_attempted = 2`, được bảo toàn theo quy ước tiền xử lý thay vì chuyển thành giá trị thiếu.

## 4. Ghi nhận và tái lập

Mỗi lần chạy tiền xử lý nên ghi lại số lượng giá trị thiếu, NaN và vô hạn trước/sau xử lý. Nếu không có giá trị cần xử lý, ghi rõ rằng dữ liệu được giữ nguyên và không thực hiện imputation hoặc drop rows.
