# 02. BẢNG ƯỚC LƯỢNG NGUỒN LỰC THEO PERT VÀ WBS (BOTTOM-UP)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách tệp:** Hoàng Thị Anh Thư (MSV: `2451160830` — PM) *(Rà soát chuẩn hóa PERT: Vũ Thị Ánh — BA)*
- **Tài liệu đầu vào đối chiếu:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` (7 tuần thực hiện; tổng `Available Hours = 165 giờ`; công nghệ `React (Vite) + Bootstrap 5`, `Node.js/Express`, `MySQL`, `Render/Vercel`, khảo sát `50–100 phiếu`, đơn giá `50.000 VNĐ/giờ`)
  - `02_tuyen_bo_pham_vi.md` (In-Scope V1.0 MVP & Out-of-Scope)
  - `03_wbs_phan_ra_cong_viec.md` (18 gói công việc WBS Cấp 3 từ `1.1.1` $\rightarrow$ `6.2.1`)
  - `04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI phân công 4 thành viên)
  - `02-github-projects/02_bang_anh_xa_wbs_issues.md` (Ánh xạ 1-1 sang 18 GitHub Issues `#1`–`#18`)

---

## 1. Quy Ước Tính Toán, Công Thức PERT Và Ngưỡng Cảnh Báo

### 1.1. Công thức PERT 3 điểm và Tổng hợp phương sai
Với mỗi gói công việc WBS Cấp 3 thuộc phạm vi In-Scope (đơn vị: **giờ công / person-hours**) trong khung **7 tuần làm được** từ Tệp 01, áp dụng ước lượng 3 điểm thỏa mãn ràng buộc $0 < O_i \le M_i \le P_i$ và phân bố **lệch phải thực tế** ($P_i - M_i > M_i - O_i$, tuyệt đối không gán `O/P` đối xứng máy móc):

- **`O` (Optimistic):** Giờ công trong điều kiện thuận lợi nhất (tài liệu rõ, API/CSDL chạy suôn sẻ).
- **`M` (Most Likely):** Giờ công khả dĩ nhất trong điều kiện thực tế (căn cứ theo **Skill Matrix** của từng thành viên ở Tệp 01).
- **`P` (Pessimistic):** Giờ công khi gặp rủi ro kỹ thuật/trở ngại (lỗi tích hợp React–Express–MySQL, lỗi logic AI trùng giờ, server `Render` ngủ, chậm thu thập 50–100 phiếu khảo sát).

```text
E_i        = (O_i + 4*M_i + P_i) / 6         (Giờ công kỳ vọng)
sigma_i    = (P_i - O_i) / 6                 (Độ lệch chuẩn gói công việc)
V_i        = sigma_i^2 = ((P_i - O_i)/6)^2   (Phương sai gói công việc)
E_tong     = SUM(E_i)                        (Tổng hợp Bottom-Up)
sigma_tong = SQRT(SUM(V_i))                  (Hợp nhất phương sai — KHÔNG cộng tuyến tính sigma_i)
```

### 1.2. Quy tắc làm tròn, ngưỡng cảnh báo rủi ro và phạm vi
- **Quy tắc hiển thị & làm tròn:** Giữ **2 chữ số thập phân** trong toàn bộ bảng tính PERT (`E_i`, `sigma_i`, `V_i`); tính `SUM(V_i)` theo giá trị chính xác trước khi khai căn $\sigma_{\text{tổng}}$. Khi đồng bộ sang trường `Estimate` của GitHub Projects và bảng tải ở Tệp 03, quy tròn về bội `0.5` giờ gần nhất (khớp `137.0h`).
- **Ngưỡng cảnh báo rủi ro (`sigma_i`):**
  - **Thấp:** $\sigma_i < 1.30$ giờ ($P_i - O_i < 8$ giờ).
  - **Trung bình:** $1.30 \le \sigma_i < 1.67$ giờ ($8 \le P_i - O_i < 10$ giờ).
  - **Trung bình–Cao:** $1.67 \le \sigma_i < 2.00$ giờ ($10 \le P_i - O_i < 12$ giờ) $\rightarrow$ Theo dõi sát mốc tuần.
  - **Cao (Bắt buộc cảnh báo):** $\sigma_i \ge 2.00$ giờ ($P_i - O_i \ge 12$ giờ) $\rightarrow$ Đưa vào Mục 6 kèm biện pháp giảm thiểu.
- **Bao phủ 100% WBS Cấp 3 & Đủ 6 nhóm công việc ẩn:**
  1. Họp định kỳ & họp xử lý rủi ro (`1.2.1`, `1.2.2`).
  2. Thu thập, làm sạch & phân loại dữ liệu khảo sát (`2.2.1`).
  3. Tích hợp các thành phần (`4.3.1`).
  4. Kiểm thử, sửa lỗi *bug fixing* & chỉnh sửa/hoàn thiện tài liệu (`5.1.1`, `5.2.1`).
  5. Viết báo cáo NCKH (`6.1.1`).
  6. Chuẩn bị slide & kịch bản bảo vệ (`6.2.1`).
- **Loại trừ Out-of-Scope:** Không ước lượng bất kỳ tính năng ngoài phạm vi V1.0 (`02_tuyen_bo_pham_vi.md` Mục 3.2: không kết nối LMS trường, không tự huấn luyện LLM trên GPU, không app mobile native, không mạng xã hội/thanh toán).

---

## 2. Bảng Ước Lượng PERT 3 Điểm Cho 100% Gói Công Việc WBS Cấp 3

| Mã WBS | Issue | Tên gói công việc (Cấp 3) | Phụ trách (`R` theo RACI / Tệp 01) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `sigma` (h) | `V = sigma^2` | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :--- | :---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| `1.1.1` | `#8` | Thống nhất đề tài và phạm vi | `hoanganhthu06`, `vungocanhs0701-debug` | 3 | 4 | 6 | **4.17** | 0.50 | 0.25 | Thấp | 01 buổi họp chốt đề tài; biên soạn `01_tong_quan_va_muc_tieu.md` (~3 trang) & `02_tuyen_bo_pham_vi.md` (10 Deliverables); làm tròn GH: `4.0h`. |
| `1.1.2` | `#9` | Lập kế hoạch tiến độ và phân công | `HuyNguyen282`, `hoanganhthu06` | 4 | 5 | 11 | **5.83** | 1.17 | 1.36 | Thấp | Xây dựng WBS 18 gói, từ điển WBS, bảng RACI, kế hoạch 7 tuần & khởi tạo 18 Issues trên GitHub Projects; làm tròn GH: `6.0h`. |
| `1.2.1` | `#10` | Họp nhóm, biên bản & họp xử lý rủi ro *(việc ẩn #1)* | `hoanganhthu06`, cả nhóm | 6 | 7 | 14 | **8.00** | 1.33 | 1.78 | Trung bình | 7 buổi họp định kỳ hằng tuần (1h/tuần + 1h tổng kết/xử lý rủi ro phát sinh), lập 7 biên bản họp & chốt việc tuần mới. |
| `1.2.2` | `#11` | Báo cáo tiến độ, rủi ro và kiểm soát thay đổi *(việc ẩn #1)* | `GiaHuy912`, `hoanganhthu06` | 4 | 5 | 12 | **6.00** | 1.33 | 1.78 | Trung bình | Rà soát bảng GitHub Projects 7 lần theo tuần, lập báo cáo tiến độ, xử lý tối đa 2 phiếu Change Request & cập nhật Risk Register. |
| `2.1.1` | `#12` | Tổng quan tài liệu và nghiên cứu liên quan | `vungocanhs0701-debug`, `HuyNguyen282` | 5 | 7 | 15 | **8.00** | 1.67 | 2.78 | Trung bình–Cao | Đọc, phân tích và tóm tắt tối thiểu 5 bài báo/tài liệu khoa học về cá nhân hóa học tập và thuật toán gợi ý lịch AI. |
| `2.1.2` | `#13` | Khảo sát giải pháp tương tự | `vungocanhs0701-debug` | 3 | 4 | 6 | **4.17** | 0.50 | 0.25 | Thấp | Trải nghiệm và lập bảng so sánh 3–4 ứng dụng (Notion, Google Calendar, Todoist, app Study Planner); làm tròn GH: `4.0h`. |
| `2.2.1` | `#14` | Thu thập & làm sạch dữ liệu khảo sát *(việc ẩn #2)* | `vungocanhs0701-debug` | 4 | 5 | 11 | **5.83** | 1.17 | 1.36 | Thấp | Tạo Google Forms, thu thập **50–100 phiếu khảo sát** sinh viên, lọc phiếu trùng/nhiễu (data cleaning) & tổng hợp thống kê; làm tròn GH: `6.0h`. |
| `2.2.2` | `#15` | Đặc tả yêu cầu chức năng và phi chức năng | `vungocanhs0701-debug`, `hoanganhthu06` | 5 | 6 | 13 | **7.00** | 1.33 | 1.78 | Trung bình | Chuẩn hóa SRS (~10–12 trang) cho 6 tính năng Must-Have V1.0, Use Case và tiêu chí phi chức năng (`<= 10s` phản hồi). |
| `3.1.1` | `#16` | Thiết kế kiến trúc tổng thể | `HuyNguyen282` | 4 | 5 | 11 | **5.83** | 1.17 | 1.36 | Thấp | Thiết kế kiến trúc `React (Vite) – Node.js/Express – MySQL – dịch vụ AI` và đặc tả 6–8 REST API endpoints; làm tròn GH: `6.0h`. |
| `3.1.2` | `#17` | Thiết kế cơ sở dữ liệu | `HuyNguyen282` | 4 | 6 | 9 | **6.17** | 0.83 | 0.69 | Thấp | Thiết kế ERD chuẩn 3NF cho ~6 bảng trên **MySQL** (`User`, `Subject`, `Schedule`, `Goal`, `AIPlan`, `ProgressLog`) + script SQL; làm tròn GH: `6.0h`. |
| `3.2.1` | `#18` | Thiết kế wireframe và giao diện người dùng | `vungocanhs0701-debug` | 5 | 6 | 13 | **7.00** | 1.33 | 1.78 | Trung bình | Vẽ wireframe bằng **Figma** (giới hạn 3 tệp Free) hoặc **draw.io** cho 6–7 màn hình chính của ứng dụng. |
| `4.1.1` | `#1` | Xây dựng API và xử lý nghiệp vụ | `HuyNguyen282` | 10 | 15 | 26 | **16.00** | **2.67** | **7.11** | **Cao** | Code 6–8 API trên `Node.js/Express + MySQL` và thuật toán kiểm tra trùng lịch cố định + tích hợp AI gợi ý/tái lập lịch. |
| `4.2.1` | `#2` | Xây dựng giao diện và kết nối API | `HuyNguyen282`, `GiaHuy912` | 8 | 13 | 24 | **14.00** | **2.67** | **7.11** | **Cao** | Code 6–7 màn hình bằng `React (Vite) + Bootstrap 5`, quản lý state lịch tuần và nối 6–8 API backend. |
| `4.3.1` | `#3` | Tích hợp và triển khai bản demo *(việc ẩn #3)* | `GiaHuy912`, `HuyNguyen282`, `hoanganhthu06` | 4 | 6 | 14 | **7.00** | 1.67 | 2.78 | Trung bình–Cao | Ghép nối End-to-End Frontend–Backend–MySQL, deploy lên `Render/Vercel` (512 MB RAM) và cấu hình dự phòng `XAMPP/Docker`. |
| `5.1.1` | `#4` | Lập kịch bản và thực hiện kiểm thử *(việc ẩn #4)* | `GiaHuy912` | 5 | 7 | 15 | **8.00** | 1.67 | 2.78 | Trung bình–Cao | Viết 20–25 Test Case cho 6 tính năng MVP, test biên ràng buộc không trùng giờ cố định & ghi nhận bug log. |
| `5.2.1` | `#5` | Phân tích kết quả, sửa lỗi & cập nhật tài liệu *(việc ẩn #4)* | `GiaHuy912`, `HuyNguyen282` | 4 | 7 | 16 | **8.00** | **2.00** | **4.00** | **Cao** | Thực hiện *bug fixing*, đánh giá thử nghiệm trên 15–20 sinh viên và rà soát cập nhật lại tài liệu đặc tả/hướng dẫn. |
| `6.1.1` | `#6` | Viết báo cáo tổng kết *(việc ẩn #5)* | `hoanganhthu06`, `vungocanhs0701-debug` | 6 | 8 | 16 | **9.00** | 1.67 | 2.78 | Trung bình–Cao | Tổng hợp, biên tập báo cáo khoa học hoàn chỉnh (~35–40 trang), hoàn thiện trích dẫn & in 4 bản nộp. |
| `6.2.1` | `#7` | Chuẩn bị slide và kịch bản bảo vệ *(việc ẩn #6)* | `hoanganhthu06`, cả nhóm | 5 | 6 | 13 | **7.00** | 1.33 | 1.78 | Trung bình | Thiết kế 15–18 slide, xây dựng kịch bản demo (kèm bản chạy local dự phòng), bộ Q&A phản biện & tổng duyệt. |

> **Kiểm chứng chống ước lượng hình thức:** `18 / 18` gói đều thỏa $0 < O_i < M_i < P_i$ và phân bố lệch phải ($P_i - M_i > M_i - O_i$); không có dòng nào đặt $O, P$ đối xứng quanh $M$.

---

## 3. Tổng Hợp Bottom-Up Theo Milestone Và Quỹ Dự Phòng (Đối Chiếu `165 giờ` Của Tệp 01)

### 3.1. Bảng tổng hợp nỗ lực và phương sai theo từng Milestone (WBS Cấp 2)

| Mã Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` (h) | Tổng `M` (h) | Tổng `P` (h) | Tổng `E` (h) | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ (h) | Tỷ trọng `E` | Nhận xét rủi ro |
| :---: | :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| `1` | GĐ1 – Quản lý dự án (`1.1`, `1.2`) | 4 | 17 | 21 | 43 | **24.00** | 5.17 | **2.27** | 17.5% | Thấp–TB; tập trung rủi ro ở xử lý CR (`1.2.2`). |
| `2` | GĐ2 – Nghiên cứu & phân tích (`2.1`, `2.2`) | 4 | 17 | 22 | 45 | **25.00** | 6.17 | **2.48** | 18.2% | Trung bình; phụ thuộc tiến độ khảo sát & tài liệu. |
| `3` | GĐ3 – Thiết kế (`3.1`, `3.2`) | 3 | 13 | 17 | 33 | **19.00** | 3.83 | **1.96** | 13.9% | Thấp–TB; cần chốt sớm ERD & Figma (giới hạn 3 tệp). |
| `4` | GĐ4 – Xây dựng Prototype (`4.1`–`4.3`) | 3 | 22 | 34 | 64 | **37.00** | 17.00 | **4.12** | 27.0% | **Cao nhất** (chiếm `39.1%` tổng phương sai dự án). |
| `5` | GĐ5 – Kiểm thử & đánh giá (`5.1`, `5.2`) | 2 | 9 | 14 | 31 | **16.00** | 6.78 | **2.60** | 11.7% | Trung bình–Cao do phụ thuộc số lỗi phát sinh (`bug fixing`). |
| `6` | GĐ6 – Báo cáo & bàn giao (`6.1`, `6.2`) | 2 | 11 | 14 | 29 | **16.00** | 4.56 | **2.13** | 11.7% | Trung bình; có thể kéo dài khi biên tập & in ấn. |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **18** | **89** | **122** | **245** | **137.00** | **43.50** *(chính xác)* | **6.60** | **100.0%** | $\sigma_{\text{tổng}} = \sqrt{43.50} \approx 6.60\text{ giờ}$ |
| **Dự phòng** | **Contingency Reserve (`15%` tổng `E`)** | — | — | — | — | **20.55** *(quy tròn `20.6`)* | — | — | *+15.0%* | **Căn cứ chọn `15%`:** Dự án có GĐ4 phức tạp ($\sigma_{4} = 4.12\text{h}$) nhưng dùng công nghệ quen thuộc, không train LLM; chọn mức giữa của khung `10%–20%` (tương đương $\approx 3.1\sigma_{\text{tổng}}$). |
| **Tổng kế hoạch** | **Baseline + Dự phòng (`137.00 + 20.55`)** | **18** | — | — | — | **157.55** *(quy tròn `157.6`)* | — | — | — | Nằm gọn trong quỹ **`165.00 giờ`** (`Available Hours`), còn dư đệm **`7.45 giờ`**. |

### 3.2. Tổng hợp giờ công `E` sơ bộ theo thành viên (Đầu vào trước cân bằng tải cho Tệp 03)

*(Quy tròn theo quy tắc bội `0.5h` khớp trực tiếp với `03_danh_gia_va_can_bang_nguon_luc.md` Mục 1.2 trước khi điều chuyển tải)*:

| STT | Thành viên | Vai trò chính | `Available Hours` *(Tệp 01)* | Tổng `E` sơ bộ chưa cân bằng | `Utilization (%)` sơ bộ | Ghi chú chuyển sang Tệp 03 |
| :-: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | **Hoàng Thị Anh Thư** | PM | 42.0 giờ | **19.5 giờ** | **46.4%** | Dư tải (`< 60%`) — nhận san tải ở Tệp 03 lên **`34.5h` (`82.1%`)**. |
| 2 | **Vũ Thị Ánh** | BA | 42.0 giờ | **35.5 giờ** | **84.5%** | Tối ưu (`60%–85%`) — sau cân bằng giữ **`35.0h` (`83.3%`)**. |
| 3 | **Hoàng Lã Gia Huy** | QA | 29.0 giờ | **26.5 giờ** | **91.4%** | Cận biên (`86%–100%`) — giảm tải ở Tệp 03 xuống **`24.0h` (`82.8%`)**. |
| 4 | **Nguyễn Quang Huy** | Dev | 52.0 giờ | **55.5 giờ** | **106.7%** | **Quá tải (`> 100%`)** — cân bằng ở Tệp 03 xuống **`43.5h` (`83.7%`)**. |
| | **Tổng toàn nhóm** | **4 thành viên** | **165.0 giờ** | **137.0 giờ** | **83.0%** | Quỹ giờ đủ; sau cân bằng tải Tệp 03, chênh lệch Max–Min chỉ còn `1.6%`. |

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
| **2. Nhân công quy đổi giả định** *(thực hành dự toán)* | Đơn giá trung bình `50.000 VNĐ/giờ` cho 4 vai trò | **6.850.000** | *(Tính theo tổng PERT **`137.00h`**)* |
| - Hoàng Thị Anh Thư (PM) | `19.5 giờ` sơ bộ *(sau cân bằng: `34.5h`)* $\times$ `50.000` | 975.000 *(1.725.000)* | Tổng chi phí nhân công nhóm giữ nguyên `6.850.000 VNĐ`. |
| - Vũ Thị Ánh (BA) | `35.5 giờ` sơ bộ *(sau cân bằng: `35.0h`)* $\times$ `50.000` | 1.775.000 *(1.750.000)* | |
| - Hoàng Lã Gia Huy (QA) | `26.5 giờ` sơ bộ *(sau cân bằng: `24.0h`)* $\times$ `50.000` | 1.325.000 *(1.200.000)* | |
| - Nguyễn Quang Huy (Dev) | `55.5 giờ` sơ bộ *(sau cân bằng: `43.5h`)* $\times$ `50.000` | 2.775.000 *(2.175.000)* | |
| **3. Dự phòng rủi ro (`15%` chi phí nhân công quy đổi)** | `15%` $\times$ `6.850.000 VNĐ` *(tương ứng `20.55 giờ` dự phòng)* | **1.027.500** | Tách riêng dòng dự phòng rủi ro theo đúng Mục 6 Tệp 01. |
| **TỔNG DỰ TOÁN DỰ ÁN (`1 + 2 + 3`)** | **Chi phí thực chi thật: `200.000 VNĐ`** | **8.077.500** | Phần nhân công quy đổi chỉ phục vụ thực hành lập dự toán CNTT. |

---

## 5. Phân Tích Khoảng Tin Cậy Thống Kê Và Xác Suất Hoàn Thành ($Z$-Score)

### 5.1. Khoảng tin cậy thống kê toàn dự án ($E_{\text{tổng}} = 137.00\text{h}$, $\sigma_{\text{tổng}} = 6.60\text{h}$)

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu quỹ giờ khả dụng (`Available Hours = 165.00h`) | Kết luận khả thi |
| :---: | :--- | :---: | :--- | :--- |
| **`68.26%`** | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | **`[130.40, 143.60]`** | Cận trên `143.60h` $<$ `165.00h` *(dư `21.40h`)* | **Đạt — An toàn cao** |
| **`95.45%`** | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | **`[123.80, 150.20]`** | Cận trên `150.20h` $<$ `165.00h` *(dư `14.80h`)* | **Đạt — An toàn cao** |
| **`99.73%`** | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | **`[117.20, 156.80]`** | Cận trên `156.80h` $<$ `157.55h` (có dự phòng) $<$ `165.00h` | **Đạt — Khả thi cả trường hợp cực đoan $3\sigma$** |

### 5.2. Phân tích xác suất hoàn thành theo Đường găng (Critical Path) và Toàn dự án ($Z$-Score)

- **Chuỗi đường găng (Critical Path — 13 gói phụ thuộc nối tiếp từ `02_bang_anh_xa_wbs_issues.md`):**
  `1.1.1 (#8)` $\rightarrow$ `2.1.1 (#12)` $\rightarrow$ `2.1.2 (#13)` $\rightarrow$ `2.2.1 (#14)` $\rightarrow$ `2.2.2 (#15)` $\rightarrow$ `3.1.1 (#16)` $\rightarrow$ `3.1.2 (#17)` $\rightarrow$ `4.1.1 (#1)` $\rightarrow$ `4.3.1 (#3)` $\rightarrow$ `5.1.1 (#4)` $\rightarrow$ `5.2.1 (#5)` $\rightarrow$ `6.1.1 (#6)` $\rightarrow$ `6.2.1 (#7)`
- **Thông số đường găng:**
  - Tổng nỗ lực kỳ vọng đường găng: $E_{CP} = \sum_{i \in CP} E_i = \mathbf{96.17\text{ giờ}}$
  - Tổng phương sai đường găng: $\sum_{i \in CP} V_i = \mathbf{29.69}$ $\implies$ $\sigma_{CP} = \sqrt{29.69} \approx \mathbf{5.45\text{ giờ}}$
- **Tính chỉ số chuẩn hóa $Z$:**
  1. **Toàn dự án đối chiếu với quỹ giờ khả dụng $T = 165.00\text{h}$:**
     $$Z_{\text{dự án}} = \frac{165.00 - 137.00}{6.60} = \frac{28.00}{6.60} \approx \mathbf{4.24} \implies P(X \le 165.00) > \mathbf{99.99\%}$$
  2. **Đường găng với ngưỡng nỗ lực mục tiêu $T_{CP} = 108.00\text{h}$** *(tương ứng mức đệm ~12.3% trên chuỗi công việc găng)*:
     $$Z_{CP} = \frac{108.00 - 96.17}{5.45} = \frac{11.83}{5.45} \approx \mathbf{2.17} \implies P(X_{CP} \le 108.00) \approx \mathbf{98.50\%}$$

---

## 6. Danh Sách Các Gói Rủi Ro Cao ($\sigma$ Lớn) Và Biện Pháp Giảm Thiểu

Các gói có biên độ bất định $\sigma_i \ge 1.67\text{h}$ ($P_i - O_i \ge 10\text{h}$), đặc biệt **03 gói mức Cao** ($\sigma_i \ge 2.00\text{h}$) cần giám sát chặt trên GitHub Projects:

| Mã WBS | Issue | `P - O` (h) | `sigma` (h) | Mức cảnh báo | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :--- | :---: | ---: | ---: | :---: | :--- | :--- |
| `4.1.1` | `#1` | 16 | **2.67** | **Cao** | Lần đầu thiết kế thuật toán phân bổ lịch học + kiểm tra không trùng TKB và xử lý JSON từ dịch vụ AI; Quang Huy là SPOF (`4/5` BE). | Chạy thử nghiệm mẫu (Spike) 3–4h ở Tuần 3; áp dụng **Rule-based Constraint Check** ở Backend và bố trí **Anh Thư (`3/5` BE)** làm Backup Owner. |
| `4.2.1` | `#2` | 16 | **2.67** | **Cao** | Nhiều màn hình tương tác lịch tuần trên `React (Vite) + Bootstrap 5`; dễ phát sinh lỗi đồng bộ state khi nối 6–8 API. | Chốt sớm Wireframe (`3.2.1`); san tải `4.5h` UI tĩnh cho **Anh Thư** và `2.0h` cho **Vũ Ánh** (`3/5` FE) theo Tệp 03, Quang Huy tập trung nối API. |
| `5.2.1` | `#5` | 12 | **2.00** | **Cao** | Thời gian *bug fixing* phụ thuộc số lượng lỗi phát hiện khi tích hợp và tốc độ phản hồi khi thử nghiệm với 15–20 sinh viên. | Chạy kiểm thử cuốn chiếu theo từng API ngay từ Tuần 5; chuẩn bị sẵn 10–15 kịch bản dữ liệu mẫu để đánh giá nhanh trong 5–10 phút. |
| `4.3.1` | `#3` | 10 | 1.67 | Trung bình–Cao | Gói miễn phí `Render/Vercel` (512 MB RAM) tự ngủ (`cold start` 30–50s) hoặc lỗi cấu hình biến môi trường/CORS khi deploy. | Chuẩn bị sẵn bản chạy cục bộ **XAMPP/Docker** và kịch bản warm-up server 10 phút trước khi demo bảo vệ. |
| `2.1.1` | `#12` | 10 | 1.67 | Trung bình–Cao | Cần đọc lọc từ nhiều nguồn học thuật để chọn đúng tài liệu sát bài toán cá nhân hóa lịch học. | Chia đôi khối đọc tài liệu giữa **Vũ Ánh** (`5h`) và **Anh Thư** (`3h`) theo Tệp 03; dùng bảng tóm tắt chuẩn hóa từ đầu. |
| `5.1.1` | `#4` | 10 | 1.67 | Trung bình–Cao | Cả nhóm chỉ đạt `3/5` Kiểm thử; dễ sót các ca biên (edge-case) của lịch học chồng chéo. | **Vũ Ánh (BA)** và **Gia Huy (QA)** cùng chốt 20–25 Test Case ngay khi xong SRS (`2.2.2`) ở Tuần 3–4. |
| `6.1.1` | `#6` | 10 | 1.67 | Trung bình–Cao | Khối lượng tổng hợp ~35–40 trang từ nhiều thành viên, dễ lệch văn phong hoặc trễ khâu in ấn 4 bản. | Tạo khung báo cáo mẫu ngay từ đầu Tuần 6; khóa nội dung trước ngày nộp cứng ít nhất 2 ngày để soát lỗi và in ấn. |

---

## 7. Checklist Tự Kiểm Tra Báo Cáo PERT (`P01–P10`)

- [x] **`P01`.** Bao phủ 100% gói WBS Cấp 3 In-Scope (`18 / 18` gói từ `1.1.1` $\rightarrow$ `6.2.1`), khớp 1-1 với GitHub Issues `#1`–`#18`; không đưa Out-of-Scope vào bảng.
- [x] **`P02`.** Đã bao gồm đủ **6 nhóm công việc ẩn**: họp định kỳ & rủi ro (`1.2.1`, `1.2.2`), thu thập/làm sạch dữ liệu (`2.2.1`), tích hợp (`4.3.1`), kiểm thử/bug fixing & chỉnh sửa tài liệu (`5.1.1`, `5.2.1`), viết báo cáo NCKH (`6.1.1`), slide & kịch bản bảo vệ (`6.2.1`).
- [x] **`P03`.** 100% dòng thỏa mãn $0 < O < M < P$ và phân bố lệch phải ($P - M > M - O$); không gán máy móc `O/P` đối xứng quanh `M`.
- [x] **`P04`.** 100% dòng tính đúng $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $V = \sigma^2$ với 2 chữ số thập phân.
- [x] **`P05`.** 100% dòng có `Basis of Estimates` định lượng cụ thể (số buổi họp, số bài báo, số phiếu, số bảng, số API, số màn hình, số Test Case, số trang báo cáo/slide).
- [x] **`P06`.** Có bảng tổng hợp Bottom-Up theo đủ 6 Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học (`24 + 25 + 19 + 37 + 16 + 16 = 137.00h`).
- [x] **`P07`.** Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum V_i} = \sqrt{43.50} \approx 6.60\text{h}$ (cộng phương sai $V_i$ trước khi khai căn, không cộng tuyến tính $\sigma_i$).
- [x] **`P08`.** Tách riêng dòng `Contingency Reserve = 15%` (`20.55h` / `1.027.500 VNĐ`) và giải thích rõ căn cứ chọn tỷ lệ `15%`.
- [x] **`P09`.** Gắn cờ cảnh báo đầy đủ (tô đậm **Cao** cho 3 gói $\sigma \ge 2.00\text{h}$) và lập bảng biện pháp giảm thiểu ở Mục 6.
- [x] **`P10`.** Giá trị `E` sau quy tròn bội `0.5h` khớp 100% với cột `Estimate` tại `02-github-projects/02_bang_anh_xa_wbs_issues.md` và bảng cân bằng tải tại `03_danh_gia_va_can_bang_nguon_luc.md`.
