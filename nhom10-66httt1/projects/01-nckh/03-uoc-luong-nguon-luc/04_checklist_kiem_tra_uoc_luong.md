# 04. CHECKLIST TỰ KIỂM TRA ƯỚC LƯỢNG NGUỒN LỰC (C01–C15)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện kiểm tra (QA / Self-Audit):** Hoàng Lã Gia Huy (MSV: `2451160788` — Thành viên / Risk & QA)
- **Ngày cập nhật rà soát:** `17/12/2026` *(lần kiểm tra ban đầu: `11/12/2026`)*
- **Khung thời gian đồng bộ:** `02/11/2026 – 12/01/2027` (`10 tuần 2 ngày` lịch trình; `8 tuần` hiệu dụng)
- **Hồ sơ đầu vào đối chiếu:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` *(Nguyễn Quang Huy)*
  - `02_bang_uoc_luong_pert_wbs.md` *(Hoàng Thị Anh Thư)*
  - `03_danh_gia_va_can_bang_nguon_luc.md` *(Vũ Thị Ánh)*
  - Hồ sơ Task 01 (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`) & Task 02 (`02-github-projects/01..03`)

---

## 1. Tóm Tắt Kết Quả Tự Kiểm Tra (Executive Summary)

### 1.1. Tổng hợp kết quả theo 4 nhóm tiêu chí

| Nhóm tiêu chí | Phạm vi kiểm tra | Số tiêu chí đạt | Trạng thái | Ghi chú kiểm toán |
| :--- | :--- | :---: | :--- | :--- |
| **Nhóm A (`C01–C04`)** | Phạm vi và độ bao phủ ước lượng | **4 / 4** | Đạt chuẩn | Bao phủ 18/18 gói WBS Cấp 3, đủ 6 nhóm việc ẩn (đúng *person-hours*), sạch Out-of-Scope, đủ 4 nhóm RBS kèm LLM API. |
| **Nhóm B (`C05–C08`)** | Phương pháp, độ tin cậy & tính thực tế | **4 / 4** | Đạt chuẩn | Khắc phục triệt để *Under-estimate* (`137.0h` $\rightarrow$ `250.0h`, TB `13.89h/gói`), chuẩn hóa ngân sách & đơn giá theo vai trò. |
| **Nhóm C (`C09–C12`)** | Năng lực thực tế và cân bằng nguồn lực | **4 / 4** | Đạt chuẩn | Đã điền đủ mốc `02/11/2026 – 12/01/2027` ở Tệp 01; **4/4 thành viên làm bằng nhau `62.5h` (`85.6%–86.8%`, `Max–Min = 1.2%`)**. |
| **Nhóm D (`C13–C15`)** | Đồng bộ GitHub Projects & Kỷ luật Git | **2 / 3** *(1 chờ thao tác web)* | Đang theo dõi | Hồ sơ markdown Task 02 (`01..03`) đã đồng bộ `250.0h` và lịch thực tế; còn thao tác bấm cập nhật giao diện web GitHub Projects + chụp ảnh mới (`AF-03`). |
| **Tổng cộng** | **15 tiêu chí (`C01–C15`)** | **14 / 15 đạt, 1 chờ thao tác web** | **Sẵn sàng nghiệm thu tài liệu** | Số liệu liên tệp giữa Task 02 & Task 03 khớp 100%, 0 lỗi toán học. |

### 1.2. Các chỉ số định lượng đã kiểm chứng độc lập
- **Độ bao phủ WBS & Tổng hợp PERT:** `18 / 18` gói WBS Cấp 3 (`1.1.1` $\rightarrow$ `6.2.1`), tổng `O = 168 giờ`, `M = 236 giờ`, `P = 388 giờ`, tổng giờ công kỳ vọng **`E = 250.00 giờ`** (trung bình **`13.89 giờ/gói`**, `GH Est. = 250.0h`), độ lệch chuẩn tổng hợp $\sigma_{\text{tổng}} = \sqrt{101.50} \approx \mathbf{10.07\text{ giờ}}$.
- **Quỹ giờ khả dụng vs. Nhu cầu có dự phòng:** Khung `02/11/2026 – 12/01/2027` (`8 tuần` hiệu dụng) cho quỹ khả dụng **`289.0 giờ`** (`Available Hours`). Nỗ lực cơ sở **`250.0 giờ`** (`86.5%` công suất) + quỹ dự phòng rủi ro 15% (**`37.50 giờ`**) = **`287.50 giờ`** $\le$ `289.0 giờ` (còn dư địa `1.50 giờ`).
- **Hiệu quả cân bằng tải (`Utilization %`):**
  - *Trước điều chỉnh:* `47.9%` (Anh Thư `34.5h`) – `62.3%` (Gia Huy `45.5h`) – `87.5%` (Vũ Ánh `63.0h`) – **`148.6%` (Quang Huy `107.0h`, quá tải `+35.0h`)**; chênh lệch Max–Min = **`100.7%`**.
  - *Sau điều chỉnh:* `85.6%` (Gia Huy `62.5h`) – `86.8%` (Anh Thư `62.5h`) – `86.8%` (Vũ Ánh `62.5h`) – `86.8%` (Quang Huy `62.5h`); **4/4 thành viên làm bằng nhau `62.5h` (`25.0%`/người), 0/4 quá tải**, chênh lệch Max–Min = **`1.2%`** ($\le 20\%$).
- **Dự toán ngân sách chuẩn (Tệp 01 Mục 6 & Tệp 02 Mục 4.2):** Tổng dự toán quy đổi = **`18.648.750 VNĐ`** (trong đó nhân công quy đổi `15.625.000 VNĐ` theo đơn giá `55k–70k/h`, dự phòng rủi ro 15% `2.343.750 VNĐ`, chi phí trực tiếp & dự phòng kỹ thuật `680.000 VNĐ` với thực chi tối thiểu `200.000 VNĐ` tiền in 4 bản báo cáo).

---

## 2. Chi Tiết 15 Tiêu Chí Checklist (`C01–C15`) Kèm Minh Chứng Đối Chiếu

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - **Minh chứng thực tế:** Bảng PERT Mục 2 Tệp 02 liệt kê đầy đủ **18 / 18** gói WBS Cấp 3 từ `1.1.1` đến `6.2.1` khớp 100% cây WBS Task 01: MS1 (`4` gói: `42.50h`), MS2 (`4` gói: `39.00h`), MS3 (`3` gói: `30.67h`), MS4 (`3` gói: `80.33h`), MS5 (`2` gói: `28.50h`), MS6 (`2` gói: `29.00h`), tổng `E = 250.00h` (`GH Est. = 250.0h`).

- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (*bug fixing*), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - **Minh chứng thực tế:** Toàn bộ các công việc ẩn có dòng PERT riêng và tính đúng theo *person-hours*, tổng cộng **`110.0 giờ`** (`44.0%` tổng nỗ lực): `1.2.1` (`21.0h`), `1.2.2` (`8.5h`), `2.2.1` (`9.5h`), `4.3.1` (`13.5h`), `5.1.1` (`12.5h`), `5.2.1` (`16.0h`), `6.1.1` (`17.5h`), `6.2.1` (`11.5h`).

- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - **Minh chứng thực tế:** Không xuất hiện tích hợp LMS trường, tự huấn luyện LLM trên GPU, app mobile native hay mạng xã hội/thanh toán.

- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/Cloud, Phần mềm/LLM API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - **Minh chứng thực tế:** Đủ 4 nhóm RBS tại Tệp 01 Mục 1 & Mục 5–6 và Tệp 02 Mục 4, trong đó đã bổ sung rõ mục **Dịch vụ AI / LLM API** (`Gemini/OpenAI API`) cùng dự phòng tài chính tương ứng (`200.000 VNĐ` API + `180.000 VNĐ` hosting + `100.000 VNĐ` khảo sát + `200.000 VNĐ` in ấn).

---

### Nhóm B — Kiểm tra phương pháp, độ tin cậy và tính thực tế

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `0 < O < M < P`, lệch phải (`P - M > M - O`) và tính đúng `E`, `sigma`, `V`.
  - **Minh chứng thực tế:** Kiểm chứng toán học độc lập toàn bộ **18 / 18 hàng** tại Mục 3.1 bên dưới xác nhận 100% chính xác.

- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - **Minh chứng thực tế:** Đánh dấu **Cao** ($\sigma \ge 2.50\text{h}$) cho **04 gói**: `4.1.1` (`P-O=34h`, $\sigma=5.67\text{h}$), `4.2.1` (`P-O=27h`, $\sigma=4.50\text{h}$), `4.3.1` (`P-O=17h`, $\sigma=2.83\text{h}$), `5.2.1` (`P-O=16h`, $\sigma=2.67\text{h}$) và **Trung bình–Cao** ($\sigma \ge 2.00\text{h}$) cho **02 gói**: `1.2.1`, `6.1.1`, kèm biện pháp giảm thiểu ở Mục 6 Tệp 02.

- [x] **C07.** Có cột giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng, phản ánh đúng khối lượng thực tế (không *Under-estimate*).
  - **Minh chứng thực tế:** Trung bình đạt **`13.89h/gói`** (`250.0h` cho 18 gói), GĐ4 Prototype chiếm **`32.1%`** (`80.33h`), họp định kỳ tính đủ `person-hours` (`21.0h` cho 4 người trong 8–10 tuần), sửa lỗi & thử nghiệm 15–20 SV đạt `16.0h`, báo cáo NCKH 35–40 trang đạt `17.5h`.

- [x] **C08.** Quỹ giờ áp dụng `Focus Factor` thực tế (`0.70–0.75`) và tách riêng dòng **dự phòng rủi ro (15%)** cả về giờ công và ngân sách.
  - **Minh chứng thực tế:** Quỹ dự phòng tách riêng **`37.50 giờ`** (tổng kế hoạch `287.50h`) và **`2.343.750 VNĐ`** (`15% × 15.625.000 VNĐ`) đồng bộ giữa Tệp 01 Mục 6 và Tệp 02 Mục 3.1, 4.2.

---

### Nhóm C — Kiểm tra năng lực thực tế và cân bằng nguồn lực

- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi và lịch nghỉ lễ theo đúng khung `02/11/2026 – 12/01/2027`.
  - **Minh chứng thực tế:** Tệp 01 Mục 4 đã điền đầy đủ mốc **`02/11/2026 – 12/01/2027`** (`10 tuần 2 ngày`), trừ Tuần 5 (`30/11–06/12/2026` thi giữa kỳ) và Tuần 9 (`28/12/2026–03/01/2027` Tết Dương lịch/ôn thi) còn **`8 tuần` hiệu dụng**, tổng `Available Hours = 289 giờ` (`72h / 72h / 73h / 72h`), đã xóa toàn bộ chuỗi giữ chỗ mẫu.

- [x] **C10.** Sau cân bằng tải, **0/4 thành viên quá tải (`> 100%`)** và chênh lệch Max–Min `<= 20%`.
  - **Minh chứng thực tế:** Từ `148.6%` (Quang Huy quá tải `+35.0h`, chênh `100.7%`) điều phối về **4/4 thành viên làm bằng nhau `62.5h` (`85.6% – 86.8%`)**, chênh lệch Max–Min còn **`1.2%`** ($\le 20\%$).

- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ **Skill Gap** và **SPOF**, kèm phương án đào tạo/dự phòng cụ thể.
  - **Minh chứng thực tế:** Tệp 01 Mục 3 bổ sung cột **Tích hợp AI / Prompt & Thuật toán lịch** (thành 8 kỹ năng) và viết nhận xét thực tế; Tệp 03 Mục 2 phân tích đủ `SG-01..03` và `SPOF-01..02` kèm giải pháp **4h Spike** (`3.1.1`), **Rule-based Constraint Check** và **Backup Owner** (Anh Thư `3/5` BE/FE).

- [x] **C12.** Đã đánh giá tính khả thi dữ liệu, hạ tầng/AI API và ngân sách; có phương án dự phòng rõ ràng.
  - **Minh chứng thực tế:** Khớp 100% giữa Tệp 01 Mục 5–6 và Tệp 03 Mục 3 (XAMPP/Docker local, fallback rule-based khi AI vượt rate limit, draw.io thay Figma, `200k` thực chi tối thiểu – `680k` tối đa kèm dự phòng kỹ thuật).

---

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git

- [ ] **C13.** Trường `Estimate` (`250.0h`), `Assignees` và `Start Date`/`Target Date` (`02/11/2026 – 12/01/2027`) trên **GitHub Projects** (Task 02) được cập nhật khớp với kết quả PERT sau cân bằng đều `62.5h`/người.
  - **Minh chứng hiện tại:** Toàn bộ tài liệu markdown ở Task 02 (`01_cau_hinh_github_project.md`, `02_bang_anh_xa_wbs_issues.md`, `03_phan_cong_va_can_bang_tai.md`) đã được cập nhật đồng bộ **`250.0h`** và khung `02/11/2026 – 12/01/2027`. **Còn chờ** nhóm trưởng thao tác cập nhật trực tiếp các con số mới lên giao diện web GitHub Project `projects/7` và chụp lại ảnh `table_view.png` / `roadmap_view.png` (`AF-03`).

- [x] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có commit mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - **Minh chứng thực tế:** Lịch sử git đã ghi nhận commit `[task03]` từ cả 4 tác giả: `Nguyen Quang Huy`, `hoanganhthu06`, `Vu Thi Ánh`, `GiaHuy912`. Sau khi chỉnh sửa bộ số mới, nhóm thực hiện rà soát & commit cập nhật đồng bộ trên nhánh `nhom10-66httt1`.

- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác.
  - **Minh chứng thực tế:** Toàn bộ tệp nằm gọn trong `nhom10-66httt1/` trên nhánh riêng `nhom10-66httt1`.

---

## 3. Kết Quả Kiểm Chứng Toán Học & Độ Hợp Lý Quy Mô (Sanity Check)

### 3.1. Xác nhận kiểm chứng số học liên tệp (`01`, `02`, `03` và Task 02)
- **PERT toàn bảng:** $\sum O = 168$, $\sum M = 236$, $\sum P = 388$, $\sum E = 250.00\text{h}$, $\sum GH\text{ Est.} = 250.0\text{h}$, $\sum V_i = 101.50$, $\sigma_{\text{tổng}} = \sqrt{101.50} \approx 10.07\text{h}$.
- **Tổng phân bổ theo thành viên:**
  - *Trước ĐC:* `34.5 + 63.0 + 45.5 + 107.0 = 250.0h` (`16.015.000 VNĐ`).
  - *Sau ĐC:* `62.5 + 62.5 + 62.5 + 62.5 = 250.0h` (`15.625.000 VNĐ` — chia đều 100%).
- **Tổng phân bổ theo 10 tuần (`02/11/2026 – 12/01/2027`):** `16.0 + 26.5 + 23.0 + 26.0 + 11.0 + 22.0 + 35.0 + 35.0 + 18.5 + 37.0 = 250.0h`.
- **Tổng ngân sách sau cân bằng:** `680.000` (trực tiếp + dự phòng kỹ thuật) + `15.625.000` (nhân công quy đổi) + `2.343.750` (15% dự phòng) = **`18.648.750 VNĐ`**.

### 3.2. Kiểm chứng độ hợp lý quy mô (Chống *Under-estimate* so với chuẩn Loại B — App Web AI)

| Tiêu chí kiểm tra thực tế | Bản cũ (Bị đánh giá Loại B nhẹ) | Bản cập nhật hiện tại | Đánh giá đạt chuẩn |
| :--- | :---: | :---: | :--- |
| **Tổng giờ công `E` (18 gói)** | `137.0h` *(55% nhóm chuẩn)* | **`250.0h`** | **Đạt** — Khớp quy mô App Web AI + NCKH 4 người |
| **Trung bình giờ/gói** | `7.6h/gói` | **`13.89h/gói`** | **Đạt** — Phù hợp chiều sâu từng gói WBS |
| **Tỷ trọng GĐ4 Prototype** | `27.0%` (`37.0h`) | **`32.1%` (`80.33h`)** | **Đạt** — Đủ thời gian code AI, thuật toán lịch & React |
| **Giờ họp 4 thành viên (`1.2.1`)** | `8.0h` *(~1.5h/người/đợt)* | **`21.0h`** *(5–6h/người)* | **Đạt** — Tính đúng đơn vị *person-hours* |
| **Phân bổ giữa 4 thành viên** | Lệch cao hoặc ép vô lý | **`62.5h` / người (`25.0%`)** | **Đạt** — Cân bằng tuyệt đối, không quá tải |
| **Chi phí trực tiếp & đơn giá** | `50k` cào bằng / `200.000đ` | **`55k–70k/h` / `200k–680kđ`** | **Đạt** — Có dự phòng LLM API & Hosting demo |

### 3.3. Nhật ký theo dõi & Hành động còn lại trước khi push bản cuối

| Mã | Vị trí | Nội dung đã xử lý / Còn lại | Người xử lý |
| :---: | :--- | :--- | :--- |
| **`AF-01`** | `01_co_cau_va_nang_luc_nguon_luc.md` | **Đã đóng:** Điền đủ mốc `02/11/2026 – 12/01/2027` (`8 tuần` hiệu dụng), thêm cột AI/Prompt trong Skill Matrix, viết nhận xét ngắn & thêm dòng LLM API. | Nguyễn Quang Huy *(đã cập nhật)* |
| **`AF-02`** | `01` vs. `02` vs. `03` | **Đã đóng:** Đồng bộ 100% số giờ `250.0h` (`62.5h`/người), đơn giá phân hóa `55k–70k/h` và dự toán `18.648.750 VNĐ` (`680.000 VNĐ` trực tiếp & dự phòng kỹ thuật). | Hoàng Thị Anh Thư *(đã cập nhật)* |
| **`AF-03`** | Giao diện web GitHub Projects (`C13`) | **Đang mở:** Tài liệu Task 02 (`02-github-projects/01..03`) đã đồng bộ `250.0h`; nhóm trưởng cần cập nhật `Estimate`, `Assignees` và `Start/Target Date` trên giao diện web `projects/7` rồi chụp lại `table_view.png`, `roadmap_view.png`. | **Hoàng Thị Anh Thư (PM)** |
| **`AF-04`** | Thống nhất tên & Git (`C14`, `C15`) | **Đang theo dõi:** Thống nhất dùng tên **Vũ Thị Ánh** khớp `danhsachnhom.md` ở toàn bộ Task 02–03 *(khuyến nghị rà lại 2 tệp cũ ở Task 01 nếu cần)*; kiểm tra lại commit cuối cùng trên nhánh `nhom10-66httt1`. | **Hoàng Thị Anh Thư & Cả nhóm** |

---

## 4. Kết Luận Nghiệm Thu Tài Liệu `[task03]`

Bộ hồ sơ **Nhiệm vụ 03 (`03-uoc-luong-nguon-luc/`)** sau hiệu chỉnh đã khắc phục toàn diện các điểm yếu gây *Under-estimate* ở bản cũ, đồng bộ 100% số liệu (`E = 250.00h`, chia đều **`62.5h`/người**, `Available Hours = 289.0h`, khung thời gian **`02/11/2026 – 12/01/2027`**, dự toán **`18.648.750 VNĐ`**) với các tệp trong **`02-github-projects/`**.

| Tệp bàn giao trong `03-uoc-luong-nguon-luc/` | Thành viên phụ trách | Thông điệp commit khuyến nghị khi cập nhật |
| :--- | :--- | :--- |
| `01_co_cau_va_nang_luc_nguon_luc.md` | Nguyễn Quang Huy | `docs(nhom10-66httt1): [task03] cap nhat quy gio 289h (02/11-12/01), skill AI va du toan` |
| `02_bang_uoc_luong_pert_wbs.md` | Hoàng Thị Anh Thư | `docs(nhom10-66httt1): [task03] nang uoc luong PERT 250.0h sat quy mo App AI` |
| `03_danh_gia_va_can_bang_nguon_luc.md` | Vũ Thị Ánh | `docs(nhom10-66httt1): [task03] can bang deu 62.5h/nguoi theo lich 10 tuan 02/11-12/01` |
| `04_checklist_kiem_tra_uoc_luong.md` | **Hoàng Lã Gia Huy** | `docs(nhom10-66httt1): [task03] kiem chung cheo 250.0h va sanity check Loai A` |
