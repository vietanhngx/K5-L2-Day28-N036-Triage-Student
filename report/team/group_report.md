# Báo cáo gửi đội mô hình — Nhóm N036

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

Nhóm tái lập đúng số công bố (recall 83,4% → 79,8%, IDSW 49 → 94), nhưng kết luận "do nhãn" không đứng vững. Hai bản chấm trên cùng 6816 hộp nhãn, v2 mất 245 hộp mà v1 khớp được, và 210/245 trong số đó là class 5 (recall 84,5% → 44,3%). Nhóm đề nghị **Rework v2** trước khi phát hành, đồng thời sửa riêng lỗi lệch frame nhãn ở sequence_03 (f22–30). Lỗi lệch frame này làm cả hai bản cùng mất điểm.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683 / 6816), v2 = 79,8% (5438 / 6816). Chênh lệch = 3,6 điểm phần trăm, tức v2 có ít hơn 245 TP. Số của nhóm khớp đúng số công bố (BEV IoU ≥ 0,3, khớp tham lam, không xét class).

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | …/40 | 40 |
| LBL | …/40 | 40 |
| SNS | …/40 | 40 |
| PRC | …/40 | 40 |

Bảng trên chỉ mô tả mẫu v2. Mẫu ưu tiên tối đa 24 episode loại `id/cls/yaw/size` và các episode `miss/fp` dài ít nhất 3 frame, nên tỉ lệ trong mẫu **không** ước lượng được tỉ lệ trên tổng 1009 episode.

**Quy phần chênh lệch: so cùng hộp nhãn, cùng frame giữa hai bản.** Hai bản được chấm trên cùng 6816 hộp nhãn. Có 245 hộp v1 khớp mà v2 không khớp, và **0** hộp theo chiều ngược lại, nên chênh lệch ròng là 245. Chia các hộp theo dấu hiệu, xét lần lượt từng điều kiện theo thứ tự bên dưới; mỗi hộp xếp vào nhóm đầu tiên nó thỏa:

| Dấu hiệu của hộp nhãn | Số hộp | Recall v1 | Recall v2 | Hộp v2 làm mất | Tỉ lệ mất |
| --- | --- | --- | --- | --- | --- |
| Gần khoảng đứt, 2 frame mỗi bên (PRC?) | 1077 | 89,9% (968) | 85,7% (923) | 45 | 4,2% |
| 0 điểm LiDAR trong hộp (LBL?) | 625 | 7,2% (45) | 7,0% (44) | 1 | 0,2% |
| 1–7 điểm (SNS?) | 200 | 11,5% (23) | 11,0% (22) | 1 | 0,5% |
| ≥ 8 điểm, cách xe < 30 m (MDL?) | 2222 | 96,7% (2148) | 90,1% (2001) | 147 | 6,6% |
| ≥ 8 điểm, cách xe ≥ 30 m | 2692 | 92,8% (2499) | 90,9% (2448) | 51 | 1,9% |

- **Phát hiện mạnh nhất là class 5.** 210/245 hộp mất (86%) là class 5. Recall class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522), tức −40,2 điểm. Các class còn lại chỉ giảm từ 83,3% (5242/6294) xuống 82,7% (5207/6294), tức −0,6 điểm. Phần suy giảm của v2 tập trung gần như hoàn toàn vào một class, đúng hình dạng "bỏ sót theo class" của MDL. Điều này trái với tuyên bố "v2 ổn định hơn".
- **Nhãn không giải thích được phần suy giảm.** 625 hộp nhãn không có điểm nào kéo recall tuyệt đối của **cả hai** bản xuống. Bỏ nhóm này ra thì v1 = 91,1% (5638/6191), v2 = 87,1% (5394/6191), vẫn chênh 3,9 điểm. v2 chỉ mất thêm 1/245 hộp trong nhóm này.
- **Cảm biến không giải thích được.** Hộp thưa điểm (1–7 điểm) có recall thấp ở cả hai bản, v2 chỉ mất thêm 1. Ở dải ≥ 50 m, recall v1 = 74,5% và v2 = 74,4%.
- **Khoảng đứt không có tỉ lệ mất cao hơn mức chung.** Gần khoảng đứt mất 45/1077 = 4,2%, hộp ≥ 8 điểm ở xa khoảng đứt mất 198/4914 = 4,0%. Vì vậy khoảng đứt không giải thích được phần mất thêm.
- **Có lỗi quy trình rõ ở sequence_03, frame 22–30, ngay sau khoảng đứt ở f21: nhãn lệch 1 frame.** Trong 118 hộp nhãn của đoạn này, chỉ 9 hộp khớp dự đoán v1 cùng frame, còn 110 hộp khớp dự đoán ở frame f+1. 78/118 hộp có 0 điểm LiDAR. Lỗi này làm cả hai bản cùng mất điểm (v2 không làm mất thêm hộp nào ở f22–30), nên nó hạ recall tuyệt đối mà không giải thích được chênh lệch v1 → v2. 78 hộp này nằm trong nhóm "0 điểm" ở bảng trên, nhưng nguyên nhân là PRC, không phải LBL. Đoạn f23–30 nằm ngoài vùng 2 frame quanh khoảng đứt, nên phép đo theo vùng khoảng đứt không bắt được. Khuyến nghị: căn lại timestamp giữa nhãn và dữ liệu, không sửa từng hộp.
- **Ngoài class 5, suy giảm vẫn mang hình dạng lỗi mô hình.** 147/245 hộp (60%) là vật gần, đủ điểm mà v1 khớp được còn v2 bỏ sót. Dải 10–20 m giảm 8,4 điểm (89,2% → 80,8%, n = 1171), lặp lại ở 4/5 sequence. IDSW tăng 49 → 94; nếu chỉ đếm khi frame liền kề thì 27 → 51.

Giả định và giới hạn: các nhóm là dấu hiệu, không phải nhãn chuẩn. Ngưỡng 8 điểm và 30 m do nhóm chọn. Hộp nhãn sai vị trí nhưng vẫn có điểm vẫn rơi vào nhóm "MDL?". Kết luận: **chưa đủ chứng cứ để quy chính xác từng điểm phần trăm** cho từng nguyên nhân. Dữ liệu hỗ trợ nhận định rằng phần lớn trong 3,6 điểm giảm là do v2, không phải do nhãn như đội mô hình kết luận.

## Căn cứ sửa nhãn

Ghi số thứ tự thao tác trong `fixes.csv`, lý do và phép đo LiDAR đã kiểm. Ghi phần chất lượng nhãn khôi phục khi coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL: v2 bỏ sót class 5 | Recall class 5: 84,5% (441/522) → 44,3% (231/522). Có 210/245 hộp mất thuộc class 5. Các class khác chỉ −0,6 điểm. | Đội mô hình tìm thay đổi giữa v1 và v2 ảnh hưởng class 5 (dữ liệu huấn luyện, ngưỡng score, NMS theo class), sửa rồi đo lại recall class 5 trên cùng 522 hộp | Cao |
| 2 | MDL: tracker v2 đổi ID nhiều hơn | IDSW 49 → 94. Nếu chỉ đếm khi frame liền kề thì 27 → 51. Tăng ở cả 5 sequence (seq02: 0 → 11). | Kiểm bước liên kết track của v2. Báo IDSW riêng theo class trong lần phát hành sau | Cao |
| 3 | PRC: nhãn seq03 f22–30 lệch 1 frame sau khoảng đứt ở f21 | 110/118 hộp nhãn khớp dự đoán ở f+1, chỉ 9/118 khớp cùng frame. 78/118 hộp có 0 điểm. | Căn lại timestamp nhãn của đoạn này theo dữ liệu, không sửa từng hộp. Thêm bước kiểm tự động: đếm hộp 0 điểm theo frame ngay sau mỗi khoảng đứt | Trung bình (không gây suy giảm v1 → v2, nhưng hạ recall tuyệt đối) |
| 4 | LBL / SNS (chưa tách được): hộp nhãn 0 điểm | 625/6816 hộp (9,2%) có 0 điểm, trong đó 78 hộp do lỗi số 3. Recall ở nhóm này là 7,2% (v1) và 7,0% (v2). | Rà 547 hộp còn lại trên BEV: vật bị che thật thì giữ, hộp ma thì xóa. Đo lại recall khi đã bỏ hộp ma | Trung bình |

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
