# Báo cáo cá nhân — Vũ Tiến Vinh (2A202603269)

## 1. Thông tin thành viên

- Họ tên: Vũ Tiến Vinh
- MSSV: `2A202603269`
- GitHub: `@TienVinh03`
- STT trong nhóm (khớp `5.json`): `5`
- Khúc phụ trách (frame): `16–24`
- Vai trò trong nhóm: Kiểm hướng và kích thước (rà soát độ ổn định kích thước, hướng khối ở các frame gối và trong `khac_biet*.csv`)

## 2. Phần việc phụ trách

- Phụ trách khúc `5` cuối chuỗi (frame `16–24`, gồm 9 frame), nối tiếp tại frame gối `16` với STT `4`.
- Kiểm tra độ nhất quán về kích thước (lệch ≤ 15%) và góc hướng (lệch ≤ 15°) tại 4 frame gối (`3, 7, 11, 16`) thông qua báo cáo đầu ra của `tools/ghep.py`.

## 3. Đóng góp cụ thể

- **Kiểm tra hình học tại chỗ nối:** Rà soát kết quả đối chiếu `khac_biet_p1.csv` và `khac_biet_p2.csv` để xác nhận không có cặp khối nào vượt ngưỡng lệch kích thước `15%` hoặc lệch hướng `15°` tại cả 4 frame gối.
- **Phase 1 (cuboid):** Hoàn thành dữ liệu khúc `16–24` (commit `5141242`) với `63` khối (`33 Pedestrian`, `21 Car`, `9 Van`), chuẩn hóa thành `nop_bai/p1/goc/5.json` và `nop_bai/p1/5.json`.
- **Kiểm chéo & sửa lỗi:** So sánh bản gốc `nop_bai/p2/goc/5.json` (`9` Track, `5` Shape, commit `67116ad`) với bản sau rà Job 80 `nop_bai/p2/5.json` (`9` Track, `4` Shape): loại bỏ khối `gid 24` ở frame `21` không đạt điều kiện, bổ sung hiển thị `gid 2` tại frame `18, 21` và tinh chỉnh vị trí tâm của `gid 1, 2, 3` trên đoạn `18–24`.
- **Phase 2 (tracking & `gid`):** Nhận `gid` bàn giao tại frame gối `16` (bao gồm `gid 1, 2, 3, 4, 6, 15, 16, 17, 19, 21, 22`) và cấp mới `gid 23` (`Car`, frame `19–24`) cùng `gid 25` (`Pedestrian` 1-frame tại frame `23`).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `SO_ID.csv`, commit `5141242` và `67116ad`

## 5. Tự đánh giá và bài học rút ra

- Ở đoạn cuối chuỗi (`16–24`), các xe và người đi bộ ở xa quanh ngưỡng `40–50 m` có mật độ điểm LiDAR thưa dần, nên cần kiểm tra kỹ số điểm và ảnh camera để tránh giữ nhầm khối ngoài vùng quy định (như trường hợp `gid 24` tại frame `21`).
- Giữ kích thước cuboid cố định theo Track từ các frame thấy rõ trước đó giúp hộp 3D ở cuối chuỗi không bị co nhỏ theo đám điểm bị khuất.
