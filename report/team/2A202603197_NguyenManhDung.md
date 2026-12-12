# Báo cáo cá nhân — Nguyễn Mạnh Dũng (2A202603197)

## 1. Thông tin thành viên

- Họ tên: Nguyễn Mạnh Dũng
- MSSV: `2A202603197`
- GitHub: `@ngmanhdunggg`
- STT trong nhóm (khớp `3.json`): `3`
- Khúc phụ trách (frame): `7–11`
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`: ghi nhận các ca khó và quy ước chốt của nhóm)

## 2. Phần việc phụ trách

- Phụ trách khúc `3` ở giữa chuỗi (frame `7–11`), kết nối frame gối `7` với STT `2` và frame gối `11` với STT `4`.
- Ghi nhận các quy ước áp dụng chung vào `QUYET_DINH.md` để đảm bảo tính nhất quán về nhãn lớp, xử lý khối 1-frame và xử lý Track người đi bộ qua đoạn giữa chuỗi.

## 3. Đóng góp cụ thể

- **Quy ước guideline (`QUYET_DINH.md`):** Hệ thống hóa 5 quyết định của nhóm về đồng bộ 4 frame gối, giữ nguyên lớp `Cyclist` xuyên suốt cho `gid 8` (`frame 0–13`), gán `gid` trên `CUBOID SHAPE` 1-frame và quy tắc ngắt Track khi vật không còn đủ điều kiện hiển thị.
- **Phase 1 (cuboid):** Hoàn thành và đẩy đúng chuẩn tên cả `nop_bai/p1/goc/3.json` lẫn `nop_bai/p1/3.json` (commit `adbe888`) với `78` khối (`51 Pedestrian`, `17 Car`, `5 Van`, `5 Cyclist`), đạt `0` bất đồng ở cả hai đầu frame gối `7` và `11`.
- **Kiểm chéo & sửa lỗi:** Đối chiếu sự thay đổi trong khúc `7–11` giữa bản gốc `nop_bai/p2/goc/3.json` (`17` Track, `1` Shape) và bản sau rà Job 80 `nop_bai/p2/3.json` (`14` Track, `2` Shape), trong đó đã lược bỏ 14 lượt hiển thị không còn hợp lệ của nhóm người đi bộ `gid 9, 12, 13` (frame `8–11`) và `gid 10` (frame `10–11`).
- **Phase 2 (tracking & `gid`):** Kế thừa các Track từ frame gối `7`, cấp mới `gid 19` (`Car`, frame `9–24`) và `gid 20` (`Pedestrian` 1-frame tại frame `11`), khớp hoàn toàn với `SO_ID.csv` và frame gối `11` của STT `4`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`, commit `adbe888`

## 5. Tự đánh giá và bài học rút ra

- Khúc giữa chuỗi (`7–11`) là nơi nhiều người đi bộ bắt đầu khuất hoặc rời khỏi vùng quan sát hợp lệ; nếu không chốt rõ thời điểm kết thúc Track (`Outside`) thì rất dễ giữ thừa khối nội suy sang các frame sau.
- Việc đối chiếu song song point cloud với ảnh camera giúp giữ ổn định nhãn `Cyclist` (`gid 8`) và tránh nhầm lẫn giữa các cụm người đi bộ đi sát nhau.
