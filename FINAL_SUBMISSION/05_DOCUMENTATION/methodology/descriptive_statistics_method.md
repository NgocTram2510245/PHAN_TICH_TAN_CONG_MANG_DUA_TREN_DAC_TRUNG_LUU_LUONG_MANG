# Methodology – Descriptive Statistics

## 1. Mục đích

Thống kê mô tả được sử dụng để tóm tắt đặc điểm chính của bộ dữ liệu NSL-KDD trước khi thực hiện các phân tích suy luận và mô hình hóa. Phần này giúp nhận diện quy mô dữ liệu, phân bố nhãn, xu hướng trung tâm, mức độ phân tán, giá trị phổ biến và những đặc điểm bất thường cần lưu ý.

## 2. Các chỉ tiêu thống kê

Đối với biến định lượng, các chỉ tiêu được sử dụng gồm:

- **Số quan sát (n):** số lượng giá trị hợp lệ.
- **Trung bình (Mean):** giá trị trung bình cộng.
- **Trung vị (Median):** phân vị 50%, ít nhạy với ngoại lệ hơn trung bình.
- **Độ lệch chuẩn (Standard deviation):** mức độ phân tán quanh trung bình.
- **Giá trị nhỏ nhất và lớn nhất (Min, Max):** miền giá trị quan sát.
- **Tứ phân vị (Q1, Q3) và khoảng tứ phân vị (IQR):** mô tả độ phân tán của 50% quan sát ở giữa, với \(IQR=Q3-Q1\).
- **Mode và tần suất:** giá trị xuất hiện nhiều nhất và số lần xuất hiện.

Đối với biến phân loại, sử dụng bảng tần số và tỷ lệ phần trăm theo từng nhóm, chẳng hạn `protocol_type`, `service`, `flag` và `attack_category`.

## 3. Trực quan hóa

Các biểu đồ được sử dụng tùy theo kiểu dữ liệu và mục tiêu khảo sát:

- Histogram và ECDF: xem hình dạng phân phối của biến định lượng.
- Boxplot: so sánh trung vị, IQR và các giá trị nằm xa phần lớn quan sát.
- Bar chart: thể hiện tần số hoặc tỷ lệ của biến phân loại.
- Heatmap hoặc bảng tổng hợp: hỗ trợ quan sát phân bố và mối liên hệ ở mức mô tả.

Biểu đồ cần ghi rõ tên biến, đơn vị nếu có, nhóm dữ liệu và cách biến đổi thang đo.

## 4. Quy trình áp dụng trong nghiên cứu

1. Đọc dữ liệu Train và Test theo đúng cấu trúc nguồn.
2. Kiểm tra số dòng, số cột, kiểu dữ liệu, giá trị thiếu và giá trị không hữu hạn.
3. Tóm tắt phân bố của `attack_name`, `attack_category` và `label_binary`.
4. Tính các thống kê mô tả cho biến định lượng và bảng tần số cho biến phân loại.
5. So sánh mô tả giữa `Normal` và `Attack` khi phù hợp với câu hỏi nghiên cứu.
6. Trực quan hóa các biến quan trọng và ghi nhận đặc điểm lệch, tập trung tại 0/1 hoặc giá trị cực trị.
7. Diễn giải kết quả trong phạm vi mẫu NSL-KDD, không suy rộng trực tiếp thành tỷ lệ lưu lượng hoặc tấn công ngoài thực tế.

## 5. Lưu ý khi diễn giải

- Trung bình có thể bị ảnh hưởng mạnh bởi phân phối lệch và giá trị cực trị; nên đọc cùng trung vị và IQR.
- Nhiều biến trong NSL-KDD có thể tập trung tại 0 hoặc 1, lệch phải hoặc bị chặn trên.
- `duration` có tỷ lệ giá trị bằng 0 cao; không xem các giá trị này là thiếu nếu không có căn cứ.
- `num_outbound_cmds` là biến hằng bằng 0 trong cả Train và Test theo kết quả khảo sát của báo cáo.
- Mất cân bằng giữa các nhóm nhãn có thể khiến thống kê tổng thể che khuất đặc điểm của nhóm hiếm như U2R.
- Các thống kê mô tả phản ánh tập dữ liệu được cung cấp; chúng không tự động đại diện cho phân bố lưu lượng mạng ngoài thực tế.

## 6. Đầu ra liên quan

Các đầu ra gồm bảng thống kê mô tả, bảng phân bố nhãn, bảng tần số biến phân loại và các biểu đồ phân phối/so sánh. Xem các kết quả tương ứng trong `04_RESULTS/descriptive_statistics/` (hoặc vị trí tương ứng trong cấu trúc repo hiện tại).
