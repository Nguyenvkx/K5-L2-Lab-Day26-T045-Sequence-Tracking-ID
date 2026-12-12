# Team

## Thông tin nhóm

- Tên nhóm: T045
- Lớp / Level: L2
- Số thành viên: 5
- Repo nhóm: `https://github.com/VinUni-AI20k/K5-L2L3-Lab-Day26-Sequence-Tracking-ID`

## Thành viên

Số thứ tự (`STT`) trong bảng này phải khớp với tên tệp cá nhân `1.json`, `2.json`... và khúc frame theo [PHOI_HOP.md](PHOI_HOP.md) (bảng nhóm 5 người).

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Võ Khắc Xuân Nguyên    | 2A202603122  | nguyenvkx@gmail.com   | 0–3          | Trưởng nhóm (ghép tệp, quản lý repo, cấp `gid` đầu tiên) |
|   2 | Nguyễn Xuân Khánh   | 2A202603075| khanhblackjaky@gmail.com  | 3–7          | Giữ guideline (`QUYET_DINH.md`) |
|   3 | Huỳnh Nhật Quang       | 2A202603113  | nhatquangh72@gmail.com | 7–11 | Giữ sổ ID (`SO_ID.csv`) |
|   4 | Vũ Việt Anh            | 2A202603214  | vanhvuuu2006@gmail.com | 11–16 | QC (`KIEM_CHEO.md`) |
|   5 | Nguyễn Viết Minh Hoàng | 2A202603281 | dkfbrip@gmail.com | 16–24 | Kiểm hướng & kích thước, viết báo cáo nhóm (`report/team/group_report.md`) |

## Cá nhân

Mỗi thành viên đồng thời tạo một báo cáo riêng trong `report/team/` theo dạng `report/team/MSSV_HoTen.md` (ví dụ: `report/team/20241234_NguyenVanAn.md`).

### Thành viên 1 — Võ Khắc Xuân Nguyên (MSSV: 2A202603122)

- **STT & khúc phụ trách:** 1, frame 0–3
- **Vai trò & phần việc cụ thể:** Trưởng nhóm; ghép Phase 1 và Phase 2 bằng `tools/ghep.py`; gán cuboid và Track frame 0–3; cấp `gid` 1–14 cho khúc đầu.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`, `SO_ID.csv` (dòng `gid` 1–14).

### Thành viên 2 — Nguyễn Xuân Khánh (MSSV: 2A202603075)

- **STT & khúc phụ trách:** 2, frame 3–7
- **Vai trò & phần việc cụ thể:** Giữ guideline (`QUYET_DINH.md`); gán 72 cuboid (Phase 1) cho khúc frame 3–7 và gộp 15 Track (Phase 2); nối `gid` 1–14 của Thành viên 1 từ frame gối `3`, cấp `gid` 15 cho xe ô tô ngược chiều xuất hiện từ frame 5; bật `Occluded` cho `gid` 9 ở frame 4 sau kiểm chéo; kiểm chéo khúc của Thành viên 3 ở frame gối `7`; ghi kết quả hiệu chỉnh frame 0, 12 và các quyết định chung vào `QUYET_DINH.md`.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`, `nop_bai/p1/2.json`, `nop_bai/p2/2.json`, `SO_ID.csv` (dòng `gid` 15), `QUYET_DINH.md`, `KIEM_CHEO.md`, `report/team/2A202603075_NguyenXuanKhanh.md`.

### Thành viên 3 — Huỳnh Nhật Quang (MSSV: 2A202603113)

- **STT & khúc phụ trách:** 3, frame 7–11 (frame 7 gối với Thành viên 2, frame 11 gối với Thành viên 4)
- **Vai trò & phần việc cụ thể:** Giữ sổ ID (`SO_ID.csv`); gán 79 cuboid (Phase 1) cho khúc frame 7–11 (19 `Car`, 55 `Pedestrian`, 5 `Cyclist`); sửa theo kiểm chéo của Thành viên 2 ở frame gối 7 (bỏ 1 `Car` thừa < 10 điểm, chỉnh hướng `Car` (34.8, 3.6), chỉnh lại kích thước nhóm `Pedestrian`); gộp 16 Track (Phase 2) cho khúc 7–11, nhận `gid` 1–15 từ Thành viên 2 tại frame 7 và cấp `gid=16` cho `Car` đỗ xa bên trái xuất hiện từ frame 8; đặt `Outside` tại frame 12; đề xuất quyết định #3 trong `QUYET_DINH.md` (không gán bus).
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p1/3.json`, `nop_bai/p2/goc/3.json`, `nop_bai/p2/3.json`, `SO_ID.csv` (`gid=16`), `QUYET_DINH.md` (quyết định #3), `KIEM_CHEO.md` (dòng Phase 1 `2 → 3`), `report/team/2A202603113_HuynhNhatQuang.md`.

### Thành viên 4 — Vũ Việt Anh (MSSV: 2A202603214)

- **STT & khúc phụ trách:** 4, frame 11–16
- **Vai trò & phần việc cụ thể:** QC (`KIEM_CHEO.md`); gán 109 cuboid (Phase 1) và gộp 16 chuỗi Track ID (Phase 2) cho khúc frame 11–16; kiểm chéo vòng tròn cho Thành viên 5; phối hợp xử lý bất đồng tại hai frame gối `11` (với Thành viên 3) và `16` (với Thành viên 5) trong `khac_biet*.csv` và đồng bộ `gid` khớp `SO_ID.csv`.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`, `nop_bai/p1/4.json`, `nop_bai/p2/4.json`, `KIEM_CHEO.md`, `report/team/2A202603214_VuVietAnh.md`.

### Thành viên 5 — Nguyễn Viết Minh Hoàng (MSSV: 2A202603281)

- **STT & khúc phụ trách:** 5, frame 16–24
- **Vai trò & phần việc cụ thể:** Kiểm hướng & kích thước ở frame gối và trong `khac_biet*.csv`; gán cuboid (Phase 1) và gộp 11 Track + 8 shape 1-frame (Phase 2) cho khúc frame 16–24; cấp `gid` 17–19; nối lại Track `Car` `gid=16` khi tái xuất ở frame 21–24 và đồng bộ `gid` khúc 16–24 khớp `SO_ID.csv`; tổng hợp và viết báo cáo nhóm `report/team/group_report.md`.
- **Bằng chứng:** `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`, `nop_bai/p1/5.json`, `nop_bai/p2/5.json`, `SO_ID.csv` (`gid` 17–19), `QUYET_DINH.md` (quyết định #5), `report/team/group_report.md`, `report/team/2A202603281_NguyenVietMinhHoang.md`.
