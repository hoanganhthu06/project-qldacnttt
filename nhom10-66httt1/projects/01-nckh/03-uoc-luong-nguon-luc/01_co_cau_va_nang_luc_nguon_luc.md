# CƠ CẤU VÀ NĂNG LỰC NGUỒN LỰC

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm:** nhom10-66httt1
- **Người biên soạn:** Nguyễn Quang Huy

## 1. Cơ cấu nguồn lực (RBS)

| Nhóm nguồn lực | Thành phần cần có | Đơn vị đo |
| :-- | :-- | :-- |
| 1. Nhân lực | Các vai trò PM, BA, Dev, QA; kỹ năng; quỹ giờ khả dụng | Giờ công |
| 2. Hạ tầng và thiết bị | Máy cá nhân, Cloud/Colab/VPS, hosting CSDL | GB RAM, giờ GPU, tháng thuê |
| 3. Phần mềm, công cụ, dữ liệu | IDE, công cụ quản lý dự án, thư viện, API, nguồn dữ liệu | Số tài khoản, GB |
| 4. Ngân sách và dự phòng | Chi phí trực tiếp, nhân công quy đổi, dự phòng 10–20% | VNĐ |

## 2. Nhân lực và vai trò

| STT | Họ và tên | Vai trò dự án | Gói WBS chính phụ trách (theo RACI) |
| :-: | :-- | :-- | :-- |
| 1 | Hoàng Thị Anh Thư (nhóm trưởng) | PM | 1.1.1, 1.1.2, 1.2.1, 1.2.2, 6.1.1, 6.2.1 |
| 2 | Vũ Thị Ánh | BA | 2.1.1, 2.1.2, 2.2.1, 2.2.2, 3.2.1 |
| 3 | Hoàng Lã Gia Huy | QA | 4.3.1, 5.1.1, 5.2.1 |
| 4 | Nguyễn Quang Huy | Dev | 3.1.1, 3.1.2, 4.1.1, 4.2.1 |

## 3. Ma trận kỹ năng (Skill Matrix)

Thang điểm tự đánh giá: 1 = mới biết, 2 = làm được có hướng dẫn, 3 = làm độc lập, 4 = thành thạo, 5 = có thể hướng dẫn người khác.

| Thành viên | Thu thập và xử lý dữ liệu | Thiết kế hệ thống/CSDL | Backend | Frontend | Kiểm thử | Viết báo cáo/thuyết trình | Quản lý dự án |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| Hoàng Thị Anh Thư | 4 | 3 | 3 | 3 | 3 | 3 | 4 |
| Vũ Thị Ánh | 4 | 3 | 3 | 3 | 3 | 4 | 4 |
| Hoàng Lã Gia Huy | 4 | 2 | 3 | 2 | 3 | 3 | 2 |
| Nguyễn Quang Huy | 3 | 3 | 4 | 4 | 3 | 2 | 2 |

Nhận xét ngắn: kỹ năng nào cả nhóm còn yếu (điểm tối đa dưới 3), kỹ năng nào chỉ một người có điểm từ 3 trở lên (nguy cơ Single Point of Failure). Phần phân tích chi tiết nằm ở tệp 03.

## 4. Quỹ giờ khả dụng (Available Hours)

Công thức: `Available Hours = Số tuần x Giờ rảnh/tuần x Focus Factor`

**Cách xác định các thông số**

- Số tuần: đếm từ ngày bắt đầu đến hạn nộp cuối, trừ các tuần thi giữa kỳ, cuối kỳ và tuần nghỉ lễ.
- Giờ rảnh/tuần: số giờ thực tế mỗi người dành cho học phần này (đã trừ lịch học chính khóa, lịch thi, việc cá nhân), do từng thành viên tự khai.
- Focus Factor: 0.75 cho cả nhóm, riêng người có lịch học dày dùng 0.70. Lý do chọn: đã trừ thời gian họp, chờ phối hợp và xử lý lỗi vặt nên không thể làm việc với hiệu suất 100%.

**Thông tin thời gian dự án**

- Thời gian thực hiện: từ [ngày bắt đầu] đến [ngày kết thúc], tổng [N] tuần.
- Các tuần đã trừ: [ví dụ: tuần 5 thi giữa kỳ].

**Bảng quỹ giờ**

| Thành viên | Số tuần làm được | Giờ rảnh/tuần (đã trừ lịch học, thi, bận) | Focus Factor | Available Hours |
| :-- | :-: | :-: | :-: | :-: |
| Hoàng Thị Anh Thư | 7 | 8 | 0.75 | 42 |
| Vũ Thị Ánh | 7 | 8 | 0.75 | 42 |
| Hoàng Lã Gia Huy | 7 | 6 | 0.70 | 29 |
| Nguyễn Quang Huy | 7 | 10 | 0.75 | 52 |
| **Tổng nhóm** | | | | 165 |

Cách tính mẫu: 7 tuần x 10 giờ x 0.75 = 52,5, làm tròn 52 giờ.

## 5. Hạ tầng, phần mềm và dữ liệu hiện có

| Hạng mục | Hiện có | Giới hạn | Miễn phí hay trả phí | Phương án dự phòng |
| :-- | :-- | :-- | :-- | :-- |
| Máy cá nhân (4 thành viên) | Laptop Windows 10/11, tối thiểu Core i5, RAM 8 GB, không có GPU rời | Không huấn luyện được mô hình lớn; đủ để lập trình web và chạy thử | Đã có sẵn | Chạy demo trên máy của thành viên có cấu hình cao nhất |
| Cloud/hosting/CSDL | Hosting miễn phí (Render/Vercel) cho bản demo; CSDL MySQL chạy cục bộ | Gói miễn phí giới hạn khoảng 512 MB RAM, dịch vụ tự ngủ khi không có truy cập | Miễn phí | Chạy cục bộ bằng XAMPP hoặc Docker khi bảo vệ |
| Công cụ quản lý và mã nguồn | GitHub, GitHub Projects, VS Code, Figma (gói miễn phí), Google Drive | 4 tài khoản GitHub; Figma miễn phí tối đa 3 tệp thiết kế | Miễn phí | Vẽ wireframe bằng draw.io nếu hết hạn mức Figma |
| Thư viện, framework, API | React (Vite) và Bootstrap 5 cho giao diện, Node.js/Express cho backend, MySQL | Chỉ dùng thư viện mã nguồn mở; chưa dùng API trả phí | Miễn phí | Thay bằng thư viện tương đương nếu gặp lỗi tương thích |
| Dữ liệu | Khảo sát bằng Google Forms (khoảng 50–100 phiếu) và dữ liệu mẫu tự tạo | Dưới 100 MB; không có dữ liệu cá nhân nhạy cảm | Miễn phí | Dùng dữ liệu mẫu tự sinh nếu không đủ số phiếu khảo sát |

## 6. Ngân sách sơ bộ

Đây là số tạm tính. Tổng giờ công (E) sẽ được cập nhật theo bảng PERT ở tệp 02.

| Khoản mục | Cơ sở tính | Thành tiền (VNĐ) |
| :-- | :-- | :-: |
| Chi phí trực tiếp | In báo cáo 4 bản x 50.000 VNĐ; hosting, tên miền, API dùng gói miễn phí | 200.000 |
| Nhân công quy đổi (giả định) | 120 giờ công x 50.000 VNĐ/giờ (đơn giá trung bình giả định theo vai trò PM, BA, Dev, QA) | 6.000.000 |
| Dự phòng rủi ro (15%) | 15% x chi phí nhân công quy đổi | 900.000 |
| **Tổng** | | **7.100.000** |

Lưu ý: chi phí nhân công quy đổi chỉ là giả định để thực hành lập dự toán, không phải tiền chi thật. Chi phí thật của nhóm chỉ gồm khoản in ấn.
