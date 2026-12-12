# Báo cáo cá nhân — Nguyễn Xuân Khánh - 2A202603075

## 1. Thông tin thành viên

- **Họ tên:** Nguyễn Xuân Khánh
- **MSSV:** 2A202603075
- **Nhóm:** T045 (lớp L2, 5 thành viên)
- **STT trong nhóm (khớp `<số>.json`):** 2
- **Khúc phụ trách (frame):** 3–7 (frame 3 gối với STT 1, frame 7 gối với STT 3)
- **Vai trò trong nhóm:** Giữ guideline — giữ `QUYET_DINH.md`

## 2. Phần việc phụ trách

- Gán cuboid 3D (Phase 1) cho khúc frame 3–7 và frame hiệu chỉnh 0, 12.
- Gộp Track và gán `gid` (Phase 2) cho các vật trong khúc 3–7; nhận `gid` 1–14 từ `SO_ID.csv` của STT 1 cho các vật có mặt ở frame gối 3.
- Cấp `gid = 15` cho xe ô tô ngược chiều (Car) xuất hiện từ frame 5 và ghi vào `SO_ID.csv`.
- Giữ sổ quyết định `QUYET_DINH.md`: ghi kết quả hiệu chỉnh frame 0 và 12 cùng các quyết định chung của nhóm.
- Kiểm chéo khúc 7–11 của STT 3 trong `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

**Hiệu chỉnh (frame 0 và 12):**

- Frame 0: tôi gán 11 vật, nhóm chốt 14 vật. [ĐIỀN: vật nào tôi bỏ sót / gộp thiếu và cách nhóm chốt]
- Frame 12: tôi gán 16 vật, trùng số nhóm chốt (cả 5 người đều gán 16).
- Quyết định tôi ghi trong `QUYET_DINH.md`: [ĐIỀN: ví dụ quyết định #1, bỏ qua vật sát ranh 40 m]

**Phase 1 (cuboid):**

- Bản gốc `nop_bai/p1/goc/2.json` có 72 cuboid trong khúc 3–7 (frame 3: 14, frame 4: 13, frame 5–7: 15 mỗi frame): 54 Pedestrian, 13 Car, 5 Cyclist.
- Các quy ước nhóm đã áp dụng: bỏ qua vật sát ranh 40 m, đánh `occlusion` theo ảnh camera, gán vật ló một phần ở mép ảnh với `truncated = có`.
- Kiểm chéo: STT 1 kiểm khúc của tôi. Bản đầu thiếu toàn bộ 14 khối ở frame gối 3, sau khi bổ sung còn 10 vật (9 Pedestrian, 1 Cyclist) lệch kích thước >15%. Tôi sửa ở `nop_bai/p1/2.json`, giữ nguyên `goc/2.json`.
- Tôi kiểm khúc của STT 3 (frame 7): thiếu frame gối 7 ở bản đầu, còn 1 `Car` ở (32.6, 6.0) chỉ STT 3 gán (<10 điểm), 1 `Car` ở (34.8, 3.6) lệch hướng >15° và 12 vật lệch kích thước >15%. STT 3 đã sửa ở `nop_bai/p1/3.json`.

**Phase 2 (tracking & `gid`):**

- Tạo 15 Track trong `nop_bai/p2/2.json`: 3 Car (`gid` 1, 2, 15), 1 Cyclist (`gid` 3), 11 Pedestrian (`gid` 4–14). Không còn Shape rời trong frame 3–7.
- 14 Track nối tiếp `gid` 1–14 của STT 1 từ frame gối 3 và giữ nguyên một `gid` qua frame 3–7. `gid` 15 là xe ngược chiều xuất hiện từ frame 5, ghi vào `SO_ID.csv` với `nguoi_cap = 2`.
- Sau kiểm chéo của STT 1: `gid = 9` (Pedestrian, x=20.8, y=-9.1) ở frame 4 chỉ còn 4 điểm LiDAR (<10) do bị che nhưng tôi chưa bật `Occluded (Q)`. Tôi đã bật `occluded: true` ở frame 4 trong `nop_bai/p2/2.json`, giữ nguyên `nop_bai/p2/goc/2.json`.
- Các vật còn lại không bị che hoàn toàn nên không đặt thêm Occluded. Các Track kết thúc bằng Outside ở frame 8.
- [ĐIỀN: ca khó khi nối `gid` ở frame gối, ví dụ nhóm người đi bộ sát nhau (`gid` 4–8, 10–12, 13–14), và cách phân biệt]
- [ĐIỀN: Track `gid` 11 và 12 đang kéo sang frame 8–9 — đã xử lý thế nào, hoặc bỏ dòng này nếu đã sửa trong tệp]

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md` (kết quả hiệu chỉnh và các quyết định); dòng `gid = 15` trong `SO_ID.csv`; hai dòng kiểm chéo Phase 1 (1 → 2, 2 → 3) và dòng Phase 2 (1 → 2) trong `KIEM_CHEO.md`
- Commit của tôi trên repo nhóm: [ĐIỀN: ghi commit của bạn, ví dụ `commit p2`, `final 2`]

## 5. Tự đánh giá và bài học rút ra

**Tự đánh giá:**

- Làm tốt: Gán Shape ở Phase 1 và gộp Track ở Phase 2 đúng quy trình, nối `gid` theo sổ ID của nhóm.
- Chưa tốt: Kích thước khối của tôi còn lệch quá 15% so với khúc kề nhau ở frame gối 3 (10 vật), và tôi quên bật `Occluded` cho `gid = 9` ở frame 4.

**Bài học rút ra:**

- Làm việc nhóm quan trọng: cần trao đổi và thống nhất trước khi gán nhãn để tránh bất đồng.
- Vật bị che khuất ở frame nội suy phải bật `Occluded (Q)`; nên rà lại các frame ít điểm LiDAR trước khi xuất.
