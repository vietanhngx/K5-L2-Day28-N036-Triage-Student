# Tái lập số liệu — Nhóm N036

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --v1
python -m evalkit --metrics all
python -m evalkit --metrics all --v1 --iou 0.5
python -m evalkit --metrics all --iou 0.5
python -m evalkit --metrics all --v1 --consecutive-idsw
python -m evalkit --metrics all --consecutive-idsw
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,4% | 0 | 5683/6816 | Không có chênh lệch |
| Recall | v2 | 79,8% | 79,8% | 0 | 5438/6816 | Không có chênh lệch |
| Precision | v1 | 96,8% | 96,8% | 0 | 5683/5869 | Không có chênh lệch |
| Precision | v2 | 95,9% | 95,9% | 0 | 5438/5673 | Không có chênh lệch |
| IDSW | v1 | 49 | 49 | 0 | số đếm: lần đổi ID dự đoán giữa hai lần khớp của cùng track nhãn | Không có chênh lệch |
| IDSW | v2 | 94 | 94 | 0 | số đếm: lần đổi ID dự đoán giữa hai lần khớp của cùng track nhãn | Không có chênh lệch |
| Frag | v1 | 207 | 207 | 0 | số đếm: số đoạn khớp liên tiếp trừ 1, cộng qua các track có khớp | Không có chênh lệch |
| Frag | v2 | 225 | 225 | 0 | số đếm: số đoạn khớp liên tiếp trừ 1, cộng qua các track có khớp | Không có chênh lệch |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,1% | 98,7% | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,5% | 100,0% | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,2% | 86,4% | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,1% | 98,7% | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,8% | 98,8% | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,2% | 98,0% | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,3% | 98,9% | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,4% | 85,1% | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,3% | 97,5% | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,2% | 98,1% | 16 | 43 |

## Giao thức đã kiểm

- Ngưỡng IoU: BEV IoU ≥ 0,3.
- Cách khớp: tham lam trong từng frame, cặp có IoU cao nhất được nhận trước.
- Có xét class không: không.
- Cách gộp sequence: cộng tử số và mẫu số của 5 sequence rồi mới chia.
- Nếu có số không khớp công bố: không có. Tám số gộp đều khớp khi làm tròn như đội mô hình.

### Đổi từng yếu tố

| Cách đo | Recall v1 | Recall v2 | IDSW v1 | IDSW v2 |
| --- | --- | --- | --- | --- |
| Giao thức công bố | 83,4% (5683/6816) | 79,8% (5438/6816) | 49 | 94 |
| IoU ≥ 0,5 | 82,1% (5598/6816) | 78,6% (5359/6816) | 48 | 92 |
| Chỉ đếm đổi ID ở frame liền kề | 83,4% (5683/6816) | 79,8% (5438/6816) | 27 | 51 |

- Recall giảm 3,6 điểm ở IoU 0,3 và 3,5 điểm ở IoU 0,5. Kết luận “v2 kém hơn v1” đúng ở cả hai ngưỡng.
- IDSW phụ thuộc nhiều vào cách đếm, nhưng v2 vẫn gần gấp đôi v1 ở cả hai cách.
- So cùng từng hộp nhãn: v1 khớp mà v2 bỏ sót 245 hộp, chiều ngược lại 0 hộp, cả hai cùng bỏ sót 1133 hộp. 245/6816 bằng đúng 3,6 điểm suy giảm.
