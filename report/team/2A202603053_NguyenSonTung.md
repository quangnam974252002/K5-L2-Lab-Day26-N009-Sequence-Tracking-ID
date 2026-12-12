# Báo cáo cá nhân — Nguyễn Sơn Tùng (2A202603053)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Sơn Tùng
- MSSV: 2A202603053
- Email: sontung18072004@gmail.com
- STT trong nhóm (khớp `<số>.json`): 3 (`3.json`)
- Khúc phụ trách (frame): 9–15
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`)

## 2. Phần việc phụ trách

Phụ trách gán nhãn cuboid 3D (Phase 1) và gộp Track, cấp `gid` (Phase 2) cho khúc frame 9–15 (gối 1 frame với STT 2 tại frame 9 và STT 4 tại frame 15). Đảm nhận vai trò **Giữ sổ ID** (`SO_ID.csv`) để theo dõi `gid`, lớp, mô tả, frame đầu/cuối và người cấp cho các đối tượng trong chuỗi; đồng thời thực hiện kiểm chéo khúc của STT 4 (frame 15–24) tại frame gối 15.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Frame 12 nằm trực tiếp trong khúc phụ trách (9–15). Trong `nop_bai/p1/3.json`, frame 12 có 18 cuboid (13 `Pedestrian`, 2 `Car`, 1 `Van`, 1 `Truck`, 1 `Cyclist`). Các tiêu chuẩn chung về phạm vi 40 m, ngưỡng ≥ 10 điểm LiDAR, phân lớp và quy ước che khuất được thống nhất trong `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Hoàn thành gán 125 cuboid trong các frame 9–15 (90 `Pedestrian`, 14 `Car`, 7 `Van`, 7 `Truck`, 7 `Cyclist`). Đã xuất bản gốc cá nhân tại `nop_bai/p1/goc/3.json` và bản nộp Phase 1 tại `nop_bai/p1/3.json`.
- **Kiểm chéo & sửa lỗi:**
  - Tiếp nhận kiểm chéo từ STT 2 tại frame gối 9 (`KIEM_CHEO.md`): ghi nhận khác biệt lớp `Car`/`Van` tại `(33.0, 3.5)`, `Van`/`Truck` tại `(32.3, 0.3)`, lệch kích thước một số `Pedestrian` và danh sách vật ở vùng rìa; đã bổ sung frame gối 9 vào `3.json`.
  - Thực hiện kiểm chéo khúc STT 4 tại frame gối 15 (`KIEM_CHEO.md`): ghi nhận khác biệt lớp `Van`/`Car` tại `(27.3, 3.7)` (lệch bề rộng 22%), lệch hướng ~170°–178° ở 4 `Pedestrian` tại `(-21.8, -5.0)`, `(-21.8, -4.3)`, `(-12.5, -5.5)`, `(-12.3, -4.8)`, lệch kích thước ở `Truck` `(37.9, 0.4)` cùng 9 `Pedestrian`, và 4 vật chỉ STT 4 gán.
- **Phase 2 (tracking & `gid`):** Chưa có tệp `nop_bai/p2/3.json`, `nop_bai/p2/goc/3.json` và dữ liệu `gid` trong `SO_ID.csv` tại thời điểm lập báo cáo. Sẽ cập nhật mục này sau khi hoàn tất gộp Track, cấp `gid` từ frame gối 9 và điền đầy đủ `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json` (chưa có `nop_bai/p2/goc/3.json`)
- Bản sau sửa: `nop_bai/p1/3.json` (chưa có `nop_bai/p2/3.json`)
- Ghi nhận khác: `TEAM.md`, `QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Đã hoàn thành đầy đủ phần gán nhãn cuboid Phase 1 cho khúc frame 9–15 và thực hiện kiểm chéo chi tiết tại frame gối 15. Cần hoàn thiện sớm Phase 2 (tracking, cấp `gid` nối tiếp từ STT 2 và cập nhật `SO_ID.csv`).
- **Bài học rút ra:** Cần thống nhất kỹ quy ước hướng mũi khối (đặc biệt với `Pedestrian` ở vùng `x < 0`), ranh giới phân lớp `Car`/`Van`/`Truck` và tiêu chí gán vật ở rìa 30–40 m ngay tại frame gối để giảm sai lệch khi ghép dữ liệu giữa các thành viên.
