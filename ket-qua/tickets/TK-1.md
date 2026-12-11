# TK-1 · Car đáy box lơ lửng trên mặt đất (lo3)

- **Mã:** TK-1
- **Batch:** lo3
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-Z
- **Hiện tượng:** Trung vị đáy box Car là −1.39 m, cao hơn tham chiếu −1.74 m tới 0.35 m; ảnh hưởng 28 box Car.
- **Bằng chứng:** batch_report.json median_base_car = −1.39 (n=28, ref=−1.74); audit_log.csv dòng lo3 s01f02/p1 đáy −1.35, s01f02/p4 đáy −1.38, s01f05/p2 đáy −1.40; camera xác nhận box nằm trên nóc xe.
- **Ví dụ:** frame s01f02, box_id p1 (Car, đáy −1.35 m)
- **Tác động:** 28 box Car, nếu Release sẽ có toàn bộ Car nổi trên mặt đất → annotation không dùng được.
- **Đề nghị:** Đội model kiểm lại anchor z của PointPillars cho class Car, có thể cần chỉnh z_offset trong cấu hình.
- **Đã làm:** Nhóm sửa dz = −0.35 cho cả lô trong lo3_fixed.json; sau sửa trung vị đáy −1.74. Còn lại: vài box lẻ cần chỉnh tay.
