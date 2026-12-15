# Báo cáo cá nhân · Day 28

- MSSV: 2A202603114
- Họ và tên: Chu Thiên Phú
- Mã nhóm và vai trò: N036 · P4 Trưởng báo cáo

## Việc đã thực hiện

- **T1–T2:** dựng 5 slide (`ket-qua/present.pdf`), viết giả thuyết và giao thức cho slide 1–2. Chạy `evalkit` cho v1 và v2: số của nhóm khớp số công bố (recall 5683/6816 → 5438/6816, IDSW 49 → 94).
- **T3:** làm lát khoảng cách và gửi Hân ghép vào `ket-qua/slices.md`. 171/245 TP mất nằm ở dải 10–30 m. Dải ≥ 50 m gần như không đổi (74,5% → 74,4%).
- **T4:** phân loại episode 25–32 trong mẫu `N036`, gửi phần của mình cho Việt Anh ghép vào `ket-qua/triage.json`.
- **T5:** viết mục "Suy giảm recall và phân loại nguyên nhân" trong `report/team/group_report.md`, so cùng hộp nhãn và cùng frame giữa v1 và v2.
- **T6:** viết bảng phát hiện, phần recall có trọng số, `ket-qua/decision.md` và slide 5.

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** đội mô hình cho rằng suy giảm do nhãn. Nhóm so từng hộp nhãn giữa hai bản: v2 làm mất 245 hộp mà v1 khớp được, không khớp thêm hộp nào, và 210/245 hộp mất là class 5 (recall 84,5% → 44,3%, n = 522). Bỏ 625 hộp nhãn 0 điểm ra, v1 vẫn hơn v2 3,9 điểm (5638/6191 so với 5394/6191). Vậy lỗi nhãn không giải thích được phần chênh lệch.
- **Cách kiểm:** các tỉ lệ đều ghi tử số và mẫu số. Mình kiểm tổng các nhóm bằng đúng 6816 hộp và 245 TP chênh lệch. Thành viên khác chỉ ra mình bỏ sót class 5 và lệch frame ở seq03; mình đo lại hai điểm này trước khi đưa vào báo cáo.
- **Điều đã học:** lỗi nhãn chung cho cả hai bản làm giảm recall tuyệt đối nhưng không gây ra chênh lệch giữa hai bản. Muốn quy chênh lệch cho nguyên nhân nào thì phải so cùng hộp, cùng frame. Một chỉ số gộp (−3,6 điểm) che mất việc suy giảm dồn vào một class.
- **Dùng AI:** coach đã cho phép. Mình dùng Claude Code để viết và chạy script đo trên máy. Gói dữ liệu không được tải lên, nhưng kết quả đo (số tổng hợp, và số đo của 8 episode mình phân loại) có đi qua Claude. Mỗi con số mình đều chạy lại `evalkit` và kiểm tổng trước khi ghi.
