# Quyết định — Nhóm N036

Release = đủ tốt để dùng tiếp; Hold = chưa đủ bằng chứng, nêu phép đo cần làm; Rework = lỗi đã xác nhận, nêu phần phải làm lại và ai làm.

Mọi số đo trên 5 sequence, 6816 hộp nhãn, BEV IoU ≥ 0,3, khớp tham lam, không xét class. Đây cũng là giao thức đội mô hình đã công bố, và số của nhóm khớp đúng số công bố.

| Đối tượng (bản mô hình / sequence) | Quyết định | Lý do (kèm số liệu) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2 | **Rework** | Recall 83,4% (5683/6816) → 79,8% (5438/6816). v2 mất 245 hộp mà v1 khớp được và không khớp thêm hộp nào. 210/245 hộp mất là class 5: recall class 5 giảm 84,5% (441/522) → 44,3% (231/522). Recall có trọng số (class 4–5 trọng số 2) giảm 5,4 điểm (83,5% → 78,1%). IDSW 49 → 94, tăng ở cả 5 sequence. | Đội mô hình sửa phần làm v2 bỏ sót class 5 và bước liên kết track. Phát hành lại khi đạt cả hai điều kiện trên cùng giao thức: recall class 5 ≥ 82,5% (v1 − 2 điểm) và IDSW ≤ 49. Nhóm đánh giá chạy lại `evalkit` và phép so cùng hộp giữa hai bản. |
| Mô hình v1 | **Release** (giữ bản đang dùng) | Recall 83,4%, precision 96,8% (5683/5869), IDSW 49. Không có lát nào v1 kém v2. | Dùng tiếp cho tới khi v2 đạt điều kiện ở dòng trên. |
| Bộ nhãn sequence_03, frame 22–30 | **Rework** | Nhãn lệch 1 frame ngay sau khoảng đứt ở f21: số hộp khớp dự đoán ở f+1 là 110/118 (v1) và 109/118 (v2), chỉ 9/118 khớp cùng frame. 78/118 hộp có 0 điểm LiDAR. | Đội dữ liệu căn lại timestamp nhãn theo dữ liệu cho cả đoạn, không sửa từng hộp. Kiểm lại: tỉ lệ hộp 0 điểm ở f22–30 về mức của các frame khác, và số hộp khớp cùng frame tăng lại. |
| Bộ nhãn, các hộp 0 điểm còn lại (cả 5 sequence) | **Hold** | 649/6816 hộp (9,5%) có 0 điểm, trong đó 78 hộp đã giải thích ở dòng trên. Nhóm này hạ recall cả hai bản như nhau (46/649 = 7,1% và 45/649 = 6,9%), nên không gây suy giảm v1 → v2. 35 hộp đã xóa trong `fixes.csv`. | Phép đo cần làm: rà 536 hộp còn lại (571 trừ 35 hộp đã xóa) trên BEV để tách vật bị che thật (SNS) khỏi hộp ma (LBL). Xóa hộp ma, rồi tính lại recall cả hai bản trên cùng tập nhãn đã sửa. |
| Câu "v2 ổn định hơn ở xe lớn" của đội mô hình | **Không chấp nhận** | Xe lớn (class 2–3, 377 hộp): recall giữ nguyên 86,7% (327/377) ở cả hai bản; IDSW 8 → 10, Frag 11 → 11. | Muốn dùng câu này làm lý do phát hành, đội mô hình cần chỉ ra một chỉ số ở xe lớn mà v2 tốt hơn v1, trên cùng giao thức. |
| Nhãn thiếu: 44 hộp / 10 track | **Hold** | Cả v1 và v2 đều dự đoán có vật, hộp có ≥ 20 điểm LiDAR, không có nhãn. Đã loại 96 hộp trong đoạn lệch frame seq03. `fixes.csv` không thêm nhãn được. | Đội gán nhãn rà 10 track trên BEV, thêm nhãn nếu có vật thật, rồi đo lại precision cả hai bản. |
| Kết luận "suy giảm do nhãn" của đội mô hình | **Không chấp nhận** | Lỗi nhãn ảnh hưởng cả hai bản như nhau. Bỏ cả 649 hộp 0 điểm ra thì v1 = 91,4% (5637/6167), v2 = 87,4% (5393/6167), vẫn chênh 4,0 điểm. | Đội mô hình chỉ nên quy suy giảm cho nhãn khi so cùng hộp, cùng frame giữa hai bản và chỉ ra được hộp nhãn sai cụ thể. |

Giới hạn: nhóm không có nhãn chuẩn. Ngưỡng 8 điểm, 30 m và trọng số 2 cho class 4–5 do nhóm chọn. Bảng nguyên nhân trong mẫu 40 episode chỉ mô tả mẫu v2, không ước lượng được tỉ lệ trên tổng 1009 episode.
