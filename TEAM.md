# Thành viên và phân công · Day 28

- Tên nhóm: N036
- Mã nhóm dùng cho evalkit và giao diện: `N036`

| Họ và tên | MSSV | Vai trò | Phần việc |
| --- | --- | --- | --- |
| Huỳnh Ngọc Gia Hân | 2A202603128 | P1 · Trưởng đánh giá | `ket-qua/metrics_repro.md`, `ket-qua/slices.md`; tính recall có trọng số theo class |
| Nguyễn Việt Anh | 2A202603095 | P2 · Trưởng phân loại, trưởng nhóm | `ket-qua/triage.json`, `ket-qua/sample40.json`; commit và push tag `fixes-d28`, `nop-d28` |
| Nguyễn Thanh Phong | 2A202603119 | P3 · Trưởng sửa nhãn | `ket-qua/fixes.csv`; viết phần "Căn cứ sửa nhãn" rồi gửi Phú đưa vào báo cáo nhóm |
| Chu Thiên Phú | 2A202603114 | P4 · Trưởng báo cáo | `report/team/group_report.md`, `ket-qua/decision.md`, `ket-qua/present.pdf` |
| Trần Anh Tùng | 2A202603280 | P5 · Điều phối | `TEAM.md`; giữ giờ, soát tệp và bảo mật trước mỗi commit; `ket-qua/cvat_features.md` (nâng cao) |

Mỗi tệp chỉ người giữ được sửa. Ngoài phần trên, mỗi người tự viết `report/team/<MSSV>_<HoTen>.md`, gửi exit ticket và nộp URL repo lên LMS.

| Mã | Vai trò | Dẫn chặng | Việc chính |
| --- | --- | --- | --- |
| P1 | Trưởng đánh giá | T2–T3 (10–45′) | Chạy `evalkit`, giữ `metrics_repro.md` và `slices.md`; mọi số đều có tử số và mẫu số |
| P2 | Trưởng phân loại | T4 (45–90′) | Giữ `triage.json`; mỗi nguyên nhân gốc có bằng chứng bằng số |
| P3 | Trưởng sửa nhãn | T5 (90–110′) | Giữ `fixes.csv`; mỗi thao tác sửa có bằng chứng LiDAR ghi kèm |
| P4 | Trưởng báo cáo | T6 (110–135′) | Giữ `report/team/group_report.md`, `decision.md`, `present.pdf` |
| P5 | Điều phối | cả buổi | Giữ giờ, kiểm mốc nộp và tag, giữ quy tắc bảo mật dữ liệu |

Trưởng đánh giá dẫn cả T2 và T3. Nhóm 5 người có Điều phối riêng. Nhóm 4 người giao Trưởng sửa nhãn kiêm Điều phối. Ở T4, chia 40 episode cho cả nhóm và phản biện chéo ít nhất 5 episode của người khác mỗi người.

Điền tệp này trước phút 10. Dùng mã nhóm 2–24 ký tự gồm chữ in hoa không dấu, số, dấu - hoặc _. Giữ nguyên mã đến lúc nộp. Từng thành viên ghi phần đóng góp và điều đã học vào [mẫu báo cáo cá nhân](templates/individual_report.md).

## Việc theo chặng

| Phút | Hân (P1) | Việt Anh (P2) | Phong (P3) | Phú (P4) | Tùng (P5) |
| --- | --- | --- | --- | --- | --- |
| 0–10 · T1 | Chạy `check_setup.py`, chạy thử `sequence_01` | Chốt mã `N036`, chạy `--sample N036` | Mở `error_triage.html`, thử bảng sửa nhãn | Dựng khung 5 slide | Soát `TEAM.md`, kiểm quyền đọc của coach |
| 10–30 · T2 | Chạy v1 và v2, gộp và từng sequence; điền bảng | Thử `--iou 0.5` và `--consecutive-idsw` để giải thích chênh lệch | Đối chiếu độc lập các số Hân điền | Viết giả thuyết và giao thức cho slide 1–2 | Ghi vị trí khoảng đứt của sequence 02–05 |
| 30–45 · T3 | Lát class 1–5; ghép `slices.md` | Tìm đoạn nhiều track cùng lỗi | Lát số điểm LiDAR | Lát khoảng cách | Lát đầu/giữa/cuối và gần khoảng đứt |
| 45–90 · T4 | Episode 1–8 | Episode 9–16; ghép bản nhóm | Episode 17–24 | Episode 25–32 | Episode 33–40 |
| 90–110 · T5 | Tính recall có trọng số cho v1 và v2 | Đưa Phong danh sách LBL chắc chắn; commit, tag `fixes-d28` | Lập `fixes.csv`, tối đa 30 thao tác | Viết phần suy giảm recall và bảng nguyên nhân | Soát căn cứ LiDAR của từng thao tác, soát ID sau khi tách hoặc gộp |
| 110–135 · T6 | Soát mọi số trong báo cáo và slide | Phản biện quyết định; commit, tag `nop-d28` | Viết căn cứ sửa nhãn | Chốt báo cáo nhóm, quyết định và slide | Soát đủ tệp theo [SUBMISSION.md](SUBMISSION.md) |
| 135–175 · T7 | Trình bày slide 2–3 | Trình bày slide 4 | Trả lời chất vấn về sửa nhãn | Trình bày slide 1 và 5 | Bấm giờ 6′ trình bày, 2′ chất vấn |

Báo cáo cá nhân viết trong T6. Exit ticket gửi trong phút 175–180.

## Chia 40 episode ở T4

1. Sắp mã episode trong `sample40.json` theo thứ tự chữ cái rồi đánh số 1–40. Mã bắt đầu bằng số sequence, nên mỗi người chủ yếu xem các sequence liền nhau và dễ thấy lỗi dồn quanh khoảng đứt.
2. **Phút 45–70:** gán mã cho 8 episode của mình, mỗi `evidence` có ít nhất một con số. Không gán cùng một mã cho cả loại lỗi.
3. **Phút 70–80:** phản biện chéo ít nhất 5 episode. Hân soát bài Việt Anh, Việt Anh soát Phong, Phong soát Phú, Phú soát Tùng, Tùng soát Hân. Nếu còn bất đồng, ghi cả hai giả thuyết và phép đo phân biệt.
4. **Phút 80–90:** mỗi người gửi `triage.json` phần mình qua kênh nội bộ. Việt Anh nhập, xử lý mục trùng, kiểm đủ 40/40 rồi nộp.

## Nâng cao

Chỉ làm khi phần chính đúng giờ.

- **Phần A:** mỗi người đưa Tùng một tính năng CVAT gắn với lỗi mình gặp ở T4, đủ 5 tính năng.
- **Phần B:** Hân và Tùng làm một tính năng trong `src/tinh-nang/`, trình diễn tối đa 2 phút.
