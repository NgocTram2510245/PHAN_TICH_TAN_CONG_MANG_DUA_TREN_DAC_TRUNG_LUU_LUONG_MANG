# Methodology – Chi-square Test of Independence

## 1. Mục đích

Kiểm định Chi-square độc lập được sử dụng để đánh giá mối liên hệ giữa hai biến phân loại. Trong nghiên cứu, hai biến được xem xét là `protocol_type` (TCP, UDP, ICMP) và `attack_category` (Normal, DoS, Probe, R2L, U2R).

## 2. Giả thuyết

- \(H_0\): `protocol_type` và `attack_category` độc lập trong tổng thể.
- \(H_1\): hai biến phụ thuộc nhau, tức tồn tại ít nhất một tổ hợp có xác suất chung khác với tích các xác suất biên.

Mức ý nghĩa sử dụng là \(\alpha = 0{,}05\).

## 3. Bảng chéo và tần số kỳ vọng

Từ dữ liệu, lập bảng chéo gồm tần số quan sát \(O_{ij}\). Tần số kỳ vọng dưới giả thuyết độc lập được tính bởi:

\[
E_{ij} = \frac{(\text{tổng hàng }i)(\text{tổng cột }j)}{n}
\]

Thống kê kiểm định:

\[
\chi^2 = \sum_i \sum_j \frac{(O_{ij}-E_{ij})^2}{E_{ij}}
\]

Bậc tự do của bảng \(r \times c\) là \((r-1)(c-1)\).

## 4. Quy trình áp dụng

1. Chọn hai biến phân loại `protocol_type` và `attack_category`.
2. Lập bảng tần số quan sát.
3. Tính tần số kỳ vọng theo giả thuyết độc lập.
4. Tính thống kê Chi-square, bậc tự do và p-value.
5. Kiểm tra tần số kỳ vọng để đánh giá mức độ phù hợp của xấp xỉ Chi-square.
6. Tính Cramér’s V để mô tả độ mạnh của mối liên hệ.
7. Xem xét phần dư để xác định các ô đóng góp đáng kể vào thống kê kiểm định.

## 5. Cramér’s V

Với bảng có \(r\) hàng, \(c\) cột và tổng số quan sát \(n\):

\[
V = \sqrt{\frac{\chi^2}{n\min(r-1,c-1)}}
\]

Cramér’s V có giá trị từ 0 đến 1; giá trị càng lớn biểu thị mức liên hệ càng mạnh. Đây là thước đo độ mạnh liên hệ, không xác định quan hệ nhân quả.

## 6. Lưu ý và giới hạn

- Hai biến phải là biến phân loại; không áp dụng trực tiếp Pearson correlation cho hai biến danh nghĩa này.
- Cần kiểm tra tần số kỳ vọng của các ô. Báo cáo ghi nhận một ô có tần số kỳ vọng 3,42 (ICMP, U2R), vì vậy cần nêu giới hạn này khi diễn giải.
- Kết quả chỉ phản ánh mối liên hệ giữa `protocol_type` và `attack_category` trong mẫu NSL-KDD được phân tích; không tự động suy rộng thành quan hệ nhân quả hoặc tỷ lệ trong lưu lượng Internet thực tế.

## 7. Đầu ra liên quan

Các đầu ra gồm bảng quan sát, bảng kỳ vọng, phần dư, thống kê Chi-square và Cramér’s V. Xem thư mục `04_RESULTS/chi_square/` (hoặc vị trí tương ứng trong cấu trúc repo hiện tại).
