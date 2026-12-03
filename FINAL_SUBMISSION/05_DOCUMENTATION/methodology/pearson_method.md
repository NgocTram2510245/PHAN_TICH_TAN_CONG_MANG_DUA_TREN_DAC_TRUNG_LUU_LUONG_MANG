# Methodology – Pearson Correlation

## 1. Mục đích

Tương quan Pearson được sử dụng để đánh giá mức độ và chiều hướng liên hệ tuyến tính giữa hai biến định lượng trong dữ liệu NSL-KDD. Phân tích này hỗ trợ nhận diện các đặc trưng có thông tin tuyến tính gần trùng nhau.

## 2. Hệ số tương quan

Với hai biến định lượng \(X\) và \(Y\), hệ số tương quan Pearson được xác định bởi:

\[
r_{XY} = \frac{\operatorname{Cov}(X,Y)}{s_X s_Y}
\]

Trong đó \(s_X\), \(s_Y\) là độ lệch chuẩn mẫu. Hệ số nằm trong khoảng \([-1,1]\): dấu thể hiện chiều liên hệ, còn trị tuyệt đối thể hiện mức độ liên hệ tuyến tính.

## 3. Giả thuyết kiểm định

Đối với kiểm định tương quan:

- \(H_0: \rho = 0\): không có tương quan tuyến tính trong tổng thể.
- \(H_1: \rho \ne 0\): có tương quan tuyến tính trong tổng thể.

Sử dụng mức ý nghĩa \(\alpha = 0{,}05\). Khi thực hiện nhiều kiểm định, báo cáo áp dụng hiệu chỉnh Holm riêng cho họ gồm chín cặp được kiểm định lại.

## 4. Cách áp dụng trong nghiên cứu

1. Tính ma trận tương quan Pearson trên các đặc trưng định lượng.
2. Xem xét các cặp có tương quan tuyệt đối cao.
3. Trực quan hóa ma trận bằng heatmap và lưu danh sách các cặp tương quan cao.
4. Thực hiện kiểm định giả thuyết cho chín cặp được lựa chọn.
5. Áp dụng hiệu chỉnh Holm cho nhóm kiểm định này và diễn giải cùng bối cảnh dữ liệu.

## 5. Giả định và giới hạn

- Pearson đo **liên hệ tuyến tính**, không đo mọi dạng phụ thuộc.
- Kết quả nhạy với giá trị cực trị.
- Cần thận trọng với biến lệch mạnh, có nhiều giá trị 0/1 hoặc bị chặn.
- Việc lựa chọn các cặp sau khi xem ma trận tương quan có thể ảnh hưởng đến diễn giải p-value; cần nêu rõ đây là các cặp được chọn để khảo sát tiếp.

## 6. Đầu ra liên quan

Các đầu ra của phần phân tích gồm ma trận tương quan, heatmap, danh sách cặp tương quan cao và kết quả kiểm định giả thuyết. Xem các tệp kết quả trong thư mục `04_RESULTS/pearson/` (hoặc vị trí tương ứng trong cấu trúc repo hiện tại).
