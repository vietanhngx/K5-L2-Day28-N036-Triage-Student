# Cắt lát — Nhóm N036

Mỗi ô recall ghi tỉ lệ và tử số / mẫu số. v1 và v2 dùng cùng tập hộp nhãn. Một hộp được tính vào tử số khi `lab_match >= 0`. "Mất" là số hộp v1 khớp mà v2 bỏ sót; không có hộp nào theo chiều ngược lại, nên các số này cộng đúng thành 245.

**Kết luận chính:** class 5 chỉ chiếm 522/6816 hộp nhãn nhưng chiếm 210/245 hộp bị mất (86%).

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Tất cả | 5 sequence | 83,4% (5683/6816) | 79,8% (5438/6816) | Mất 245 |
| Khoảng cách 0–10 m | khoảng cách BEV từ tâm hộp nhãn tới xe ego | 92,3% (492/533) | 91,2% (486/533) | Mất 6 |
| Khoảng cách 10–20 m | như trên | 89,2% (1044/1171) | 80,8% (946/1171) | Mất 98, giảm mạnh nhất theo khoảng cách |
| Khoảng cách 20–30 m | như trên | 84,8% (1077/1270) | 79,1% (1004/1270) | Mất 73 |
| Khoảng cách 30–40 m | như trên | 83,2% (1157/1390) | 78,9% (1097/1390) | Mất 60 |
| Khoảng cách 40–50 m | như trên | 83,1% (828/996) | 82,5% (822/996) | Mất 6 |
| Khoảng cách ≥ 50 m | như trên | 74,5% (1085/1456) | 74,4% (1083/1456) | Mất 2; thấp ở cả hai bản |
| Class 1 | class của hộp nhãn | 82,8% (3808/4597) | 82,4% (3787/4597) | Mất 21 |
| Class 2 | như trên | 91,0% (202/222) | 91,0% (202/222) | Không đổi |
| Class 3 | như trên | 80,6% (125/155) | 80,6% (125/155) | Không đổi |
| Class 4 | như trên | 83,9% (1107/1320) | 82,8% (1093/1320) | Mất 14 |
| Class 5 | như trên | 84,5% (441/522) | 44,3% (231/522) | **Mất 210** |
| 0 điểm LiDAR trong hộp | `n_points` với `src=label` của `support.csv` | 7,1% (46/649) | 6,9% (45/649) | Thấp ở cả hai bản |
| 1–7 điểm | như trên | 11,3% (27/239) | 10,9% (26/239) | Thấp ở cả hai bản |
| < 8 điểm (gộp hai dòng trên) | như trên | 8,2% (73/888) | 8,0% (71/888) | Mất 2 |
| 8–19 điểm | như trên | 93,8% (1010/1077) | 91,5% (985/1077) | Mất 25 |
| 20–49 điểm | như trên | 91,5% (1353/1479) | 85,3% (1262/1479) | Mất 91 |
| ≥ 50 điểm | như trên | 96,3% (3247/3372) | 92,5% (3120/3372) | Mất 127 |
| Đầu sequence | frame 0–19 | 88,0% (2427/2758) | 83,8% (2310/2758) | Mất 117 |
| Giữa sequence | frame 20–39 | 83,2% (1808/2174) | 79,2% (1722/2174) | Mất 86 |
| Cuối sequence | frame 40–59 | 76,9% (1448/1884) | 74,6% (1406/1884) | Mất 42 |
| Gần khoảng đứt dữ liệu | trong vòng 2 frame mỗi bên một khoảng đứt | 89,9% (968/1077) | 85,7% (923/1077) | Mất 45 |
| Xa khoảng đứt | phần còn lại, gồm cả `sequence_01` không có khoảng đứt | 82,2% (4715/5739) | 78,7% (4515/5739) | Mất 200 |
| Class 5 dễ thấy (nhóm tự chọn) | class 5, ≥ 8 điểm, cách < 30 m | 95,0% (207/218) | 24,8% (54/218) | Mất 153 |
| Class 1 dễ thấy (đối chứng) | class 1, ≥ 8 điểm, cách < 30 m | 96,7% (1778/1838) | 96,0% (1764/1838) | Mất 14 |
| `sequence_03` frame 22–30 | đoạn nhiều track cùng lỗi | 7,6% (9/118) | 7,6% (9/118) | Không đổi |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

**Class 5**, giảm 40,2 điểm. Các class còn lại gộp chung chỉ mất 35 hộp.

Điểm LiDAR thưa hoặc vật ở xa không giải thích được mức giảm này. Với hộp class 5 có ít nhất 8 điểm và cách dưới 30 m, recall vẫn giảm từ 95,0% xuống 24,8%, trong khi class 1 cùng điều kiện chỉ giảm 0,8 điểm. v1 khớp được các hộp đó trên cùng dữ liệu và cùng nhãn, nên giả thuyết chính là lỗi mô hình v2 (MDL). Điều này không thay cho việc xét từng episode ở T4.

Mức giảm ở 10–40 m và ở nhóm nhiều điểm LiDAR có thể phần lớn là do class 5. Muốn khẳng định, cần cắt chéo class với khoảng cách.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

- **Dưới 8 điểm LiDAR:** 8,2% ở v1 và 8,0% ở v2. Riêng 649 hộp không có điểm nào. Có thể do cảm biến (SNS) hoặc nhãn thừa (LBL); cần xét từng track để phân biệt.
- **`sequence_03` frame 22–30:** 7,6% ở cả hai bản, nghiêng về quy trình (PRC). Xem phần dưới.
- **Từ 50 m trở lên:** khoảng 74% ở cả hai bản.

## Phân tích theo thời gian

**Nhãn và dự đoán lệch 1 frame ở `sequence_03` frame 22–30.** Hai phép thử cho cùng kết quả trên v2:

| Phép thử | Đoạn 22–30, cùng frame | Đoạn 22–30, dự đoán ở f+1 | Đối chứng 3–18, cùng frame | Đối chứng 3–18, dự đoán ở f+1 |
| --- | --- | --- | --- | --- |
| Số hộp khớp, IoU ≥ 0,3 | 9/118 | 109/118 | 343/388 | 141/388 |
| Trung vị khoảng cách tới tâm dự đoán gần nhất | 7,23 m | 0,18 m | 0,14 m | 2,49 m |

Chưa biết bên nào lệch. Cần đối chiếu hộp nhãn với điểm LiDAR ở frame f và f+1. Cả hai bản mất cùng số hộp ở đoạn này, nên nó không góp vào 3,6 điểm suy giảm.

**Khoảng đứt dữ liệu không làm recall kém đi.** Chỉ xét hộp có ít nhất 8 điểm, recall v2 là 90,5% (918/1014) gần khoảng đứt và 90,5% (4449/4914) ở phần còn lại.

**Vị trí trong sequence:** recall giảm dần từ đầu tới cuối ở cả hai bản. Số hộp v2 mất thêm lại nhiều nhất ở 20 frame đầu (117/245).
