# BÁO CÁO: ÁNH XẠ PHẠM VI DỰ ÁN NCKH VÀO GITHUB PROJECTS (TH2)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm:** nhom10-66httt1
- **Link GitHub Project:** [quản lý nhiệm vụ - nhóm 10](https://github.com/users/hoanganhthu06/projects/7)

## 1. Mục tiêu
Chuyển các gói công việc WBS Cấp 3 của đề tài thành Issue trên GitHub Projects, gán người phụ trách và trạng thái để cả nhóm theo dõi tiến độ trên cùng một bảng.

## 2. Các bước thực hiện

1. **Bật Issues và chuẩn bị kho Fork**
   - Truy cập kho Fork của nhóm: `nhom10-66httt1/project-qldacnttt`.
   - Chọn **Settings → Features → Issues** và bật tính năng **Issues**.
   - Kiểm tra tài liệu WBS tại `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` để lấy mã, tên, mô tả và đầu ra của từng gói công việc.

2. **Tạo Project và liên kết với kho Fork**
   - Đăng nhập tài khoản GitHub của Hoàng Thị Anh Thư (chủ sở hữu Project), chọn **Profile → Projects → New project**.
   - Chọn mẫu **Board**, đặt tên **Quản lý nhiệm vụ - Nhóm 10**, thêm mô tả ngắn và chọn **Save**.
   - Trong Project, mở **Settings → Linked repositories → Manage/Link repository**, chọn kho Fork của nhóm để liên kết Issue.
   - Mời ba thành viên còn lại bằng địa chỉ tài khoản GitHub: Vũ Thị Ánh, Nguyễn Quang Huy và Hoàng Lã Gia Huy.

3. **Cấu hình các trường dữ liệu**
   - Thêm hoặc xác nhận các trường trong phần **Fields**:
     - **Status:** `Todo`, `In progress`, `In review`, `Done`.
     - **Assignees:** người phụ trách chính của từng Issue, được ánh xạ theo ma trận RACI.
     - **Start date:** ngày bắt đầu dự kiến của gói công việc.
     - **Target date:** ngày kết thúc hoặc hạn bàn giao.
     - **Estimate:** mức ước lượng công sức, ví dụ `1`, `2`, `3`, `5`, `8` ngày công.
   - Thiết lập trạng thái ban đầu cho mọi Issue là `Todo`.

4. **Tạo Issue từ Từ điển WBS**
   - Trong kho Fork của nhóm, chọn **Issues → New issue**, tạo đủ 18 Issue tương ứng với 18 gói công việc WBS Cấp 3.
   - Đặt tiêu đề theo mẫu: `[mã WBS] Tên gói công việc`. Ví dụ: `[1.1.1] Thống nhất đề tài và phạm vi`.
   - Phần mô tả Issue nên có đủ:
     - Mô tả công việc lấy từ Từ điển WBS.
     - Đầu ra dự kiến.
     - Assignee phụ trách trực tiếp.
     - Ngày bắt đầu và ngày kết thúc dự kiến.
     - Estimate công sức.
     - Tiêu chí hoàn thành (Definition of Done).
   - Thêm Issue vào Project bằng **Add to project**; sau đó điền đầy đủ **Status**, **Assignees**, **Start date**, **Target date** và **Estimate**.

5. **Tạo các View theo mục đích theo dõi**
   - Tạo **View Board**: hiển thị dạng cột, nhóm theo trường **Status**, để theo dõi công việc trong các trạng thái `Todo`, `In progress`, `In review` và `Done`.
   - Tạo **View Table**: hiển thị hàng ngang; cấu hình cột theo thứ tự **WBS, Title, Assignees, Status, Start date, Target date, Estimate** để lọc hoặc sắp xếp theo từng thành viên.
- Tạo **View Roadmap**: thiết lập trục thời gian theo **Start date** và **Target date**, để kiểm tra mốc bàn giao, các gói công việc trùng thời gian và nguy cơ trễ tiến độ.
   - Lưu cả ba View và đặt tên rõ ràng: `Board – Theo trạng thái`, `Table – Theo assignee`, `Roadmap – Theo thời gian`.

6. **Kiểm tra tính đầy đủ trước khi chốt báo cáo**
   - Đảm bảo có đủ 18 Issue ánh xạ đúng 18 mã WBS và không trùng hoặc thiếu mã.
   - Kiểm tra mỗi Issue có ít nhất một người phụ trách, trạng thái, ngày bắt đầu, hạn kết thúc và Estimate.
   - Xem lại phân công trong bảng Mục 3 và ma trận RACI để Issue có người thực hiện phù hợp.
   - Cập nhật Issue sang trạng thái `In progress`, `In review` hoặc `Done` khi công việc thực sự thay đổi, tránh để mọi Issue ở trạng thái `Todo` trong suốt quá trình.

## 3. Bảng ánh xạ WBS sang GitHub Issues
| Mã WBS | Gói công việc | Issue | Assignee | Status |
| :-- | :-- | :-: | :-- | :-- |
| 1.1.1 | Thống nhất đề tài và phạm vi | #8 | Hoàng Thị Anh Thư | Done |
| 1.1.2 | Lập kế hoạch tiến độ và phân công | #9 | Hoàng Thị Anh Thư | Done |
| 1.2.1 | Họp nhóm và biên bản | #10 | Hoàng Thị Anh Thư | Done |
| 1.2.2 | Báo cáo tiến độ và kiểm soát thay đổi | #11 | Hoàng Thị Anh Thư | Done |
| 2.1.1 | Tổng quan tài liệu | #12 | Vũ Thị Ánh | Done |
| 2.1.2 | Khảo sát giải pháp tương tự | #13 | Vũ Thị Ánh | Done |
| 2.2.1 | Thu thập yêu cầu người dùng | #14 | Vũ Thị Ánh | Done |
| 2.2.2 | Đặc tả yêu cầu | #15 | Vũ Thị Ánh | In Review |
| 3.1.1 | Thiết kế kiến trúc tổng thể | #16 | Nguyễn Quang Huy | In Review |
| 3.1.2 | Thiết kế cơ sở dữ liệu | #17 | Nguyễn Quang Huy | In Progress |
| 3.2.1 | Thiết kế giao diện | #18 | Vũ Thị Ánh | In Progress |
| 4.1.1 | Xây dựng API và nghiệp vụ | #1 | Nguyễn Quang Huy | Todo |
| 4.2.1 | Xây dựng giao diện | #2 | Nguyễn Quang Huy | Todo |
| 4.3.1 | Tích hợp và triển khai demo | #3 | Hoàng Lã Gia Huy | Todo |
| 5.1.1 | Kiểm thử | #4 | Hoàng Lã Gia Huy | Todo |
| 5.2.1 | Phân tích kết quả và hoàn thiện | #5 | Hoàng Lã Gia Huy | Todo |
| 6.1.1 | Viết báo cáo tổng kết | #6 | Hoàng Thị Anh Thư | Done |
| 6.2.1 | Chuẩn bị slide và thuyết trình | #7 | Hoàng Thị Anh Thư | Backlog |

## 4. Minh chứng
- Giao diện Board: ![alt text](image.png)
- Giao diện Table (nhóm theo Assignees): [![alt text](image-1.png)]
- Giao diện Roadmap: [![alt text](image-2.png)]
