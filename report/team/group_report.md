# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Nhóm T018, 5 thành viên.
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm chia 25 frame thành 5 khúc, dùng chung các frame gối 3, 7, 11 và 16. Phase 1 đã chốt ở commit `160180e`. Khởi rà và chỉnh Phase 2 ở CVAT Task 84 · Job 80. Bản cập nhật được cắt lại theo 5 khúc và ghép bằng `tools/ghep.py --track`.

Chưa có biên bản ghi số liệu hiệu chỉnh ở frame 0 và 12. Lần đối chiếu này dùng dữ liệu trước và sau chỉnh. Người kiểm chéo độc lập chưa được ghi nhận.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Bản đối chiếu | Số dòng bất đồng khi ghép | Ghi chú |
|---|---|---:|---|
| Phase 1 | Bản đã chốt `160180e` | 0 | Chưa có số liệu lần ghép đầu. |
| Phase 2 | Bản trong Git trước khi cập nhật Job 80 | 0 | So 5 file đã có. |
| Phase 2 | Bản vừa trích từ Job 80 | 0 | So 5 file sau khi cắt lại. |

Số khối hiển thị thay đổi từ **291 xuống 279** trên 25 frame. Có 16 cặp frame–gid thôi hiển thị, 4 cặp bắt đầu hiển thị và 20 cặp dịch tâm. Sổ ID còn **24 gid đang dùng**. Gid 24 biến mất khỏi bản mới, các gid còn lại giữ số cũ. Các số thay đổi mô tả hai phiên bản; số dòng bất đồng đo khác biệt tại frame gối.

## 4. Ba ca cần đối chiếu

1. **Frame 8–11, gid 9, 10, 12 và 13.** Bản mới bỏ 14 lượt hiển thị của nhóm người đi bộ. Gid 10 chỉ bỏ ở frame 10 và 11.
2. **Frame 12 và 15–24, gid 1, 2, 3.** Có 20 lượt dịch tâm. Mức dịch lớn nhất là 0,680 m ở frame 12, gid 2. Gid 1 và 2 cũng hiện thêm tại bốn cặp frame–gid.
3. **Frame 15 và 21, gid 21 và 24.** Gid 21 thôi hiện ở frame 15. Gid 24 không còn hiện trong chuỗi và được bỏ khỏi sổ ID đang dùng.

## 5. Tổng hợp đóng góp

Khởi rà và chỉnh bản Phase 2 trong CVAT. Chuỗi cập nhật có nhãn hỗ trợ và chỉnh sửa của người dùng. Các thay đổi quan sát được giữa hai tệp ghi trong [KIEM_CHEO.md](../../KIEM_CHEO.md). Phân công xem trong [TEAM.md](../../TEAM.md).

Các tệp `p2/goc/3.json`, `4.json` và `5.json` giữ nguyên nội dung bản đã có. `p2/goc/1.json` và `2.json` là snapshot từ bản Phase 2 trên commit `160180e`, trước lần cập nhật Job 80. Hai snapshot này dùng làm mốc so sánh trước và sau.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Ghi ngay frame và gid mỗi khi bật hoặc tắt hiển thị hay kéo lại khối. Lưu snapshot trước khi chỉnh để lần kiểm chéo có thể đối chiếu trực tiếp.
