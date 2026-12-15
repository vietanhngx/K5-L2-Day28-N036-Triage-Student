# Báo cáo cá nhân · Day 28

- MSSV: 2A202603119
- Họ và tên: Nguyễn Thanh Phong
- Mã nhóm và vai trò: N036 · P3 Trưởng sửa nhãn

## Việc đã thực hiện

- **T1:** kiểm gói bằng `python check_setup.py` (kết quả “Sẵn sàng.”), mở `error_triage.html` và kiểm bảng sửa nhãn.
- **T2:** đối chiếu độc lập số đo với báo cáo đội mô hình. Các số đếm TP, hộp nhãn, hộp dự đoán, IDSW và Frag đều khớp ở 5 sequence và bản gộp cho cả v1/v2 (60/60 ô). Recall gộp là 5683/6816 (83,4%) → 5438/6816 (79,8%); IDSW 49 → 94. Kết quả chung nằm trong `ket-qua/metrics_repro.md`.
- **T3:** cắt recall theo số điểm LiDAR trong hộp nhãn và chuyển số cho Hân ghép vào `ket-qua/slices.md`. Với hộp dưới 8 điểm: 73/888 → 71/888; với hộp ít nhất 50 điểm: 3247/3372 → 3120/3372. Suy giảm của v2 vẫn có ở nhóm nhiều điểm, nên số điểm thưa không đủ giải thích chênh lệch.
- **T4:** xem BEV và phân loại 8 episode số 17–24 trong mẫu N036: MDL 4, PRC 2, SNS 1, LBL 1. Mỗi mục có bằng chứng số trong bản bàn giao cho Việt Anh để hợp nhất vào `ket-qua/triage.json`. Tôi rà chéo thêm 8 episode số 25–32 của Phú; sau đối chiếu, mã MDL ở mục 25 hợp với lỗi tracker không nối lại ID sau 4 frame mất quan sát. Episode LBL ở phần tôi là trường hợp nghi nhãn thiếu; định dạng `fixes.csv` không có thao tác thêm nhãn, nên chỉ ghi khuyến nghị.
- **T5:** phụ trách `ket-qua/fixes.csv`, chuẩn bị các thao tác xóa hộp rỗng, xóa nhãn trùng và sửa cặp ID nhãn tráo làn; nhóm hoàn thiện bản chốt **30 thao tác**: 12 xóa, 5 tách, 4 gộp, 3 sửa class, 6 sửa kích thước. Các thao tác xóa tác động **58 hộp** (40 hộp 0 điểm LiDAR, 18 hộp trùng); sửa class tác động 19 hộp và sửa kích thước tác động 36 hộp. Không xóa nhãn ở đoạn lệch đồng bộ sequence_03 f22–30 vì cần căn lại timestamp cho toàn đoạn.
- **T6:** chuyển căn cứ sửa nhãn cho Phú đưa vào báo cáo nhóm và kiểm lại bản `fixes.csv` đã gắn tag `fixes-d28`: 30 thao tác, không có dòng sai cấu trúc; riêng các thao tác xóa tác động 58 hộp. Chưa có điểm chấm lại từ coach nên chưa ghi mức chất lượng nhãn được khôi phục.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** trong mức giảm ròng 245 TP từ v1 sang v2, lát dưới 8 điểm chỉ mất 2 TP (73 → 71), còn lát ít nhất 50 điểm mất 127 TP (3247 → 3120). Vì vậy phải xét từng nguyên nhân thay vì quy toàn bộ suy giảm cho cảm biến hoặc nhãn.
- **Cách kiểm:** dùng cùng tập hộp nhãn và ngưỡng BEV IoU 0,3 cho hai bản; cộng tử số/mẫu số trước khi chia. Với hộp xóa vì 0 điểm, kiểm LiDAR, dự đoán hai bản và BEV lân cận; với nhãn trùng, so IoU BEV và điểm LiDAR nằm trong cả hai hộp. Kiểm tuần tự `split`/`merge` để ID mới 30012 và 30013 theo đúng hai làn. Script kiểm bản cuối báo 30 thao tác, 0 dòng sai cấu trúc; phép đếm độc lập cho ra 58 hộp xóa, 19 hộp sửa class và 36 hộp sửa kích thước.
- **Điều đã học:** một episode `miss` không tự chứng minh nhãn sai: track có nhiều điểm mà v1 khớp, v2 bỏ sót gợi ý lỗi mô hình; nhiều track cùng mất khớp sau một khoảng đứt gợi ý lỗi đồng bộ; còn hộp không có điểm phải kiểm BEV vùng xung quanh trước khi quyết định xóa. Sửa nhãn chỉ nhằm cải thiện nhãn, không nhằm tăng điểm khớp của v2.
- **Dùng AI:** coach cho phép AI hỗ trợ xem BEV và đối chiếu số. Tôi kiểm các gợi ý sửa bằng `evalkit`, số điểm LiDAR, ảnh BEV cục bộ và phép kiểm tuần tự trên `fixes.csv`. Không coi dự đoán v2 hoặc gợi ý AI là căn cứ duy nhất để đổi nhãn.
