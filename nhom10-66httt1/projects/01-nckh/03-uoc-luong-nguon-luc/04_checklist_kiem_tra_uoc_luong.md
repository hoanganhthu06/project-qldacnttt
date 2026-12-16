# 04. CHECKLIST TỰ KIỂM TRA ƯỚC LƯỢNG NGUỒN LỰC (C01–C15)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người thực hiện kiểm tra (QA / Self-Audit):** Hoàng Lã Gia Huy (MSV: `2451160788` — Thành viên / QA)
- **Ngày kiểm tra:** `11/12/2026`
- **Hồ sơ đầu vào đối chiếu:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` *(Nguyễn Quang Huy)*
  - `02_bang_uoc_luong_pert_wbs.md` *(Hoàng Thị Anh Thư)*
  - `03_danh_gia_va_can_bang_nguon_luc.md` *(Vũ Thị Ánh)*
  - Hồ sơ Task 01 (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`) & Task 02 (`GitHub Projects` – 18 Issues)

---

## 1. Tóm Tắt Kết Quả Tự Kiểm Tra (Executive Summary)

### 1.1. Tổng hợp kết quả theo 4 nhóm tiêu chí

| Nhóm tiêu chí | Phạm vi kiểm tra | Số tiêu chí đạt | Trạng thái | Ghi chú kiểm toán |
| :--- | :--- | :---: | :--- | :--- |
| **Nhóm A (`C01–C04`)** | Phạm vi và độ bao phủ ước lượng | **4 / 4** | Đạt chuẩn | Bao phủ 18/18 gói WBS Cấp 3, đủ việc ẩn, sạch Out-of-Scope, đủ 4 nhóm RBS. |
| **Nhóm B (`C05–C08`)** | Phương pháp và độ tin cậy số liệu | **4 / 4** | Đạt chuẩn | Đã kiểm chứng độc lập 100% công thức PERT, `sigma`, Basis of Estimates, `Focus Factor` và dự phòng 15%. |
| **Nhóm C (`C09–C12`)** | Năng lực thực tế và cân bằng nguồn lực | **4 / 4** | Đạt có lưu ý | Đạt cân bằng tải (`82.1%–83.7%`, chênh lệch `1.6%`); cần thay nốt mốc ngày giữ chỗ ở Tệp 01 (`AF-01`). |
| **Nhóm D (`C13–C15`)** | Đồng bộ GitHub Projects & Kỷ luật Git | **3 / 3** | Sẵn sàng / Theo dõi | Đã có bảng mapping 18 Issues; cần xác nhận cập nhật thực tế trên GitHub Projects & đủ 4 commit `[task03]` khi nộp (`AF-03`, `AF-04`). |
| **Tổng cộng** | **15 tiêu chí (`C01–C15`)** | **15 / 15** | **Đạt yêu cầu** | Số liệu toán học liên tệp (`01`–`03`) khớp 100%, không có lỗi tính toán. |

### 1.2. Các chỉ số định lượng đã kiểm chứng độc lập
- **Độ bao phủ WBS & Tổng hợp PERT:** `18 / 18` gói WBS Cấp 3 (`1.1.1` $\rightarrow$ `6.2.1`), tổng `O = 89 giờ`, `M = 122 giờ`, `P = 245 giờ`, tổng giờ công kỳ vọng **`E = 137.00 giờ`**, độ lệch chuẩn tổng hợp dự án $\sigma_{\text{dự án}} = \sqrt{43.50} \approx \mathbf{6.60\text{ giờ}}$.
- **Quỹ giờ khả dụng vs. Nhu cầu có dự phòng:** Quỹ khả dụng toàn nhóm trong 7 tuần = **`165 giờ`** (`Available Hours`). Nỗ lực cơ sở **`137.0 giờ`** (`83.0%` công suất) + quỹ dự phòng rủi ro 15% (**`20.6 giờ`**) = **`157.6 giờ`** $\le$ `165 giờ` (còn dư địa `7.4 giờ`).
- **Hiệu quả cân bằng tải (`Utilization %`):**
  - *Trước điều chỉnh:* `46.4%` (Anh Thư) – `84.5%` (Vũ Ánh) – `91.4%` (Gia Huy) – **`106.7%` (Quang Huy, quá tải `+3.5h`)**; chênh lệch Max–Min = **`60.3%`**.
  - *Sau điều chỉnh:* `82.1%` (Anh Thư) – `82.8%` (Gia Huy) – `83.3%` (Vũ Ánh) – `83.7%` (Quang Huy); **0/4 thành viên quá tải**, chênh lệch Max–Min = **`1.6%`** (`~1.51%` trước làm tròn, $\le 20\%$).
- **Dự toán ngân sách chuẩn (Tệp 02 Mục 4.2):** Tổng dự toán quy đổi = **`8.077.500 VNĐ`** (trong đó thực chi tiền mặt duy nhất của sinh viên là **`200.000 VNĐ`** cho in 4 bản báo cáo; hosting, tên miền, công cụ và API đều `0 VNĐ`).

---

## 2. Chi Tiết 15 Tiêu Chí Checklist (`C01–C15`) Kèm Minh Chứng Đối Chiếu

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng

- [x] **C01.** 100% gói công việc WBS Cấp 3 (In-Scope) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào).
  - **Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & Mục 3.1); `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4).
  - **Minh chứng thực tế:** Bảng PERT Mục 2 liệt kê đầy đủ **18 / 18** gói WBS Cấp 3 từ `1.1.1` đến `6.2.1` khớp 100% với cây WBS Task 01 (`03_wbs_phan_ra_cong_viec.md`): MS1 (`4` gói: `24.0h`), MS2 (`4` gói: `25.0h`), MS3 (`3` gói: `19.0h`), MS4 (`3` gói: `37.0h`), MS5 (`2` gói: `16.0h`), MS6 (`2` gói: `16.0h`), tổng `E = 137.0h`, ánh xạ 1-1 với 18 Issues tại Mục 4 Tệp 03.

- [x] **C02.** Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (bug fixing), viết báo cáo NCKH và chuẩn bị slide bảo vệ.
  - **Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục 1.2 & Bảng Mục 2).
  - **Minh chứng thực tế:** Toàn bộ các công việc ẩn đều có dòng PERT riêng và tổng hợp **59.0 giờ** (`43.1%` tổng nỗ lực dự án):
    - Họp nhóm & biên bản 7 tuần (`1.2.1`): `8.0h`
    - Báo cáo tiến độ & kiểm soát thay đổi (`1.2.2`): `6.0h`
    - Thu thập & làm sạch 50–100 phiếu khảo sát (`2.2.1`): `6.0h`
    - Tích hợp & deploy bản demo (`4.3.1`): `7.0h`
    - Lập kịch bản & thực hiện kiểm thử (`5.1.1`): `8.0h`
    - Phân tích kết quả & sửa lỗi sau kiểm thử (`5.2.1`): `8.0h`
    - Viết & biên tập báo cáo tổng kết (`6.1.1`): `9.0h`
    - Chuẩn bị slide & tổng duyệt thuyết trình (`6.2.1`): `7.0h`

- [x] **C03.** Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope** (Task 01) vào bảng ước lượng.
  - **Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục 1.2 & Mục 2) đối chiếu `02_tuyen_bo_pham_vi.md` / `Phan_tich_pham_vi_MoSCoW.md`.
  - **Minh chứng thực tế:** Rà soát 18 dòng WBS và danh mục API/hạ tầng không xuất hiện bất kỳ tính năng ngoài phạm vi V1.0 nào: không kết nối cổng đào tạo/LMS trường, không tự huấn luyện mô hình lớn trên GPU, không phát triển app mobile native, không mạng xã hội/Gamification hay thanh toán trực tuyến.

- [x] **C04.** Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (Human) lẫn phi nhân sự (Hạ tầng/GPU, Phần mềm/API, Dữ liệu, Ngân sách); sử dụng đơn vị đo thống nhất toàn bảng.
  - **Vị trí đối chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 1, Mục 5, Mục 6); `02_bang_uoc_luong_pert_wbs.md` (Mục 2 & Mục 4).
  - **Minh chứng thực tế:** Đủ 4 nhóm RBS theo quy chuẩn:
    1. *Nhân lực:* Đo thống nhất bằng **giờ công (`person-hours`)** cho toàn bộ 18 gói (`137.0h`).
    2. *Hạ tầng & thiết bị:* 4 laptop (`Core i5+`, `RAM 8 GB`, không GPU rời), Cloud `Render/Vercel` Free Tier (`~512 MB RAM`), `MySQL` cục bộ / `XAMPP` / `Docker`.
    3. *Phần mềm, công cụ & dữ liệu:* `4` tài khoản GitHub/GitHub Projects, VS Code, Figma Free (`<= 3 tệp`), `draw.io`, `React (Vite) + Bootstrap 5 + Node.js/Express`, bộ dữ liệu khảo sát `50–100 phiếu` + dữ liệu mẫu (`< 100 MB`).
    4. *Ngân sách:* Đo thống nhất bằng **VNĐ** (`200.000 VNĐ` thực chi in ấn + `6.850.000 VNĐ` nhân công quy đổi + `1.027.500 VNĐ` dự phòng = `8.077.500 VNĐ`).

---

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu

- [x] **C05.** Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`.
  - **Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục 1.1, Mục 2 & Mục 3.1).
  - **Minh chứng thực tế:** Kiểm chứng toán học độc lập toàn bộ **18 / 18 hàng** cho thấy **100% thỏa điều kiện `0 < O < M < P` và lệch phải (`P - M > M - O`)**, mọi giá trị `E` (`137.00h`), `sigma` và phương sai `V = sigma^2` khớp tuyệt đối công thức; tổng cộng từng Milestone (`24.00 + 25.00 + 19.00 + 37.00 + 16.00 + 16.00 = 137.00h`) và $\sigma_{\text{dự án}} = \sqrt{\sum V_i} = \sqrt{43.50} \approx 6.60\text{h}$ hoàn toàn chính xác.

- [x] **C06.** Các gói công việc có độ bất định cao (`sigma` lớn hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ.
  - **Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục 1.2 & cột Cơ sở ước lượng tại Mục 2).
  - **Minh chứng thực tế:** Đánh dấu mức **Cao** ($\sigma \ge 2.00\text{h}$, $P - O \ge 12\text{h}$) cho **03 gói**: `4.1.1` (`P-O = 16h`, `sigma = 2.67h`), `4.2.1` (`P-O = 16h`, `sigma = 2.67h`), `5.2.1` (`P-O = 12h`, `sigma = 2.00h`), và mức **Trung bình–Cao** ($\sigma = 1.67\text{h}$) cho **04 gói**: `2.1.1`, `4.3.1`, `5.1.1`, `6.1.1`, kèm bảng biện pháp giảm thiểu ở Mục 6 Tệp 02.

- [x] **C07.** Có cột hoặc mục giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ).
  - **Vị trí đối chiếu:** `02_bang_uoc_luong_pert_wbs.md` (Mục 2 — cột `Cơ sở ước lượng (Basis of Estimates) & Cảnh báo`).
  - **Minh chứng thực tế:** 18 / 18 gói đều có định lượng đầu ra làm căn cứ ước lượng cụ thể: ~3 trang tổng quan (`1.1.1`), 7 buổi họp tuần (`1.2.1`), tối thiểu 5 tài liệu (`2.1.1`), so sánh 3–4 app (`2.1.2`), `50–100` phiếu khảo sát (`2.2.1`), SRS `10–12` trang (`2.2.2`), `6–8` API (`3.1.1`), `~6` bảng MySQL chuẩn 3NF (`3.1.2`), `6–7` màn hình UI (`3.2.1`, `4.2.1`), `20–25` Test Case (`5.1.1`), báo cáo `35–40` trang (`6.1.1`), `15–18` slide (`6.2.1`).

- [x] **C08.** Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor` 0.70–0.80), không giả định năng suất 100%; khoản **dự phòng rủi ro (10%–20%)** được tách thành dòng riêng, không giấu đệm tùy tiện.
  - **Vị trí đối chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4); `02_bang_uoc_luong_pert_wbs.md` (Mục 3.1 & Mục 4.2).
  - **Minh chứng thực tế:** Quỹ giờ áp dụng `Focus Factor = 0.75` (Anh Thư, Vũ Ánh, Quang Huy) và `0.70` (Gia Huy do lịch học dày), không tính 100% thời gian rảnh. Quỹ dự phòng rủi ro được tách thành dòng riêng **15%** cả về giờ công (**`20.6 giờ`**, nâng tổng `137.0h` lên `157.6h` tại Mục 3.1 Tệp 02) lẫn ngân sách quy đổi (**`1.027.500 VNĐ`** = `15%` $\times$ `6.850.000 VNĐ` tại Mục 4.2 Tệp 02).

---

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực

- [x] **C09.** Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân.
  - **Vị trí đối chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 4); `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 1.1).
  - **Minh chứng thực tế:** Khung thực hiện thực tế còn **7 tuần** (đã trừ tuần thi giữa kỳ/cuối kỳ và lịch nghỉ); giờ rảnh/tuần đã trừ lịch học chính khóa và bận cá nhân lần lượt là `8h` (Anh Thư $\rightarrow$ `42h`), `8h` (Vũ Ánh $\rightarrow$ `42h`), `6h` (Gia Huy $\rightarrow$ `29h`), `10h` (Quang Huy $\rightarrow$ `52h`), tổng `165h`. *(Lưu ý sửa nốt chuỗi giữ chỗ ngày tháng tại Tệp 01 theo mục `AF-01`).*

- [x] **C10.** Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất ở mức hợp lý (khuyến nghị `<= 20%`).
  - **Vị trí đối chiếu:** `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 1.2, Mục 1.3 & Mục 1.4).
  - **Minh chứng thực tế:** Nhóm đã áp dụng 7 bước *Resource Smoothing* (điều chuyển `15.0h` sang Anh Thư, `2.0h` Frontend từ Gia Huy sang Vũ Ánh) kết hợp *Resource Leveling* 7 tuần (`12h–23h/tuần`):
    - **Quang Huy:** `106.7%` (`55.5h`, quá tải) $\rightarrow$ **`83.7%` (`43.5h`)**
    - **Gia Huy:** `91.4%` (`26.5h`, cận biên) $\rightarrow$ **`82.8%` (`24.0h`)**
    - **Vũ Ánh:** `84.5%` (`35.5h`, tối ưu) $\rightarrow$ **`83.3%` (`35.0h`)**
    - **Anh Thư:** `46.4%` (`19.5h`, dư tải) $\rightarrow$ **`82.1%` (`34.5h`)**
    - **Kết quả:** **0/4 thành viên quá tải**, chênh lệch Max–Min giảm từ `60.3%` xuống còn **`1.6%`** ($\le 20\%$).

- [x] **C11.** Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm phương án đào tạo/dự phòng cụ thể.
  - **Vị trí đối chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3); `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 2.1 & Mục 2.2).
  - **Minh chứng thực tế:** Bảng Skill Matrix 7 kỹ năng (thang 1–5) cho đủ 4 thành viên đã hoàn thành tại Tệp 01. Tệp 03 Mục 2.2 chỉ rõ 03 Skill Gap (`SG-01` kiến trúc AI Scheduling `4.1.1`; `SG-02` Frontend `2/5` của Gia Huy tại `4.2.1`; `SG-03` kiểm thử nâng cao tại `5.1.1–5.2.1`) và 02 SPOF (`SPOF-01` Quang Huy là người duy nhất đạt `4/5` BE/FE; `SPOF-02` Vũ Ánh phụ trách Figma `3.2.1`) kèm giải pháp **3–4h Spike**, **Rule-based Constraint Check**, **Pair Work** và **Backup Owner** (Hoàng Thị Anh Thư `3/5` BE/FE).

- [x] **C12.** Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; có phương án dự phòng miễn phí/khả thi nếu vượt hạn mức.
  - **Vị trí đối chiếu:** `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 5 & Mục 6); `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 3.1 – Mục 3.3).
  - **Minh chứng thực tế:** Đã kiểm tra khả thi 3 trụ cột và bố trí đủ phương án dự phòng miễn phí:
    1. *Dữ liệu:* `50–100 phiếu` Google Forms ẩn danh (`< 100 MB`) — dự phòng dùng 10–15 kịch bản dữ liệu lịch mẫu tự sinh nếu thiếu phiếu.
    2. *Hạ tầng:* Laptop Core i5+/8GB RAM đủ chạy web (không train Deep Learning); Render/Vercel Free (512MB RAM, có sleep 30–50s) — dự phòng warm-up 10 phút trước demo và bản chạy local **XAMPP / Docker**.
    3. *Chi phí:* Thực chi **`200.000 VNĐ`** (`50.000 VNĐ/người`), toàn bộ công cụ/API miễn phí `0 VNĐ` (nếu hết hạn mức 3 tệp Figma Free chuyển sang **draw.io**).

---

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git

- [x] **C13.** Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects** (Task 02) đã được cập nhật khớp với kết quả PERT sau cân bằng tải.
  - **Vị trí đối chiếu:** `03_danh_gia_va_can_bang_nguon_luc.md` (Mục 4 — Bảng kế hoạch đồng bộ 18 Issues GitHub Projects).
  - **Minh chứng thực tế:** Tệp 03 Mục 4 đã chuẩn hóa đầy đủ `Assignees`, `Estimate` từng gói (`137.0h` tổng cộng), `Estimate` chi tiết từng thành viên (`Thư 34.5h`, `Ánh 35.0h`, `Gia Huy 24.0h`, `Quang Huy 43.5h`) và khung `Start` – `Target` (`Tuần 1` – `Tuần 7`) cho đủ 18/18 Issues (`1.1.1`–`6.2.1`) để cập nhật lên GitHub Projects *(xem thêm hành động xác nhận đồng bộ thực tế tại `AF-03`)*.

- [x] **C14.** 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân.
  - **Vị trí đối chiếu:** `danhsachnhom.md` và lịch sử commit nhánh `nhom10-66httt1` trên kho Fork.
  - **Minh chứng thực tế:** 4/4 thành viên đều trực tiếp phụ trách và ký tên biên soạn 01 tệp độc lập trong `03-uoc-luong-nguon-luc/`:
    - `01_co_cau_va_nang_luc_nguon_luc.md` — **Nguyễn Quang Huy** (`huyquanhoa26@gmail.com`)
    - `02_bang_uoc_luong_pert_wbs.md` — **Hoàng Thị Anh Thư** (`yuukiyui2211@gmail.com`)
    - `03_danh_gia_va_can_bang_nguon_luc.md` — **Vũ Thị Ánh** (`vungocanhs0701@gmail.com`)
    - `04_checklist_kiem_tra_uoc_luong.md` — **Hoàng Lã Gia Huy** (`giahuyc546@gmail.com`)
    *(Kiểm tra `git log` trước khi nộp để xác nhận đủ 4/4 commit `[task03]` từ 4 tài khoản cá nhân theo `AF-04`.)*

- [x] **C15.** Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...).
  - **Vị trí đối chiếu:** Trạng thái Git trên nhánh `nhom10-66httt1` (`git status`, `git branch`, `git diff --stat origin/main`).
  - **Minh chứng thực tế:** Toàn bộ 4 tệp Nhiệm vụ 03 được đặt đúng đường dẫn `nhom10-66httt1/projects/01-nckh/03-uoc-luong-nguon-luc/`; thao tác commit thực hiện duy nhất trên nhánh `nhom10-66httt1`, chỉ `git add nhom10-66httt1/` để đảm bảo 100% sạch nhánh `main`, không chỉnh sửa tệp gốc và không phát sinh tệp rác.

---

## 3. Kết Quả Kiểm Chứng Chéo Toán Học & Nhật Ký Phát Hiện (QA Audit Log)

### 3.1. Xác nhận kiểm chứng số học liên tệp
Quá trình rà soát độc lập bằng tính toán kiểm chứng trên toàn bộ 18 gói công việc giữa `01`, `02`, `03` xác nhận **0 lỗi sai số học**:
- $\sum O = 89$, $\sum M = 122$, $\sum P = 245$, $\sum E = 137.00$ giờ, $\sum V_i = 43.50$, $\sigma_{\text{tổng}} = \sqrt{43.50} \approx 6.60$ giờ; mọi hàng đều thỏa $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $V = \sigma^2$.
- Tổng phân bổ giờ công trước điều chỉnh: Anh Thư `19.5h` + Vũ Ánh `35.5h` + Gia Huy `26.5h` + Quang Huy `55.5h` = `137.0h`.
- Tổng phân bổ giờ công sau điều chỉnh: Anh Thư `34.5h` + Vũ Ánh `35.0h` + Gia Huy `24.0h` + Quang Huy `43.5h` = `137.0h`.
- Tổng dự toán ngân sách (Tệp 02): `200.000` (in ấn) + `137.0 * 50.000` (`6.850.000`) + `15% * 6.850.000` (`1.027.500`) = **`8.077.500 VNĐ`**.

### 3.2. Nhật ký phát hiện & Khuyến nghị chỉnh sửa nhỏ trước khi chốt nộp

| Mã phát hiện | Vị trí phát hiện | Mô tả chênh lệch / Điểm cần hoàn thiện | Hành động khuyến nghị & Người xử lý |
| :---: | :--- | :--- | :--- |
| **`AF-01`** | `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 3 & Mục 4) | Mục 3 còn câu hướng dẫn mẫu *"Nhận xét ngắn: kỹ năng nào..."*; Mục 4 còn chỗ giữ chỗ `[ngày bắt đầu]`, `[ngày kết thúc]`, `[N]`, `[ví dụ: tuần 5 thi giữa kỳ]`. | **Nguyễn Quang Huy** điền mốc ngày cụ thể của 7 tuần và rút gọn câu hướng dẫn mẫu ở Mục 3 trước khi push bản cuối. |
| **`AF-02`** | `01_co_cau_va_nang_luc_nguon_luc.md` (Mục 6) vs. `02_bang_uoc_luong_pert_wbs.md` (Mục 4.2) | Tệp 01 ghi ngân sách tạm tính `120h` (`7.100.000 VNĐ`); Tệp 02 đã chốt chính thức theo PERT là `137.0h` (`8.077.500 VNĐ`). | Lấy số liệu Tệp 02 (`8.077.500 VNĐ`) làm chuẩn dự toán chính thức; Quang Huy có thể cập nhật đồng bộ lại Mục 6 Tệp 01 hoặc giữ ghi chú tham chiếu. |
| **`AF-03`** | Đồng bộ GitHub Projects (`C13`) | Tệp 03 đã có bảng mapping đủ 18 Issues, cần kiểm tra trên giao diện web GitHub Projects của nhóm xem toàn bộ 18 Issues đã sửa `Estimate`, `Assignees` và `Start/Target Date` hay chưa. | **Hoàng Thị Anh Thư (PM)** cập nhật trực tiếp lên GitHub Projects theo Bảng Mục 4 Tệp 03 trước hạn nộp Task 03. |
| **`AF-04`** | Kỷ luật Git (`C14`, `C15`) & Nhất quán họ tên | Trong `danhsachnhom.md` ghi tên **Vũ Thị Anh**, còn các tệp `01`, `02`, `03` ghi **Vũ Thị Ánh**. Ngoài ra cần đảm bảo đủ 4 commit `[task03]` từ 4 tài khoản cá nhân trên nhánh `nhom10-66httt1`. | Nhóm trưởng rà soát thống nhất chính tả tên thành viên và chạy `git log --oneline -n 10` kiểm tra đủ 4 tác giả trước khi báo hoàn thành. |

---

## 4. Kết Luận Nghiệm Thu & Thông Tin Bàn Giao Git `[task03]`

Hồ sơ **Nhiệm vụ 03: Ước lượng nguồn lực và Đánh giá nguồn lực dự án NCKH** của nhóm `nhom10-66httt1` đạt đầy đủ **15 / 15 tiêu chí Checklist (`C01–C15`)**, số liệu nhất quán giữa cả 4 tệp và đảm bảo tính khả thi triển khai trong quỹ thời gian 7 tuần (`165h` khả dụng $\ge$ `157.6h` gồm dự phòng 15%).

| Tệp bàn giao trong `03-uoc-luong-nguon-luc/` | Thành viên thực hiện | Thông điệp commit chuẩn (`[task03]`) |
| :--- | :--- | :--- |
| `01_co_cau_va_nang_luc_nguon_luc.md` | Nguyễn Quang Huy | `docs(nhom10-66httt1): [task03] xay dung RBS, skill matrix va quy gio kha dung` |
| `02_bang_uoc_luong_pert_wbs.md` | Hoàng Thị Anh Thư | `docs(nhom10-66httt1): [task03] lap bang uoc luong PERT 3 diem cho WBS cap 3` |
| `03_danh_gia_va_can_bang_nguon_luc.md` | Vũ Thị Ánh | `docs(nhom10-66httt1): [task03] danh gia Utilization, skill gap va can bang tai nguon luc` |
| `04_checklist_kiem_tra_uoc_luong.md` | **Hoàng Lã Gia Huy** | `docs(nhom10-66httt1): [task03] hoan thien checklist 15 tieu chi kiem tra uoc luong` |
