# 01 — QUAN HỆ PHỤ THUỘC VÀ THỜI LƯỢNG

- **Tên nhóm:** `nhom10-66httt1`
- **Lớp:** `66HTTT1`
- **Tên đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhánh làm bài:** `nhom10-66httt1`
- **Ngày bắt đầu dự án (Ngày 0):** `02/11/2026`
- **Hạn chót mục tiêu:** `12/01/2027`
- **Tổng khung lịch:** `72` ngày lịch kể cả hai đầu mốc
- **Kho Fork:** [https://github.com/hoanganhthu06/project-qldacnttt](https://github.com/hoanganhthu06/project-qldacnttt)
- **GitHub Project:** [https://github.com/users/hoanganhthu06/projects/7](https://github.com/users/hoanganhthu06/projects/7)

## 0.2. Kiểm tra đầu vào từ TH1–TH3

| Tài liệu đầu vào | Vị trí đối chiếu trong kho | Đã có? | Ghi chú |
| :-- | :-- | :--: | :-- |
| Cây WBS 3 cấp, 100% In-Scope | `01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md` | [x] | 18 gói WBS Cấp 3, từ `1.1.1` đến `6.2.1` |
| GitHub Issues khớp 1–1 với WBS | `02-github-projects/02_bang_anh_xa_wbs_issues.md` | [x] | 18 Issues `#1`–`#18`, có bảng phụ thuộc và ngày Roadmap |
| Available Hours và lịch tuần thi | `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` | [x] | Tổng Available Hours `290h`; Tuần 5 và Tuần 9 giảm công suất |
| Bảng PERT (`E`, `sigma`, `V`) | `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` | [x] | Đủ 18 gói, tổng Effort `249.5h` |
| Phân công sau cân bằng tải | `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` | [x] | Utilization sau cân bằng `79.5%–90.0%`, không ai quá tải |

## 1. Quy ước lịch làm việc

Đơn vị thống nhất là **ngày lịch**; mốc khởi đầu là Ngày 0 tại `02/11/2026`. Công thức:

\[
D_{\text{tuần}}=\frac{E}{\sum \text{Giờ khả dụng/tuần của các thành viên trực tiếp làm gói}}
\]

\[
D=\lceil D_{\text{tuần}}\times 7\rceil
\]

Không quy đổi Effort bằng cách chia cho 8 giờ/ngày.

### 1.1. Quỹ giờ/tuần hiệu dụng

| Thành viên | Vai trò | Giờ rảnh/tuần | Focus Factor | Giờ hiệu dụng/tuần |
| :-- | :-- | --: | --: | --: |
| Hoàng Thị Anh Thư | PM | 12 | 0.75 | **9.00 h/w** |
| Vũ Thị Ánh | BA | 12 | 0.75 | **9.00 h/w** |
| Hoàng Lã Gia Huy | Risk & QA | 10 | 0.70 | **7.00 h/w** |
| Nguyễn Quang Huy | Planner/Dev | 15 | 0.75 | **11.25 h/w** |

### 1.2. Khung lịch, tuần thi và giãn Duration

| Giai đoạn / tuần | Khoảng thời gian | Trạng thái | Quỹ nhóm TB/tuần | Tác động |
| :-- | :-- | :-- | --: | :-- |
| Tuần 1–4 | 02/11/2026 – 29/11/2026 | Bình thường | 36.25 h/tuần | Hoàn tất khởi động, phân tích, SRS và thiết kế |
| Tuần 5 | 30/11/2026 – 06/12/2026 | Thi giữa kỳ | Còn khoảng 50% quỹ bình thường | Ưu tiên họp/rà soát nhẹ; các gói chưa bắt đầu được bố trí sang tuần sau |
| Tuần 6–8 | 07/12/2026 – 27/12/2026 | Bình thường | 36.25 h/tuần | Cao điểm xây dựng, tích hợp và kiểm thử |
| Tuần 9 | 28/12/2026 – 03/01/2027 | Nghỉ Tết Dương lịch / ôn thi cuối kỳ | Còn khoảng 40% quỹ bình thường | Chỉ xử lý công việc có thể tiếp tục; giãn Duration nếu gói trùng giai đoạn này |
| Tuần 10–11 | 04/01/2027 – 12/01/2027 | Bình thường / chạy bảo vệ | 36.25 h/tuần | Chín ngày lịch cuối của khung dự án; hoàn thiện, đánh giá, báo cáo và bảo vệ |

### Cách tính Duration có xét tuần giảm công suất

Ngày bắt đầu dùng để kiểm tra giao với tuần thi được lấy từ cột `Start Date` trong bảng ánh xạ GitHub Issues của TH2. Với `D_bình_thường = E / quỹ giờ/tuần × 7`, Duration được tính là số ngày lịch nguyên nhỏ nhất `n` sao cho tổng công suất tích lũy từ ngày bắt đầu đạt ít nhất `D_bình_thường` ngày công suất bình thường: mỗi ngày bình thường tính `1`, mỗi ngày Tuần 5 tính `0.5`, mỗi ngày Tuần 9 tính `0.4`. Cách tính này chỉ giảm phần thời gian thực sự rơi vào tuần thi/nghỉ, không giảm toàn bộ gói chỉ vì có giao một phần.

Các gói quản lý `1.2.1` và `1.2.2` là hoạt động lặp/định kỳ trên toàn khung dự án; Duration trong bảng là tổng ngày công việc tương đương theo Effort, không phải một khoảng liên tục. Phần giảm công suất của các tuần 5 và 9 phải được thể hiện khi phân kỳ các lần họp/báo cáo trong lịch chi tiết.

## 2. Quy đổi Effort → Duration cho 100% WBS Cấp 3

E lấy nguyên trực tiếp từ bảng PERT TH3; quỹ giờ/tuần là tổng giờ hiệu dụng của các thành viên trực tiếp phụ trách gói. Start Date lấy từ Roadmap TH2; D đã tính phần công suất giảm của các ngày trùng tuần thi/nghỉ như quy tắc trên.

| Mã WBS | Issue | Tên gói công việc | Phụ trách trực tiếp | E (h) | Quỹ giờ/tuần (h/w) | Start Date TH2 | D_tuần | Trùng thi? | D (ngày) |
| :-- | :--: | :-- | :-- | --: | --: | :--: | --: | :-- | --: |
| `1.1.1` | `#8` | Thống nhất đề tài và phạm vi | Anh Thư, Vũ Ánh | 5.33 | 18.00 | 02/11/2026 | 0.30 | Không | **3** |
| `1.1.2` | `#9` | Lập kế hoạch tiến độ và phân công | Anh Thư, Quang Huy | 7.50 | 20.25 | 04/11/2026 | 0.37 | Không | **3** |
| `1.2.1` | `#10` | Họp nhóm, biên bản và họp rủi ro | Cả 4 thành viên | 21.00 | 36.25 | 02/11/2026* | 0.58 | Có – lặp định kỳ qua Tuần 5 và 9 | **5** |
| `1.2.2` | `#11` | Báo cáo tiến độ, rủi ro và kiểm soát thay đổi | Gia Huy, Anh Thư | 8.67 | 16.00 | 07/11/2026* | 0.54 | Có – cập nhật định kỳ qua Tuần 5 và 9 | **4** |
| `2.1.1` | `#12` | Tổng quan tài liệu và nghiên cứu liên quan | Vũ Ánh, Anh Thư | 11.67 | 18.00 | 09/11/2026 | 0.65 | Không | **5** |
| `2.1.2` | `#13` | Khảo sát giải pháp tương tự | Vũ Ánh | 6.33 | 9.00 | 11/11/2026 | 0.70 | Không | **5** |
| `2.2.1` | `#14` | Thu thập và làm sạch dữ liệu khảo sát | Vũ Ánh, Anh Thư, Gia Huy | 9.50 | 25.00 | 12/11/2026 | 0.38 | Không | **3** |
| `2.2.2` | `#15` | Đặc tả yêu cầu chức năng và phi chức năng | Vũ Ánh, Anh Thư | 11.50 | 18.00 | 16/11/2026 | 0.64 | Không | **5** |
| `3.1.1` | `#16` | Thiết kế kiến trúc và thử nghiệm AI API | Nguyễn Quang Huy | 10.67 | 11.25 | 20/11/2026 | 0.95 | Không | **7** |
| `3.1.2` | `#17` | Thiết kế cơ sở dữ liệu | Nguyễn Quang Huy | 8.50 | 11.25 | 26/11/2026 | 0.76 | Có – 3 ngày Tuần 5 ở 50%; tính cả phần trùng | **7** |
| `3.2.1` | `#18` | Thiết kế wireframe và giao diện người dùng | Vũ Ánh | 11.50 | 9.00 | 23/11/2026 | 1.28 | Có – 4 ngày Tuần 5 ở 50%; tính cả phần trùng | **11** |
| `4.1.1` | `#1` | Xây dựng API, thuật toán lập lịch và tích hợp AI | Quang Huy, Anh Thư | 36.33 | 20.25 | 10/12/2026 | 1.79 | Không | **13** |
| `4.2.1` | `#2` | Xây dựng giao diện React và kết nối API | Cả 4 thành viên | 30.50 | 36.25 | 14/12/2026 | 0.84 | Không | **6** |
| `4.3.1` | `#3` | Tích hợp E2E và triển khai bản demo | Gia Huy, Quang Huy, Anh Thư | 13.00 | 27.25 | 28/12/2026 | 0.48 | Có – Tuần 9 (7 ngày ở 40%); tính cả phần trùng | **8** |
| `5.1.1` | `#4` | Lập kịch bản và thực hiện kiểm thử | Hoàng Lã Gia Huy | 12.50 | 7.00 | 02/01/2027 | 1.79 | Có – 2 ngày Tuần 9 ở 40%; tính cả phần trùng | **14** |
| `5.2.1` | `#5` | Phân tích kết quả, sửa lỗi và cập nhật tài liệu | Cả 4 thành viên | 16.00 | 36.25 | 05/01/2027 | 0.44 | Không – bắt đầu Tuần 10 | **4** |
| `6.1.1` | `#6` | Viết báo cáo tổng kết NCKH | Anh Thư, Vũ Ánh | 17.50 | 18.00 | 04/01/2027 | 0.97 | Không – bắt đầu Tuần 10 | **7** |
| `6.2.1` | `#7` | Chuẩn bị slide, kịch bản demo và bảo vệ | Cả 4 thành viên | 11.50 | 36.25 | 08/01/2027 | 0.32 | Không – Tuần 10–11 | **3** |

**Kiểm chứng:** 18/18 gói WBS Cấp 3 đều có đầy đủ Issue, E, quỹ giờ, D và không có gói Out-of-Scope.

\* Gói định kỳ: Start Date dùng để nhận diện khoảng hoạt động Roadmap; D là tổng ngày công suất tương đương và không được hiểu là thời lượng liên tục.

**Ảnh hưởng đến kế hoạch hiện tại:** Các Duration hiệu chỉnh của `4.3.1` và `5.1.1` dài hơn khoảng thời gian Roadmap TH2 đang gán cho các Issue này. Do đó ngày kết thúc/mốc dự án hiện tại chưa được xác nhận khả thi; tệp 02 và 03 cần tính lại CPM/Gantt từ các Duration đã hiệu chỉnh, thay vì giữ nguyên Target Date cũ.

## 3. Quan hệ phụ thuộc PDM

Ký hiệu: FS = kết thúc–bắt đầu; SS = bắt đầu–bắt đầu; FF = kết thúc–kết thúc; SF = bắt đầu–kết thúc; Lag dương làm trễ, Lead âm làm sớm.

| Mã WBS | Tên gói công việc | Tiền nhiệm | Loại quan hệ (từng tiền nhiệm) | Lead/Lag | Lý do phụ thuộc kỹ thuật |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `1.1.1` | Thống nhất đề tài và phạm vi | — | — | 0 | Gói khởi đầu; chốt đề tài, mục tiêu và phạm vi |
| `1.1.2` | Lập kế hoạch tiến độ và phân công | `1.1.1` | FS | 0 | WBS, Issue và phân công chỉ lập sau khi phạm vi được chốt |
| `1.2.1` | Họp nhóm và biên bản | `1.1.1` | FS | 0 | Nhịp họp định kỳ bắt đầu sau khi đề tài được thống nhất; khớp Issue `#10` phụ thuộc `#8` |
| `1.2.2` | Báo cáo tiến độ và kiểm soát thay đổi | `1.1.2`, `1.2.1` | FS; SS | 0; +5 ngày | Cần kế hoạch theo dõi; báo cáo định kỳ bắt đầu sau khi nhịp họp đã chạy được một tuần |
| `2.1.1` | Tổng quan tài liệu và nghiên cứu liên quan | `1.1.1` | FS | 0 | Nghiên cứu nền bắt đầu sau khi đề tài/phạm vi đã chốt |
| `2.1.2` | Khảo sát giải pháp tương tự | `2.1.1` | SS | 0 | Phân tích app chạy song song với tổng quan tài liệu; Issue `#13` phụ thuộc `#12` |
| `2.2.1` | Thu thập và làm sạch dữ liệu khảo sát | `2.1.1`, `2.1.2` | FS; FS | 0; 0 | Khảo sát nhu cầu được thiết kế sau khi có cả nền nghiên cứu và đối chiếu giải pháp; khớp Issue `#14` phụ thuộc `#12`, `#13` |
| `2.2.2` | Đặc tả yêu cầu | `2.2.1` | FS | 0 | SRS cần kết quả khảo sát đã làm sạch |
| `3.1.1` | Thiết kế kiến trúc và thử nghiệm AI API | `2.2.2` | FS | 0 | Kiến trúc/API chỉ thiết kế sau khi yêu cầu được đặc tả |
| `3.1.2` | Thiết kế cơ sở dữ liệu | `2.2.2`, `3.1.1` | FS; FS | 0; 0 | ERD dựa trên SRS và kiến trúc hệ thống; khớp Issue `#17` phụ thuộc `#15`, `#16` |
| `3.2.1` | Thiết kế wireframe và giao diện | `2.2.2` | FS | 0 | Wireframe dựa trên use case và yêu cầu chức năng |
| `4.1.1` | Xây dựng API và tích hợp AI | `3.1.1`, `3.1.2` | FS; FS | 0; 0 | Backend cần kiến trúc, API và ERD đã chốt |
| `4.2.1` | Xây dựng giao diện React | `3.2.1` | FS | 0 | FE bắt đầu sau khi wireframe được chốt; API integration được hoàn tất trong gói E2E sau khi BE hoàn thành. Tách quan hệ để tránh gộp FS/SS mơ hồ; khớp Issue `#2` phụ thuộc `#18` |
| `4.3.1` | Tích hợp E2E và triển khai demo | `4.1.1`, `4.2.1` | FS; FS | 0; 0 | Chỉ ghép và deploy khi cả Backend và Frontend hoàn tất |
| `5.1.1` | Kiểm thử | `4.3.1` | FS | 0 | Bản demo phải chạy được trước khi lập và thực hiện Test Case |
| `5.2.1` | Phân tích kết quả và sửa lỗi | `5.1.1` | FS | 0 | Bug fixing và đánh giá hiệu quả dựa trên kết quả kiểm thử |
| `6.1.1` | Viết báo cáo tổng kết | `5.2.1`, `1.2.2` | FS; FF | 0; 0 | Báo cáo cần kết quả kiểm thử và log tiến độ/CR đã được chốt; quan hệ FF bảo đảm báo cáo không kết thúc trước gói cập nhật định kỳ |
| `6.2.1` | Chuẩn bị slide và bảo vệ | `6.1.1`, `5.2.1` | FS; FS | 0; 0 | Slide lấy nội dung từ báo cáo và cần bản sản phẩm đã hoàn thiện |

**Kiểm tra mạng PDM:**

- [x] Không có vòng lặp: không tồn chuỗi tiền nhiệm quay lại chính gói hoặc tạo chu trình.
- [x] Không có nút mồ côi: `1.2.2` nối tới `6.1.1` bằng FF; `2.1.2` nối tới `2.2.1`; mọi gói trừ `1.1.1` có tiền nhiệm và mọi gói trừ `6.2.1` có kế tiếp.
- [x] Quan hệ SS/FF và Lead/Lag có lý do kỹ thuật; `1.2.2 → 6.1.1` dùng FF `0`, `1.2.1 → 1.2.2` dùng SS `+5 ngày`; các quan hệ khác dùng Lag `0`.

**Lưu ý cho tệp 02:** Khi tính CPM, phải xử lý đúng quan hệ FF/SS và dùng Duration đã hiệu chỉnh ở bảng này; không áp dụng công thức FS-only cho toàn bộ mạng.

## 4. Đối chiếu nguồn lực và lịch thi

- Tài liệu Available Hours: `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md`
- Bảng PERT 18 gói: `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md`
- Cân bằng tải sau điều chuyển: Anh Thư `62.5h/72h (86.8%)`; Vũ Ánh `61.5h/72h (85.4%)`; Gia Huy `44.5h/56h (79.5%)`; Quang Huy `81.0h/90h (90.0%)`.
- Không thành viên nào vượt 100% tải sau cân bằng. Bảng tải chi tiết: `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md`.