# 01. CẤU HÌNH GITHUB PROJECT

## 1. Thông tin chung

| Hạng mục | Thông tin |
|---|---|
| Học phần | Quản lý Dự án Công nghệ Thông tin (QLDACNTT) |
| Bài thực hành | Task 02 – Ánh xạ phạm vi dự án NCKH vào GitHub Projects và quản trị công việc nhóm |
| Đề tài NCKH | Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI |
| Nhóm | `nhom10-66httt1` |
| Kho Fork | `https://github.com/hoanganhthu06/project-qldacnttt` |
| Nhánh nhóm | `nhom10-66httt1` |
| GitHub Project | [Quản lý nhiệm vụ - Nhóm 10](https://github.com/users/hoanganhthu06/projects/7) |
| URL Issues | `https://github.com/hoanganhthu06/project-qldacnttt/issues` |
| Trạng thái Visibility | Cần kiểm tra Project đang đặt Public trước khi nộp |

## 2. Mục tiêu cấu hình

Sử dụng GitHub Issues và GitHub Projects để quản lý 18 gói công việc WBS cấp 3 của dự án. Mỗi gói công việc được ánh xạ thành một Issue, gán người phụ trách, phân loại bằng Labels, theo dõi bằng Status và thể hiện tiến độ qua ba View: Table, Board và Roadmap.

## 3. Cấu trúc Milestones

Theo WBS cấp 2 của Task 01, dự án có sáu giai đoạn. Mỗi giai đoạn tương ứng một Milestone. Đề bài yêu cầu mỗi Milestone có Due date; ngày cụ thể chưa được cung cấp trong báo cáo nhóm nên cần cập nhật trên GitHub trước khi chốt.

| Milestone đề xuất | WBS cấp 2 | Các Issue thuộc giai đoạn | Due date |
|---|---|---|---|
| GĐ1 – Quản lý dự án | 1. Quản lý dự án | #8, #9, #10, #11 | Cần cập nhật |
| GĐ2 – Nghiên cứu & phân tích yêu cầu | 2. Nghiên cứu & phân tích yêu cầu | #12, #13, #14, #15 | Cần cập nhật |
| GĐ3 – Thiết kế | 3. Thiết kế | #16, #17, #18 | Cần cập nhật |
| GĐ4 – Xây dựng prototype | 4. Xây dựng prototype | #1, #2, #3 | Cần cập nhật |
| GĐ5 – Kiểm thử & đánh giá | 5. Kiểm thử & đánh giá | #4, #5 | Cần cập nhật |
| GĐ6 – Báo cáo & bàn giao | 6. Báo cáo & bàn giao | #6, #7 | Cần cập nhật |

> Tên Milestone được chuẩn hóa theo sáu hạng mục WBS cấp 2. Cần đối chiếu với tên chính thức trong WBS Task 01 trước khi tạo hoặc đổi tên Milestone trên GitHub.

## 4. Bộ Labels

Thiết lập các Labels theo đúng ba nhóm trong yêu cầu Task 02.

### 4.1. Nhóm loại công việc

| Label | Ý nghĩa | Gợi ý áp dụng |
|---|---|---|
| `type:research` | Nghiên cứu | Tổng quan tài liệu, khảo sát giải pháp |
| `type:docs` | Tài liệu | Kế hoạch, đặc tả, báo cáo, biên bản |
| `type:design` | Thiết kế | Kiến trúc, cơ sở dữ liệu, giao diện |
| `type:dev` | Phát triển | API, nghiệp vụ, giao diện, tích hợp |
| `type:test` | Kiểm thử | Kiểm thử chức năng và đánh giá |
| `type:change-request` | Yêu cầu thay đổi | Issue CR-01 |

### 4.2. Nhóm mức độ ưu tiên

| Label | Ý nghĩa |
|---|---|
| `priority:high` | Ưu tiên cao |
| `priority:medium` | Ưu tiên trung bình |
| `priority:low` | Ưu tiên thấp |

### 4.3. Nhóm trạng thái / phạm vi

| Label | Ý nghĩa |
|---|---|
| `blocked` | Công việc đang bị chặn bởi vấn đề hoặc phụ thuộc |
| `out-of-scope` | Nội dung ngoài phạm vi, không tạo thành công việc thực thi trong WBS |

Việc gắn nhãn cụ thể cho từng Issue cần được kiểm tra trực tiếp trên GitHub. Không sử dụng `out-of-scope` cho 18 gói công việc In-Scope.

## 5. Custom Fields

| Tên trường | Kiểu dữ liệu | Mục đích |
|---|---|---|
| `Status` | Single select | Theo dõi vòng đời công việc |
| `Start Date` | Date | Ngày bắt đầu dự kiến |
| `Target Date` | Date | Ngày kết thúc dự kiến |
| `Estimate` | Number | Ước lượng nỗ lực, thống nhất đơn vị ngày công hoặc giờ |
| `Priority` | Single select | Mức độ ưu tiên: High, Medium, Low |
| `Phase` | Single select | Giai đoạn WBS cấp 2 |

### 5.1. Giá trị Status

- `Todo`
- `In Progress`
- `In Review`
- `Done`

Báo cáo nhóm hiện có một số trạng thái được ghi là `Backlog`. Khi đồng bộ với cấu hình tối thiểu của Task 02, cần thống nhất cách ánh xạ `Backlog` sang `Todo` hoặc bổ sung giá trị `Backlog` có chủ đích. Không để cách viết trạng thái khác nhau giữa báo cáo và Project.

## 6. Issue Template chuẩn

Áp dụng mẫu mô tả dưới đây cho các Issue công việc. Mỗi Issue cần có mã WBS, mô tả, Deliverable, phụ thuộc (nếu có) và tối thiểu hai tiêu chí nghiệm thu.

```md
## 1. Mã WBS
WBS: [x.y.z]

## 2. Mô tả công việc
[Mô tả cụ thể công việc cần thực hiện, phạm vi và trách nhiệm.]

## 3. Sản phẩm đầu ra (Deliverable)
- [Sản phẩm/tài liệu/bản thiết kế/chức năng bàn giao]

## 4. Phụ thuộc công việc
- Depends on #<issue-id> (nếu có)
- Nếu không có: Không có phụ thuộc trực tiếp.

## 5. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] Sản phẩm đầu ra được tạo đầy đủ theo mô tả.
- [ ] Nội dung được kiểm tra và đáp ứng yêu cầu của gói WBS.
```

### Quy tắc tiêu đề Issue

`[WBS-x.y.z] Tên gói công việc`

Ví dụ: `[WBS-1.1.1] Thống nhất đề tài và phạm vi`.

Báo cáo nhóm hiện ghi tiêu đề theo dạng `[1.1.1] ...`; cần cân nhắc chuẩn hóa sang tiền tố `[WBS-1.1.1]` theo đúng cú pháp bắt buộc trong phiếu giao nhiệm vụ.

## 7. Ba khung nhìn (Views)

| View | Cấu hình | Mục đích |
|---|---|---|
| `Table – Danh mục WBS` | Các cột Title, Assignees, Status, Milestone, Labels, Priority, Estimate, Start Date, Target Date; Group by Milestone hoặc Phase | Kiểm tra đủ 18 gói việc và lọc theo người phụ trách/giai đoạn |
| `Board – Theo trạng thái` | Layout Board, Group by Status; các cột Todo, In Progress, In Review, Done | Theo dõi luồng công việc |
| `Roadmap – Theo thời gian` | Layout Roadmap; dùng Start Date và Target Date | Theo dõi lịch thực hiện, mốc bàn giao và công việc trùng thời gian |

## 8. Minh chứng giao diện

Chèn ảnh chụp thực tế vào thư mục `images/` theo đúng tên file dưới đây. Các ảnh cần rõ nét và không vượt quá 2 MB/ảnh.

### Table View
![Table View](![alt text](image-4.png))

### Board View
![Board View](![alt text](image-3.png))

### Roadmap View
![Roadmap View](![alt text](image-5.png))

### Issue đã Review hoặc CR-01
![Issue Review Sample](images/issue_review_sample.png)

> Nếu chưa có ảnh trong thư mục `images/`, các đường dẫn trên là vị trí chờ ảnh, không phải minh chứng đã được đính kèm.

## 9. Checklist trước khi nộp

- [ ] Issues đã được bật trong Settings → General → Features của kho Fork.
- [ ] GitHub Project liên kết đúng kho Fork.
- [ ] Project đặt Visibility là Public và các thành viên có quyền Write.
- [ ] Có đủ sáu Milestones và Due date cho từng Milestone.
- [ ] Đã tạo đủ bộ Labels theo yêu cầu.
- [ ] Đã cấu hình các Custom Fields.
- [ ] Có đủ ba Views Table, Board và Roadmap.
- [ ] Có đủ bốn ảnh minh chứng trong `images/`.
- [ ] Tiêu đề, trạng thái, ngày và Estimate trên Project thống nhất với bảng ánh xạ WBS.