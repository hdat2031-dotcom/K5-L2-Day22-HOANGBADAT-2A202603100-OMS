# Báo cáo cá nhân Day 22 OMS

**Họ tên:** Phạm Hoàng Minh 
**MSSV:** 2A202603064
**Vai trò:** Person A – Annotator

## 1. Phần việc phụ trách

Phụ trách gán nhãn dữ liệu OMS và Pose cho nhóm ảnh được phân công:

- **OMS:** 5 ảnh, từ `d22_wb01.jpg` đến `d22_wb05.jpg`.
- **Pose:** 4 ảnh gồm `d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg`, `d22_wb05.jpg`.

Các loại nhãn đã thực hiện:

- **OMS:**
  - `person`: Người ngồi trong xe.
  - `child_seat`: Ghế trẻ em.
  - `item`: Đồ vật trong xe.
  - Thiết lập các thuộc tính như vị trí ghế (`seat`), độ tuổi (`age`), trạng thái dây an toàn (`belt`) và đánh dấu cần xem xét (`can_review`).

- **Pose:**
  - Gán nhãn bộ khung xương người với 17 keypoints.
  - Thiết lập thuộc tính vị trí ghế (`seat`).
  - Xác định trạng thái các điểm: `visible`, `occluded`, `outside`.

Đã tạo và hoàn thành annotation trên CVAT:
- OMS Task ID: `42`.
- Pose Task ID: `43`.

## 2. Đóng góp và kiểm chéo

- Chuẩn bị dữ liệu cá nhân từ manifest của nhóm, kiểm tra thông tin ảnh và SHA-256 trước khi sử dụng.
- Tạo hai task CVAT riêng cho phần việc được phân công, cấu hình nhãn và upload dữ liệu.
- Hoàn thành gán nhãn OMS và Pose theo hướng dẫn của bài thực hành.
- Thực hiện export annotation từ CVAT dưới định dạng CVAT for images 1.1.

**Kiểm chéo:** Hoàn thành phần annotation cá nhân. Phần kiểm tra chéo annotation của thành viên khác sẽ được cập nhật theo kết quả phối hợp và phân công QC của nhóm.

**Một vấn đề kỹ thuật đã xử lý:** Sau khi upload dữ liệu OMS thành công, script gặp lỗi 404 khi truy vấn danh sách job do sử dụng sai endpoint API. Đã điều chỉnh endpoint sang `/api/jobs?task_id=...`, sau đó xác nhận task Pose tạo thành công và có 1 job.

## 3. Bằng chứng

| Nội dung | Bằng chứng |
|---|---|
| OMS annotation | CVAT Task ID `42` |
| Pose annotation | CVAT Task ID `43` |
| OMS export | `~/Downloads/42.zip` |
| Pose export | `~/Downloads/43.zip` |
| File OMS XML | `exports/before/oms.xml` |
| File Pose XML | `exports/before/pose.xml` |
| Manifest dữ liệu cá nhân | `work/person_a/oms/images.jsonl`, `work/person_a/pose/images.jsonl` |
| Script chuẩn bị dữ liệu | `prepare_person_a.py` |
| Script tạo task CVAT | `create_person_a_tasks.py` |

**Kết luận:** Đã hoàn thành phần gán nhãn cá nhân gồm 5 ảnh OMS và 4 ảnh Pose, đồng thời export dữ liệu annotation từ CVAT để chuyển sang bước kiểm tra chất lượng và hoàn thiện bài nộp Day 22.