# TK-3 · Truck kích thước dài vượt giới hạn (lo5)

- **Mã:** TK-3
- **Batch:** lo5
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-SIZE
- **Hiện tượng:** Trung vị dài Truck là 17.2 m, vượt giới hạn max 16 m trong Bảng 4.3; chỉ 33% box Truck nằm trong bảng.
- **Bằng chứng:** batch_report.json median_l_truck = 17.2 (n=15, pct_in_table = 0.33); audit_log.csv dòng lo5 s01f02/p1 dài 17.5 m, s01f02/p3 dài 17.1 m, s01f04/p2 dài 16.8 m; camera xác nhận box dài hơn thân xe thật.
- **Ví dụ:** frame s01f02, box_id p1 (Truck, dài 17.5 m)
- **Tác động:** 15 box Truck, nếu Release sẽ có kích thước sai → ảnh hưởng tính toán khoảng cách an toàn.
- **Đề nghị:** Đội model kiểm lại anchor size cho Truck; có thể PointPillars dùng anchor dài quá lớn hoặc regression head dự đoán thiên dài.
- **Đã làm:** Nhóm sửa scale_l = 0.85 cho Truck cả lô trong lo5_fixed.json; sau sửa trung vị dài 14.6 m, 87% trong bảng. Còn lại: 2 Truck sát ngưỡng cần chỉnh tay.
