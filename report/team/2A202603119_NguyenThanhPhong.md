# Báo cáo cá nhân · Day 28

- MSSV: 2A202603119
- Họ và tên: Nguyễn Thanh Phong
- Mã nhóm và vai trò: N036 · P3 Trưởng sửa nhãn

## Việc đã thực hiện

- **T1:** kiểm gói bằng `python check_setup.py` (kết quả “Sẵn sàng.”), mở `error_triage.html` và kiểm bảng sửa nhãn.
- **T2:** đối chiếu độc lập số đo với báo cáo đội mô hình. Các số đếm TP, hộp nhãn, hộp dự đoán, IDSW và Frag đều khớp ở 5 sequence và bản gộp cho cả v1/v2 (60/60 ô). Recall gộp là 5683/6816 (83,4%) → 5438/6816 (79,8%); IDSW 49 → 94. Kết quả chung nằm trong `ket-qua/metrics_repro.md`.
- **T3:** cắt recall theo số điểm LiDAR trong hộp nhãn và chuyển số cho Hân ghép vào `ket-qua/slices.md`. Với hộp dưới 8 điểm: 73/888 → 71/888; với hộp ít nhất 50 điểm: 3247/3372 → 3120/3372. Suy giảm của v2 vẫn có ở nhóm nhiều điểm, nên số điểm thưa không đủ giải thích chênh lệch.
- **T4:** xem BEV và phân loại 8 episode số 17–24 trong mẫu N036: MDL 4, PRC 2, SNS 1, LBL 1. Mỗi mục có bằng chứng số trong bản bàn giao cục bộ cho Việt Anh để hợp nhất vào `ket-qua/triage.json`. Episode LBL là trường hợp nghi nhãn thiếu; bộ thao tác `fixes.csv` không có lệnh thêm nhãn, nên cần ghi khuyến nghị thay vì tạo một dòng sửa không hợp lệ.
- **T5:** lập `ket-qua/fixes.csv` gồm 7 thao tác `delete_label` trên 7 track nhãn, tổng cộng 35 hộp. Cả 35 hộp đều có 0 điểm LiDAR và không khớp ở cả v1/v2; BEV cho thấy vùng xung quanh vẫn có dữ liệu. Kiểm lần lượt 7/7 dòng: không lỗi định dạng hoặc tham chiếu track. Không xóa các hộp ở đoạn lệch đồng bộ frame của sequence_03, vì đoạn đó cần sửa quy trình theo toàn đoạn.
- **T6:** chuẩn bị căn cứ tổng hợp cho mục “Căn cứ sửa nhãn” của `report/team/group_report.md`: 7 track/35 hộp không có điểm, 7 thao tác hợp lệ; chưa có điểm chấm lại từ coach nên chưa thể ghi mức chất lượng nhãn được khôi phục.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** trong mức giảm ròng 245 TP từ v1 sang v2, lát dưới 8 điểm chỉ mất 2 TP (73 → 71), còn lát ít nhất 50 điểm mất 127 TP (3247 → 3120). Vì vậy phải xét từng nguyên nhân thay vì quy toàn bộ suy giảm cho cảm biến hoặc nhãn.
- **Cách kiểm:** dùng cùng tập hộp nhãn và cùng ngưỡng BEV IoU 0,3 cho hai bản; cộng tử số/mẫu số trước khi chia. Với từng thao tác xóa, kiểm đủ 5 frame, 0 điểm LiDAR/hộp, không có cặp khớp ở cả hai bản, rồi xem BEV ở các frame lân cận. Script kiểm định dạng báo 7 thao tác và 0 dòng lỗi. Giữ 8 kết luận episode kèm số đo để Việt Anh hợp nhất và phản biện.
- **Điều đã học:** một episode `miss` không tự chứng minh nhãn sai: track có nhiều điểm mà v1 khớp, v2 bỏ sót gợi ý lỗi mô hình; nhiều track cùng mất khớp sau một khoảng đứt gợi ý lỗi đồng bộ; còn hộp không có điểm phải kiểm BEV vùng xung quanh trước khi quyết định xóa. Sửa nhãn chỉ nhằm cải thiện nhãn, không nhằm tăng điểm khớp của v2.
- **Dùng AI:** coach cho phép AI hỗ trợ xem BEV và đối chiếu số. Tôi kiểm các gợi ý sửa bằng `evalkit`, số điểm LiDAR, ảnh BEV cục bộ và phép kiểm tuần tự trên `fixes.csv`. Không coi dự đoán v2 hoặc gợi ý AI là căn cứ duy nhất để đổi nhãn.
