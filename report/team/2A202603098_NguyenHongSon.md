# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Nguyễn Hồng Sơn
- **MSSV:** 2A202603098
- **Nhóm:** Nhom07 — K5-L2 Ca chiều (`class-b-student`)
- **Vai trò:** Annotator (Người C)

## Phần việc phụ trách

- **Phạm vi ảnh:** 10 ảnh bài làm ca chiều `d22_wb11.jpg` – `d22_wb20.jpg` (Job 3 & Job 4 trong task OMS, kích thước `960x640`, camera `sviro_zoe_rear`, seat map `zoe_rear_v1`).
- **Loại nhãn:** Sửa prelabel `data/prelabels/work_noisy.xml` cho toàn bộ 3 lớp OMS (`person`, `child_seat`, `item`) và các thuộc tính (`seat`, `age`, `belt`, `can_review`, cờ `occluded`). Không phụ trách gán Pose.
- **Kết quả kiểm tra cục bộ (`oms_lab normalize` & `oms_lab check`):** 10 ảnh, tổng 23 box, `n_error = 0`, `n_review = 5` (đều là `R_PENDING` do bật `can_review=true` trên 5 box trẻ em theo đúng guideline).

## Đóng góp và kiểm chéo

1. **Sửa toàn bộ 4 lỗi checker phát hiện sẵn trên `work_noisy.xml`:**
   - `d22_wb11.jpg` (`E_SEAT_LAYOUT`): Đổi box `person` đang gán sai `seat=S1` về `seat=S3`, cập nhật `belt=not_fastened`, `occluded=0` và vẽ bổ sung box `person` bị thiếu ở `S5` (`age=adult`, `belt=not_fastened`, `can_review=false`).
   - `d22_wb12.jpg` (`E_SCHEMA`): Bổ sung thuộc tính `belt=not_fastened` bị thiếu cho `person` ở `S3` (`occluded=0`); sửa box ở `S5` bị gán nhầm thành `person` (`belt=fastened`) về đúng lớp `item` (`seat=S5`).
   - `d22_wb14.jpg` (`R_DUP_SEAT`): Xóa 1 box `person` bị vẽ trùng đè lên nhau ở `S3`, giữ lại 1 box `person` duy nhất (`seat=S3`, `age=adult`, `belt=not_fastened`, `can_review=false`).
   - `d22_wb19.jpg` (`E_SCHEMA`): Bổ sung thuộc tính `belt=not_fastened` cho `person` ở `S5` (và chỉnh box ôm khít phần nhìn thấy); sửa box ở `S3` bị gán nhầm thành `person` về đúng lớp `item` (`seat=S3`).
2. **Rà soát bằng mắt và sửa các lỗi ẩn trên 10 ảnh (các lỗi checker không tự bắt):**
   - Bổ sung box `person` (`age=child`, `can_review=true`, `belt=not_fastened`) bị bỏ sót trên ghế trẻ em tại `d22_wb13.jpg` (`S3`), `d22_wb17.jpg` (`S3`), `d22_wb18.jpg` (`S3`) và `d22_wb20.jpg` (`S5`).
   - Sửa nhãn tuổi bị gán nhầm `age=adult` → `age=child` (bật `can_review=true`) và vẽ bổ sung `child_seat` (`S5`, `occluded=1`) bị thiếu ở `d22_wb15.jpg`.
   - Sửa box `item` bị gán nhầm thành `person` ở `d22_wb16.jpg` (`S3`), và xóa box `child_seat` thừa ở `S5` trong `d22_wb18.jpg`.
3. **Ca tiêu biểu đã giải quyết (`d22_wb15.jpg`):**
   - Trong `work_noisy.xml`, người ngồi tại `S5` bị gán sai thành `person` (`age=adult`, `belt=unknown`, `can_review=false`) và bị thiếu hoàn toàn box `child_seat`. Khi đối chiếu ảnh gốc và guideline, đã sửa lại box `person` thành `age=child`, `belt=not_fastened`, bật `can_review=true`, đồng thời vẽ bổ sung box `child_seat` (`seat=S5`, `occluded=1`) và tinh chỉnh lại tọa độ box.
4. **Phối hợp kiểm chéo:**
   - Gán độc lập và không xem bản gán của Người D (Phạm Vũ Tùng Dương) trên các ảnh trùng (`d22_wb11`, `d22_wb13`, `d22_wb15`, `d22_wb17`) trước khi export để Người E (Hoàng Bá Đạt) đối chiếu vào `exports/after/oms.xml`.

## Bằng chứng

- **Tệp export đã hoàn thiện:** `son_oms.zip` (`annotations.xml` cho `d22_wb11.jpg`–`d22_wb20.jpg`, tổng 23 box).
- **Kết quả chạy `oms_lab check`:**
  - `{"n_images": 10, "n_boxes": 23, "n_poses": 0, "n_error": 0, "n_review": 5}`
  - 5 cảnh báo `R_PENDING` (`can_review is set`) tương ứng với 5 box trẻ em:
    - `d22_wb13.jpg` (`b3c031e8f6ed0651-b3`)
    - `d22_wb15.jpg` (`1d68e48fb28ae4c4-b1`)
    - `d22_wb17.jpg` (`6ff1d6acf6ed5832-b2`)
    - `d22_wb18.jpg` (`7056a4b8651142f5-b2`)
    - `d22_wb20.jpg` (`899305b791615060-b1`)
- **Ảnh minh chứng sửa lỗi chính:** `d22_wb11.jpg`, `d22_wb12.jpg`, `d22_wb13.jpg`, `d22_wb14.jpg`, `d22_wb15.jpg`, `d22_wb16.jpg`, `d22_wb17.jpg`, `d22_wb18.jpg`, `d22_wb19.jpg`, `d22_wb20.jpg`.
