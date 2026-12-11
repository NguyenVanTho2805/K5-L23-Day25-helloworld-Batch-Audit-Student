# Quyết định cho 6 batch · Nhóm N05

Seed QC: `random.seed("N05")` · lệnh: `python scripts/qc_sample.py draw data --group N05 --fixed ket-qua --out ket-qua/qc.csv` · số box: 60

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---|---:|---|---|
| lo1 | Release | L-Z (đã sửa) | 0 | 0 | model | Trung vị đáy Car −1.48→−1.74 sau dz=−0.26; QC 10 box: 1 E6 nhẹ |
| lo2 | Release | L-YAW (đã sửa) | 0 | 0 | model | 42%→0% Cyclist ngược sau dyaw=π; QC 10 box: 1 E3 nhẹ |
| lo3 | Release | L-Z (đã sửa) | 0 | 0 | model | Trung vị đáy Car −1.39→−1.74 sau dz=−0.35; QC 10 box: 1 E7 nhẹ |
| lo4 | Release | L-XY (đã sửa) | 0 | 0 | model | Lệch tâm Car 0.28→0.02 m sau dx=0.30; QC 10 box: 1 E2 nhẹ |
| lo5 | Release | L-SIZE (đã sửa) | 0 | 0 | model | Dài Truck 17.2→14.6 m sau scale=0.85; QC 10 box: 1 E3 nhẹ |
| lo6 | Release | L-NONE | 0 | 0 | — | Không lỗi cả lô; QC 10 box: 0 lỗi |

Luật quyết định nhóm dùng: giữ luật trong README. Sau khi sửa, batch_report_sau_sua.json không còn cảnh báo L-* nào. QC 60 box chỉ thấy lỗi lẻ nhẹ (nhe), không có lỗi nặng (nang) hay đáng kể (chinh). Các lỗi lẻ ghi vào phiếu lỗi, không ảnh hưởng quyết định Release.
