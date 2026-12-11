# Báo cáo cá nhân · Nguyễn Văn Thọ · 2A202603299

- Vai trò: P1 — Phụ trách hướng dẫn: kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc

## Phần việc

- Lập kế hoạch kiểm định (audit_plan.md): xác định 4 giả thuyết, phân bổ 40 lượt mở box
- Xác định mã lỗi L-Z, L-YAW, L-SIZE, L-XY cho các lô
- Áp dụng luật quyết định Release/Hold/Rework theo README
- Xác nhận nguyên nhân gốc "model" cho 5 lô bị lỗi

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label tiết kiệm 68% công so với vẽ mới | 6/10 box ổn, 3 cần sửa, 1 xóa | Cần xem model sai ở class nào nhiều nhất |
| Lô của tôi ở vòng 1 (lo1, lo2) | lo1 L-Z Car, lo2 cần xem Cyclist | median_base_car lo1 = −1.48; lo2 nhiều cờ Cyclist | Mở box Cyclist lo2 xác nhận yaw |
| Lô của tôi ở vòng 2 (lo6) | lo6 không lỗi cả lô | Không chỉ số nào vượt ngưỡng | Mở ngẫu nhiên 2 box kiểm tra |
| Lô của tôi ở vòng 3 (lo5) | lo5 L-SIZE Truck đã sửa xong | Sau sửa scale=0.85: dài 14.6 m | Xác minh thêm 2 box Truck |
| Một cảnh báo của script mà tôi cho là nhầm | lo6 cảnh báo L-Z Pedestrian | Chỉ 6 Pedestrian, ground_z sai do xa | Cần thêm mẫu Pedestrian |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | lo1 s01f05/p1 Car | Ban đầu tưởng ổn vì score 0.75 | Mở camera thấy đáy vẫn lệch 0.2 m |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: lo4 lệch XY 0.28 m — tôi phân vân liệu sửa dx=0.30 có overcorrect không, nhưng sau sửa median offset chỉ 0.02 m nên giữ.

## Exit ticket

1. Lỗi cả lô khác lỗi một box: lỗi cả lô (L-*) lặp trên mọi box của một class trong lô, ví dụ L-Z ở lo3 với median_base_car = −1.39 (n=28, lệch 0.35 m so với tham chiếu −1.74). Lỗi một box chỉ ảnh hưởng 1 box cụ thể. Để xác minh L-Z, tính trung vị đáy box Car cả lô và so với REF_BASE; nếu lệch > 0.25 m trên n ≥ 5 box thì kết luận.

2. Sau sửa dz = −0.35 cho lo3, bằng chứng giữ: trung vị đáy Car từ −1.39 về −1.74 (khớp tham chiếu), và mở 2 box khác (s02f03/p1, s02f04/p2) thấy đáy sát đất trên camera. Nếu trung vị sau sửa vẫn lệch > 0.25 m hoặc box xác minh vẫn lơ lửng thì hoàn tác.

3. Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn Hold và ghi `qc_shortfall` trong diagnosis.json, ví dụ `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`. Giữ Hold đến lúc nộp.
