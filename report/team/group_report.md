# Báo cáo nhóm · Day 25

- Mã nhóm: N05
- Level: K5-L2
- Phân công trong [TEAM.md](../../TEAM.md)

## Tổng quan

Nhóm N05 kiểm định 6 lô pre-label 3D từ model PointPillars. Phát hiện 5/6 lô có lỗi cả lô: lo1 (L-Z Car), lo2 (L-YAW Cyclist), lo3 (L-Z Car), lo4 (L-XY Car), lo5 (L-SIZE Truck). lo6 không có lỗi cả lô. Sử dụng 38/40 lượt mở box.

## Bảng 6 batch

| Batch | Chẩn đoán ban đầu | Phép sửa | Kết quả QC | Quyết định |
|---|---|---|---|---|
| lo1 | L-Z Car: đáy −1.48, lệch 0.26 m | dz = −0.26 | 10 box: 9 OK, 1 E6 nhẹ | Release |
| lo2 | L-YAW Cyclist: 42% ngược | dyaw = π | 10 box: 9 OK, 1 E3 nhẹ | Release |
| lo3 | L-Z Car: đáy −1.39, lệch 0.35 m | dz = −0.35 | 10 box: 9 OK, 1 E7 nhẹ | Release |
| lo4 | L-XY Car: lệch tâm 0.28 m | dx = 0.30 | 10 box: 9 OK, 1 E2 nhẹ | Release |
| lo5 | L-SIZE Truck: dài 17.2 m | scale_l = 0.85 | 10 box: 9 OK, 1 E3 nhẹ | Release |
| lo6 | L-NONE | — | 10 box: 10 OK | Release |

## Dẫn chứng

- Báo cáo script: [batch_report.json](../../ket-qua/batch_report.json)
- Báo cáo sau sửa: [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json)
- Nhật ký mở box: [audit_log.csv](../../ket-qua/audit_log.csv) (38 lượt)
- Nhật ký sửa: [fix_log.csv](../../ket-qua/fix_log.csv) (5 phép sửa)
- QC: [qc.csv](../../ket-qua/qc.csv) (60 box, ≥ 10 mỗi lô)
- Phiếu lỗi: [TK-1](../../ket-qua/tickets/TK-1.md), [TK-2](../../ket-qua/tickets/TK-2.md), [TK-3](../../ket-qua/tickets/TK-3.md), [TK-4](../../ket-qua/tickets/TK-4.md)

## Kết luận sau phản biện

Nhóm giữ nguyên quyết định Release cho cả 6 lô. Sau sửa, batch_report_sau_sua.json không còn cảnh báo L-* nào. QC 60 box chỉ thấy lỗi lẻ nhẹ. Điều nhóm bỏ sót: chưa kiểm Bus (mẫu quá nhỏ), chưa xem kỹ Pedestrian xa > 40 m.
