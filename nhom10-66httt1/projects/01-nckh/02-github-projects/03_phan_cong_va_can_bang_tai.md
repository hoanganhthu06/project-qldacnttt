# 03. PHÂN CÔNG VÀ CÂN BẰNG TẢI CÔNG VIỆC

## 1. Thông tin chung dự án và nhân sự

| Hạng mục | Thông tin chi tiết |
|---|---|
| Học phần | Quản Lý Dự Án Công Nghệ Thông Tin (`66HTTT1`) |
| Bài thực hành | Task 02 – Ánh xạ phạm vi dự án NCKH vào GitHub Projects và quản trị công việc nhóm |
| Đề tài NCKH | Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI |
| Nhóm thực hiện | `nhom10-66httt1` (04 thành viên) |
| Giảng viên hướng dẫn | Đỗ Oanh Cường |
| Kho lưu trữ (Fork) & Nhánh | [hoanganhthu06/project-qldacnttt](https://github.com/hoanganhthu06/project-qldacnttt) — nhánh `nhom10-66httt1` |
| GitHub Project (Public) | [quản lý nhiệm vụ - nhóm 10](https://github.com/users/hoanganhthu06/projects/7) |
| Khung thời gian & Tổng nỗ lực | `02/11/2026 – 12/01/2027` (7 tuần) — **18 Issues (`#1`–`#18`)**, tổng `Estimate` = **`137.0h`** |

### 1.1. Thành viên nhóm và tài khoản GitHub

| STT | Thành viên | Mã sinh viên | Vai trò (RACI) | Tài khoản GitHub | Phạm vi phụ trách chính |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | Hoàng Thị Anh Thư | `2451160830` | Nhóm trưởng (`PM`) | `hoanganhthu06` | Quản trị Project/Milestones, điều phối GĐ1, báo cáo & bàn giao GĐ6, duyệt mốc (`A`) |
| 2 | Vũ Thị Ánh | `2451160748` | Thành viên (`BA`) | `vungocanhs0701-debug` | Nghiên cứu tài liệu, khảo sát, đặc tả SRS (GĐ2) và thiết kế Wireframe (`3.2.1`) |
| 3 | Nguyễn Quang Huy | `2451160790` | Thành viên (`Planner/Dev`) | `HuyNguyen282` | Kiến trúc hệ thống, CSDL (`3.1.1`, `3.1.2`) và lập trình Backend API/AI, Frontend (`4.1.1`, `4.2.1`) |
| 4 | Hoàng Lã Gia Huy | `2451160788` | Thành viên (`Risk & QA`) | `GiaHuy912` | Theo dõi tiến độ/CR (`1.2.2`), tích hợp bản demo (`4.3.1`) và kiểm thử/đánh giá QA (GĐ5) |

---

## 2. Thống kê phân công và đánh giá cân bằng tải

Dữ liệu phân tích dưới đây được tổng hợp từ bảng ánh xạ 18 gói WBS (`02_bang_anh_xa_wbs_issues.md`), bảng ước lượng giờ công PERT (`137.0h`, mức trung bình lý thuyết = **`34.25h`/thành viên**, tương đương `25.0%`/người) và ma trận trách nhiệm RACI (`04_raci_va_kiem_soat_pham_vi.md`).

### 2.1. Thống kê tải theo người phụ trách chính 1–1 trên 18 Issues

| Thành viên (`GitHub`) | Vai trò | Issue phụ trách chính | Số Issue | Tỷ trọng Issue | Tổng `Estimate` | Tỷ trọng giờ công | Chênh lệch so với TB (`34.25h`) | Đánh giá tải sơ bộ |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Hoàng Thị Anh Thư** (`hoanganhthu06`) | PM | `#6`, `#7`, `#8`, `#9`, `#10`, `#11` | `6` | `33.3%` | **`40.0h`** | `29.2%` | `+5.75h` (`+16.8%`) | Cao về cả số Issue và giờ công |
| **Vũ Thị Ánh** (`vungocanhs0701-debug`) | BA | `#12`, `#13`, `#14`, `#15`, `#18` | `5` | `27.8%` | **`32.0h`** | `23.4%` | `-2.25h` (`-6.6%`) | Sát mức trung bình, cân đối |
| **Nguyễn Quang Huy** (`HuyNguyen282`) | Planner/Dev | `#1`, `#2`, `#16`, `#17` | `4` | `22.2%` | **`42.0h`** | `30.7%` | `+7.75h` (`+22.6%`) | **Cao nhất về giờ công** (quá tải cục bộ GĐ4) |
| **Hoàng Lã Gia Huy** (`GiaHuy912`) | Risk & QA | `#3`, `#4`, `#5` | `3` | `16.7%` | **`23.0h`** | `16.8%` | `-11.25h` (`-32.8%`) | Thấp nhất nếu chỉ tính Issue đứng tên chính |
| **Tổng cộng toàn dự án** | **4 TV** | **18 Issues (`#1`–`#18`)** | **`18`** | **`100.0%`** | **`137.0h`** | **`100.0%`** *(làm tròn)* | **`0.00h`** | **Chênh lệch max–min = `19.0h`** |

### 2.2. Phân bổ giờ công theo 6 Giai đoạn (Milestones)

| Milestone (WBS Cấp 2) | Khung thời gian (`Roadmap`) | Anh Thư (`PM`) | Vũ Thị Ánh (`BA`) | Quang Huy (`Dev`) | Gia Huy (`QA`) | Tổng giai đoạn |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `GĐ1 – Quản lý dự án` (`#8`–`#11`) | `02/11 – 10/11/2026` | `24.0h` | `0.0h` | `0.0h` | `0.0h` | **`24.0h`** |
| `GĐ2 – Nghiên cứu & phân tích YC` (`#12`–`#15`) | `09/11 – 18/11/2026` | `0.0h` | `25.0h` | `0.0h` | `0.0h` | **`25.0h`** |
| `GĐ3 – Thiết kế` (`#16`–`#18`) | `18/11 – 13/12/2026` | `0.0h` | `7.0h` | `12.0h` | `0.0h` | **`19.0h`** |
| `GĐ4 – Xây dựng prototype` (`#1`–`#3`) | `14/12/2026 – 02/01/2027` | `0.0h` | `0.0h` | **`30.0h`** | `7.0h` | **`37.0h`** |
| `GĐ5 – Kiểm thử & đánh giá` (`#4`, `#5`) | `03/01 – 09/01/2027` | `0.0h` | `0.0h` | `0.0h` | `16.0h` | **`16.0h`** |
| `GĐ6 – Báo cáo & bàn giao` (`#6`, `#7`) | `07/01 – 12/01/2027` | `16.0h` | `0.0h` | `0.0h` | `0.0h` | **`16.0h`** |
| **Tổng theo thành viên** | **7 tuần thực hiện** | **`40.0h`** | **`32.0h`** | **`42.0h`** | **`23.0h`** | **`137.0h`** |

### 2.3. Nhận xét và phát hiện bất hợp lý cần điều chỉnh

1. **Số lượng Issue không tỷ lệ thuận với khối lượng công việc thực tế:**
   - **Nguyễn Quang Huy** chỉ đứng tên **4/18 Issue (`22.2%`)** nhưng chịu tổng tải lớn nhất nhóm (**`42.0h` – `30.7%`**). Đặc biệt tại `GĐ4`, hai gói lõi `#1` (`16.0h`, `14/12–21/12/2026`) và `#2` (`14.0h`, `17/12–27/12/2026`) chạy gối đầu trong 5 ngày (`17/12–21/12/2026`), tổng lên tới **`30.0h`** — tạo **nút thắt cổ chai** rõ rệt trên đường găng.
2. **Độ lệch tải danh nghĩa vs. vai trò đồng thực hiện (`R`) trong RACI:**
   - **Hoàng Lã Gia Huy** chỉ đứng tên chính 3 Issue (`23.0h`), nhưng theo ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`) lại là người trực tiếp thực hiện (`R`) gói `#11` (`1.2.2 – Báo cáo tiến độ và kiểm soát thay đổi`, `6.0h`) và đồng thực hiện (`R`) ở `#2` (`4.2.1`), `#3` (`4.3.1`), `#7` (`6.2.1`). Việc dồn toàn bộ giờ công `#11` vào cột PM khiến tải danh nghĩa của **Hoàng Thị Anh Thư** tăng lên `40.0h`, còn **Gia Huy** bị ghi nhận thấp hơn thực tế.
3. **Sai lệch `Assignees` thực tế trên GitHub Project cần đồng bộ (đối chiếu tệp `02`):**
   - Issue `#17` (`3.1.2 – Thiết kế CSDL`): trên GitHub đang gán `vungocanhs0701-debug` → cần cập nhật lại thành `HuyNguyen282` cho khớp vai trò `A/R`.
   - Issue `#18` (`3.2.1 – Thiết kế Wireframe và UI`): trên GitHub đang gán `HuyNguyen282` → cần cập nhật lại thành `vungocanhs0701-debug` cho khớp vai trò `A/R`.
   - Các gói có nhiều người đồng thực hiện (`#9`, `#11`, `#12`, `#13`, `#15`, `#2`, `#6`, `#7`): cần rà soát gán đầy đủ đồng `Assignees` giữa người `R` và người `A` để bảng Table/Board phản ánh đúng thực tế.

### 2.4. Phương án cân bằng tải đề xuất (Resource Leveling theo RACI)

Để giải tỏa nút thắt cổ chai ở `GĐ4` và đưa tải 4 thành viên về sát mức trung bình **`34.25h`**, nhóm đề xuất 02 bước điều phối (giữ nguyên tổng `137.0h` và không thay đổi cấu trúc 18 gói WBS):

1. **Chuyển chủ trì thực hiện (`R`) gói `#11` (`1.2.2`, `6.0h`) về đúng Hoàng Lã Gia Huy (`GiaHuy912`):** Hoàng Thị Anh Thư (`hoanganhthu06`) giữ vai trò `A` kiểm duyệt. Tải Anh Thư giảm từ `40.0h` xuống **`34.0h`**; tải Gia Huy tăng từ `23.0h` lên **`29.0h`**.
2. **Phân tách đồng thực hiện gói `#2` (`4.2.1 – Xây dựng giao diện và kết nối API`, `14.0h`) tại `GĐ4`:** Khớp đúng định hướng phối hợp 4 thành viên đã ghi trong tệp `02` và RACI:
   - **Nguyễn Quang Huy (`HuyNguyen282`)** giữ `7.0h` (kiến trúc Frontend & kết nối API lõi AI).
   - **Hoàng Lã Gia Huy (`GiaHuy912`)** đảm nhận `5.0h` (kiểm tra luồng dữ liệu kết nối API, ràng buộc giao diện và tiêu chí QA đầu vào cho `#3`).
   - **Vũ Thị Ánh (`vungocanhs0701-debug`)** hỗ trợ `2.0h` (đối chiếu UI thực tế với Wireframe `#18` và nội dung nhãn/luồng người dùng).

| Thành viên (`GitHub`) | Tải ban đầu (`h`) | Điều chỉnh đề xuất | Tải sau cân bằng (`h`) | Tỷ trọng mới | Chênh lệch so với TB (`34.25h`) |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **Hoàng Thị Anh Thư** (`hoanganhthu06`) | `40.0h` | Chuyển phần `R` của `#11` (`-6.0h`), giữ vai trò `A` | **`34.0h`** | `24.8%` | `-0.25h` (`-0.7%`) |
| **Vũ Thị Ánh** (`vungocanhs0701-debug`) | `32.0h` | Hỗ trợ đối chiếu UI/Wireframe tại `#2` (`+2.0h`) | **`34.0h`** | `24.8%` | `-0.25h` (`-0.7%`) |
| **Nguyễn Quang Huy** (`HuyNguyen282`) | `42.0h` | Chia sẻ phần kết nối/QA & UI tại `#2` (`-7.0h`) | **`35.0h`** | `25.5%` | `+0.75h` (`+2.2%`) |
| **Hoàng Lã Gia Huy** (`GiaHuy912`) | `23.0h` | Nhận chính `#11` (`+6.0h`) + đồng thực hiện `#2` (`+5.0h`) | **`34.0h`** | `24.8%` | `-0.25h` (`-0.7%`) |
| **Tổng cộng** | **`137.0h`** | **Cân bằng nội bộ (`±0.0h`)** | **`137.0h`** | **`100.0%`** | **Chênh max–min còn `1.0h`** |

> **Nguyên tắc áp dụng:** Không tự ý sửa `Assignees` trên GitHub Project khi chưa được nhóm trưởng và các thành viên thống nhất; sau khi chốt phương án, nhóm cập nhật đồng bộ `Assignees`, `Estimate` trên `View 2` (Table) và đối chiếu lại bảng ánh xạ ở tệp `02`.

---

## 3. Mô phỏng vòng đời Issue (4 bước chuẩn)

Theo yêu cầu Task 02 và quy ước cột `Status` tại tệp `01`, tối thiểu **02 Issue** phải được thực hành khép kín đủ 04 bước:

```text
[Todo] ──(1. Nhận việc)──► [In Progress] ──(2. Commit [task02] + Refs #id)──► [In Review] ──(3. Duyệt AC & 4. Đóng)──► [Done]
```

Nhóm chọn 02 Issue đại diện giai đoạn đầu đã có đầu ra tài liệu rõ ràng trong bộ hồ sơ:
- **Issue [#8](https://github.com/hoanganhthu06/project-qldacnttt/issues/8)** — `1.1.1 – Thống nhất đề tài và phạm vi` (`GĐ1`, `4.0h`, `type:docs`, `priority:high`).
- **Issue [#12](https://github.com/hoanganhthu06/project-qldacnttt/issues/12)** — `2.1.1 – Tổng quan tài liệu và nghiên cứu liên quan` (`GĐ2`, `8.0h`, `type:research`, `priority:medium`).

### 3.1. Issue [#8](https://github.com/hoanganhthu06/project-qldacnttt/issues/8) – `1.1.1 – Thống nhất đề tài và phạm vi`

- **Milestone:** `GĐ1 – Quản lý dự án` | **Thời gian kế hoạch:** `02/11/2026 – 04/11/2026` | **Estimate:** `4.0h`
- **Assignees (theo RACI & GitHub):** Hoàng Thị Anh Thư (`hoanganhthu06` – `A/R`), phối hợp Vũ Thị Ánh (`vungocanhs0701-debug` – `R`)
- **Deliverable:** Tài liệu mục tiêu dự án (`01_tong_quan_va_muc_tieu.md`) và Tuyên bố phạm vi dự án (`02_tuyen_bo_pham_vi.md`) chốt cứng 6 hạng mục Must-Have phiên bản V1.0 (MVP).

| Bước | Hành động bắt buộc trên GitHub | Minh chứng cần kiểm tra |
| :---: | :--- | :--- |
| **1. Nhận việc** | `hoanganhthu06` kéo Issue `#8` từ `Todo` $\rightarrow$ `In Progress`, để lại bình luận xác nhận bắt đầu và phân việc rà soát phạm vi với `vungocanhs0701-debug`. | Timeline đổi Status + bình luận nhận việc trên `#8`. |
| **2. Liên kết commit** | Thực hiện commit cập nhật tài liệu phạm vi/đối chiếu lên nhánh `nhom10-66httt1`, commit message chứa `[task02]` và `Refs #8`. | Commit hiện tự động trong dòng sự kiện (Events) của `#8`. |
| **3. Kiểm duyệt** | Chuyển `#8` sang `In Review`; PM/QA đối chiếu Deliverable và tick đạt tối thiểu 02 tiêu chí nghiệm thu (`Acceptance Criteria`), để lại nhận xét phê duyệt. | Checklist AC được tick đủ + bình luận duyệt trên `#8`. |
| **4. Đóng hoàn tất** | Chuyển Status sang `Done` và nhấn `Close issue` (hoặc tự động đóng qua `Closes #8`). | Trạng thái `Closed` (Completed) khớp `Board`/`Table`. |

- **Commit tham chiếu thực tế (SHA):** *(Chưa cung cấp — cần đối chiếu `git log` trên nhánh `nhom10-66httt1` và điền mã SHA 7 ký tự thực tế trước khi nộp).*
- **Mẫu câu lệnh commit chuẩn:**

```bash
git commit -m "docs(nhom10-66httt1): [task02] cap nhat pham vi va muc tieu du an (Refs #8)"
```

### 3.2. Issue [#12](https://github.com/hoanganhthu06/project-qldacnttt/issues/12) – `2.1.1 – Tổng quan tài liệu và nghiên cứu liên quan`

- **Milestone:** `GĐ2 – Nghiên cứu & phân tích yêu cầu` | **Thời gian kế hoạch:** `09/11/2026 – 12/11/2026` | **Estimate:** `8.0h`
- **Assignees:** Vũ Thị Ánh (`vungocanhs0701-debug` – `A/R` theo RACI), phối hợp Nguyễn Quang Huy (`HuyNguyen282` – `R`). *(Lưu ý: trên `View 2` hiện đang hiển thị `hoanganhthu06`, nhóm cần bổ sung `vungocanhs0701-debug` làm Assignee chính cho đồng nhất).*
- **Deliverable:** Báo cáo tổng quan tài liệu và nghiên cứu liên quan về ứng dụng AI lập kế hoạch học tập cá nhân hóa cho sinh viên.

| Bước | Hành động bắt buộc trên GitHub | Minh chứng cần kiểm tra |
| :---: | :--- | :--- |
| **1. Nhận việc** | `vungocanhs0701-debug` chuyển `#12` từ `Todo` $\rightarrow$ `In Progress`, bình luận xác nhận phạm vi tổng hợp tài liệu (phụ thuộc `#8` đã hoàn thành). | Timeline đổi Status + bình luận nhận việc trên `#12`. |
| **2. Liên kết commit** | Push commit bổ sung/cập nhật tài liệu tổng quan trên nhánh `nhom10-66httt1` bằng tài khoản `vungocanhs0701-debug`, message chứa `[task02]` và `Refs #12`. | Commit hiện trong lịch sử liên kết của `#12`. |
| **3. Kiểm duyệt** | Chuyển `#12` sang `In Review`; `hoanganhthu06` (PM) hoặc `GiaHuy912` (QA) kiểm tra đủ nguồn tham khảo, cấu trúc và tick đạt toàn bộ Acceptance Criteria. | Checklist AC được tick đủ + bình luận duyệt trên `#12`. |
| **4. Đóng hoàn tất** | Chuyển Status sang `Done` và đóng Issue (`Close as completed`). | Trạng thái `Closed` đồng bộ trên `Board` & `Table`. |

- **Commit tham chiếu thực tế (SHA):** *(Chưa cung cấp — cần đối chiếu `git log` trên nhánh `nhom10-66httt1` và điền mã SHA 7 ký tự thực tế trước khi nộp).*
- **Mẫu câu lệnh commit chuẩn:**

```bash
git commit -m "docs(nhom10-66httt1): [task02] bo sung tong quan tai lieu nghien cuu lien quan (Refs #12)"
```

> **Lưu ý kiểm chứng trung thực:** Trên ảnh chụp `Board`/`Table` hiện tại (`images/board_view.png`, `images/table_view.png`), Issue `#8` và `#12` đã ở trạng thái `Done`, nhưng hồ sơ chưa kèm mã SHA commit, bình luận nhận việc hay ảnh lịch sử Review. Do đó, nhóm cần kiểm tra trực tiếp lịch sử 2 Issue này trên GitHub; nếu trước đó đã đóng nhưng chưa có commit `[task02]` + comment Review, nhóm có thể bổ sung commit liên kết hoặc thực hành trực tiếp đủ 4 bước trên 02 Issue đang mở ở trạng thái `In Review`/`In Progress` (`#15`, `#16`, `#17`, `#18`), sau đó chụp màn hình lưu tại `images/issue_review_sample.png` (`< 2 MB`).

---

## 4. Mô phỏng Change Request – `CR-01` (Kiểm soát trôi phạm vi)

Quy trình mô phỏng áp dụng đúng **Quy trình 5 bước xử lý Change Request** và **Bộ lọc MoSCoW V1.0** đã chốt trong tệp `04_raci_va_kiem_soat_pham_vi.md`.

### 4.1. Thông tin Phiếu Yêu cầu Thay đổi (`CR-01`)

| Trường thông tin | Nội dung kê khai mô phỏng |
| :--- | :--- |
| **Mã CR & Tiêu đề Issue** | `[CR-01] Bổ sung chức năng gửi thông báo nhắc lịch học qua email` |
| **Labels bắt buộc** | `type:change-request` *(bổ sung `out-of-scope` nếu PM phê duyệt từ chối/hoãn khỏi V1.0)* |
| **Người tiếp nhận & Đánh giá** | Hoàng Lã Gia Huy (`GiaHuy912` – Risk & QA), phối hợp Vũ Thị Ánh (`BA`) & Nguyễn Quang Huy (`Dev`) |
| **Phân loại theo MoSCoW** | **Should-Have (V1.1)** — hạng mục *8. Nhắc nhở lịch học & deadline*, **không thuộc** 6 tính năng Must-Have của V1.0 (MVP) |
| **Các gói WBS bị ảnh hưởng** | `2.2.2` (`#15`), `3.1.1` (`#16`), `3.1.2` (`#17`), `4.1.1` (`#1`), `4.2.1` (`#2`), `5.1.1` (`#4`) |
| **Mô tả yêu cầu** | Giả định trong quá trình rà soát đặc tả và thiết kế, phát sinh đề xuất bổ sung tính năng tự động gửi email nhắc sinh viên trước giờ học và hạn deadline. Yêu cầu này không nằm trong 18 gói WBS đã ánh xạ sang `#1`–`#18`. |

> *Ghi chú:* Đây là tình huống giả lập phục vụ thực hành kiểm soát phạm vi ở Task 02, không phải thay đổi đã được duyệt vào đường cơ sở WBS V1.0.

### 4.2. Phân tích tác động 4 chiều

| Chiều tác động | Đánh giá chi tiết | Mức độ |
| :--- | :--- | :---: |
| **1. Phạm vi (Scope / WBS)** | Phát sinh thêm nghiệp vụ cấu hình mẫu email, tác vụ lập lịch định kỳ (cron/scheduler) và cài đặt bật/tắt thông báo; chưa có gói công việc trong 18 gói WBS V1.0. | **Cao** |
| **2. Tiến độ (`Roadmap`)** | Cần bổ sung ước tính **`+12.0h` đến `+16.0h`** (`1.5–2.0` ngày công), trực tiếp kéo dài `GĐ4` (`14/12/2026 – 02/01/2027`) và đe dọa mốc tích hợp `#3`, kiểm thử `#4`–`#5` và bàn giao `#6`–`#7` (`12/01/2027`). | **Cao** |
| **3. Nhân lực / Nỗ lực** | Dồn thêm tải lên `HuyNguyen282` (đang cao nhất nhóm với `42.0h`, riêng `GĐ4` là `30.0h`) và tăng khối lượng kiểm thử cho `GiaHuy912`, đẩy tổng nỗ lực toàn dự án từ `137.0h` lên khoảng `149.0h – 153.0h`. | **Cao** |
| **4. Kỹ thuật & Rủi ro** | Phụ thuộc dịch vụ SMTP / Email API bên thứ ba (giới hạn quota gửi miễn phí, rơi vào hộp thư rác Spam, quản lý secret/token), tăng nguy cơ lỗi tích hợp khi demo bản mẫu. | **Trung bình – Cao** |

### 4.3. Phương án xử lý đề xuất & Thao tác trên GitHub

Căn cứ phân tích tác động mức **Cao** và ranh giới phạm vi **V1.0 (MVP)**, nhóm đề xuất **không đưa chức năng gửi email nhắc lịch vào giai đoạn hiện tại (hoãn sang phiên bản V1.1)** nhằm ngăn chặn *Scope Creep* và bảo vệ tiến độ 6 tính năng Must-Have.

Quy trình thao tác chuẩn trên kho [hoanganhthu06/project-qldacnttt/issues](https://github.com/hoanganhthu06/project-qldacnttt/issues):
1. Tạo Issue mới với tiêu đề `[CR-01] Bổ sung chức năng gửi thông báo nhắc lịch học qua email` *(không gán vào 6 Milestones thực thi V1.0)*.
2. Gắn nhãn `type:change-request` và ghi rõ mô tả, mã WBS ảnh hưởng, phân tích tác động 4 chiều và phương án đề xuất.
3. Gắn `Assignees` cho `GiaHuy912` (người lập/phân tích) và tag `@hoanganhthu06` (PM) xem xét phê duyệt.
4. Sau khi PM xác nhận từ chối/hoãn cho V1.0: gắn thêm nhãn `out-of-scope`, đăng bình luận ghi rõ lý do quyết định và đóng Issue theo tùy chọn **`Close as not planned`**.
5. Chụp ảnh màn hình Issue `CR-01` (hoặc Issue Review hoàn chỉnh) và lưu thành `images/issue_review_sample.png` (`< 2 MB`).

### 4.4. Trạng thái phê duyệt hiện tại

| Hạng mục | Trạng thái ghi nhận |
| :--- | :--- |
| Người có thẩm quyền phê duyệt | Hoàng Thị Anh Thư (`hoanganhthu06` – Nhóm trưởng/PM) |
| Phương án đề xuất | Từ chối đưa vào phạm vi V1.0; ghi nhận backlog cho phiên bản V1.1 |
| Quyết định thực tế của PM | *(Chưa xác nhận trên GitHub — cập nhật ngày & quyết định sau khi PM bình luận)* |
| Link Issue `CR-01` thực tế | *(Chưa tạo Issue — điền link `#19` hoặc số Issue tương ứng sau khi tạo)* |
| Trạng thái đóng Issue | *(Chỉ đánh dấu `Closed as not planned` + gắn `out-of-scope` sau khi PM thao tác thực tế)* |

**Mẫu bình luận phê duyệt tham khảo (chỉ đăng khi PM chính thức xác nhận):**

```text
[Quyết định PM – CR-01]
Nhóm thống nhất chưa đưa chức năng gửi email nhắc lịch học vào phạm vi V1.0 (MVP).
Lý do:
1. Yêu cầu thuộc nhóm Should-Have (V1.1), ngoài 6 tính năng Must-Have đã khóa Baseline.
2. Phát sinh ước tính +12h đến +16h công, làm quá tải GĐ4 (HuyNguyen282 đang chịu 30.0h) và tăng rủi ro trễ mốc bàn giao 12/01/2027.
3. Phụ thuộc dịch vụ SMTP/Email API bên ngoài, phát sinh rủi ro cấu hình khi demo prototype.
=> Đóng Issue theo trạng thái "Close as not planned", gắn nhãn `out-of-scope` và lưu vào backlog cho phiên bản V1.1.
```

---

## 5. Tổng kết

- Nhóm `nhom10-66httt1` đã ánh xạ đầy đủ **18/18 gói công việc WBS Cấp 3** sang **18 GitHub Issues (`#1`–`#18`)** trên 06 Milestones, với tổng nỗ lực chuẩn hóa **`137.0h`** (khớp 100% giữa tệp `01`, tệp `02` và hồ sơ ước lượng PERT Task 03).
- Phân tích cân bằng tải chỉ ra điểm quan trọng: dù **Hoàng Thị Anh Thư** giữ nhiều Issue nhất (`6` Issue – `40.0h`), **Nguyễn Quang Huy** mới là thành viên chịu tải giờ công cao nhất (`4` Issue – `42.0h`, riêng `GĐ4` chiếm `30.0h`), còn **Hoàng Lã Gia Huy** có tải danh nghĩa thấp nhất (`3` Issue – `23.0h`) do chưa hạch toán phần đồng thực hiện theo RACI. Sau khi áp dụng phương án cân bằng tải đề xuất (`#11` và chia sẻ `#2`), khối lượng 4 thành viên được đưa về mức rất cân bằng **`35.0h / 34.0h / 34.0h / 34.0h`** (độ lệch tối đa chỉ `1.0h`).
- Để hoàn tất hồ sơ nghiệm thu Task 02, nhóm cần hoàn thiện các thao tác thực tế trên GitHub (đồng bộ `Assignees` `#17`/`#18`, bật cột `Estimate`, chuẩn hóa `#6`/`#7`, thực hành đủ 4 bước kèm mã SHA commit cho 02 Issue, tạo & đóng Issue `CR-01`, và bổ sung ảnh `images/issue_review_sample.png`).

---

## 6. Checklist rà soát trước khi nộp

- [x] Đã đối chiếu đủ 18/18 Issues (`#1`–`#18`) với tổng `Estimate` = `137.0h` khớp tệp `01`, tệp `02` và Task 03.
- [x] Đã có đủ `Start Date` và `Target Date` (`02/11/2026 – 12/01/2027`) theo `View 3` (Roadmap).
- [x] Đã phân tích cân bằng tải theo cả số lượng Issue, giờ công `Estimate`, phân bổ theo 6 Milestones và ma trận RACI.
- [ ] Đồng bộ `Assignees` trên GitHub Project cho `#17` (`HuyNguyen282`), `#18` (`vungocanhs0701-debug`) và các gói đồng thực hiện sau khi nhóm chốt phương án cân bằng tải.
- [ ] Bật hiển thị cột `Estimate`, `Milestone`, `Labels`, `Priority`, `Start Date`, `Target Date` trên `View 2` (Table); đồng bộ trạng thái `#6` về `Todo` và chuyển `#7` từ `Backlog` sang `Todo`.
- [ ] Xác minh tối thiểu 02 Issue (`#8`, `#12` hoặc 02 Issue đang mở `#15`–`#18`) có đủ lịch sử nhận việc, commit chứa `[task02]` + `Refs #<id>`, bình luận Review/tick Acceptance Criteria và đóng Issue; điền mã SHA commit thực tế vào Mục 3.
- [ ] Tạo Issue `[CR-01]` trên GitHub với nhãn `type:change-request`, ghi nhận quyết định chính thức của PM (`hoanganhthu06`); nếu từ chối thì gắn thêm `out-of-scope` và đóng bằng `Close as not planned`.
- [ ] Chụp ảnh minh chứng Issue Review hoặc `CR-01` và lưu vào `images/issue_review_sample.png` (`< 2 MB`).
- [ ] Đảm bảo cả 04 thành viên (`hoanganhthu06`, `vungocanhs0701-debug`, `HuyNguyen282`, `GiaHuy912`) đều có ít nhất 01 commit hợp lệ chứa `[task02]` trên nhánh `nhom10-66httt1` bằng tài khoản GitHub cá nhân.