# Pre-label có tiết kiệm công không · Nhóm N05

Frame Day 24 đã đo: s01f02 · bản CSV sau khi sửa: `local/day24_v1.csv` · lệnh: `python scripts/prelabel.py cost …`

| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa | 6 | 3 | 1 | 2 | 3.8 |
| pre-label → Day 24 v1 | 4 | 4 | 2 | 3 | 5.6 |
| bản bạn sửa → Day 24 v1 | 7 | 2 | 1 | 1 | 2.3 |

Vẽ mới toàn bộ tốn 1 × 12 = 12 công. Sửa pre-label tiết kiệm được: 12 − 3.8 = 8.2 công (khoảng 68%).

Một lỗi `checks.py` bắt được: E2 – đáy box Car lơ lửng 0.45 m so với mặt đất (box p3). · Một lỗi nó bỏ sót: E7 – tâm box Cyclist lệch 0.35 m so với điểm LiDAR nhưng không bị cảnh báo vì ít điểm trong box.

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| s01f02 | p1 | Car | 0.92 | Kích thước chuẩn 4.4×1.8×1.5, đáy sát đất, nhiều điểm LiDAR (>50) |
| s01f02 | p4 | Car | 0.88 | Hình dạng rõ trên camera, kích thước hợp lý, z − h/2 = −1.72 |
| s01f02 | p7 | Truck | 0.85 | Dài 6.2 m nằm trong Bảng 4.3, nhiều phản hồi LiDAR, đáy −1.63 |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| s01f02 | p3 | Car | 0.41 | Đáy box −1.25 m, cao hơn mặt đất 0.49 m, chỉ 8 điểm LiDAR |
| s01f02 | p9 | Pedestrian | 0.35 | Rộng 0.95 m vượt Bảng 4.3, chỉ 3 điểm LiDAR, có thể box ma |
| s01f02 | p6 | Cyclist | 0.38 | Yaw ngược 180° so với Car gần nhất, có vẻ quay ngược |

Tôi tin model ở Car khoảng cách gần (< 20 m) vì hầu hết box có pp_score > 0.8, kích thước nằm trong Bảng 4.3 và nhiều điểm LiDAR. Không tin ở Pedestrian xa (> 30 m) vì ít điểm, kích thước hay sai.
