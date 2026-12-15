# Báo cáo gửi đội mô hình — Nhóm N036

Chỉ ghi số tổng hợp. Bảng chi tiết nằm trong [slices.md](../../ket-qua/slices.md), quyết định đầy đủ trong [decision.md](../../ket-qua/decision.md).

## Kết luận ngắn

Nhóm tái lập đúng số công bố (recall 83,4% → 79,8%, IDSW 49 → 94), nhưng kết luận "do nhãn" không đứng vững: trên cùng 6816 hộp nhãn, v2 mất 245 hộp mà v1 khớp được và 210 hộp trong đó là class 5 (recall 84,5% → 44,3%). Nhóm đề nghị **Rework v2** trước khi phát hành và sửa riêng lỗi lệch frame nhãn ở sequence_03 (f22–30), vì lỗi này làm cả hai bản cùng mất điểm.

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = 83,4% (5683/6816), v2 = 79,8% (5438/6816), chênh lệch 3,6 điểm phần trăm. So cùng hộp, cùng frame: 245 hộp v1 khớp mà v2 bỏ sót, 0 hộp theo chiều ngược lại.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | 21 | 40 |
| LBL | 8 | 40 |
| SNS | 6 | 40 |
| PRC | 5 | 40 |

- **Mô hình:** 210/245 hộp mất (86%) là class 5. 147/245 hộp mất ở gần (dưới 30 m), có ít nhất 8 điểm và ngoài vùng khoảng đứt.
- **Nhãn và cảm biến không giải thích được:** bỏ cả 649 hộp nhãn 0 điểm LiDAR, v1 vẫn hơn v2 4,0 điểm (5637/6167 so với 5393/6167).
- **Khoảng đứt không giải thích được:** tỉ lệ mất là 45/1077 (4,2%) gần khoảng đứt và 198/4914 (4,0%) ở hộp từ 8 điểm trở lên ngoài vùng này.

**Giới hạn:** mẫu 40 ưu tiên một số loại lỗi nên không ước lượng được tỉ lệ trên 1009 episode. Không có nhãn chuẩn, ngưỡng 8 điểm và 30 m do nhóm chọn. Vì vậy chưa đủ chứng cứ để quy chính xác từng điểm phần trăm cho từng nguyên nhân.

## Căn cứ sửa nhãn

`fixes.csv` (tag `fixes-d28`) dùng đủ 30 thao tác, dựa trên điểm LiDAR và tính nhất quán của nhãn, không sửa để khớp v2. Chưa có điểm chấm lại từ coach.

| Dòng trong `fixes.csv` | Lý do và phép đo đã kiểm |
| --- | --- |
| 1–7, 30 | Hộp ma: 40 hộp thuộc 8 track, 0 điểm LiDAR ở mọi frame |
| 8–11 | Nhãn trùng: 18 hộp, BEV IoU ≥ 0,7 với một nhãn khác ở cùng frame |
| 12–15, 16–19 | Hai cặp track tráo ID, từ sequence_05 f33 và sequence_01 f38; mỗi track nhảy ngang khoảng 4 m |
| 20 | Một ID dùng cho hai vật, nhảy khoảng 14 m ở sequence_04 f28 |
| 21–23 | Đổi class 2 thành class 1 cho 19 hộp: kích thước gần trung vị class 1 và khác xa class 2 |
| 24–29 | 36 hộp thuộc 6 track bị phình tới 1,7 lần giữa track: trả về kích thước ở các frame trước khi phình. Ở 4 track đủ điểm để đo, gần như toàn bộ điểm LiDAR nằm gọn trong kích thước này; 2 track còn lại ít điểm nên dựa vào tính nhất quán của nhãn, kém chắc hơn |

Chưa sửa vì hết thao tác: 22 hộp thuộc 5 track ngược khoảng 180° so với chiều xe chạy.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | MDL: v2 bỏ sót class 5 | Recall 84,5% (441/522) → 44,3% (231/522); class khác chỉ −0,6 điểm. Ở IoU 0,1 vẫn 444/522 → 234/522, nên là lỗi phát hiện, không phải định vị | Tìm thay đổi ảnh hưởng class 5 (dữ liệu huấn luyện, ngưỡng score, NMS), đo lại trên cùng 522 hộp | Cao |
| 2 | MDL: v2 đổi ID nhiều hơn | IDSW 49 → 94, tăng ở cả 5 sequence; chỉ đếm frame liền kề: 27 → 51 | Kiểm bước liên kết track, báo IDSW theo class | Cao |
| 3 | MDL: v2 co chiều dài hộp class 3 | Tỉ lệ dài dự đoán / nhãn có trung vị 0,62 (v1 là 1,00); 125/125 hộp dưới 0,75. Trái với câu "ổn định hơn ở xe lớn" | Kiểm hồi quy kích thước class 3, báo sai số kích thước theo class | Cao |
| 4 | PRC: nhãn sequence_03 f22–30 lệch 1 frame | Khớp cùng frame 9/118; khớp dự đoán ở f+1: 110/118 (v1), 109/118 (v2) | Căn lại timestamp cả đoạn; tự động đếm hộp 0 điểm sau mỗi khoảng đứt | Trung bình |
| 5 | LBL / SNS: hộp nhãn 0 điểm | 649/6816 hộp, recall 7,1% (v1) và 6,9% (v2); 78 hộp do lỗi 4, đã xóa 40 | Rà 531 hộp còn lại trên BEV, tách vật bị che khỏi hộp ma | Trung bình |
| 6 | Nghi PRC: nhãn trùng có hệ thống | 31 cặp (IoU ≥ 0,7), 28 cặp là class 1 + 2, giống nhau ở v1 và v2 | Kiểm khâu ghép nguồn, tự động báo hai nhãn chồng nhau | Trung bình |
| 7 | LBL: nghi thiếu nhãn | 44 hộp thuộc 10 track: cả hai bản cùng dự đoán, ít nhất 20 điểm, không có nhãn | Rà trên BEV rồi thêm nhãn; `fixes.csv` không thêm nhãn được | Trung bình |

## Recall có trọng số theo class

Class 4 và 5 có trọng số 2, class 1–3 có trọng số 1, vì kích thước nhãn cho thấy class 4–5 là người đi xe hai bánh và người đi bộ, nhóm dễ tổn thương nhất. v1 và v2 dùng cùng trọng số và cách khớp.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | 7231 | 8658 | 83,5% |
| v2 | 6762 | 8658 | 78,1% |

Mức giảm tăng từ 3,6 điểm (recall thường) lên **5,4 điểm**, vì hộp bị mất dồn vào class 5. IDSW báo riêng: v1 = 49, v2 = 94.

## Quyết định: Rework v2 — điều kiện: recall class 5 của v2 không thấp hơn v1 (441/522) quá 2 điểm, và IDSW không cao hơn v1 (49) trên cùng 5 sequence, cùng giao thức
