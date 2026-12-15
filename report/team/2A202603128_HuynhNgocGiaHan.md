# Báo cáo cá nhân · Day 28

- MSSV: 2A202603128
- Họ và tên: Huỳnh Ngọc Gia Hân
- Mã nhóm và vai trò: N036 · P1 Trưởng đánh giá

## Việc đã thực hiện

- **T1:** chạy `check_setup.py` và chạy thử `sequence_01`.
- **T2:** chạy `evalkit` cho v1 và v2 theo giao thức công bố, rồi đổi từng yếu tố (`--iou 0.5`, `--consecutive-idsw`). Ghi kết quả gộp và từng sequence vào `ket-qua/metrics_repro.md`. Tám số gộp khớp số công bố: recall 83,4% (5683/6816) → 79,8% (5438/6816), precision 96,8% (5683/5869) → 95,9% (5438/5673), IDSW 49 → 94, Frag 207 → 225.
- **T3:** làm lát class 1–5, rồi ghép lát khoảng cách (Phú), lát số điểm LiDAR (Phong), lát vị trí trong sequence và khoảng đứt (Tùng), đoạn nhiều track cùng lỗi (Việt Anh) vào `ket-qua/slices.md`. Phát hiện chính: class 5 chỉ có 522/6816 hộp nhãn nhưng chiếm 210/245 hộp v2 làm mất. Recall class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522).
- **T4:** phân loại episode 1–8 trong mẫu `N036`, rồi gửi phần của mình cho Việt Anh ghép vào `ket-qua/triage.json`. Phản biện chéo  episode của Việt Anh. 
- **T5:** tính recall có trọng số theo class (class 4–5 trọng số 2, class 1–3 trọng số 1), dùng cùng một bộ trọng số cho v1 và v2: v1 = 83,5% (7231/8658), v2 = 78,1% (6762/8658). Chênh lệch tăng từ 3,6 điểm lên 5,4 điểm. Kết quả nằm trong `report/team/group_report.md`.
- **T6:** soát các số trong báo cáo nhóm, `decision.md` và slide, đối chiếu với `metrics_repro.md` và `slices.md`. Báo Phú sửa các chỗ lệch. 
- **T7:** trình bày slide 2–3 (tái lập số liệu và cắt lát).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** suy giảm v1 → v2 dồn gần hết vào class 5, và không phải do dữ liệu khó. Với hộp class 5 có ít nhất 8 điểm LiDAR và cách xe dưới 30 m, recall giảm từ 95,0% (207/218) xuống 24,8% (54/218). Ở cùng điều kiện, class 1 chỉ giảm từ 96,7% (1778/1838) xuống 96,0% (1764/1838).
- **Cách kiểm:**
  - Cộng tử số và mẫu số của 5 sequence, ra đúng các số gộp (6816 hộp nhãn, TP 5683/5438, IDSW 49/94, Frag 207/225).
  - Với mỗi nhóm lát, kiểm số hộp cộng lại bằng 6816 và số hộp mất cộng lại bằng 245.
  - So từng hộp nhãn giữa hai bản: v2 bỏ sót 245 hộp mà v1 khớp và không khớp thêm hộp nào. 245/6816 bằng đúng 3,6 điểm suy giảm.
  - Đổi ngưỡng IoU sang 0,5 thì v2 vẫn kém v1 3,5 điểm, nên kết luận không phụ thuộc vào ngưỡng.
- **Điều đã học:**
  - Một chỉ số gộp (−3,6 điểm) che mất việc suy giảm tập trung vào một class. Cắt theo class và đặt một lát đối chứng cùng điều kiện mới tách được "dữ liệu khó" khỏi "mô hình kém".
  - Lỗi chung cho cả hai bản, như nhãn lệch 1 frame ở `sequence_03` frame 22–30 (recall 7,6% ở cả hai bản), hạ recall tuyệt đối nhưng không giải thích được chênh lệch giữa hai bản.
  - IDSW phụ thuộc nhiều vào cách đếm (49 → 94, hoặc 27 → 51 nếu chỉ đếm ở frame liền kề), nên phải ghi rõ định nghĩa đi kèm số.
- **Dùng AI:** coach đã cho phép. Mỗi con số mình đều đối chiếu lại với kết quả chạy `evalkit` trước khi ghi.
