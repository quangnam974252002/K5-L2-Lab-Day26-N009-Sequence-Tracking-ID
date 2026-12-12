# Báo cáo cá nhân — Phạm Quang Nam-2A202603111

## 1. Thông tin thành viên

- Họ tên: Phạm Quang Nam
- MSSV: 2A202603111
- Email: quangnam97425@gmail.com
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0-4
- Vai trò trong nhóm: Trưởng nhóm

## 2. Phần việc phụ trách

- **Gán nhãn:** khúc frame 0–4 (frame 4 là frame gối với người 2): Phase 1 vẽ cuboid chế độ Shape, Phase 2 gộp cuboid thành Track.
- **Trưởng nhóm:** quản lý repo nhóm `K5-L2-Lab-Day26-N009-Sequence-Tracking-ID`, giữ `TEAM.md`, chạy `tools/ghep.py` để ghép 4 tệp Phase 1 của nhóm và tạo `nhom_p1.json`, `khac_biet_p1.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Cả nhóm cùng xem frame 0 và 12 rồi thống nhất theo nguyên tắc chung dựa trên `GUIDELINE.md`: *thấy thì gán*, tức vật nhìn thấy trong ảnh camera, cách xe ghi hình ≤ 40 m, có ≥ 10 điểm LiDAR, lớp chọn theo bảng 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`). Nhóm không chốt thêm quy ước riêng nào ngoài guideline.

- **Phase 1 (cuboid):** Bản gốc `nop_bai/p1/goc/1.json` có **81 khối** trên 5 frame:

  | Frame | Pedestrian | Car | Cyclist | Tổng (gốc) | Tổng (sau sửa) |
  |---:|---:|---:|---:|---:|---:|
  | 0 | 10 | 2 | 1 | 13 | 19 |
  | 1 | 12 | 3 | 1 | 16 | 21 |
  | 2 | 17 | 1 | 1 | 19 | 20 |
  | 3 | 13 | 2 | 1 | 16 | 21 |
  | 4 | 13 | 3 | 1 | 17 | 20 |
  | **Cộng** | **65** | **11** | **5** | **81** | **101** |

  Kích thước trung vị các khối (dài × rộng × cao, m) bám sát kích thước tham khảo trong guideline: Car 4,08 × 1,89 × 1,62 (tham khảo 4 × 1,8 × 1,5), Pedestrian 0,71 × 0,67 × 1,91 (0,6 × 0,6 × 1,75), Cyclist 1,79 × 0,83 × 1,68 (1,8 × 0,7 × 1,7). Toàn bộ khối để `occlusion = 0`, `truncated = không`, `uncertain = không`, `gid` để trống đúng yêu cầu Phase 1.

- **Kiểm chéo & sửa lỗi:**
  - Theo vòng tròn trong `PHOI_HOP.md`: tôi kiểm khúc của người 2 (frame 4–9), người 4 kiểm khúc của tôi.
  - Sau kiểm chéo, bản `nop_bai/p1/1.json` có **101 khối**: giữ nguyên cả 81 khối gốc và **bổ sung 20 khối còn thiếu** (17 Pedestrian, 3 Car), cụ thể frame 0: +5 Pedestrian, +1 Car; frame 1: +5 Pedestrian; frame 2: +1 Car; frame 3: +4 Pedestrian, +1 Car; frame 4: +3 Pedestrian. Không xóa khối nào.
  - Ở vai trò trưởng nhóm, tôi ghép 4 tệp Phase 1 được **449 khối** và **60 dòng bất đồng** trong `khac_biet_p1.csv`: 25 dòng ở frame gối 4 (người 1–2), 15 dòng ở frame 9 (người 2–3), 20 dòng ở frame 15 (người 3–4).
  - Tại frame gối 4 của tôi với người 2, 25 dòng gồm: 9 vật chỉ tôi gán (8 Pedestrian, 1 Cyclist, đều ở phía x âm, x ≈ −8 đến −26 m), 6 vật chỉ người 2 gán (ở xa phía x dương, x ≈ 20–31 m), 5 khối lệch kích thước > 15% và 5 khối lệch hướng > 15° (chủ yếu Pedestrian, 2 Car). Hai bên khác nhau chủ yếu ở cách hiểu vùng gán (vật nào được tính là “thấy trong camera” và nằm trong 40 m), không phải khác lớp.

- **Phase 2 (tracking & `gid`):** Trong `nop_bai/p2/1.json`, tôi gộp khối của khúc 0–4 thành **19 Track** (15 Pedestrian, 3 Car, 1 Cyclist):
  - 16 Track chạy liên tục frame 0–4, 3 Track chạy frame 1–4 (vật xuất hiện từ frame 1); gộp đủ mọi frame, không bỏ cách frame.
  - Đặt **Outside** tại frame 5 cho cả 19 Track (frame đầu tiên ngoài khúc của tôi).
  - 10 khối Pedestrian chỉ có ở 1 frame được giữ ở dạng `CUBOID SHAPE` (frame 0: 3, frame 1: 2, frame 2: 2, frame 3: 2, frame 4: 1).
  - So với bản gốc `nop_bai/p2/goc/1.json`, bản sau sửa bỏ một cờ **Outside** đặt nhầm ở frame 2 của một Track Car (xe vẫn còn trong vùng đến frame 4).
  - Trong khúc 0–4 không có vật nào bị che hẳn rồi hiện lại nên không cần dùng **Occluded**.
  - Trường `gid` trong bản xuất hiện tại vẫn để trống.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác (nếu có): `nhom_p1.json` (bản ghép Phase 1), `khac_biet_p1.csv` (60 dòng bất đồng), `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

**Làm được:**

- Kích thước khối Car, Pedestrian, Cyclist bám sát kích thước tham khảo; lớp gán nhất quán, không có khối lớp lạ.
- Sửa theo kiểm chéo bằng cách bổ sung, không xóa hay ghi đè bản gốc; bản `goc/` giữ nguyên để chấm cá nhân.
- Track trong khúc 0–4 liền mạch, mỗi vật một Track, Outside đặt thống nhất tại frame ra khỏi khúc.

**Cần cải thiện:**

- Bản gốc thiếu 20/101 khối (khoảng 20%), chủ yếu người đi bộ. Độ phủ là điểm yếu nhất của tôi ở Phase 1.
- Frame gối 4 còn 25 bất đồng với người 2, nhiều nhất trong ba chỗ nối. Lẽ ra hai người nên so frame 4 ngay sau khi gán xong thay vì đợi đến lúc ghép.
- Thuộc tính `occlusion`, `truncated` để mặc định cho toàn bộ khối, chưa phản ánh vật bị che hay bị cắt mép ảnh.
- `gid` chưa được điền vào Track Phase 2. Là người 1, tôi cần cấp `gid` 1..n và ghi vào `SO_ID.csv` để các bạn sau nhận số tại frame gối.
- Là trưởng nhóm, tôi chưa lập kịp `QUYET_DINH.md` và `KIEM_CHEO.md` ở thư mục gốc, nên các quyết định và lỗi kiểm chéo chưa có văn bản ghi lại.

**Bài học:**

- Quy ước “thấy thì gán” quá chung: phần lớn bất đồng ở frame 4 là chuyện vật có thuộc vùng gán hay không. Lần sau nhóm nên chốt cụ thể ngay từ bước hiệu chỉnh: vật ngoài khung camera có gán không, đếm 10 điểm LiDAR thế nào, vật gần mốc 40 m xử lý ra sao.
- Ghi sổ (`QUYET_DINH.md`, `KIEM_CHEO.md`, `SO_ID.csv`) ngay khi chốt hoặc phát hiện lỗi, không để dồn cuối buổi.
- Điền `gid` ngay khi Merge từng Track, tránh xuất tệp còn trống ID.
- Soi đủ ba hình chiếu và xem lại toàn khung camera trước khi chuyển frame để giảm sót vật nhỏ như người đi bộ.
