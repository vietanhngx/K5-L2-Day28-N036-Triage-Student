# Báo cáo gửi đội mô hình — Nhóm N036

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Nhóm tái lập đúng số công bố (recall 83,4% → 79,8%, IDSW 49 → 94), nhưng kết luận "do nhãn" không đứng vững: trên cùng 6816 hộp nhãn, v2 mất 245 hộp mà v1 khớp được và 210 hộp trong đó là class 5 (recall 84,5% → 44,3%). Nhóm đề nghị **Rework v2** trước khi phát hành và sửa riêng lỗi lệch frame nhãn ở sequence_03 (f22–30), vì lỗi này làm cả hai bản cùng mất điểm.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683 / 6816), v2 = 79,8% (5438 / 6816). Chênh lệch = 3,6 điểm phần trăm, tức v2 có ít hơn 245 TP. Số của nhóm khớp đúng số công bố (BEV IoU ≥ 0,3, khớp tham lam, không xét class).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 21 | 40 |
| LBL | 8 | 40 |
| SNS | 6 | 40 |
| PRC | 5 | 40 |

Bảng trên chỉ mô tả mẫu v2. Mẫu ưu tiên tối đa 24 episode loại `id/cls/yaw/size` và các episode `miss/fp` dài ít nhất 3 frame, nên tỉ lệ trong mẫu **không** ước lượng được tỉ lệ trên tổng 1009 episode.

**Quy phần chênh lệch: so cùng hộp nhãn, cùng frame giữa hai bản.** Hai bản được chấm trên cùng 6816 hộp nhãn. Có 245 hộp v1 khớp mà v2 không khớp, và **0** hộp theo chiều ngược lại, nên chênh lệch ròng là 245. Chia các hộp theo dấu hiệu, xét lần lượt từng điều kiện theo thứ tự bên dưới; mỗi hộp xếp vào nhóm đầu tiên nó thỏa:

| Dấu hiệu của hộp nhãn | Số hộp | Recall v1 | Recall v2 | Hộp v2 làm mất | Tỉ lệ mất |
| --- | --- | --- | --- | --- | --- |
| Gần khoảng đứt, 2 frame mỗi bên (PRC?) | 1077 | 89,9% (968) | 85,7% (923) | 45 | 4,2% |
| 0 điểm LiDAR, ngoài vùng khoảng đứt (LBL?) | 625 | 7,2% (45) | 7,0% (44) | 1 | 0,2% |
| 1–7 điểm (SNS?) | 200 | 11,5% (23) | 11,0% (22) | 1 | 0,5% |
| ≥ 8 điểm, cách xe < 30 m (MDL?) | 2222 | 96,7% (2148) | 90,1% (2001) | 147 | 6,6% |
| ≥ 8 điểm, cách xe ≥ 30 m | 2692 | 92,8% (2499) | 90,9% (2448) | 51 | 1,9% |

- **Phát hiện mạnh nhất là class 5.** 210/245 hộp mất (86%) là class 5. Recall class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), tức −40,2 điểm. Các class còn lại chỉ giảm từ 83,3% (5242/6294) xuống 82,7% (5207/6294), tức −0,6 điểm. Phần suy giảm của v2 tập trung gần như hoàn toàn vào một class, đúng hình dạng "bỏ sót theo class" của MDL.
- **Kiểm câu "ổn định hơn ở xe lớn".** Đội mô hình viết: "v2 giảm nhẹ recall nhưng ổn định hơn ở xe lớn; đề xuất phát hành v2." Ở xe lớn (class 2–3, 377 hộp), v2 không tốt hơn v1: recall giữ nguyên 86,7% (327/377), IDSW 8 → 10, Frag 10 → 10 (tính trên các track nhãn có class đa số là 2 hoặc 3). Vì vậy câu "ổn định hơn ở xe lớn" không được số liệu ủng hộ. Câu này cũng bỏ qua class 5, nơi v2 giảm 40,2 điểm.
- **Nhãn không giải thích được phần suy giảm.** Toàn bộ có 649/6816 hộp nhãn (9,5%) không có điểm LiDAR nào, tính cả các hộp gần khoảng đứt. Con số 625 ở bảng trên chỉ là phần nằm ngoài vùng khoảng đứt. Nhóm 649 hộp này kéo recall tuyệt đối của **cả hai** bản xuống: v1 7,1% (46/649), v2 6,9% (45/649). Bỏ cả 649 hộp ra thì v1 = 91,4% (5637/6167), v2 = 87,4% (5393/6167), vẫn chênh 4,0 điểm. v2 chỉ mất thêm 1/245 hộp trong nhóm này.
- **Cảm biến không giải thích được.** Hộp thưa điểm (1–7 điểm) có recall thấp ở cả hai bản, v2 chỉ mất thêm 1. Ở dải ≥ 50 m, recall v1 = 74,5% và v2 = 74,4%.
- **Khoảng đứt không có tỉ lệ mất cao hơn mức chung.** Gần khoảng đứt mất 45/1077 = 4,2%, hộp ≥ 8 điểm ở xa khoảng đứt mất 198/4914 = 4,0%. Vì vậy khoảng đứt không giải thích được phần mất thêm.
- **Có lỗi quy trình rõ ở sequence_03, frame 22–30, ngay sau khoảng đứt ở f21: nhãn lệch 1 frame.** Trong 118 hộp nhãn của đoạn này, chỉ 9 hộp khớp dự đoán cùng frame (ở cả v1 và v2), còn số hộp khớp dự đoán ở frame f+1 là 110 với v1 và 109 với v2. 78/118 hộp có 0 điểm LiDAR. Lỗi này làm cả hai bản cùng mất điểm (v2 không làm mất thêm hộp nào ở f22–30), nên nó hạ recall tuyệt đối mà không giải thích được chênh lệch v1 → v2. 78 hộp này nằm trong tổng 649 hộp 0 điểm (21 hộp ở f22 thuộc dòng khoảng đứt, 57 hộp ở f23–30 thuộc dòng 0 điểm), nhưng nguyên nhân là PRC, không phải LBL. Đoạn f23–30 nằm ngoài vùng 2 frame quanh khoảng đứt, nên phép đo theo vùng khoảng đứt không bắt được. Khuyến nghị: căn lại timestamp giữa nhãn và dữ liệu, không sửa từng hộp.
- **Vật gần, đủ điểm vẫn bị v2 bỏ sót.** 147/245 hộp mất (60%) cách xe dưới 30 m, có ít nhất 8 điểm và nằm ngoài vùng khoảng đứt; 125 hộp trong đó là class 5, 22 hộp thuộc class khác. Dải 10–20 m giảm 8,4 điểm (89,2% → 80,8%, n = 1171), lặp lại ở 4/5 sequence. IDSW tăng 49 → 94; nếu chỉ đếm khi frame liền kề thì 27 → 51.

Giả định và giới hạn: các nhóm là dấu hiệu, không phải nhãn chuẩn. Ngưỡng 8 điểm và 30 m do nhóm chọn. Hộp nhãn sai vị trí nhưng vẫn có điểm vẫn rơi vào nhóm "MDL?". Kết luận: **chưa đủ chứng cứ để quy chính xác từng điểm phần trăm** cho từng nguyên nhân. Dữ liệu hỗ trợ nhận định rằng phần lớn trong 3,6 điểm giảm là do v2, không phải do nhãn như đội mô hình kết luận.

## Căn cứ sửa nhãn

`fixes.csv` (Phong, nộp ở tag `fixes-d28`) dùng đủ 30 thao tác: 12 xóa, 5 tách, 4 gộp, 3 sửa class, 6 sửa kích thước.

- **Xóa 58 hộp (12 `delete_label`):**
  - 40 hộp thuộc 8 track có 0 điểm LiDAR trong hộp và không khớp dự đoán nào của v1 lẫn v2. Nhóm đã xem BEV vùng lân cận để loại trừ trường hợp vật thật bị lệch hộp.
  - 18 hộp thuộc 4 track là hộp trùng: mỗi hộp chồng lên một nhãn khác ở cùng frame với BEV IoU ≥ 0,7 (xem phát hiện 5).
- **Sửa ID (5 `split` + 4 `merge`):**
  - Hai cặp track nhãn bị đổi chéo ID, ở sequence_01 f38 và sequence_05 f33. Từ frame đó, mỗi track mang vị trí và kích thước của track kia.
  - Một track ở sequence_04 nhảy khoảng 14 m theo phương ngang tại f28, tức là hai vật khác nhau dùng chung một ID, nên được tách.
- **Sửa class 19 hộp (3 `set_class`)** và **sửa kích thước 36 hộp (6 `set_size`)**.

| Dòng trong `fixes.csv` | Lý do và phép đo đã kiểm |
| --- | --- |
| 1–7, 30 | Hộp ma: 40 hộp thuộc 8 track, 0 điểm LiDAR ở mọi frame |
| 8–11 | Nhãn trùng: 18 hộp, BEV IoU ≥ 0,7 với một nhãn khác ở cùng frame |
| 12–15, 16–19 | Hai cặp track tráo ID, từ sequence_05 f33 và sequence_01 f38; mỗi track nhảy ngang khoảng 4 m |
| 20 | Một ID dùng cho hai vật, nhảy khoảng 14 m ở sequence_04 f28 |
| 21–23 | Đổi class 2 thành class 1 cho 19 hộp: kích thước gần trung vị class 1 và khác xa class 2 |
| 24–29 | 36 hộp thuộc 6 track bị phình tới 1,7 lần giữa track: trả về kích thước ở các frame trước khi phình. Ở 4 track đủ điểm để đo, gần như toàn bộ điểm LiDAR nằm gọn trong kích thước này; 2 track còn lại ít điểm nên dựa vào tính nhất quán của nhãn, kém chắc hơn |

**Chưa sửa vì đã hết 30 thao tác:** 5 track (22 hộp) có hướng nhãn ngược với chiều xe chạy. Chiều xe chạy lấy từ độ dời tâm hộp nhãn giữa hai frame liền nhau, sau khi bù chuyển động của xe ego. Cả 22 hộp đều lệch 174–180° so với chiều chạy, còn các frame khác của cùng track chỉ lệch 1–2°. Trên toàn bộ 2552 hộp class 1–3 đang chạy trên 2 m/s, 2365 hộp lệch dưới 30°, nên phép đo đáng tin. 3/22 hộp thuộc đoạn vật chạy chậm, khoảng 0,8 m/s, nên kém chắc hơn. Căn cứ dựa trên dữ liệu nhãn và chuyển động, không dựa trên dự đoán của mô hình. Mỗi frame cần một thao tác `set_yaw`, nên nhóm ghi thành khuyến nghị: đội gán nhãn lật hướng 22 hộp này, rồi đo lại số episode `yaw`.

Nhóm không sửa nhãn nào để khớp với dự đoán v2. Không đưa đoạn sequence_03 f22–30 vào `fixes.csv`, vì đó là lỗi lệch frame (xem phát hiện 3): cần căn lại timestamp, không phải xóa hộp. Chưa có điểm chấm lại từ coach, nên chưa ghi mức chất lượng nhãn được khôi phục.

**Nhãn thiếu, ghi thành khuyến nghị vì `fixes.csv` không có thao tác thêm nhãn.** Trong T4, Phong gán LBL cho một episode `fp`: vật ở gần, nhiều điểm LiDAR, được dự đoán nhiều frame liền nhưng không có hộp nhãn. Quét toàn bộ dữ liệu theo cùng tiêu chí, có 44 hộp thuộc 10 track v2 thỏa cả ba điều kiện: v1 và v2 đều dự đoán có vật ở cùng chỗ (IoU ≥ 0,3), hộp có ít nhất 20 điểm LiDAR, và không khớp nhãn nào. Phân bố: seq01 16, seq03 5, seq04 11, seq05 12. Đã loại 96 hộp nằm trong đoạn lệch frame seq03 f22–30, vì ở đó dự đoán bị tính là dư chỉ do nhãn lệch. Khuyến nghị: đội gán nhãn rà 10 track này trên BEV và thêm nhãn nếu có vật thật. Sau đó đo lại precision của cả hai bản trên cùng bộ nhãn đã bổ sung. Không thêm nhãn theo dự đoán khi chưa xem điểm LiDAR.

**Track nhãn bị tách ID và có một frame lệch class (Tùng), ghi thành khuyến nghị.** Ở sequence_05, một track xe con bị tách thành hai ID giữa chừng, dù quỹ đạo liền mạch (cùng làn, không có khoảng đứt). Trong track đó có đúng 1 frame được gán class 3, với chiều dài khoảng 1,6 lần các frame còn lại (các frame khác là xe con 4,3–4,5 m). Lỗi nhãn này không gây ra episode `size` ở cùng frame: episode đó vẫn là MDL, vì tỉ lệ chiều dài v2/v1 đúng bằng hệ số co 0,62 của phát hiện 6. v1 cũng dự đoán class 3 ở frame đó, nên nhóm chưa xác định được chiều dài thật và không đưa vào `fixes.csv`. Khuyến nghị: đội gán nhãn đo chiều dài vật bằng điểm LiDAR ở frame đó, sửa class và kích thước nếu là xe con, rồi gộp hai ID thành một track.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL: v2 bỏ sót class 5 | Recall class 5: 84,5% (441/522) → 44,3% (231/522). Có 210/245 hộp mất thuộc class 5. Các class khác chỉ −0,6 điểm. Ở IoU 0,1, v2 vẫn chỉ 44,8% (234/522) so với 85,1% (444/522) của v1, nên đây là lỗi phát hiện chứ không phải lỗi định vị. Ở các hộp class 5 khớp được, diện tích BEV của dự đoán so với nhãn có trung vị 1,00, nên v2 không làm co hộp người đi bộ. | Đội mô hình tìm thay đổi giữa v1 và v2 ảnh hưởng class 5 (dữ liệu huấn luyện, ngưỡng score, NMS theo class), sửa rồi đo lại recall class 5 trên cùng 522 hộp | Cao |
| 2 | MDL: tracker v2 đổi ID nhiều hơn | IDSW 49 → 94. Nếu chỉ đếm khi frame liền kề thì 27 → 51. Tăng ở cả 5 sequence (seq02: 0 → 11). | Kiểm bước liên kết track của v2. Báo IDSW riêng theo class trong lần phát hành sau | Cao |
| 3 | PRC: nhãn seq03 f22–30 lệch 1 frame sau khoảng đứt ở f21 | Số hộp khớp dự đoán ở f+1: 110/118 (v1) và 109/118 (v2). Chỉ 9/118 khớp cùng frame. 78/118 hộp có 0 điểm. | Căn lại timestamp nhãn của đoạn này theo dữ liệu, không sửa từng hộp. Thêm bước kiểm tự động: đếm hộp 0 điểm theo frame ngay sau mỗi khoảng đứt | Trung bình (không gây suy giảm v1 → v2, nhưng hạ recall tuyệt đối) |
| 4 | LBL / SNS (chưa tách được): hộp nhãn 0 điểm | 649/6816 hộp (9,5%) có 0 điểm, trong đó 78 hộp do lỗi số 3. Recall ở nhóm này là 7,1% (46/649, v1) và 6,9% (45/649, v2). | Rà 531 hộp còn lại (571 trừ 40 hộp đã xóa trong `fixes.csv`) trên BEV: vật bị che thật thì giữ, hộp ma thì xóa. Đo lại recall khi đã bỏ hộp ma | Trung bình |
| 5 | Nghi PRC: hộp trùng từ dữ liệu nguồn, nhãn và dự đoán cùng trùng | 31 cặp nhãn chồng nhau (BEV IoU ≥ 0,7, cùng frame): seq01 25, seq02 1, seq03 2, seq05 3. 28/31 cặp là class 1 + class 2, cả 31 cặp đều có điểm ở cả hai hộp. 27/31 cặp có đúng 2 hộp dự đoán chồng lên (IoU ≥ 0,3) với cùng cặp class (27/27), giống nhau ở v1 và v2. 4 cặp còn lại (seq01 f40, 45, 48, 54) chỉ mất một hộp dự đoán ở cả hai bản. Ở các cặp này, ghép theo class thì nhãn và dự đoán khớp đúng. Lỗi `cls` chỉ xuất hiện khi ghép không xét class, vì IoU của hai cách ghép gần như bằng nhau. | Đội dữ liệu kiểm bước ghép nguồn chú thích và khử trùng hộp tại đó. Đội đánh giá báo kèm số lỗi `cls` khi ghép theo class, để tách lỗi do ghép khỏi lỗi nhầm class thật | Trung bình (không gây suy giảm v1 → v2, vì hai bản giống nhau ở cả 31 cặp) |
| 6 | MDL: v2 co chiều dài hộp class 3 (Tùng) | Trên 125 hộp nhãn class 3 khớp được ở cả hai bản: chiều dài hộp dự đoán / chiều dài nhãn có trung vị 0,62 ở v2 và 1,00 ở v1. 125/125 hộp của v2 có tỉ lệ dưới 0,75, v1 là 0/125. Recall class 3 không đổi ở IoU 0,3, nên chỉ số gộp không thấy lỗi này. | Đội mô hình kiểm phần hồi quy kích thước cho class 3 của v2. Báo kèm sai số kích thước theo class trong thẻ phát hành | Cao (xe dài bị co khoảng 38% chiều dài, ảnh hưởng tính khoảng cách và lập kế hoạch đường đi) |

## Recall có trọng số theo class

Trọng số: class 4 và 5 là 2, class 1–3 là 1. Lý do: kích thước trung vị của nhãn cho thấy class 4 (2,3×0,8×1,4 m) và class 5 (0,8×0,8×1,7 m) là người đi xe hai bánh và người đi bộ. Đây là nhóm dễ tổn thương, bỏ sót thì hậu quả nặng nhất. Dùng cùng trọng số và cùng cách khớp (BEV IoU ≥ 0,3, tham lam, không xét class) cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% |
| v2 | 6762 | 8658 | 78,1% |

Mẫu số 8658 = 6816 hộp + 1320 hộp class 4 + 522 hộp class 5 (mỗi hộp class 4–5 tính thêm 1). Chênh lệch v1 → v2 tăng từ 3,6 điểm (recall thường) lên **5,4 điểm** (có trọng số), vì phần v2 bỏ sót dồn vào class 5. Chỉ dùng recall thường sẽ đánh giá thấp mức độ nghiêm trọng của suy giảm.

IDSW báo riêng, tính theo số lần đổi ID: v1 = 49, v2 = 94. Nếu chỉ đếm khi lần khớp trước ở frame liền kề thì v1 = 27, v2 = 51.

## Quyết định: Rework v2 — điều kiện: recall class 5 của v2 không thấp hơn v1 (441/522) quá 2 điểm, và IDSW không cao hơn v1 (49) trên cùng 5 sequence, cùng giao thức

Chi tiết trong `ket-qua/decision.md`.
