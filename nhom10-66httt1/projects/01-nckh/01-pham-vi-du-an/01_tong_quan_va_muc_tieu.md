# 01. TỔNG QUAN VÀ MỤC TIÊU DỰ ÁN

## 1. Thông Tin Chung Đề Tài NCKH

- **Tên đề tài:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người biên soạn:** Hoàng Thị Anh Thư (MSV: `2451160830` — Nhóm trưởng / PM)
- **Phiên bản phạm vi áp dụng:** V1.0 (MVP – 6 hạng mục Must-Have)
- **Tài liệu liên kết:** `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`
- **Các thành viên phối hợp:**
  - Vũ Thị Ánh (MSV: `2451160748` — BA)
  - Nguyễn Quang Huy (MSV: `2451160790` — Planner/Dev)
  - Hoàng Lã Gia Huy (MSV: `2451160788` — Risk & QA)

---

## 2. Bối Cảnh Và Bài Toán Thực Tiễn Cần Giải Quyết

### 2.1. Bối cảnh thực tiễn
Trong môi trường đại học theo học chế tín chỉ, sinh viên phải đồng thời cân bằng nhiều đầu việc: lịch học trên lớp, bài tập lớn/đồ án theo nhóm, tự học kiến thức chuyên ngành, ôn thi cuối kỳ cũng như các hoạt động ngoại khóa hoặc làm thêm. Đặc biệt đối với sinh viên ngành Công nghệ Thông tin / Hệ thống Thông tin, khối lượng kiến thức cập nhật nhanh và đòi hỏi thời gian tự thực hành lớn.

Tuy nhiên, phần lớn sinh viên hiện nay vẫn gặp khó khăn khi tự tổ chức việc học:
- **Thiếu phương pháp phân bổ thời gian khoa học:** Dễ rơi vào tình trạng trì hoãn, học dồn vào sát kỳ thi hoặc mất cân đối giữa các môn học có mức độ ưu tiên khác nhau.
- **Công cụ hỗ trợ hiện tại còn thụ động:** Các ứng dụng phổ biến như Google Calendar, Notion hay Todo-list truyền thống chỉ đóng vai trò ghi chú và nhắc lịch tĩnh; sinh viên vẫn phải tự ước lượng thời lượng học, tự sắp xếp lịch và tự chỉnh sửa thủ công mỗi khi phát sinh việc đột xuất.
- **Thiếu tính cá nhân hóa:** Mỗi sinh viên có năng lực nền tảng, tốc độ tiếp thu, khung giờ học hiệu quả (sáng/tối) và mục tiêu điểm số khác nhau, nhưng các lịch mẫu chung trên mạng không thể đáp ứng sát từng cá nhân.

### 2.2. Bài toán cần giải quyết
Sự phát triển của Trí tuệ nhân tạo (AI), đặc biệt là các mô hình ngôn ngữ lớn (LLM) và thuật toán gợi ý thông minh, mở ra khả năng tự động hóa quá trình lập kế hoạch học tập. Từ nhu cầu thực tiễn đó, đề tài đặt ra bài toán:

> **Làm thế nào để xây dựng một ứng dụng hỗ trợ sinh viên tự động lập kế hoạch học tập cá nhân hóa bằng AI — có khả năng tiếp nhận đầu vào về môn học, deadline, mục tiêu và quỹ thời gian rảnh của từng sinh viên để sinh lộ trình học tập khả thi, đồng thời linh hoạt điều chỉnh kế hoạch và theo dõi tiến độ thực tế?**

---

## 3. Mục Tiêu Dự Án Theo Tiêu Chí SMART

### 3.1. Tổng hợp mục tiêu theo khung SMART

| Tiêu chí | Nội dung áp dụng cho dự án |
| :--- | :--- |
| **S — Specific (Cụ thể)** | Phân tích bài toán, thiết kế hệ thống và xây dựng ứng dụng Web hỗ trợ lập kế hoạch học tập cá nhân hóa bằng AI phiên bản **V1.0 (MVP)** gồm 06 hạng mục *Must-Have*: đăng ký/đăng nhập & quản lý hồ sơ sinh viên; quản lý môn học, thời khóa biểu & thời gian rảnh; thiết lập mục tiêu học tập & deadline; AI phân tích dữ liệu & đề xuất kế hoạch cá nhân hóa; tự động phân bổ thời gian học vào khung giờ rảnh; theo dõi tiến độ & trạng thái nhiệm vụ. |
| **M — Measurable (Đo lường được)** | • Hoàn thành **100%** bộ hồ sơ quản lý dự án và tài liệu đặc tả theo quy chuẩn học phần (04 tài liệu phạm vi Task 01, cây WBS 18 gói, ma trận RACI, kế hoạch & báo cáo).<br>• Hệ thống/prototype vận hành đầy đủ **06 tính năng Must-Have V1.0**, thời gian AI phản hồi sinh kế hoạch học tập trung bình **≤ 10 giây**, tỷ lệ vượt qua bộ kịch bản kiểm thử chức năng đạt **≥ 90%**.<br>• Khảo sát nhu cầu thu thập **≥ 30 phản hồi hợp lệ** (mục tiêu 50–100 phiếu) và đánh giá thử nghiệm trên nhóm sinh viên mục tiêu (tối thiểu 15–20 sinh viên) đạt mức độ hài lòng hoặc hữu ích **≥ 80%**. |
| **A — Achievable (Khả thi)** | Quy mô sản phẩm và độ phức tạp kỹ thuật phù hợp với năng lực chuyên môn của nhóm 04 sinh viên lớp `66HTTT1`, tận dụng API AI/LLM sẵn có (gói miễn phí) cùng các công nghệ phát triển web và thiết kế/quản lý dự án chuẩn (Markdown, Figma, Draw.io, Excel/Project, Git/GitHub). |
| **R — Relevant (Phù hợp / Thực tiễn)** | Giải quyết trực tiếp vấn đề quản lý thời gian và cá nhân hóa tự học của sinh viên đại học; bám sát định hướng đề tài NCKH của nhóm và đáp ứng đầy đủ mục tiêu thực hành của học phần Quản Lý Dự Án CNTT. |
| **T — Time-bound (Có thời hạn)** | • Hoàn thành bộ tài liệu xác định phạm vi dự án (**Nhiệm vụ 01**) đúng tiến độ buổi học quy định.<br>• Hoàn thiện toàn bộ tài liệu quản lý dự án, thiết kế và sản phẩm/báo cáo NCKH trong khung thời gian **10–12 tuần** của học kỳ theo kế hoạch giảng viên giao. |

### 3.2. Các mục tiêu cụ thể cần đạt
1. **MT1 — Nghiên cứu & Phân tích nghiệp vụ:** Hệ thống hóa nhu cầu lập kế hoạch học tập của sinh viên, xác định rõ yêu cầu chức năng, phi chức năng và các tham số đầu vào/đầu ra cho bài toán cá nhân hóa bằng AI.
2. **MT2 — Quản lý dự án bài bản:** Lập đầy đủ bộ tài liệu xác định phạm vi, phân rã công việc (WBS), ma trận trách nhiệm (RACI), kế hoạch tiến độ, chi phí và kiểm soát rủi ro xuyên suốt vòng đời dự án.
3. **MT3 — Thiết kế giải pháp & Ứng dụng AI:** Thiết kế kiến trúc hệ thống, cơ sở dữ liệu, giao diện người dùng (UI/UX) thân thiện và cơ chế prompt/thuật toán giúp AI sinh lịch học hợp lý, tránh chồng chéo thời gian.
4. **MT4 — Đánh giá & Hoàn thiện báo cáo NCKH:** Kiểm thử tính đúng đắn, đánh giá tính hữu ích thực tế đối với sinh viên và tổng hợp báo cáo khoa học hoàn chỉnh.

---

## 4. Sản Phẩm Cốt Lõi Dự Kiến

Sản phẩm đầu ra dự kiến của dự án bao gồm hai nhóm sản phẩm song hành:

### 4.1. Nhóm sản phẩm hồ sơ quản lý dự án & nghiên cứu khoa học
- Bộ tài liệu xác định phạm vi dự án NCKH (`01-pham-vi-du-an/`: Tổng quan & Mục tiêu, Tuyên bố phạm vi, WBS 3 cấp, Ma trận RACI & Kiểm soát phạm vi).
- Tài liệu phân tích thiết kế hệ thống (Use Case, sơ đồ luồng dữ liệu, thiết kế CSDL, wireframe giao diện).
- Bộ hồ sơ kế hoạch & giám sát (Tiến độ Gantt, Dự toán chi phí, Sổ đăng ký rủi ro, Biên bản họp nhóm).
- Báo cáo tổng kết đề tài NCKH / đồ án học phần và slide thuyết trình.

### 4.2. Nhóm sản phẩm ứng dụng cốt lõi (Định hướng hệ thống mục tiêu)
1. **Module Hồ sơ học tập & Thời khóa biểu:** Cho phép sinh viên nhập danh sách môn học, lịch học cố định, lịch thi/deadline bài tập và khung giờ rảnh trong tuần.
2. **Module Đánh giá mức độ ưu tiên & Thói quen cá nhân:** Thu thập mục tiêu điểm số, mức độ tự tin từng môn, thời lượng tập trung tối ưu (Pomodoro/ca học) để làm ngữ cảnh cho AI.
3. **Module AI Lập & Tối ưu kế hoạch học tập cá nhân hóa:** Tự động phân bổ các phiên tự học vào khung giờ trống, đề xuất nội dung cần ôn tập theo từng ngày/tuần và tái lập lịch linh hoạt khi sinh viên bỏ lỡ hoặc thêm nhiệm vụ mới.
4. **Dashboard Theo dõi tiến độ & Thống kê:** Hiển thị tiến độ hoàn thành theo môn học/tuần, nhắc nhở sắp tới hạn và trực quan hóa thời gian đã đầu tư.

---

## 5. Danh Sách Các Bên Liên Quan Chính (Stakeholders)

| STT | Bên liên quan (Stakeholder) | Đại diện / Nhóm đối tượng | Vai trò trong dự án | Mức độ ảnh hưởng / Quan tâm | Nhu cầu & Kỳ vọng chính |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | **Giảng viên hướng dẫn & Đánh giá** | Thầy **Đỗ Oanh Cường** | Định hướng chuyên môn, theo dõi tiến độ, góp ý và nghiệm thu sản phẩm học phần / NCKH | **Cao / Cao** | Dự án tuân thủ đúng quy chuẩn học phần, cấu trúc Git chuẩn xác, tiến độ rõ ràng, tài liệu logic và mang tính ứng dụng cao. |
| 2 | **Nhóm thực hiện dự án (Project Team)** | **Nhóm 10 (`66HTTT1`)**:<br>• Hoàng Thị Anh Thư (PM)<br>• Vũ Thị Ánh (BA)<br>• Nguyễn Quang Huy (Planner/Dev)<br>• Hoàng Lã Gia Huy (Risk & QA) | Trực tiếp nghiên cứu, lập kế hoạch, phân tích thiết kế, kiểm thử và hoàn thiện các sản phẩm bàn giao | **Cao / Cao** | Phân công công việc minh bạch, phối hợp nhịp nhàng trên GitHub không xung đột, hoàn thành đúng hạn và đạt kết quả tốt. |
| 3 | **Người dùng mục tiêu (End Users)** | Sinh viên đại học (trọng tâm là sinh viên ngành CNTT/HTTT) | Đối tượng khảo sát nhu cầu, dùng thử nghiệm và sử dụng ứng dụng | **Trung bình / Cao** | Ứng dụng dễ dùng, lịch học AI gợi ý thực tế, không bị quá tải, linh hoạt điều chỉnh khi thay đổi lịch đột xuất. |
| 4 | **Hội đồng NCKH / Khoa chuyên môn** *(nếu xét duyệt NCKH)* | Khoa CNTT / Hội đồng đánh giá NCKH sinh viên | Thẩm định tính mới, tính khoa học và khả năng ứng dụng của đề tài | **Cao / Trung bình** | Đề tài có cơ sở lý luận rõ ràng, giải quyết đúng bài toán thực tiễn và có minh chứng kết quả đánh giá cụ thể. |
| 5 | **Nhà cung cấp nền tảng & Dịch vụ AI** | Các nền tảng cung cấp API AI/LLM, hạ tầng lưu trữ và GitHub | Cung cấp công cụ cộng tác, API xử lý AI và môi trường lưu trữ/triển khai | **Trung bình / Thấp** | Hoạt động ổn định, chi phí phù hợp (gói miễn phí/sinh viên), tuân thủ giới hạn sử dụng (rate limit) và bảo mật API key. |
