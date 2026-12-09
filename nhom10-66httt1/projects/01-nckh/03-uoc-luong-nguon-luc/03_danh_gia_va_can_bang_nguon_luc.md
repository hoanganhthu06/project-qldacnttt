# 03. ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN (RESOURCE ASSESSMENT & LEVELING)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người biên soạn:** Vũ Thị Ánh (MSV: `2451160748` — Thành viên / BA)
- **Tài liệu đầu vào & đối chiếu:** `danhsachnhom.md`, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`

> **Lưu ý đồng bộ liên tài liệu:** Tại thời điểm biên soạn, thư mục `02-github-projects/` (Task 02) và các tệp `01_co_cau_va_nang_luc_nguon_luc.md`, `02_bang_uoc_luong_pert_wbs.md` đang được các thành viên hoàn thiện song song. Tệp này sử dụng bộ thông số cơ sở nhất quán 100% với **18 gói công việc WBS (`1.1.1` $\rightarrow$ `6.2.1`)**, **khung thời gian 12 tuần** và **ma trận RACI** ở Task 01 để làm chuẩn đối chiếu và đồng bộ chung cho cả nhóm.

---

## 1. Đánh Giá Cân Bằng Tải Và Mức Độ Sử Dụng Nhân Lực (Capacity vs. Demand)

### 1.1. Quỹ giờ khả dụng thực tế (Capacity) của 4 thành viên trong 12 tuần

Áp dụng công thức chuẩn của Nhiệm vụ 03 với hệ số hiệu suất thực tế **`Focus Factor = 0.75`** (đã trừ lịch học chính khóa các môn song song trong học kỳ, lịch thi giữa/cuối kỳ và sinh hoạt cá nhân):

$$\text{Available Hours} = (\text{Số tuần thực hiện}) \times (\text{Số giờ rảnh/tuần}) \times \text{Focus Factor}$$

| Mã TV | Họ và Tên | Vai trò chính | Số tuần | Giờ rảnh / tuần *(sau khi trừ lịch học/thi)* | `Focus Factor` | Quỹ giờ khả dụng (`Available Hours`) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **TV1** | **Hoàng Thị Anh Thư** | Nhóm trưởng (PM) | 12 | 10 giờ/tuần | 0.75 | **90.0 giờ** |
| **TV2** | **Vũ Thị Ánh** | Thành viên (BA) | 12 | 11 giờ/tuần | 0.75 | **99.0 giờ** |
| **TV3** | **Nguyễn Quang Huy** | Thành viên (Planner/Dev) | 12 | 12 giờ/tuần | 0.75 | **108.0 giờ** |
| **TV4** | **Hoàng Lã Gia Huy** | Thành viên (Risk & QA) | 12 | 10 giờ/tuần | 0.75 | **90.0 giờ** |
| | **Tổng toàn nhóm** | **04 thành viên** | **12** | **43 giờ/tuần** | **0.75** | **387.0 giờ** |

---

### 1.2. Phân tích nhu cầu giờ công kỳ vọng `E` theo 18 gói WBS (Trước cân bằng tải)

Dựa trên phân công trách nhiệm `A/R` và `R` trong ma trận RACI (`04_raci_va_kiem_soat_pham_vi.md`), tổng giờ công kỳ vọng `E` (ước lượng PERT cho 18 gói WBS In-Scope, đã bao gồm họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp, kiểm thử, sửa lỗi, viết báo cáo và làm slide) là **324.0 giờ** *(chưa tính quỹ dự phòng rủi ro 15% = 48.6 giờ để dự phòng riêng)*:

| Mã WBS | Gói công việc | Anh Thư (PM) | Vũ Thị Ánh (BA) | Quang Huy (Dev) | Gia Huy (QA) | Tổng `E` gói (giờ) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| `1.1.1` | Thống nhất đề tài và phạm vi | 6.0 | 8.0 | — | — | **14.0** |
| `1.1.2` | Lập kế hoạch tiến độ và phân công | 3.0 | — | 10.0 | — | **13.0** |
| `1.2.1` | Họp nhóm và biên bản *(12 tuần)* | 12.0 | — | — | 4.0 | **16.0** |
| `1.2.2` | Báo cáo tiến độ và kiểm soát thay đổi | 4.0 | — | — | 12.0 | **16.0** |
| `2.1.1` | Tổng quan tài liệu và nghiên cứu liên quan | — | 12.0 | 8.0 | — | **20.0** |
| `2.1.2` | Khảo sát giải pháp tương tự | — | 10.0 | — | — | **10.0** |
| `2.2.1` | Thu thập yêu cầu người dùng *(khảo sát $\ge$ 30 SV)* | — | 14.0 | — | — | **14.0** |
| `2.2.2` | Đặc tả yêu cầu chức năng và phi chức năng (SRS) | 3.0 | 14.0 | — | — | **17.0** |
| `3.1.1` | Thiết kế kiến trúc tổng thể | — | — | 14.0 | — | **14.0** |
| `3.1.2` | Thiết kế cơ sở dữ liệu (ERD, SQL) | — | — | 14.0 | — | **14.0** |
| `3.2.1` | Thiết kế wireframe và giao diện người dùng | — | 16.0 | — | — | **16.0** |
| `4.1.1` | Xây dựng API và xử lý nghiệp vụ AI | — | — | 30.0 | — | **30.0** |
| `4.2.1` | Xây dựng giao diện và kết nối API | — | — | 24.0 | 6.0 | **30.0** |
| `4.3.1` | Tích hợp và triển khai bản demo | 3.0 | — | 10.0 | 6.0 | **19.0** |
| `5.1.1` | Lập kịch bản và thực hiện kiểm thử | — | — | — | 16.0 | **16.0** |
| `5.2.1` | Phân tích kết quả, sửa lỗi và hoàn thiện | — | — | 10.0 | 10.0 | **20.0** |
| `6.1.1` | Viết báo cáo tổng kết đề tài NCKH | 14.0 | 8.0 | — | — | **22.0** |
| `6.2.1` | Chuẩn bị slide và thuyết trình | 7.0 | 5.0 | 6.0 | 5.0 | **23.0** |
| | **Tổng giờ ước lượng `E` được giao (Demand)** | **52.0** | **87.0** | **126.0** | **59.0** | **324.0** |

---

### 1.3. Đối chiếu `Utilization (%)` trước điều chỉnh và phát hiện điểm mất cân bằng

$$\text{Utilization (\%)} = \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$

| Thành viên | `Available Hours` | Demand trước ĐC (`E`) | `Utilization (%)` | Phân loại trạng thái | Vấn đề phát hiện |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **Hoàng Thị Anh Thư (PM)** | 90.0 giờ | 52.0 giờ | **57.78%** | **Dư tải (`< 60%`)** | Chưa tận dụng hết quỹ giờ hỗ trợ nghiên cứu & tổng hợp. |
| **Vũ Thị Ánh (BA)** | 99.0 giờ | 87.0 giờ | **87.88%** | **Cận biên (`86%–100%`)** | Tập trung dồn ở Giai đoạn 2 (`2.1–2.2`) và Giai đoạn 6 (`6.1`). |
| **Nguyễn Quang Huy (Dev)** | 108.0 giờ | 126.0 giờ | **116.67%** | **Quá tải (`> 100%`)** | **Vượt ngưỡng +18.0 giờ** do ôm trọn Thiết kế + Backend AI + phần lớn Frontend. |
| **Hoàng Lã Gia Huy (QA)** | 90.0 giờ | 59.0 giờ | **65.56%** | **Tối ưu (`60%–85%`)** | Gần ngưỡng dưới; còn dư địa (~16–20 giờ) ở Giai đoạn 3–4 để hỗ trợ Frontend/tích hợp. |
| **Toàn nhóm** | **387.0 giờ** | **324.0 giờ** | **83.72%** | Chênh lệch Max–Min: **58.89%** | **Không đạt chuẩn C10** (có người `> 100%`, chênh lệch vượt `20%`). |

---

### 1.4. Giải pháp cân bằng nguồn lực (Resource Leveling & Smoothing)

Để giải quyết triệt để tình trạng quá tải của **Nguyễn Quang Huy (`116.67%`)**, cận biên của **Vũ Thị Ánh (`87.88%`)** và dư tải của **Hoàng Thị Anh Thư (`57.78%`)**, nhóm áp dụng kết hợp **Resource Smoothing** (điều chuyển khối lượng công việc hợp lý theo đúng vai trò RACI) và **Resource Leveling** (giãn tiến độ tuần cho các gói song song):

#### A. Điều chuyển khối lượng công việc (Resource Smoothing)

| STT | Gói WBS | Điều chuyển từ | Chuyển sang | Số giờ (`E`) | Lý do chuyên môn & tính hợp lệ với RACI (`04`) |
| :-: | :---: | :--- | :--- | :---: | :--- |
| 1 | `2.1.1` | Quang Huy | **Anh Thư** | **8.0 giờ** | Anh Thư đang dư tải (`57.78%`), đảm nhận đọc/tóm tắt bài báo học thuật; Quang Huy chuyển sang vai trò tham vấn (`C`) phần thuật toán AI. |
| 2 | `1.1.2` | Quang Huy | **Anh Thư** | **7.0 giờ** | PM phối hợp trực tiếp lập bảng tiến độ hành chính, phân công tuần và chuẩn hóa biểu mẫu dự toán cùng Planner. |
| 3 | `2.2.1`, `6.1.1` | Vũ Thị Ánh | **Anh Thư** | **8.0 giờ** | Anh Thư hỗ trợ thu thập/làm sạch dữ liệu phiếu khảo sát SV (`4.0h`) và biên tập báo cáo tổng kết (`4.0h`) để giảm tải cận biên cho BA. |
| 4 | `3.1.2` | Quang Huy | **Vũ Thị Ánh** | **4.0 giờ** | BA phối hợp chuẩn hóa mô tả thực thể nghiệp vụ và ràng buộc dữ liệu cho ERD (`3.1.2`) trước khi Dev viết script SQL. |
| 5 | `4.2.1` | Quang Huy | **Gia Huy** | **12.0 giờ** | Theo RACI `04`, Gia Huy đã là `R` đồng thực hiện ở `4.2.1`; giao thêm các màn hình tĩnh/component Frontend theo Wireframe của BA. |
| 6 | `4.3.1` | Quang Huy | **Gia Huy** | **4.0 giờ** | Gia Huy đảm nhận thêm phần chuẩn bị môi trường chạy thử nghiệm demo và kiểm tra luồng End-to-End trước khi nghiệm thu. |

#### B. Giãn tiến độ theo từng Milestone (Resource Leveling theo 12 tuần)

| Giai đoạn / Milestone | Khung tuần | Tổng `E` (giờ) | Phân bổ trung bình/tuần & Biện pháp giãn tải |
| :--- | :---: | :---: | :--- |
| **MS1: Khởi động & Kế hoạch** (`1.1–1.2`) | Tuần 1–2 *(xuyên suốt)* | 59.0 giờ | Khối `1.1` (27h) tập trung Tuần 1–2; khối `1.2` (32h) rải đều **~2.7h/tuần** xuyên suốt 12 tuần (`1.2.1` họp tuần, `1.2.2` theo dõi tiến độ). |
| **MS2: Nghiên cứu & Phân tích** (`2.1–2.2`) | Tuần 2–4 | 61.0 giờ | Anh Thư + Vũ Ánh chia đôi khảo sát tài liệu (`2.1.1`) và khảo sát 30+ SV (`2.2.1`), tránh dồn hết vào Tuần 4. |
| **MS3: Thiết kế Hệ thống & UI** (`3.1–3.2`) | Tuần 4–6 | 44.0 giờ | Song song hóa: Vũ Ánh vẽ Wireframe (`3.2.1`), Quang Huy thiết kế kiến trúc (`3.1.1`), cùng chốt ERD (`3.1.2`). |
| **MS4: Xây dựng Prototype** (`4.1–4.3`) | Tuần 6–9 | 79.0 giờ | Tách 2 luồng song song: Quang Huy tập trung Backend + AI API (`4.1.1`), Gia Huy dựng UI component (`4.2.1`) rồi ghép tích hợp (`4.3.1`) ở Tuần 9. |
| **MS5: Kiểm thử & Đánh giá** (`5.1–5.2`) | Tuần 9–11 | 36.0 giờ | Gia Huy chạy Test Case (`5.1.1`) theo cuốn chiếu ngay sau khi từng module xong; Quang Huy sửa lỗi (`5.2.1`) ở Tuần 10–11. |
| **MS6: Báo cáo & Bảo vệ** (`6.1–6.2`) | Tuần 11–12 | 45.0 giờ | Anh Thư khởi tạo khung báo cáo từ Tuần 10 (`6.1.1`); Tuần 12 cả 4 người tổng duyệt Slide & chạy thử kịch bản demo (`6.2.1`). |

---

### 1.5. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

| Thành viên | `Available Hours` | Trước ĐC (`E`) | `Util %` Trước | Trạng thái Trước | Sau ĐC (`E`) | `Util %` Sau | Trạng thái Sau |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: | :--- |
| **Hoàng Thị Anh Thư (PM)** | 90.0 giờ | 52.0 giờ | 57.78% | Dư tải | **75.0 giờ** | **83.33%** | **Tối ưu (`60%–85%`)** |
| **Vũ Thị Ánh (BA)** | 99.0 giờ | 87.0 giờ | 87.88% | Cận biên | **83.0 giờ** | **83.84%** | **Tối ưu (`60%–85%`)** |
| **Nguyễn Quang Huy (Dev)** | 108.0 giờ | 126.0 giờ | 116.67% | Quá tải | **91.0 giờ** | **84.26%** | **Tối ưu (`60%–85%`)** |
| **Hoàng Lã Gia Huy (QA)** | 90.0 giờ | 59.0 giờ | 65.56% | Tối ưu | **75.0 giờ** | **83.33%** | **Tối ưu (`60%–85%`)** |
| **Tổng / Chỉ số cân bằng** | **387.0 giờ** | **324.0 giờ** | **Max–Min: 58.89%** | **Chưa đạt** | **324.0 giờ** | **Max–Min: 0.93%** | **Đạt chuẩn (`<= 20%`)** |

> **Kết luận Trục 1:** Sau cân bằng tải, **0/4 thành viên bị quá tải**, toàn bộ 4 thành viên đều nằm gọn trong vùng **Tối ưu (`83.33% – 84.26%`)**, chênh lệch cao nhất – thấp nhất giảm từ **58.89%** xuống còn **0.93%** (đạt tiêu chí `C10`). Toàn nhóm vẫn giữ nguyên vùng đệm an toàn **63.0 giờ** (chưa tính 15% Contingency Reserve) để hấp thụ rủi ro phát sinh.

---

## 2. Đánh Giá Khoảng Trống Kỹ Năng (Skill Gap) Và Điểm Nghẽn Đơn Điểm (SPOF)

### 2.1. Ma trận năng lực kỹ năng (Skill Matrix — Thang điểm 1–5)

*Quy ước thang điểm: `1` = Chưa biết / Mới làm quen; `2` = Cơ bản (cần hướng dẫn); `3` = Làm được độc lập; `4` = Thành thạo tốt; `5` = Rất thành thạo, hỗ trợ được người khác.*

| Mã KN | Nhóm kỹ năng cốt lõi của đề tài NCKH | Mức yêu cầu gói WBS | Anh Thư (PM) | Vũ Thị Ánh (BA) | Quang Huy (Dev) | Gia Huy (QA) | Nhận xét độ phủ |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **K1** | Quản lý dự án, WBS, Git/GitHub & Điều phối | `3.5` | **4** | 3 | 3 | 3 | Đạt chuẩn, không thiếu hụt |
| **K2** | Phân tích nghiệp vụ (BA), Khảo sát & SRS | `3.5` | 3 | **4** | 2 | 3 | Đạt chuẩn, có dự phòng |
| **K3** | Thiết kế UI/UX & Wireframe (Figma/Draw.io) | `3.5` | 2 | **4** | 2 | 2 | **Nguy cơ SPOF tại Vũ Ánh** |
| **K4** | Thiết kế Kiến trúc hệ thống & CSDL (ERD/SQL) | `4.0` | 2 | 3 | **4** | 2 | Đạt, cần BA hỗ trợ nghiệp vụ |
| **K5** | Lập trình Backend API & Prompt/AI LLM Scheduling | `4.0` | 1 | 1 | **3** | 2 | **Skill Gap + SPOF tại Quang Huy** |
| **K6** | Lập trình Frontend Web & Kết nối REST API | `3.5` | 2 | 2 | **4** | **3** | Đạt sau khi Gia Huy ghép cặp |
| **K7** | Kiểm thử QA, Quản trị rủi ro & Báo cáo NCKH | `3.5` | **4** | 3 | 2 | **4** | Đạt chuẩn, phủ đều 2 người |

### 2.2. Nhận diện Skill Gap & Single Point of Failure (SPOF) và Biện pháp khắc phục

| Loại rủi ro | Vị trí WBS ảnh hưởng | Mô tả chi tiết khoảng trống / điểm nghẽn | Biện pháp khắc phục bắt buộc |
| :--- | :--- | :--- | :--- |
| **Skill Gap #1** | `4.1.1` *(API & Logic AI)* | Mức yêu cầu kỹ năng tích hợp LLM API, ép cấu trúc JSON đầu ra ổn định và thuật toán kiểm tra không trùng lịch cố định đạt mức **4/5**, trong khi năng lực hiện tại ở mức **3/5** (thời gian phản hồi cần `<= 10 giây`). | - Dành **6–8 giờ nghiên cứu mẫu (Spike)** lồng trong Tuần 4–5 (`3.1.1`) để thử nghiệm Prompt Engineering + JSON Schema Validation.<br>- Áp dụng cơ chế **Rule-based Fallback** (kiểm tra trùng lịch bằng code Backend thay vì giao hoàn toàn cho LLM). |
| **Skill Gap #2** | `5.1.1`, `4.2.1` | Gia Huy hỗ trợ Frontend (`4.2.1`) ở mức **3/5** với các component React/HTML/CSS cơ bản, có thể lúng túng khi nối API bất đồng bộ và xử lý state lịch kéo-thả. | - Áp dụng **Pair Work**: Gia Huy dựng UI tĩnh & form nhập liệu; Quang Huy phụ trách lớp gọi API/state phức tạp và review PR cho Gia Huy. |
| **SPOF #1 (Cao)** | `4.1.1`, `3.1.1` | Chỉ duy nhất **Nguyễn Quang Huy** nắm sâu Backend & luồng gọi AI API. Nếu Quang Huy bận thi hoặc ốm ở Tuần 6–9, toàn bộ quá trình tích hợp demo (`4.3.1`) bị đình trệ. | - Bố trí **Hoàng Lã Gia Huy** làm **Backup Owner**: cùng nắm cấu trúc repo, cách chạy local (`.env.example`), tài liệu đặc tả API (`Swagger/Markdown`) ngay từ Tuần 5.<br>- Chuẩn hóa comment code và viết hướng dẫn chạy 1-lệnh. |
| **SPOF #2 (TB)** | `3.2.1` | **Vũ Thị Ánh** là thành viên duy nhất thành thạo **4/5** thiết kế Wireframe (Figma/Draw.io). | - Chốt sớm Wireframe khung ở mức Low-fidelity ngay đầu Tuần 5; **Hoàng Thị Anh Thư** làm **Backup** rà soát flow và chỉnh sửa text/layout đơn giản khi cần. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

### 3.1. Đánh giá tính khả thi về Dữ liệu NCKH (Data Feasibility)

| Nguồn dữ liệu | Quy mô yêu cầu | Nguồn cung cấp & Tính hợp pháp | Đánh giá khả thi & Phương án xử lý |
| :--- | :--- | :--- | :--- |
| **Tài liệu học thuật & giải pháp tương tự** (`2.1.1`, `2.1.2`) | $\ge$ 5 bài báo/tài liệu; $\ge$ 3 ứng dụng đối chiếu | Nguồn công khai (Google Scholar, IEEE, thư viện trường) và trải nghiệm thực tế app (Google Calendar, Notion, Todoist). | **Khả thi cao.** Thu thập trong 1 tuần, hoàn toàn hợp pháp, trích dẫn chuẩn. |
| **Phiếu khảo sát nhu cầu sinh viên** (`2.2.1`) | $\ge$ 30 phản hồi hợp lệ | Tự thu thập qua Google Forms từ sinh viên khoa CNTT/HTTT (ẩn danh, có đồng ý tham gia). | **Khả thi cao.** Nhóm 4 người tiếp cận các lớp `66HTTT1` và khóa cùng ngành; hoàn thành trong 5–7 ngày. |
| **Dữ liệu hồ sơ & lịch học mẫu để test AI** (`4.1.1`, `5.1.1`) | 10–15 kịch bản TKB sinh viên mẫu | Nhóm tự tạo dữ liệu giả lập (không chứa dữ liệu nhạy cảm/cá nhân thật). | **Khả thi cao.** Tránh được rủi ro pháp lý về bảo mật dữ liệu sinh viên trường và không tốn công gán nhãn thủ công quy mô lớn. |
| **Khảo sát đánh giá prototype** (`5.2.1`) | 15–20 sinh viên dùng thử | Mời sinh viên mục tiêu trải nghiệm luồng demo và điền bảng đánh giá mức hài lòng. | **Khả thi.** Cần chuẩn bị sẵn tài khoản demo để người dùng test nhanh trong 5–10 phút. |

### 3.2. Đánh giá tính khả thi về Hạ tầng & Phần cứng (Hardware / Cloud Compute)

- **Yêu cầu tính toán:** Do đề tài chọn hướng **tích hợp API AI/LLM đám mây kết hợp thuật toán ràng buộc** (Out-of-Scope việc tự huấn luyện LLM từ đầu), hệ thống **không yêu cầu GPU VRAM cao** hay máy chủ huấn luyện riêng.
- **Năng lực máy cá nhân hiện có:** Laptop cá nhân của 4 thành viên (CPU đa nhân, RAM 8–16 GB) hoàn toàn dư sức chạy cục bộ Backend API, Frontend Web và CSDL (SQLite/PostgreSQL).
- **Phương án Cloud Demo miễn phí:** Có thể triển khai thử nghiệm miễn phí trên **Vercel / Netlify** (Frontend), **Render / Railway Free Tier** (Backend) và **Supabase / Neon Free Tier** (CSDL), hoặc chạy demo trực tiếp tại `localhost` khi bảo vệ nếu mạng hội trường yếu.

### 3.3. Đánh giá tính khả thi về Ngân sách & Phương án dự phòng (Budget & Free Fallbacks)

| Hạng mục chi phí | Dự toán thực tế (VNĐ) | Rủi ro vượt hạn mức / hết Quota | Phương án thay thế miễn phí (Free Fallback) |
| :--- | :---: | :--- | :--- |
| **API AI/LLM** *(Gemini API / Groq / OpenAI)* | **0 VNĐ** *(Gói Free Tier)* | Quá giới hạn số lượt gọi/phút (RPM) hoặc hết token miễn phí khi nhiều người test cùng lúc. | - Tối ưu prompt ngắn gọn, dùng model nhẹ tốc độ cao (Gemini Flash / Llama via Groq Free Tier).<br>- Tích hợp **cache kết quả mẫu** và **thuật toán Heuristic xếp lịch cục bộ** làm phương án dự phòng khi API lỗi/quá tải. |
| **Hosting & Database** | **0 VNĐ** *(Free Tier)* | Máy chủ Free Tier bị sleep (cold start 30–50 giây) làm tổng thời gian phản hồi vượt ngưỡng `<= 10 giây`. | - Chủ động **warm-up server** trước giờ demo 10 phút và luôn chuẩn bị sẵn **bản chạy `localhost` dự phòng** trên laptop khi bảo vệ. |
| **Công cụ quản lý, thiết kế & khảo sát** | **0 VNĐ** | Không có rủi ro chi phí (GitHub, VS Code, Figma Free, Draw.io, Google Forms). | Duy trì kỷ luật không đưa `.env` hay API key lên repo theo `.gitignore`. |
| **Chi phí dự phòng in ấn / khảo sát** | **0 – 200.000 VNĐ** *(nếu in báo cáo)* | Phát sinh khi nộp bản cứng NCKH. | Chia đều cho 4 thành viên (~50.000 VNĐ/người), hoàn toàn trong khả năng chi trả của sinh viên. |

---

## 4. Kế Hoạch Đồng Bộ Lại GitHub Projects (Task 02)

Sau khi thống nhất bảng cân bằng tải ở Mục 1.4–1.5, nhóm cập nhật đồng bộ trường `Estimate` (bằng giờ công `E` sau điều chỉnh), `Assignee` (người chịu trách nhiệm chính và phối hợp) và `Start Date` / `Target Date` cho toàn bộ 18 Issues trên **GitHub Projects** của Task 02 theo mốc 12 tuần (giả định Tuần 1 bắt đầu từ `01/12/2026` – Tuần 12 kết thúc `22/02/2027`, nhóm tự đối chiếu lịch thực tế nếu giảng viên chốt ngày khởi động khác):

| Mã WBS / Issue | Milestone (GitHub Projects) | `Assignee` chính *(sau cân bằng tải)* | `Estimate` tổng gói (giờ) | Phân bổ `Estimate` theo người | Khung `Start` – `Target` dự kiến |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `1.1.1` | MS1: Khởi động & Kế hoạch | Anh Thư, Vũ Thị Ánh | **14.0** | Anh Thư (6.0), Vũ Ánh (8.0) | Tuần 1 (`W01`) |
| `1.1.2` | MS1: Khởi động & Kế hoạch | Anh Thư, Quang Huy | **13.0** | Anh Thư (10.0), Quang Huy (3.0) | Tuần 1 – Tuần 2 (`W01–W02`) |
| `1.2.1` | MS1: Khởi động & Kế hoạch | Anh Thư, Gia Huy | **16.0** | Anh Thư (12.0), Gia Huy (4.0) | Tuần 1 – Tuần 12 *(định kỳ)* |
| `1.2.2` | MS1: Khởi động & Kế hoạch | Gia Huy, Anh Thư | **16.0** | Gia Huy (12.0), Anh Thư (4.0) | Tuần 2 – Tuần 12 *(định kỳ)* |
| `2.1.1` | MS2: Nghiên cứu & Phân tích | Vũ Thị Ánh, Anh Thư | **20.0** | Vũ Ánh (12.0), Anh Thư (8.0) | Tuần 2 – Tuần 3 (`W02–W03`) |
| `2.1.2` | MS2: Nghiên cứu & Phân tích | Vũ Thị Ánh | **10.0** | Vũ Ánh (10.0) | Tuần 2 – Tuần 3 (`W02–W03`) |
| `2.2.1` | MS2: Nghiên cứu & Phân tích | Vũ Thị Ánh, Anh Thư | **14.0** | Vũ Ánh (10.0), Anh Thư (4.0) | Tuần 3 – Tuần 4 (`W03–W04`) |
| `2.2.2` | MS2: Nghiên cứu & Phân tích | Vũ Thị Ánh, Anh Thư | **17.0** | Vũ Ánh (14.0), Anh Thư (3.0) | Tuần 4 (`W04`) |
| `3.1.1` | MS3: Thiết kế hệ thống & UI | Quang Huy | **14.0** | Quang Huy (14.0) | Tuần 4 – Tuần 5 (`W04–W05`) |
| `3.1.2` | MS3: Thiết kế hệ thống & UI | Quang Huy, Vũ Thị Ánh | **14.0** | Quang Huy (10.0), Vũ Ánh (4.0) | Tuần 5 (`W05`) |
| `3.2.1` | MS3: Thiết kế hệ thống & UI | Vũ Thị Ánh | **16.0** | Vũ Ánh (16.0) | Tuần 5 – Tuần 6 (`W05–W06`) |
| `4.1.1` | MS4: Xây dựng Prototype | Quang Huy | **30.0** | Quang Huy (30.0) | Tuần 6 – Tuần 8 (`W06–W08`) |
| `4.2.1` | MS4: Xây dựng Prototype | Gia Huy, Quang Huy | **30.0** | Gia Huy (18.0), Quang Huy (12.0) | Tuần 6 – Tuần 8 (`W06–W08`) |
| `4.3.1` | MS4: Xây dựng Prototype | Gia Huy, Quang Huy, Anh Thư | **19.0** | Gia Huy (10.0), Quang Huy (6.0), Anh Thư (3.0) | Tuần 8 – Tuần 9 (`W08–W09`) |
| `5.1.1` | MS5: Kiểm thử & Đánh giá | Gia Huy | **16.0** | Gia Huy (16.0) | Tuần 9 – Tuần 10 (`W09–W10`) |
| `5.2.1` | MS5: Kiểm thử & Đánh giá | Gia Huy, Quang Huy | **20.0** | Gia Huy (10.0), Quang Huy (10.0) | Tuần 10 – Tuần 11 (`W10–W11`) |
| `6.1.1` | MS6: Báo cáo & Bàn giao | Anh Thư, Vũ Thị Ánh | **22.0** | Anh Thư (18.0), Vũ Ánh (4.0) | Tuần 10 – Tuần 12 (`W10–W12`) |
| `6.2.1` | MS6: Báo cáo & Bàn giao | Cả 4 thành viên | **23.0** | Anh Thư (7.0), Vũ Ánh (5.0), Quang Huy (6.0), Gia Huy (5.0) | Tuần 11 – Tuần 12 (`W11–W12`) |
| | **Tổng cộng** | **18 / 18 Issues WBS Cấp 3** | **324.0** | **Anh Thư (75), Vũ Ánh (83), Quang Huy (91), Gia Huy (75)** | **12 Tuần** |
