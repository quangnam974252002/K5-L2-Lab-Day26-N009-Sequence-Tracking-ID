# Báo cáo cá nhân — Trần Đức Hải (2A202603151)

## 1. Thông tin thành viên

- Họ tên: Trần Đức Hải
- MSSV: 2A202603151
- Email: dstranhai24@gmail.com
- STT trong nhóm: 2
- Khúc phụ trách: frame 4–9
- Vai trò trong nhóm: Giữ guideline; duy trì `QUYET_DINH.md`, `SO_ID.csv`, `PHOI_HOP.md`

## 2. Phần việc phụ trách

Phụ trách gán cuboid trong khúc frame 4–9 và giữ sổ quyết định của nhóm. Đối chiếu các quy tắc về điều kiện gán vật, phân lớp, cách đặt cuboid, thuộc tính che khuất và tracking với `GUIDELINE.md`. Những ghi nhận dựa trên annotation đã lưu được phân biệt với kết luận nhóm đã cùng xác nhận.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Trong các tệp Phase 1 hiện lưu, frame 0 có trong `nop_bai/p1/1.json` với 13 cuboid (10 `Pedestrian`, 1 `Cyclist`, 2 `Car`); frame 12 có trong `nop_bai/p1/3.json` với 18 cuboid (13 `Pedestrian`, 2 `Car`, 1 `Van`, 1 `Truck`, 1 `Cyclist`). Repo không lưu bản hiệu chỉnh độc lập của các thành viên khác ở hai frame này, nên chưa đủ bằng chứng để xác nhận số lượng/lớp đã được cả nhóm so sánh và thống nhất.
- **Phase 1 (cuboid):** Gán 100 cuboid trong các frame 4–9: 65 `Pedestrian`, 23 `Car`, 6 `Van`, 6 `Cyclist`. Tệp `nop_bai/p1/goc/2.json` lưu bản gốc cá nhân; `nop_bai/p1/2.json` là tệp khúc của tôi trong bộ nộp Phase 1.
- **Kiểm chéo & sửa lỗi:** Theo `TEAM.md`, tôi kiểm chéo khúc STT 3. `KIEM_CHEO.md` ghi nhận tại frame 9 các khác biệt lớp của một `Car`/`Van` và một `Van`/`Truck`, cùng việc bổ sung annotation frame gối vào `3.json`. Các mục khác trong biên bản vẫn có trạng thái “Đã ghi nhận”; báo cáo này không khẳng định chúng đã được sửa.
- **Phase 2 (tracking & `gid`):** Chưa có `nop_bai/p2/2.json` hoặc `nop_bai/p2/goc/2.json` trong workspace tại thời điểm viết báo cáo, nên chưa thể báo cáo kết quả tracking. Cần cập nhật mục này sau khi hoàn thành Phase 2.

## 4. Bằng chứng

- Bản gốc Phase 1: `nop_bai/p1/goc/2.json`
- Bản Phase 1: `nop_bai/p1/2.json`
- Quy tắc và quyết định: `GUIDELINE.md`, `QUYET_DINH.md`
- Kiểm chéo: `KIEM_CHEO.md`
- Phân công: `TEAM.md`
- Phase 2: chưa có tệp cá nhân trong `nop_bai/p2/` tại thời điểm viết.

## 5. Tự đánh giá và bài học rút ra

Việc dùng chung tiêu chí về ngưỡng khoảng cách, số điểm LiDAR, lớp và kích thước giúp các thành viên có cơ sở gán cuboid nhất quán. Các bất đồng ở frame gối cho thấy cần so sánh trực tiếp lớp, danh sách vật, kích thước và hướng trước khi ghép. Sổ quyết định nên ghi rõ frame/vật, kết quả nhóm đã thống nhất và trạng thái xử lý; số liệu trong annotation của một thành viên không tự nó chứng minh nhóm đã đồng thuận.
