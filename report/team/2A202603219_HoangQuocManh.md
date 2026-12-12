# Báo cáo cá nhân — Hoàng Quốc Mạnh (2A202603219)

## 1. Thông tin thành viên

- Họ tên: Hoàng Quốc Mạnh
- MSSV: `2A202603219`
- GitHub: `@quocmanh0502`
- STT trong nhóm (khớp `2.json`): `2`
- Khúc phụ trách (frame): `3–7`
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`: quản lý `gid`, lớp, mô tả, frame đầu/cuối và người cấp)

## 2. Phần việc phụ trách

- Phụ trách dữ liệu gán nhãn và tracking cho khúc `2` (frame `3–7`), nối tiếp frame gối `3` từ STT `1` và bàn giao frame gối `7` cho STT `3`.
- Quản lý sổ `SO_ID.csv` cho toàn bộ các đối tượng xuất hiện xuyên suốt 25 frame, đảm bảo mỗi đối tượng giữ đúng một `gid` số nguyên dương và không trùng lớp.

## 3. Đóng góp cụ thể

- **Quy ước & đồng bộ biên:** Đối chiếu các khối tại frame gối `3` (với STT `1`) và frame gối `7` (với STT `3`), thống nhất cách ghi `gid` cho cả `CUBOID TRACK` lẫn `CUBOID SHAPE` 1-frame.
- **Phase 1 (cuboid):** Commit bản gốc và bản làm việc khúc `3–7` (commit `602294b`, `579213f`) gồm `73` khối (`46 Pedestrian`, `18 Car`, `5 Van`, `4 Cyclist`), khớp `0` dòng bất đồng tại frame `3` và `7` khi ghép `nop_bai/p1/nhom.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm tra tính liên tục của các Track người đi bộ và xe đi qua đoạn `3–7`; cập nhật lại `SO_ID.csv` từ `25` xuống `24` `gid` đang dùng sau đợt rà soát Job 80 (rút `gid 24` không còn hiển thị và cập nhật `frame_cuoi` của `gid 9, 10, 12, 13` cùng `frame_dau` của `gid 21`).
- **Phase 2 (tracking & `gid`):** Hoàn thiện `nop_bai/p2/2.json` với `16` Track và `1` Shape, kế thừa `gid` từ khúc `1` tại frame `3` và cấp mới `gid 18` (`Car`, tâm đầu `(40.0, 5.4) m`, xuất hiện frame `4–6`).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `SO_ID.csv`, `QUYET_DINH.md`, lịch sử commit `602294b` và `579213f`

## 5. Tự đánh giá và bài học rút ra

- Khi có đối tượng bị loại bỏ ở bước rà soát cuối (`gid 24`), việc rút mã đó khỏi `SO_ID.csv` nhưng giữ nguyên số hiệu các `gid` còn lại (`1–23, 25`) là cách an toàn nhất để tránh làm lệch ID dây chuyền giữa 5 thành viên.
- Cần đặt tên tệp trong `goc/` theo đúng `<STT>.json` (`2.json`) thay vì MSSV để khớp trực tiếp với công cụ `tools/kiem_tra.py`.
