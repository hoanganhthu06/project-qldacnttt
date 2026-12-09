# CƠ CẤU VÀ NĂNG LỰC NGUỒN LỰC

- **Đề tài NCKH:** [TÊN ĐỀ TÀI]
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
| Hoàng Thị Anh Thư | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Vũ Thị Ánh | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Hoàng Lã Gia Huy | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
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
| Máy cá nhân (4 thành viên) | [cấu hình thấp nhất nhóm: CPU, RAM, GPU nếu có] | [ ] | Đã có | [ ] |
| Cloud/hosting/CSDL | [Colab/Kaggle/VPS/hosting] | [giờ GPU, GB] | [ ] | [ ] |
| Công cụ quản lý và mã nguồn | GitHub, GitHub Projects, [VS Code...] | 4 tài khoản | Miễn phí | |
| Thư viện, framework, API | [ ] | [ ] | [ ] | [ ] |
| Dữ liệu | [nguồn, hợp pháp hay tự thu thập] | [GB, số bản ghi] | [ ] | [ ] |

## 6. Ngân sách sơ bộ

| Khoản mục | Cơ sở tính | Thành tiền (VNĐ) |
| :-- | :-- | :-: |
| Chi phí trực tiếp (hosting, API, tên miền, in ấn...) | [ ] | [ ] |
| Nhân công quy đổi (giả định theo vai trò) | [số giờ x đơn giá giả định] | [ ] |
| Dự phòng rủi ro ([10–20]% tổng E) | Lấy từ tệp 02 | [ ] |
| **Tổng** | | [ ] |
