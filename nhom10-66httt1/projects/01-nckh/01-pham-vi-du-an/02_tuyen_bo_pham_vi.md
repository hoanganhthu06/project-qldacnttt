# TUYÊN BỐ PHẠM VI DỰ ÁN (PROJECT SCOPE STATEMENT)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người biên soạn:** Vũ Thị Ánh (MSV: `2451160748` — Thành viên / BA)
- **Phiên bản phạm vi áp dụng:** V1.0 (MVP – 6 hạng mục Must-Have)
- **Tài liệu liên kết:** `01_tong_quan_va_muc_tieu.md`, `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`

---

## 1. Tóm Tắt Phạm Vi Tổng Quát

Dự án tập trung nghiên cứu, thiết kế và xây dựng **phiên bản sản phẩm mẫu (Prototype / MVP)** cho ứng dụng hỗ trợ sinh viên đại học lập kế hoạch học tập cá nhân hóa ứng dụng trí tuệ nhân tạo (AI), đồng thời hoàn thiện bộ hồ sơ nghiên cứu khoa học và hồ sơ quản lý dự án theo chuẩn học phần Quản Lý Dự Án Công Nghệ Thông Tin.

Ứng dụng cho phép sinh viên nhập thông tin môn học, lịch học, mục tiêu điểm số/tiến độ, quỹ thời gian rảnh và mức độ ưu tiên; từ đó AI gợi ý lộ trình học tập theo tuần/ngày, nhắc nhở tiến độ và tự động điều chỉnh kế hoạch khi lịch trình thay đổi.

---

## 2. Danh Mục Sản Phẩm Bàn Giao (Deliverables) Và Tiêu Chí Nghiệm Thu (Acceptance Criteria)

Mỗi sản phẩm bàn giao dưới đây được ánh xạ trực tiếp với các gói công việc trong tệp `03_wbs_phan_ra_cong_viec.md`:

### 2.1. Nhóm sản phẩm Quản lý dự án & Nghiên cứu phân tích

| Mã SP | Mã WBS | Tên sản phẩm bàn giao (Deliverable) | Mô tả tóm tắt | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :--- | :--- | :--- | :--- | :--- |
| **D1.1** | `1.1.1`, `1.1.2` | Hồ sơ khởi động & kế hoạch phạm vi dự án | Bao gồm tổng quan đề tài, Project Scope Statement, cây WBS 3 cấp, từ điển WBS, bảng phân công RACI và kế hoạch tiến độ. | - Có đầy đủ 100% các mục quy định cho Task 01.<br>- Mỗi gói công việc WBS có mã duy nhất, đầu ra cụ thể và ánh xạ được sang ma trận RACI.<br>- Được cả 4/4 thành viên thống nhất và giảng viên hướng dẫn thông qua. |
| **D1.2** | `1.2.1`, `1.2.2` | Hồ sơ giám sát, biên bản họp & kiểm soát thay đổi | Biên bản họp nhóm định kỳ, báo cáo tiến độ và quy trình/phiếu Change Request. | - Ghi nhận đầy đủ ngày họp, thành viên tham gia, nội dung quyết định và đầu việc giao cho từng người.<br>- Mọi thay đổi phạm vi phát sinh đều có bản ghi kiểm soát thay đổi đi kèm. |
| **D2.1** | `2.1.1`, `2.1.2` | Báo cáo tổng quan tài liệu & khảo sát giải pháp tương tự | Tổng hợp các nghiên cứu liên quan về cá nhân hóa học tập bằng AI và bảng so sánh các ứng dụng hiện có (Notion, Google Calendar, Todoist, các app Study Planner). | - Tham khảo tối thiểu 5 tài liệu/bài báo uy tín và phân tích tối thiểu 3 giải pháp tương tự.<br>- Chỉ rõ ưu/nhược điểm và khoảng trống nghiên cứu mà đề tài giải quyết. |
| **D2.2** | `2.2.1`, `2.2.2` | Tài liệu thu thập & đặc tả yêu cầu (SRS) | Kết quả khảo sát nhu cầu sinh viên; đặc tả yêu cầu chức năng (Functional) và phi chức năng (Non-functional). | - Có dữ liệu khảo sát thực tế từ sinh viên (tối thiểu 30 phản hồi hợp lệ).<br>- Danh sách yêu cầu được đánh mã rõ ràng, phân mức ưu tiên (Must/Should/Could), không mâu thuẫn với phạm vi In-Scope. |

### 2.2. Nhóm sản phẩm Thiết kế, Prototype & Kiểm thử

| Mã SP | Mã WBS | Tên sản phẩm bàn giao (Deliverable) | Mô tả tóm tắt | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :--- | :--- | :--- | :--- | :--- |
| **D3.1** | `3.1.1`, `3.1.2` | Tài liệu thiết kế kiến trúc hệ thống & CSDL | Sơ đồ kiến trúc tổng thể (Frontend – Backend – AI Service – Database), sơ đồ ERD và script khởi tạo cơ sở dữ liệu. | - Thể hiện rõ luồng dữ liệu giữa các thành phần.<br>- Sơ đồ ERD đạt chuẩn tối thiểu 3NF cho các thực thể cốt lõi (Sinh viên, Môn học, Nhiệm vụ/Lịch học, Kế hoạch AI, Nhật ký tiến độ); script CSDL chạy tạo bảng không lỗi. |
| **D3.2** | `3.2.1` | Bộ thiết kế Wireframe / UI Prototype | Thiết kế giao diện cho các màn hình chính (Đăng nhập, Hồ sơ học tập, Tạo kế hoạch AI, Lịch học tuần/ngày, Theo dõi tiến độ). | - Bao phủ 100% các luồng người dùng cốt lõi (Core User Flows).<br>- Giao diện nhất quán, dễ thao tác và được nhóm duyệt trước khi lập trình. |
| **D4.1** | `4.1.1`, `4.2.1`, `4.3.1` | Sản phẩm mẫu (Prototype) hoạt động hoàn chỉnh ở mức demo | Ứng dụng **Web** gồm Frontend, Backend API, CSDL và module tích hợp AI đề xuất, phân bổ kế hoạch học tập V1.0 (6 tính năng Must-Have). | - Cài đặt và chạy thành công ở môi trường demo (local hoặc cloud thử nghiệm).<br>- Thực hiện trọn vẹn luồng chính: nhập thông tin học tập $\rightarrow$ AI sinh lịch học hợp lý không trùng lịch cố định $\rightarrow$ chỉnh sửa/lưu và cập nhật trạng thái hoàn thành.<br>- Không xảy ra lỗi nghiêm trọng (crash/blocking bug) trên các luồng chính. |
| **D5.1** | `5.1.1`, `5.2.1` | Bộ kịch bản kiểm thử & Báo cáo đánh giá kết quả | Danh sách Test Case, kết quả chạy kiểm thử, danh sách lỗi đã khắc phục và đánh giá mức độ hài lòng/hiệu quả của sản phẩm mẫu. | - Đạt tỷ lệ kiểm thử thành công (Pass Rate) ≥ 90% đối với các ca kiểm thử chức năng cốt lõi.<br>- 100% lỗi mức độ nghiêm trọng cao (Critical/High) được xử lý trước khi chốt bản demo.<br>- Có số liệu đánh giá thử nghiệm từ nhóm người dùng mẫu. |

### 2.3. Nhóm sản phẩm Báo cáo tổng kết & Bảo vệ

| Mã SP | Mã WBS | Tên sản phẩm bàn giao (Deliverable) | Mô tả tóm tắt | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :--- | :--- | :--- | :--- | :--- |
| **D6.1** | `6.1.1` | Báo cáo tổng kết đề tài NCKH | Tài liệu hoàn chỉnh tổng hợp toàn bộ quá trình nghiên cứu, phân tích, thiết kế, xây dựng prototype và đánh giá kết quả. | - Đúng cấu trúc, văn phong khoa học, đầy đủ trích dẫn tài liệu tham khảo.<br>- Nội dung nhất quán 100% với sản phẩm demo và bộ hồ sơ quản lý dự án. |
| **D6.2** | `6.2.1` | Bộ Slide thuyết trình & Kịch bản bảo vệ | Slide trình chiếu tóm tắt kết quả NCKH, video/kịch bản demo trực tiếp và bộ câu hỏi dự kiến phản biện. | - Trình bày rõ ràng trong thời lượng bảo vệ quy định (10–15 phút).<br>- Toàn bộ thành viên nắm vững phần trình bày và kịch bản demo chạy ổn định. |

---

## 3. Phân Định Phạm Vi: Trong Phạm Vi (In-Scope) Và Ngoài Phạm Vi (Out-of-Scope)

### 3.1. Trong phạm vi dự án (In-Scope — Phiên bản V1.0 MVP)

Các hạng mục công việc và tính năng sau đây **nằm trong cam kết thực hiện** của dự án (khớp 06 hạng mục **Must-Have** tại bảng MoSCoW ở tệp `04_raci_va_kiem_soat_pham_vi.md`):

1. **Quản lý hồ sơ & ngữ cảnh học tập của sinh viên:**
   - *(Must-Have 1)* Đăng ký, đăng nhập và quản lý tài khoản/hồ sơ sinh viên cơ bản.
   - *(Must-Have 2)* Khai báo danh sách môn học trong kỳ, lịch học cố định trên trường và quỹ thời gian rảnh trong tuần.
   - *(Must-Have 3)* Thiết lập mục tiêu học tập, hạn nộp bài tập/lịch thi (deadline) và mức độ ưu tiên từng môn.
2. **Lập kế hoạch học tập cá nhân hóa bằng AI:**
   - *(Must-Have 4)* Tích hợp mô hình ngôn ngữ lớn (LLM API kết hợp ràng buộc nghiệp vụ) để phân tích dữ liệu đầu vào và đề xuất thời khóa biểu tự học theo ngày/tuần.
   - *(Must-Have 5)* Tự động phân bổ các phiên học vào khung giờ rảnh không trùng lịch cố định, đồng thời cho phép sinh viên chỉnh sửa thủ công (sửa/xóa) khối giờ gợi ý trên giao diện.
3. **Theo dõi tiến độ & hiển thị trực quan:**
   - *(Must-Have 6)* Đánh dấu hoàn thành/chưa hoàn thành từng phiên học hoặc nhiệm vụ, hiển thị tỷ lệ hoàn thành và nhắc việc sắp tới hạn ngay trên Dashboard trong ứng dụng *(tự động tái lập lịch nâng cao & gửi nhắc nhở qua email thuộc nhóm Should-Have cho phiên bản V1.1)*.
4. **Nghiên cứu khoa học & hồ sơ quản lý dự án:**
   - Khảo sát nhu cầu sinh viên (≥ 30 phản hồi hợp lệ), tổng quan tài liệu, thiết kế hệ thống/UI, kiểm thử sản phẩm mẫu và hoàn thiện báo cáo + slide bảo vệ NCKH.

### 3.2. Ngoài phạm vi dự án (Out-of-Scope)

Các hạng mục sau đây **không thuộc phạm vi thực hiện** của đề tài lần này (có thể xem xét cho hướng phát triển tương lai):

1. **Không tích hợp trực tiếp vào hệ thống đào tạo chính thức của nhà trường:**
   - Không kết nối API thời khóa biểu, bảng điểm hay LMS chính thức của trường đại học (dữ liệu môn học do sinh viên tự nhập hoặc import mẫu đơn giản).
2. **Không tự huấn luyện mô hình AI nền tảng (LLM/Deep Learning từ đầu):**
   - Không thu thập dữ liệu lớn để train/fine-tune mô hình riêng; chỉ sử dụng API AI có sẵn (như Gemini/OpenAI API hoặc mô hình mã nguồn mở có sẵn) kết hợp kỹ thuật Prompt Engineering và luật ràng buộc thời gian.
3. **Không xây dựng hệ thống mạng xã hội, học nhóm trực tuyến hoặc gia sư AI đa phương tiện:**
   - Không có tính năng chat cộng đồng giữa sinh viên, gọi video, chấm bài tự luận hay nhận diện cảm xúc qua camera.
4. **Không triển khai ứng dụng di động native đa nền tảng lên kho ứng dụng:**
   - Không phát hành lên App Store / Google Play và không thiết kế hạ tầng chịu tải quy mô lớn (production high-availability cho hàng nghìn người dùng đồng thời).
5. **Không tích hợp thanh toán trực tuyến hoặc quản trị doanh nghiệp:**
   - Không có cổng thanh toán, gói cước trả phí hay trang quản trị đa tổ chức.

---

## 4. Các Giả Định (Assumptions)

Dự án được lập kế hoạch và thực hiện dựa trên các giả định sau:

1. **Về đối tượng khảo sát và thử nghiệm:** Sinh viên trong trường/khoa sẵn sàng tham gia trả lời phiếu khảo sát nhu cầu và thử nghiệm bản prototype để nhóm thu thập số liệu đánh giá khách quan.
2. **Về dữ liệu đầu vào:** Người dùng (sinh viên) cung cấp thông tin lịch học cố định, deadline và thời gian rảnh tương đối chính xác để AI có cơ sở lập kế hoạch hợp lý.
3. **Về dịch vụ AI bên thứ ba:** Các dịch vụ AI API sử dụng cho bản demo hoạt động ổn định và gói miễn phí (Free Tier) hoặc hạn mức sinh viên đủ đáp ứng nhu cầu phát triển, kiểm thử và trình diễn bảo vệ.
4. **Về phối hợp nhóm:** Tất cả 4 thành viên duy trì tham gia họp định kỳ, tuân thủ phân công trên GitHub (nhánh `nhom10-66httt1`) và hoàn thành gói công việc đúng hạn để không làm tắc nghẽn giai đoạn sau.
5. **Về định hướng học thuật:** Giảng viên hướng dẫn sẵn sàng phản hồi định kỳ giúp nhóm kịp thời điều chỉnh nội dung nghiên cứu và phạm vi nếu cần.

---

## 5. Các Ràng Buộc (Constraints)

### 5.1. Ràng buộc về Thời gian (Time Constraints)
- Dự án phải hoàn thành toàn bộ các giai đoạn từ khởi động, nghiên cứu, thiết kế, xây dựng prototype đến kiểm thử và báo cáo **trong khuôn khổ thời gian của học kỳ / đợt thực hiện đề tài NCKH** theo lịch của giảng viên và nhà trường.
- Mọi tính năng bổ sung ngoài mục 3.1 nếu phát sinh quá nửa sau thời gian thực hiện sẽ bị từ chối hoặc chuyển sang mục "Hướng phát triển" để đảm bảo đúng hạn nộp bài.

### 5.2. Ràng buộc về Nhân lực (Resource Constraints)
- Đội ngũ thực hiện gồm **4 sinh viên lớp `66HTTT1`** (Hoàng Thị Anh Thư, Vũ Thị Ánh, Nguyễn Quang Huy, Hoàng Lã Gia Huy), đồng thời phải tham gia học tập các học phần khác song song trong học kỳ.
- Các thành viên phải kiêm nhiệm nhiều vai trò (BA, Planner, Dev, QA/Risk), nên quy mô kỹ thuật của prototype phải giữ ở mức tinh gọn, khả thi với năng lực hiện tại của nhóm.

### 5.3. Ràng buộc về Công nghệ & Hạ tầng (Technology & Budget Constraints)
- **Ngân sách bằng 0 (hoặc tối thiểu):** Nhóm sử dụng hoàn toàn công cụ, thư viện mã nguồn mở, nền tảng lưu trữ GitHub, công cụ thiết kế miễn phí (Figma/Draw.io) và dịch vụ AI API/hosting ở gói miễn phí (Free Tier).
- **Giới hạn tài nguyên AI & phần cứng:** Không có máy chủ GPU riêng; phụ thuộc giới hạn số lượt gọi (rate limit) và kích thước ngữ cảnh (context window) của API miễn phí, do đó phải thiết kế cơ chế kiểm soát prompt gọn nhẹ và xử lý lỗi khi API quá tải.
- **Tương thích môi trường:** Bản prototype ưu tiên chạy ổn định trên trình duyệt Web phổ biến (Chrome/Edge) ở môi trường local hoặc cloud demo cơ bản, tuân thủ quy định lưu trữ và không đưa tệp nhạy cảm (`.env`, API key) lên kho GitHub chung.
