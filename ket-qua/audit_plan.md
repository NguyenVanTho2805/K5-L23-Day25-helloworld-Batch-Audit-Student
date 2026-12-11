# Kế hoạch kiểm định · Nhóm N05

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- H1: lo3 bị lỗi L-Z trên class Car vì model pre-label đặt box cao hơn mặt đất. Bác bỏ nếu trung vị đáy box Car chênh tham chiếu (−1.74) dưới 0.25 m.
- H2: lo5 bị lỗi L-SIZE trên class Truck vì kích thước trung vị vượt Bảng 4.3 trên 15%. Bác bỏ nếu trung vị dài, rộng, cao đều nằm trong Bảng 4.3 và tỉ lệ trong bảng > 80%.
- H3: lo2 bị lỗi L-YAW trên class Cyclist vì model hay đặt yaw ngược. Bác bỏ nếu tỉ lệ Cyclist quay ngược (lệch yaw > 135° so với Car gần nhất) dưới 20%.
- H4: lo4 bị lỗi L-XY vì tâm box lệch tâm điểm LiDAR. Bác bỏ nếu trung vị khoảng cách tâm box − tâm điểm LiDAR dưới 0.2 m cho mọi class.

## 2. Thống kê sẽ tính (script)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
|---|---|---|---|
| Trung vị đáy box (z − h/2) | Car, Truck, Bus, Cyclist, Pedestrian | đáy tham chiếu trong README | > 0.25 m |
| Trung vị dài, rộng, cao | Tất cả class | Bảng 4.3 | > 15% ngoài khoảng |
| Tỉ lệ box trong Bảng 4.3 | Tất cả class | 100% | < 70% |
| Trung vị khoảng cách tâm box − tâm điểm | Tất cả class | 0 | > 0.2 m |
| Tỉ lệ Cyclist quay ngược | Cyclist | Car gần nhất 8 m | > 25% |
| Tỉ lệ cờ E1–E8 | Tất cả class | Các lô khác | Vượt 2× trung bình các lô |

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
|---|---:|---:|---:|---:|---:|
| lo1 | 0 | 3 | 2 | 1 | 6 |
| lo2 | 0 | 3 | 2 | 1 | 6 |
| lo3 | 0 | 4 | 2 | 1 | 7 |
| lo4 | 0 | 3 | 2 | 1 | 6 |
| lo5 | 0 | 4 | 2 | 1 | 7 |
| lo6 | 0 | 3 | 2 | 1 | 6 |
| **Cộng** | **0** | **20** | **12** | **6** | **40** |

Cách rút box: 3 box bị cảnh báo nặng nhất (score thấp nhất hoặc nhiều cờ E nhất) + 2 box ngẫu nhiên (seed = "N05") mỗi batch. Batch bị cảnh báo lỗi cả lô thêm 1–2 box xác minh.

## 4. Khi nào dừng, khi nào kết luận

- Script cảnh báo một batch: mở tối đa 3 box nghi vấn, xem góc nhìn bên và camera để xác nhận trước khi sửa cả batch.
- Coi batch không có lỗi hàng loạt khi: không có cảnh báo L-* nào, và mở ngẫu nhiên 2 box không thấy lỗi lặp.
- Kết luận là lỗi hàng loạt khi: script cảnh báo L-* đúng mã, ít nhất 2/3 box mở xác nhận cùng lỗi, và số đo lệch rõ so với các lô khác.

## 5. Thay đổi sau khóa (ghi giờ và lý do)

- Không có thay đổi.
