# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 3, 7, 11, 16 (các khối tại ranh giới khúc) | Đồng bộ khối tại 4 frame gối giữa 5 khúc (`0–3`, `3–7`, `7–11`, `11–16`, `16–24`) thế nào? | Giữ thống nhất số lượng vật, nhãn lớp, kích thước (lệch ≤ 15%), hướng (lệch ≤ 15°) và `gid` tại cả 4 frame gối để `tools/ghep.py` ghép đạt `0` dòng bất đồng. | Dũng / Khởi |
| 2 | Frame 0–13, người đi xe đạp (`gid 8`) | Giữ một lớp xuyên suốt hay tách lớp ở các frame đầu? | Gán thống nhất một lớp `Cyclist` (một khối bao cả người và xe đạp) xuyên suốt từ frame `0` đến `13`, không đổi lớp giữa chừng trong cùng Track. | Dũng |
| 3 | Frame 0, 11, 16, 23 (`gid 7, 20, 22, 25`) | Vật chỉ xuất hiện đúng 1 frame trong khúc không dùng `Merge (M)` trên CVAT được thì xử lý sao? | Giữ nguyên dạng `CUBOID SHAPE` và điền `gid` trực tiếp trong mục `DETAILS` để `tools/ghep.py --track` tự chuyển thành Track có `gid` hợp lệ. | Mạnh / Dũng |
| 4 | Frame 8–11 (`gid 9, 10, 12, 13`) và Frame 15, 21 (`gid 21, 24`) | Xử lý các lượt hiển thị người đi bộ không còn đủ điều kiện và đánh số lại `gid` ra sao sau khi rà Job 80? | Ngắt hiển thị các frame không đạt (`gid 9, 12, 13` từ frame `8`; `gid 10` từ frame `10`; `gid 21` bỏ frame `15`). Bỏ khối `gid 24` ở frame `21` và rút `gid 24` khỏi `SO_ID.csv`, giữ nguyên số hiệu `24` `gid` còn lại (`1–23, 25`) để không xáo trộn ID liên khúc. | Khởi / Mạnh |
| 5 | Frame 12, 15–16, 18–24 (`gid 1, 2, 3`) | Nhóm người đi bộ đi sát nhau từ đầu đến cuối chuỗi bị hụt frame trung gian và lệch tâm xử lý thế nào? | Giữ nguyên một Track và một `gid` xuyên suốt frame `0–24`, bổ sung hiển thị bị thiếu (`gid 1` ở frame `16`; `gid 2` ở frame `15, 18, 21`) và căn lại tâm 20 cặp frame–`gid` (`0,070–0,680 m`). | Khởi |
