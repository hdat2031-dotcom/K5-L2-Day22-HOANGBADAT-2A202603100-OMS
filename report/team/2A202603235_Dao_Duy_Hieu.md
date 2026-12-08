# Báo cáo cá nhân Day 22 OMS

- Họ tên: Đào Duy Hiếu
- MSSV: 2A202603235
- Vai trò: Annotator (Người B)

## Phần việc phụ trách

- Gán nhãn OMS cho các ảnh `d22_wb06.jpg`–`d22_wb10.jpg`.
- Gán pose 17 điểm cho các ảnh `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg` và `d22_wb20.jpg`.
- Với OMS, kiểm tra box `person`, `child_seat`, thuộc tính `seat`, `age`, `belt` và `can_review` theo seat map camera Zoe hàng sau.
- Với pose, tạo skeleton 17 điểm và đặt thuộc tính `seat` trùng với người tương ứng.

## Đóng góp và kiểm chéo

Tôi đã làm phần annotation được giao trên hai task CVAT của nhóm, kiểm tra lại thứ tự ảnh và các thuộc tính sau khi gán. Tôi cũng kiểm tra bản export CVAT trước khi bàn giao cho reviewer.

## Bằng chứng

- Task OMS: `class-b-Nhom07-OMS` — task ID 45.
- Task Pose: `class-b-Nhom07-Pose` — task ID 46.
- Các file export liên quan: `exports/before/oms.xml` và `exports/before/pose.xml`.
- Kết quả checker trước review: 20 ảnh, 38 box, 10 skeleton, 0 lỗi định dạng/schema; các mục REVIEW còn lại do reviewer nhóm xác nhận.
