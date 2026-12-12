# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: N009
- Số thành viên: 4
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Cả nhóm tổ chức phân vai theo quy chuẩn 4 người (`PHOI_HOP.md`): Phạm Quang Nam (STT 1, Trưởng nhóm, frame `0–4`), Trần Đức Hải (STT 2, Giữ guideline, frame `4–9`), Nguyễn Sơn Tùng (STT 3, Giữ sổ ID, frame `9–15`) và Đào Vũ Ngọc Anh (STT 4, QC kiêm viết báo cáo & kiểm hướng/kích thước, frame `15–24`).

Trong bước hiệu chỉnh ban đầu trên frame 0 và frame 12, nhóm thống nhất 10 quy ước cốt lõi trong `QUYET_DINH.md`: chỉ gán vật thấy trong ảnh camera trong bán kính 40 m và có từ 10 điểm LiDAR trở lên; quy chuẩn phân loại 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`); ôm sát thân vật không tính gương/ăng-ten; đáy khối chạm mặt đường; vẽ theo kích thước thật khi bị che một phần; cách đặt `occlusion` (`0/1/2`), `truncated`, `uncertain`; và nguyên tắc giữ nguyên 1 Track / 1 `gid` khi bị che khuất hoàn toàn (dùng `Occluded` và `Outside` ở Phase 2).

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 60 | 60 (đã rà & phân loại đủ trong `KIEM_CHEO.md` trước khi chốt `Phase 1`) | Lệch kích thước quá 15% (22 dòng), chỉ một bên gán ở frame gối (26 dòng), lệch hướng quá 15° (9 dòng), khác lớp (3 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 5 (3 đoạn `Van` thiếu `gid` + 2 đoạn `Van` trùng `gid = 3`) | 0 | Trùng đoạn Track và thiếu `gid` trên đối tượng `Van` (`gid = 3`) do đổi lớp `Van`/`Car` giữa các khúc |

## 4. Ba ca khó nhất

1. **Xe `Van` / `Car` (`gid = 3`) di chuyển qua frame gối `9` (`33.0, 3.5`) và frame gối `15` (`27.3, 3.7`):** Ở Phase 1, STT 2 và STT 4 gán `Car` trong khi STT 3 gán `Van`, đồng thời bề rộng hộp lệch 22% (`1.79 m` vs `2.18 m`). Khi sang Phase 2, việc khác lớp khiến không thể Merge trực tiếp trên CVAT và gây tách/trùng Track ở đoạn `0–9` và `13`, `20–24`. Nhóm đối chiếu lại ảnh camera, chốt thống nhất lớp `Van`, xóa 2 đoạn Track trùng và gán chung `gid = 3` xuyên suốt `0–24`.
2. **Nhóm 4 `Pedestrian` phía sau xe ghi hình (`x < 0`) tại frame gối `15` (`(-21.8, -5.0)`, `(-21.8, -4.3)`, `(-12.5, -5.5)`, `(-12.3, -4.8)`):** STT 3 để hướng mặc định `0°` trong khi STT 4 xoay `-168°` đến `-178°` (ngược chiều gần `180°`), đồng thời lệch chiều dài hộp (`0.56–0.63 m` vs `1.06–1.10 m`). Nhóm kiểm tra hướng di chuyển qua các frame lân cận và thống nhất hướng + kích thước gần chuẩn `0.6 × 0.6 × 1.75 m` trong Phase 2.
3. **Xe `Truck` ở xa rìa 40 m tại frame `15` (`37.9, 0.4`) và các vật chỉ một bên gán ở frame gối `4`, `9`:** Tại `(37.9, 0.4)`, đám điểm LiDAR thưa khiến STT 3 co chiều dài hộp còn `4.88 m` trong khi STT 4 ước lượng kích thước thật `6.84 m` (lệch 40%). Nhóm áp dụng quy tắc không co hộp theo đám điểm của `GUIDELINE.md` và giữ Track ổn định kích thước ở Phase 2.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Bổ sung quy định bắt buộc **chụp ảnh đối chiếu 3 frame gối (`4`, `9`, `15`) ngay trước khi kết thúc Phase 1** để phát hiện sớm việc quên gán frame gối hoặc khác lớp (`Car`/`Van`/`Truck`).
- Quy định rõ trong `GUIDELINE.md` ngưỡng kích thước chuẩn tối đa cho `Pedestrian` (ví dụ không vượt quá `0.9 m` chiều dài/rộng nếu không dắt xe) và hướng dẫn bắt buộc kiểm tra hướng mũi `0°` vs `180°` bằng cách tua 2 frame trước/sau thay để mặc định `0°`.
- Trong quy trình kiểm chéo, nên dùng một bảng danh sách xe lớn (`Truck`, `Van`, `Car`) kèm tọa độ ngay từ đầu Phase 1 để cả 4 người chốt chung tên lớp trước khi tách ra làm độc lập.
