# Methodology – Two-Sample Tests (Welch)

## 1. Mục đích

Kiểm định hai mẫu độc lập được sử dụng để đánh giá sự khác biệt về trung bình của một biến định lượng giữa hai nhóm. Trong BTL, hai nhóm được so sánh là `Normal` và `Attack`.

Phương pháp chính là Welch two-sample t-test, phù hợp khi không thể giả định phương sai của hai nhóm bằng nhau.

## 2. Giả thuyết

Với trung bình tổng thể của hai nhóm là \(\mu_1\) và \(\mu_2\):

- \(H_0: \mu_1 = \mu_2\).
- \(H_1: \mu_1 \ne \mu_2\).

Kiểm định được thực hiện hai phía. Mức ý nghĩa sử dụng là \(\alpha = 0{,}05\).

## 3. Thống kê kiểm định Welch

Gọi \(\bar X_1,\bar X_2\) là trung bình mẫu; \(s_1^2,s_2^2\) là phương sai mẫu; \(n_1,n_2\) là cỡ mẫu của hai nhóm. Thống kê kiểm định:

\[
t = \frac{\bar X_1-\bar X_2}{\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}}}
\]

Bậc tự do được xấp xỉ theo công thức Welch–Satterthwaite:

\[
\nu =
\frac{\left(\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}\right)^2}
{\frac{(s_1^2/n_1)^2}{n_1-1}+\frac{(s_2^2/n_2)^2}{n_2-1}}
\]

Từ \(t\) và bậc tự do xấp xỉ, xác định p-value hai phía và khoảng tin cậy cho chênh lệch trung bình.

## 4. Quy trình áp dụng trong nghiên cứu

1. Chọn biến định lượng và chia dữ liệu thành hai nhóm `Normal` và `Attack`.
2. Kiểm tra số quan sát hợp lệ, giá trị thiếu, NaN và vô hạn.
3. Tính thống kê mô tả cho từng nhóm.
4. Khảo sát phân phối bằng histogram/ECDF, boxplot và Q–Q plot; đánh giá phương sai bằng Brown–Forsythe (Levene với tâm là trung vị).
5. Thực hiện Welch two-sample t-test hai phía trên các quan sát hợp lệ.
6. Tính khoảng tin cậy cho chênh lệch trung bình và kích thước hiệu ứng Hedges' \(g\).
7. Áp dụng hiệu chỉnh Holm cho họ gồm ba kiểm định chính.
8. Thực hiện phân tích độ nhạy bằng Mann–Whitney U và Yuen–Welch; các phương pháp này bổ sung góc nhìn và không kiểm định chính xác cùng tham số với trung bình gốc.

Trong BTL, ba biến được kiểm định gồm `srv_serror_rate`, `count` và `srv_rerror_rate`.

## 5. Giả định và giới hạn

- Hai nhóm quan sát cần độc lập; NSL-KDD không cung cấp định danh phiên hoặc máy nguồn đủ để kiểm chứng đầy đủ giả định này.
- Welch không yêu cầu phương sai hai nhóm bằng nhau, nhưng vẫn cần xem xét phân phối và ảnh hưởng của ngoại lệ.
- Cỡ mẫu lớn giúp trung bình mẫu ổn định hơn nhưng không làm dữ liệu gốc trở thành phân phối chuẩn.
- Một số biến có phân phối dồn tại 0 hoặc 1, lệch phải hoặc bị chặn; vì vậy cần xem xét đồ thị và phân tích độ nhạy thay vì chỉ dựa vào p-value.
- Kết quả của phép biến đổi, nếu có, chỉ được diễn giải trên thang đo đã biến đổi.

## 6. Diễn giải kết quả

Cần xem xét đồng thời p-value, khoảng tin cậy của chênh lệch trung bình và kích thước hiệu ứng. Bác bỏ \(H_0\) khi p-value sau hiệu chỉnh nhỏ hơn mức ý nghĩa tương ứng. Kết quả thống kê không chứng minh quan hệ nhân quả.

## 7. Đầu ra liên quan

Các đầu ra gồm thống kê mô tả, kiểm tra giả định, kết quả Welch, khoảng tin cậy, Hedges' \(g\), hiệu chỉnh Holm và phân tích độ nhạy. Xem thư mục `04_RESULTS/two_sample_tests/` (hoặc vị trí tương ứng trong cấu trúc repo hiện tại).
