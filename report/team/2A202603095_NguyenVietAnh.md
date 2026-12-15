# Báo cáo cá nhân · Day 28

- MSSV: 2A202603095
- Họ và tên: Nguyễn Việt Anh
- Mã nhóm và vai trò: N036 · P2, Trưởng phân loại và trưởng nhóm

## Việc đã thực hiện

- **T1:** lập phân công trong `TEAM.md`, chốt mã `N036`, lấy mẫu cố định `ket-qua/sample40.json` (id 14, miss 12, cls 5, size 5, fp 4; tổng 1009 episode).
- **T2:** tái lập số của v1 và v2, rồi đổi từng yếu tố của giao thức (`--iou 0.5`, `--consecutive-idsw`). Đưa bản đầu của `ket-qua/metrics_repro.md` lên repo.
- **T3:** tìm đoạn nhiều track cùng lỗi, so vùng gần khoảng đứt với phần còn lại, thử lệch frame. Đưa bản đầu của `ket-qua/slices.md` lên repo để cả nhóm soát.
- **T4:** phân loại episode 9–16: MDL 4, PRC 3, LBL 1. Mã ban đầu do script gán theo ngưỡng số đo, tôi xem lại trên `error_triage.html`. Tôi từng đổi episode `size` sang LBL, rồi đổi lại MDL khi Phong và Tùng chỉ ra v2 co ngắn hộp class 3 có hệ thống. Ghép phần của 5 người thành `ket-qua/triage.json`, đủ 40/40.
- **T5:** kiểm bản đầu `ket-qua/fixes.csv` của Phong: 7 thao tác xóa track, cả 35 hộp có 0 điểm LiDAR và không khớp ở cả hai bản. Sau đó quét toàn bộ nhãn, tìm thêm track tráo hoặc gộp ID, sai class, phình kích thước và hộp ma, rồi đề xuất 15 thao tác bổ sung. Phong duyệt, nhóm chốt 30 thao tác và tôi gắn tag `fixes-d28`.
- **T6:** soát và merge PR #1 đến #6 của Phú (báo cáo nhóm, `decision.md`, slide). Ở PR #1, tìm ra số hộp nhãn 0 điểm phải là 649 thay vì 625, và số hộp cần rà là 571 thay vì 547.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm: `sequence_03` frame 22–30 nhiều khả năng lệch một frame giữa nhãn và dự đoán (PRC).** Đoạn này có 109/118 hộp nhãn bị bỏ sót, cùng các hộp đó ở cả v1 và v2. Hai phép thử trên v2 cho cùng kết quả:

| Phép thử | Cùng frame | Dự đoán ở f+1 |
| --- | --- | --- |
| Số hộp nhãn khớp, IoU ≥ 0,3 | 9/118 | 109/118 |
| Trung vị khoảng cách tới tâm dự đoán gần nhất | 7,23 m | 0,18 m |

Ở đoạn đối chứng frame 3–18 cùng sequence, dịch như vậy lại làm số hộp khớp giảm từ 343 xuống 141 trên 388. Phép thử chưa cho biết bên nào lệch; muốn biết, cần đối chiếu hộp nhãn với điểm LiDAR ở frame f và f+1.

**Suy giảm của v2 dồn vào class 5.** So cùng từng hộp nhãn, v2 bỏ sót 245 hộp mà v1 khớp và không khớp thêm hộp nào. 210/245 hộp đó là class 5. Với hộp class 5 có ít nhất 8 điểm và cách dưới 30 m, recall vẫn giảm từ 95,0% (207/218) xuống 24,8% (54/218), nên điểm thưa hay khoảng cách không giải thích được.

**Giả thuyết không được số liệu ủng hộ.** Tôi kiểm xem lỗi có dồn quanh khoảng đứt dữ liệu không. Với hộp có ít nhất 8 điểm, recall v2 gần khoảng đứt và ở phần còn lại đều là 90,5% (918/1014 và 4449/4914).

**Đối chiếu trong nhóm.** Phong tính độc lập các số T2 và khớp 60/60 ô. Phú so từng hộp và cũng ra 245 hộp mất, 210 hộp thuộc class 5.

**Điều đã học:**

- Một đoạn lỗi rất nặng chưa chắc giải thích được chênh lệch giữa hai bản. Đoạn lệch frame làm v1 và v2 mất cùng số hộp, nên không góp vào 3,6 điểm suy giảm. Phải so cùng hộp, cùng frame trước khi quy nguyên nhân.
- Cùng một loại lỗi có thể có nguyên nhân khác nhau. Một `fp` nhiều điểm, có ở cả hai bản, trông giống thiếu nhãn (LBL); nếu nằm trong đoạn lệch frame thì nhãn vẫn có, chỉ ở sai frame (PRC).

## Công cụ AI

Tôi dùng Claude để lập phân công, viết và chạy script cho T2–T4, kiểm `fixes.csv` và PR #1, soạn nháp `metrics_repro.md`, `slices.md` và báo cáo này. Coach cho phép dùng AI hỗ trợ.

Kết quả được các thành viên kiểm lại: Phong tính độc lập các số T2 và khớp 60/60 ô, Phú so lại từng hộp và cũng ra 245 hộp mất, Hân soát chéo cả 8 episode 9–16, Phong duyệt 15 thao tác bổ sung trước khi gắn tag.
