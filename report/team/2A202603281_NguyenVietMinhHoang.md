# Báo cáo cá nhân — Nguyễn Viết Minh Hoàng - 2A202603281

## 1. Thông tin thành viên

- Họ tên: Nguyễn Viết Minh Hoàng
- MSSV: 2A202603281
- Email: mihhoang307@gmail.com
- STT trong nhóm (khớp `<số>.json`): 5 (`5.json`)
- Khúc phụ trách (frame): 16–24
- Vai trò trong nhóm: Kiểm hướng & kích thước ở frame gối và trong `khac_biet*.csv`.

## 2. Phần việc phụ trách

- Gán cuboid 3D (Phase 1) và gộp Track + gắn `gid` (Phase 2) cho khúc frame `16–24`, bao gồm frame gối `16` với thành viên STT 4.
- Kiểm tra độ lệch hướng (> 15°) và độ lệch kích thước (> 15%) tại các frame gối (`3`, `7`, `11`, `16`) và trên các báo cáo `khac_biet_p1.csv`, `khac_biet_p2.csv`.
- Tổng hợp số liệu bất đồng trước/sau kiểm chéo, phân tích 3 ca khó nhất.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 (13 vật) và frame 12 (16 vật); tham gia thảo luận chốt 14 vật (frame 0), 16 vật (frame 12) và ghi nhận quyết định #5 trong `QUYET_DINH.md` (đánh `occlusion` `0`/`1`/`2` theo ảnh camera).
- **Phase 1 (cuboid):** Gán cuboid chế độ Shape cho khúc frame `16–24`: bản gốc `nop_bai/p1/goc/5.json` (89 khối trong khúc `16–24`) và bản sau kiểm chéo `nop_bai/p1/5.json` (73 khối trong khúc `16–24`).
- **Kiểm chéo & sửa lỗi:**
  - Rà soát lệch hướng/kích thước ở các frame gối (`3`, `7`, `11`, `16`) và tổng hợp số liệu `khac_biet_p1.csv` (53 → 0 lỗi) và `khac_biet_p2.csv` (15 → 0 lỗi).
  - Tiếp nhận kiểm chéo Phase 1 từ STT 4 (commit `9d69c77`): loại bỏ khối `Truck`/bus (`x=41.5..49.4`) và 2 `Pedestrian` xa (`x=47.5..49.8`) ở frame `16–24`, đổi `Van → Car` cho xe ngược chiều `gid=15` (frame `16–22`), bổ sung 8 khối thiếu ở frame gối `16` và chỉnh kích thước 4 `Pedestrian` lệch > 15% trong `nop_bai/p1/5.json` (giữ nguyên bản gốc `nop_bai/p1/goc/5.json`).
  - Kiểm tra lại khoảng cách thực tế của `gid=18, 19` (tọa độ thế giới `x ≈ 45–46 m`, tương ứng `29,3–33,8 m` tính từ xe LiDAR ở frame `20–24`, đạt `≤ 40 m` và `10–18` điểm LiDAR) và đồng bộ lại toàn bộ 19 `gid` trong `nop_bai/p2/5.json` khớp `SO_ID.csv` (giữ nguyên `nop_bai/p2/goc/5.json`).
- **Phase 2 (tracking & `gid`):**
  - Gộp 11 Track và gắn `gid` cho 8 `CUBOID SHAPE` 1-frame tại frame gối `16` trong khúc `16–24`.
  - Cấp 3 `gid` mới xuất hiện ở khúc cuối (`gid=17` `Car` frame `18–24`; `gid=18, 19` `Pedestrian` frame `20–24`).
  - Nối lại `Car` `gid=16` khi tái xuất ở frame `21–24` thành cùng một Track với đoạn `8–15` sau khi bị che khuất hoàn toàn trong frame `16–20`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `QUYET_DINH.md` (quyết định #5), `SO_ID.csv` (`gid` 17–19), `KIEM_CHEO.md`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- Trong chuỗi point cloud theo tọa độ thế giới, xe ghi hình di chuyển tới `x ≈ 13–17 m` ở cuối chuỗi nên cần đo khoảng cách tương đối từ xe LiDAR ở từng frame thay vì nhìn giá trị `x` tuyệt đối khi kiểm tra ngưỡng `40 m` (áp dụng cho `gid=18, 19`).
- Khi làm Phase 2 cần chờ cập nhật `SO_ID.csv` tuần tự từ STT `1 → 5` trước khi chốt `gid`, tránh tự cấp ID độc lập gây xung đột tại frame gối `16` và làm tách Track tái xuất như `Car` `gid=16`.
- Cần đối chiếu ảnh camera và thống nhất kích thước mẫu (nhất là `Car`/`Van` và người đi bộ đi theo nhóm) ngay tại các frame gối để giảm sai lệch > 15% trong `khac_biet_p1.csv`.
