# Báo cáo cá nhân · Day 28

- MSSV: 2A202603280
- Họ và tên: Trần Anh Tùng
- Mã nhóm và vai trò: N036 · P5 Điều phối

## Việc đã thực hiện

- **T1:** soát `TEAM.md` theo `SUBMISSION.md` và `RULES.md`. Mã `N036` đúng định dạng, mọi tệp nộp đều có người giữ. Báo nhóm rằng repo đang để public, trong khi `SUBMISSION.md` yêu cầu repo private và chỉ cấp quyền đọc cho coach.
- **T3:** làm lát theo vị trí trong sequence và quanh khoảng đứt dữ liệu, đã được ghép vào `ket-qua/slices.md`. Recall v2 giảm dần từ đầu đến cuối sequence: 83,8% (2310/2758) ở frame 0–19, 74,6% (1406/1884) ở frame 40–59. Vùng 2 frame mỗi bên khoảng đứt mất 45/1077 hộp. Đối chiếu với `evalkit/episodes.py` cho thấy hai cách ghi vùng khoảng đứt trong nhóm ("±1 frame" và "2 frame mỗi bên") chỉ cùng một tập 1077 hộp. Nhóm thống nhất dùng cách ghi thứ hai.
- **T4:** phân loại 8 episode số 33–40 trong mẫu `N036`, tất cả thuộc `sequence_05`: LBL 4, MDL 3, SNS 1. Việt Anh đã ghép đủ 8 mục, giữ nguyên mã và bằng chứng, vào `ket-qua/triage.json`. Phản biện chéo 8 episode của Hân. Trả lời hai câu hỏi Việt Anh đặt ra cho episode 34 và 35: hai ID nhãn có cùng có mặt trong một frame không, và lần đổi ID có vắt qua khoảng đứt không.
- **T5:** chuyển cho Phong các ứng viên sửa nhãn có bằng chứng LiDAR: xóa hộp ma L1223 ở `sequence_05` (0 điểm suốt 5/5 frame, đã có trong `fixes.csv`), xóa nhãn trùng L1459 ở frame 33, tráo lại ID L1423/L1427 từ frame 33.
- **T6:** soát lại từng con số trong bản báo cáo nhóm và slide 1–3 của Phú: tổng các nhóm hộp bằng 6816, tổng hộp mất bằng 245, các tỉ lệ đều khớp. Báo Phú hai chỗ cần sửa: so sánh vùng khoảng đứt chưa cùng điều kiện số điểm, và slide 2 trích một tuyên bố mà đội mô hình không hề đưa ra.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** v2 co chiều dài hộp class 3 một cách có hệ thống. Trên cả 5 sequence, 125/125 hộp class 3 đã khớp của v2 có tỉ lệ dài dự đoán / dài nhãn dưới 0,75 (trung vị 0,62). v1 có trung vị 1,00, và các class 1, 2, 4, 5 ở cả hai bản đều có trung vị 1,00. Ca rõ nhất là `05-size-L1364-26`: nhãn ổn định (dài 9,76 và 10,00 m, 289 và 127 điểm), v1 dài 10,09 và 10,03 m, còn v2 chỉ dài 6,26 và 6,22 m. Lỗi này không làm giảm recall class 3 ở ngưỡng IoU 0,3 (125/155 ở cả hai bản), nên chỉ lộ ra khi xét episode `size`.
- **Cách kiểm:**
  - Với từng episode, lần theo track qua mọi frame ở cả v1 và v2: số điểm LiDAR, khoảng cách, ID dự đoán khớp, IoU, kích thước, và IoU giữa các hộp nhãn trong cùng frame.
  - Với lỗi size, tính tỉ lệ dài theo từng class trên toàn bộ hộp đã khớp của 5 sequence, để biết đây là lỗi riêng một track hay lỗi có hệ thống.
  - Với hộp 0 điểm (L1223), kiểm đường ngắm từ xe tới hộp để loại khả năng bị che khuất. Ở frame 11 và 13 không có vật chắn, trong khi các hộp cách 15–25 m cùng sequence có trung vị 263 điểm.
  - Với episode 34, so quỹ đạo: hai track nhãn nhảy ngang 3,8 và 4,1 m trong một frame, còn hai dự đoán vẫn giữ làn. Lần đổi ID xảy ra giữa hai frame cách nhau 999 ms, không có khoảng đứt nào xen giữa.
- **Điều đã học:**
  - Một episode `id` có thể do nhãn gây ra, chứ không phải do tracker. Ở frame 33 của `sequence_05`, v1 và v2 cùng đổi ID y hệt nhau, vì nhãn tráo ID giữa hai làn và có một hộp nhãn trùng. Thấy v1 cũng lỗi giống hệt là dấu hiệu nên xét nhãn trước.
  - Cờ `near_gap` chỉ là gợi ý. Episode 35 bật cờ vì frame 34 nằm trong cửa sổ 2 frame trước khoảng đứt, nhưng lần đổi ID xảy ra cách khoảng đứt 3 frame và được giải thích trọn bằng nhãn trùng.
  - Không phải suy giảm nào của mô hình cũng hiện ra trong recall. Lỗi co chiều dài class 3 chỉ thấy được khi đo kích thước hộp.
- **Dùng AI:** coach đã cho phép. Tôi dùng Claude để viết script lần track và đo tỉ lệ kích thước bằng `evalkit`, soạn nháp bằng chứng cho 8 episode và báo cáo này. Mọi con số đều lấy từ kết quả chạy trên gói dữ liệu. Tôi mở lại từng episode trong `error_triage.html` để xem BEV trước khi gửi mã cho Việt Anh.
