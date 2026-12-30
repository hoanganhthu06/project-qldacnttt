# 03. CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS)

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm thực hiện:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người biên soạn:** Nguyễn Quang Huy (MSV: `2451160790` — Planner/Dev)
- **Phiên bản phạm vi áp dụng:** V1.0 (MVP – 6 hạng mục Must-Have)
- **Tài liệu liên kết:** `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `04_raci_va_kiem_soat_pham_vi.md`

---

## 1. Nguyên tắc phân rã

- Gồm 3 cấp: Cấp 1 là Dự án, Cấp 2 là Giai đoạn/Hạng mục (6 hạng mục), Cấp 3 là Gói công việc — Work Package (18 gói `1.1.1` $\rightarrow$ `6.2.1`, bao phủ 100% phạm vi In-Scope V1.0).
- Mỗi gói công việc có mã WBS duy nhất, đầu ra cụ thể gắn trực tiếp với danh mục Deliverables (`D1.1`–`D6.2`) tại `02_tuyen_bo_pham_vi.md`.
- Tên gọi và mã số của 18 gói công việc Cấp 3 dưới đây được dùng thống nhất giữa **Sơ đồ cây WBS**, **Từ điển WBS** và **Ma trận RACI** ở tệp `04_raci_va_kiem_soat_pham_vi.md`.

---

## 2. Sơ đồ cây WBS

```text
0. Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
├── 1. Quản lý dự án
│   ├── 1.1 Khởi động và lập kế hoạch
│   │   ├── 1.1.1 Thống nhất đề tài và phạm vi
│   │   └── 1.1.2 Lập kế hoạch tiến độ và phân công
│   └── 1.2 Giám sát và kiểm soát
│       ├── 1.2.1 Họp nhóm và biên bản
│       └── 1.2.2 Báo cáo tiến độ và kiểm soát thay đổi
├── 2. Nghiên cứu và phân tích yêu cầu
│   ├── 2.1 Khảo sát tổng quan
│   │   ├── 2.1.1 Tổng quan tài liệu và nghiên cứu liên quan
│   │   └── 2.1.2 Khảo sát giải pháp tương tự
│   └── 2.2 Phân tích yêu cầu
│       ├── 2.2.1 Thu thập yêu cầu người dùng
│       └── 2.2.2 Đặc tả yêu cầu chức năng và phi chức năng
├── 3. Thiết kế
│   ├── 3.1 Thiết kế hệ thống
│   │   ├── 3.1.1 Thiết kế kiến trúc tổng thể
│   │   └── 3.1.2 Thiết kế cơ sở dữ liệu
│   └── 3.2 Thiết kế giao diện
│       └── 3.2.1 Thiết kế wireframe và giao diện người dùng
├── 4. Xây dựng sản phẩm mẫu (prototype)
│   ├── 4.1 Phát triển Backend
│   │   └── 4.1.1 Xây dựng API và xử lý nghiệp vụ
│   ├── 4.2 Phát triển Frontend
│   │   └── 4.2.1 Xây dựng giao diện và kết nối API
│   └── 4.3 Tích hợp
│       └── 4.3.1 Tích hợp và triển khai bản demo
├── 5. Kiểm thử và đánh giá
│   ├── 5.1 Kiểm thử
│   │   └── 5.1.1 Lập kịch bản và thực hiện kiểm thử
│   └── 5.2 Đánh giá kết quả
│       └── 5.2.1 Phân tích kết quả và hoàn thiện sản phẩm
└── 6. Báo cáo và bàn giao
    ├── 6.1 Hoàn thiện tài liệu
    │   └── 6.1.1 Viết báo cáo tổng kết
    └── 6.2 Bảo vệ
        └── 6.2.1 Chuẩn bị slide và thuyết trình
```

---

## 3. Từ điển WBS

| Mã WBS | Tên gói công việc *(khớp 1-1 Sơ đồ cây & RACI)* | Mô tả công việc cụ thể cho đề tài AI Study Planner | Đầu ra dự kiến *(Deliverable)* |
| :---: | :--- | :--- | :--- |
| `1.1.1` | Thống nhất đề tài và phạm vi | Chốt tên đề tài NCKH, mục tiêu SMART, danh sách bên liên quan và ranh giới 6 tính năng Must-Have V1.0 / Out-of-Scope. | `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md` (`D1.1`) |
| `1.1.2` | Lập kế hoạch tiến độ và phân công | Phân rã WBS 3 cấp (18 gói), xây dựng từ điển WBS, ma trận RACI, quy trình Change Request và lập kế hoạch tiến độ tổng thể. | `03_wbs_phan_ra_cong_viec.md`, `04_raci_va_kiem_soat_pham_vi.md`, kế hoạch tiến độ (`D1.1`) |
| `1.2.1` | Họp nhóm và biên bản | Tổ chức họp nhóm định kỳ hằng tuần để rà soát tiến độ, giải quyết vướng mắc kỹ thuật/học thuật và chốt đầu việc tuần mới. | Bộ biên bản họp nhóm định kỳ (`D1.2`) |
| `1.2.2` | Báo cáo tiến độ và kiểm soát thay đổi | Theo dõi tiến độ các gói WBS, cập nhật Risk Register và tiếp nhận/đánh giá các phiếu Change Request theo bộ lọc MoSCoW. | Báo cáo tiến độ định kỳ, Nhật ký thay đổi & phiếu CR (`D1.2`) |
| `2.1.1` | Tổng quan tài liệu và nghiên cứu liên quan | Đọc, phân tích và tổng hợp tối thiểu 5 tài liệu/bài báo khoa học về cá nhân hóa học tập và thuật toán/AI gợi ý lịch học. | Báo cáo tổng quan tài liệu & bảng tổng hợp nguồn tham khảo (`D2.1`) |
| `2.1.2` | Khảo sát giải pháp tương tự | Trải nghiệm và so sánh ưu/nhược điểm tối thiểu 3 ứng dụng hiện có (Notion, Google Calendar, Todoist, các app Study Planner) để chỉ ra khoảng trống nghiên cứu. | Bảng so sánh giải pháp tương tự & định vị giá trị AI (`D2.1`) |
| `2.2.1` | Thu thập yêu cầu người dùng | Thiết kế bảng hỏi và khảo sát sinh viên (tối thiểu 30 phản hồi hợp lệ) về thói quen tự học, thời khóa biểu, giờ rảnh và kỳ vọng về lịch học AI. | Bộ dữ liệu khảo sát đã làm sạch & tổng hợp nhu cầu (`D2.2`) |
| `2.2.2` | Đặc tả yêu cầu chức năng và phi chức năng | Chuẩn hóa các yêu cầu thành tài liệu SRS cho 6 tính năng Must-Have V1.0 (Use Case, phân mức MoSCoW, tiêu chí phản hồi AI ≤ 10s). | Tài liệu đặc tả yêu cầu SRS (`D2.2`) |
| `3.1.1` | Thiết kế kiến trúc tổng thể | Xác định stack công nghệ Web (`Frontend – Backend – AI Service – Database`), luồng dữ liệu, cơ chế Prompt/ràng buộc thời gian và đặc tả API. | Sơ đồ kiến trúc tổng thể & đặc tả REST API (`D3.1`) |
| `3.1.2` | Thiết kế cơ sở dữ liệu | Thiết kế ERD đạt chuẩn tối thiểu 3NF cho các thực thể cốt lõi (Sinh viên, Môn học, Nhiệm vụ/Lịch học, Kế hoạch AI, Nhật ký tiến độ) và viết script SQL. | Sơ đồ ERD 3NF & script khởi tạo CSDL (`D3.1`) |
| `3.2.1` | Thiết kế wireframe và giao diện người dùng | Vẽ wireframe và luồng người dùng cho các màn hình cốt lõi (Đăng nhập, Hồ sơ & TKB, Thiết lập mục tiêu, Lịch học AI tuần/ngày, Dashboard tiến độ). | Bộ thiết kế Wireframe / UI Prototype (`D3.2`) |
| `4.1.1` | Xây dựng API và xử lý nghiệp vụ | Lập trình Backend REST API, xác thực người dùng, quản lý môn học/TKB/mục tiêu và module gọi AI API kết hợp kiểm tra chống trùng giờ cố định. | Mã nguồn Backend API & module AI chạy được (`D4.1`) |
| `4.2.1` | Xây dựng giao diện và kết nối API | Lập trình các màn hình Web, giao diện lịch học tuần/ngày cho phép chỉnh sửa phiên học, Dashboard tiến độ và ghép nối API Backend. | Mã nguồn Frontend Web hoàn chỉnh luồng chính (`D4.1`) |
| `4.3.1` | Tích hợp và triển khai bản demo | Ghép nối End-to-End Frontend – Backend – CSDL – AI API, kiểm tra chạy thử ổn định và triển khai môi trường demo (local/cloud). | Bản sản phẩm mẫu (Prototype) hoạt động ở mức demo (`D4.1`) |
| `5.1.1` | Lập kịch bản và thực hiện kiểm thử | Xây dựng bộ Test Case cho 6 tính năng Must-Have, kiểm thử biên chống trùng lịch cố định, tốc độ phản hồi AI và ghi nhận danh sách lỗi. | Bộ Test Case, kết quả kiểm thử & danh sách lỗi (`D5.1`) |
| `5.2.1` | Phân tích kết quả và hoàn thiện sản phẩm | Khắc phục 100% lỗi nghiêm trọng (Critical/High), tổ chức đánh giá thử nghiệm trên nhóm sinh viên mục tiêu và cập nhật lại tài liệu. | Báo cáo đánh giá thử nghiệm & bản Prototype đã sửa lỗi (`D5.1`) |
| `6.1.1` | Viết báo cáo tổng kết | Tổng hợp toàn bộ nội dung nghiên cứu, phân tích, thiết kế, cài đặt, kiểm thử và hồ sơ quản lý dự án thành báo cáo NCKH hoàn chỉnh. | Báo cáo tổng kết đề tài NCKH (`D6.1`) |
| `6.2.1` | Chuẩn bị slide và thuyết trình | Thiết kế slide tóm tắt kết quả NCKH, chuẩn bị kịch bản demo trực tiếp (kèm phương án dự phòng), bộ câu hỏi Q&A và tập thuyết trình nhóm. | Bộ slide thuyết trình & kịch bản bảo vệ (`D6.2`) |

---

## 4. Ghi chú kiểm soát WBS

- Cấu trúc 18 gói công việc Cấp 3 (`1.1.1` $\rightarrow$ `6.2.1`) là đường cơ sở (WBS Baseline) áp dụng cho phiên bản **V1.0 (MVP)**; không đưa các hạng mục thuộc danh sách **Out-of-Scope** (`02_tuyen_bo_pham_vi.md` Mục 3.2) vào cây WBS.
- Mọi đề xuất bổ sung, tách nhỏ hoặc lược bỏ gói công việc sau khi chốt Baseline đều phải thực hiện theo quy trình **Change Request** tại `04_raci_va_kiem_soat_pham_vi.md`.
