# 01. CƠ CẤU VÀ NĂNG LỰC NGUỒN LỰC

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người biên soạn:** Nguyễn Quang Huy (MSV: `2451160790` — Planner/Dev)
- **Khung thời gian dự án:** `02/11/2026 – 12/01/2027` (`10 tuần 2 ngày` theo lịch trình Roadmap; **`8 tuần` làm việc hiệu dụng** sau khi trừ 2 tuần thi/nghỉ lễ)

---

## 1. Cơ cấu nguồn lực (RBS)

| Nhóm nguồn lực | Thành phần cần có | Đơn vị đo |
| :--- | :--- | :--- |
| 1. Nhân lực | Các vai trò PM, BA, Planner/Dev, Risk & QA; bộ 8 kỹ năng; quỹ giờ khả dụng | Giờ công (`person-hours`) |
| 2. Hạ tầng và thiết bị | Máy tính cá nhân (4 laptop), Cloud demo (Render/Vercel), CSDL MySQL cục bộ/cloud | GB RAM, tháng thuê |
| 3. Phần mềm, công cụ, AI API & dữ liệu | GitHub, VS Code, Figma/draw.io, React/Node.js, **LLM API (Gemini/OpenAI)**, dữ liệu khảo sát | Tài khoản, RPM/Token, MB |
| 4. Ngân sách và dự phòng | Chi phí trực tiếp (in ấn, dự phòng API/hosting, khảo sát), nhân công quy đổi theo vai trò, dự phòng 15% | VNĐ |

---

## 2. Nhân lực và vai trò

| STT | Họ và tên | MSV | Vai trò dự án (RACI) | Gói WBS chính phụ trách (theo RACI & cân bằng tải) |
| :-: | :--- | :---: | :--- | :--- |
| 1 | **Hoàng Thị Anh Thư** *(nhóm trưởng)* | `2451160830` | PM | `1.1.1`, `1.1.2`, `1.2.1`, `1.2.2`, hỗ trợ `2.1.1`, `2.2.1`, `4.1.1`, `4.2.1`, `6.1.1`, `6.2.1` |
| 2 | **Vũ Thị Ánh** | `2451160748` | BA | `2.1.1`, `2.1.2`, `2.2.1`, `2.2.2`, `3.2.1`, hỗ trợ `4.2.1`, `6.1.1` |
| 3 | **Hoàng Lã Gia Huy** | `2451160788` | Risk & QA | `1.2.2`, `2.2.1`, `3.1.2`, `4.1.1`, `4.2.1`, `4.3.1`, `5.1.1`, `5.2.1`, `6.1.1` |
| 4 | **Nguyễn Quang Huy** | `2451160790` | Planner / Dev | `1.1.2`, `3.1.1`, `3.1.2`, `4.1.1`, `4.2.1`, `4.3.1`, `5.2.1`, `6.2.1` |

---

## 3. Ma trận kỹ năng (Skill Matrix)

Thang điểm tự đánh giá: `1` = mới biết, `2` = làm được có hướng dẫn, `3` = làm độc lập, `4` = thành thạo, `5` = có thể hướng dẫn người khác.

| Thành viên | Thu thập & xử lý dữ liệu | Thiết kế hệ thống / CSDL | Backend (`Node/Express`) | Frontend (`React/Bootstrap`) | **Tích hợp AI / Prompt & Thuật toán lịch** | Kiểm thử (`QA`) | Viết báo cáo / Thuyết trình | Quản lý dự án |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **Hoàng Thị Anh Thư** | 4 | 3 | 3 | 3 | 2 | 3 | 4 | 4 |
| **Vũ Thị Ánh** | 4 | 3 | 2 | 3 | 2 | 3 | 4 | 4 |
| **Hoàng Lã Gia Huy** | 4 | 2 | 2 | 2 | 1 | 3 | 3 | 2 |
| **Nguyễn Quang Huy** | 3 | 3 | 4 | 4 | 3 | 3 | 2 | 2 |

**Nhận xét ngắn về năng lực nhóm (phân tích chi tiết và giải pháp ở Tệp 03):**
- **Kỹ năng còn yếu / thiếu mức chuyên sâu:** Toàn nhóm **chưa có ai đạt mức 4–5** ở cột **Tích hợp AI / Prompt & Thuật toán lịch** (cao nhất là Nguyễn Quang Huy mức `3/5`), **Thiết kế hệ thống/CSDL** (`3/5`) và **Kiểm thử QA** (`3/5`). Đây là rủi ro kỹ thuật lớn nhất cần bố trí thời gian thử nghiệm mẫu (*Spike*) và ràng buộc kiểm tra logic ở Backend.
- **Nguy cơ điểm nghẽn đơn điểm (Single Point of Failure – SPOF):** Chỉ duy nhất **Nguyễn Quang Huy** đạt `4/5` ở cả **Backend** và **Frontend** và `3/5` ở **AI/Thuật toán**. Ngoài ra, Hoàng Lã Gia Huy chỉ đạt `2/5` Frontend và Thiết kế CSDL nên cần giảm tải phần UI code cho Anh Thư (`3/5`) và Vũ Ánh (`3/5`).

---

## 4. Quỹ giờ khả dụng (Available Hours)

Công thức:

$$\text{Available Hours} = (\text{Số tuần làm được}) \times (\text{Giờ rảnh/tuần}) \times \text{Focus Factor}$$

**Cách xác định các thông số**

- **Số tuần làm việc hiệu dụng:** Tổng khung thời gian dự án trên GitHub Projects Roadmap là **`02/11/2026 – 12/01/2027`** (**72 ngày = 10 tuần 2 ngày**). Sau khi trừ **2 tuần** cao điểm thi giữa kỳ các môn học phần khác (Tuần 5: `30/11–06/12/2026`) và nghỉ Tết Dương lịch / ôn thi cuối kỳ (Tuần 9: `28/12/2026–03/01/2027`), số tuần làm việc hiệu dụng thực tế là **`8 tuần`**.
- **Giờ rảnh/tuần:** Số giờ cam kết thực tế mỗi thành viên dành cho đồ án NCKH & học phần (đã trừ lịch học chính khóa, lịch thi và việc cá nhân), tương đương trung bình `~1.5–2.1 giờ/ngày`.
- **Focus Factor:** Áp dụng `0.75` cho Anh Thư, Vũ Ánh, Quang Huy và `0.70` cho Gia Huy (do lịch học chính khóa dày hơn), đã trừ thời gian trao đổi vặt, chuyển ngữ cảnh và chờ phản hồi.

**Thông tin thời gian dự án**

- **Thời gian thực hiện:** Từ **`02/11/2026`** đến **`12/01/2027`**, tổng khung lịch **`10 tuần 2 ngày`** (`8 tuần` làm việc hiệu dụng).
- **Các khoảng thời gian đã trừ (giãn tiến độ):** Tuần 5 (`30/11/2026 – 06/12/2026`: cao điểm thi giữa kỳ) và Tuần 9 (`28/12/2026 – 03/01/2027`: nghỉ Tết Dương lịch `01/01/2027` & ôn thi cuối kỳ).

**Bảng quỹ giờ khả dụng toàn nhóm**

| Thành viên | Số tuần hiệu dụng | Giờ rảnh / tuần *(đã trừ lịch học, thi, bận)* | Focus Factor | Available Hours |
| :-- | :-: | :-: | :-: | :-: |
| **Hoàng Thị Anh Thư** | 8 | 12 | 0.75 | **72** |
| **Vũ Thị Ánh** | 8 | 12 | 0.75 | **72** |
| **Hoàng Lã Gia Huy** | 8 | 13 | 0.70 | **73** *(72.8 làm tròn)* |
| **Nguyễn Quang Huy** | 8 | 12 | 0.75 | **72** |
| **Tổng nhóm** | **8 tuần** | **49 giờ/tuần** *(thô)* | — | **289** |

*Kiểm chứng tính toán:* `8 × 12 × 0.75 = 72`; `8 × 13 × 0.70 = 72,8` (làm tròn `73`) (tổng quỹ khả dụng = **`289 giờ`**, đồng đều mỗi thành viên ~`72–73 giờ`).

---

## 5. Hạ tầng, phần mềm, AI API và dữ liệu hiện có

| Hạng mục | Hiện có | Giới hạn | Miễn phí hay trả phí | Phương án dự phòng |
| :-- | :-- | :-- | :-- | :-- |
| **Máy cá nhân (4 thành viên)** | Laptop Windows 10/11, tối thiểu Core i5, RAM 8 GB, không GPU rời | Không tự huấn luyện (train/fine-tune) mô hình LLM lớn; đủ chạy web & DB cục bộ | Đã có sẵn (`0 VNĐ`) | Chạy demo bảo vệ trên laptop cấu hình cao nhất của nhóm |
| **Cloud / Hosting / CSDL** | Hosting demo `Render` (Backend) + `Vercel` (Frontend); CSDL `MySQL` cục bộ & cloud miễn phí | Gói miễn phí Render giới hạn ~512 MB RAM, tự ngủ (`cold start` 30–50s) | Miễn phí *(dự phòng gói Starter 1 tháng `~180.000 VNĐ`)* | Warm-up server trước khi demo 10 phút; dự phòng chạy local bằng **XAMPP / Docker** |
| **Dịch vụ AI / LLM API** | **Google Gemini API** *(hoặc OpenAI API)* qua REST/SDK kèm **Rule-based Constraint Check** tại Backend | Gói Free Tier giới hạn RPM/RPD và kích thước ngữ cảnh (`context window`) | Miễn phí *(dự phòng nạp credit `~200.000 VNĐ`)* | Cache kết quả prompt mẫu, giảm payload JSON và fallback sang bộ sinh lịch ràng buộc cục bộ nếu vượt rate limit |
| **Công cụ quản lý & thiết kế** | GitHub, GitHub Projects, VS Code, Figma (Free), Google Drive | 4 tài khoản GitHub; Figma miễn phí tối đa 3 tệp thiết kế | Miễn phí (`0 VNĐ`) | Chuyển sang **draw.io** nếu hết hạn mức 3 tệp Figma |
| **Thư viện & Framework** | `React (Vite)`, `Bootstrap 5`, `Node.js/Express`, `MySQL`, `Jest/Postman` | Chỉ dùng thư viện mã nguồn mở tương thích chuẩn ổn định | Miễn phí (`0 VNĐ`) | Đóng băng phiên bản trong `package.json`, thay thư viện tương đương nếu xung đột |
| **Dữ liệu khảo sát & thử nghiệm** | Google Forms (`50–100 phiếu` khảo sát nhu cầu; `15–20` lượt SV dùng thử) + bộ TKB mẫu | `< 100 MB`; ẩn danh, không lưu dữ liệu cá nhân nhạy cảm | Miễn phí *(dự phòng `100.000 VNĐ` hỗ trợ khảo sát/in phiếu test)* | Bổ sung 10–15 kịch bản TKB sinh viên mẫu tự sinh hợp lệ nếu thiếu phiếu |

---

## 6. Ngân sách dự án (Đồng bộ với Tệp 02 & Tệp 03)

Số liệu dưới đây được đồng bộ 100% với tổng giờ công PERT sau cân bằng tải (`E = 250.00 giờ`, chia đều **`62.5 giờ/thành viên`** tại Tệp 02 & Tệp 03), tách rõ **chi phí thực chi tối thiểu**, **dự phòng kỹ thuật** và **nhân công quy đổi giả định** theo vai trò thực tập/part-time CNTT:

| Khoản mục | Cơ sở tính & Đơn giá tham chiếu | Thành tiền (VNĐ) | Ghi chú |
| :--- | :--- | :---: | :--- |
| **1. Chi phí trực tiếp & Dự phòng kỹ thuật** | | **680.000** | *Thực chi tối thiểu chắc chắn: `200.000 VNĐ`* |
| - In ấn & đóng quyển báo cáo NCKH | `4 bản × 50.000 VNĐ/bản` | 200.000 | Khoản thực chi bắt buộc của nhóm (`50k/SV`) |
| - Dự phòng API AI (LLM Token test & demo) | Hạn mức dự phòng khi vượt Free Tier (Gemini/OpenAI) | 200.000 | Chỉ chi nếu vượt hạn mức Free Tier lúc test/bảo vệ |
| - Dự phòng Hosting Demo (Render/Vercel) | Nâng gói Starter 1 tháng tránh *cold start* khi bảo vệ | 180.000 | Ưu tiên Free Tier + dự phòng XAMPP/Docker local |
| - Hỗ trợ khảo sát & thử nghiệm 15–20 SV | In phiếu hướng dẫn test / hỗ trợ nhỏ khi đánh giá | 100.000 | Chỉ chi khi tổ chức thử nghiệm trực tiếp |
| **2. Nhân công quy đổi giả định** *(sau cân bằng đều)* | Đơn giá phân hóa theo vai trò (`55k – 70k VNĐ/giờ`) | **15.625.000** | *Tổng `250.0 giờ` (`62.5h` × 4 thành viên)* |
| - Hoàng Thị Anh Thư (PM) | `62.5 giờ × 65.000 VNĐ/giờ` | 4.062.500 | Điều phối PM, dữ liệu & hỗ trợ BE/FE |
| - Vũ Thị Ánh (BA) | `62.5 giờ × 60.000 VNĐ/giờ` | 3.750.000 | Nghiên cứu, SRS, Wireframe, Test Case & UI |
| - Hoàng Lã Gia Huy (Risk & QA) | `62.5 giờ × 55.000 VNĐ/giờ` | 3.437.500 | Kiểm soát rủi ro, deploy, kiểm thử & QA |
| - Nguyễn Quang Huy (Planner/Dev) | `62.5 giờ × 70.000 VNĐ/giờ` | 4.375.000 | Kiến trúc, CSDL, thuật toán AI & lõi FE/BE |
| **3. Dự phòng rủi ro (15% nhân công quy đổi)** | `15% × 15.625.000 VNĐ` *(tương ứng `37.50h` dự phòng)* | **2.343.750** | Tách dòng riêng theo chuẩn QLDA |
| **TỔNG DỰ TOÁN DỰ ÁN (`1 + 2 + 3`)** | **Thực chi SV: `200.000 – 680.000 VNĐ`** | **18.648.750** | Nhân công quy đổi chỉ phục vụ thực hành lập dự toán |

> *Lưu ý:* Phần nhân công quy đổi (`15.625.000 VNĐ`) và dự phòng nhân công (`2.343.750 VNĐ`) là chi phí quy đổi giả định phục vụ thực hành quản lý dự án CNTT; sinh viên không chi trả khoản này bằng tiền mặt.
