# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- **Nhóm / Ca / Gói đề:** Nhom07 — K5-L2, ca chiều (`class-b`), mã gói `class-b-student`.
- **Phạm vi ảnh bài làm:** 20 ảnh `d22_wb01.jpg`–`d22_wb20.jpg` (10 ảnh vẽ mới `wb01`–`wb10`, 10 ảnh sửa từ prelabel `work_noisy.xml` `wb11`–`wb20`). Pose 17 điểm áp dụng trên 8 ảnh `d22_wb01`, `d22_wb03`, `d22_wb04`, `d22_wb05`, `d22_wb08`, `d22_wb09`, `d22_wb13`, `d22_wb20`.
- **Gán độc lập lần 2:** 5 ảnh OMS (`d22_wb08`, `d22_wb11`, `d22_wb13`, `d22_wb15`, `d22_wb17`) và 3 ảnh Pose (`d22_wb08`, `d22_wb13`, `d22_wb20`).
- **Seat map áp dụng:** `config/seat_maps/zoe_rear.json` (camera hàng ghế sau Renault Zoe):
  - `S1` (ghế lái), `S2` (ghế phụ): `not_present` — không nhìn thấy, không được gán.
  - `S3` (trái ảnh), `S4` (giữa băng sau, chỉ gán khi hông nằm giữa), `S5` (phải ảnh): `observable`.
- **Giấy phép dữ liệu:** Dữ liệu ảnh tổng hợp SVIRO (DFKI), giấy phép **CC BY-NC-SA 4.0** (chi tiết tại `data/licenses/SVIRO.md` và `docs/DATA_USAGE.md`). Giữ ảnh gói lớp, file ZIP và prelabel cục bộ, không đưa lên fork public.

## Before/after và ca khó

- **Kết quả trước sửa (`exports/before`):** `20` ảnh, `38` box OMS, `10` skeleton Pose, `0` `ERROR`, `5` `REVIEW` (gồm 4 `R_CHILD_REVIEW_FLAG` tại `d22_wb04.jpg`, `d22_wb05.jpg`, `d22_wb15.jpg`, `d22_wb20.jpg` và 1 `R_PENDING` tại `d22_wb08.jpg`). Khi reviewer kiểm tra bằng mắt và đối chiếu với bản độc lập của Người D, phát hiện thêm 3 box trẻ em bị bỏ sót (`wb13`, `wb17`, `wb18`), 1 item sai ghế (`wb10`), 1 skeleton sai ghế (`wb03`) và 5 skeleton bị đảo ngược trái/phải ảnh (`wb08` x2, `wb09`, `wb13`, `wb20`).
- **Kết quả sau sửa (`exports/after`):** `20` ảnh, `41` box OMS (`+3` box trẻ bổ sung), `10` skeleton Pose, **`0` `ERROR`**, **`0` `R_CHILD_REVIEW_FLAG`**, còn đúng `8` `R_PENDING` tương ứng 8 box trẻ đã bật `can_review=true` (`92258c17549c4aac-b1`, `34a27eb5dca8b327-b1`, `845c2db7baf30990-b2`, `b3c031e8f6ed0651-b3`, `1d68e48fb28ae4c4-b1`, `6ff1d6acf6ed5832-b3`, `7056a4b8651142f5-b3`, `899305b791615060-b1`). Cả 10/10 skeleton đều đạt kiểm tra `x_chẵn > x_lẻ` (ID chẵn bên phải ảnh, ID lẻ bên trái ảnh).
- **Đối chiếu 2 lượt gán độc lập (5 ảnh OMS & 3 ảnh Pose với bản của Phạm Vũ Tùng Dương — Người D):**
  - `d22_wb08.jpg`: Khớp cả 3 đối tượng (`child_seat S3`, `person S3 child`, `person S5 adult`), nhưng lượt 1 vẽ `child_seat S3` dư lên tựa đầu xe (`ytl=148.10`, IoU `0.853`) → Reviewer siết lại về `[137.00, 210.00, 402.00, 639.00]`; đồng thời đảo 8 cặp ID chẵn/lẻ trên cả 2 skeleton.
  - `d22_wb11.jpg`: Hai lượt khớp hoàn toàn (`person S3`, `person S5`, IoU `0.988` và `0.987`, `belt=not_fastened`).
  - `d22_wb13.jpg`: Bản `before` sót `person(S3, child)` (gây lệch giữa OMS và Pose `b3c031e8f6ed0651-p1`) → Reviewer bổ sung `[175.00, 383.00, 338.00, 585.00]` (`belt=unknown`, `can_review=true`), đảo cặp ID chẵn/lẻ Pose và đặt `occluded=1` cho các mốc trong bóng tối (`1–5`, `8–11`) khớp với nhận định của Dương (`8 visible / 9 occluded`, đủ `IN_SCOPE`).
  - `d22_wb15.jpg`: Bất đồng `belt` ở `person(S3, adult)` (`before` để `unknown`, Dương để `not_fastened`) → Kiểm ảnh thấy rõ dây an toàn đỏ cột C bên `S3` treo thẳng không thắt nên chốt `not_fastened` và bật `can_review=true` cho trẻ `S5`.
  - `d22_wb17.jpg`: Bản `before` sót `person(S3, child)` trong ghế trẻ → Reviewer bổ sung `[74.00, 283.00, 327.00, 606.00]` (`belt=not_fastened`, `can_review=true`), giữ `child_seat S5` trống.
  - Ngoài ra đã kiểm chéo thêm hai bản export riêng của Người A (Phạm Hoàng Minh, `wb01`–`wb05`) bị nhầm chiều `S3↔S5` và `can_review=false` ở `wb04`/`wb05`; Reviewer giữ đúng quy ước `S3` trái ảnh / `S5` phải ảnh theo `zoe_rear.json` và ghi nhận tại [qc/review_log.csv](../../qc/review_log.csv).
- **Các ca Pose chưa đủ scope (`UNCERTAIN_SCOPE`) hoặc ca khó:** Không có skeleton nào rơi vào `UNCERTAIN_SCOPE` (`0 R_SCOPE`). Ca khó nhất là trẻ sơ sinh nằm ngược trong vùng tối `d22_wb13.jpg` (`S3`): trong ánh sáng gốc, vùng đầu (`ID 1–5`) và khuỷu/cổ tay (`ID 8–11`) tối sâu nên đặt `occluded=1`, vẫn quan sát rõ `8` điểm (`6, 7, 12–17`) đạt điều kiện `>= 6 visible` và có mốc đầu `occluded` (`IN_SCOPE`). Tại `d22_wb18.jpg`, đã kiểm tra ảnh tăng sáng `12x` để xác nhận `child_seat S5` trống hoàn toàn và bổ sung trẻ sơ sinh bị sót ở `S3` (`7056a4b8651142f5-b3`).

## QC và quyết định bàn giao

- Phiếu QC 4 (8 mục kèm bằng chứng): [qc/qc_form.csv](../../qc/qc_form.csv)
- Nhật ký review và xử lý bất đồng: [qc/review_log.csv](../../qc/review_log.csv)
- **Đề xuất quyết định:** **`Release`**
- **Căn cứ:**
  1. Bản cuối `exports/after/oms.xml` và `exports/after/pose.xml` đạt **0 `ERROR`** schema/layout qua `oms_lab check --fail-on-confirmed-errors` và đã xóa sạch `<meta>` bằng `strip-metadata`.
  2. Toàn bộ **8/8 trẻ em** trong 20 ảnh đã được gán đủ box (sau khi khôi phục 3 box sót tại `wb13`, `wb17`, `wb18`), không nhầm trẻ thành người lớn, và tất cả đều bật `can_review=true` (`0 R_CHILD_REVIEW_FLAG`).
  3. Toàn bộ **10/10 skeleton Pose** khớp `seat` với box `person` trong OMS bản cuối và đúng quy ước ID chẵn phải ảnh / lẻ trái ảnh (`0 R_SCOPE`).
  4. Phiếu QC 4 đủ 8/8 mục `yes` kèm bằng chứng cụ thể và toàn bộ bất đồng giữa hai lượt gán độc lập đã được đối chiếu, xử lý và ghi nhận đầy đủ trong `qc/review_log.csv`.

## Phân công và lệnh chạy lại

- Bảng phân công chi tiết 5 thành viên: [TEAM.md](../../TEAM.md)
- **Các lệnh tái lập kiểm tra (chạy từ gốc repo trong `.venv`):**

```powershell
python -m oms_lab preflight --config config/lab.yaml
python -m oms_lab install-pack --pack "../class-b-student"
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
