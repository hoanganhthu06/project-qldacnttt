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
| Khung thời gian & Tổng nỗ lực | `02/11/2026 – 12/01/2027` (`10 tuần 2 ngày` lịch trình; `8 tuần` hiệu dụng) — **18 Issues (`#1`–`#18`)**, tổng `Estimate` = **`250.0h`** (`62.5h`/thành viên) |

### 1.1. Thành viên nhóm và tài khoản GitHub

| STT | Thành viên | Mã sinh viên | Vai trò (RACI) | Tài khoản GitHub | Phạm vi phụ trách chính |
| :-: | :--- | :---: | :--- | :--- | :--- |
| 1 | Hoàng Thị Anh Thư | `2451160830` | Nhóm trưởng (`PM`) | `hoanganhthu06` | Quản trị Project/Milestones, điều phối GĐ1, báo cáo & bàn giao GĐ6, duyệt mốc (`A`) |
| 2 | Vũ Thị Ánh | `2451160748` | Thành viên (`BA`) | `vungocanhs0701-debug` | Nghiên cứu tài liệu, khảo sát, đặc tả SRS (GĐ2) và thiết kế Wireframe (`3.2.1`) |
| 3 | Nguyễn Quang Huy | `2451160790` | Thành viên (`Planner/Dev`) | `HuyNguyen282` | Kiến trúc hệ thống, CSDL (`3.1.1`, `3.1.2`) và lập trình Backend API/AI, Frontend (`4.1.1`, `4.2.1`) |
| 4 | Hoàng Lã Gia Huy | `2451160788` | Thành viên (`Risk & QA`) | `GiaHuy912` | Theo dõi tiến độ/CR (`1.2.2`), tích hợp bản demo (`4.3.1`) và kiểm thử/đánh giá QA (GĐ5) |

---

## 2. Thống kê phân công và đánh giá cân bằng tải

Dữ liệu phân tích dưới đây được tổng hợp từ bảng ánh xạ 18 gói WBS (`02_bang_anh_xa_wbs_issues.md`), bảng ước lượng giờ công PERT (`250.0h`, mức trung bình mục tiêu = **`62.5h`/thành viên**, tương đương `25.0%`/người; tổng quỹ khả dụng nhóm = **`289.0h`**) và ma trận trách nhiệm RACI (`04_raci_va_kiem_soat_pham_vi.md`).

### 2.1. Thống kê tải theo người chủ trì 1–1 trên 18 Issues

| Thành viên (`GitHub`) | Vai trò | Issue chủ trì chính (`5–5–4–4`) | Số Issue | Tỷ trọng Issue | Tổng `Estimate` đứng tên | Tỷ trọng giờ công | Chênh lệch so với TB (`62.5h`) | Đánh giá tải sơ bộ |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Hoàng Thị Anh Thư** (`hoanganhthu06`) | PM | `#6`, `#7`, `#8`, `#9`, `#10` | `5` | `27.8%` | **`63.0h`** | `25.2%` | `+0.5h` (`+0.8%`) | Gồm trọn `#10` họp cả nhóm (`21.0h`) và `#6` (`17.5h`) |
| **Vũ Thị Ánh** (`vungocanhs0701-debug`) | BA | `#12`, `#13`, `#14`, `#15`, `#18` | `5` | `27.8%` | **`50.5h`** | `20.2%` | `-12.0h` (`-19.2%`) | Thấp hơn thực tế nếu chưa tính phần đồng thực hiện `#2`, `#4`, `#6` |
| **Nguyễn Quang Huy** (`HuyNguyen282`) | Planner/Dev | `#1`, `#2`, `#16`, `#17` | `4` | `22.2%` | **`86.0h`** | `34.4%` | `+23.5h` (`+37.6%`) | **Cao nhất về giờ công** (nút thắt GĐ4: `#1 + #2 = 67.0h`) |
| **Hoàng Lã Gia Huy** (`GiaHuy912`) | Risk & QA | `#11`, `#3`, `#4`, `#5` | `4` | `22.2%` | **`50.5h`** | `20.2%` | `-12.0h` (`-19.2%`) | Thấp hơn thực tế nếu chưa tính phần đồng thực hiện `#10`, `#14`, `#6` |
| **Tổng cộng toàn dự án** | **4 TV** | **18 Issues (`#1`–`#18`)** | **`18`** | **`100.0%`** | **`250.0h`** | **`100.0%`** | **`0.0h`** | **Chênh lệch max–min = `35.5h`** |

### 2.2. Phân bổ giờ công theo 6 Giai đoạn (Milestones)

| Milestone (WBS Cấp 2) | Khung thời gian (`Roadmap`) | Anh Thư (`PM`) | Vũ Thị Ánh (`BA`) | Quang Huy (`Dev`) | Gia Huy (`QA`) | Tổng giai đoạn |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `GĐ1 – Quản lý dự án` (`#8`–`#11`) | `02/11/2026 – 11/01/2027` | `34.0h` | `0.0h` | `0.0h` | `8.5h` | **`42.5h`** |
| `GĐ2 – Nghiên cứu & phân tích YC` (`#12`–`#15`) | `09/11 – 24/11/2026` | `0.0h` | `39.0h` | `0.0h` | `0.0h` | **`39.0h`** |
| `GĐ3 – Thiết kế` (`#16`–`#18`) | `24/11 – 09/12/2026` | `0.0h` | `11.5h` | `19.0h` | `0.0h` | **`30.5h`** |
| `GĐ4 – Xây dựng prototype` (`#1`–`#3`) | `08/12/2026 – 02/01/2027` | `0.0h` | `0.0h` | **`67.0h`** | `13.5h` | **`80.5h`** |
| `GĐ5 – Kiểm thử & đánh giá` (`#4`, `#5`) | `02/01 – 09/01/2027` | `0.0h` | `0.0h` | `0.0h` | `28.5h` | **`28.5h`** |
| `GĐ6 – Báo cáo & bàn giao` (`#6`, `#7`) | `04/01 – 12/01/2027` | `29.0h` | `0.0h` | `0.0h` | `0.0h` | **`29.0h`** |
| **Tổng theo thành viên** | **`02/11/2026 – 12/01/2027`** | **`63.0h`** | **`50.5h`** | **`86.0h`** | **`50.5h`** | **`250.0h`** |

### 2.3. Nhận xét và phát hiện bất hợp lý cần điều chỉnh

1. **Tải dồn quá nặng vào Dev chính (`86.0h` theo Issue / `107.0h` trước cân bằng):**
   - **Nguyễn Quang Huy** chỉ đứng tên **4/18 Issue (`22.2%`)** nhưng chịu tới **`86.0h` (`34.4%`)**, riêng GĐ4 là **`67.0h` (`#1` và `#2`)**. Nếu tính theo phân công ban đầu chưa san tải (`107.0h / 72.0h` khả dụng = `148.6%`), Quang Huy quá tải nặng; trong khi **Anh Thư (`34.5h`)** và **Gia Huy (`45.5h`)** vẫn còn dư quỹ giờ.
2. **Chưa cân bằng đều 4 thành viên (`62.5h / người`):**
   - Nếu không hạch toán đầy đủ các gói đồng thực hiện và san sẻ các phần việc phù hợp kỹ năng (`Auth/CRUD BE`, `Bootstrap FE`, `dữ liệu khảo sát`, `Test Case`, `viết chương QA trong báo cáo`), tải giữa người làm nhiều nhất và ít nhất chênh lệch rất lớn.
3. **Sai lệch `Assignees` và mốc ngày thực tế trên GitHub Project cần đồng bộ:**
   - Phải sửa đúng thứ tự phụ thuộc trên `View 3` (Roadmap): `#1, #2` xong `25–27/12` $\rightarrow$ `#3` (`27/12–02/01`) $\rightarrow$ `#4` (`02/01–06/01`) $\rightarrow$ `#5` (`06/01–09/01`) $\rightarrow$ `#6` (`04/01–10/01`) $\rightarrow$ `#7` (`10/01–12/01`), đồng bộ `Assignees` cho `#17` (`HuyNguyen282`), `#18` (`vungocanhs0701-debug`) và các gói đồng thực hiện.

### 2.4. Phương án phân công cân bằng đều 100% (`62.5h / thành viên` — đồng bộ Task 03)

Để đảm bảo **mỗi thành viên thực hiện bằng nhau chính xác `62.5 giờ` (`25.0%` tổng dự án)** mà vẫn bám sát vai trò chuyên môn và Skill Matrix:

1. **San tải GĐ3 & GĐ4 (giải tỏa nút thắt cho Quang Huy từ `107.0h` về `62.5h`):**
   - **`3.1.2` (`8.5h`):** Quang Huy thiết kế ERD (`6.5h`), Gia Huy hỗ trợ viết dữ liệu mẫu & kiểm tra script SQL (`2.0h`).
   - **`3.2.1` (`11.5h`):** Vũ Ánh chủ trì Wireframe (`9.0h`), Anh Thư hỗ trợ rà soát luồng & hoàn thiện màn hình phụ (`2.5h`).
   - **`4.1.1` (`36.5h`):** Quang Huy code lõi thuật toán lập lịch & LLM API (`22.0h`), Anh Thư (`3/5` BE) code API Auth/CRUD (`10.0h`), Gia Huy test API bằng Postman & unit check (`4.5h`).
   - **`4.2.1` (`30.5h`):** Anh Thư (`10.5h`) & Vũ Ánh (`8.5h`) dựng các trang Bootstrap 5/React, Quang Huy nối state & AI UI (`7.0h`), Gia Huy kiểm tra form validation (`4.5h`).
   - **`4.3.1` (`13.5h`):** Gia Huy chủ trì deploy Render/Vercel & smoke test (`9.0h`), Quang Huy (`3.0h`), Anh Thư (`1.5h`).
2. **Phân bổ hợp lý GĐ1, GĐ2, GĐ5 & GĐ6:**
   - **Họp nhóm `#10` (`21.0h`):** Anh Thư `6.0h` *(chủ trì & biên bản)*, Vũ Ánh `5.0h`, Gia Huy `5.0h`, Quang Huy `5.0h`.
   - **Báo cáo tiến độ & CR `#11` (`8.5h`):** Gia Huy `7.0h`, Anh Thư `1.5h`.
   - **Nghiên cứu & Khảo sát (`#12–#15`):** Vũ Ánh dẫn chính (`8.0h + 6.5h + 3.5h + 9.5h`), Anh Thư hỗ trợ (`3.5h + 2.0h + 2.0h`), Gia Huy hỗ trợ làm sạch 50–100 phiếu khảo sát (`4.0h`).
   - **Kiểm thử `#4` (`12.5h`) & Bugfix/Thử nghiệm `#5` (`16.0h`):** Gia Huy (`9.5h + 8.5h`), Vũ Ánh (`3.0h` lập Test Case từ SRS + `1.5h` cập nhật SRS), Quang Huy (`4.0h` fix bug lõi), Anh Thư (`2.0h` tổng hợp số liệu 15–20 SV).
   - **Báo cáo `#6` (`17.5h`) & Slide `#7` (`11.5h`):** Anh Thư (`8.5h + 3.5h`), Vũ Ánh (`3.5h + 2.5h`), Gia Huy (`5.5h` viết chương Kiểm thử/Rủi ro + `3.0h` slide), Quang Huy (`2.5h` slide & demo kỹ thuật).

| Thành viên (`GitHub`) | Quỹ khả dụng (`Tệp 01`) | Tải trước cân bằng (`h`) | Tải sau cân bằng (`h`) | Tỷ trọng công việc | `Utilization (%)` | Trạng thái |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Hoàng Thị Anh Thư** (`hoanganhthu06`) | `72.0h` | `34.5h` | **`62.5h`** | **`25.0%`** | **`86.8%`** | Cân bằng tối ưu |
| **Vũ Thị Ánh** (`vungocanhs0701-debug`) | `72.0h` | `63.0h` | **`62.5h`** | **`25.0%`** | **`86.8%`** | Cân bằng tối ưu |
| **Nguyễn Quang Huy** (`HuyNguyen282`) | `72.0h` | `107.0h` | **`62.5h`** | **`25.0%`** | **`86.8%`** | Cân bằng tối ưu |
| **Hoàng Lã Gia Huy** (`GiaHuy912`) | `73.0h` | `45.5h` | **`62.5h`** | **`25.0%`** | **`85.6%`** | Cân bằng tối ưu |
| **Tổng cộng** | **`289.0h`** | **`250.0h`** | **`250.0h`** | **`100.0%`** | **`TB: 86.5%` \| `Max–Min: 1.2%`** | **4/4 làm bằng nhau (`62.5h`)** |

> **Nguyên tắc áp dụng:** Không tự ý sửa `Assignees` trên GitHub Project khi chưa được nhóm trưởng và các thành viên thống nhất; sau khi chốt phương án, nhóm cập nhật đồng bộ `Assignees`, `Estimate` trên `View 2` (Table) và đối chiếu lại bảng ánh xạ ở tệp `02`.

---

## 3. Mô phỏng vòng đời Issue (4 bước chuẩn)

Theo yêu cầu Task 02 và quy ước cột `Status` tại tệp `01`, tối thiểu **02 Issue** phải được thực hành khép kín đủ 04 bước:

```text
[Todo] ──(1. Nhận việc)──► [In Progress] ──(2. Commit [task02] + Refs #id)──► [In Review] ──(3. Duyệt AC & 4. Đóng)──► [Done]
```

Nhóm chọn 02 Issue đại diện giai đoạn đầu đã có đầu ra tài liệu rõ ràng trong bộ hồ sơ:
- **Issue [#8](https://github.com/hoanganhthu06/project-qldacnttt/issues/8)** — `1.1.1 – Thống nhất đề tài và phạm vi` (`GĐ1`, `5.5h`, `type:docs`, `priority:high`).
- **Issue [#12](https://github.com/hoanganhthu06/project-qldacnttt/issues/12)** — `2.1.1 – Tổng quan tài liệu và nghiên cứu liên quan` (`GĐ2`, `11.5h`, `type:research`, `priority:medium`).

### 3.1. Issue [#8](https://github.com/hoanganhthu06/project-qldacnttt/issues/8) – `1.1.1 – Thống nhất đề tài và phạm vi`

- **Milestone:** `GĐ1 – Quản lý dự án` | **Thời gian kế hoạch:** `02/11/2026 – 04/11/2026` | **Estimate:** `5.5h`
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

- **Milestone:** `GĐ2 – Nghiên cứu & phân tích yêu cầu` | **Thời gian kế hoạch:** `09/11/2026 – 14/11/2026` | **Estimate:** `11.5h`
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
| **2. Tiến độ (`Roadmap`)** | Cần bổ sung ước tính **`+12.0h` đến `+16.0h`** (`1.5–2.0` ngày công), trực tiếp kéo dài `GĐ4` (`08/12/2026 – 02/01/2027`) và đe dọa mốc tích hợp `#3`, kiểm thử `#4`–`#5` và bàn giao `#6`–`#7` (`12/01/2027`). | **Cao** |
| **3. Nhân lực / Nỗ lực** | Dồn thêm tải lên `HuyNguyen282` (đang đạt `62.5h` / `72.0h` = `86.8%`, sát ngưỡng `90%`) và tăng khối lượng kiểm thử cho `GiaHuy912` (`85.6%`), đẩy tổng nỗ lực toàn dự án từ `250.0h` lên khoảng `262.0h – 266.0h` (thu hẹp phần đệm dự phòng). | **Cao** |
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
2. Phát sinh ước tính +12h đến +16h công, đẩy `HuyNguyen282` & `GiaHuy912` vượt ngưỡng an toàn và tăng rủi ro trễ mốc bàn giao 12/01/2027.
3. Phụ thuộc dịch vụ SMTP/Email API bên ngoài, phát sinh rủi ro cấu hình khi demo prototype.
=> Đóng Issue theo trạng thái "Close as not planned", gắn nhãn `out-of-scope` và lưu vào backlog cho phiên bản V1.1.
```

---

## 5. Tổng kết

- Nhóm `nhom10-66httt1` đã ánh xạ đầy đủ **18/18 gói công việc WBS Cấp 3** sang **18 GitHub Issues (`#1`–`#18`)** trên 06 Milestones, với tổng nỗ lực chuẩn hóa **`250.0h`** (khớp 100% giữa tệp `01`, tệp `02` và hồ sơ ước lượng PERT Task 03).
- Phân tích cân bằng tải chỉ ra điểm bất hợp lý ban đầu: tải theo Issue đứng tên lệch `50.5h – 86.0h`, còn theo phân công sơ bộ thì **Nguyễn Quang Huy** bị quá tải (`107.0h / 72.0h = 148.6%`). Sau khi áp dụng phương án cân bằng tải mới đồng bộ với Task 03, **4/4 thành viên làm bằng nhau chính xác `62.5h` (`25.0%`/người)** với mức sử dụng **`85.6% – 86.8%`** (`Max–Min = 1.2%`, 0/4 quá tải).
- Để hoàn tất hồ sơ nghiệm thu Task 02, nhóm cần cập nhật các thao tác thực tế trên giao diện web GitHub (`Estimate = 250.0h`, `Assignees`, `Start/Target Date`, trạng thái `#6`/`#7`, 02 Issue mẫu kèm SHA, Issue `CR-01`) và chụp lại ảnh minh chứng.

---

## 6. Checklist rà soát trước khi nộp

- [x] Đã đối chiếu đủ 18/18 Issues (`#1`–`#18`) với tổng `Estimate` = `250.0h` (`62.5h`/người) khớp tệp `01`, tệp `02` và Task 03.
- [x] Đã có đủ `Start Date` và `Target Date` (`02/11/2026 – 12/01/2027`) theo `View 3` (Roadmap).
- [x] Đã phân tích cân bằng tải theo cả số lượng Issue, giờ công `Estimate`, phân bổ theo 6 Milestones và ma trận RACI.
- [ ] Đồng bộ `Assignees` trên GitHub Project cho `#17` (`HuyNguyen282`), `#18` (`vungocanhs0701-debug`) và các gói đồng thực hiện sau khi nhóm chốt phương án cân bằng tải.
- [ ] Bật hiển thị cột `Estimate`, `Milestone`, `Labels`, `Priority`, `Start Date`, `Target Date` trên `View 2` (Table); đồng bộ trạng thái `#6` về `Todo` và chuyển `#7` từ `Backlog` sang `Todo`.
- [ ] Xác minh tối thiểu 02 Issue (`#8`, `#12` hoặc 02 Issue đang mở `#15`–`#18`) có đủ lịch sử nhận việc, commit chứa `[task02]` + `Refs #<id>`, bình luận Review/tick Acceptance Criteria và đóng Issue; điền mã SHA commit thực tế vào Mục 3.
- [ ] Tạo Issue `[CR-01]` trên GitHub với nhãn `type:change-request`, ghi nhận quyết định chính thức của PM (`hoanganhthu06`); nếu từ chối thì gắn thêm `out-of-scope` và đóng bằng `Close as not planned`.
- [ ] Chụp ảnh minh chứng Issue Review hoặc `CR-01` và lưu vào `images/issue_review_sample.png` (`< 2 MB`).
- [ ] Đảm bảo cả 04 thành viên (`hoanganhthu06`, `vungocanhs0701-debug`, `HuyNguyen282`, `GiaHuy912`) đều có ít nhất 01 commit hợp lệ chứa `[task02]` trên nhánh `nhom10-66httt1` bằng tài khoản GitHub cá nhân.