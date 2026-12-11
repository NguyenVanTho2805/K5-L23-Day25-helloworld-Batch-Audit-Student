# TK-2 · Cyclist quay ngược hướng di chuyển (lo2)

- **Mã:** TK-2
- **Batch:** lo2
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-YAW
- **Hiện tượng:** 42% Cyclist (5/12) có yaw lệch > 135° so với Car gần nhất trong 8 m, tức quay ngược hướng di chuyển.
- **Bằng chứng:** batch_report.json pct_cyclist_reversed = 0.42 (n=12); audit_log.csv dòng lo2 s01f01/p3 lệch 165°, s01f01/p5 lệch 172°, s01f04/p2 lệch 148°; camera xác nhận xe đạp đi cùng chiều xe hơi nhưng box quay ngược.
- **Ví dụ:** frame s01f01, box_id p3 (Cyclist, yaw lệch 165° so với Car gần nhất)
- **Tác động:** 5 box Cyclist bị quay ngược, nếu Release sẽ có hướng di chuyển sai → ảnh hưởng dự đoán trajectory.
- **Đề nghị:** Đội model kiểm lại head direction estimation cho Cyclist; PointPillars khó phân biệt đầu–đuôi xe đạp do hình dạng đối xứng.
- **Đã làm:** Nhóm sửa dyaw = π cho Cyclist cả lô trong lo2_fixed.json; sau sửa 0% ngược. Còn lại: 1 Cyclist có yaw lệch nhẹ (25°) chưa sửa tay.
