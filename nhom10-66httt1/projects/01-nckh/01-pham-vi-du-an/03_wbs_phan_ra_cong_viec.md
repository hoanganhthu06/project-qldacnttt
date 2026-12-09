# CẤU TRÚC PHÂN RÃ CÔNG VIỆC (WBS)

- **Đề tài NCKH:** [XÂY DỰNG ỨNG DỤNG HỖ TRỢ LẬP KẾ HOẠCH HỌC TẬP CÁ NHÂN HOÁ CHO SINH VIÊN BẰNG AI]
- **Nhóm:** nhom10-66httt1
- **Học phần:** Quản Lý Dự Án Công Nghệ Thông Tin
- **Người biên soạn:** [Nguyễn Quang Huy]

## 1. Nguyên tắc phân rã

- Gồm 3 cấp: Cấp 1 là Dự án, Cấp 2 là Giai đoạn/Hạng mục, Cấp 3 là Gói công việc (Work Package).
- Mỗi gói công việc có một mã WBS duy nhất, có đầu ra cụ thể và kiểm tra được.
- Mã WBS này được dùng lại trong ma trận RACI ở tệp 04_raci_va_kiem_soat_pham_vi.md.

## 2. Sơ đồ cây WBS

```text
0. [TÊN ĐỀ TÀI]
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

## 3. Từ điển WBS

| Mã WBS | Tên gói công việc | Mô tả công việc | Đầu ra dự kiến |
| :-- | :-- | :-- | :-- |
| 1.1.1 | Thống nhất đề tài và phạm vi | Cả nhóm chốt tên đề tài, mục tiêu và ranh giới phạm vi | Tệp tổng quan và tuyên bố phạm vi |
| 1.1.2 | Lập kế hoạch tiến độ và phân công | Chia nhỏ công việc, ước lượng thời gian, giao người phụ trách | Bảng kế hoạch tiến độ, bảng phân công |
| 1.2.1 | Họp nhóm và biên bản | Họp định kỳ, ghi lại nội dung và việc cần làm | Biên bản họp |
| 1.2.2 | Báo cáo tiến độ và kiểm soát thay đổi | Theo dõi tiến độ, xử lý yêu cầu thay đổi phạm vi | Báo cáo tiến độ, phiếu Change Request |
| 2.1.1 | Tổng quan tài liệu | Đọc và tóm tắt các bài báo, đề tài liên quan | Bảng tổng hợp tài liệu tham khảo |
| 2.1.2 | Khảo sát giải pháp tương tự | Phân tích ưu nhược điểm của các hệ thống đang có | Bảng so sánh giải pháp |
| 2.2.1 | Thu thập yêu cầu người dùng | Khảo sát, phỏng vấn hoặc phát phiếu hỏi người dùng | Danh sách yêu cầu thu thập được |
| 2.2.2 | Đặc tả yêu cầu | Chuẩn hóa thành yêu cầu chức năng và phi chức năng | Tài liệu đặc tả yêu cầu |
| 3.1.1 | Thiết kế kiến trúc tổng thể | Xác định công nghệ, các thành phần và cách chúng giao tiếp | Sơ đồ kiến trúc hệ thống |
| 3.1.2 | Thiết kế cơ sở dữ liệu | Thiết kế các bảng và quan hệ dữ liệu | Sơ đồ ERD, script tạo CSDL |
| 3.2.1 | Thiết kế giao diện | Vẽ wireframe và giao diện các màn hình chính | Bản thiết kế giao diện |
| 4.1.1 | Xây dựng API và nghiệp vụ | Lập trình các chức năng phía máy chủ | Mã nguồn backend chạy được |
| 4.2.1 | Xây dựng giao diện | Lập trình giao diện và kết nối với API | Mã nguồn frontend chạy được |
| 4.3.1 | Tích hợp và triển khai demo | Ghép các phần, chạy thử toàn hệ thống | Bản demo hoạt động |
| 5.1.1 | Kiểm thử | Viết kịch bản kiểm thử, chạy và ghi nhận lỗi | Bảng kết quả kiểm thử, danh sách lỗi |
| 5.2.1 | Phân tích kết quả và hoàn thiện | Đánh giá theo tiêu chí nghiệm thu, sửa lỗi | Báo cáo đánh giá, bản sản phẩm đã sửa |
| 6.1.1 | Viết báo cáo tổng kết | Tổng hợp toàn bộ quá trình và kết quả | Báo cáo tổng kết |
| 6.2.1 | Chuẩn bị slide và thuyết trình | Làm slide, tập thuyết trình, chuẩn bị trả lời | Bộ slide, kịch bản thuyết trình |

## 4. Ghi chú

- Nội dung trên là khung chung cho đề tài có sản phẩm phần mềm. Nhóm cần chỉnh tên các gói công việc và đầu ra cho đúng với đề tài NCKH thật.
- Nếu đề tài thiên về nghiên cứu, khảo sát hơn là sản phẩm, có thể rút gọn hoặc thay hạng mục 4 bằng "Thu thập và phân tích dữ liệu".
