# Báo cáo cá nhân — DaoVuNgocAnh-2A202603071

## 1. Thông tin thành viên

- Họ tên: Đào Vũ Ngọc Anh
- MSSV: 2A202603071
- Email: ngocanhdaovu1709@gmail.com
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 15–24
- Vai trò trong nhóm: QC (kiêm viết báo cáo nhóm & kiểm hướng/kích thước)

## 2. Phần việc phụ trách

- Gán cuboid 3D Phase 1 và thực hiện tracking, gộp Track, điền `gid` Phase 2 cho khúc `15–24` (bao gồm frame gối `15` nối với STT 3).
- Giữ vai trò QC của nhóm 4 người: rà soát `khac_biet_p1.csv` và `khac_biet_p2.csv`, kiểm chéo khúc STT 1 (`0–4`), duy trì biên bản kiểm chéo `KIEM_CHEO.md`, kiểm tra độ lệch hướng và kích thước ở các frame gối (`4`, `9`, `15`).
- Tổng hợp báo cáo nhóm `report/team/group_report.md` và đối chiếu khớp toàn bộ 27 `gid` trong `SO_ID.csv` với `nop_bai/p2/nhom.json`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia đối chiếu tiêu chuẩn vẽ khối theo `GUIDELINE.md`, thống nhất phạm vi 40 m + ≥ 10 điểm LiDAR, cách căn đáy chạm mặt đường và xác định hướng mũi khối.
- **Phase 1 (cuboid):** Hoàn thiện cuboid cho khúc phụ trách (`15–24`, tổng 179 khối trong `nop_bai/p1/4.json` và bản gốc `nop_bai/p1/goc/4.json`), chuẩn hóa `TEAM.md` theo đúng bảng chia 4 khúc chuẩn, chạy ghép `tools/ghep.py` tạo `nop_bai/p1/nhom.json` (449 khối) và kiểm tra đạt `0 lỗi` trước khi push commit `Phase 1` (`cd29dd4`).
- **Kiểm chéo & sửa lỗi:** Phân tích chi tiết 60 dòng bất đồng trong `khac_biet_p1.csv` (trong đó có 20 dòng tại frame gối `15` giữa STT 3 và STT 4 về lớp `Van`/`Car`, hướng ngược 170°–178° và kích thước `Truck`), ghi nhận đầy đủ vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Thực hiện Merge Track và điền `gid` trên CVAT cho khúc phụ trách (`15–24`), đồng thời kiểm tra tính liên tục ID cho cả 27 vật xuyên suốt 25 frame, phát hiện và xử lý triệt để lỗi trùng đoạn Track và thiếu `gid` ở `Van` (`gid = 3`), chạy ghép `--track` tạo `nop_bai/p2/nhom.json` đạt `0` dòng lỗi trong `khac_biet_p2.csv` và đối chiếu khớp bảng `SO_ID.csv` đủ 27 `gid`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `TEAM.md`, `KIEM_CHEO.md`, `SO_ID.csv`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** Hoàn thành đúng tiến độ cả hai phase, đảm bảo công cụ tự kiểm tra `tools/kiem_tra.py` đạt `0 lỗi` và chuỗi tracking ghép 25 frame không bị vỡ ID hay tráo ID tại các frame nối.
- **Bài học rút ra:** Cần chốt đúng bảng chia khúc chuẩn và bắt buộc gán đủ các frame gối (`4`, `9`, `15`) ngay từ đầu để tránh phát sinh hàng chục dòng lệch giả trong `khac_biet_p1.csv`; ở Phase 2, việc thống nhất lớp xe (`Car`/`Van`/`Truck`) trước khi Merge giúp tiết kiệm rất nhiều thời gian và tránh tách Track ngoài ý muốn.
