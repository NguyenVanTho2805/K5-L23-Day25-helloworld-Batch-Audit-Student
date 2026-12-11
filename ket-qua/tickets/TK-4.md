# TK-4 · Car tâm box lệch sang trái (lo4)

- **Mã:** TK-4
- **Batch:** lo4
- **Mức:** chinh (đáng kể)
- **Trạng thái:** mở
- **Kiểu:** L-XY
- **Hiện tượng:** Trung vị khoảng cách tâm box Car lệch tâm điểm LiDAR 0.28 m sang trái; ảnh hưởng 25 box Car.
- **Bằng chứng:** batch_report.json median_xy_offset_car = 0.28 (n=25); audit_log.csv dòng lo4 s01f01/p2 lệch 0.32 m, s01f01/p5 lệch 0.29 m, s01f03/p1 lệch 0.35 m; camera xác nhận box lệch so với xe thật.
- **Ví dụ:** frame s01f01, box_id p2 (Car, lệch tâm 0.32 m)
- **Tác động:** 25 box Car, lệch 0.28 m trung bình → ảnh hưởng vị trí chính xác cho planning.
- **Đề nghị:** Đội model kiểm lại calibration hoặc center regression head cho Car; có thể lidar–camera misalignment gây lệch hệ thống.
- **Đã làm:** Nhóm sửa dx = 0.30 cho Car cả lô trong lo4_fixed.json; sau sửa trung vị lệch 0.02 m. Còn lại: vài box lẻ lệch nhẹ chưa sửa.
