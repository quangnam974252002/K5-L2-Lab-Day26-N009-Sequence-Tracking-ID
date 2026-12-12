# Sổ quyết định

Các quy tắc dưới đây áp dụng theo `GUIDELINE.md`. Chỉ bổ sung quyết định mới khi nhóm gặp ca chưa được guideline quy định và đã cùng thống nhất.

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---:|---|---|---|---|
| 1 | Tất cả frame, mọi vật | Khi nào đưa vật vào gán? | Gán vật thấy trong ảnh camera, cách xe ghi hình tối đa 40 m và có ít nhất 10 điểm LiDAR; không gán bóng phản chiếu. | Trần Đức Hải (STT 2) |
| 2 | Tất cả frame, xe | Chọn lớp nào cho từng loại xe? | Sedan/hatchback/SUV/MPV chở người → `Car`; xe thùng kín/minibus nhỏ → `Van`; xe tải/đầu kéo → `Truck`; rơ-moóc rời không đầu kéo không gán. | Trần Đức Hải (STT 2) |
| 3 | Tất cả frame, người và xe đạp | Phân biệt `Pedestrian` và `Cyclist` thế nào? | Người đứng/đi/chạy hoặc dắt xe đạp → `Pedestrian`; người đang ngồi trên xe đạp → một khối `Cyclist` gồm cả người và xe; xe đạp dựng không người thì không gán. | Trần Đức Hải (STT 2) |
| 4 | Tất cả frame, cuboid | Khối bao gồm những phần nào? | Ôm sát thân; bỏ gương và ăng-ten; người đi bộ tính cả balô/túi đang mang. Đáy khối chạm mặt đường, không lơ lửng hoặc ăn xuống đất. | Trần Đức Hải (STT 2) |
| 5 | Frame vật bị khuất một phần | Vẽ khối theo phần nhìn thấy hay kích thước thật? | Vẽ theo kích thước thật, không co theo đám điểm; ước lượng từ frame thấy rõ nhất. Hướng theo đầu xe hoặc mặt người; nếu không rõ thì dựa hướng di chuyển ở frame trước/sau. | Trần Đức Hải (STT 2) |
| 6 | Tất cả frame, thuộc tính `occlusion` | Gán mức che khuất ra sao? | `0`: thấy gần đủ; `1`: bị che dưới một nửa; `2`: bị che quá nửa. Chỉ dùng khi vật vẫn còn ít nhất 10 điểm LiDAR. | Trần Đức Hải (STT 2) |
| 7 | Tất cả frame, thuộc tính `truncated` / `uncertain` | Khi nào bật hai thuộc tính này? | `truncated=có` khi vật bị cắt ở mép ảnh; `uncertain=có` khi chưa chắc lớp hoặc kích thước. Nếu không thì đặt `không`. | Trần Đức Hải (STT 2) |
| 8 | Phase 2, vật bị che hẳn rồi hiện lại | Có tách Track hoặc cấp `gid` mới không? | Giữ một Track và một `gid`; tại frame nội suy bị che hoàn toàn dùng trạng thái CVAT `Occluded (Q hoặc /)`. Thuộc tính `occlusion` chỉ nhận `0/1/2`, không thay cho trạng thái này. | Trần Đức Hải (STT 2) |
| 9 | Phase 2, vật ra khỏi vùng gán | Đánh dấu lúc nào? | Dùng `Outside (O)` tại frame đầu tiên vật không còn trong vùng gán. Nếu vật quay lại và nhận ra chắc chắn là vật cũ thì giữ `gid`; nếu không chắc thì cấp `gid` mới và ghi quyết định bổ sung. | Trần Đức Hải (STT 2) |
| 10 | Phase 2, cùng một Track | Kích thước/lớp có thay đổi theo frame không? | Giữ nguyên kích thước và lớp xuyên suốt Track; người đi bộ cho phép dài/rộng lệch tối đa 0,2 m do bước chân. | Trần Đức Hải (STT 2) |
