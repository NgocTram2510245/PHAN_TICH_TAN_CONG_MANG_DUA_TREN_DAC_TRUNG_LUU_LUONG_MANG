# Methodology – Welch ANOVA

## 1. Mục đích

Welch ANOVA được sử dụng để so sánh trung bình của một biến định lượng giữa nhiều nhóm độc lập khi giả định phương sai bằng nhau không phù hợp. Trong nghiên cứu, các nhóm được xác định theo `attack_category`: `Normal`, `DoS`, `Probe`, `R2L`, `U2R`.

## 2. Giả thuyết

Với \(k\) nhóm:

- \(H_0: \mu_1 = \mu_2 = \cdots = \mu_k\).
- \(H_1\): có ít nhất một trung bình nhóm khác biệt.

Mức ý nghĩa sử dụng trong báo cáo là \(\alpha = 0{,}05\).

## 3. Phương pháp được sử dụng

Welch ANOVA được chọn thay cho ANOVA cổ điển khi giả định đồng nhất phương sai không phù hợp. Phương pháp không yêu cầu phương sai của các nhóm bằng nhau, nhưng vẫn cần xem xét tính độc lập của quan sát và đặc điểm phân phối.

Sau kiểm định tổng thể, Games–Howell được sử dụng làm hậu kiểm để khảo sát các cặp nhóm. Phương pháp hậu kiểm này phù hợp với tình huống phương sai và cỡ mẫu giữa các nhóm không nhất thiết bằng nhau.

## 4. Quy trình phân tích

1. Chọn biến định lượng cần so sánh và chia quan sát theo `attack_category`.
2. Kiểm tra dữ liệu hợp lệ và tính thống kê mô tả theo nhóm.
3. Khảo sát phân phối, ngoại lệ và phương sai; Brown–Forsythe (Levene với tâm là trung vị) được dùng để đánh giá khác biệt phương sai.
4. Thực hiện Welch ANOVA.
5. Nếu cần phân tích sâu hơn, thực hiện hậu kiểm Games–Howell.
6. Diễn giải p-value cùng kích thước hiệu ứng và khoảng tin cậy khi có.

Báo cáo áp dụng Welch ANOVA cho các biến `count`, `serror_rate`, `ln(1 + src_bytes)` và `ln(1 + duration)`.

## 5. Kích thước hiệu ứng và giới hạn

Báo cáo trình bày \(\eta^2\) theo hướng mô tả. Khi phương sai giữa các nhóm khác nhau, cần thận trọng khi diễn giải các chỉ số hiệu ứng dựa trên tổng bình phương như một thước đo tuyệt đối.

Welch ANOVA không khắc phục được phụ thuộc tiềm ẩn giữa các bản ghi. NSL-KDD không cung cấp định danh phiên hoặc máy nguồn đủ để kiểm chứng hoàn toàn giả định độc lập. Các phép biến đổi log giúp giảm ảnh hưởng của độ lệch nhưng không làm dữ liệu gốc trở thành phân phối chuẩn.

## 6. Đầu ra liên quan

Các đầu ra gồm kết quả Welch ANOVA, kiểm tra giả định, thống kê mô tả, phân tích độ nhạy và kết quả Games–Howell. Xem thư mục `04_RESULTS/anova/` (hoặc vị trí tương ứng trong cấu trúc repo hiện tại).
