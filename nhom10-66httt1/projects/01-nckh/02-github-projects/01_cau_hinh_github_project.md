# 01. CẤU HÌNH GITHUB PROJECT VÀ QUY CHUẨN QUẢN TRỊ

## 1. Thông tin chung

| Hạng mục | Thông tin chi tiết |
|---|---|
| Học phần | Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`) |
| Bài thực hành | Task 02 – Ánh xạ phạm vi dự án NCKH vào GitHub Projects và quản trị công việc nhóm |
| Đề tài NCKH | Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI |
| Nhóm thực hiện | `nhom10-66httt1` (04 thành viên) |
| Giảng viên hướng dẫn | Đỗ Oanh Cường |
| Kho lưu trữ (Fork) | [hoanganhthu06/project-qldacnttt](https://github.com/hoanganhthu06/project-qldacnttt) |
| Nhánh làm việc của nhóm | `nhom10-66httt1` |
| GitHub Project (Public) | [quản lý nhiệm vụ - nhóm 10](https://github.com/users/hoanganhthu06/projects/7) |
| Danh sách Issues | [hoanganhthu06/project-qldacnttt/issues](https://github.com/hoanganhthu06/project-qldacnttt/issues) |
| Trạng thái hiển thị (Visibility) | **Public** *(đã bật công khai trên GitHub Projects — hiển thị biểu tượng quả địa cầu)* |

### 1.1. Thành viên cộng tác trên GitHub

| STT | Họ và tên | Mã sinh viên | Vai trò dự án (RACI) | Tài khoản GitHub | Quyền & Trách nhiệm trên Project |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | Hoàng Thị Anh Thư | `2451160830` | Nhóm trưởng (`PM`) | `hoanganhthu06` | Chủ sở hữu Project (`Admin`), quản lý Milestones/Views, duyệt mốc bàn giao (`A`) |
| 2 | Vũ Thị Ánh | `2451160748` | Thành viên (`BA`) | `vungocanhs0701-debug` | `Write` / Collaborator — quản lý Issues GĐ2, `3.2.1` và đối chiếu ánh xạ WBS |
| 3 | Nguyễn Quang Huy | `2451160790` | Thành viên (`Planner/Dev`) | `HuyNguyen282` | `Write` / Collaborator — quản lý Issues thiết kế kỹ thuật & phát triển (`3.1`, `4.1`, `4.2`) |
| 4 | Hoàng Lã Gia Huy | `2451160788` | Thành viên (`Risk & QA`) | `GiaHuy912` | `Write` / Collaborator — theo dõi tiến độ/CR (`1.2.2`), tích hợp demo & kiểm thử QA (`4.3`, `5.x`) |

---

## 2. Mục tiêu và nguyên tắc cấu hình

- Ánh xạ **100% (18/18)** gói công việc WBS Cấp 3 từ Task 01 (`03_wbs_phan_ra_cong_viec.md`) sang **18 GitHub Issues** (`#1`–`#18`), bảo đảm mỗi gói việc có đúng 01 Issue đại diện.
- Gắn đầy đủ **06 Milestones** (theo WBS Cấp 2), bộ **Labels** phân loại, **Assignees** bám sát ma trận RACI và các trường thông tin quản lý (`Status`, `Start Date`, `Target Date`, `Estimate`, `Priority`, `Phase`).
- Quản trị luồng thực thi minh bạch qua **03 khung nhìn (Views)** trên GitHub Projects: **Board** (`View 1`), **Table** (`View 2`) và **Roadmap** (`View 3`).
- Giữ vững ranh giới phạm vi **V1.0 (MVP)**: tuyệt đối không tạo Issue thực thi cho các hạng mục thuộc danh sách `Out-of-Scope`; mọi phát sinh mới phải đi qua quy trình Change Request (`CR-01`).

---

## 3. Cấu trúc 06 Milestones (Theo WBS Cấp 2)

Mỗi giai đoạn WBS Cấp 2 được thiết lập thành 01 Milestone trên kho Fork, với `Due date` đối chiếu trực tiếp theo ngày kết thúc dự kiến muộn nhất của các Issue trong giai đoạn trên `View 3` (Roadmap):

| STT | Tên Milestone | Mã & Tên WBS Cấp 2 | Các Issue thuộc giai đoạn | Khung thời gian (`Start` – `Target`) | Due date Milestone | Tổng `Estimate` |
| :-: | :--- | :--- | :--- | :---: | :---: | :---: |
| 1 | `GĐ1 – Quản lý dự án` | `1. Quản lý dự án` | `#8`, `#9`, `#10`, `#11` | `02/11/2026 – 11/01/2027` *(khởi tạo Tuần 1, họp/giám sát suốt đợt)* | `11/01/2027` | `42.5h` |
| 2 | `GĐ2 – Nghiên cứu & phân tích yêu cầu` | `2. Nghiên cứu và phân tích yêu cầu` | `#12`, `#13`, `#14`, `#15` | `09/11/2026 – 24/11/2026` | `24/11/2026` | `39.0h` |
| 3 | `GĐ3 – Thiết kế` | `3. Thiết kế` | `#16`, `#17`, `#18` | `24/11/2026 – 09/12/2026` *(giãn qua Tuần 5 thi giữa kỳ)* | `09/12/2026` | `30.5h` |
| 4 | `GĐ4 – Xây dựng prototype` | `4. Xây dựng sản phẩm mẫu (prototype)` | `#1`, `#2`, `#3` | `08/12/2026 – 02/01/2027` *(giãn qua Tuần 9 Tết Dương lịch)* | `02/01/2027` | `80.5h` |
| 5 | `GĐ5 – Kiểm thử & đánh giá` | `5. Kiểm thử và đánh giá` | `#4`, `#5` | `02/01/2027 – 09/01/2027` | `09/01/2027` | `28.5h` |
| 6 | `GĐ6 – Báo cáo & bàn giao` | `6. Báo cáo và bàn giao` | `#6`, `#7` | `04/01/2027 – 12/01/2027` | `12/01/2027` | `29.0h` |
| | **Tổng cộng** | **6 Giai đoạn** | **18 Issues (`#1`–`#18`)** | **`02/11/2026 – 12/01/2027`** | **`10 tuần 2 ngày` (`8 tuần` hiệu dụng)** | **`250.0h`** |

---

## 4. Bộ nhãn phân loại (Labels)

Nhóm chuẩn hóa bộ Labels trên kho lưu trữ [hoanganhthu06/project-qldacnttt/labels](https://github.com/hoanganhthu06/project-qldacnttt/labels) theo 03 nhóm chức năng:

### 4.1. Nhóm loại công việc (`type:*`)

| Tên Label | Màu gợi ý | Ý nghĩa | Áp dụng cho các gói WBS / Issue |
| :--- | :---: | :--- | :--- |
| `type:research` | `#1D76DB` | Nghiên cứu tài liệu, khảo sát giải pháp và người dùng | `2.1.1` (`#12`), `2.1.2` (`#13`), `2.2.1` (`#14`) |
| `type:docs` | `#0075CA` | Tài liệu quản lý dự án, đặc tả SRS, báo cáo & slide | `1.1.1`–`1.2.2` (`#8`–`#11`), `2.2.2` (`#15`), `6.1.1`–`6.2.1` (`#6`–`#7`) |
| `type:design` | `#A2EEEF` | Thiết kế kiến trúc tổng thể, CSDL (ERD) và Wireframe UI | `3.1.1` (`#16`), `3.1.2` (`#17`), `3.2.1` (`#18`) |
| `type:dev` | `#0E8A16` | Lập trình Backend API/AI, Frontend và tích hợp triển khai | `4.1.1` (`#1`), `4.2.1` (`#2`), `4.3.1` (`#3`) |
| `type:test` | `#D93F0B` | Lập Test Case, kiểm thử QA và đánh giá/sửa lỗi | `5.1.1` (`#4`), `5.2.1` (`#5`) |
| `type:change-request` | `#FBCA04` | Phiếu yêu cầu thay đổi phạm vi phát sinh (`CR`) | Issue mô phỏng `CR-01` |

### 4.2. Nhóm mức độ ưu tiên (`priority:*`)

| Tên Label | Màu gợi ý | Ý nghĩa | Nguyên tắc gắn nhãn |
| :--- | :---: | :--- | :--- |
| `priority:high` | `#B60205` | Ưu tiên cao — đường găng hoặc tính năng Must-Have cốt lõi | Các gói khóa Baseline (`1.1.1`, `2.2.2`), thiết kế/code lõi (`3.1.x`, `4.1.1`–`4.3.1`), báo cáo cuối (`6.1.1`) |
| `priority:medium` | `#FBCA04` | Ưu tiên trung bình — hỗ trợ trực tiếp cho luồng chính | Khảo sát, kế hoạch, họp định kỳ, thiết kế UI, kiểm thử (`1.1.2`–`2.2.1`, `3.2.1`, `5.x`, `6.2.1`) |
| `priority:low` | `#0E8A16` | Ưu tiên thấp — công việc phụ trợ hoặc có thể linh hoạt lịch | Các đầu việc bổ sung ít ảnh hưởng đường găng |

### 4.3. Nhóm trạng thái đặc biệt và ranh giới phạm vi

| Tên Label | Màu gợi ý | Ý nghĩa & Quy tắc sử dụng |
| :--- | :---: | :--- |
| `blocked` | `#5319E7` | Đánh dấu Issue đang bị tắc nghẽn do chờ Issue phụ thuộc hoặc vướng kỹ thuật; phải kèm bình luận nêu nguyên nhân. |
| `out-of-scope` | `#CFD3D7` | Đánh dấu các yêu cầu ngoài phạm vi V1.0 (ví dụ `CR-01` khi bị từ chối). **Không gắn** cho 18 gói WBS In-Scope. |

---

## 5. Cấu hình trường dữ liệu (Built-in & Custom Fields)

Project [quản lý nhiệm vụ - nhóm 10](https://github.com/users/hoanganhthu06/projects/7) sử dụng các trường dữ liệu sau để đồng bộ giữa GitHub Issues, RACI và bảng ước lượng PERT Task 03:

| STT | Tên trường | Loại trường | Giá trị / Định dạng cấu hình | Mục đích sử dụng |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `Title` | Built-in (Text) | `[WBS-x.y.z] Tên gói công việc` *(hoặc `x.y.z – Tên gói công việc`)* | Định danh duy nhất từng gói công việc WBS Cấp 3 |
| 2 | `Assignees` | Built-in (User) | `hoanganhthu06`, `vungocanhs0701-debug`, `HuyNguyen282`, `GiaHuy912` | Phân công trách nhiệm thực hiện khớp RACI |
| 3 | `Status` | Single select | `Todo`, `In Progress`, `In Review`, `Done` *(đang chuyển `Backlog` về `Todo`)* | Quản lý vòng đời xử lý Issue trên Board và Table |
| 4 | `Milestone` | Built-in (Milestone) | 6 Milestones từ `GĐ1` đến `GĐ6` | Nhóm các gói công việc theo từng giai đoạn WBS Cấp 2 |
| 5 | `Labels` | Built-in (Label) | `type:*`, `priority:*`, `blocked`, `out-of-scope` | Phân loại loại hình công việc, ưu tiên và ranh giới phạm vi |
| 6 | `Start Date` | Date | `DD/MM/YYYY` (trùng khung `02/11/2026 – 12/01/2027`) | Ngày bắt đầu kế hoạch, dùng để vẽ thanh thời gian trên `Roadmap` |
| 7 | `Target Date` | Date | `DD/MM/YYYY` | Ngày hoàn thành dự kiến trên `Roadmap` |
| 8 | `Estimate` | Number | Giờ công kỳ vọng `E` (đơn vị: giờ `h`, tổng `250.0h`) | Đo nỗ lực thực tế và cân bằng đều `62.5h/người` theo Task 03 |
| 9 | `Priority` | Single select | `High`, `Medium`, `Low` | Lọc và sắp xếp thứ tự ưu tiên thực thi trên Table |
| 10 | `Phase` | Single select | `GĐ1` $\rightarrow$ `GĐ6` | Hỗ trợ gom nhóm (`Group by`) theo giai đoạn trên Table/Board |

### 5.1. Quy ước vòng đời cột `Status`

```text
[Todo] ──(Nhận việc)──► [In Progress] ──(Gửi kết quả / Refs #id)──► [In Review] ──(PM/QA duyệt đạt AC)──► [Done]
```

- **Hiện trạng cần đồng bộ:** Trên ảnh chụp `Board View` (`View 1`) và `Table View` (`View 2`), Issue `#7` (`6.2.1 – Chuẩn bị slide và thuyết trình`) đang nằm ở cột `Backlog`, và Issue `#6` (`6.1.1`) hiển thị lệch trạng thái giữa ảnh chụp Board (`Done`) và Table (`Todo`). Nhóm thống nhất chuẩn hóa quy trình 4 trạng thái (`Todo` $\rightarrow$ `In Progress` $\rightarrow$ `In Review` $\rightarrow$ `Done`), chuyển `#7` sang `Todo` và giữ `#6` ở `Todo` cho tới khi hoàn thành gói phụ thuộc `#5`.

---

## 6. Quy tắc đặt tên và Issue Template chuẩn

### 6.1. Quy ước tiêu đề Issue

- **Cú pháp chuẩn:** `[WBS-x.y.z] Tên gói công việc` (ví dụ: `[WBS-1.1.1] Thống nhất đề tài và phạm vi`).
- **Lưu ý đồng bộ:** Trên GitHub Project hiện tại, các Issue `#1`–`#18` đang đặt tiêu đề theo dạng `x.y.z – Tên gói công việc` (ví dụ `1.1.1 – Thống nhất đề tài và phạm vi`). Nhóm giữ nguyên mã WBS ở đầu tiêu đề để truy vết 1-1 và khuyến nghị chuẩn hóa sang tiền tố `[WBS-x.y.z]` khi rà soát hoàn thiện.

### 6.2. Mẫu mô tả chuẩn cho mỗi Issue (Issue Template)

Toàn bộ 18 Issues sử dụng chung cấu trúc nội dung dưới đây (đối chiếu từ Từ điển WBS và Tuyên bố phạm vi ở Task 01):

```markdown
## 1. Mã WBS & Giai đoạn
- **Mã WBS:** `x.y.z`
- **Giai đoạn (Milestone):** GĐ... – ...
- **Ước lượng nỗ lực (Estimate):** `... giờ`

## 2. Mô tả công việc
[Mô tả cụ thể phạm vi công việc cần thực hiện theo Từ điển WBS và vai trò RACI.]

## 3. Sản phẩm đầu ra (Deliverable)
- [Tên tài liệu / bản thiết kế / module chức năng / báo cáo bàn giao cụ thể]

## 4. Phụ thuộc công việc
- Depends on `#<issue-id>` *(hoặc ghi: Không có phụ thuộc trực tiếp)*

## 5. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] Sản phẩm đầu ra hoàn chỉnh đúng mô tả và lưu đúng thư mục/nhánh `nhom10-66httt1`.
- [ ] Đáp ứng các tiêu chí kiểm tra chất lượng của gói WBS và được người giữ vai trò `A` / QA phê duyệt.
```

---

## 7. Cấu hình 03 khung nhìn (Views) và minh chứng giao diện

GitHub Project [quản lý nhiệm vụ - nhóm 10](https://github.com/users/hoanganhthu06/projects/7) được cấu hình đầy đủ **03 Views** (`View 1`, `View 2`, `View 3`) kèm bộ ảnh chụp minh chứng lưu tại thư mục `images/` (dung lượng mỗi ảnh đều nhỏ hơn 2 MB).

| Tab trên Project | Loại View | Tên tệp minh chứng | Dung lượng | Cấu hình & Mục đích sử dụng |
| :--- | :--- | :--- | :---: | :--- |
| `View 2` | **Table** | `images/table_view.png` | `~127 KB` | Hiển thị danh sách đầy đủ `18/18` Issues (`#1`–`#18`) với các trường `Title`, `Assignees`, `Status`, `Linked pull requests`, `Sub-issues progress` *(cần bật hiển thị thêm cột `Milestone`, `Labels`, `Priority`, `Estimate`, `Start Date`, `Target Date` trên giao diện)*. |
| `View 1` | **Board** | `images/board_view.png` | `~145 KB` | Layout Kanban nhóm theo `Status` (`Backlog`, `Todo`, `In Progress`, `In Review`, `Done`), theo dõi trực quan luồng dịch chuyển công việc của từng thành viên. |
| `View 3` | **Roadmap** | `images/roadmap_view.png` | `~77 KB` | Layout dòng thời gian từ `11/2026` đến `01/2027` dựa trên `Start Date` và `Target Date`, giúp quan sát trình tự 6 giai đoạn, phụ thuộc nối tiếp và các gói chạy song song. |

### 7.1. Minh chứng Table View (`View 2`)

![Table View – Quản lý nhiệm vụ nhóm 10](images/table_view.png)

### 7.2. Minh chứng Board View (`View 1`)

![Board View – Quản lý nhiệm vụ nhóm 10](images/board_view.png)

### 7.3. Minh chứng Roadmap View (`View 3`)

![Roadmap View – Quản lý nhiệm vụ nhóm 10](images/roadmap_view.png)

### 7.4. Minh chứng Issue đã Review hoặc Change Request (`CR-01`)

![Issue Review Sample](images/issue_review_sample.png)

> **Lưu ý tệp ảnh thứ 4:** Thư mục `images/` hiện đã có đủ 03 ảnh Views (`table_view.png`, `board_view.png`, `roadmap_view.png`). Nhóm cần chụp bổ sung ảnh màn hình chi tiết một Issue đã thực hiện đủ quy trình Review/Done (hoặc Issue mô phỏng `CR-01` thể hiện bình luận phê duyệt và liên kết commit) và lưu thành `images/issue_review_sample.png` (`< 2 MB`) trước khi nộp bài.

---

## 8. Checklist rà soát cấu hình trước khi nộp

- [x] Đã bật **Issues** trên kho Fork [hoanganhthu06/project-qldacnttt](https://github.com/hoanganhthu06/project-qldacnttt) và liên kết đủ 18 Issues (`#1`–`#18`) vào GitHub Project.
- [x] GitHub Project [quản lý nhiệm vụ - nhóm 10](https://github.com/users/hoanganhthu06/projects/7) đang ở chế độ **Public** và đã mời đủ 4 thành viên nhóm tham gia cộng tác.
- [x] Đã thiết kế cấu trúc **06 Milestones** khớp WBS Cấp 2 và xác định `Due date` theo lịch trình `Roadmap`.
- [x] Đã có đủ **03 Views** (`Board`, `Table`, `Roadmap`) cùng 03 ảnh minh chứng tương ứng trong `images/` (mỗi ảnh `< 2 MB`).
- [ ] Bật hiển thị đầy đủ các cột `Milestone`, `Labels`, `Priority`, `Estimate`, `Start Date`, `Target Date` trên `View 2` (Table) và cập nhật lại ảnh `images/table_view.png` nếu chỉnh sửa giao diện.
- [ ] Đồng bộ trạng thái `#6` về `Todo` và gộp cột `Backlog` (`#7`) về `Todo` để thống nhất workflow 4 trạng thái giữa `Board` và `Table`.
- [ ] Chuẩn hóa tiêu đề `[WBS-x.y.z]` (nếu nhóm chốt đổi hàng loạt) và kiểm tra 100% mô tả Issue trên GitHub có đủ `Deliverable` + tối thiểu 02 `Acceptance Criteria`.
- [ ] Bổ sung ảnh chụp thực tế `images/issue_review_sample.png` (`< 2 MB`).
