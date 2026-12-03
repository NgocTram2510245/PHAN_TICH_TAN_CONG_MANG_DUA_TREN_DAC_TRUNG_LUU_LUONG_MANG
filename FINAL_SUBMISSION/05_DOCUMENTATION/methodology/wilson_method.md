# Methodology – Wilson Confidence Interval

## 1. Mục đích

Khoảng tin cậy Wilson được sử dụng để ước lượng tỷ lệ của một biến nhị phân, đồng thời thể hiện mức độ bất định của ước lượng. Trong BTL, phương pháp được áp dụng để mô tả tỷ lệ các nhóm nhãn và tỷ lệ bản ghi có `duration = 0` trong tập dữ liệu được phân tích.

## 2. Tham số và công thức

Gọi:
- \(n\): tổng số quan sát hợp lệ;
- \(x\): số quan sát có đặc điểm cần xét;
- \(\hat p = x/n\): tỷ lệ mẫu;
- \(z_{1-\alpha/2}\): phân vị chuẩn tương ứng với mức tin cậy.

Khoảng tin cậy Wilson hai phía cho tỷ lệ tổng thể \(p\) là:

\[
\frac{\hat p + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat p(1-\hat p)}{n}+\frac{z^2}{4n^2}}}{1+\frac{z^2}{n}}
\]

Với mức tin cậy 95%, sử dụng \(\alpha = 0{,}05\) và \(z = z_{0.975}\).

## 3. Cách áp dụng trong nghiên cứu

1. Xác định biến nhị phân hoặc sự kiện cần ước lượng.
2. Đếm số quan sát thuộc sự kiện cần xét (\(x\)) và tổng số quan sát hợp lệ (\(n\)).
3. Tính tỷ lệ mẫu \(\hat p=x/n\).
4. Tính cận dưới và cận trên Wilson ở mức tin cậy 95%.
5. Diễn giải khoảng tin cậy cùng cỡ mẫu và cách hình thành mẫu.

Trong BTL, khoảng Wilson được dùng cho tỷ lệ của năm nhóm nhãn và tỷ lệ `duration = 0`.

## 4. Lưu ý khi diễn giải

- Wilson phù hợp với tỷ lệ nhị thức và thường có tính chất tốt hơn xấp xỉ chuẩn đơn giản, đặc biệt khi tỷ lệ gần 0 hoặc 1.
- Khoảng tin cậy mô tả độ bất định của tỷ lệ trong mô hình lấy mẫu; không tự động khắc phục thiên lệch do cách xây dựng bộ dữ liệu.
- Tỷ lệ nhóm trong NSL-KDD phản ánh thành phần của tập dữ liệu được cung cấp, không phải ước lượng trực tiếp tần suất tấn công trên Internet.
- Các nhóm có cỡ mẫu rất nhỏ, chẳng hạn U2R, có thể cho khoảng tin cậy rộng và độ bất định lớn.

## 5. Đầu ra liên quan

Kết quả gồm số đếm, tỷ lệ mẫu và cận dưới/cận trên của khoảng tin cậy Wilson. Xem các bảng kết quả tương ứng trong `04_RESULTS/wilson/` (hoặc vị trí tương ứng trong cấu trúc repo hiện tại).
