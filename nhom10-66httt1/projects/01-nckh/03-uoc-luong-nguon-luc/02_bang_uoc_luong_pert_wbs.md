# 02. BẢNG ƯỚC LƯỢNG NGUỒN LỰC THEO PERT VÀ WBS (BOTTOM-UP)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người phụ trách tệp:** Hoàng Thị Anh Thư (MSV: `2451160830` — PM) *(Rà soát chuẩn hóa PERT: Vũ Thị Ánh — BA)*
- **Khung thời gian dự án:** `02/11/2026 – 12/01/2027` (`10 tuần 2 ngày` lịch trình; **`8 tuần` làm việc hiệu dụng**)
- **Tài liệu đầu vào đối chiếu:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` (`8 tuần` hiệu dụng; tổng `Available Hours = 289.0 giờ`; stack `React (Vite) + Bootstrap 5`, `Node.js/Express`, `MySQL`, `Gemini/OpenAI API`, `Render/Vercel`, khảo sát `50–100 phiếu`, đơn giá phân hóa `55k–70k VNĐ/giờ`)
  - `02_tuyen_bo_pham_vi.md` (In-Scope V1.0 MVP & Out-of-Scope)
  - `03_wbs_phan_ra_cong_viec.md` (18 gói công việc WBS Cấp 3 từ `1.1.1` $\rightarrow$ `6.2.1`)
  - `04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI phân công 4 thành viên)
  - `02-github-projects/02_bang_anh_xa_wbs_issues.md` (Ánh xạ 1-1 sang 18 GitHub Issues `#1`–`#18`)

---

## 1. Quy Ước Tính Toán, Công Thức PERT Và Ngưỡng Cảnh Báo

### 1.1. Công thức PERT 3 điểm và Tổng hợp phương sai
Với mỗi gói công việc WBS Cấp 3 thuộc phạm vi In-Scope (đơn vị: **giờ công / person-hours**) trong khung **`02/11/2026 – 12/01/2027`** (`8 tuần` hiệu dụng), áp dụng ước lượng 3 điểm thỏa mãn ràng buộc $0 < O_i < M_i < P_i$ và phân bố **lệch phải thực tế** ($P_i - M_i > M_i - O_i$, phản ánh rủi ro phát sinh khi lập trình AI/Web và viết NCKH):

- **`O` (Optimistic):** Giờ công trong điều kiện thuận lợi nhất (yêu cầu rõ, AI API trả JSON ổn định, không xung đột tích hợp).
- **`M` (Most Likely):** Giờ công khả dĩ nhất trong điều kiện thực tế của nhóm 4 sinh viên (căn cứ theo **Skill Matrix 8 kỹ năng** ở Tệp 01).
- **`P` (Pessimistic):** Giờ công khi gặp rủi ro kỹ thuật/tiến độ (lỗi thuật toán trùng lịch cố định, AI API timeout/vượt rate limit, `Render` cold-start, chậm thu thập 50–100 phiếu khảo sát, sửa nhiều bug sau thử nghiệm 15–20 sinh viên).

```text
E_i        = (O_i + 4*M_i + P_i) / 6         (Giờ công kỳ vọng)
sigma_i    = (P_i - O_i) / 6                 (Độ lệch chuẩn gói công việc)
V_i        = sigma_i^2 = ((P_i - O_i)/6)^2   (Phương sai gói công việc)
E_tong     = SUM(E_i)                        (Tổng hợp Bottom-Up)
sigma_tong = SQRT(SUM(V_i))                  (Hợp nhất phương sai — KHÔNG cộng tuyến tính sigma_i)
```

### 1.2. Quy tắc làm tròn, ngưỡng cảnh báo rủi ro và phạm vi
- **Quy tắc hiển thị & làm tròn:** Giữ **2 chữ số thập phân** trong bảng PERT (`E_i`, `sigma_i`, `V_i`); tính `SUM(V_i)` theo giá trị phân số chính xác trước khi khai căn $\sigma_{\text{tổng}}$. Khi đồng bộ sang trường `Estimate` của GitHub Projects (`02-github-projects/`) và bảng cân bằng tải ở Tệp 03, quy tròn về bội `0.5` giờ gần nhất — tổng sau quy tròn khớp **`250.0 giờ`** (`0.00h` sai lệch tổng, chia đều **`62.5h`/thành viên**).
- **Ngưỡng cảnh báo rủi ro (`sigma_i`):**
  - **Thấp:** $\sigma_i < 1.30$ giờ ($P_i - O_i < 8$ giờ).
  - **Trung bình:** $1.30 \le \sigma_i < 2.00$ giờ ($8 \le P_i - O_i < 12$ giờ).
  - **Trung bình–Cao:** $2.00 \le \sigma_i < 2.50$ giờ ($12 \le P_i - O_i < 15$ giờ) $\rightarrow$ Theo dõi sát theo tuần trên GitHub Projects.
  - **Cao (Bắt buộc cảnh báo):** $\sigma_i \ge 2.50$ giờ ($P_i - O_i \ge 15$ giờ) $\rightarrow$ Đưa vào Mục 6 kèm biện pháp giảm thiểu cụ thể.
- **Bao phủ 100% WBS Cấp 3 & Đủ 6 nhóm công việc ẩn:**
  1. Họp định kỳ cả nhóm & họp xử lý rủi ro/thay đổi (`1.2.1`, `1.2.2`).
  2. Thu thập, làm sạch & phân loại dữ liệu khảo sát (`2.2.1`).
  3. Tích hợp các thành phần E2E & triển khai demo (`4.3.1`).
  4. Kiểm thử, sửa lỗi *bug fixing*, đánh giá thử nghiệm & cập nhật tài liệu (`5.1.1`, `5.2.1`).
  5. Viết báo cáo NCKH tổng kết (`6.1.1`).
  6. Chuẩn bị slide, kịch bản demo & tổng duyệt bảo vệ (`6.2.1`).
- **Loại trừ Out-of-Scope:** Không ước lượng bất kỳ tính năng ngoài phạm vi V1.0 (`02_tuyen_bo_pham_vi.md` Mục 3.2: không kết nối LMS trường, không tự train/fine-tune LLM trên GPU, không app mobile native, không mạng xã hội/Gamification/thanh toán).

---

## 2. Bảng Ước Lượng PERT 3 Điểm Cho 100% Gói Công Việc WBS Cấp 3

| Mã WBS | Issue | Tên gói công việc (Cấp 3) | Phụ trách chính (`R` theo RACI / Tệp 03) | `O` (h) | `M` (h) | `P` (h) | `E` (h) | `GH Est.` | `sigma` (h) | `V = sigma^2` | Cảnh báo rủi ro | Cơ sở ước lượng (Basis of Estimates) |
| :--- | :---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| `1.1.1` | `#8` | Thống nhất đề tài và phạm vi | `hoanganhthu06`, `vungocanhs0701-debug` | 4 | 5 | 8 | **5.33** | 5.5 | 0.67 | 0.44 | Thấp | Họp chốt đề tài 1 buổi (4 TV) + biên soạn `01_tong_quan_va_muc_tieu.md` (~3 trang) & `02_tuyen_bo_pham_vi.md` (10 Deliverables). |
| `1.1.2` | `#9` | Lập kế hoạch tiến độ và phân công | `hoanganhthu06`, `HuyNguyen282` | 5 | 7 | 12 | **7.50** | 7.5 | 1.17 | 1.36 | Thấp | Xây dựng cây WBS 18 gói, từ điển WBS, ma trận RACI, lịch 10 tuần (`02/11–12/01`) & khởi tạo 18 Issues + 3 Views GitHub Projects. |
| `1.2.1` | `#10` | Họp nhóm, biên bản & họp xử lý rủi ro *(việc ẩn #1)* | `hoanganhthu06`, cả nhóm | 16 | 20 | 30 | **21.00** | 21.0 | 2.33 | 5.44 | Trung bình–Cao | **Person-hours:** 4 thành viên $\times$ ~0.5h–0.75h/buổi $\times$ 8–10 tuần họp định kỳ + viết biên bản họp & chốt việc mỗi tuần. |
| `1.2.2` | `#11` | Báo cáo tiến độ, rủi ro và kiểm soát thay đổi *(việc ẩn #1)* | `GiaHuy912`, `hoanganhthu06` | 6 | 8 | 14 | **8.67** | 8.5 | 1.33 | 1.78 | Trung bình | Rà soát bảng GitHub Projects xuyên suốt 10 tuần, lập báo cáo tiến độ định kỳ, xử lý phiếu Change Request (`CR-01`) & Risk Register. |
| `2.1.1` | `#12` | Tổng quan tài liệu và nghiên cứu liên quan | `vungocanhs0701-debug`, `hoanganhthu06` | 8 | 11 | 18 | **11.67** | 11.5 | 1.67 | 2.78 | Trung bình | Đọc, phân tích và tóm tắt tối thiểu 5–7 bài báo/nghiên cứu về cá nhân hóa học tập & thuật toán gợi ý lịch AI (~1.5–2h/tài liệu). |
| `2.1.2` | `#13` | Khảo sát giải pháp tương tự | `vungocanhs0701-debug` | 4 | 6 | 10 | **6.33** | 6.5 | 1.00 | 1.00 | Thấp | Dùng thử thực tế và lập bảng so sánh chi tiết 4 ứng dụng (Notion, Google Calendar, Todoist, app Study Planner) & khoảng trống đề tài. |
| `2.2.1` | `#14` | Thu thập & làm sạch dữ liệu khảo sát *(việc ẩn #2)* | `vungocanhs0701-debug`, `hoanganhthu06`, `GiaHuy912` | 6 | 9 | 15 | **9.50** | 9.5 | 1.50 | 2.25 | Trung bình | Thiết kế Google Forms, phát & thu thập **50–100 phiếu**, lọc phiếu nhiễu/trùng (*data cleaning*) & vẽ biểu đồ thống kê nhu cầu. |
| `2.2.2` | `#15` | Đặc tả yêu cầu chức năng và phi chức năng | `vungocanhs0701-debug`, `hoanganhthu06` | 8 | 11 | 17 | **11.50** | 11.5 | 1.50 | 2.25 | Trung bình | Chuẩn hóa SRS (~12–15 trang) cho 6 tính năng Must-Have V1.0, Use Case chi tiết, luồng AI & tiêu chí phi chức năng (`<= 10s` phản hồi). |
| `3.1.1` | `#16` | Thiết kế kiến trúc tổng thể & thử nghiệm AI API (*Spike*) | `HuyNguyen282` | 7 | 10 | 17 | **10.67** | 10.5 | 1.67 | 2.78 | Trung bình | Thiết kế kiến trúc `React – Express – MySQL – LLM API`, đặc tả 6–8 REST API, JSON Schema & chạy **4h Spike** kiểm chứng prompt AI. |
| `3.1.2` | `#17` | Thiết kế cơ sở dữ liệu | `HuyNguyen282` | 6 | 8 | 13 | **8.50** | 8.5 | 1.17 | 1.36 | Thấp | Thiết kế ERD chuẩn 3NF cho ~6–7 bảng trên **MySQL** (`User`, `Subject`, `Schedule`, `Goal`, `AIPlan`, `ProgressLog`), script SQL & dữ liệu mẫu. |
| `3.2.1` | `#18` | Thiết kế wireframe và giao diện người dùng | `vungocanhs0701-debug` | 8 | 11 | 17 | **11.50** | 11.5 | 1.50 | 2.25 | Trung bình | Thiết kế User Flow & Wireframe bằng **Figma/draw.io** cho 6–7 màn hình chính (gồm lưới lịch tuần tương tác & dashboard) + rà soát nhóm. |
| `4.1.1` | `#1` | Xây dựng API, thuật toán lập lịch & tích hợp AI | `HuyNguyen282`, `hoanganhthu06` | 24 | 34 | 58 | **36.33** | 36.5 | **5.67** | **32.11** | **Cao** | Code 6–8 API (`Auth`, `CRUD môn/TKB/mục tiêu`, `AI Suggest`, `Re-schedule`, `Progress`) trên `Node/Express + MySQL`, ràng buộc chống trùng lịch & gọi LLM API. |
| `4.2.1` | `#2` | Xây dựng giao diện React & kết nối API | `HuyNguyen282`, `hoanganhthu06`, `vungocanhs0701-debug`, `GiaHuy912` | 20 | 29 | 47 | **30.50** | 30.5 | **4.50** | **20.25** | **Cao** | Code 6–7 màn hình `React (Vite) + Bootstrap 5`, quản lý state lịch tuần kéo/sửa/xóa phiên học, Dashboard thống kê & ghép nối 6–8 API backend. |
| `4.3.1` | `#3` | Tích hợp E2E và triển khai bản demo *(việc ẩn #3)* | `GiaHuy912`, `HuyNguyen282`, `hoanganhthu06` | 8 | 12 | 25 | **13.50** | 13.5 | **2.83** | **8.03** | **Cao** | Ghép nối End-to-End FE–BE–MySQL–AI, cấu hình CORS/env, deploy lên `Render/Vercel` (trùng Tuần 9 Tết DL) & đóng gói dự phòng **XAMPP/Docker**. |
| `5.1.1` | `#4` | Lập kịch bản và thực hiện kiểm thử *(việc ẩn #4)* | `GiaHuy912` | 8 | 12 | 19 | **12.50** | 12.5 | 1.83 | 3.36 | Trung bình | Viết 25–30 Test Case cho 6 tính năng MVP, test biên ràng buộc không trùng giờ, test tốc độ phản hồi AI `<= 10s` & ghi nhận bug log. |
| `5.2.1` | `#5` | Phân tích kết quả, sửa lỗi & cập nhật tài liệu *(việc ẩn #4)* | `GiaHuy912`, `HuyNguyen282`, `hoanganhthu06`, `vungocanhs0701-debug` | 10 | 15 | 26 | **16.00** | 16.0 | **2.67** | **7.11** | **Cao** | *Bug fixing* toàn hệ thống + tổ chức thử nghiệm trên **15–20 sinh viên**, tổng hợp đánh giá mức hài lòng (`>= 80%`) & cập nhật tài liệu. |
| `6.1.1` | `#6` | Viết báo cáo tổng kết NCKH *(việc ẩn #5)* | `hoanganhthu06`, `vungocanhs0701-debug` | 12 | 17 | 25 | **17.50** | 17.5 | 2.17 | 4.69 | Trung bình–Cao | Biên soạn báo cáo khoa học hoàn chỉnh (~35–40 trang), chèn biểu đồ khảo sát/kiến trúc/thử nghiệm, chuẩn hóa trích dẫn & in 4 bản. |
| `6.2.1` | `#7` | Chuẩn bị slide, kịch bản demo và bảo vệ *(việc ẩn #6)* | `hoanganhthu06`, cả nhóm | 8 | 11 | 17 | **11.50** | 11.5 | 1.50 | 2.25 | Trung bình | Thiết kế 15–18 slide, quay/chuẩn bị kịch bản demo trực tiếp (kèm bản local dự phòng), bộ Q&A phản biện & tổng duyệt 4 thành viên. |

> **Kiểm chứng chống ước lượng hình thức & Under-estimate:** `18 / 18` gói đều thỏa $0 < O_i < M_i < P_i$ và phân bố lệch phải ($P_i - M_i > M_i - O_i$). Tổng nỗ lực cơ sở **`E = 250.00 giờ`** (trung bình **`13.89 giờ/gói`**, phù hợp quy mô App Web AI + NCKH của 4 thành viên trong 10 tuần lịch trình).

---

## 3. Tổng Hợp Bottom-Up Theo Milestone Và Quỹ Dự Phòng (Đối Chiếu `289.0 giờ` Của Tệp 01)

### 3.1. Bảng tổng hợp nỗ lực và phương sai theo từng Milestone (WBS Cấp 2)

| Mã Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` (h) | Tổng `M` (h) | Tổng `P` (h) | Tổng `E` (h) | Tổng `GH Est.` | Tổng phương sai $\sum V_i$ | $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ (h) | Tỷ trọng `E` | Nhận xét rủi ro |
| :---: | :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: | :--- |
| `1` | GĐ1 – Quản lý dự án (`1.1`, `1.2`) | 4 | 31 | 40 | 64 | **42.50** | 42.5 | 9.03 | **3.00** | 17.0% | TB; tập trung ở họp định kỳ 10 tuần & CR (`1.2.1`, `1.2.2`). |
| `2` | GĐ2 – Nghiên cứu & phân tích (`2.1`, `2.2`) | 4 | 26 | 37 | 60 | **39.00** | 39.0 | 8.28 | **2.88** | 15.6% | TB; phụ thuộc tiến độ 50–100 phiếu khảo sát & chốt SRS. |
| `3` | GĐ3 – Thiết kế (`3.1`, `3.2`) | 3 | 21 | 29 | 47 | **30.67** | 30.5 | 6.39 | **2.53** | 12.3% | TB; gồm Spike AI API (`3.1.1`), ERD 3NF & Wireframe. |
| `4` | GĐ4 – Xây dựng Prototype (`4.1`–`4.3`) | 3 | 52 | 75 | 130 | **80.33** | 80.5 | 60.39 | **7.77** | **32.1%** | **Cao nhất** (chiếm **`59.5%`** tổng phương sai toàn dự án). |
| `5` | GĐ5 – Kiểm thử & đánh giá (`5.1`, `5.2`) | 2 | 18 | 27 | 45 | **28.50** | 28.5 | 10.47 | **3.24** | 11.4% | TB–Cao do phụ thuộc số lỗi tích hợp & phản hồi 15–20 SV. |
| `6` | GĐ6 – Báo cáo & bàn giao (`6.1`, `6.2`) | 2 | 20 | 28 | 42 | **29.00** | 29.0 | 6.94 | **2.64** | 11.6% | TB–Cao; cần bắt đầu viết cuốn chiếu sớm từ Tuần 9–10. |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **18** | **168** | **236** | **388** | **250.00** | **250.0** | **101.50** *(chính xác)* | **10.07** | **100.0%** | $\sigma_{\text{tổng}} = \sqrt{101.50} \approx \mathbf{10.07\text{ giờ}}$ |
| **Dự phòng** | **Contingency Reserve (`15%` tổng `E`)** | — | — | — | — | **37.50** | — | — | — | *+15.0%* | **Căn cứ chọn `15%`:** GĐ4 có rủi ro tích hợp AI/ràng buộc lịch ($\sigma_4 = 7.77\text{h}$) nhưng dùng stack quen thuộc và không tự train LLM; chọn mức giữa khung `10%–20%` ($\approx 3.7\sigma_{\text{tổng}}$). |
| **Tổng kế hoạch** | **Baseline + Dự phòng (`250.00 + 37.50`)** | **18** | — | — | — | **287.50** | — | — | — | — | Nằm gọn trong quỹ **`289.00 giờ`** (`Available Hours`), còn đệm **`1.50 giờ`**. |

*(Ghi chú kiểm chứng: $\sum V_i$ theo giá trị phân số chính xác là $3654/36 = 101.50 \implies \sigma_{\text{tổng}} = \sqrt{101.50} \approx 10.07\text{ giờ}$.)*

### 3.2. Tổng hợp giờ công `E` sơ bộ theo thành viên (Đầu vào trước cân bằng tải cho Tệp 03)

*(Quy tròn theo bội `0.5h` khớp trực tiếp với `03_danh_gia_va_can_bang_nguon_luc.md` Mục 1.2 trước khi điều chuyển tải)*:

| STT | Thành viên | Vai trò chính | `Available Hours` *(Tệp 01)* | Tổng `E` sơ bộ chưa cân bằng | `Utilization (%)` sơ bộ | Ghi chú chuyển sang Tệp 03 |
| :-: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | **Hoàng Thị Anh Thư** | PM | 72.0 giờ | **34.5 giờ** | **47.9%** | Dư tải (`< 60%`) — nhận san tải ở Tệp 03 lên **`62.5h` (`86.8%`)**. |
| 2 | **Vũ Thị Ánh** | BA | 72.0 giờ | **63.0 giờ** | **87.5%** | Sát cận biên — điều chỉnh nhẹ ở Tệp 03 về **`62.5h` (`86.8%`)**. |
| 3 | **Hoàng Lã Gia Huy** | Risk & QA | 73.0 giờ | **45.5 giờ** | **62.3%** | Còn dư tải — nhận thêm kiểm thử/deploy/dữ liệu ở Tệp 03 lên **`62.5h` (`85.6%`)**. |
| 4 | **Nguyễn Quang Huy** | Planner/Dev | 72.0 giờ | **107.0 giờ** | **148.6%** | **Quá tải nặng (`> 100%`, vượt `+35.0h`)** — giảm tải ở Tệp 03 xuống **`62.5h` (`86.8%`)**. |
| | **Tổng toàn nhóm** | **4 thành viên** | **289.0 giờ** | **250.0 giờ** | **86.5%** | Quỹ giờ đủ; sau cân bằng tải Tệp 03, **4/4 làm bằng nhau `62.5h` (`Max–Min = 1.2%`)**. |

---

## 4. Ước Lượng Tài Nguyên Phi Nhân Sự Và Dự Toán Ngân Sách (Đồng Bộ Tệp 01)

### 4.1. Tài nguyên phi nhân sự (Khớp Mục 5 của Tệp 01)

| Nhóm RBS | Hạng mục tài nguyên | Quy mô / Thông số ước lượng theo Tệp 01 | Thời gian sử dụng | Dự phòng & Ràng buộc |
| :--- | :--- | :--- | :--- | :--- |
| **2. Hạ tầng & Thiết bị** | Máy tính cá nhân (04 TV) | Laptop Windows 10/11, tối thiểu Core i5, RAM 8 GB, không GPU rời | `02/11/2026 – 12/01/2027` | Chạy demo bảo vệ trên laptop cấu hình cao nhất của nhóm. |
| **2. Hạ tầng & Thiết bị** | Hosting & CSDL Demo | **Render** (BE Free ~512 MB RAM, có *cold start*) + **Vercel** (FE) + **MySQL** cục bộ/cloud | Tuần 6–11 | Warm-up trước demo 10 phút; dự phòng **XAMPP/Docker** local & gói Starter `180.000 VNĐ`. |
| **3. Phần mềm & Công cụ** | Quản lý, Code & Thiết kế | **GitHub, GitHub Projects, VS Code** (4 tài khoản), **Figma** (tối đa 3 tệp Free), **Google Drive** | Xuyên suốt 10 tuần | Hết hạn mức 3 tệp Figma chuyển sang **draw.io**. |
| **3. Dịch vụ AI & Stack** | Stack kỹ thuật & LLM API | **React (Vite) + Bootstrap 5**, **Node.js/Express**, **MySQL**, **Google Gemini / OpenAI API** | Tuần 3–10 | Cache prompt mẫu, kiểm soát payload JSON, dự phòng nạp credit `200.000 VNĐ` + fallback cục bộ. |
| **3. Dữ liệu** | Khảo sát & Dữ liệu mẫu | **50–100 phiếu** khảo sát Google Forms + **15–20** lượt SV dùng thử + dữ liệu mẫu `< 100 MB` | Tuần 2–3 & Tuần 10 | Nếu chưa đủ 50 phiếu đúng hạn, bổ sung kịch bản TKB mẫu tự sinh hợp lệ. |

### 4.2. Dự toán ngân sách chi tiết (Đồng bộ Mục 6 Tệp 01)

| Khoản mục | Cơ sở tính & Đơn giá *(theo Tệp 01)* | Thành tiền (VNĐ) | Ghi chú |
| :--- | :--- | :---: | :--- |
| **1. Chi phí trực tiếp & Dự phòng kỹ thuật** | | **680.000** | *Thực chi tối thiểu chắc chắn: `200.000 VNĐ`* |
| - In báo cáo nộp & bảo vệ | `4 bản × 50.000 VNĐ/bản` | 200.000 | Khoản thực chi bắt buộc của nhóm (`50k/SV`). |
| - Dự phòng API AI (LLM Token) | Dự phòng vượt Free Tier Gemini/OpenAI khi test diện rộng & bảo vệ | 200.000 | Không chi nếu dùng hết trong hạn mức miễn phí. |
| - Dự phòng Hosting Demo | Gói Render Starter 1 tháng nếu cần loại bỏ *cold start* khi bảo vệ | 180.000 | Ưu tiên Free Tier + dự phòng XAMPP/Docker local. |
| - Hỗ trợ khảo sát & thử nghiệm 15–20 SV | In tài liệu hướng dẫn test / hỗ trợ nhỏ khi đánh giá thực tế | 100.000 | Không chi nếu triển khai khảo sát 100% online. |
| **2. Nhân công quy đổi giả định** *(thực hành dự toán)* | Đơn giá phân hóa theo vai trò (`55k–70k/giờ`), tính theo tải **sau cân bằng đều (`62.5h`/người)** | **15.625.000** | *(Trước cân bằng tải: `16.015.000 VNĐ`)* |
| - Hoàng Thị Anh Thư (PM) | `62.5 giờ × 65.000 VNĐ/giờ` *(trước cân bằng: `34.5h` = `2.242.500`)* | 4.062.500 | |
| - Vũ Thị Ánh (BA) | `62.5 giờ × 60.000 VNĐ/giờ` *(trước cân bằng: `63.0h` = `3.780.000`)* | 3.750.000 | |
| - Hoàng Lã Gia Huy (Risk & QA) | `62.5 giờ × 55.000 VNĐ/giờ` *(trước cân bằng: `45.5h` = `2.502.500`)* | 3.437.500 | |
| - Nguyễn Quang Huy (Planner/Dev) | `62.5 giờ × 70.000 VNĐ/giờ` *(trước cân bằng: `107.0h` = `7.490.000`)* | 4.375.000 | |
| **3. Dự phòng rủi ro (`15%` nhân công quy đổi)** | `15% × 15.625.000 VNĐ` *(tương ứng `37.50 giờ` dự phòng)* | **2.343.750** | Tách riêng dòng dự phòng rủi ro theo đúng Tệp 01. |
| **TỔNG DỰ TOÁN DỰ ÁN (`1 + 2 + 3`)** | **Thực chi SV: `200.000 – 680.000 VNĐ`** | **18.648.750** | Nhân công quy đổi chỉ phục vụ thực hành lập dự toán CNTT. |

---

## 5. Phân Tích Khoảng Tin Cậy Thống Kê Và Xác Suất Hoàn Thành ($Z$-Score)

### 5.1. Khoảng tin cậy thống kê toàn dự án ($E_{\text{tổng}} = 250.00\text{h}$, $\sigma_{\text{tổng}} = 10.07\text{h}$)

| Mức tin cậy | Công thức | Khoảng nỗ lực (giờ) | Đối chiếu quỹ giờ khả dụng (`Available Hours = 289.00h`) | Kết luận khả thi |
| :---: | :--- | :---: | :--- | :--- |
| **`68.26%`** | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | **`[239.93, 260.07]`** | Cận trên `260.07h` $<$ `289.00h` *(dư `28.93h`)* | **Đạt — An toàn cao** |
| **`95.45%`** | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | **`[229.85, 270.15]`** | Cận trên `270.15h` $<$ `289.00h` *(dư `18.85h`)* | **Đạt — An toàn cao** |
| **`99.73%`** | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | **`[219.78, 280.22]`** | Cận trên `280.22h` $<$ `287.50h` (có dự phòng) $<$ `289.00h` | **Đạt — Khả thi cả trường hợp $3\sigma$** |

### 5.2. Phân tích xác suất hoàn thành theo Đường găng (Critical Path) và Mục tiêu ngân sách giờ

- **Chuỗi đường găng (Critical Path — 13 gói phụ thuộc nối tiếp từ `02_bang_anh_xa_wbs_issues.md`):**
  `1.1.1 (#8)` $\rightarrow$ `2.1.1 (#12)` $\rightarrow$ `2.1.2 (#13)` $\rightarrow$ `2.2.1 (#14)` $\rightarrow$ `2.2.2 (#15)` $\rightarrow$ `3.1.1 (#16)` $\rightarrow$ `3.1.2 (#17)` $\rightarrow$ `4.1.1 (#1)` $\rightarrow$ `4.3.1 (#3)` $\rightarrow$ `5.1.1 (#4)` $\rightarrow$ `5.2.1 (#5)` $\rightarrow$ `6.1.1 (#6)` $\rightarrow$ `6.2.1 (#7)`
- **Thông số đường găng:**
  - Tổng nỗ lực kỳ vọng đường găng: $E_{CP} = \sum_{i \in CP} E_i = \mathbf{170.83\text{ giờ}}$
  - Tổng phương sai đường găng: $\sum_{i \in CP} V_i = \mathbf{70.42}$ $\implies$ $\sigma_{CP} = \sqrt{70.42} \approx \mathbf{8.39\text{ giờ}}$
- **Tính chỉ số chuẩn hóa $Z$:**
  1. **Toàn dự án ở ngưỡng mục tiêu kiểm soát $T_{\text{mục tiêu}} = 270.00\text{h}$** *(tức `Baseline + 8.0%` đệm trước khi đụng quỹ dự phòng tối đa `289.00h`)*:
     $$Z_{\text{mục tiêu}} = \frac{270.00 - 250.00}{10.07} = \frac{20.00}{10.07} \approx \mathbf{1.99} \implies P(X \le 270.00) \approx \mathbf{97.67\%}$$
     *(Nếu tính trên toàn bộ quỹ khả dụng `T = 289.00h`, dự án còn `39.00h` đệm cho 15% dự phòng rủi ro.)*
  2. **Đường găng với ngưỡng mục tiêu $T_{CP} = 188.00\text{h}$** *(mức đệm ~10.0% trên chuỗi công việc găng)*:
     $$Z_{CP} = \frac{188.00 - 170.83}{8.39} = \frac{17.17}{8.39} \approx \mathbf{2.05} \implies P(X_{CP} \le 188.00) \approx \mathbf{97.98\%}$$

---

## 6. Danh Sách Các Gói Rủi Ro Cao ($\sigma$ Lớn) Và Biện Pháp Giảm Thiểu

Các gói có biên độ bất định $\sigma_i \ge 2.00\text{h}$ ($P_i - O_i \ge 12\text{h}$), đặc biệt **03 gói mức Cao** ($\sigma_i \ge 2.50\text{h}$) cần giám sát chặt trên GitHub Projects:

| Mã WBS | Issue | `P - O` (h) | `sigma` (h) | Mức cảnh báo | Nguyên nhân bất định chính | Biện pháp kiểm soát / Giảm thiểu |
| :--- | :---: | ---: | ---: | :---: | :--- | :--- |
| `4.1.1` | `#1` | 34 | **5.67** | **Cao** | Lần đầu thiết kế thuật toán phân bổ lịch + kiểm tra không trùng TKB và xử lý JSON từ LLM API; Quang Huy là người duy nhất `3/5` AI & `4/5` BE. | Chạy **4h Spike** ở `3.1.1` (`10.5h`); áp dụng **Rule-based Constraint Check** ở Backend và giao **Anh Thư (`10.0h` Auth/CRUD BE)** + **Gia Huy (`4.5h` test API)** để Quang Huy tập trung `22.0h` vào lõi AI & lịch. |
| `4.2.1` | `#2` | 27 | **4.50** | **Cao** | Màn hình lưới lịch tuần tương tác kéo/sửa/xóa trên `React (Vite) + Bootstrap 5`; dễ lỗi đồng bộ state khi nối 6–8 API. | Chốt sớm Wireframe (`3.2.1`) trước Tuần 7; tách **Anh Thư (`10.5h`)** & **Vũ Ánh (`8.5h`)** dựng các màn hình/component tĩnh, **Gia Huy (`4.5h`)** kiểm tra form validation, **Quang Huy (`7.0h`)** ghép state & API. |
| `4.3.1` | `#3` | 17 | **2.83** | **Cao** | Gói miễn phí `Render` (512 MB RAM) bị *cold start* 30–50s và thời gian deploy rơi vào Tuần 9 (Tết Dương lịch). | Gia Huy chủ trì (`9.0h`), warm-up server trước demo 10 phút, chuẩn bị bản local **XAMPP/Docker** và trích sẵn `180.000 VNĐ` dự phòng gói Starter 1 tháng. |
| `5.2.1` | `#5` | 16 | **2.67** | **Cao** | Thời gian *bug fixing* phụ thuộc số lỗi tích hợp và tốc độ phản hồi khi tổ chức cho **15–20 sinh viên** thử nghiệm thực tế. | Bố trí **Quang Huy giữ `4.0h` sửa lỗi lõi**, **Gia Huy (`8.5h`)** re-test & tổ chức đánh giá 15–20 SV, **Anh Thư (`2.0h`)** & **Vũ Ánh (`1.5h`)** cập nhật tài liệu. |
| `1.2.1` | `#10` | 14 | 2.33 | Trung bình–Cao | Lịch họp trải dài 10 tuần (`02/11–12/01`), trùng Tuần 5 thi giữa kỳ và Tuần 9 nghỉ Tết Dương lịch. | Chốt lịch họp cố định 30–45 phút/tuần qua Google Meet, có sẵn mẫu biên bản nhanh. |
| `6.1.1` | `#6` | 13 | 2.17 | Trung bình–Cao | Khối lượng tổng hợp ~35–40 trang báo cáo NCKH, biểu đồ khảo sát/kiểm thử và in ấn 4 bản sát hạn `12/01/2027`. | Mở khung báo cáo sớm từ `04/01`, chia **Anh Thư (`8.5h`)**, **Gia Huy (`5.5h` viết chương Kiểm thử/Rủi ro)** và **Vũ Ánh (`3.5h`)** viết cuốn chiếu. |

---

## 7. Checklist Tự Kiểm Tra Báo Cáo PERT (`P01–P10`)

- [x] **`P01`.** Bao phủ 100% gói WBS Cấp 3 In-Scope (`18 / 18` gói từ `1.1.1` $\rightarrow$ `6.2.1`), khớp 1-1 với GitHub Issues `#1`–`#18`; không đưa Out-of-Scope vào bảng.
- [x] **`P02`.** Đã bao gồm đủ **6 nhóm công việc ẩn** theo đúng đơn vị *person-hours* (`1.2.1`, `1.2.2`, `2.2.1`, `4.3.1`, `5.1.1`, `5.2.1`, `6.1.1`, `6.2.1`).
- [x] **`P03`.** 100% dòng thỏa mãn $0 < O < M < P$ và phân bố lệch phải ($P - M > M - O$); không nén số liệu phi thực tế.
- [x] **`P04`.** 100% dòng tính đúng $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $V = \sigma^2$ với 2 chữ số thập phân.
- [x] **`P05`.** 100% dòng có `Basis of Estimates` định lượng cụ thể phù hợp quy mô App Web AI + NCKH (`E = 250.00h`, trung bình `13.89h/gói`).
- [x] **`P06`.** Có bảng tổng hợp Bottom-Up theo đủ 6 Milestone và cấp toàn dự án khớp số học (`42.50 + 39.00 + 30.67 + 80.33 + 28.50 + 29.00 = 250.00h`).
- [x] **`P07`.** Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum V_i} = \sqrt{101.50} \approx 10.07\text{h}$.
- [x] **`P08`.** Tách riêng dòng `Contingency Reserve = 15%` (`37.50h` / `2.343.750 VNĐ`) và giải thích rõ căn cứ chọn tỷ lệ `15%`.
- [x] **`P09`.** Gắn cờ cảnh báo đầy đủ (tô đậm **Cao** cho 4 gói $\sigma \ge 2.50\text{h}$) và lập bảng biện pháp giảm thiểu ở Mục 6.
- [x] **`P10`.** Giá trị `GH Est.` sau quy tròn bội `0.5h` (`250.0h`) khớp 100% với cột `Estimate` tại `02-github-projects/02_bang_anh_xa_wbs_issues.md` và bảng phân công đều `62.5h`/người tại `03_danh_gia_va_can_bang_nguon_luc.md`.
