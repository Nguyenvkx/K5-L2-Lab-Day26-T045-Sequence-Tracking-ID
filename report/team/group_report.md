# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: T045 (Lớp / Level: L2)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- Nhóm 5 người chia 5 khúc gối nhau 1 frame theo bảng 5 người (`0–3`, `3–7`, `7–11`, `11–16`, `16–24`), giữ nguyên cấu trúc kiểm chéo vòng tròn (`1 → 2 → 3 → 4 → 5 → 1`).
- Tại bước hiệu chỉnh độc lập **frame 0 và frame 12**:
  - **Frame 0:** số vật ban đầu giữa 5 thành viên dao động 11–14 vật (`STT1=12`, `STT2=11`, `STT3=13`, `STT4=14`, `STT5=13`) → thống nhất chốt **14 vật**.
  - **Frame 12:** 4/5 thành viên đếm 16 vật và 1 thành viên đếm thừa ở bản nháp đầu (20 vật) → thống nhất chốt **16 vật**.
  - **Bất đồng ban đầu:** 2 ca khác lớp (`Car`/`Van` ở xe ngược chiều, `Truck`/xe buýt ở rìa xa), 3 ca lệch hướng >15°, và 10–12 vật lệch kích thước >15% ở bước hiệu chỉnh. Nhóm đã chốt 5 quy ước trong [QUYET_DINH.md](../../QUYET_DINH.md): bỏ qua vật sát ranh 40 m và không gán bus; gán vật mép ảnh với `truncated = có`; tách riêng từng người trong nhóm đi bộ; đánh `occlusion` theo ảnh camera.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 53 | 0 | Kích thước lệch quá 15% (39/53 dòng tại các frame gối 3, 7, 11, 16) và thiếu/dư khối ở frame gối (12/53 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 15 | 0 | Khác `gid` tại frame gối 16 do STT 5 đánh `gid` độc lập (13/15 vật ở frame 16 + 1 track `gid=16` bị tách thành `3`) và thiếu bật `Occluded (Q)` ở `gid=9` frame 4 |

*(Ghi chú: trong Phase 1, ngay ở commit đầu khi STT 2–5 chưa gán frame gối trái, lần ghép sơ bộ có 60 lỗi thiếu khối; sau khi đủ frame gối, lần chạy `khac_biet_p1.csv` đầu tiên có 53 lỗi và sau kiểm chéo giảm về 0 lỗi. Trong Phase 2, sau khi hoàn thiện `3.json`, `4.json`, đồng bộ `gid` cho `5.json` theo `SO_ID.csv` và bật `occluded` cho `gid=9` frame 4, lần ghép `--track` cuối đạt 19 Track, 0 lỗi trong `khac_biet_p2.csv`.)*

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. **Frame 16–20, `Car` `gid=16` (`x ≈ 31.2–32.2, y ≈ 6.1–7.2`):** Xe đỗ bên trái bị xe ngược chiều `gid=15` che khuất hoàn toàn trong các frame 16–20 (còn 0–2 điểm LiDAR ở frame 17–20) rồi xuất hiện trở lại rõ nét ở frame 21–24 (57–460 điểm LiDAR). STT 5 ban đầu gán nhầm đoạn 21–24 thành `gid=3` mới; nhóm đối chiếu quỹ đạo theo thời gian, xác định cùng một xe đỗ yên và chốt giữ chung một Track `gid=16` xuyên suốt.
2. **Frame 4, `Pedestrian` `gid=9` (`x = 20.8, y = -9.1`):** Người đi bộ đi một mình bên phải bị che gần như hoàn toàn ở frame 4 (chỉ còn 4 điểm LiDAR bên trong khối, dưới ngưỡng 10 điểm) trước khi hiện lại rõ ở frame 5 (68 điểm). Nhóm thống nhất giữ nguyên Track `gid=9` liên tục từ frame 0–16 và bật cờ `Occluded (Q)` (`occluded: true`) tại frame 4 thay vì xóa khối hay tách Track mới.
3. **Frame 20–24, `Pedestrian` `gid=18, 19` (`x ≈ 45.1–46.4, y ≈ 7.9–9.7`) và xe ngược chiều `gid=15` (`x = 26.2, y = 3.9`):** Với `gid=18, 19`, tọa độ thế giới có `x > 45 m` khiến thành viên nghi ngờ vượt ngưỡng 40 m; khi kiểm tra lại vị trí xe LiDAR thực tế ở frame 20–24 (`x ≈ 13.1–16.6 m, y ≈ 1.0 m`), khoảng cách thực tế tới xe ghi hình là **29,3–33,8 m (≤ 40 m)** và mỗi người có **10–18 điểm LiDAR**, nên nhóm chốt giữ lại. Với xe `gid=15`, lúc đầu STT 5 gán là `Van` còn STT 2–4 gán là `Car`; nhóm đối chiếu ảnh camera và thống nhất gán `Car` xuyên suốt.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

1. **Chốt và cập nhật `SO_ID.csv` tuần tự trước khi làm Track:** Bắt buộc tạo đủ `SO_ID.csv` theo đúng thứ tự STT `1 → 2 → 3 → 4 → 5` ngay tại thư mục gốc trước khi xuất `nop_bai/p2/<số>.json` để tránh thành viên cuối tự cấp trùng `gid`.
2. **Làm rõ cách đo khoảng cách 40 m trong hệ tọa độ thế giới trên CVAT:** Cần nhấn mạnh trong guideline rằng point cloud đã được căn theo hệ tọa độ thế giới khi xe di chuyển (ở frame 20–24 xe đang ở `x ≈ 13–17 m`), nên không nhìn trực tiếp giá trị `x` tuyệt đối mà phải đo khoảng cách tương đối từ tâm xe ghi hình tại frame đó.
3. **Chuẩn hóa kích thước người đi bộ ngay từ bước hiệu chỉnh:** Có 39/53 lỗi Phase 1 đến từ sai lệch kích thước >15% trên nhóm người đi bộ đi sát nhau; nên chốt bộ kích thước mẫu (`~0.6 × 0.6 × 1.75 m`) và kiểm tra `tools/ghep.py` ngay sau khi hoàn tất frame gối.
