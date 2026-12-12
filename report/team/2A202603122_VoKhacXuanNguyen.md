# Báo cáo cá nhân — Võ Khắc Xuân Nguyên - 2A202603122

## 1. Thông tin thành viên

- Họ tên: Võ Khắc Xuân Nguyên
- MSSV: 2A202603122
- Nhóm: T045 (lớp L2, 5 thành viên)
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–3
- Vai trò trong nhóm: Trưởng nhóm — quản lý repo fork của nhóm, ghép tệp bằng `tools/ghep.py`, cấp `gid` đầu tiên cho các vật xuất hiện từ frame 0.

## 2. Phần việc phụ trách

- Tạo và quản lý repo nhóm, mời thành viên làm collaborator, xử lý merge khi nhiều người cùng push lên `main`.
- Gán cuboid 3D (Phase 1) cho khúc frame 0–3 và frame hiệu chỉnh 12.
- Gộp Track và gán `gid` (Phase 2) cho toàn bộ vật trong khúc frame 0–3; cấp dải `gid` 1–14 trong `SO_ID.csv` để các thành viên sau nối tiếp.
- Ghép bản cá nhân thành bản nhóm (`nhom_p1.json`) và đối chiếu bảng bất đồng `khac_biet_p1.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):**
  - Frame 0: lần đầu mình gán 12 vật, trong khi nhóm chốt 14 vật. Hai vật mình bỏ sót nằm trong cụm người đi bộ đứng sát nhau, điểm LiDAR dính liền nên mình gộp thành ít khối hơn thực tế.
  - Frame 12: mình gán 16 vật, trùng với số nhóm chốt (cả 5 người đều gán 16).
  - Từ ca bỏ sót ở frame 0, mình đề xuất và ghi quyết định #4 trong `QUYET_DINH.md`: *nhóm người đi sát nhau thì tách riêng từng người*, mỗi người một cuboid.
- **Phase 1 (cuboid):**
  - Bản gốc `nop_bai/p1/goc/1.json` có 72 cuboid: 14 vật/frame cho frame 0, 1, 2, 3 và 16 vật ở frame 12.
  - Phân bố lớp: 56 `Pedestrian`, 12 `Car`, 4 `Cyclist`. Mỗi frame trong khúc gồm 2 xe con, 1 xe đạp và 11 người đi bộ (nhóm 5 người bên phải, nhóm 3 người xa bên phải, cặp 2 người bên trái, 1 người đi một mình).
  - Áp dụng các quy ước nhóm đã chốt: bỏ qua vật sát ranh 40 m, đánh `occlusion` theo ảnh camera, gán vật ló một phần ở mép ảnh với `truncated = có`.
- **Kiểm chéo & sửa lỗi:**
  - Ghép Phase 1 bằng `tools/ghep.py`; bảng `khac_biet_p1.csv` của lần ghép cuối không còn dòng bất đồng nào.
  - Khúc 0–3 không phải sửa sau kiểm chéo: `nop_bai/p1/1.json` giống hệt bản gốc `nop_bai/p1/goc/1.json`.
  - Xử lý xung đột merge khi các thành viên push cùng lúc lên repo nhóm.
- **Phase 2 (tracking & `gid`):**
  - Tạo 14 Track (2 `Car`, 1 `Cyclist`, 11 `Pedestrian`), mỗi Track giữ một `gid` duy nhất từ 1 đến 14 xuyên suốt frame 0–3.
  - Đặt `Outside` tại frame 4 cho cả 14 Track để kết thúc đúng ở ranh khúc; thành viên STT 2 nối tiếp các vật này bằng cùng `gid` từ frame gối 3.
  - Không có vật nào trong khúc bị che hoàn toàn nên không cần đánh `Occluded`.
  - Ghi 14 dòng đầu của `SO_ID.csv` (gid 1–14, `nguoi_cap = 1`), kèm mô tả và toạ độ (x, y) ở frame 0 để các thành viên khác đối chiếu khi nối Track, ví dụ gid 4–8 là “nhóm 5 người gần bên phải” được đánh số từ người sát đường ra ngoài.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: quyết định #4 trong `QUYET_DINH.md`; các dòng `gid` 1–14 trong `SO_ID.csv`; bản ghép `nop_bai/p1/nhom.json`
- Commit của mình trên repo nhóm: `p1 1` (Phase 1 khúc 0–3), `Update QUYET_DINH.MD`, `p2 of 1` (Phase 2 khúc 0–3), cùng các commit merge.

## 5. Tự đánh giá và bài học rút ra

**Tự đánh giá:**

- Làm tốt: số vật mỗi frame trong khúc ổn định (14/14/14/14), đúng số đã chốt; không có bất đồng còn lại sau khi ghép Phase 1; 14 Track liên tục, không vỡ Track và không tráo ID trong khúc.
- Chưa tốt: ở vòng hiệu chỉnh frame 0 mình bỏ sót 2 người trong cụm đông. Ngoài ra, với vai trò trưởng nhóm, mình nên chốt sớm hơn cách chia công việc trên repo (ai push thư mục nào, khi nào) để giảm số lần merge và tránh trễ mốc.

**Bài học rút ra:**

1. **Cụm người đứng sát nhau là nguồn sai số lớn nhất.** Cần xoay góc nhìn top-down và đối chiếu ảnh camera để đếm đầu người trước khi đặt cuboid, không dựa vào một đám điểm LiDAR.
2. **Sổ `SO_ID.csv` phải có mô tả và toạ độ rõ ràng.** Mô tả kiểu “nhóm 5 người – người thứ 2” kèm (x, y) giúp người làm khúc sau nối đúng `gid` ở frame gối, tránh tráo ID giữa những vật giống nhau.
3. **Hiệu chỉnh sớm giúp giảm bất đồng.** Nhờ chốt quy ước từ frame 0 và 12, bảng `khac_biet_p1.csv` cuối cùng sạch, gần như không phải sửa.
4. **Quy trình Git nhóm cần thống nhất trước.** Mỗi người chỉ sửa tệp của mình và luôn `git pull` trước khi push; trưởng nhóm nên là người duy nhất ghép và commit `nhom.json` để tránh xung đột.
