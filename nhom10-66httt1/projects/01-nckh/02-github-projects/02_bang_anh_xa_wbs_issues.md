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

| Mã WBS | Tên gói công việc | Issue | Milestone | Người thực hiện (R) | Estimate | Start Date | Target Date | Phụ thuộc | Status |
|---|---|---:|---|---|---|---|---|---|---|
| 1.1.1 | Thống nhất đề tài và phạm vi | [#8](https://github.com/hoanganhthu06/project-qldacnttt/issues/8) | GĐ1 – Quản lý dự án | Hoàng Thị Anh Thư | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | — | Done |
| 1.1.2 | Lập kế hoạch tiến độ và phân công | [#9](https://github.com/hoanganhthu06/project-qldacnttt/issues/9) | GĐ1 – Quản lý dự án | Hoàng Thị Anh Thư | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #8 (đề xuất, cần xác nhận) | Done |
| 1.2.1 | Họp nhóm và biên bản | [#10](https://github.com/hoanganhthu06/project-qldacnttt/issues/10) | GĐ1 – Quản lý dự án | Hoàng Thị Anh Thư | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | — | Done |
| 1.2.2 | Báo cáo tiến độ và kiểm soát thay đổi | [#11](https://github.com/hoanganhthu06/project-qldacnttt/issues/11) | GĐ1 – Quản lý dự án | Hoàng Thị Anh Thư | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #9 (đề xuất, cần xác nhận) | Done |
| 2.1.1 | Tổng quan tài liệu | [#12](https://github.com/hoanganhthu06/project-qldacnttt/issues/12) | GĐ2 – Nghiên cứu & phân tích yêu cầu | Vũ Thị Ánh | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | — | Done |
| 2.1.2 | Khảo sát giải pháp tương tự | [#13](https://github.com/hoanganhthu06/project-qldacnttt/issues/13) | GĐ2 – Nghiên cứu & phân tích yêu cầu | Vũ Thị Ánh | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #12 (đề xuất, cần xác nhận) | Done |
| 2.2.1 | Thu thập yêu cầu người dùng | [#14](https://github.com/hoanganhthu06/project-qldacnttt/issues/14) | GĐ2 – Nghiên cứu & phân tích yêu cầu | Vũ Thị Ánh | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #12, #13 (đề xuất, cần xác nhận) | Done |
| 2.2.2 | Đặc tả yêu cầu | [#15](https://github.com/hoanganhthu06/project-qldacnttt/issues/15) | GĐ2 – Nghiên cứu & phân tích yêu cầu | Vũ Thị Ánh | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #14 (đề xuất, cần xác nhận) | In Review |
| 3.1.1 | Thiết kế kiến trúc tổng thể | [#16](https://github.com/hoanganhthu06/project-qldacnttt/issues/16) | GĐ3 – Thiết kế | Nguyễn Quang Huy | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #15 (đề xuất, cần xác nhận) | In Review |
| 3.1.2 | Thiết kế cơ sở dữ liệu | [#17](https://github.com/hoanganhthu06/project-qldacnttt/issues/17) | GĐ3 – Thiết kế | Nguyễn Quang Huy | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #15 (đề xuất, cần xác nhận) | In Progress |
| 3.2.1 | Thiết kế giao diện | [#18](https://github.com/hoanganhthu06/project-qldacnttt/issues/18) | GĐ3 – Thiết kế | Vũ Thị Ánh | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #15 (đề xuất, cần xác nhận) | In Progress |
| 4.1.1 | Xây dựng API và nghiệp vụ | [#1](https://github.com/hoanganhthu06/project-qldacnttt/issues/1) | GĐ4 – Xây dựng prototype | Nguyễn Quang Huy | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #16, #17 (đề xuất, cần xác nhận) | Todo |
| 4.2.1 | Xây dựng giao diện | [#2](https://github.com/hoanganhthu06/project-qldacnttt/issues/2) | GĐ4 – Xây dựng prototype | Nguyễn Quang Huy | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #18 (đề xuất, cần xác nhận) | Todo |
| 4.3.1 | Tích hợp và triển khai demo | [#3](https://github.com/hoanganhthu06/project-qldacnttt/issues/3) | GĐ4 – Xây dựng prototype | Hoàng Lã Gia Huy | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #1, #2 (đề xuất, cần xác nhận) | Todo |
| 5.1.1 | Kiểm thử | [#4](https://github.com/hoanganhthu06/project-qldacnttt/issues/4) | GĐ5 – Kiểm thử & đánh giá | Hoàng Lã Gia Huy | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #3 (đề xuất, cần xác nhận) | Todo |
| 5.2.1 | Phân tích kết quả và hoàn thiện | [#5](https://github.com/hoanganhthu06/project-qldacnttt/issues/5) | GĐ5 – Kiểm thử & đánh giá | Hoàng Lã Gia Huy | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #4 (đề xuất, cần xác nhận) | Todo |
| 6.1.1 | Viết báo cáo tổng kết | [#6](https://github.com/hoanganhthu06/project-qldacnttt/issues/6) | GĐ6 – Báo cáo & bàn giao | Hoàng Thị Anh Thư | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #5 (đề xuất, cần xác nhận) | Done |
| 6.2.1 | Chuẩn bị slide và thuyết trình | [#7](https://github.com/hoanganhthu06/project-qldacnttt/issues/7) | GĐ6 – Báo cáo & bàn giao | Hoàng Thị Anh Thư | Chưa có dữ liệu | Chưa có dữ liệu | Chưa có dữ liệu | #6 (đề xuất, cần xác nhận) | Backlog |

> **Quan trọng:** Báo cáo nhóm chưa cung cấp Estimate, Start Date và Target Date của từng Issue. Các quan hệ Depends on ở bảng này là gợi ý trình tự logic để nhóm rà soát, không phải dữ liệu đã xác nhận từ WBS/RACI hoặc GitHub. Cần kiểm tra và cập nhật theo kế hoạch Task 01 và Issue thực tế.

## 3. Quy tắc truy vết và đồng bộ GitHub Projects

1. **Ánh xạ 1–1:** Mỗi gói công việc WBS Cấp 3 (`1.1.1` $\rightarrow$ `6.2.1`) tương ứng đúng **01 GitHub Issue** (`#1`–`#18`).
2. **Quy ước tiêu đề Issue:** Đặt theo mã WBS ở đầu tiêu đề (`x.y.z – Tên gói công việc`, khuyến nghị chuẩn hóa tiền tố `[WBS-x.y.z]` khi rà soát nộp bài).
3. **Cấu trúc nội dung Issue:** Có đủ mã WBS, mô tả từ Từ điển WBS, sản phẩm đầu ra (Deliverable), quan hệ phụ thuộc (`Depends on #id`) và tối thiểu **02 tiêu chí nghiệm thu (Acceptance Criteria)** dạng checklist.
4. **Phân công & Ước lượng đồng bộ:** `Assignees` bám sát vai trò `R`/`A` trong RACI (`04_raci_va_kiem_soat_pham_vi.md`); trường `Estimate` (đơn vị giờ công) và `Start Date`/`Target Date` đồng bộ giữa `View 2` (Table), `View 3` (Roadmap) và hồ sơ ước lượng nguồn lực (`03-uoc-luong-nguon-luc/`).
5. **Milestone & Labels:** Gắn đủ `6 Milestones` theo WBS Cấp 2, `Labels` theo loại công việc (`type:*`) và mức ưu tiên (`priority:*`).
6. **Liên kết Commit & Vòng đời Issue:** Commit trên nhánh `nhom10-66httt1` kèm `[task02]` và `Refs #<id>` (hoặc `Closes #<id>` khi hoàn tất); chỉ chuyển trạng thái sang `Done` sau khi thành viên giữ vai trò `A`/QA kiểm duyệt đạt Acceptance Criteria.
7. **Bảo vệ ranh giới phạm vi:** Không tạo Issue thực thi cho các hạng mục thuộc danh sách `Out-of-Scope` ở Task 01; mọi phát sinh ngoài phạm vi phải đi qua quy trình Change Request (`CR`).

## 4. Đối chiếu trạng thái theo báo cáo nhóm

| Status | Số Issue | Mã Issue |
|---|---:|---|
| Done | 8 | #6, #8, #9, #10, #11, #12, #13, #14 |
| In Review | 2 | #15, #16 |
| In Progress | 2 | #17, #18 |
| Todo | 5 | #1, #2, #3, #4, #5 |
| Backlog | 1 | #7 |

Theo báo cáo nhóm, tổng cộng có 18 Issue: Done 8; In Review 2; In Progress 2; Todo 5; Backlog 1. Khi cấu hình Project theo yêu cầu Task 02, cần thống nhất `Backlog` với workflow chuẩn `Todo → In Progress → In Review → Done`.

## 5. Kiểm tra hoàn thiện

- [ ] Đủ 18/18 mã WBS cấp 3, không thiếu hoặc trùng.
- [ ] Link từng Issue mở đúng Issue trong kho Fork.
- [ ] Assignee trên GitHub khớp người R trong RACI.
- [ ] Đã gán Milestone cho toàn bộ Issue.
- [ ] Đã điền Estimate, Start Date, Target Date.
- [ ] Đã xác minh các quan hệ Depends on với kế hoạch thực tế.
- [ ] Mỗi Issue có Deliverable và tối thiểu hai Acceptance Criteria.
- [ ] Status trong bảng khớp với GitHub Project tại thời điểm nộp.
