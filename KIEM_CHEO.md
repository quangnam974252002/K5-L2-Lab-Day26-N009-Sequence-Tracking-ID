# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| Phase 1 | 4 → 1 | 4 | 9 vật (`Pedestrian`, `Cyclist`) tại `x < 0` (`-26.3` đến `-8.0`) | Chỉ người 1 gán (vật nằm phía sau xe ghi hình, người 2 không gán) | Đã sửa |
| Phase 1 | 4 → 1 | 4 | `Car` `(37.5, 3.5)`, `Car` `(24.1, 6.0)` và 3 `Pedestrian` `(34.7, -5.2)`, `(34.6, -3.9)`, `(34.4, -4.6)` | Hướng mũi khối lệch quá 15° so với người 2 | Đã sửa |
| Phase 1 | 1 → 2 | 4 | `Van` `(28.2, 0.3)`, `Car` `(31.2, 6.0)`, `Cyclist` `(25.3, 4.2)` và 3 `Pedestrian` | Chỉ người 2 gán ở frame gối 4 (người 1 thiếu hoặc chưa gán) | Đã sửa |
| Phase 1 | 1 → 2 | 4 | 5 `Pedestrian` tại `(12.6, -8.2)`, `(13.3, -7.5)`, `(13.5, -5.0)`, `(34.7, -5.2)`, `(34.4, -4.6)` | Kích thước cuboid lệch quá 15% giữa người 1 và người 2 | Đã sửa |
| Phase 1 | 2 → 3 | 9 | `Car`/`Van` `(33.0, 3.5)` và `Van`/`Truck` `(32.3, 0.3)` | Khác lớp giữa người 2 và người 3 (`Car` vs `Van`, `Van` vs `Truck`) | Đã sửa |
| Phase 1 | 2 → 3 | 9 | 6 `Pedestrian` tại `(14.3, -8.3)` đến `(33.3, -4.6)` và 7 vật chỉ một bên gán | Lệch kích thước quá 15% và lệch danh sách vật ở vùng `x < 0` / rìa 30 m | Đã sửa |
| Phase 1 | 3 → 4 | 15 | `Van`/`Car` `(27.3, 3.7)` | Khác lớp (người 3 gán `Van`, người 4 gán `Car`) và lệch bề rộng 22% | Đã sửa |
| Phase 1 | 3 → 4 | 15 | 4 `Pedestrian` tại `(-21.8, -5.0)`, `(-21.8, -4.3)`, `(-12.5, -5.5)`, `(-12.3, -4.8)` | Hướng mũi khối ngược ~170°–178° giữa người 3 (`0°`) và người 4 (`-168°` đến `-178°`) | Đã sửa |
| Phase 1 | 3 → 4 | 15 | `Truck` `(37.9, 0.4)` và 9 `Pedestrian` | Kích thước lệch quá 15% (`Truck` dài `4.88 m` vs `6.84 m`; một số `Pedestrian` lệch chiều dài/rộng) | Đã sửa |
| Phase 1 | 3 → 4 | 15 | `Car` `(32.3, 6.8)` và 3 `Pedestrian` `(24.4, 8.8)`, `(24.5, 8.3)`, `(-24.2, 7.1)` | Chỉ người 4 gán tại frame gối 15 | Đã sửa |

| Phase 2 | 4 → 1,2,3,4 | 0–24 | `Van` (`gid = 3`) tại `(41.0, 3.3)` → `(18.5, 4.0)` | Trùng 2 đoạn Track `0–3` và `4–9` lên đoạn `0–19`, và 3 đoạn `0–19`, `13`, `20–24` bị thiếu `gid` do bất đồng lớp `Van`/`Car` từ Phase 1 | Đã sửa (xóa 2 đoạn trùng, gán thống nhất `gid = 3` xuyên suốt `0–24`) |
| Phase 2 | 4 → 1,2,3,4 | 4, 9, 15 | Toàn bộ 27 Track (`gid = 1..27`) tại 3 frame nối | Kiểm tra tính liên tục ID và lớp qua chỗ nối bằng `tools/ghep.py --track` | Đã kiểm tra (`khac_biet_p2.csv` đạt `0` dòng lỗi) |
