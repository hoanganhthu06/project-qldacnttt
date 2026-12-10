# 03. ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN (RESOURCE ASSESSMENT & LEVELING)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người biên soạn:** Vũ Thị Ánh (MSV: `2451160748` — Thành viên / BA)
- **Tài liệu đầu vào đối chiếu đồng bộ:**
  - `01_co_cau_va_nang_luc_nguon_luc.md` (7 tuần làm được; tổng `Available Hours = 165 giờ`; `Skill Matrix` 7 kỹ năng; hạ tầng `React + Node.js/Express + MySQL + Render/Vercel`)
  - `02_bang_uoc_luong_pert_wbs.md` (Ước lượng PERT 18 gói WBS; tổng `E = 137.0 giờ`, dự phòng 15% = `20.6 giờ`, tổng có dự phòng = `157.6 giờ`)
  - `03_wbs_phan_ra_cong_viec.md` & `04_raci_va_kiem_soat_pham_vi.md` (Task 01)

---

## 1. Đánh Giá Cân Bằng Tải Và Mức Độ Sử Dụng Nhân Lực (Capacity vs. Demand)

### 1.1. Quỹ giờ khả dụng thực tế (Capacity) theo Tệp 01 (Khung 7 tuần làm được)

Áp dụng đúng công thức từ Mục 4 của tệp `01_co_cau_va_nang_luc_nguon_luc.md` (đã trừ lịch học chính khóa, lịch thi và việc cá nhân; `Focus Factor = 0.75` cho nhóm và `0.70` cho thành viên có lịch học dày):

$$\text{Available Hours} = (\text{Số tuần làm được}) \times (\text{Giờ rảnh/tuần}) \times \text{Focus Factor}$$

| STT | Thành viên | Vai trò dự án | Số tuần làm được | Giờ rảnh / tuần | `Focus Factor` | `Available Hours` *(làm tròn theo Tệp 01)* |
| :-: | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | **Hoàng Thị Anh Thư** | PM | 7 | 8 | 0.75 | **42 giờ** |
| 2 | **Vũ Thị Ánh** | BA | 7 | 8 | 0.75 | **42 giờ** |
| 3 | **Hoàng Lã Gia Huy** | QA | 7 | 6 | 0.70 | **29 giờ** *(29.4 làm tròn)* |
| 4 | **Nguyễn Quang Huy** | Dev | 7 | 10 | 0.75 | **52 giờ** *(52.5 làm tròn)* |
| | **Tổng toàn nhóm** | **4 thành viên** | **7** | **32** | — | **165 giờ** |

---

### 1.2. Đối chiếu nhu cầu PERT sơ bộ (`E = 137.0 giờ` từ Tệp 02) trước cân bằng tải

Tổng hợp từ bảng phân bổ PERT sơ bộ tại Mục 2 và Mục 3.2 của tệp `02_bang_uoc_luong_pert_wbs.md`:

$$\text{Utilization (\%)} = \frac{\text{Tổng giờ ước lượng } E \text{ được giao}}{\text{Available Hours}} \times 100\%$$

| STT | Thành viên | Vai trò | `Available Hours` *(Tệp 01)* | Tổng `E` trước ĐC *(Tệp 02)* | `Utilization (%)` trước ĐC | Trạng thái | Phân tích nguyên nhân |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | **Hoàng Thị Anh Thư** | PM | 42 giờ | 19.5 giờ | **46.4%** | **Dư tải (`< 60%`)** | Chỉ đảm nhận các gói quản lý (`1.1`, `1.2`) và báo cáo (`6.1`, `6.2`), chưa tận dụng kỹ năng `3/5` Frontend và `4/5` dữ liệu/PM. |
| 2 | **Vũ Thị Ánh** | BA | 42 giờ | 35.5 giờ | **84.5%** | **Tối ưu (`60%–85%`)** | Khối lượng tập trung ở Giai đoạn 2 (`2.1–2.2`) và `3.2.1` (khớp năng lực BA). |
| 3 | **Hoàng Lã Gia Huy** | QA | 29 giờ | 26.5 giờ | **91.4%** | **Cận biên (`86%–100%`)** | Quỹ giờ khả dụng thấp nhất nhóm (`29h`) nhưng phải gánh thêm `3.0h` Frontend ở `4.2.1` dù kỹ năng Frontend chỉ đạt `2/5`. |
| 4 | **Nguyễn Quang Huy** | Dev | 52 giờ | 55.5 giờ | **106.7%** | **Quá tải (`> 100%`)** | **Vượt ngưỡng +3.5 giờ** do kiêm nhiệm cả lập kế hoạch (`1.1.2`), đọc tài liệu (`2.1.1`), toàn bộ thiết kế (`3.1`), phần lớn code (`4.1.1`, `4.2.1`) và sửa lỗi (`5.2.1`). |
| | **Tổng / Chênh lệch** | **4 người** | **165 giờ** | **137.0 giờ** | **TB: 83.0%**<br>**Max–Min: 60.3%** | **Chưa đạt chuẩn C10** | Có 1 thành viên quá tải (`> 100%`), 1 cận biên, 1 dư tải và chênh lệch `60.3% > 20%`. |

---

### 1.3. Giải pháp cân bằng nguồn lực (Resource Leveling & Smoothing)

Quỹ giờ toàn nhóm (`165 giờ`) hoàn toàn đủ cho cả tổng nỗ lực cơ sở (`137.0 giờ`) lẫn quỹ dự phòng 15% (`157.6 giờ`). Vì vậy, nhóm **không cần cắt giảm phạm vi V1.0**, mà thực hiện **Resource Smoothing** (điều chuyển phần việc phù hợp đúng `Skill Matrix` sang người dư tải) kết hợp **Resource Leveling** (giãn tiến độ tuần theo 7 tuần):

#### A. Điều chuyển khối lượng công việc theo Skill Matrix & RACI (Resource Smoothing)

| STT | Gói WBS | Điều chuyển từ | Chuyển sang | Số giờ (`E`) | Căn cứ từ Skill Matrix (Tệp 01) & RACI |
| :-: | :---: | :--- | :--- | :---: | :--- |
| 1 | `2.1.1` | Quang Huy (`3.0h`) | **Anh Thư** | **3.0 giờ** | Anh Thư có điểm Thu thập & xử lý dữ liệu **`4/5`**, Viết báo cáo **`3/5`**; đảm nhận tổng hợp tài liệu nghiên cứu thay Quang Huy (`2/5` viết báo cáo), Quang Huy chuyển sang tham vấn (`C`) phần thuật toán AI. |
| 2 | `1.1.2` | Quang Huy (`2.5h`) | **Anh Thư** | **2.5 giờ** | Anh Thư giữ vai trò `A` của gói `1.1.2` và đạt **`4/5`** Quản lý dự án; trực tiếp thiết lập 18 GitHub Issues và lịch trình tuần cùng Quang Huy (`2.0h`). |
| 3 | `4.2.1` | Quang Huy (`4.5h`) | **Anh Thư** | **4.5 giờ** | Anh Thư đạt **`3/5` Frontend**; nhận dựng các màn hình tĩnh/component **Bootstrap 5** theo Wireframe để Quang Huy (`4/5`) tập trung phần lõi **React (Vite) + nối API**. |
| 4 | `5.2.1` | Quang Huy (`2.0h`) | **Anh Thư** | **2.0 giờ** | Anh Thư (`3/5` Kiểm thử, `4/5` Xử lý dữ liệu) hỗ trợ chạy thử nghiệm người dùng mẫu & tổng hợp kết quả đánh giá, giúp Quang Huy tập trung `1.0h` sửa lỗi kỹ thuật trọng tâm. |
| 5 | `2.2.1` | Vũ Thị Ánh (`2.5h`) | **Anh Thư** | **2.5 giờ** | Anh Thư (`4/5` Xử lý dữ liệu) hỗ trợ rà soát, lọc phiếu trùng/nhiễu trong **50–100 phiếu Google Forms**. |
| 6 | `4.2.1` | Gia Huy (`2.0h`) | **Vũ Thị Ánh** | **2.0 giờ** | Kỹ năng Frontend của Gia Huy chỉ đạt **`2/5`**, trong khi Vũ Ánh đạt **`3/5` Frontend** và là người trực tiếp vẽ Wireframe (`3.2.1`). Gia Huy giữ `1.0h` kiểm tra luồng dữ liệu UI–API để thoát trạng thái cận biên (`91.4%`). |
| 7 | `1.2.2` | Gia Huy (`0.5h`) | **Anh Thư** | **0.5 giờ** | Anh Thư (`4/5` Quản lý dự án) hỗ trợ chuẩn hóa biểu mẫu báo cáo tiến độ tuần cùng Gia Huy. |

#### B. Giãn tiến độ theo từng Milestone trong khung 7 tuần (Resource Leveling)

| Tuần | Milestone trọng tâm | Tổng `E` tuần | Biện pháp giãn tải chống dồn việc (`Over-allocation` theo tuần) |
| :---: | :--- | :---: | :--- |
| **Tuần 1** | `MS1`: Khởi động & Kế hoạch (`1.1.1`, `1.1.2`, `1.2`) | ~12.0 giờ | Chốt tên đề tài, phạm vi (`1.1.1`) và tạo 18 Issues GitHub Projects (`1.1.2`); mở nhịp họp tuần `1.2.1`. |
| **Tuần 2** | `MS2`: Tổng quan & Khảo sát (`2.1.1`, `2.1.2`, `2.2.1`) | ~20.0 giờ | Anh Thư (`2.1.1`, `2.2.1`) và Vũ Ánh (`2.1.2`, `2.2.1`) chạy song song tổng quan 5 tài liệu, so sánh 3–4 app và phát Google Forms. |
| **Tuần 3** | `MS2` $\rightarrow$ `MS3`: SRS & Thiết kế (`2.2.2`, `3.1.1`, `3.1.2`) | ~21.0 giờ | Vũ Ánh chốt SRS (`2.2.2`), Quang Huy bắt đầu thiết kế Kiến trúc (`3.1.1`) & ERD MySQL (`3.1.2`) ngay khi chốt 6 tính năng Must-Have. |
| **Tuần 4** | `MS3` $\rightarrow$ `MS4`: Wireframe & Khởi tạo Backend (`3.2.1`, `4.1.1`) | ~21.0 giờ | Vũ Ánh vẽ Wireframe Figma/draw.io (`3.2.1`); Quang Huy dựng khung **Node.js/Express + MySQL** (`4.1.1`). |
| **Tuần 5** | `MS4`: Phát triển Backend AI & Frontend (`4.1.1`, `4.2.1`) | ~23.0 giờ | Song song 2 luồng: Quang Huy hoàn thiện API AI (`4.1.1`); Anh Thư + Vũ Ánh dựng giao diện **React + Bootstrap 5** (`4.2.1`). |
| **Tuần 6** | `MS4` $\rightarrow$ `MS5`: Tích hợp, Deploy & Test (`4.3.1`, `5.1.1`, `5.2.1`) | ~22.0 giờ | Ghép End-to-End, deploy **Render/Vercel** (`4.3.1`); Gia Huy chạy 20–25 Test Case (`5.1.1`) cuốn chiếu và log lỗi cho Quang Huy fix (`5.2.1`). |
| **Tuần 7** | `MS5` $\rightarrow$ `MS6`: Đánh giá, Báo cáo & Bảo vệ (`5.2.1`, `6.1.1`, `6.2.1`) | ~18.0 giờ | Chốt số liệu thử nghiệm (`5.2.1`), Anh Thư + Vũ Ánh hoàn thiện báo cáo & in 4 bản (`6.1.1`), cả 4 người tổng duyệt slide & demo (`6.2.1`). |

---

### 1.4. Bảng so sánh Trước điều chỉnh và Sau điều chỉnh

| Thành viên | `Available Hours` | Trước ĐC (`E`) | `Util %` Trước | Trạng thái Trước | Sau ĐC (`E`) | `Util %` Sau | Trạng thái Sau |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: | :--- |
| **Hoàng Thị Anh Thư (PM)** | 42 giờ | 19.5 giờ | 46.4% | Dư tải (`< 60%`) | **34.5 giờ** | **82.1%** | **Tối ưu (`60%–85%`)** |
| **Vũ Thị Ánh (BA)** | 42 giờ | 35.5 giờ | 84.5% | Tối ưu (`60%–85%`) | **35.0 giờ** | **83.3%** | **Tối ưu (`60%–85%`)** |
| **Hoàng Lã Gia Huy (QA)** | 29 giờ | 26.5 giờ | 91.4% | Cận biên (`86%–100%`) | **24.0 giờ** | **82.8%** | **Tối ưu (`60%–85%`)** |
| **Nguyễn Quang Huy (Dev)** | 52 giờ | 55.5 giờ | 106.7% | Quá tải (`> 100%`) | **43.5 giờ** | **83.7%** | **Tối ưu (`60%–85%`)** |
| **Tổng / Cân bằng tải** | **165 giờ** | **137.0 giờ** | **Max–Min: 60.3%** | **Chưa đạt** | **137.0 giờ** | **Max–Min: 1.6%** | **Đạt chuẩn (`<= 20%`)** |

> **Kết luận Trục 1:** Sau cân bằng tải, **0/4 thành viên bị quá tải**, cả 4 thành viên đều nằm gọn trong ngưỡng **Tối ưu (`82.1% – 83.7%`)**, độ chênh lệch Max–Min giảm từ **60.3%** xuống chỉ còn **1.6%** (đạt tuyệt đối tiêu chí `C10`). Nhóm vẫn giữ nguyên **28.0 giờ dư địa** (`165 - 137 = 28.0h`, đủ chứa trọn quỹ dự phòng rủi ro `20.6h`).

---

## 2. Đánh Giá Khoảng Trống Kỹ Năng (Skill Gap) Và Điểm Nghẽn Đơn Điểm (SPOF)

### 2.1. Phân tích trực tiếp từ Ma trận kỹ năng (Skill Matrix — Mục 3 Tệp 01)

Theo bảng chấm điểm thang 1–5 tại Tệp 01 (Anh Thư, Vũ Ánh, Gia Huy, Quang Huy):

| Kỹ năng trong Tệp 01 | Điểm cao nhất nhóm | Số người đạt $\ge 3$ | Phân bố điểm `(Thư / Ánh / G.Huy / Q.Huy)` | Đánh giá rủi ro kỹ năng |
| :--- | :---: | :---: | :---: | :--- |
| Thu thập và xử lý dữ liệu | **4** | 4/4 | `4 / 4 / 4 / 3` | **An toàn cao:** Cả 4 thành viên đều làm độc lập trở lên. |
| Thiết kế hệ thống/CSDL | **3** | 3/4 | `3 / 3 / 2 / 3` | **Thiếu mức chuyên sâu (4–5):** Cả nhóm tối đa `3/5` trong khi `3.1.1` & `3.1.2` yêu cầu tối ưu hóa chuẩn 3NF và API AI. |
| Backend *(Node.js/Express + AI)* | **4** | 4/4 | `3 / 3 / 3 / 4` | **Điểm nghẽn chất lượng cao tại Quang Huy (`4/5`):** Các thành viên khác chỉ đạt `3/5`, chưa quen xử lý logic AI & chống trùng lịch. |
| Frontend *(React + Bootstrap 5)* | **4** | 3/4 | `3 / 3 / 2 / 4` | **Skill Gap tại Gia Huy (`2/5`)**; đã được khắc phục bằng việc chuyển phần lớn UI cho Anh Thư & Vũ Ánh (`3/5`). |
| Kiểm thử | **3** | 4/4 | `3 / 3 / 3 / 3` | **Thiếu mức chuyên sâu (4–5):** Tất cả ở mức `3/5`; cần chuẩn hóa quy trình test logic AI (`5.1.1`, `5.2.1` có `sigma = 2.00h`). |
| Viết báo cáo/thuyết trình | **4** | 3/4 | `3 / 4 / 3 / 2` | **Skill Gap tại Quang Huy (`2/5`):** Cần Vũ Ánh (`4/5`) và Anh Thư (`3/5`) hỗ trợ biên tập phần kỹ thuật. |
| Quản lý dự án | **4** | 2/4 | `4 / 4 / 2 / 2` | An toàn nhờ có cả Anh Thư và Vũ Ánh đạt `4/5` làm dự phòng chéo cho nhau. |

### 2.2. Danh sách Skill Gap & Single Point of Failure (SPOF) + Biện pháp khắc phục

| Mã rủi ro | Gói WBS ảnh hưởng | Mô tả Skill Gap / SPOF | Biện pháp khắc phục cụ thể |
| :--- | :---: | :--- | :--- |
| **SG-01** | `3.1.1`, `3.1.2`, `4.1.1` | Không có thành viên nào đạt `4–5/5` về thiết kế kiến trúc AI Scheduling; gói `4.1.1` có độ bất định cao nhất (**`sigma = 2.67h`**, `P - O = 16h`). | - Dành **3–4 giờ Spike** ở Tuần 3 (`3.1.1`) kiểm chứng luồng JSON input/output và thuật toán kiểm tra trùng giờ cố định.<br>- Áp dụng **Rule-based Constraint Check** ở Backend thay vì phụ thuộc hoàn toàn vào câu trả lời tự do của AI. |
| **SG-02** | `4.2.1` | Gia Huy đạt `2/5` Frontend, dễ chậm tiến độ nếu tự code giao diện React + Bootstrap 5. | - Đã điều chuyển `2.0h` Frontend từ Gia Huy sang Vũ Ánh (`3/5`) và `4.5h` từ Quang Huy sang Anh Thư (`3/5`).<br>- Áp dụng **Pair Work**: Anh Thư/Vũ Ánh dựng UI tĩnh; Quang Huy ghép state & API. |
| **SG-03** | `5.1.1`, `5.2.1` | Cả nhóm chỉ đạt `3/5` Kiểm thử (chưa chuyên sâu test hiệu năng/edge-case AI), `5.2.1` có **`sigma = 2.00h`**. | - Vũ Ánh (`BA`, `3/5` Kiểm thử) phối hợp cùng Gia Huy viết bộ Test Case cho 6 tính năng Must-Have ngay từ Tuần 5 trước khi code xong. |
| **SPOF-01 (Cao)** | `4.1.1`, `4.3.1` | Chỉ duy nhất **Nguyễn Quang Huy** đạt **`4/5`** ở cả Backend & Frontend; nếu Quang Huy bận/ốm trong Tuần 4–6 thì toàn bộ `MS4` bị đình trệ. | - Bố trí **Hoàng Thị Anh Thư** (`3/5` Backend, `3/5` Frontend) làm **Backup Owner** cho cấu trúc code và tài liệu API (`README` chạy local, `.env.example`, script MySQL).<br>- Thực hiện chia nhỏ commit hằng ngày lên GitHub thay vì giữ code cục bộ. |
| **SPOF-02 (TB)** | `3.2.1` | **Vũ Thị Ánh** phụ trách chính Wireframe Figma (`3.2.1`) với giới hạn gói Free tối đa 3 tệp. | - Dùng chung link **Figma** có quyền chỉnh sửa cho cả **Anh Thư** (`Backup`); nếu vướng hạn mức 3 tệp chuyển ngay sang **draw.io**. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

Đối chiếu trực tiếp các hạng mục tại Mục 5 & Mục 6 của Tệp 01 và Mục 4 của Tệp 02:

### 3.1. Tính khả thi về Dữ liệu NCKH
- **Phiếu khảo sát Google Forms (`50–100 phiếu`, `< 100 MB`):** Hoàn toàn khả thi và hợp pháp (ẩn danh, không thu thập dữ liệu cá nhân nhạy cảm), huy động qua các lớp khối `66HTTT` và sinh viên cùng khoa trong Tuần 2.
- **Phương án dự phòng dữ liệu:** Theo Tệp 01 Mục 5, nếu đến hết Tuần 2 chưa đủ số phiếu tối thiểu, nhóm sử dụng **bộ dữ liệu lịch học mẫu tự sinh hợp lệ** (10–15 kịch bản TKB sinh viên điển hình) để phục vụ kiểm thử thuật toán và đánh giá prototype ở Tuần 5–6.

### 3.2. Tính khả thi về Hạ tầng & Phần cứng/Cloud
- **Laptop cá nhân (Core i5+, RAM 8 GB, không GPU rời):** Hoàn toàn đáp ứng tốt việc lập trình và chạy thử **React (Vite) + Node.js/Express + MySQL** ở môi trường cục bộ vì đề tài không tự huấn luyện mô hình học sâu (Deep Learning) trên GPU.
- **Cloud Demo miễn phí (`Render / Vercel`, RAM ~512 MB):**
  - *Điểm nghẽn cần lưu ý:* Máy chủ miễn phí tự ngủ (`sleep`) khi không có truy cập khiến lần gọi đầu bị trễ **30–50 giây** (vượt mục tiêu phản hồi AI `<= 10 giây` ở Task 01), đồng thời gói `Render` Free có thể phát sinh lỗi hết RAM nếu query lớn.
  - *Biện pháp xử lý:* Tối ưu build nhẹ, gọi API warm-up trước khi trình diễn 10 phút và luôn chuẩn bị sẵn **bản chạy cục bộ bằng XAMPP hoặc Docker** trên laptop có cấu hình cao nhất của nhóm khi bảo vệ.

### 3.3. Tính khả thi về Ngân sách & Công cụ
- **Thực chi tài chính: `200.000 VNĐ`** (in 4 bản báo cáo $\times$ 50.000 VNĐ/bản — chia đều `50.000 VNĐ/thành viên`, hoàn toàn khả thi với sinh viên). Toàn bộ công cụ (`GitHub`, `VS Code`, `Figma Free`, `draw.io`, `React`, `Bootstrap 5`, `Node.js`, `MySQL`, `Render/Vercel`) đều miễn phí **`0 VNĐ`**.
- **Dự toán quy đổi thực hành QLDA (theo Tệp 02 Mục 4.2):** `6.850.000 VNĐ` (nhân công quy đổi `137.0h` $\times$ `50.000 VNĐ/h`) + `1.027.500 VNĐ` (dự phòng 15%) + `200.000 VNĐ` (in ấn) = **`8.077.500 VNĐ`** *(không đổi sau cân bằng tải do tổng giờ công `E = 137.0h` được giữ nguyên)*.

---

## 4. Kế Hoạch Đồng Bộ Lại GitHub Projects (Task 02)

Bảng dưới đây dùng để cập nhật đồng bộ trường `Estimate` (theo `E` từng gói WBS), `Assignees` (sau cân bằng tải) và `Start Date` / `Target Date` (theo khung 7 tuần) cho 18 Issues trên **GitHub Projects** của nhóm:

| Mã WBS / Issue | Milestone | `Assignees` *(sau cân bằng)* | `Estimate` gói (giờ) | Phân bổ `Estimate` từng thành viên | Khung thời gian (`Start` – `Target`) |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `1.1.1` | MS1: Quản lý dự án | Anh Thư, Vũ Ánh | **4.0** | Anh Thư (`2.5h`), Vũ Ánh (`1.5h`) | Tuần 1 |
| `1.1.2` | MS1: Quản lý dự án | Anh Thư, Quang Huy | **6.0** | Anh Thư (`4.0h`), Quang Huy (`2.0h`) | Tuần 1 |
| `1.2.1` | MS1: Quản lý dự án | Anh Thư, cả nhóm | **8.0** | Anh Thư (`3.5h`), Ánh (`1.5h`), Q.Huy (`1.5h`), G.Huy (`1.5h`) | Tuần 1 – Tuần 7 *(hằng tuần)* |
| `1.2.2` | MS1: Quản lý dự án | Gia Huy, Anh Thư | **6.0** | Gia Huy (`4.0h`), Anh Thư (`2.0h`) | Tuần 2 – Tuần 7 *(hằng tuần)* |
| `2.1.1` | MS2: Nghiên cứu & BA | Vũ Ánh, Anh Thư | **8.0** | Vũ Ánh (`5.0h`), Anh Thư (`3.0h`) | Tuần 2 |
| `2.1.2` | MS2: Nghiên cứu & BA | Vũ Ánh | **4.0** | Vũ Ánh (`4.0h`) | Tuần 2 |
| `2.2.1` | MS2: Nghiên cứu & BA | Vũ Ánh, Anh Thư | **6.0** | Vũ Ánh (`3.5h`), Anh Thư (`2.5h`) | Tuần 2 – Tuần 3 |
| `2.2.2` | MS2: Nghiên cứu & BA | Vũ Ánh, Anh Thư | **7.0** | Vũ Ánh (`6.0h`), Anh Thư (`1.0h`) | Tuần 3 |
| `3.1.1` | MS3: Thiết kế | Quang Huy | **6.0** | Quang Huy (`6.0h`) | Tuần 3 – Tuần 4 |
| `3.1.2` | MS3: Thiết kế | Quang Huy | **6.0** | Quang Huy (`6.0h`) | Tuần 3 – Tuần 4 |
| `3.2.1` | MS3: Thiết kế | Vũ Ánh | **7.0** | Vũ Ánh (`7.0h`) | Tuần 4 |
| `4.1.1` | MS4: Prototype | Quang Huy | **16.0** | Quang Huy (`16.0h`) | Tuần 4 – Tuần 5 |
| `4.2.1` | MS4: Prototype | Quang Huy, Anh Thư, Vũ Ánh, Gia Huy | **14.0** | Quang Huy (`6.5h`), Anh Thư (`4.5h`), Vũ Ánh (`2.0h`), Gia Huy (`1.0h`) | Tuần 5 |
| `4.3.1` | MS4: Prototype | Gia Huy, Quang Huy, Anh Thư | **7.0** | Gia Huy (`3.0h`), Quang Huy (`3.0h`), Anh Thư (`1.0h`) | Tuần 6 |
| `5.1.1` | MS5: Kiểm thử & Đánh giá | Gia Huy | **8.0** | Gia Huy (`8.0h`) | Tuần 6 |
| `5.2.1` | MS5: Kiểm thử & Đánh giá | Gia Huy, Anh Thư, Quang Huy | **8.0** | Gia Huy (`5.0h`), Anh Thư (`2.0h`), Quang Huy (`1.0h`) | Tuần 6 – Tuần 7 |
| `6.1.1` | MS6: Báo cáo & Bàn giao | Anh Thư, Vũ Ánh | **9.0** | Anh Thư (`6.0h`), Vũ Ánh (`3.0h`) | Tuần 7 |
| `6.2.1` | MS6: Báo cáo & Bàn giao | Cả 4 thành viên | **7.0** | Anh Thư (`2.5h`), Vũ Ánh (`1.5h`), Q.Huy (`1.5h`), G.Huy (`1.5h`) | Tuần 7 |
| | **Tổng cộng** | **18 / 18 Issues WBS Cấp 3** | **137.0** | **Anh Thư (`34.5h`), Vũ Ánh (`35.0h`), Gia Huy (`24.0h`), Quang Huy (`43.5h`)** | **7 Tuần** |
