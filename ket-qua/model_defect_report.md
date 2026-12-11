# Báo cáo lỗi model · Nhóm N05

## 1. Tóm tắt

5 trên 6 lô có lỗi cả lô do model PointPillars: lo1 và lo3 bị L-Z (đáy box Car cao hơn mặt đất), lo2 bị L-YAW (Cyclist quay ngược), lo4 bị L-XY (tâm box Car lệch sang trái), lo5 bị L-SIZE (Truck dài vượt Bảng 4.3). Nhóm đã sửa cả 5 lô bằng phép dịch, xoay, co giãn. lo6 không có lỗi cả lô, chỉ còn vài lỗi lẻ.

## 2. Lỗi theo class × khoảng cách × batch

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car | 2 E2 | 5 E2 | 3 E2 | batch_report.json, audit_log.csv |
| lo2 | Cyclist | 1 E1 | 3 E1 | 1 E1 | batch_report.json, audit_log.csv |
| lo3 | Car | 3 E2 | 6 E2 | 4 E2 | batch_report.json, audit_log.csv |
| lo4 | Car | 2 E7 | 4 E7 | 2 E7 | batch_report.json, audit_log.csv |
| lo5 | Truck | 1 E3 | 3 E3 | 2 E3 | batch_report.json, audit_log.csv |
| lo6 | — | 0 | 1 E6 | 2 E6 | audit_log.csv, qc.csv |

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo1 | model | Trung vị đáy Car −1.48 so với tham chiếu −1.74; lệch 0.26 m đồng đều trên mọi frame, không phụ thuộc khoảng cách |
| lo2 | model | 42% Cyclist quay ngược Car gần nhất; chỉ ảnh hưởng Cyclist, Car đúng hướng; model khó phân biệt đầu–đuôi xe đạp |
| lo3 | model | Trung vị đáy Car −1.39 lệch 0.35 m; nặng hơn lo1 nhưng cùng kiểu, model đặt box quá cao |
| lo4 | model | Trung vị lệch tâm Car 0.28 m sang trái so với tâm điểm LiDAR; chỉ Car, Truck ổn |
| lo5 | model | Trung vị dài Truck 17.2 m vượt max 16 m Bảng 4.3; model ước dài quá cho Truck |

## 4. So với Day 24

Ở Day 24, lỗi chủ yếu là lỗi lẻ của người gán: E5 (thiếu box vật bị che), E8 (đánh dấu occluded sai), và E7 (tâm lệch do căn bằng mắt). Lỗi model hôm nay khác: lỗi hàng loạt lặp trên cả class (L-Z, L-YAW, L-SIZE, L-XY), do model PointPillars sai hệ thống. Điểm giống: cả hai đều hay sai ở Cyclist (Day 24: thiếu box, Day 25: ngược hướng) và ở vật xa > 30 m (ít điểm LiDAR).

## 5. Chưa xem

- Bus: cả 6 lô có rất ít Bus (< 5 mỗi lô), không đủ mẫu kết luận.
- Pedestrian xa > 40 m: chỉ vài box, pp_score thấp, chưa kiểm vì ưu tiên class lớn.
- Lỗi E5 (thiếu box): không kiểm được vì không có nhãn chuẩn để so.
