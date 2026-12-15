# Báo cáo gửi đội mô hình — Nhóm N036

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

…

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
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

## Recall có trọng số theo class

Ghi trọng số dương của từng class nhãn và lý do chọn. Dùng cùng bộ trọng số cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | | | |
| v2 | | | |

So với recall thường, mức chênh lệch v1 → v2 thay đổi thế nào? Báo IDSW riêng theo số lần đổi ID.

## Quyết định: Release / Hold / Rework — điều kiện: …

Chi tiết trong `ket-qua/decision.md`.
