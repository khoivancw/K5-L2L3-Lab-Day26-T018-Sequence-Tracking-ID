# Báo cáo cá nhân — Vũ Hoàng Nam (2A202603268)

## 1. Thông tin thành viên

- Họ tên: Vũ Hoàng Nam
- MSSV: `2A202603268`
- GitHub: `@hoangnam312`
- STT trong nhóm (khớp `4.json`): `4`
- Khúc phụ trách (frame): `11–16`
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`: theo dõi biên bản kiểm chéo và đối chiếu thay đổi trước/sau sửa)

## 2. Phần việc phụ trách

- Phụ trách khúc `4` (frame `11–16`), kết nối frame gối `11` với STT `3` và frame gối `16` với STT `5`.
- Phụ trách kiểm soát chất lượng (QC), rà soát biên bản `KIEM_CHEO.md` và xác nhận `tools/ghep.py` không còn cảnh báo bất đồng giữa các khúc.

## 3. Đóng góp cụ thể

- **Đồng bộ biên:** Phối hợp kiểm tra khớp nối tại frame gối `11` và frame gối `16` để đảm bảo các đối tượng đi xuyên qua nửa sau chuỗi giữ nguyên lớp và `gid`.
- **Phase 1 (cuboid):** Cung cấp dữ liệu khúc `11–16` gồm `68` khối (`40 Pedestrian`, `19 Car`, `6 Van`, `3 Cyclist`), chuẩn hóa vào `nop_bai/p1/goc/4.json` và `nop_bai/p1/4.json`, ghép khớp `0` lỗi trong `nop_bai/p1/nhom.json`.
- **Kiểm chéo & sửa lỗi (`KIEM_CHEO.md`):** Đối chiếu bản gốc `nop_bai/p2/goc/4.json` (`13` Track, `7` Shape, commit `fe3fa99`) với bản cập nhật `nop_bai/p2/4.json` (`12` Track, `4` Shape): bỏ hiển thị sớm của `gid 21` ở frame `15`, bổ sung hiển thị `gid 1` (frame `16`) và `gid 2` (frame `15`), đồng thời căn chỉnh lại tâm `gid 1, 2, 3` tại frame `12, 15–16`.
- **Phase 2 (tracking & `gid`):** Kế thừa các `gid` truyền qua frame `11`, cấp mới `gid 21` (`Pedestrian`, frame `16–22`) và `gid 22` (`Pedestrian` xuất hiện tại frame gối `16`), khớp `0` dòng lỗi khi chạy `tools/ghep.py --track`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `SO_ID.csv`, commit `fe3fa99`, `883159a`, `5050378`

## 5. Tự đánh giá và bài học rút ra

- Tại các frame nối như frame `16`, những vật chỉ xuất hiện đúng 1 frame trong khúc (`gid 22`) hoặc mới bắt đầu xuất hiện (`gid 21`) rất dễ bị lệch trạng thái ẩn/hiện giữa hai người kề nhau nếu không kiểm tra lại trên bản ghép 25 frame bằng chế độ `Color by → Instance`.
- Lưu tách biệt bản `goc/` trước khi cập nhật giúp việc kiểm chứng QC giữa hai phiên bản minh bạch và truy vết được chính xác từng cặp frame–`gid`.
