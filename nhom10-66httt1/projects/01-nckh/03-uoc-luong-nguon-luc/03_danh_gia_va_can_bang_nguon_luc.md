# 03. ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN (RESOURCE ASSESSMENT & LEVELING)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người biên soạn:** Vũ Thị Ánh (MSV: `2451160748` — Thành viên / BA)
- **Khung thời gian dự án:** `02/11/2026 – 12/01/2027` (`10 tuần 2 ngày` lịch trình; **`8 tuần` làm việc hiệu dụng**)
- **Tài liệu đầu vào đối chiếu đồng bộ:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` (`8 tuần` hiệu dụng; tổng `Available Hours = 289 giờ`; `Skill Matrix` 8 kỹ năng; hạ tầng `React + Node.js/Express + MySQL + Gemini/OpenAI API + Render/Vercel`)
  - `02_bang_uoc_luong_pert_wbs.md` (Ước lượng PERT 18 gói WBS; tổng `E = 250.0 giờ`, dự phòng 15% = `37.5 giờ`, tổng có dự phòng = `287.5 giờ`)
  - `02-github-projects/02_bang_anh_xa_wbs_issues.md` & `03_phan_cong_va_can_bang_tai.md` (Đồng bộ 100% ở mức **`250.0 giờ`**, chia đều **`62.5h`/người** trong khung `02/11/2026 – 12/01/2027`)

---

## 1. Đánh Giá Cân Bằng Tải Và Mức Độ Sử Dụng Nhân Lực (Capacity vs. Demand)

### 1.1. Quỹ giờ khả dụng thực tế (Capacity) theo Tệp 01 (`02/11/2026 – 12/01/2027`)

Áp dụng đúng công thức từ Mục 4 của tệp `01_co_cau_va_nang_luc_nguon_luc.md` (trên tổng khung `10 tuần 2 ngày`, đã trừ 2 tuần thi giữa kỳ & nghỉ Tết Dương lịch/thi cuối kỳ còn **`8 tuần` làm việc hiệu dụng**; `Focus Factor = 0.75` cho nhóm và `0.70` cho thành viên có lịch học dày):

$$\text{Available Hours} = (\text{Số tuần hiệu dụng}) \times (\text{Giờ rảnh/tuần}) \times \text{Focus Factor}$$

| STT | Thành viên | Vai trò dự án | Số tuần hiệu dụng | Giờ rảnh / tuần | `Focus Factor` | `Available Hours` |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | **Hoàng Thị Anh Thư** | PM | 8 | 12 | 0.75 | **72 giờ** |
| 2 | **Vũ Thị Ánh** | BA | 8 | 12 | 0.75 | **72 giờ** |
| 3 | **Hoàng Lã Gia Huy** | Risk & QA | 8 | 13 | 0.70 | **73 giờ** *(72.8 làm tròn)* |
| 4 | **Nguyễn Quang Huy** | Planner / Dev | 8 | 12 | 0.75 | **72 giờ** |
| | **Tổng toàn nhóm** | **4 thành viên** | **8 tuần** | **49** | — | **289 giờ** |

---

### 1.2. Đối chiếu nhu cầu PERT sơ bộ (`E = 250.0 giờ` từ Tệp 02) trước cân bằng tải

Tổng hợp từ phân bổ vai trò ban đầu theo RACI trước khi điều chỉnh cân bằng tải:

$$\text{Utilization (\%)} = \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$

| STT | Thành viên | Vai trò | `Available Hours` *(Tệp 01)* | Tổng `E` trước ĐC | `Utilization (%)` trước ĐC | Trạng thái | Phân tích nguyên nhân |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | **Hoàng Thị Anh Thư** | PM | 72 giờ | 34.5 giờ | **47.9%** | **Dư tải (`< 60%`)** | Chỉ đảm nhận điều phối quản lý (`1.1`, `1.2`) và viết báo cáo (`6.1`, `6.2`), chưa khai thác kỹ năng `3/5` Backend/Frontend và `4/5` Dữ liệu. |
| 2 | **Vũ Thị Ánh** | BA | 72 giờ | 63.0 giờ | **87.5%** | **Cận biên nhẹ (`86%–100%`)** | Dồn toàn bộ Giai đoạn 2 (`2.1`, `2.2`) và Wireframe (`3.2.1`), bao gồm cả khâu thu thập/lọc 50–100 phiếu khảo sát (`9.5h`). |
| 3 | **Hoàng Lã Gia Huy** | Risk & QA | 73 giờ | 45.5 giờ | **62.3%** | **Dư nhẹ & lệch kỹ năng** | Chưa gánh phần viết chương QA trong báo cáo/khảo sát, nhưng lại phải gánh `6.5h` code Frontend (`4.2.1`) dù kỹ năng FE chỉ đạt `2/5`. |
| 4 | **Nguyễn Quang Huy** | Dev | 72 giờ | 107.0 giờ | **148.6%** | **Quá tải rất nặng (`> 100%`)** | **Vượt quỹ +35.0 giờ** do ôm trọn `1.1.2` (`4.5h`), đọc tài liệu AI (`4.0h`), toàn bộ Thiết kế `3.1` (`19.0h`), toàn bộ Backend/AI `4.1.1` (`36.5h`), phần lớn FE `4.2.1` (`22.0h`), deploy & bugfix. |
| | **Tổng / Chênh lệch** | **4 người** | **289 giờ** | **250.0 giờ** | **TB: 86.5%**<br>**Max–Min: 100.7%** | **Chưa đạt chuẩn C10** | Quang Huy quá tải nặng (`148.6%`), chênh lệch tới `100.7%`. |

---

### 1.3. Giải pháp cân bằng nguồn lực (Resource Leveling & Smoothing — Chia đều `62.5h`/người)

Quỹ giờ toàn nhóm (`289.0 giờ`) đáp ứng đủ cho cả tổng nỗ lực cơ sở (`250.0 giờ`) và quỹ dự phòng 15% (`287.5 giờ`). Nhóm giữ nguyên 100% phạm vi V1.0 và thực hiện **Resource Smoothing** sao cho **cả 4 thành viên làm bằng nhau chính xác `62.5 giờ` (`25.0%`/người)**, kết hợp **Resource Leveling** giãn tiến độ hợp lý trong khung `02/11/2026 – 12/01/2027`:

#### A. Điều chuyển khối lượng công việc theo Skill Matrix & RACI (Resource Smoothing)

| STT | Gói WBS | Điều chuyển từ | Chuyển sang | Số giờ (`E`) | Căn cứ từ Skill Matrix 8 kỹ năng (Tệp 01) & RACI |
| :-: | :---: | :--- | :--- | :---: | :--- |
| 1 | `1.1.2`, `1.2.2` | Quang Huy (`2.5h`) sang Anh Thư; Anh Thư (`1.0h` ở `1.2.2`) sang Gia Huy | **Anh Thư (`1.5h`), Gia Huy (`1.0h`)** | **2.5 giờ** | Anh Thư (`4/5` PM) cùng Quang Huy (`2.0h`) dựng GitHub Projects (`1.1.2`); Gia Huy (`Risk & QA`) chủ trì chính `7.0h` báo cáo tiến độ & CR (`1.2.2`). |
| 2 | `2.1.1`, `2.2.1` | Quang Huy (`4.0h` ở `2.1.1`) & Vũ Ánh (`6.0h` ở `2.2.1`) | **Anh Thư (`5.5h`), Gia Huy (`4.0h`), Vũ Ánh (`+0.5h` ở `2.1.1`)** | **10.0 giờ** | Anh Thư và Gia Huy cùng đạt `4/5` Thu thập & xử lý dữ liệu; chia sẻ phần lọc 50–100 phiếu Google Forms và đọc tổng hợp tài liệu để Quang Huy chuyển sang tham vấn `C`. |
| 3 | `3.1.2`, `3.2.1` | Quang Huy (`2.0h` ở `3.1.2`) & Vũ Ánh (`2.5h` ở `3.2.1`) | **Gia Huy (`2.0h`), Anh Thư (`2.5h`)** | **4.5 giờ** | Gia Huy viết script dữ liệu mẫu & kiểm tra ràng buộc SQL (`3.1.2`); Anh Thư hỗ trợ rà soát luồng & hoàn thiện màn hình phụ Wireframe (`3.2.1`). |
| 4 | `4.1.1` | Quang Huy (`14.5h`) | **Anh Thư (`10.0h`), Gia Huy (`4.5h`)** | **14.5 giờ** | Anh Thư (`3/5` Backend) đảm nhận toàn bộ nhóm API Auth & CRUD cơ bản (`10.0h`), Gia Huy kiểm thử API bằng Postman & unit check (`4.5h`) để Quang Huy tập trung `22.0h` vào lõi thuật toán lập lịch & LLM API. |
| 5 | `4.2.1` | Quang Huy (`15.0h`) + Gia Huy (`2.0h`) | **Anh Thư (`10.5h`), Vũ Ánh (`6.5h`)** | **17.0 giờ** | Anh Thư (`3/5` FE) & Vũ Ánh (`3/5` FE, vẽ Wireframe `3.2.1`) dựng giao diện Bootstrap 5/React; Gia Huy (`4.5h`) kiểm tra form validation; Quang Huy (`7.0h`) ghép state lịch tuần & kết nối AI API. |
| 6 | `4.3.1` | Quang Huy (`3.0h`) + Anh Thư (`0.5h`) | **Gia Huy (`3.0h` tăng lên `9.0h`)** | **3.5 giờ** | Gia Huy (`QA`) chủ trì tích hợp E2E, deploy Render/Vercel & đóng gói XAMPP/Docker (`9.0h`); Quang Huy (`3.0h`) và Anh Thư (`1.5h`) phối hợp xử lý lỗi môi trường. |
| 7 | `5.1.1`, `5.2.1` | Gia Huy (`3.0h` ở `5.1.1`) & Quang Huy (`4.0h` ở `5.2.1`) | **Vũ Ánh (`3.5h`), Anh Thư (`2.0h`), Gia Huy (`+1.5h` ở `5.2.1`)** | **7.0 giờ** | Vũ Ánh (`BA`) chuẩn bị bộ Test Case từ SRS (`3.0h`) & cập nhật tài liệu (`1.5h`); Anh Thư tổng hợp số liệu thử nghiệm 15–20 SV (`2.0h`); Quang Huy giữ `4.0h` sửa lỗi lõi; Gia Huy re-test & điều phối QA (`8.5h`). |
| 8 | `6.1.1`, `6.2.1` | Anh Thư (`3.5h`) & Vũ Ánh (`2.5h`) | **Gia Huy (`5.5h` ở `6.1.1`, `+0.5h` ở `6.2.1`)** | **6.0 giờ** | Gia Huy trực tiếp chấp bút phần Đánh giá kiểm thử, Quản lý rủi ro & hoàn thiện trích dẫn trong Báo cáo NCKH (`5.5h`) và tham gia chuẩn bị slide (`3.0h`). |

#### B. Giãn tiến độ theo 10 tuần lịch trình (`02/11/2026 – 12/01/2027`) — Resource Leveling

| Tuần lịch trình | Khung ngày thực tế | Milestone trọng tâm | Tổng `E` tuần | Biện pháp phân bổ & giãn tải chống dồn việc |
| :---: | :---: | :--- | :---: | :--- |
| **Tuần 1** | `02/11 – 08/11/2026` | `MS1`: Khởi động & Lập kế hoạch (`1.1.1`, `1.1.2`, `1.2.1`, `1.2.2`) | **16.0 giờ** | Chốt đề tài, phạm vi V1.0 (`1.1.1`), lập WBS/RACI/GitHub Projects (`1.1.2`) và mở nhịp họp tuần (`1.2.1`). |
| **Tuần 2** | `09/11 – 15/11/2026` | `MS2`: Tổng quan, Khảo sát app & Phát Google Forms (`2.1.1`, `2.1.2`, `2.2.1`, `1.2`) | **26.5 giờ** | Vũ Ánh + Anh Thư tổng hợp 5–7 tài liệu AI (`2.1.1`), so sánh 4 app (`2.1.2`); chạy song song thu thập 50–100 phiếu (`2.2.1`). |
| **Tuần 3** | `16/11 – 22/11/2026` | `MS2`: Chốt khảo sát & Đặc tả SRS (`2.2.1`, `2.2.2`, `1.2`) | **23.0 giờ** | Làm sạch khảo sát (`2.2.1`), chuẩn hóa SRS 12–15 trang (`2.2.2`). |
| **Tuần 4** | `23/11 – 29/11/2026` | `MS2 → MS3`: Hoàn tất SRS, Kiến trúc, Spike AI & Bắt đầu ERD/Wireframe (`2.2.2`, `3.1.1`, `3.1.2`, `3.2.1`, `1.2`) | **26.0 giờ** | Chốt SRS (`24/11`), hoàn tất Spike JSON AI (`3.1.1`), khởi tạo ERD MySQL (`3.1.2`) và Wireframe Figma (`3.2.1`). |
| **Tuần 5** *(Thi giữa kỳ)* | `30/11 – 06/12/2026` | `MS3`: **Giảm tải thi giữa kỳ** (`3.1.1`, `3.1.2`, `3.2.1`, họp ngắn `1.2.1`) | **11.0 giờ** | **Đã trừ vào quỹ hiệu dụng:** chỉ giữ nhịp rà soát nhẹ ERD và chỉnh sửa Wireframe giữa các môn thi giữa kỳ. |
| **Tuần 6** | `07/12 – 13/12/2026` | `MS3 → MS4`: Chốt Thiết kế (`08–09/12`) & Khởi tạo Backend/Frontend (`3.1.2`, `3.2.1`, `4.1.1`, `4.2.1`, `1.2`) | **22.0 giờ** | Nghiệm thu 100% GĐ3 (`09/12`), Quang Huy + Anh Thư dựng khung Backend (`4.1.1`) và khởi tạo cấu trúc React (`4.2.1`). |
| **Tuần 7** | `14/12 – 20/12/2026` | `MS4`: Cao điểm Backend/AI & Frontend (`4.1.1`, `4.2.1`, `1.2`) | **35.0 giờ** | Song song: Quang Huy code thuật toán lịch & LLM API (`4.1.1`); Anh Thư + Vũ Ánh dựng trang React/Bootstrap (`4.2.1`). |
| **Tuần 8** | `21/12 – 27/12/2026` | `MS4`: Hoàn tất Backend (`25/12`) & Frontend (`27/12`), khởi động Deploy (`4.1.1`, `4.2.1`, `4.3.1`, `1.2`) | **35.0 giờ** | Hoàn tất API, ghép state lịch tuần 6–7 màn hình (`4.2.1`), Gia Huy test API Postman & bắt đầu chuẩn bị deploy (`27/12`). |
| **Tuần 9** *(Tết DL & ôn thi)* | `28/12/2026 – 03/01/2027` | `MS4 → MS5`: **Giảm tải nghỉ Tết DL `01/01`**, Deploy E2E (`02/01`) & Kiểm thử (`4.3.1`, `5.1.1`, `1.2`) | **18.5 giờ** | Ghép E2E, deploy Render/Vercel + cấu hình dự phòng XAMPP/Docker (`4.3.1` xong `02/01`); Gia Huy + Vũ Ánh chạy Test Case (`5.1.1` từ `02/01`). |
| **Tuần 10–11** | `04/01 – 12/01/2027` | `MS5 → MS6`: Kiểm thử (`06/01`), Bugfix/Đánh giá (`09/01`), Báo cáo (`10/01`) & Bảo vệ (`12/01`) | **37.0 giờ** | `04–09/01`: hoàn tất test (`5.1.1`), bugfix + thử nghiệm 15–20 SV (`5.2.1`) & viết cuốn chiếu báo cáo (`6.1.1` xong `10/01`); `10–12/01`: slide & tổng duyệt (`6.2.1`). |
| **Tổng cộng** | **`02/11/2026 – 12/01/2027`** | **6 Milestones / 18 Gói WBS** | **250.0 giờ** | Đỉnh tải tuần (`35.0h`) vẫn dưới ngưỡng thô tuần (`49.0h`), giữ đúng nhịp nghỉ Tuần 5 & Tuần 9. |

---

### 1.4. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

| Thành viên | `Available Hours` | Trước ĐC (`E`) | `Util %` Trước | Trạng thái Trước | Sau ĐC (`E`) | Tỷ trọng | `Util %` Sau | Trạng thái Sau |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **Hoàng Thị Anh Thư (PM)** | 72 giờ | 34.5 giờ | 47.9% | Dư tải (`< 60%`) | **62.5 giờ** | **25.0%** | **86.8%** | **Cân bằng tối ưu** |
| **Vũ Thị Ánh (BA)** | 72 giờ | 63.0 giờ | 87.5% | Cận biên nhẹ | **62.5 giờ** | **25.0%** | **86.8%** | **Cân bằng tối ưu** |
| **Hoàng Lã Gia Huy (Risk & QA)** | 73 giờ | 45.5 giờ | 62.3% | Dư tải & lệch FE | **62.5 giờ** | **25.0%** | **85.6%** | **Cân bằng tối ưu** |
| **Nguyễn Quang Huy (Dev)** | 72 giờ | 107.0 giờ | **148.6%** | **Quá tải (`+35.0h`)** | **62.5 giờ** | **25.0%** | **86.8%** | **Cân bằng tối ưu** |
| **Tổng / Cân bằng tải** | **289 giờ** | **250.0 giờ** | **Max–Min: 100.7%** | **Chưa đạt** | **250.0 giờ** | **100.0%** | **Max–Min: 1.2%** | **4/4 làm bằng nhau (`62.5h`)** |

> **Kết luận Trục 1:** Sau cân bằng tải, **4/4 thành viên làm bằng nhau tuyệt đối `62.5 giờ` (`25.0%`/người)**, **0/4 thành viên bị quá tải (`> 100%`)**, độ chênh lệch Utilization Max–Min chỉ còn **1.2%** (`85.6% – 86.8%`). Nhóm vẫn giữ nguyên **`39.0 giờ` dư địa** (`289.0 - 250.0 = 39.0h`), đủ chứa trọn quỹ dự phòng rủi ro 15% (`37.5h`).

---

## 2. Đánh Giá Khoảng Trống Kỹ Năng (Skill Gap) Và Điểm Nghẽn Đơn Điểm (SPOF)

### 2.1. Phân tích trực tiếp từ Ma trận kỹ năng 8 kỹ năng (Mục 3 Tệp 01)

| Kỹ năng trong Tệp 01 | Điểm cao nhất nhóm | Số người đạt $\ge 3$ | Phân bố điểm `(Thư / Ánh / G.Huy / Q.Huy)` | Đánh giá rủi ro kỹ năng |
| :--- | :---: | :---: | :---: | :--- |
| Thu thập & xử lý dữ liệu | **4** | 4/4 | `4 / 4 / 4 / 3` | **An toàn cao:** Cả 4 thành viên làm độc lập trở lên. |
| Thiết kế hệ thống / CSDL | **3** | 3/4 | `3 / 3 / 2 / 3` | **Thiếu mức chuyên sâu (4–5):** Cả nhóm tối đa `3/5` trong khi `3.1.1` & `3.1.2` yêu cầu tối ưu 3NF và API AI. |
| Backend (`Node/Express`) | **4** | 2/4 | `3 / 2 / 2 / 4` | **Điểm nghẽn tại Quang Huy (`4/5`):** Anh Thư (`3/5`) hỗ trợ `10.0h` Auth/CRUD để chia đều tải. |
| Frontend (`React/Bootstrap`) | **4** | 3/4 | `3 / 3 / 2 / 4` | **Skill Gap tại Gia Huy (`2/5`)**: Gia Huy chỉ kiểm tra form validation (`4.5h`), không tự code state phức tạp. |
| **Tích hợp AI / Prompt & Thuật toán lịch** | **3** | **1/4** | `2 / 2 / 1 / 3` | **Rủi ro kỹ thuật cao nhất:** Chỉ Quang Huy đạt `3/5`; cần Spike 4h riêng ở `3.1.1` và cơ chế Rule-based hỗ trợ. |
| Kiểm thử (`QA`) | **3** | 4/4 | `3 / 3 / 3 / 3` | **Thiếu mức chuyên sâu (4–5):** Chưa có kinh nghiệm test edge-case AI; cần chuẩn hóa Test Case từ SRS. |
| Viết báo cáo / Thuyết trình | **4** | 3/4 | `4 / 4 / 3 / 2` | An toàn cao nhờ Anh Thư và Vũ Ánh cùng đạt `4/5`, Gia Huy (`3/5`) viết chương QA. |
| Quản lý dự án | **4** | 2/4 | `4 / 4 / 2 / 2` | An toàn nhờ có cả Anh Thư và Vũ Ánh đạt `4/5` dự phòng chéo. |

### 2.2. Danh sách Skill Gap & Single Point of Failure (SPOF) + Biện pháp khắc phục

| Mã rủi ro | Gói WBS ảnh hưởng | Mô tả Skill Gap / SPOF | Biện pháp khắc phục cụ thể |
| :--- | :---: | :--- | :--- |
| **SG-01 (Cao)** | `3.1.1`, `4.1.1` | Không có thành viên nào đạt `4–5/5` ở **Tích hợp AI/Prompt & Thuật toán lập lịch**; gói `4.1.1` có độ bất định cao nhất ($\sigma = 5.67\text{h}$). | - Bố trí **4 giờ Spike** ngay trong gói `3.1.1` (`10.5h`) tại Tuần 4 để chốt JSON Schema và test ổn định LLM API.<br>- Kết hợp **Rule-based Constraint Check** tại Backend (chống trùng lịch cứng) thay vì phó mặc hoàn toàn cho LLM. |
| **SG-02 (TB)** | `4.2.1` | Gia Huy đạt `2/5` Frontend, dễ tắc nghẽn nếu tự code màn hình React lịch tuần phức tạp. | - Chia phần dựng màn hình React/Bootstrap cho **Anh Thư (`10.5h`)** và **Vũ Ánh (`8.5h`)** (`3/5` FE); Gia Huy chỉ kiểm tra form validation (`4.5h`). |
| **SG-03 (TB)** | `5.1.1`, `5.2.1` | Toàn nhóm chỉ đạt `3/5` Kiểm thử; dễ sót lỗi biên khi lịch học chồng chéo hoặc API AI timeout. | - **Vũ Ánh (`BA`, `3.0h`)** lập Test Case dựa trên SRS (`2.2.2`) song song trước khi kết thúc GĐ4; **Quang Huy (`4.0h`)** và **Gia Huy (`8.5h`)** phối hợp fix bug và re-test. |
| **SPOF-01 (Cao)** | `4.1.1`, `4.2.1`, `4.3.1` | Chỉ duy nhất **Nguyễn Quang Huy** đạt `4/5` Backend/Frontend và `3/5` AI Scheduling; nếu Quang Huy bận/ốm ở Tuần 7–8 thì tiến độ `MS4` bị ảnh hưởng. | - Giao **Hoàng Thị Anh Thư** (`3/5` Backend/Frontend) làm **Backup Owner**, tham gia trực tiếp `10.0h` Backend Auth/CRUD (`4.1.1`) và `10.5h` Frontend (`4.2.1`) nên nắm trọn cấu trúc code.<br>- Duy trì commit nhỏ hằng ngày kèm `.env.example` và script SQL chuẩn hóa. |
| **SPOF-02 (TB)** | `3.2.1` | **Vũ Thị Ánh** phụ trách chính Wireframe Figma (`3.2.1`) với giới hạn gói Free tối đa 3 tệp. | - Chia sẻ quyền chỉnh sửa Figma cho **Anh Thư (`2.5h` hỗ trợ)**; nếu vướng hạn mức 3 tệp chuyển ngay sang **draw.io**. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

### 3.1. Tính khả thi về Dữ liệu NCKH
- **Phiếu khảo sát (`50–100 phiếu`) & thử nghiệm (`15–20` SV, `< 100 MB`):** Hoàn toàn khả thi và hợp lệ (ẩn danh, không thu thập dữ liệu nhạy cảm), phát qua các lớp khóa `66HTTT` trong Tuần 2–3 và mời dùng thử ở Tuần 10 (`06–09/01/2027`). Nếu thiếu phiếu đúng hạn, bổ sung 10–15 kịch bản TKB mẫu tự sinh hợp lệ.

### 3.2. Tính khả thi về Hạ tầng, AI API & Cloud
- **Laptop cá nhân (Core i5+, 8 GB RAM):** Đáp ứng tốt vì đề tài gọi API LLM sẵn có, không tự huấn luyện Deep Learning trên GPU.
- **Render/Vercel Free & LLM API:**
  - *Điểm nghẽn:* Render Free (512 MB RAM) bị *cold start* 30–50s (vượt chuẩn phản hồi `<= 10s`); LLM API Free có giới hạn RPM/RPD.
  - *Biện pháp:* Warm-up server trước khi demo 10 phút, chuẩn bị sẵn bản chạy local **XAMPP/Docker** và trích sẵn khoản dự phòng **`200.000 VNĐ` (LLM API) + `180.000 VNĐ` (Hosting Starter 1 tháng)** kích hoạt khi cần thiết.

### 3.3. Tính khả thi về Ngân sách & Công cụ
- **Thực chi tối thiểu:** **`200.000 VNĐ`** tiền in 4 bản báo cáo (`50.000 VNĐ/thành viên`); trường hợp cần kích hoạt hết các khoản dự phòng kỹ thuật (API AI + Hosting Starter + hỗ trợ khảo sát) tối đa là **`680.000 VNĐ`** (`170.000 VNĐ/thành viên`) — hoàn toàn khả thi với sinh viên.
- **Tổng dự toán quy đổi thực hành QLDA (sau cân bằng đều `62.5h`/người):** **`15.625.000 VNĐ`** nhân công quy đổi (`250.0h`, đơn giá `55k–70k/h`) + **`2.343.750 VNĐ`** dự phòng 15% + **`680.000 VNĐ`** chi phí trực tiếp & dự phòng kỹ thuật = **`18.648.750 VNĐ`**.

---

## 4. Kế Hoạch Đồng Bộ Lại GitHub Projects (Task 02 — `02/11/2026 – 12/01/2027`)

Bảng dưới đây đồng bộ 100% giữa **Tệp 02 (`250.0h`)**, **Tệp 03 (chia đều `62.5h`/thành viên)** và **Task 02 (`02-github-projects/`)** cho toàn bộ 18 Issues (`#1`–`#18`):

| Mã WBS / Issue | Milestone | `Assignees` *(sau cân bằng)* | `Estimate` gói (giờ) | Phân bổ `Estimate` từng thành viên | Khung thời gian (`Start` – `Target`) |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `1.1.1` (`#8`) | `GĐ1 – Quản lý dự án` | **Anh Thư**, Vũ Ánh | **5.5** | Anh Thư (`3.5h`), Vũ Ánh (`2.0h`) | `02/11/2026 – 04/11/2026` *(3d)* |
| `1.1.2` (`#9`) | `GĐ1 – Quản lý dự án` | **Anh Thư**, Quang Huy | **7.5** | Anh Thư (`5.5h`), Quang Huy (`2.0h`) | `04/11/2026 – 08/11/2026` *(5d)* |
| `1.2.1` (`#10`) | `GĐ1 – Quản lý dự án` | **Anh Thư** & cả nhóm | **21.0** | Anh Thư (`6.0h`), Ánh (`5.0h`), G.Huy (`5.0h`), Q.Huy (`5.0h`) | `05/11/2026 – 11/01/2027` *(68d, hằng tuần)* |
| `1.2.2` (`#11`) | `GĐ1 – Quản lý dự án` | **Gia Huy**, Anh Thư | **8.5** | Gia Huy (`7.0h`), Anh Thư (`1.5h`) | `08/11/2026 – 11/01/2027` *(65d, định kỳ)* |
| `2.1.1` (`#12`) | `GĐ2 – Nghiên cứu & phân tích YC` | **Vũ Ánh**, Anh Thư | **11.5** | Vũ Ánh (`8.0h`), Anh Thư (`3.5h`) | `09/11/2026 – 14/11/2026` *(6d)* |
| `2.1.2` (`#13`) | `GĐ2 – Nghiên cứu & phân tích YC` | **Vũ Ánh** | **6.5** | Vũ Ánh (`6.5h`) | `12/11/2026 – 17/11/2026` *(6d)* |
| `2.2.1` (`#14`) | `GĐ2 – Nghiên cứu & phân tích YC` | **Vũ Ánh**, Anh Thư, Gia Huy | **9.5** | Vũ Ánh (`3.5h`), Anh Thư (`2.0h`), Gia Huy (`4.0h`) | `14/11/2026 – 19/11/2026` *(6d)* |
| `2.2.2` (`#15`) | `GĐ2 – Nghiên cứu & phân tích YC` | **Vũ Ánh**, Anh Thư | **11.5** | Vũ Ánh (`9.5h`), Anh Thư (`2.0h`) | `19/11/2026 – 24/11/2026` *(6d)* |
| `3.1.1` (`#16`) | `GĐ3 – Thiết kế` | **Quang Huy** | **10.5** | Quang Huy (`10.5h`) | `24/11/2026 – 30/11/2026` *(7d)* |
| `3.1.2` (`#17`) | `GĐ3 – Thiết kế` | **Quang Huy**, Gia Huy | **8.5** | Quang Huy (`6.5h`), Gia Huy (`2.0h`) | `28/11/2026 – 08/12/2026` *(11d, qua Tuần 5 thi)* |
| `3.2.1` (`#18`) | `GĐ3 – Thiết kế` | **Vũ Ánh**, Anh Thư | **11.5** | Vũ Ánh (`9.0h`), Anh Thư (`2.5h`) | `25/11/2026 – 09/12/2026` *(15d, qua Tuần 5 thi)* |
| `4.1.1` (`#1`) | `GĐ4 – Xây dựng prototype` | **Quang Huy**, Anh Thư, Gia Huy | **36.5** | Quang Huy (`22.0h`), Anh Thư (`10.0h`), Gia Huy (`4.5h`) | `08/12/2026 – 25/12/2026` *(18d)* |
| `4.2.1` (`#2`) | `GĐ4 – Xây dựng prototype` | **Quang Huy**, Anh Thư, Vũ Ánh, Gia Huy | **30.5** | Anh Thư (`10.5h`), Ánh (`8.5h`), Q.Huy (`7.0h`), G.Huy (`4.5h`) | `10/12/2026 – 27/12/2026` *(18d)* |
| `4.3.1` (`#3`) | `GĐ4 – Xây dựng prototype` | **Gia Huy**, Quang Huy, Anh Thư | **13.5** | Gia Huy (`9.0h`), Quang Huy (`3.0h`), Anh Thư (`1.5h`) | `27/12/2026 – 02/01/2027` *(7d, qua Tết DL)* |
| `5.1.1` (`#4`) | `GĐ5 – Kiểm thử & đánh giá` | **Gia Huy**, Vũ Ánh | **12.5** | Gia Huy (`9.5h`), Vũ Ánh (`3.0h`) | `02/01/2027 – 06/01/2027` *(5d)* |
| `5.2.1` (`#5`) | `GĐ5 – Kiểm thử & đánh giá` | **Gia Huy**, Quang Huy, Anh Thư, Vũ Ánh | **16.0** | Gia Huy (`8.5h`), Q.Huy (`4.0h`), Anh Thư (`2.0h`), Ánh (`1.5h`) | `06/01/2027 – 09/01/2027` *(4d)* |
| `6.1.1` (`#6`) | `GĐ6 – Báo cáo & bàn giao` | **Anh Thư**, Vũ Ánh, Gia Huy | **17.5** | Anh Thư (`8.5h`), Vũ Ánh (`3.5h`), Gia Huy (`5.5h`) | `04/01/2027 – 10/01/2027` *(7d)* |
| `6.2.1` (`#7`) | `GĐ6 – Báo cáo & bàn giao` | **Anh Thư** & cả nhóm | **11.5** | Anh Thư (`3.5h`), Vũ Ánh (`2.5h`), G.Huy (`3.0h`), Q.Huy (`2.5h`) | `10/01/2027 – 12/01/2027` *(3d)* |
| | **Tổng cộng** | **18 / 18 Issues WBS Cấp 3** | **250.0** | **Anh Thư (`62.5h`), Vũ Ánh (`62.5h`), Gia Huy (`62.5h`), Quang Huy (`62.5h`)** | **`02/11/2026 – 12/01/2027`** |
