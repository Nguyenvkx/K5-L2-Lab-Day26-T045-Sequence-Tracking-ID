# Sổ quyết định

Người giữ sổ: STT 2 (Giữ guideline). Mỗi chỗ khác nhau khi hiệu chỉnh frame 0 và frame 12, và mỗi ca khó gặp khi gán, ghi **một dòng**.
Dòng nào còn `...` ở cột "Đã chốt" là câu hỏi nhóm **chưa chốt**: chốt xong thì thay `...` bằng cách làm cụ thể và ghi người ghi (STT).
Ca guideline đã nói rõ thì không cần ghi lại; chỉ ghi khi guideline chưa nói hoặc khi nhóm hiểu khác nhau.

## Kết quả hiệu chỉnh frame 0 và frame 12

- Số vật mỗi người gán ở frame 0: STT1 = 12 · STT2 = 11 · STT3 = 13 · STT4 = 14 · STT5 = 13 → chốt: 14
- Số vật mỗi người gán ở frame 12: STT1 = 16 · STT2 = 16 · STT3 = 16 · STT4 = 16 · STT5 = 16 → chốt: 16
- Số điểm bất đồng ban đầu (lớp / hướng / kích thước / có-không): Lớp: 2 ca (Car/Van ở xe ngược chiều, Truck/không gán bus) · Hướng (>15°): 3 ca · Kích thước (>15%): 10–12 vật ở frame 0 & 12 (39 lỗi tại frame gối trước kiểm chéo) · Có-không: 11–14 vật ở frame 0, 16–20 vật ở frame 12 (12 lỗi tại frame gối trước kiểm chéo) (dùng cho mục 2 của `group_report.md`)

## Các quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Chung | Vật nằm sát ranh 40 m: tính khoảng cách theo tâm khối hay theo phần thân gần LiDAR nhất? | Bỏ qua vật nằm sát ranh 40m | Khánh |
| 2 | Chung | Vật thấy trong LiDAR nhưng nằm ngoài khung ảnh camera, hoặc chỉ ló một phần ở mép ảnh: gán hay bỏ, `truncated` đặt thế nào? | Gán và đánh truncated= có | Việt Anh  |
| 3 | Chung | MPV / minibus / xe thùng nhỏ: ranh giới giữa `Car` và `Van`? | Không gán bus | Quang |
| 4 | Chung | Nhóm người đi sát nhau, điểm dính liền: tách từng người hay gán chung? | Tách riêng từng người  | Nguyên |
| 5 | Chung | Ngưỡng `occlusion` 0/1/2: ước lượng "che dưới / quá nửa" theo ảnh camera hay theo point cloud? | Đánh occlusion theo camera | Hoàng |
