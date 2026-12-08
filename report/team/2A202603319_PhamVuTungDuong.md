# Báo cáo cá nhân Day 22 OMS

- **Họ tên**: Phạm Vũ Tùng Dương
- **MSSV**: `2A202603319`
- **Nhóm**: Nhom07 (`K5-L2` — Ca chiều, mã gói `class-b-student`)
- **Vai trò**: Double Annotator (Người D)

## Phần việc phụ trách

Thực hiện gán nhãn **độc lập lần 2 trực tiếp từ ảnh gốc** (không mở prelabel `data/prelabels/work_noisy.xml` và không xem kết quả lượt gán 1 trước khi hoàn tất) theo [docs/GUIDELINE.md](../../docs/GUIDELINE.md) và seat map [config/seat_maps/zoe_rear.json](../../config/seat_maps/zoe_rear.json):

1. **OMS (5 ảnh, 14 box)**: `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg` (gán đầy đủ `person`, `child_seat`, `item`, `seat` trong tập `S3`/`S4`/`S5`, `age`, `belt`, `can_review`, `occluded`).
2. **Pose 17 (3 ảnh, 4 skeleton)**: `d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg` (mỗi người đủ scope có 1 skeleton nhãn `person`, thuộc tính `seat` khớp với box `person` trên cùng ghế và đủ 17 điểm theo phía ảnh).
3. **Bàn giao & chuẩn hóa**: Xuất 2 tệp CVAT for images 1.1 XML độc lập (đã bỏ `<meta>`), chạy `oms_lab normalize` và `oms_lab check`, lập ghi chú bàn giao cho Reviewer (Người E — Hoàng Bá Đạt) để đối chiếu với lượt 1 trước khi chốt `exports/after/`.

## Đóng góp và kiểm chéo

- **Tổng hợp kết quả gán độc lập**:
  - **OMS**: Đã gán 14 box trên 5 ảnh (`6 person`, `7 child_seat`, `1 item`). Tất cả 4 box trẻ em (`d22_wb08.jpg` S3, `d22_wb13.jpg` S3, `d22_wb15.jpg` S5, `d22_wb17.jpg` S3) đều được bật `can_review=true` đúng quy định.
  - **Pose 17**: Đã gán 4 skeleton trên 3 ảnh (`d22_wb08.jpg` S3 & S5, `d22_wb13.jpg` S3, `d22_wb20.jpg` S5). Kiểm tra theo phía ảnh: ID chẵn bên phải ảnh, ID lẻ bên trái ảnh; điểm ngoài khung ở `d22_wb08.jpg` S5 (ID `16`, `17`) đặt `outside=1`.
- **Các ca khó đã xử lý và đánh dấu để Reviewer đối chiếu**:
  1. `d22_wb13.jpg` (`S3`): Ảnh có vùng ghế S3 rất tối và trẻ sơ sinh nằm ngửa trong nôi. Đã đối chiếu ảnh gốc và ảnh zoom tăng sáng để xác định chính xác vùng box `person` (`[175, 383, 338, 585]`), giữ `belt=unknown` và `can_review=true` do vùng tối không đủ bằng chứng dây an toàn. Với Pose 17 (`b3c031e8f6ed0651-p1`), phần tất trắng, gối, hông và vai quan sát được (`8 visible`), còn 5 mốc đầu (ID `1–5`) và khuỷu/cổ tay (ID `8–11`) nằm trong bóng tối sâu nên đánh dấu `occluded` (`9 occluded`), gửi ghi chú để Reviewer đối chiếu độ sáng gốc với lượt 1.
  2. `d22_wb15.jpg` (`S3`): Người lớn nghiêng người về phía trước/trái ảnh nên phần ngực bị khuất, nhưng dây an toàn đỏ của ghế `S3` nhìn thấy rõ đang treo thẳng dọc bên trụ ghế không thắt qua người (`belt=not_fastened`, `occluded=1`); đã ghi chú để Reviewer đối chiếu nếu lượt 1 gán `unknown`.
  3. `d22_wb17.jpg` (`S5`) & `d22_wb20.jpg` (`S3`): Có ghế trẻ em trống không có người ngồi; đã gán đầy đủ `child_seat` (`S5` ở `d22_wb17.jpg`) và chỉ gán 1 skeleton cho người ngồi tại `S5` ở `d22_wb20.jpg`.
- **Ghi nhận sử dụng công cụ AI (theo [RULES.md](../../RULES.md))**: Đã được giảng viên cho phép dùng AI hỗ trợ quá trình thực hiện; AI hỗ trợ dựng XML chuẩn định dạng CVAT 1.1, tạo ảnh preview vẽ đè box/skeleton và chạy kiểm tra tự động bằng `oms_lab`. Toàn bộ tọa độ, thuộc tính nhãn và các điểm Pose đã được kiểm tra lại trực quan trên ảnh gốc/ảnh zoom và đối chiếu theo `docs/GUIDELINE.md`.

## Bằng chứng

- **Tệp bàn giao độc lập cho Reviewer (lưu cục bộ trong `work/double_annotator/`)**:
  - `work/double_annotator/oms_double_2A202603319.xml` (5 ảnh: `d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`)
  - `work/double_annotator/pose_double_2A202603319.xml` (3 ảnh: `d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`)
  - `work/double_annotator/handoff_notes_2A202603319.md` (bảng chi tiết 14 box, 4 skeleton và các điểm cần đối chiếu)
  - `work/double_annotator/previews/` (ảnh overlay trực quan cho toàn bộ 5 ảnh OMS và 3 ảnh Pose)
- **Kết quả kiểm tra bằng `oms_lab`** (sau lần chỉnh sửa cuối):
  - `pytest -q`: `33 passed`
  - `oms_lab preflight --config config/lab.yaml`: `"status": "OFFLINE_READY"`, `"images": "ok"`, `"seat_map": "zoe_rear_v1"`, `"problems": []`
  - `oms_lab check` (OMS): `{"n_images": 5, "n_boxes": 14, "n_poses": 0, "n_error": 0, "n_review": 4}` (4 cảnh báo `R_PENDING` tương ứng đúng 4 box trẻ đã bật `can_review=true`: `845c2db7baf30990-b2`, `b3c031e8f6ed0651-b2`, `1d68e48fb28ae4c4-b3`, `6ff1d6acf6ed5832-b2`; `0 ERROR`, `0 R_CHILD_REVIEW_FLAG`)
  - `oms_lab check` (Pose): `{"n_images": 3, "n_boxes": 0, "n_poses": 4, "n_error": 0, "n_review": 0}` (`0 ERROR`, `0 R_SCOPE`, `reject_metadata=True` đạt)
- **Lệnh chạy lại**:

```bash
.venv/bin/python -m oms_lab normalize --input work/double_annotator/oms_double_2A202603319.xml --manifest qc/pack_manifest.jsonl --out work/double_annotator/norm_oms
.venv/bin/python -m oms_lab check --input work/double_annotator/norm_oms --out work/double_annotator/report_oms --config config/lab.yaml --fail-on-confirmed-errors

.venv/bin/python -m oms_lab normalize --input work/double_annotator/pose_double_2A202603319.xml --manifest qc/pack_manifest.jsonl --out work/double_annotator/norm_pose
.venv/bin/python -m oms_lab check --input work/double_annotator/norm_pose --out work/double_annotator/report_pose --config config/lab.yaml --fail-on-confirmed-errors
```
