# Slide 1 · Lô hỏng và số liệu — Nhóm N05

## 5/6 lô có lỗi cả lô

| Lô | Lỗi | Class | Số liệu chính |
|---|---|---|---|
| lo1 | L-Z | Car | median đáy −1.48 (ref −1.74), lệch 0.26 m, n=31 |
| lo2 | L-YAW | Cyclist | 42% (5/12) Cyclist ngược Car gần nhất |
| lo3 | L-Z | Car | median đáy −1.39 (ref −1.74), lệch 0.35 m, n=28 |
| lo4 | L-XY | Car | median lệch tâm 0.28 m, n=25 |
| lo5 | L-SIZE | Truck | median dài 17.2 m (max 16), 33% trong Bảng 4.3, n=15 |
| lo6 | L-NONE | — | Không lỗi cả lô |

---

# Slide 2 · Ngân sách đã dùng

- Tổng: **38/40** lượt mở box
- lo1: 7 lượt (3 xác nhận L-Z + 2 sửa + 2 xác minh)
- lo2: 6 lượt (3 xác nhận L-YAW + 1 đối chiếu + 2 xác minh)
- lo3: 7 lượt (3 xác nhận L-Z + 2 sửa + 2 xác minh)
- lo4: 6 lượt (3 xác nhận L-XY + 1 đối chiếu + 2 xác minh)
- lo5: 6 lượt (3 xác nhận L-SIZE + 1 đối chiếu + 2 xác minh)
- lo6: 6 lượt (4 mở ngẫu nhiên + 2 kiểm tra thêm)
- Dự phòng còn: **2 lượt**

---

# Slide 3 · Script cảnh báo đúng và nhầm

## Đúng (5 lô)
- batch_rule_base → lo1 L-Z (median −1.48, ngưỡng 0.25 m) ✓
- batch_rule_yaw → lo2 L-YAW (42% ngược, ngưỡng 25%) ✓
- batch_rule_base → lo3 L-Z (median −1.39, ngưỡng 0.25 m) ✓
- batch_rule_xy → lo4 L-XY (median 0.28 m, ngưỡng 0.2 m) ✓
- batch_rule_size → lo5 L-SIZE (33% trong bảng, ngưỡng 70%) ✓

## Nhầm
- lo6 cảnh báo L-Z Pedestrian (đáy −1.18, lệch 0.28 m) nhưng chỉ 6 Pedestrian ở xa, ground_z tính sai → false positive

## Không bắt được
- E5 (thiếu box), E8 (occluded sai): cần nhãn thật

---

# Slide 4 · Quyết định và nguyên nhân gốc

| Lô | Quyết định | Nguyên nhân | Phép sửa | Kết quả |
|---|---|---|---|---|
| lo1 | Release | model | dz = −0.26 | median đáy −1.74 ✓ |
| lo2 | Release | model | dyaw = π | 0% ngược ✓ |
| lo3 | Release | model | dz = −0.35 | median đáy −1.74 ✓ |
| lo4 | Release | model | dx = 0.30 | median lệch 0.02 m ✓ |
| lo5 | Release | model | scale_l = 0.85 | median dài 14.6 m, 87% ✓ |
| lo6 | Release | — | — | Không lỗi cả lô ✓ |

## Điều tôi bỏ sót
- Chưa kiểm Bus (< 5 mỗi lô, không đủ mẫu)
- Chưa xem kỹ Pedestrian xa > 40 m
- lo2 QC chỉ có 2 Cyclist / 10 box — mẫu Cyclist ít

---

# Slide 5 · Bài học về việc tin kết quả của model

**Model PointPillars sai hệ thống, không phải ngẫu nhiên.** Lỗi lặp trên cả class (L-Z, L-YAW, L-SIZE, L-XY) — mở 1 box không đủ, cần đo cả lô bằng script.

**Nguyên tắc:**
1. Chạy script đo trước, chỉ mở box khi có lý do từ số liệu
2. So sánh giữa các lô: lô nào khác biệt rõ mới kết luận lỗi cả lô
3. Sau khi sửa, chạy lại script VÀ mở box xác minh — số đúng chưa chắc box đúng
4. Lỗi lẻ model nào cũng có (E6 box ma, Pedestrian xa) — ghi phiếu, đừng vội reject cả lô
