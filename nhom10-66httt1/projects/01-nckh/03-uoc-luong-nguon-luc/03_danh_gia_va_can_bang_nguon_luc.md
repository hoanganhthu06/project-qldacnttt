# 03. ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN (RESOURCE ASSESSMENT & LEVELING)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người biên soạn:** Vũ Thị Ánh (MSV: `2451160748` — Thành viên / BA)
- **Khung thời gian dự án:** `02/11/2026 – 12/01/2027` (`10 tuần 2 ngày` lịch trình; **`8 tuần` làm việc hiệu dụng**)
- **Tài liệu đầu vào đối chiếu đồng bộ:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` (`8 tuần` hiệu dụng; tổng `Available Hours = 290 giờ`; `Skill Matrix` 8 kỹ năng; hạ tầng `React + Node.js/Express + MySQL + Gemini/OpenAI API + Render/Vercel`)
  - `02_bang_uoc_luong_pert_wbs.md` (Ước lượng PERT 18 gói WBS; tổng `E = 249.5 giờ`, dự phòng 15% = `37.43h` / `37.5h`, tổng có dự phòng = `286.93h`)
  - `02-github-projects/02_bang_anh_xa_wbs_issues.md` & `03_phan_cong_va_can_bang_tai.md` (Đồng bộ 100% ở mức `249.5 giờ` và khung `02/11/2026 – 12/01/2027`)

---

## 1. Đánh Giá Cân Bằng Tải Và Mức Độ Sử Dụng Nhân Lực (Capacity vs. Demand)

### 1.1. Quỹ giờ khả dụng thực tế (Capacity) theo Tệp 01 (`02/11/2026 – 12/01/2027`)

Áp dụng đúng công thức từ Mục 4 của tệp `01_co_cau_va_nang_luc_nguon_luc.md` (trên tổng khung `10 tuần 2 ngày`, đã trừ 2 tuần thi giữa kỳ & nghỉ Tết Dương lịch/thi cuối kỳ còn **`8 tuần` làm việc hiệu dụng**; `Focus Factor = 0.75` cho nhóm và `0.70` cho thành viên có lịch học dày):

$$\text{Available Hours} = (\text{Số tuần hiệu dụng}) \times (\text{Giờ rảnh/tuần}) \times \text{Focus Factor}$$

| STT | Thành viên | Vai trò dự án | Số tuần hiệu dụng | Giờ rảnh / tuần | `Focus Factor` | `Available Hours` |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | **Hoàng Thị Anh Thư** | PM | 8 | 12 | 0.75 | **72 giờ** |
| 2 | **Vũ Thị Ánh** | BA | 8 | 12 | 0.75 | **72 giờ** |
| 3 | **Hoàng Lã Gia Huy** | Risk & QA | 8 | 10 | 0.70 | **56 giờ** |
| 4 | **Nguyễn Quang Huy** | Planner / Dev | 8 | 15 | 0.75 | **90 giờ** |
| | **Tổng toàn nhóm** | **4 thành viên** | **8 tuần** | **49** | — | **290 giờ** |

---

### 1.2. Đối chiếu nhu cầu PERT sơ bộ (`E = 249.5 giờ` từ Tệp 02) trước cân bằng tải

Tổng hợp từ phân bổ vai trò ban đầu theo RACI trước khi điều chỉnh cân bằng tải:

$$\text{Utilization (\%)} = \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$

| STT | Thành viên | Vai trò | `Available Hours` *(Tệp 01)* | Tổng `E` trước ĐC | `Utilization (%)` trước ĐC | Trạng thái | Phân tích nguyên nhân |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | **Hoàng Thị Anh Thư** | PM | 72 giờ | 34.5 giờ | **47.9%** | **Dư tải (`< 60%`)** | Chỉ đảm nhận điều phối quản lý (`1.1`, `1.2`) và viết báo cáo (`6.1`, `6.2`), chưa khai thác kỹ năng `3/5` Backend/Frontend và `4/5` Dữ liệu. |
| 2 | **Vũ Thị Ánh** | BA | 72 giờ | 63.0 giờ | **87.5%** | **Cận biên nhẹ (`86%–100%`)** | Dồn toàn bộ Giai đoạn 2 (`2.1`, `2.2`) và Wireframe (`3.2.1`), bao gồm cả khâu thu thập/lọc 50–100 phiếu khảo sát (`9.5h`). |
| 3 | **Hoàng Lã Gia Huy** | Risk & QA | 56 giờ | 45.0 giờ | **80.4%** | **Tối ưu nhưng lệch kỹ năng** | Tổng tải hợp lý nhưng phải gánh `6.5h` code Frontend (`4.2.1`) dù kỹ năng Frontend chỉ đạt `2/5`. |
| 4 | **Nguyễn Quang Huy** | Dev | 90 giờ | 107.0 giờ | **118.9%** | **Quá tải nặng (`> 100%`)** | **Vượt quỹ +17.0 giờ** do ôm trọn `1.1.2` (`4.5h`), đọc tài liệu AI (`4.0h`), toàn bộ Thiết kế `3.1` (`19.0h`), toàn bộ Backend/AI `4.1.1` (`36.5h`), phần lớn FE `4.2.1` (`22.0h`), deploy & bugfix. |
| | **Tổng / Chênh lệch** | **4 người** | **290 giờ** | **249.5 giờ** | **TB: 86.0%**<br>**Max–Min: 71.0%** | **Chưa đạt chuẩn C10** | Có 1 thành viên quá tải nặng (`118.9%`), 1 dư tải (`47.9%`) và chênh lệch `71.0% > 20%`. |

---

### 1.3. Giải pháp cân bằng nguồn lực (Resource Leveling & Smoothing)

Quỹ giờ toàn nhóm (`290.0 giờ`) đáp ứng đủ cho cả tổng nỗ lực cơ sở (`249.5 giờ`) và quỹ dự phòng 15% (`286.93 giờ`). Nhóm giữ nguyên 100% phạm vi V1.0 và thực hiện **Resource Smoothing** (điều chuyển phần việc đúng `Skill Matrix` sang thành viên dư tải) kết hợp **Resource Leveling** (giãn tiến độ trên toàn khung `02/11/2026 – 12/01/2027`, đặc biệt hạ tải ở Tuần 5 thi giữa kỳ và Tuần 9 nghỉ Tết Dương lịch):

#### A. Điều chuyển khối lượng công việc theo Skill Matrix & RACI (Resource Smoothing)

| STT | Gói WBS | Điều chuyển từ | Chuyển sang | Số giờ (`E`) | Căn cứ từ Skill Matrix 8 kỹ năng (Tệp 01) & RACI |
| :-: | :---: | :--- | :--- | :---: | :--- |
| 1 | `1.1.2` | Quang Huy (`2.5h`) | **Anh Thư** | **2.5 giờ** | Anh Thư giữ vai trò `A` ở `1.1.2` và đạt `4/5` Quản lý dự án; trực tiếp thiết lập bảng GitHub Projects cùng Quang Huy (`2.0h`). |
| 2 | `2.1.1` | Quang Huy (`4.0h`) | **Anh Thư** | **4.0 giờ** | Anh Thư có điểm Thu thập & xử lý dữ liệu `4/5`, Viết báo cáo `4/5`; đảm nhận đọc & tóm tắt nhóm tài liệu cùng Vũ Ánh (`7.5h`), Quang Huy chuyển sang vai trò `C` (tham vấn kỹ thuật AI). |
| 3 | `2.2.1` | Vũ Ánh (`5.0h`) | **Anh Thư (`2.5h`) + Gia Huy (`2.5h`)** | **5.0 giờ** | Cả Anh Thư và Gia Huy đều đạt `4/5` Thu thập & xử lý dữ liệu; cùng chia sẻ khâu phát & làm sạch 50–100 phiếu Google Forms. |
| 4 | `4.1.1` | Quang Huy (`7.0h`) | **Anh Thư** | **7.0 giờ** | Anh Thư đạt `3/5` Backend (`Node/Express`); đảm nhận phần API Auth/CRUD cơ bản & tài liệu endpoint để Quang Huy (`4/5` BE, `3/5` AI) tập trung `29.5h` cho thuật toán chống trùng lịch & tích hợp LLM API. |
| 5 | `4.2.1` | Quang Huy (`10.0h`) + Gia Huy (`3.5h`) | **Anh Thư (`10.0h`) + Vũ Ánh (`3.5h`)** | **13.5 giờ** | Gia Huy (`2/5` FE) giảm từ `6.5h` xuống `3.0h` (chỉ kiểm tra validation UI); Anh Thư & Vũ Ánh (`3/5` FE, nắm rõ Wireframe `3.2.1`) dựng các trang & component **React + Bootstrap 5**; Quang Huy (`12.0h`) lo state lịch tuần & nối API. |
| 6 | `4.3.1` | Quang Huy (`1.0h`) | **Gia Huy** | **1.0 giờ** | Gia Huy (`QA`) chủ trì quy trình deploy Render/Vercel & kịch bản XAMPP/Docker (`6.5h`), Quang Huy giữ `4.5h` xử lý cấu hình BE/DB. |
| 7 | `5.2.1` | Quang Huy (`1.5h`) + Gia Huy (`0.5h`) | **Anh Thư** | **2.0 giờ** | Anh Thư (`4/5` Xử lý dữ liệu) phụ trách tổng hợp đánh giá thử nghiệm 15–20 sinh viên; **Quang Huy vẫn giữ `6.5h` thực chất cho *bug fixing* kỹ thuật**, Gia Huy giữ `6.5h` kiểm thử lại. |

#### B. Giãn tiến độ theo 10 tuần lịch trình (`02/11/2026 – 12/01/2027`) — Resource Leveling

| Tuần lịch trình | Khung ngày thực tế | Milestone trọng tâm | Tổng `E` tuần | Biện pháp phân bổ & giãn tải chống dồn việc |
| :---: | :---: | :--- | :---: | :--- |
| **Tuần 1** | `02/11 – 08/11/2026` | `MS1`: Khởi động & Lập kế hoạch (`1.1.1`, `1.1.2`, `1.2.1`, `1.2.2`) | **16.0 giờ** | Chốt đề tài, phạm vi V1.0 (`1.1.1`), lập WBS/RACI/GitHub Projects (`1.1.2`) và mở nhịp họp tuần (`1.2.1`). |
| **Tuần 2** | `09/11 – 15/11/2026` | `MS2`: Tổng quan, Khảo sát app & Phát Google Forms (`2.1.1`, `2.1.2`, `2.2.1`, `1.2`) | **26.5 giờ** | Vũ Ánh + Anh Thư tổng hợp 5–7 tài liệu AI (`2.1.1`), so sánh 4 app (`2.1.2`); chạy song song thu thập 50–100 phiếu (`2.2.1`). |
| **Tuần 3** | `16/11 – 22/11/2026` | `MS2 → MS3`: Chốt SRS & Bắt đầu Kiến trúc/AI Spike (`2.2.1`, `2.2.2`, `3.1.1`, `1.2`) | **26.0 giờ** | Làm sạch khảo sát (`2.2.1`), chốt SRS 12–15 trang (`2.2.2`); Quang Huy bắt đầu thiết kế kiến trúc & chuẩn bị Spike AI API (`3.1.1`). |
| **Tuần 4** | `23/11 – 29/11/2026` | `MS3`: Thiết kế Kiến trúc, Spike AI, ERD & Wireframe (`3.1.1`, `3.1.2`, `3.2.1`, `1.2`) | **23.0 giờ** | Hoàn tất Spike JSON AI (`3.1.1`), khởi tạo ERD MySQL (`3.1.2`) và Wireframe Figma (`3.2.1`). |
| **Tuần 5** *(Thi giữa kỳ)* | `30/11 – 06/12/2026` | `MS3`: **Giảm tải thi giữa kỳ** (`3.1.2`, `3.2.1`, họp ngắn `1.2.1`) | **11.0 giờ** | **Đã trừ vào quỹ hiệu dụng:** chỉ giữ nhịp rà soát nhẹ ERD và chỉnh sửa Wireframe giữa các môn thi giữa kỳ. |
| **Tuần 6** | `07/12 – 13/12/2026` | `MS3 → MS4`: Chốt Thiết kế & Khởi tạo Backend (`3.1.2`, `3.2.1`, `4.1.1`, `1.2`) | **22.0 giờ** | Nghiệm thu 100% GĐ3 (`13/12`), Quang Huy + Anh Thư dựng khung Node.js/Express + Auth/CRUD (`4.1.1`). |
| **Tuần 7** | `14/12 – 20/12/2026` | `MS4`: Cao điểm Backend/AI & Khởi động Frontend (`4.1.1`, `4.2.1`, `1.2`) | **35.0 giờ** | Song song: Quang Huy code thuật toán lịch & tích hợp Gemini/OpenAI API (`4.1.1`); Anh Thư + Vũ Ánh dựng giao diện Bootstrap (`4.2.1`). |
| **Tuần 8** | `21/12 – 27/12/2026` | `MS4`: Hoàn thiện Backend AI & Giao diện React nối API (`4.1.1`, `4.2.1`, `1.2`) | **35.0 giờ** | Hoàn tất 6–8 API, ghép state lịch tuần tương tác 6–7 màn hình (`4.2.1`) và test validation cùng Gia Huy. |
| **Tuần 9** *(Tết DL & ôn thi)* | `28/12/2026 – 03/01/2027` | `MS4 → MS5`: **Giảm tải nghỉ Tết DL `01/01`** & Tích hợp Deploy (`4.3.1`, `5.1.1`, `1.2`) | **18.0 giờ** | Ghép E2E, deploy Render/Vercel + cấu hình dự phòng XAMPP/Docker (`4.3.1`); Gia Huy khởi tạo bộ 25–30 Test Case (`5.1.1`). |
| **Tuần 10–11** | `04/01 – 12/01/2027` | `MS5 → MS6`: Kiểm thử, Bugfix, Báo cáo & Bảo vệ (`5.1.1`, `5.2.1`, `6.1.1`, `6.2.1`, `1.2`) | **37.0 giờ** | `04–09/01`: chạy test (`5.1.1`), bugfix + thử nghiệm 15–20 SV (`5.2.1`) & viết cuốn chiếu báo cáo (`6.1.1`); `10–12/01`: in 4 bản, slide & tổng duyệt (`6.2.1`). |
| **Tổng cộng** | **`02/11/2026 – 12/01/2027`** | **6 Milestones / 18 Gói WBS** | **249.5 giờ** | Đỉnh tải tuần (`35.0h`) vẫn dưới ngưỡng thô tuần (`49.0h`), giữ đúng nhịp nghỉ Tuần 5 & Tuần 9. |

---

### 1.4. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

| Thành viên | `Available Hours` | Trước ĐC (`E`) | `Util %` Trước | Trạng thái Trước | Sau ĐC (`E`) | `Util %` Sau | Trạng thái Sau |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: | :--- |
| **Hoàng Thị Anh Thư (PM)** | 72 giờ | 34.5 giờ | 47.9% | Dư tải (`< 60%`) | **62.5 giờ** | **86.8%** | **Hợp lý (`<= 90%`)** |
| **Vũ Thị Ánh (BA)** | 72 giờ | 63.0 giờ | 87.5% | Cận biên nhẹ | **61.5 giờ** | **85.4%** | **Tối ưu (`~85%`)** |
| **Hoàng Lã Gia Huy (Risk & QA)** | 56 giờ | 45.0 giờ | 80.4% | Lệch kỹ năng (`6.5h` FE) | **44.5 giờ** | **79.5%** | **Tối ưu (`60%–85%`)** |
| **Nguyễn Quang Huy (Dev)** | 90 giờ | 107.0 giờ | **118.9%** | **Quá tải (`+17.0h`)** | **81.0 giờ** | **90.0%** | **An toàn (`<= 90%`)** |
| **Tổng / Cân bằng tải** | **290 giờ** | **249.5 giờ** | **Max–Min: 71.0%** | **Chưa đạt** | **249.5 giờ** | **Max–Min: 10.5%** | **Đạt chuẩn (`<= 20%`)** |

> **Kết luận Trục 1:** Sau cân bằng tải, **0/4 thành viên bị quá tải (`> 100%`)**, toàn bộ nhóm nằm trong dải an toàn **`79.5% – 90.0%`**, độ chênh lệch Max–Min giảm từ **71.0%** xuống còn **10.5%** (đạt tiêu chí `C10 <= 20%` mà vẫn giữ đúng vai trò chuyên môn: Dev chính vẫn giữ `29.5h` BE/AI và `6.5h` fix bug). Nhóm còn **`40.5 giờ` dư địa** (`290.0 - 249.5 = 40.5h`), đủ chứa trọn quỹ dự phòng rủi ro 15% (`37.43h`).

---

## 2. Đánh Giá Khoảng Trống Kỹ Năng (Skill Gap) Và Điểm Nghẽn Đơn Điểm (SPOF)

### 2.1. Phân tích trực tiếp từ Ma trận kỹ năng 8 kỹ năng (Mục 3 Tệp 01)

| Kỹ năng trong Tệp 01 | Điểm cao nhất nhóm | Số người đạt $\ge 3$ | Phân bố điểm `(Thư / Ánh / G.Huy / Q.Huy)` | Đánh giá rủi ro kỹ năng |
| :--- | :---: | :---: | :---: | :--- |
| Thu thập & xử lý dữ liệu | **4** | 4/4 | `4 / 4 / 4 / 3` | **An toàn cao:** Cả 4 thành viên làm độc lập trở lên. |
| Thiết kế hệ thống / CSDL | **3** | 3/4 | `3 / 3 / 2 / 3` | **Thiếu mức chuyên sâu (4–5):** Cả nhóm tối đa `3/5` trong khi `3.1.1` & `3.1.2` yêu cầu tối ưu 3NF và API AI. |
| Backend (`Node/Express`) | **4** | 3/4 | `3 / 2 / 2 / 4` | **Điểm nghẽn tại Quang Huy (`4/5`):** Anh Thư (`3/5`) hỗ trợ phần Auth/CRUD để giảm tải. |
| Frontend (`React/Bootstrap`) | **4** | 3/4 | `3 / 3 / 2 / 4` | **Skill Gap tại Gia Huy (`2/5`)**: Đã giảm từ `6.5h` xuống `3.0h` (chỉ kiểm tra validation UI). |
| **Tích hợp AI / Prompt & Thuật toán lịch** | **3** | **1/4** | `2 / 2 / 1 / 3` | **Rủi ro kỹ thuật cao nhất:** Chỉ Quang Huy đạt `3/5`; cần Spike 4h riêng ở `3.1.1` và cơ chế Rule-based hỗ trợ. |
| Kiểm thử (`QA`) | **3** | 4/4 | `3 / 3 / 3 / 3` | **Thiếu mức chuyên sâu (4–5):** Chưa có kinh nghiệm test edge-case AI; cần chuẩn hóa Test Case từ SRS. |
| Viết báo cáo / Thuyết trình | **4** | 3/4 | `4 / 4 / 3 / 2` | An toàn cao nhờ Anh Thư và Vũ Ánh cùng đạt `4/5`. |
| Quản lý dự án | **4** | 2/4 | `4 / 4 / 2 / 2` | An toàn nhờ có cả Anh Thư và Vũ Ánh đạt `4/5` dự phòng chéo. |

### 2.2. Danh sách Skill Gap & Single Point of Failure (SPOF) + Biện pháp khắc phục

| Mã rủi ro | Gói WBS ảnh hưởng | Mô tả Skill Gap / SPOF | Biện pháp khắc phục cụ thể |
| :--- | :---: | :--- | :--- |
| **SG-01 (Cao)** | `3.1.1`, `4.1.1` | Không có thành viên nào đạt `4–5/5` ở **Tích hợp AI/Prompt & Thuật toán lập lịch**; gói `4.1.1` có độ bất định cao nhất ($\sigma = 5.67\text{h}$). | - Bố trí **4 giờ Spike** ngay trong gói `3.1.1` (`10.5h`) tại Tuần 3–4 để chốt JSON Schema và test ổn định LLM API.<br>- Kết hợp **Rule-based Constraint Check** tại Backend (chống trùng lịch cứng) thay vì phó mặc hoàn toàn cho LLM. |
| **SG-02 (TB)** | `4.2.1` | Gia Huy đạt `2/5` Frontend, dễ tắc nghẽn nếu tự code màn hình React lịch tuần phức tạp. | - Đã rút `3.5h` UI từ Gia Huy sang Anh Thư & Vũ Ánh (`3/5` FE); Gia Huy chỉ giữ `3.0h` kiểm tra form validation & test giao diện. |
| **SG-03 (TB)** | `5.1.1`, `5.2.1` | Toàn nhóm chỉ đạt `3/5` Kiểm thử; dễ sót lỗi biên khi lịch học chồng chéo hoặc API AI timeout. | - Gia Huy & Vũ Ánh chốt bộ 25–30 Test Case dựa trên SRS (`2.2.2`) từ Tuần 9; Quang Huy giữ `6.5h` fix bug thực tế ở `5.2.1`. |
| **SPOF-01 (Cao)** | `4.1.1`, `4.2.1`, `4.3.1` | Chỉ duy nhất **Nguyễn Quang Huy** đạt `4/5` Backend/Frontend và `3/5` AI Scheduling; nếu Quang Huy bận/ốm ở Tuần 7–8 thì tiến độ `MS4` bị ảnh hưởng nghiêm trọng. | - Giao **Hoàng Thị Anh Thư** (`3/5` Backend/Frontend) làm **Backup Owner** cho repo code, tham gia trực tiếp `7.0h` Backend Auth/CRUD (`4.1.1`) và `10.0h` Frontend (`4.2.1`).<br>- Duy trì commit nhỏ hằng ngày kèm `.env.example` và script SQL chuẩn hóa. |
| **SPOF-02 (TB)** | `3.2.1` | **Vũ Thị Ánh** phụ trách chính Wireframe Figma (`3.2.1`) với giới hạn gói Free tối đa 3 tệp. | - Chia sẻ quyền chỉnh sửa Figma cho **Anh Thư** (`Backup`); nếu vướng hạn mức 3 tệp chuyển ngay sang **draw.io**. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

### 3.1. Tính khả thi về Dữ liệu NCKH
- **Phiếu khảo sát (`50–100 phiếu`) & thử nghiệm (`15–20` SV, `< 100 MB`):** Hoàn toàn khả thi và hợp lệ (ẩn danh, không thu thập dữ liệu nhạy cảm), phát qua các lớp khóa `66HTTT` trong Tuần 2–3 và mời dùng thử ở Tuần 10. Nếu thiếu phiếu đúng hạn, bổ sung 10–15 kịch bản TKB mẫu tự sinh hợp lệ.

### 3.2. Tính khả thi về Hạ tầng, AI API & Cloud
- **Laptop cá nhân (Core i5+, 8 GB RAM):** Đáp ứng tốt vì đề tài gọi API LLM sẵn có, không tự huấn luyện Deep Learning trên GPU.
- **Render/Vercel Free & LLM API:**
  - *Điểm nghẽn:* Render Free (512 MB RAM) bị *cold start* 30–50s (vượt chuẩn phản hồi `<= 10s`); LLM API Free có giới hạn RPM/RPD.
  - *Biện pháp:* Warm-up server trước khi demo 10 phút, chuẩn bị sẵn bản chạy local **XAMPP/Docker** và trích sẵn khoản dự phòng **`200.000 VNĐ` (LLM API) + `180.000 VNĐ` (Hosting Starter 1 tháng)** kích hoạt khi cần thiết.

### 3.3. Tính khả thi về Ngân sách & Công cụ
- **Thực chi tối thiểu:** **`200.000 VNĐ`** tiền in 4 bản báo cáo (`50.000 VNĐ/thành viên`); trường hợp cần kích hoạt hết các khoản dự phòng kỹ thuật (API AI + Hosting Starter + hỗ trợ khảo sát) tối đa là **`680.000 VNĐ`** (`170.000 VNĐ/thành viên`) — hoàn toàn khả thi với sinh viên.
- **Tổng dự toán quy đổi thực hành QLDA (sau cân bằng tải):** **`15.870.000 VNĐ`** nhân công quy đổi (`249.5h`, đơn giá `55k–70k/h`) + **`2.380.500 VNĐ`** dự phòng 15% + **`680.000 VNĐ`** chi phí trực tiếp & dự phòng kỹ thuật = **`18.930.500 VNĐ`**.

---

## 4. Kế Hoạch Đồng Bộ Lại GitHub Projects (Task 02 — `02/11/2026 – 12/01/2027`)

Bảng dưới đây đồng bộ 100% giữa **Tệp 02 (`249.5h`)**, **Tệp 03 (sau cân bằng tải)** và **Task 02 (`02-github-projects/`)** cho toàn bộ 18 Issues (`#1`–`#18`):

| Mã WBS / Issue | Milestone | `Assignees` *(sau cân bằng)* | `Estimate` gói (giờ) | Phân bổ `Estimate` từng thành viên | Khung thời gian (`Start` – `Target`) |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `1.1.1` (`#8`) | `GĐ1 – Quản lý dự án` | Anh Thư, Vũ Ánh | **5.5** | Anh Thư (`3.5h`), Vũ Ánh (`2.0h`) | `02/11/2026 – 04/11/2026` *(Tuần 1)* |
| `1.1.2` (`#9`) | `GĐ1 – Quản lý dự án` | Anh Thư, Quang Huy | **7.5** | Anh Thư (`5.5h`), Quang Huy (`2.0h`) | `04/11/2026 – 08/11/2026` *(Tuần 1)* |
| `1.2.1` (`#10`) | `GĐ1 – Quản lý dự án` | Anh Thư & cả nhóm | **21.0** | Anh Thư (`6.0h`), Ánh (`5.0h`), G.Huy (`5.0h`), Q.Huy (`5.0h`) | `02/11/2026 – 10/01/2027` *(Tuần 1–10, hằng tuần)* |
| `1.2.2` (`#11`) | `GĐ1 – Quản lý dự án` | Gia Huy, Anh Thư | **8.5** | Gia Huy (`6.0h`), Anh Thư (`2.5h`) | `07/11/2026 – 10/01/2027` *(Tuần 1–10, định kỳ)* |
| `2.1.1` (`#12`) | `GĐ2 – Nghiên cứu & phân tích YC` | Vũ Ánh, Anh Thư | **11.5** | Vũ Ánh (`7.5h`), Anh Thư (`4.0h`) | `09/11/2026 – 14/11/2026` *(Tuần 2)* |
| `2.1.2` (`#13`) | `GĐ2 – Nghiên cứu & phân tích YC` | Vũ Ánh | **6.5** | Vũ Ánh (`6.5h`) | `11/11/2026 – 15/11/2026` *(Tuần 2)* |
| `2.2.1` (`#14`) | `GĐ2 – Nghiên cứu & phân tích YC` | Vũ Ánh, Anh Thư, Gia Huy | **9.5** | Vũ Ánh (`4.5h`), Anh Thư (`2.5h`), Gia Huy (`2.5h`) | `12/11/2026 – 18/11/2026` *(Tuần 2–3)* |
| `2.2.2` (`#15`) | `GĐ2 – Nghiên cứu & phân tích YC` | Vũ Ánh, Anh Thư | **11.5** | Vũ Ánh (`9.5h`), Anh Thư (`2.0h`) | `16/11/2026 – 21/11/2026` *(Tuần 3)* |
| `3.1.1` (`#16`) | `GĐ3 – Thiết kế` | Quang Huy | **10.5** | Quang Huy (`10.5h`) | `20/11/2026 – 27/11/2026` *(Tuần 3–4)* |
| `3.1.2` (`#17`) | `GĐ3 – Thiết kế` | Quang Huy | **8.5** | Quang Huy (`8.5h`) | `26/11/2026 – 10/12/2026` *(Tuần 4–6)* |
| `3.2.1` (`#18`) | `GĐ3 – Thiết kế` | Vũ Ánh | **11.5** | Vũ Ánh (`11.5h`) | `23/11/2026 – 13/12/2026` *(Tuần 4–6)* |
| `4.1.1` (`#1`) | `GĐ4 – Xây dựng prototype` | Quang Huy, Anh Thư | **36.5** | Quang Huy (`29.5h`), Anh Thư (`7.0h`) | `10/12/2026 – 25/12/2026` *(Tuần 6–8)* |
| `4.2.1` (`#2`) | `GĐ4 – Xây dựng prototype` | Quang Huy, Anh Thư, Vũ Ánh, Gia Huy | **30.5** | Quang Huy (`12.0h`), Anh Thư (`10.0h`), Ánh (`5.5h`), G.Huy (`3.0h`) | `14/12/2026 – 27/12/2026` *(Tuần 7–8)* |
| `4.3.1` (`#3`) | `GĐ4 – Xây dựng prototype` | Gia Huy, Quang Huy, Anh Thư | **13.0** | Gia Huy (`6.5h`), Quang Huy (`4.5h`), Anh Thư (`2.0h`) | `28/12/2026 – 03/01/2027` *(Tuần 9)* |
| `5.1.1` (`#4`) | `GĐ5 – Kiểm thử & đánh giá` | Gia Huy | **12.5** | Gia Huy (`12.5h`) | `02/01/2027 – 06/01/2027` *(Tuần 9–10)* |
| `5.2.1` (`#5`) | `GĐ5 – Kiểm thử & đánh giá` | Gia Huy, Quang Huy, Anh Thư, Vũ Ánh | **16.0** | Gia Huy (`6.5h`), Quang Huy (`6.5h`), Anh Thư (`2.0h`), Vũ Ánh (`1.0h`) | `05/01/2027 – 09/01/2027` *(Tuần 10)* |
| `6.1.1` (`#6`) | `GĐ6 – Báo cáo & bàn giao` | Anh Thư, Vũ Ánh | **17.5** | Anh Thư (`11.5h`), Vũ Ánh (`6.0h`) | `04/01/2027 – 11/01/2027` *(Tuần 10–11)* |
| `6.2.1` (`#7`) | `GĐ6 – Báo cáo & bàn giao` | Cả 4 thành viên | **11.5** | Anh Thư (`4.0h`), Vũ Ánh (`2.5h`), Q.Huy (`2.5h`), G.Huy (`2.5h`) | `08/01/2027 – 12/01/2027` *(Tuần 10–11)* |
| | **Tổng cộng** | **18 / 18 Issues WBS Cấp 3** | **249.5** | **Anh Thư (`62.5h`), Vũ Ánh (`61.5h`), Gia Huy (`44.5h`), Quang Huy (`81.0h`)** | **`02/11/2026 – 12/01/2027`** |
