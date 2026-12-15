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

## Phụ lục: chi tiết cho báo cáo nhóm

**Quy phần chênh lệch: so cùng hộp nhãn, cùng frame giữa hai bản.** Hai bản được chấm trên cùng 6816 hộp nhãn. Có 245 hộp v1 khớp mà v2 không khớp, và **0** hộp theo chiều ngược lại, nên chênh lệch ròng là 245. Chia các hộp theo dấu hiệu, xét lần lượt từng điều kiện theo thứ tự bên dưới; mỗi hộp xếp vào nhóm đầu tiên nó thỏa:

| Dấu hiệu của hộp nhãn | Số hộp | Recall v1 | Recall v2 | Hộp v2 làm mất | Tỉ lệ mất |
| --- | --- | --- | --- | --- | --- |
| Gần khoảng đứt, 2 frame mỗi bên (PRC?) | 1077 | 89,9% (968) | 85,7% (923) | 45 | 4,2% |
| 0 điểm LiDAR, ngoài vùng khoảng đứt (LBL?) | 625 | 7,2% (45) | 7,0% (44) | 1 | 0,2% |
| 1–7 điểm (SNS?) | 200 | 11,5% (23) | 11,0% (22) | 1 | 0,5% |
| ≥ 8 điểm, cách xe < 30 m (MDL?) | 2222 | 96,7% (2148) | 90,1% (2001) | 147 | 6,6% |
| ≥ 8 điểm, cách xe ≥ 30 m | 2692 | 92,8% (2499) | 90,9% (2448) | 51 | 1,9% |

- **Kiểm câu "ổn định hơn ở xe lớn".** Đội mô hình viết: "v2 giảm nhẹ recall nhưng ổn định hơn ở xe lớn; đề xuất phát hành v2." Ở xe lớn (class 2–3, 377 hộp), v2 không tốt hơn v1: recall giữ nguyên 86,7% (327/377), IDSW 8 → 10, Frag 10 → 10 (tính trên các track nhãn có class đa số là 2 hoặc 3). Vì vậy câu "ổn định hơn ở xe lớn" không được số liệu ủng hộ. Câu này cũng bỏ qua class 5, nơi v2 giảm 40,2 điểm.
- **Có lỗi quy trình rõ ở sequence_03, frame 22–30, ngay sau khoảng đứt ở f21: nhãn lệch 1 frame.** Trong 118 hộp nhãn của đoạn này, chỉ 9 hộp khớp dự đoán cùng frame (ở cả v1 và v2), còn số hộp khớp dự đoán ở frame f+1 là 110 với v1 và 109 với v2. 78/118 hộp có 0 điểm LiDAR. Lỗi này làm cả hai bản cùng mất điểm (v2 không làm mất thêm hộp nào ở f22–30), nên nó hạ recall tuyệt đối mà không giải thích được chênh lệch v1 → v2. 78 hộp này nằm trong tổng 649 hộp 0 điểm (21 hộp ở f22 thuộc dòng khoảng đứt, 57 hộp ở f23–30 thuộc dòng 0 điểm), nhưng nguyên nhân là PRC, không phải LBL. Đoạn f23–30 nằm ngoài vùng 2 frame quanh khoảng đứt, nên phép đo theo vùng khoảng đứt không bắt được. Khuyến nghị: căn lại timestamp giữa nhãn và dữ liệu, không sửa từng hộp.

**Chưa sửa vì đã hết 30 thao tác:** 5 track (22 hộp) có hướng nhãn ngược với chiều xe chạy. Chiều xe chạy lấy từ độ dời tâm hộp nhãn giữa hai frame liền nhau, sau khi bù chuyển động của xe ego. Cả 22 hộp đều lệch 174–180° so với chiều chạy, còn các frame khác của cùng track chỉ lệch 1–2°. Trên toàn bộ 2552 hộp class 1–3 đang chạy trên 2 m/s, 2365 hộp lệch dưới 30°, nên phép đo đáng tin. 3/22 hộp thuộc đoạn vật chạy chậm, khoảng 0,8 m/s, nên kém chắc hơn. Căn cứ dựa trên dữ liệu nhãn và chuyển động, không dựa trên dự đoán của mô hình. Mỗi frame cần một thao tác `set_yaw`, nên nhóm ghi thành khuyến nghị: đội gán nhãn lật hướng 22 hộp này, rồi đo lại số episode `yaw`.

**Nhãn thiếu, ghi thành khuyến nghị vì `fixes.csv` không có thao tác thêm nhãn.** Trong T4, Phong gán LBL cho một episode `fp`: vật ở gần, nhiều điểm LiDAR, được dự đoán nhiều frame liền nhưng không có hộp nhãn. Quét toàn bộ dữ liệu theo cùng tiêu chí, có 44 hộp thuộc 10 track v2 thỏa cả ba điều kiện: v1 và v2 đều dự đoán có vật ở cùng chỗ (IoU ≥ 0,3), hộp có ít nhất 20 điểm LiDAR, và không khớp nhãn nào. Phân bố: seq01 16, seq03 5, seq04 11, seq05 12. Đã loại 96 hộp nằm trong đoạn lệch frame seq03 f22–30, vì ở đó dự đoán bị tính là dư chỉ do nhãn lệch. Khuyến nghị: đội gán nhãn rà 10 track này trên BEV và thêm nhãn nếu có vật thật. Sau đó đo lại precision của cả hai bản trên cùng bộ nhãn đã bổ sung. Không thêm nhãn theo dự đoán khi chưa xem điểm LiDAR.

**Track nhãn bị tách ID và có một frame lệch class (Tùng), ghi thành khuyến nghị.** Ở sequence_05, một track xe con bị tách thành hai ID giữa chừng, dù quỹ đạo liền mạch (cùng làn, không có khoảng đứt). Trong track đó có đúng 1 frame được gán class 3, với chiều dài khoảng 1,6 lần các frame còn lại (các frame khác là xe con 4,3–4,5 m). Lỗi nhãn này không gây ra episode `size` ở cùng frame: episode đó vẫn là MDL, vì tỉ lệ chiều dài v2/v1 đúng bằng hệ số co 0,62 của v2 ở class 3. v1 cũng dự đoán class 3 ở frame đó, nên nhóm chưa xác định được chiều dài thật và không đưa vào `fixes.csv`. Khuyến nghị: đội gán nhãn đo chiều dài vật bằng điểm LiDAR ở frame đó, sửa class và kích thước nếu là xe con, rồi gộp hai ID thành một track.

- **Nhãn trùng (nghi PRC).** 31 cặp nhãn chồng nhau (BEV IoU ≥ 0,7, cùng frame): seq01 25, seq02 1, seq03 2, seq05 3. 28/31 cặp là class 1 + class 2, cả 31 cặp đều có điểm ở cả hai hộp. 27/31 cặp có đúng 2 hộp dự đoán chồng lên (IoU ≥ 0,3) với cùng cặp class (27/27), giống nhau ở v1 và v2. 4 cặp còn lại (seq01 f40, 45, 48, 54) chỉ mất một hộp dự đoán ở cả hai bản. Ở các cặp này, ghép theo class thì nhãn và dự đoán khớp đúng. Lỗi `cls` chỉ xuất hiện khi ghép không xét class, vì IoU của hai cách ghép gần như bằng nhau.
