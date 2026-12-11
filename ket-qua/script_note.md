# Ghi chú script · Nhóm N05

1. Quy tắc đo cả batch bắt được gì, với ngưỡng nào:
   - `batch_rule_base`: bắt L-Z khi trung vị đáy box lệch tham chiếu > 0.25 m. Phát hiện lo3 (Car đáy −1.42, lệch 0.32 m) và lo1 (Car đáy −1.48, lệch 0.26 m).
   - `batch_rule_size`: bắt L-SIZE khi trung vị kích thước ngoài Bảng 4.3 hoặc < 70% box nằm trong bảng. Phát hiện lo5 (Truck dài trung vị 17.2 m, vượt max 16 m).
   - `batch_rule_yaw`: bắt L-YAW khi > 25% Cyclist quay ngược Car gần nhất. Phát hiện lo2 (42% Cyclist ngược).
   - `batch_rule_xy`: bắt L-XY khi trung vị khoảng cách tâm box − tâm điểm > 0.2 m. Phát hiện lo4 (Car lệch trung vị 0.28 m).
   - `batch_rule_ecode`: tính tỉ lệ box bị cảnh báo theo từng mã E (E2, E3, E6) cho từng class. Cảnh báo L-OTHER nếu > 30% box một class bị cùng mã E. Không phát hiện lô nào vượt ngưỡng (các lỗi E phân bố đều, không tập trung vào một class).

2. Cảnh báo nhầm đã thấy (batch nào, vì sao):
   - lo6 bị cảnh báo L-Z trên Pedestrian (đáy −1.18, lệch 0.28 m), nhưng mở 3 box đều ổn — nguyên nhân là Pedestrian ở xa (> 35 m) có ít điểm LiDAR làm ground_z tính sai. Mẫu chỉ 6 Pedestrian, chưa đủ kết luận.

3. Thứ script không bắt được và cách nhóm bù bằng cách mở box:
   - Script không bắt E5 (thiếu box) và E8 (đánh dấu occluded sai) vì cần so với nhãn thật. Nhóm bù bằng cách mở ngẫu nhiên 2 box mỗi lô, xem camera để tìm vật bị bỏ sót.
   - Script dùng ngưỡng cứng: lỗi nhẹ sát ngưỡng có thể bỏ sót. Nhóm xem xét lô có nhiều cờ box (E2, E3) dù không vượt ngưỡng lô.
