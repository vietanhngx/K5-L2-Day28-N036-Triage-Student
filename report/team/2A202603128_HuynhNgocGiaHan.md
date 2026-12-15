# Báo cáo cá nhân · Day 28

- MSSV: 2A202603128
- Họ và tên: Huỳnh Ngọc Gia Hân
- Mã nhóm và vai trò: N036 · P1 Trưởng đánh giá

## Việc đã thực hiện

- **T1** — chạy `check_setup.py` và chạy thử `sequence_01`.
- **T2** — Mình chạy độc lập `evalkit` cho v1 và v2 trên từng sequence và kiểm số gộp. Kết quả khớp với bản đầu của [metrics_repro.md](../../ket-qua/metrics_repro.md) do Việt Anh đưa lên repo. Mình cũng chạy lại hai phép thử Việt Anh ghi trong bản đó, với IoU 0,5 và với cách đếm IDSW chỉ ở frame liền kề. Phong đối chiếu độc lập và xác nhận khớp 60/60 ô số đếm.
- **T3** — Mình tính recall theo class 1–5 và ghép các lát vào [slices.md](../../ket-qua/slices.md), bản đầu do Việt Anh đưa lên repo. Phú gửi lát khoảng cách, Phong gửi lát số điểm LiDAR, Tùng làm lát vị trí trong sequence và quanh khoảng đứt, Việt Anh phân tích đoạn nhiều track cùng lỗi và thử lệch frame. Class 5 chiếm 522/6816 hộp nhãn và 210/245 hộp v2 làm mất. Recall class 5 giảm từ 84,5% (441/522) xuống 44,3% (231/522).
- **T4** — Mình gửi Việt Anh phần phân loại episode 1–8 của mẫu `N036` gồm 4 MDL, 2 LBL và 2 SNS. Bản chốt [triage.json](../../ket-qua/triage.json) giữ nguyên mã và bằng chứng của cả 8/8 mục. Tùng phản biện 8 episode của mình, còn mình soát 8 episode của Việt Anh (mục 9–16). Với `02-size-L1140-4`, mình tạm đề xuất LBL. Việt Anh đối chiếu tỉ lệ trung vị chiều dài hộp dự đoán so với hộp nhãn trên 9 frame, được 0,99 ở v1 và 0,61 ở v2, rồi chốt MDL vì v2 dự đoán hộp ngắn hơn rõ rệt.
- **T5** — Mình kiểm lại tử số và mẫu số của phần recall có trọng số do Phú viết trong [báo cáo nhóm](group_report.md). Với trọng số 2 cho class 4–5 và 1 cho class 1–3, mình đối chiếu được 7231/8658 (83,5%) ở v1 và 6762/8658 (78,1%) ở v2. Mức giảm là 5,4 điểm phần trăm, so với 3,6 điểm ở recall thường.
- **T6** — Mình soát số trong [báo cáo nhóm](group_report.md), [bản quyết định](../../ket-qua/decision.md) và [5 slide](../../ket-qua/present.pdf). Mình đối chiếu bảng chỉ số, các lát, mẫu 40 episode và số thao tác sửa nhãn với dữ liệu của nhóm. Mình kiểm lại lát gần xe, đủ điểm và ngoài vùng khoảng đứt. Trong 147 hộp v2 làm mất ở lát này, 125 thuộc class 5 và 22 thuộc các class khác.
- **T7** — trình bày slide 2–3 (tái lập số liệu và cắt lát).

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
- **Dùng AI** — coach cho phép. Mình dùng Claude Code để dự thảo bằng chứng triage, soát phần của Việt Anh, đối chiếu số trong báo cáo với slide và soạn nháp báo cáo này. Số tổng hợp và số đo của 16 episode (8 mình phân loại, 8 mình soát) có đi qua Claude. Mình kiểm lại bằng `evalkit` và các bảng của nhóm.
