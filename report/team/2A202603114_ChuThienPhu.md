# Báo cáo cá nhân · Day 28

- MSSV: 2A202603114
- Họ và tên: Chu Thiên Phú
- Mã nhóm và vai trò: N036 · P4 Trưởng báo cáo

## Việc đã thực hiện

- **T1–T2:** dựng 5 slide (`ket-qua/present.pdf`), viết giả thuyết và giao thức cho slide 1–2. Chạy `evalkit` cho v1 và v2: số của nhóm khớp số công bố (recall 5683/6816 → 5438/6816, IDSW 49 → 94).
- **T3:** làm lát khoảng cách và gửi Hân ghép vào `ket-qua/slices.md`. 171/245 TP mất nằm ở dải 10–30 m. Dải ≥ 50 m gần như không đổi (74,5% → 74,4%).
- **T4:** phân loại episode 25–32 trong mẫu `N036`, gửi Việt Anh ghép vào `ket-qua/triage.json`. Bản chốt của nhóm giữ mã của mình ở 5/8 episode. Hai episode `miss` có 0 điểm được đổi từ LBL sang SNS. Ở một episode `cls` có cả nhãn trùng lẫn dự đoán trùng, mình gán MDL lúc đầu. Sau khi Việt Anh đề xuất LBL, mình đo thêm và đề xuất PRC. Việt Anh chốt MDL.
- **T5:** viết mục "Suy giảm recall và phân loại nguyên nhân" trong `report/team/group_report.md`, so cùng hộp nhãn và cùng frame giữa v1 và v2.
- **T6:** viết bảng phát hiện, phần recall có trọng số, `ket-qua/decision.md` và slide 5. Điền số chốt vào báo cáo và slide 4:
  - Bảng nguyên nhân: MDL 21, LBL 8, SNS 6, PRC 5 trên 40 episode.
  - Sửa nhãn: 30 thao tác, xóa 58 hộp, sửa class 19 hộp, sửa kích thước 36 hộp.
  - 531 hộp 0 điểm còn cần rà.
  - Mình áp lần lượt từng dòng `fixes.csv` để kiểm số hộp trước khi ghi. Thêm phát hiện 31 cặp nhãn trùng (nghi PRC).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** đội mô hình cho rằng suy giảm do nhãn. Nhóm so từng hộp nhãn giữa hai bản: v2 làm mất 245 hộp mà v1 khớp được, không khớp thêm hộp nào, và 210/245 hộp mất là class 5 (recall 84,5% → 44,3%, n = 522). Bỏ cả 649 hộp nhãn 0 điểm ra, v1 vẫn hơn v2 4,0 điểm (5637/6167 so với 5393/6167). Vậy lỗi nhãn không giải thích được phần chênh lệch.
- **Cách kiểm:** các tỉ lệ đều ghi tử số và mẫu số. Mình kiểm tổng các nhóm bằng đúng 6816 hộp và 245 TP chênh lệch. Thành viên khác chỉ ra mình bỏ sót class 5 và lệch frame ở seq03. Phong soát độc lập và phát hiện mình gọi 625 là tổng hộp 0 điểm, trong khi tổng đúng là 649. Mình đo lại từng điểm trước khi sửa. Riêng số hộp khớp ở f+1 là 110 với v1 và 109 với v2, nên báo cáo ghi cả hai.
- **Điều đã học:**
  - Lỗi nhãn chung cho cả hai bản làm giảm recall tuyệt đối nhưng không gây ra chênh lệch giữa hai bản. Muốn quy chênh lệch cho nguyên nhân nào thì phải so cùng hộp, cùng frame. Một chỉ số gộp (−3,6 điểm) che mất việc suy giảm dồn vào một class.
  - Một giả thuyết phải được thử bằng phép đo có thể bác bỏ nó. Mình từng cho rằng một nhãn trùng gây ra lỗi `cls`. Bỏ nhãn đó rồi ghép lại thì lỗi vẫn còn, nên mình rút lại kết luận đó.
  - Chính mình cũng đếm sai một lần (14/31 thay vì 27/31 cặp có dự đoán trùng), vì đặt điều kiện quá chặt.
- **Dùng AI:** coach cho phép. Mình dùng Claude Code viết và chạy script đo; số tổng hợp và số đo của 8 episode mình phân loại có đi qua Claude. Mình kiểm lại bằng evalkit.
