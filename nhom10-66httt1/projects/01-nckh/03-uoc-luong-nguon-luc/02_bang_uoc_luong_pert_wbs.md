# 02. BẢNG ƯỚC LƯỢNG NGUỒN LỰC THEO PERT VÀ WBS (BOTTOM-UP)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách tệp:** Hoàng Thị Anh Thư (MSV: `2451160830`)
- **Tài liệu đầu vào đối chiếu:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` (7 tuần thực hiện; tổng `Available Hours` = `165 giờ`; công nghệ `React (Vite) + Bootstrap 5`, `Node.js/Express`, `MySQL`, `Render/Vercel`, khảo sát `50–100 phiếu`, đơn giá `50.000 VNĐ/giờ`)
  - `02_tuyen_bo_pham_vi.md` (In-Scope V1.0 MVP & Out-of-Scope)
  - `03_wbs_phan_ra_cong_viec.md` (18 gói công việc WBS Cấp 3 từ `1.1.1` $\rightarrow$ `6.2.1`)
  - `04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI phân công 4 thành viên)

---

## 1. Quy Ước Và Công Thức Áp Dụng

### 1.1. Công thức PERT 3 điểm
Với mỗi gói công việc WBS Cấp 3 (khớp 1-1 với GitHub Issues ở Task 02), nhóm ước lượng theo 3 mức giờ công (`person-hours`) trong khung **7 tuần làm được** từ tệp 01, thỏa mãn ràng buộc `O <= M <= P`:
- **`O` (Optimistic):** Giờ công trong điều kiện thuận lợi nhất (tài liệu rõ, API/CSDL chạy suôn sẻ).
- **`M` (Most Likely):** Giờ công khả dĩ nhất trong điều kiện thực tế (căn cứ theo **Skill Matrix** của từng thành viên ở tệp 01).
- **`P` (Pessimistic):** Giờ công khi gặp trở ngại kỹ thuật (lỗi tích hợp React–Express–MySQL, vượt giới hạn gói miễn phí Render/Figma, chậm thu thập đủ 50–100 phiếu khảo sát).

```text
E     = (O + 4*M + P) / 6      (Giờ công kỳ vọng)
sigma = (P - O) / 6            (Độ lệch chuẩn — mức độ bất định tiến độ)
```

### 1.2. Nguyên tắc phạm vi ước lượng
- **Bao phủ 100% WBS Cấp 3 (18/18 gói):** Khớp 1-1 với cây WBS và danh sách GitHub Issues.
- **Bao gồm các công việc ẩn:** Họp nhóm hằng tuần (`1.2.1`), báo cáo tiến độ & kiểm soát thay đổi (`1.2.2`), thu thập & làm sạch 50–100 phiếu khảo sát (`2.2.1`), tích hợp & deploy demo (`4.3.1`), kiểm thử & sửa lỗi (`5.1.1`, `5.2.1`), viết báo cáo & chuẩn bị slide (`6.1.1`, `6.2.1`).
- **Loại trừ Out-of-Scope:** Không đưa các mục ngoài phạm vi (`02_tuyen_bo_pham_vi.md` Mục 3.2) vào bảng ước lượng (không kết nối LMS trường, không tự huấn luyện mô hình lớn trên GPU, không làm app mobile native, không thanh toán/mạng xã hội).
- **Cảnh báo rủi ro bất định:** Các gói có `sigma >= 1.67` (tương đương `P - O >= 10` giờ) được đánh dấu **[Cảnh báo rủi ro tiến độ]**.

---

## 2. Bảng Ước Lượng PERT 3 Điểm Cho 100% Gói Công Việc WBS Cấp 3

| Mã WBS | Gói công việc (Cấp 3) | Phụ trách chính (`A`/`R` theo Tệp 01 & RACI) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `sigma` (h) | Phân bổ `E` dự kiến theo thành viên | Cơ sở ước lượng (Basis of Estimates) & Cảnh báo |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `1.1.1` | Thống nhất đề tài và phạm vi | Anh Thư (`A/R`), Vũ Ánh (`R`) | 2 | 4 | 6 | **4.0** | 0.67 | Thư: 2.5h; Ánh: 1.5h | 01 buổi họp chốt đề tài + biên soạn `01_tong_quan_va_muc_tieu.md` (~3 trang) và rà soát ranh giới V1.0. |
| `1.1.2` | Lập kế hoạch tiến độ và phân công | Anh Thư (`A`), Quang Huy (`R`) | 4 | 6 | 8 | **6.0** | 0.67 | Quang Huy: 4.5h; Thư: 1.5h | Lập WBS 18 gói, từ điển WBS, kế hoạch 7 tuần và thiết lập 18 GitHub Issues trên GitHub Projects. |
| `1.2.1` | Họp nhóm và biên bản *(việc ẩn)* | Anh Thư (`A/R`), cả nhóm tham gia | 6 | 8 | 10 | **8.0** | 0.67 | Thư: 3.5h; Ánh: 1.5h; Quang Huy: 1.5h; Gia Huy: 1.5h | 7 buổi họp định kỳ hằng tuần (lập agenda, điều phối, ghi biên bản họp & chốt việc tuần mới). |
| `1.2.2` | Báo cáo tiến độ và kiểm soát thay đổi *(việc ẩn)* | Gia Huy (`R`), Anh Thư (`A`) | 4 | 5 | 12 | **6.0** | 1.33 | Gia Huy: 4.5h; Thư: 1.5h | Theo dõi bảng GitHub Projects hằng tuần, lập báo cáo tiến độ, xử lý Change Request & cập nhật Risk Register. |
| `2.1.1` | Tổng quan tài liệu và nghiên cứu liên quan | Vũ Ánh (`A/R`), Quang Huy (`R`) | 5 | 8 | 11 | **8.0** | 1.00 | Ánh: 5.0h; Quang Huy: 3.0h | Đọc và tóm tắt tối thiểu 5 tài liệu về lập kế hoạch học tập cá nhân hóa và ứng dụng AI gợi ý lịch. |
| `2.1.2` | Khảo sát giải pháp tương tự | Vũ Ánh (`A/R`) | 3 | 4 | 5 | **4.0** | 0.33 | Ánh: 4.0h | Dùng thử và lập bảng so sánh 3–4 ứng dụng (Notion, Google Calendar, Todoist, app Study Planner). |
| `2.2.1` | Thu thập yêu cầu người dùng *(gồm làm sạch dữ liệu)* | Vũ Ánh (`A/R`) | 4 | 6 | 8 | **6.0** | 0.67 | Ánh: 6.0h | Tạo Google Forms, thu thập **50–100 phiếu khảo sát** sinh viên (theo Tệp 01), lọc phiếu trùng/nhiễu & tổng hợp số liệu. |
| `2.2.2` | Đặc tả yêu cầu chức năng và phi chức năng | Vũ Ánh (`R`), Anh Thư (`A`) | 5 | 7 | 9 | **7.0** | 0.67 | Ánh: 6.0h; Thư: 1.0h | Chuẩn hóa SRS (~10–12 trang) cho 6 tính năng Must-Have, Use Case và tiêu chí phi chức năng. |
| `3.1.1` | Thiết kế kiến trúc tổng thể | Quang Huy (`A/R`) | 4 | 6 | 8 | **6.0** | 0.67 | Quang Huy: 6.0h | Thiết kế kiến trúc **React (Vite) – Node.js/Express – MySQL – dịch vụ AI** và đặc tả ~6–8 API endpoint. |
| `3.1.2` | Thiết kế cơ sở dữ liệu | Quang Huy (`A/R`) | 4 | 6 | 8 | **6.0** | 0.67 | Quang Huy: 6.0h | Thiết kế ERD chuẩn 3NF cho ~6 bảng trên **MySQL** (User, Subject, Schedule, Goal, AIPlan, ProgressLog) + SQL script. |
| `3.2.1` | Thiết kế wireframe và giao diện người dùng | Vũ Ánh (`A/R`) | 5 | 7 | 9 | **7.0** | 0.67 | Ánh: 7.0h | Vẽ wireframe bằng **Figma** (giới hạn 3 tệp Free) hoặc **draw.io** cho ~6–7 màn hình chính của ứng dụng. |
| `4.1.1` | Xây dựng API và xử lý nghiệp vụ | Quang Huy (`A/R`) | 10 | 15 | 26 | **16.0** | **2.67** | Quang Huy: 16.0h | Lập trình API trên **Node.js/Express + MySQL** và logic AI gợi ý/tái lập lịch không trùng giờ cố định. **[Cảnh báo rủi ro tiến độ]** |
| `4.2.1` | Xây dựng giao diện và kết nối API | Quang Huy (`A/R`), Gia Huy (`R`) | 8 | 13 | 24 | **14.0** | **2.67** | Quang Huy: 11.0h; Gia Huy: 3.0h | Code ~6–7 màn hình bằng **React (Vite) + Bootstrap 5** & nối API; Quang Huy (4/5 Frontend) phụ trách chính, Gia Huy (2/5 Frontend) hỗ trợ phần giao diện cơ bản. **[Cảnh báo rủi ro tiến độ]** |
| `4.3.1` | Tích hợp và triển khai bản demo *(việc ẩn)* | Anh Thư (`A`), Gia Huy (`R`), Quang Huy (`R`) | 4 | 6 | 14 | **7.0** | **1.67** | Gia Huy: 3.0h; Quang Huy: 3.0h; Thư: 1.0h | Ghép nối End-to-End, deploy lên **Render/Vercel** (gói 512 MB RAM) và cấu hình chạy dự phòng **XAMPP/Docker**. **[Cảnh báo rủi ro tiến độ]** |
| `5.1.1` | Lập kịch bản và thực hiện kiểm thử *(việc ẩn)* | Gia Huy (`A/R`) | 5 | 8 | 11 | **8.0** | 1.00 | Gia Huy: 8.0h | Viết ~20–25 Test Case cho 6 tính năng MVP + kiểm thử logic lịch AI không trùng giờ & ghi log lỗi. |
| `5.2.1` | Phân tích kết quả và hoàn thiện sản phẩm *(sửa lỗi)* | Gia Huy (`A/R`), Quang Huy (`R`) | 4 | 7 | 16 | **8.0** | **2.00** | Gia Huy: 5.0h; Quang Huy: 3.0h | Sửa lỗi sau kiểm thử (bug fixing), chạy thử trên bộ dữ liệu mẫu/khảo sát và đánh giá nghiệm thu. **[Cảnh báo rủi ro tiến độ]** |
| `6.1.1` | Viết báo cáo tổng kết *(việc ẩn)* | Anh Thư (`A/R`), Vũ Ánh (`R`) | 6 | 8 | 16 | **9.0** | **1.67** | Thư: 6.0h; Ánh: 3.0h | Tổng hợp, biên tập báo cáo hoàn chỉnh (~35–40 trang), chuẩn bị in **4 bản báo cáo** nộp/bảo vệ. **[Cảnh báo rủi ro tiến độ]** |
| `6.2.1` | Chuẩn bị slide và thuyết trình *(việc ẩn)* | Cả nhóm (`A/R`: Thư; `R`: 3 bạn) | 5 | 7 | 9 | **7.0** | 0.67 | Thư: 2.5h; Ánh: 1.5h; Quang Huy: 1.5h; Gia Huy: 1.5h | Thiết kế ~15–18 slide, kịch bản demo (kèm phương án chạy local nếu Render ngủ), bộ Q&A và tổng duyệt. |

> **Các gói có độ bất định cao cần theo dõi sát (`sigma >= 1.67h`):** `4.1.1` (`2.67h`), `4.2.1` (`2.67h`), `5.2.1` (`2.00h`), `4.3.1` (`1.67h`), `6.1.1` (`1.67h`). Theo Skill Matrix mới nhất ở Tệp 01 Mục 3, Nguyễn Quang Huy là thành viên đạt mức `4/5` ở cả Backend và Frontend (đảm nhận phần lõi `4.1.1` và `4.2.1`), trong khi Anh Thư và Vũ Ánh đều đạt mức `3/5` ở hai kỹ năng này nên hoàn toàn có thể hỗ trợ san tải khi cần; tuy nhiên khối lượng code tập trung vào Quang Huy khiến tổng tải sơ bộ của Quang Huy vượt `100%` (xem Mục 3.2).

---

## 3. Tổng Hợp Bottom-Up Theo Milestone Và Quỹ Dự Phòng (Đối Chiếu `165 giờ` Của Tệp 01)

### 3.1. Bảng tổng hợp nỗ lực theo từng Milestone (WBS Cấp 2)

| Mã Cấp 2 | Hạng mục / Milestone | Số gói Cấp 3 | Tổng `O` (h) | Tổng `M` (h) | Tổng `P` (h) | Tổng `E` (h) | Tỷ trọng (%) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `1` | Quản lý dự án (`1.1`, `1.2`) | 4 | 16 | 23 | 36 | **24.0** | 17.5% |
| `2` | Nghiên cứu và phân tích yêu cầu (`2.1`, `2.2`) | 4 | 17 | 25 | 33 | **25.0** | 18.2% |
| `3` | Thiết kế (`3.1`, `3.2`) | 3 | 13 | 19 | 25 | **19.0** | 13.9% |
| `4` | Xây dựng sản phẩm mẫu — Prototype (`4.1`–`4.3`) | 3 | 22 | 34 | 64 | **37.0** | 27.0% |
| `5` | Kiểm thử và đánh giá (`5.1`, `5.2`) | 2 | 9 | 15 | 27 | **16.0** | 11.7% |
| `6` | Báo cáo và bàn giao (`6.1`, `6.2`) | 2 | 11 | 15 | 25 | **16.0** | 11.7% |
| **Tổng cơ sở** | **Tổng nỗ lực dự kiến toàn dự án (`sum E`)** | **18** | **88** | **131** | **210** | **137.0** | **100.0%** |
| **Dự phòng** | **Quỹ dự phòng rủi ro ước lượng (15% tổng `E`)** | — | — | — | — | **20.6** | *+15.0%* |
| **Tổng cộng** | **Tổng nỗ lực có dự phòng (`137.0 + 20.6`)** | **18** | — | — | — | **157.6** | — |

- **Độ lệch chuẩn tổng hợp toàn dự án:** $\sigma_{\text{dự án}} = \sqrt{\sum \sigma_i^2} = \sqrt{31.67} \approx \mathbf{5.63\text{ giờ công}}$.
- **Khoảng tin cậy tiến độ ($\pm 1\sigma$):** `131.4` $\rightarrow$ `142.6` giờ công (chưa tính dự phòng).
- **Tính khả thi tổng thể so với Tệp 01:** Tổng `Available Hours` toàn nhóm trong 7 tuần là **`165 giờ`**. Tổng `E` cơ sở là **`137.0 giờ`** (chiếm `83.0%` công suất nhóm) và ngay cả khi cộng **15% dự phòng (`20.6 giờ`)** thành **`157.6 giờ`** vẫn nằm trong giới hạn **`165 giờ`**.

### 3.2. Tổng hợp giờ công `E` theo thành viên (So với `Available Hours` ở Tệp 01 — Đầu vào cho Tệp 03)

| STT | Thành viên | Vai trò chính | `Available Hours` *(Tệp 01)* | Tổng `E` được giao *(chưa cân bằng)* | `Utilization (%)` sơ bộ | Nhận xét chuyển sang Tệp 03 |
| :-: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | **Hoàng Thị Anh Thư** | PM | 42 giờ | **19.5 giờ** | **46.4%** | Dư tải (`< 60%`) — có thể san sẻ thêm việc viết tài liệu/hỗ trợ kiểm thử. |
| 2 | **Vũ Thị Ánh** | BA | 42 giờ | **35.5 giờ** | **84.5%** | Tối ưu (`60%–85%`). |
| 3 | **Hoàng Lã Gia Huy** | QA | 29 giờ | **26.5 giờ** | **91.4%** | Cận biên (`86%–100%`) — do quỹ giờ rảnh thấp nhất (`29h`). |
| 4 | **Nguyễn Quang Huy** | Dev | 52 giờ | **55.5 giờ** | **106.7%** | **Quá tải (`> 100%`)** — cần cân bằng tải ở Tệp 03 (chuyển bớt việc phi-code/hỗ trợ sang PM). |
| | **Tổng toàn nhóm** | **4 thành viên** | **165 giờ** | **137.0 giờ** | **83.0%** | Tổng quỹ giờ đủ, chỉ cần điều chỉnh tải giữa các thành viên ở Tệp 03. |

---

## 4. Ước Lượng Tài Nguyên Phi Nhân Sự Và Dự Toán Ngân Sách (Đồng Bộ Tệp 01)

### 4.1. Tài nguyên phi nhân sự (Khớp Mục 5 của Tệp 01)

| Nhóm RBS | Hạng mục tài nguyên | Quy mô / Thông số ước lượng theo Tệp 01 | Thời gian sử dụng | Dự phòng & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **2. Hạ tầng & Thiết bị** | Máy tính cá nhân (04 thành viên) | Laptop Windows 10/11, tối thiểu Core i5, RAM 8 GB, không GPU rời | Xuyên suốt 7 tuần | Chạy demo trên laptop cấu hình cao nhất của nhóm; không train mô hình lớn. |
| **2. Hạ tầng & Thiết bị** | Hosting & CSDL Demo | **Render / Vercel** (Free Tier ~512 MB RAM, tự ngủ khi nhàn rỗi); **MySQL** cục bộ | Tuần 4–7 | Dự phòng chạy cục bộ bằng **XAMPP** hoặc **Docker** khi bảo vệ. |
| **3. Phần mềm & Công cụ** | Quản lý, Code & Thiết kế | **GitHub, GitHub Projects, VS Code** (4 tài khoản), **Figma** (tối đa 3 tệp Free), **Google Drive** | Xuyên suốt 7 tuần | Nếu hết hạn mức Figma, chuyển sang vẽ bằng **draw.io**. |
| **3. Thư viện, Framework, API** | Stack kỹ thuật & AI | **React (Vite) + Bootstrap 5**, **Node.js/Express**, **MySQL**; chỉ dùng thư viện mã nguồn mở, chưa dùng API trả phí | Tuần 3–6 | Thay thế bằng thư viện tương đương hoặc logic ràng buộc cục bộ nếu gặp lỗi tương thích. |
| **3. Dữ liệu** | Khảo sát & Dữ liệu mẫu | **50–100 phiếu** khảo sát qua Google Forms + bộ dữ liệu lịch học mẫu tự tạo (`< 100 MB`, không chứa dữ liệu nhạy cảm) | Tuần 2 & Tuần 5 | Nếu chưa đủ 50 phiếu đúng hạn, bổ sung kịch bản dữ liệu mẫu tự sinh hợp lệ. |

### 4.2. Dự toán ngân sách chi tiết (Đồng bộ đơn giá `50.000 VNĐ/giờ` & In ấn `200.000 VNĐ` từ Mục 6 Tệp 01)

| Khoản mục | Cơ sở tính & Đơn giá *(theo Tệp 01)* | Thành tiền (VNĐ) | Ghi chú |
| :--- | :--- | :---: | :--- |
| **1. Chi phí trực tiếp (Thực chi sinh viên)** | | **200.000** | |
| - In báo cáo nộp & bảo vệ | `4 bản` $\times$ `50.000 VNĐ/bản` | 200.000 | Khoản tiền chi thật duy nhất của nhóm. |
| - Hosting, tên miền, công cụ, thư viện & API | Render/Vercel, GitHub, Figma, MySQL, API gói miễn phí | 0 | Miễn phí hoàn toàn (Free Tier). |
| **2. Nhân công quy đổi giả định** *(thực hành dự toán)* | Đơn giá trung bình `50.000 VNĐ/giờ` cho 4 vai trò | **6.850.000** | *(Cập nhật từ `120h` tạm tính sang **`137.0h` PERT**)* |
| - Hoàng Thị Anh Thư (PM) | `19.5 giờ` $\times$ `50.000 VNĐ/giờ` | 975.000 | |
| - Vũ Thị Ánh (BA) | `35.5 giờ` $\times$ `50.000 VNĐ/giờ` | 1.775.000 | |
| - Hoàng Lã Gia Huy (QA) | `26.5 giờ` $\times$ `50.000 VNĐ/giờ` | 1.325.000 | |
| - Nguyễn Quang Huy (Dev) | `55.5 giờ` $\times$ `50.000 VNĐ/giờ` | 2.775.000 | |
| **3. Dự phòng rủi ro (`15%` chi phí nhân công quy đổi)** | `15%` $\times$ `6.850.000 VNĐ` *(tương ứng `20.6 giờ` dự phòng)* | **1.027.500** | Áp dụng đúng công thức Mục 6 Tệp 01 (`15%` $\times$ nhân công quy đổi). |
| **TỔNG DỰ TOÁN DỰ ÁN (`1 + 2 + 3`)** | **Chi phí thực chi thật: `200.000 VNĐ`** | **8.077.500** | Phần nhân công quy đổi chỉ phục vụ thực hành lập dự toán CNTT. |
