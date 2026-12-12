# Báo cáo cá nhân — Huỳnh Nhật Quang - 2A202603113

## 1. Thông tin thành viên

- Họ tên: Huỳnh Nhật Quang
- MSSV: 2A202603113
- Email: nhatquangh72@gmail.com
- Nhóm: T045 (lớp L2, 5 thành viên)
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 7–11 (frame 7 gối với STT 2, frame 11 gối với STT 4)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

- Gán cuboid 3D (Phase 1) cho khúc frame 7–11, cùng frame hiệu chỉnh 0 và 12.
- Gộp Track và gán `gid` (Phase 2) cho mọi vật trong khúc 7–11: nhận `gid` của STT 2 tại frame gối 7, cấp `gid` mới cho vật mới và bàn giao `gid` ở frame gối 11 cho STT 4.
- Giữ sổ `SO_ID.csv`: ghi `gid`, lớp, mô tả (vị trí, tọa độ), frame đầu, frame cuối và người cấp để các khúc sau nối đúng ID.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):**
  - Frame 0: tôi gán 13 vật, nhóm chốt 14 vật. Khác biệt nằm ở cụm người đi bộ đứng sát nhau, nơi điểm LiDAR dính liền.
  - Frame 12: tôi gán 16 vật, trùng với số nhóm chốt (cả 5 người đều 16).
  - Tôi đề xuất và ghi quyết định #3 trong `QUYET_DINH.md`: ca MPV / minibus / xe thùng nhỏ ở rìa xa, nhóm chốt **không gán bus** để tránh lẫn `Car` / `Van` / `Truck`.
- **Phase 1 (cuboid):**
  - Khúc 7–11 có 79 cuboid: 15 vật ở frame 7 và 16 vật/frame ở frame 8–11.
  - Phân bố lớp: 19 `Car`, 55 `Pedestrian`, 5 `Cyclist`.
  - Áp dụng các quy ước nhóm: bỏ qua vật sát ranh 40 m, đánh `occlusion` theo ảnh camera, vật ló ở mép ảnh đặt `truncated = có`, nhóm người đi sát nhau tách riêng từng người.
- **Kiểm chéo & sửa lỗi** (STT 2 kiểm khúc của tôi, ghi trong `KIEM_CHEO.md`):
  - Bản đầu (`b21ce37`) thiếu frame gối 7. Tôi bổ sung frame 7 ở các commit sau.
  - Lần ghép đầu, cặp 2–3 tại frame 7 có 13 dòng trong `khac_biet_p1.csv`:
    - 1 `Car` ở (32.6, 6.0) chỉ tôi gán: dưới 10 điểm LiDAR nên đã bỏ.
    - 1 `Car` ở (34.8, 3.6) lệch hướng quá 15°: đã chỉnh hướng theo trục thân xe ở Top view.
    - 11 dòng lệch kích thước quá 15%, chủ yếu `Pedestrian`: bản đầu tôi dùng chung một kích thước khối cho mọi người đi bộ (khoảng 1,08 × 0,79 × 1,79 m), dài hơn nhiều so với mức tham khảo 0,6 × 0,6 × 1,75 m. Tôi đã chỉnh lại từng người cho ôm sát.
  - Tại frame gối 11, tôi phối hợp với STT 4 chỉnh kích thước cho khớp.
  - Sau khi sửa, lần ghép cuối của nhóm không còn dòng bất đồng nào trong `khac_biet_p1.csv`.
- **Phase 2 (tracking & `gid`):**
  - Tạo 16 Track trong khúc 7–11: 4 `Car`, 1 `Cyclist`, 11 `Pedestrian`. Mỗi Track giữ một `gid` duy nhất, không vỡ Track, không tráo ID.
  - Nhận `gid` 1–15 từ STT 2 tại frame gối 7. Nhóm 5 người bên phải (`gid` 4–8) được đối chiếu theo thứ tự từ người sát đường ra ngoài như mô tả trong `SO_ID.csv`.
  - Cấp `gid=16` cho `Car` đỗ xa bên trái (x ≈ 32.1, y ≈ 6.1) xuất hiện từ frame 8, và ghi vào `SO_ID.csv`. Xe này sau đó bị xe ngược chiều `gid=15` che hoàn toàn ở frame 16–20 rồi hiện lại ở frame 21–24. Nhờ mô tả và tọa độ trong sổ, nhóm giữ được chung một `gid=16` cho cả hai đoạn.
  - Đặt `Outside` tại frame 12 cho cả 16 Track để kết thúc đúng ở ranh khúc; STT 4 nối tiếp bằng cùng `gid` từ frame gối 11.
  - Trong khúc không có vật nào bị che hoàn toàn, nên không cần bật `Occluded (Q)`.
  - Với vai trò giữ sổ ID, tôi tổng hợp `SO_ID.csv` đủ 19 `gid` của cả chuỗi, khớp với `gid` thực tế trong `nop_bai/p2/nhom.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv` (dòng `gid=16`, `nguoi_cap = 3`, và toàn bộ sổ), `QUYET_DINH.md` (quyết định #3), `KIEM_CHEO.md` (dòng Phase 1 `2 → 3`, frame 7)
- Commit của tôi trên repo nhóm: `phase 1 stt3` (`b21ce37`), `phase1 stt3` (`5ae6a95`), `p1:stt3(fix)` (`7e9a259`), `update phase1` (`978e85c`).

## 5. Tự đánh giá và bài học rút ra

**Tự đánh giá:**

- Làm tốt:
  - Khúc 7–11 đủ vật mỗi frame (15/16/16/16/16), khớp với hai khúc kề sau khi kiểm chéo.
  - 16 Track liên tục, giữ đúng `gid` qua cả hai frame gối 7 và 11.
  - Cấp và mô tả `gid=16` đủ rõ để nhóm nối lại xe bị che hoàn toàn ở frame 16–20.
- Chưa tốt:
  - Bản đầu Phase 1 thiếu frame gối 7.
  - Kích thước người đi bộ bị đặt chung một khối quá lớn, gây phần lớn bất đồng ở frame 7 và 11.
  - Tôi cũng lỡ cập nhật cả bản trong `goc/3.json` của Phase 1 khi sửa, trong khi lẽ ra phải giữ nguyên bản gốc trước kiểm chéo.

**Bài học rút ra:**

1. **Không dùng một khối mẫu cho cả lớp.** Người đi bộ chênh nhau nhiều về bề dài / bề rộng. Mỗi khối phải chỉnh trên đủ ba hình chiếu Top / Side / Front và so với kích thước tham khảo trước khi sang vật khác.
2. **Frame gối là phần quan trọng nhất của khúc.** Cần gán frame gối trước, rồi chạy `tools/ghep.py` sớm để phát hiện lệch, thay vì để đến cuối.
3. **Sổ ID cần mô tả và tọa độ cụ thể.** Ghi rõ vị trí (trái/phải, gần/xa, thứ tự trong nhóm) và (x, y) giúp người làm khúc sau nối đúng ID, kể cả khi vật bị che rồi xuất hiện lại.
4. **Tách bạch bản gốc và bản sửa.** Bản trong `goc/` chỉ chép một lần ngay sau khi gán xong; mọi chỉnh sửa theo kiểm chéo chỉ ghi vào `nop_bai/p<n>/<số>.json`.
