# Báo cáo cá nhân — Nguyễn Xuân Khánh - 2A202603075

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Xuân Khánh
- **MSSV:** 2A202603075
- **Nhóm:** T045 (lớp L2, 5 thành viên)
- **STT trong nhóm (khớp `<số>.json`):** 2
- **Khúc phụ trách (frame):** 3–7 (frame 3 gối với STT 1, frame 7 gối với STT 3)
- **Vai trò trong nhóm:** ví dụ Giữ guideline (`QUYET_DINH.md`) — ghi đúng theo `TEAM.md`

## 2. Phần việc phụ trách

- Gán cuboid 3D (Phase 1) cho khúc frame 3–7 và frame hiệu chỉnh 0, 12.
- Gộp Track và gán `gid` (Phase 2) cho các vật trong khúc 3–7; nhận `gid` 1–14 từ `SO_ID.csv` của STT 1 cho các vật có mặt ở frame gối 3.
- Cấp `gid = 15` cho vật mới (Car) xuất hiện từ frame 5 và ghi vào `SO_ID.csv`.
-  phần việc theo vai trò, ví dụ ghi quyết định vào `QUYET_DINH.md`, kiểm chéo khúc của STT 3 trong `KIEM_CHEO.md`

## 3. Đóng góp cụ thể

**Hiệu chỉnh (frame 0 và 12):**

- Frame 0: tôi gán vật, nhóm chốt 14 vật : chỗ khác nhau và cách chốt
- Frame 12: tôi gán vật, nhóm chốt 16 vật. 
- Quyết định tôi đề xuất / ghi trong `QUYET_DINH.md`: 

**Phase 1 (cuboid):**

- Bản gốc `nop_bai/p1/goc/2.json` có cuboid trong khúc 3–7. : phân bố lớp và số vật mỗi frame, lấy từ `goc/2.json`
- Các quy ước nhóm đã áp dụng: bỏ qua vật sát ranh 40 m, đánh `occlusion` theo ảnh camera, gán vật ló một phần ở mép ảnh với `truncated = có`.
- Kiểm chéo: tôi kiểm khúc của STT 3 (7–11), ghi lỗi vào `KIEM_CHEO.md`. Khúc của tôi được STT 1 kiểm.  số lỗi nhận được và cách sửa

**Phase 2 (tracking & `gid`):**

- Tạo 15 Track trong `nop_bai/p2/2.json`: 3 Car (`gid` 1, 2, 15), 1 Cyclist (`gid` 3), 11 Pedestrian (`gid` 4–14).
- 14 Track nối tiếp `gid` 1–14 của STT 1 từ frame gối 3 và giữ nguyên một `gid` qua frame 3–7. `gid` 15 là vật mới, xuất hiện từ frame 5 đến frame 7.
- Không còn Shape rời trong frame 3–7, mọi vật đã gộp thành Track và đã điền `gid`.
- Không có vật nào bị che hoàn toàn nên không cần đặt Occluded. Các Track kết thúc bằng Outside ở frame 8.
- Ghi dòng `gid = 15` vào `SO_ID.csv` (`nguoi_cap = 2`) và cập nhật `frame_cuoi` cho các `gid` còn hiện đến frame 7.
-  ca khó khi nối `gid` ở frame gối, ví dụ nhóm người đi bộ sát nhau, và cách phân biệt
- nếu đã xử lý vấn đề Track gid 11, 12 kéo sang frame 8–9 thì ghi lại cách xử lý]

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: quyết định trong `QUYET_DINH.md`; dòng `gid = 15` trong `SO_ID.csv`; các dòng trong `KIEM_CHEO.md`
- Commit của tôi trên repo nhóm: Commit final 2 
## 5. Tự đánh giá và bài học rút ra

**Tự đánh giá:**

- Làm tốt: Gán theo track , shape tốt . Biết chuyển đổi theo merger và gid theo id team 
- Chưa tốt: Box so với team còn lệch 15% 

**Bài học rút ra:**

- Team work là quan trọng, cần trao đổi và thống nhất trước khi gán nhãn để tránh bất đồng.
