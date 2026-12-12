# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 2 | Khởi rà bản CVAT | 8–11 | Pedestrian, gid 9, 10, 12, 13 | Bản mới bỏ 14 lượt hiển thị. Gid 9, 12, 13 ở frame 8–11 và gid 10 ở frame 10–11. | Có trong bản CVAT mới |
| 2 | Khởi rà bản CVAT | 15, 21 | Pedestrian, gid 21 và 24 | Gid 21 thôi hiện ở frame 15. Gid 24 thôi hiện ở frame 21 và toàn chuỗi không còn dùng gid này. | Đã cập nhật sổ ID |
| 2 | Khởi rà bản CVAT | 15, 16, 18, 21 | Pedestrian, gid 1 và 2 | Bản mới hiện thêm gid 1 ở frame 16 và gid 2 ở frame 15, 18, 21. | Có trong bản CVAT mới |
| 2 | Khởi rà bản CVAT | 12, 15–16, 18–24 | Pedestrian, gid 1, 2, 3 | Dịch tâm tại 20 cặp frame–gid, từ 0,070 đến 0,680 m. | Đã đối chiếu bản trước và sau |
| 2 | Đối chiếu bằng `tools/ghep.py` | 3, 7, 11, 16 | Khối ở frame gối | Hai khúc kề nhau khớp lớp, hình học và gid tại frame gối. | 0 dòng bất đồng khi ghép |

Các dòng trên ghi nhận lần rà và chỉnh của Khởi từ CVAT Task 84 · Job 80. Người kiểm chéo độc lập chưa được ghi nhận.
