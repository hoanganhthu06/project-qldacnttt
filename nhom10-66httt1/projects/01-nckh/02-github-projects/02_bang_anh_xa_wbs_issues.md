# 02. BẢNG ÁNH XẠ WBS – GITHUB ISSUES

## 1. Thông tin chung và định danh cộng tác

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI.
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin).
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường.
- **Kho lưu trữ (Fork) & Nhánh nhóm:** [hoanganhthu06/project-qldacnttt](https://github.com/hoanganhthu06/project-qldacnttt) — nhánh `nhom10-66httt1`.
- **GitHub Project:** [quản lý nhiệm vụ - nhóm 10](https://github.com/users/hoanganhthu06/projects/7) (gồm 3 khung nhìn: `View 1` Board, `View 2` Table, `View 3` Roadmap).
- **Kho Issues:** [project-qldacnttt – Issues](https://github.com/hoanganhthu06/project-qldacnttt/issues).

### Bảng quy đổi thành viên và tài khoản GitHub

| STT | Họ và tên | Vai trò (RACI) | Tài khoản GitHub | Trách nhiệm chính trên GitHub Projects |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Hoàng Thị Anh Thư | Nhóm trưởng (PM) | `hoanganhthu06` | Quản lý Project/Board, duyệt mốc bàn giao (`A`), chủ trì GĐ1 & GĐ6 |
| 2 | Vũ Thị Ánh | Thành viên (BA) | `vungocanhs0701-debug` | Biên soạn & đối chiếu bảng ánh xạ WBS–Issues, chủ trì GĐ2 & `3.2.1` |
| 3 | Nguyễn Quang Huy | Thành viên (Planner/Dev) | `HuyNguyen282` | Thiết kế kiến trúc, CSDL, phát triển API/Frontend (`3.1`, `4.1`, `4.2`) |
| 4 | Hoàng Lã Gia Huy | Thành viên (Risk & QA) | `GiaHuy912` | Giám sát rủi ro, tích hợp demo, kiểm thử QA (`1.2.2`, `4.3`, `5.1`, `5.2`) |

## 2. Ma trận truy vết 18 gói công việc

> **Quy ước dữ liệu bảng:** `Estimate` lấy theo giá trị kỳ vọng `E` đã quy tròn bội `0.5h` (tổng **`250.0h`**, chia đều **`62.5h`/thành viên**); `Start Date` – `Target Date` đảm bảo đúng thứ tự phụ thuộc kỹ thuật (`#1, #2 -> #3 -> #4 -> #5 -> #6 -> #7`), tính theo năng lực tuần thực tế (`D >= ceil(E / Quỹ_giờ_tuần × 7)`) và lịch giãn Tuần 5 thi giữa kỳ (`30/11–06/12/2026`), Tuần 9 Tết Dương lịch (`28/12/2026–03/01/2027`) trong khung `02/11/2026 – 12/01/2027`.

| Mã WBS | Tên gói công việc | Issue | Milestone | Chủ trì (`R` chính) & Phối hợp (`Assignees` GitHub) | Estimate | Start Date | Target Date | Thời lượng | Phụ thuộc | Status |
|---|---|---:|---|---|---|---|---|---:|---|---|
| 1.1.1 | Thống nhất đề tài và phạm vi | [#8](https://github.com/hoanganhthu06/project-qldacnttt/issues/8) | GĐ1 – Quản lý dự án | **Hoàng Thị Anh Thư** (`hoanganhthu06`), Vũ Thị Ánh (`vungocanhs0701-debug`) | 5.5h | 02/11/2026 | 04/11/2026 | 3d | — | Done |
| 1.1.2 | Lập kế hoạch tiến độ và phân công | [#9](https://github.com/hoanganhthu06/project-qldacnttt/issues/9) | GĐ1 – Quản lý dự án | **Hoàng Thị Anh Thư** (`hoanganhthu06`), Nguyễn Quang Huy (`HuyNguyen282`) | 7.5h | 04/11/2026 | 08/11/2026 | 5d | `#8` | Done |
| 1.2.1 | Họp nhóm và biên bản | [#10](https://github.com/hoanganhthu06/project-qldacnttt/issues/10) | GĐ1 – Quản lý dự án | **Hoàng Thị Anh Thư** (`hoanganhthu06`) & cả nhóm *(xuyên suốt)* | 21.0h | 05/11/2026 | 11/01/2027 | 68d | `#8` | In Progress |
| 1.2.2 | Báo cáo tiến độ và kiểm soát thay đổi | [#11](https://github.com/hoanganhthu06/project-qldacnttt/issues/11) | GĐ1 – Quản lý dự án | **Hoàng Lã Gia Huy** (`GiaHuy912`), Hoàng Thị Anh Thư (`hoanganhthu06`) *(xuyên suốt)* | 8.5h | 08/11/2026 | 11/01/2027 | 65d | `#9` | In Progress |
| 2.1.1 | Tổng quan tài liệu và nghiên cứu liên quan | [#12](https://github.com/hoanganhthu06/project-qldacnttt/issues/12) | GĐ2 – Nghiên cứu & phân tích yêu cầu | **Vũ Thị Ánh** (`vungocanhs0701-debug`), Hoàng Thị Anh Thư (`hoanganhthu06`) | 11.5h | 09/11/2026 | 14/11/2026 | 6d | `#8` | Done |
| 2.1.2 | Khảo sát giải pháp tương tự | [#13](https://github.com/hoanganhthu06/project-qldacnttt/issues/13) | GĐ2 – Nghiên cứu & phân tích yêu cầu | **Vũ Thị Ánh** (`vungocanhs0701-debug`) | 6.5h | 12/11/2026 | 17/11/2026 | 6d | `#12` *(SS +3d)* | Done |
| 2.2.1 | Thu thập yêu cầu người dùng | [#14](https://github.com/hoanganhthu06/project-qldacnttt/issues/14) | GĐ2 – Nghiên cứu & phân tích yêu cầu | **Vũ Thị Ánh** (`vungocanhs0701-debug`), Anh Thư, Gia Huy | 9.5h | 14/11/2026 | 19/11/2026 | 6d | `#12`, `#13` *(gối đầu)* | Done |
| 2.2.2 | Đặc tả yêu cầu chức năng và phi chức năng | [#15](https://github.com/hoanganhthu06/project-qldacnttt/issues/15) | GĐ2 – Nghiên cứu & phân tích yêu cầu | **Vũ Thị Ánh** (`vungocanhs0701-debug`), Hoàng Thị Anh Thư (`hoanganhthu06`) | 11.5h | 19/11/2026 | 24/11/2026 | 6d | `#14` | In Review |
| 3.1.1 | Thiết kế kiến trúc tổng thể | [#16](https://github.com/hoanganhthu06/project-qldacnttt/issues/16) | GĐ3 – Thiết kế | **Nguyễn Quang Huy** (`HuyNguyen282`) | 10.5h | 24/11/2026 | 30/11/2026 | 7d | `#15` | In Review |
| 3.1.2 | Thiết kế cơ sở dữ liệu | [#17](https://github.com/hoanganhthu06/project-qldacnttt/issues/17) | GĐ3 – Thiết kế | **Nguyễn Quang Huy** (`HuyNguyen282`), Hoàng Lã Gia Huy (`GiaHuy912`) | 8.5h | 28/11/2026 | 08/12/2026 | 11d | `#15`, `#16` *(SS +4d)* | In Progress |
| 3.2.1 | Thiết kế Wireframe và giao diện người dùng | [#18](https://github.com/hoanganhthu06/project-qldacnttt/issues/18) | GĐ3 – Thiết kế | **Vũ Thị Ánh** (`vungocanhs0701-debug`), Hoàng Thị Anh Thư (`hoanganhthu06`) | 11.5h | 25/11/2026 | 09/12/2026 | 15d | `#15` | In Progress |
| 4.1.1 | Xây dựng API và xử lý nghiệp vụ | [#1](https://github.com/hoanganhthu06/project-qldacnttt/issues/1) | GĐ4 – Xây dựng prototype | **Nguyễn Quang Huy** (`HuyNguyen282`), Anh Thư, Gia Huy | 36.5h | 08/12/2026 | 25/12/2026 | 18d | `#16`, `#17` | Todo |
| 4.2.1 | Xây dựng giao diện và kết nối API | [#2](https://github.com/hoanganhthu06/project-qldacnttt/issues/2) | GĐ4 – Xây dựng prototype | **Nguyễn Quang Huy** (`HuyNguyen282`), Anh Thư, Vũ Ánh, Gia Huy | 30.5h | 10/12/2026 | 27/12/2026 | 18d | `#18`, `#1` *(SS +2d)* | Todo |
| 4.3.1 | Tích hợp và triển khai bản demo | [#3](https://github.com/hoanganhthu06/project-qldacnttt/issues/3) | GĐ4 – Xây dựng prototype | **Hoàng Lã Gia Huy** (`GiaHuy912`), Quang Huy, Anh Thư | 13.5h | 27/12/2026 | 02/01/2027 | 7d | `#1`, `#2` | Todo |
| 5.1.1 | Lập kịch bản và thực hiện kiểm thử | [#4](https://github.com/hoanganhthu06/project-qldacnttt/issues/4) | GĐ5 – Kiểm thử & đánh giá | **Hoàng Lã Gia Huy** (`GiaHuy912`), Vũ Thị Ánh (`vungocanhs0701-debug`) | 12.5h | 02/01/2027 | 06/01/2027 | 5d | `#3` | Todo |
| 5.2.1 | Phân tích kết quả và hoàn thiện sản phẩm | [#5](https://github.com/hoanganhthu06/project-qldacnttt/issues/5) | GĐ5 – Kiểm thử & đánh giá | **Hoàng Lã Gia Huy** (`GiaHuy912`), Quang Huy, Anh Thư, Vũ Ánh | 16.0h | 06/01/2027 | 09/01/2027 | 4d | `#4` | Todo |
| 6.1.1 | Viết báo cáo tổng kết | [#6](https://github.com/hoanganhthu06/project-qldacnttt/issues/6) | GĐ6 – Báo cáo & bàn giao | **Hoàng Thị Anh Thư** (`hoanganhthu06`), Vũ Ánh, Gia Huy | 17.5h | 04/01/2027 | 10/01/2027 | 7d | `#5` *(viết cuốn chiếu, chốt sau `#5`)* | Todo *(Table)* / Done *(Board)* |
| 6.2.1 | Chuẩn bị slide và thuyết trình | [#7](https://github.com/hoanganhthu06/project-qldacnttt/issues/7) | GĐ6 – Báo cáo & bàn giao | **Hoàng Thị Anh Thư** (`hoanganhthu06`) & cả nhóm | 11.5h | 10/01/2027 | 12/01/2027 | 3d | `#6`, `#5` | Backlog |

> **Ghi chú đồng bộ:** Tổng nỗ lực 18 gói WBS là **`250.0h`**, chia **bằng nhau tuyệt đối `62.5h/thành viên`** (`25.0%`/người), số gói chủ trì đều **`5 – 5 – 4 – 4`** Issues (Anh Thư `5`, Vũ Ánh `5`, Quang Huy `4`, Gia Huy `4`). Trên web GitHub Project `projects/7`, cần cập nhật lại `Start Date`, `Target Date`, `Estimate` và `Assignees` theo bảng chuẩn mới này.

## 3. Quy tắc truy vết và đồng bộ GitHub Projects

1. **Ánh xạ 1–1:** Mỗi gói công việc WBS Cấp 3 (`1.1.1` $\rightarrow$ `6.2.1`) tương ứng đúng **01 GitHub Issue** (`#1`–`#18`).
2. **Quy ước tiêu đề Issue:** Đặt theo mã WBS ở đầu tiêu đề (`x.y.z – Tên gói công việc`, khuyến nghị chuẩn hóa tiền tố `[WBS-x.y.z]` khi rà soát nộp bài).
3. **Cấu trúc nội dung Issue:** Có đủ mã WBS, mô tả từ Từ điển WBS, sản phẩm đầu ra (Deliverable), quan hệ phụ thuộc (`Depends on #id`) và tối thiểu **02 tiêu chí nghiệm thu (Acceptance Criteria)** dạng checklist.
4. **Phân công & Ước lượng đồng bộ:** `Assignees` bám sát vai trò `R`/`A` trong RACI (`04_raci_va_kiem_soat_pham_vi.md`); trường `Estimate` (đơn vị giờ công) và `Start Date`/`Target Date` đồng bộ giữa `View 2` (Table), `View 3` (Roadmap) và hồ sơ ước lượng nguồn lực (`03-uoc-luong-nguon-luc/`).
5. **Milestone & Labels:** Gắn đủ `6 Milestones` theo WBS Cấp 2, `Labels` theo loại công việc (`type:*`) và mức ưu tiên (`priority:*`).
6. **Liên kết Commit & Vòng đời Issue:** Commit trên nhánh `nhom10-66httt1` kèm `[task02]` và `Refs #<id>` (hoặc `Closes #<id>` khi hoàn tất); chỉ chuyển trạng thái sang `Done` sau khi thành viên giữ vai trò `A`/QA kiểm duyệt đạt Acceptance Criteria.
7. **Bảo vệ ranh giới phạm vi:** Không tạo Issue thực thi cho các hạng mục thuộc danh sách `Out-of-Scope` ở Task 01; mọi phát sinh ngoài phạm vi phải đi qua quy trình Change Request (`CR`).

## 4. Đối chiếu trạng thái và thống kê theo Milestone

### 4.1. Thống kê trạng thái giữa `View 1` (Board) và `View 2` (Table)

| Status | Số Issue (`Board`) | Số Issue (`Table`) | Mã Issue | Ghi chú xử lý đồng bộ |
|---|---:|---:|---|---|
| `Done` | 8 | 7 | `#8`–`#14` *(Board có thêm `#6`)* | `#8`–`#14` đã hoàn tất; cần kiểm tra lại `#6` (`6.1.1`) |
| `In Review` | 2 | 2 | `#15`, `#16` | Đang rà soát đặc tả SRS & kiến trúc tổng thể |
| `In Progress` | 2 | 2 | `#17`, `#18` | Đang thực hiện thiết kế CSDL & Wireframe |
| `Todo` | 5 | 6 | `#1`–`#5` *(Table có thêm `#6`)* | Chờ đến lượt theo phụ thuộc sau GĐ3 |
| `Backlog` | 1 | 1 | `#7` | Chuyển `#7` sang `Todo` để chuẩn hóa 4 cột workflow |
| **Tổng** | **18** | **18** | **`#1`–`#18`** | **Đủ 18/18 gói WBS Cấp 3** |

**Lưu ý trước khi chốt nộp:**
1. Chuẩn hóa cột `Backlog` của `#7` (`6.2.1`) về `Todo` theo workflow 4 trạng thái `Todo → In Progress → In Review → Done` tại `01_cau_hinh_github_project.md`.
2. Đồng bộ trạng thái của `#6` (`6.1.1 – Viết báo cáo tổng kết`) về `Todo` (khớp với phụ thuộc `#5`) và cập nhật lại ảnh chụp `View 1` / `View 2` cho đồng nhất.

### 4.2. Thống kê theo 6 Milestones & Tổng Estimate

| Milestone (WBS Cấp 2) | Số Issue | Danh sách Issue | Tổng `Estimate` | Tỷ trọng |
|---|---:|---|---:|---:|
| GĐ1 – Quản lý dự án | 4 | `#8`, `#9`, `#10`, `#11` | `42.5h` | `17.0%` |
| GĐ2 – Nghiên cứu & phân tích yêu cầu | 4 | `#12`, `#13`, `#14`, `#15` | `39.0h` | `15.6%` |
| GĐ3 – Thiết kế | 3 | `#16`, `#17`, `#18` | `30.5h` | `12.2%` |
| GĐ4 – Xây dựng prototype | 3 | `#1`, `#2`, `#3` | `80.5h` | `32.2%` |
| GĐ5 – Kiểm thử & đánh giá | 2 | `#4`, `#5` | `28.5h` | `11.4%` |
| GĐ6 – Báo cáo & bàn giao | 2 | `#6`, `#7` | `29.0h` | `11.6%` |
| **Tổng toàn dự án** | **18** | **`#1`–`#18`** | **`250.0h`** | **`100.0%`** |

## 5. Kiểm tra hoàn thiện

- [x] Đủ `18/18` mã WBS Cấp 3 (`1.1.1` $\rightarrow$ `6.2.1`), không thiếu hoặc trùng.
- [x] Gắn đúng đường dẫn từng Issue (`#1`–`#18`) trong kho Fork `hoanganhthu06/project-qldacnttt`.
- [x] Đã gán đủ `6 Milestones` theo WBS Cấp 2 cho toàn bộ 18 Issues.
- [x] Đã đồng bộ `Estimate` (`250.0h`, chia đều `62.5h`/người khớp Task 03) và khung `Start Date` / `Target Date` (`02/11/2026 – 12/01/2027`).
- [x] Đã xác minh quan hệ phụ thuộc (`Depends on #id`) logic theo trình tự WBS.
- [ ] Đồng bộ `Assignees` trên GitHub Project cho `#17` (`HuyNguyen282`) và `#18` (`vungocanhs0701-debug`) khớp RACI và bổ sung cột `Estimate` hiển thị trên `View 2` (Table).
- [ ] Kiểm tra mô tả của từng Issue trên GitHub đảm bảo có đủ `Deliverable` và tối thiểu 02 `Acceptance Criteria`.
- [ ] Thống nhất trạng thái `#6` và chuyển `#7` từ `Backlog` sang `Todo` trên GitHub Project trước thời điểm nộp.
