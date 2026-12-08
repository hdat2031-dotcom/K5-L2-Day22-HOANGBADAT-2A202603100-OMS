# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Hoàng Bá Đạt
- **MSSV:** 2A202603100
- **Vai trò:** Nhóm trưởng / Reviewer (Người E)

## Phần việc phụ trách

- Thiết lập fork public, cài đặt môi trường `.venv`, kiểm tra `preflight` và cài gói đề ca chiều `class-b-student` (`d22_wb01.jpg`–`d22_wb20.jpg`).
- Điều phối phân công nhóm 5 người (`TEAM.md`), tạo 4 task/job trên CVAT (`class-b-Nhom07-OMS`, `class-b-Nhom07-Pose` và 2 task độc lập), tách gói việc cho các thành viên và thống nhất calibration (`d22_c01`–`d22_c04`).
- Thực hiện review toàn bộ 20 ảnh OMS và 8 ảnh Pose từ bản `exports/before`, đối chiếu với bản gán độc lập lần 2 của Người D (`5` ảnh OMS, `3` ảnh Pose) và kiểm chéo thêm bản export riêng của Người A, sửa chốt thành bản cuối `exports/after`.
- Chạy toàn bộ pipeline kiểm tra (`normalize`, `check --fail-on-confirmed-errors`, `compare`, `strip-metadata`, `verify-submission`), hoàn thiện `qc/qc_form.csv`, `qc/review_log.csv`, `report/team/group_report.md` và gắn tag nộp bài `day22-submission`.

## Đóng góp và kiểm chéo

- Kiểm tra sơ bộ prelabel `work_noisy.xml` (phát hiện sẵn 3 `ERROR` tại `d22_wb11`, `d22_wb12`, `d22_wb19` và 1 `REVIEW` `R_DUP_SEAT` tại `d22_wb14` để cảnh báo Người C trước khi sửa).
- Kiểm chéo bản gán chính `exports/before` với bản gán độc lập của Người D (Phạm Vũ Tùng Dương) và soi trực quan toàn bộ 20 ảnh (bao gồm ảnh tăng sáng vùng tối):
  - Khôi phục **3 box trẻ em bị bỏ sót** tại `d22_wb13.jpg` (`S3`), `d22_wb17.jpg` (`S3`) và `d22_wb18.jpg` (`S3`), đồng thời kiểm tra ảnh tăng sáng `12x` để xác nhận `child_seat S5` ở `d22_wb18.jpg` trống.
  - Sửa **sai `seat`** của item `S5` tại `d22_wb10.jpg`, sửa **sai `seat` Pose** của skeleton #2 tại `d22_wb03.jpg` (`S3` → `S5`), siết lại box `child_seat S3` tại `d22_wb08.jpg` (`ytl=210.00`), mở `ytl=145.00` cho `person S5` tại `d22_wb09.jpg`, xử lý bất đồng `belt=not_fastened` tại `d22_wb15.jpg` (`S3`), và bật `can_review=true` cho tất cả 8 box trẻ (`0 R_CHILD_REVIEW_FLAG`).
- **Một ca cụ thể đã giải quyết:** Tại 5 skeleton trong `exports/before/pose.xml` (`d22_wb08.jpg` hai người, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`), toàn bộ 8 cặp điểm đối xứng bị gán ngược theo trái/phải giải phẫu thay vì quy ước phải/trái ảnh (`x_chẵn < x_lẻ`). Ngoài ra ở `d22_wb13.jpg`, trẻ sơ sinh nằm ngược trong nôi tối bị bỏ sót box OMS và đánh `visible` cho cả vùng đầu/tay trong bóng tối. Tôi đã đảo chuẩn toàn bộ 8 cặp ID `2↔3`..`16↔17` trên cả 5 skeleton (đạt `10/10` skeleton thỏa `x_chẵn > x_lẻ`), đánh `occluded=1` cho các mốc tối `1–5` và `8–11` ở `d22_wb13.jpg` (`8 visible`, `IN_SCOPE`), và bổ sung box `person(S3, child, can_review=true)` khớp 100% giữa OMS và Pose.

## Bằng chứng

- Phân công & manifest: `TEAM.md`, `qc/pack_manifest.jsonl`
- Phiếu QC & nhật ký review: `qc/qc_form.csv`, `qc/review_log.csv`
- Kết quả trước/sau sửa: `exports/before/{oms,pose}.xml`, `exports/after/{oms,pose}.xml`, `report/team/group_report.md`
- Mã annotation tiêu biểu trong `reports/after/issues.csv` và `qc/review_log.csv`: `92258c17549c4aac-b1` (`d22_wb04.jpg`), `34a27eb5dca8b327-b1` (`d22_wb05.jpg`), `845c2db7baf30990-b2` (`d22_wb08.jpg`), `b3c031e8f6ed0651-b3` (`d22_wb13.jpg`), `1d68e48fb28ae4c4-b1` (`d22_wb15.jpg`), `6ff1d6acf6ed5832-b3` (`d22_wb17.jpg`), `7056a4b8651142f5-b3` (`d22_wb18.jpg`), `899305b791615060-b1` (`d22_wb20.jpg`).
