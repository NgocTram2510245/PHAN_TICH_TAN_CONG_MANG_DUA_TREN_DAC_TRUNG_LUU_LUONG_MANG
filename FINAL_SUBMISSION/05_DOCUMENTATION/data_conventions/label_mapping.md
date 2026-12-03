# Data Conventions – Label Mapping

## 1. Mục đích

Tài liệu này mô tả quy tắc chuẩn hóa nhãn tấn công từ tên nhãn gốc trong NSL-KDD sang hai trường phục vụ phân tích: `attack_category` và `label_binary`.

## 2. Các trường nhãn

| Trường | Ý nghĩa |
|---|---|
| `attack_name` | Tên nhãn/tấn công gốc được giữ lại từ dữ liệu |
| `attack_category` | Nhóm tấn công gồm `Normal`, `DoS`, `Probe`, `R2L`, `U2R` |
| `label_binary` | Nhãn nhị phân: `0` = Normal, `1` = Attack |

## 3. Quy tắc ánh xạ

- Nếu `attack_name` là `normal`, gán `attack_category = Normal` và `label_binary = 0`.
- Nếu là nhãn tấn công, gán vào một trong bốn nhóm `DoS`, `Probe`, `R2L`, `U2R` và `label_binary = 1`.
- Thứ tự nhóm được dùng trong báo cáo: `Normal`, `DoS`, `Probe`, `R2L`, `U2R`.

Việc ánh xạ tên tấn công chi tiết sang nhóm phải dựa trên một bảng ánh xạ thống nhất được lưu trong `attack_mapping.csv`. Không tự tạo ánh xạ khác nhau giữa các script hoặc giữa Train và Test.

## 4. Các trường hợp cần chú ý

Báo cáo ghi nhận `worm` được xếp vào `DoS` và `httptunnel` được xếp vào `R2L` theo một nguồn phân loại duy nhất. Vì lựa chọn này ảnh hưởng đến tần số nhóm, cần giữ thống nhất với `attack_mapping.csv` và nêu rõ khi diễn giải.

## 5. Kiểm tra sau ánh xạ

- Kiểm tra mọi nhãn gốc có ánh xạ hợp lệ.
- Kiểm tra `label_binary = 0` chỉ tương ứng với `Normal`.
- Kiểm tra các nhóm `DoS`, `Probe`, `R2L`, `U2R` đều tương ứng với `label_binary = 1`.
- Kiểm tra không có nhãn rỗng hoặc nhóm ngoài danh sách quy định.
- Áp dụng cùng quy tắc cho Train và Test, không suy diễn ánh xạ riêng dựa trên phân bố của từng tập.
