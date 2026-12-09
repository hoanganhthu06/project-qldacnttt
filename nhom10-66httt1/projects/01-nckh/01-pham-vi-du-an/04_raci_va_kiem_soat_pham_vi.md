# PHÂN CÔNG TRÁCH NHIỆM (RACI) VÀ KIỂM SOÁT PHẠM VI DỰ ÁN

- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Nhóm:** `nhom10-66httt1` — **Lớp học phần:** `66HTTT1` (Quản Lý Dự Án Công Nghệ Thông Tin)
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường
- **Người biên soạn:** Hoàng Lã Gia Huy (MSV: `2451160788` – Risk & QA)
- **Phiên bản phạm vi áp dụng:** V1.0 (MVP – 6 hạng mục Must-Have)
- **Tài liệu liên kết:** `danhsachnhom.md`, `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md` 

---

## 1. Cơ cấu nhân sự nhóm và Quy ước ma trận RACI

### 1.1. Danh sách thành viên nhóm (`nhom10-66httt1`)

Thông tin nhân sự dưới đây được đồng bộ trực tiếp từ tệp `danhsachnhom.md` của nhóm để ánh xạ chính xác vào từng gói công việc WBS của tệp `03_wbs_phan_ra_cong_viec.md`:

| Mã | Họ và Tên | Mã Sinh Viên | Vai trò trong dự án | Nhiệm vụ & Trách nhiệm trọng tâm | Tỷ lệ đóng góp | Email |
| :---: | :--- | :---: | :--- | :--- | :---: | :--- |
| **TV1** | **Hoàng Thị Anh Thư** | `2451160830` | Nhóm trưởng (PM) | Quản lý kho lưu trữ GitHub, lập Project Charter, biên bản họp, điều phối tiến độ, phê duyệt mốc bàn giao và tổng hợp báo cáo. | 100% | `yuukiyui2211@gmail.com` |
| **TV2** | **Vũ Thị Anh** | `2451160748` | Thành viên (BA) | Lập Scope Statement, tổng quan tài liệu, khảo sát giải pháp, phân tích yêu cầu chức năng/phi chức năng và thiết kế wireframe minh họa. | 100% | `vungocanhs0701@gmail.com` |
| **TV3** | **Nguyễn Quang Huy** | `2451160790` | Thành viên (Planner/Dev) | Xây dựng WBS, biểu đồ Gantt, kế hoạch nhân lực/chi phí và phát triển kỹ thuật (Kiến trúc hệ thống, CSDL, Backend/API AI, Frontend). | 100% | `huyquanhoa26@gmail.com` |
| **TV4** | **Hoàng Lã Gia Huy** | `2451160788` | Thành viên (Risk & QA) | Lập Sổ đăng ký rủi ro (Risk Register), báo cáo tiến độ định kỳ, kiểm soát phạm vi (RACI / Change Request), lập kịch bản và đảm bảo chất lượng (QA). | 100% | `giahuyc546@gmail.com` |

### 1.2. Quy ước ký hiệu RACI & nguyên tắc kiểm tra hợp lệ

| Ký hiệu | Tên đầy đủ | Ý nghĩa và phạm vi trách nhiệm |
| :---: | :--- | :--- |
| **R** | **Responsible** *(Người thực hiện)* | Thành viên trực tiếp thực hiện công việc để tạo ra sản phẩm/đầu ra của gói WBS. Có thể có nhiều `R` nếu gói việc cần phối hợp. |
| **A** | **Accountable** *(Người chịu trách nhiệm cuối cùng)* | Thành viên chịu trách nhiệm cao nhất về chất lượng, tiến độ và phê duyệt đầu ra của gói công việc. |
| **C** | **Consulted** *(Người được tham vấn)* | Thành viên có chuyên môn liên quan được hỏi ý kiến, phản biện kỹ thuật/nghiệp vụ trước khi chốt đầu ra (trao đổi hai chiều). |
| **I** | **Informed** *(Người được thông báo)* | Thành viên được cập nhật kết quả hoặc quyết định sau khi công việc hoàn thành (thông tin một chiều). |
| **A/R** | **Accountable & Responsible** | Thành viên vừa trực tiếp thực hiện chính, vừa chịu trách nhiệm phê duyệt cuối cùng đối với gói công việc đó. |

**4 nguyên tắc kiểm tra tính hợp lệ của ma trận RACI:**
1. **Duy nhất 01 `A` trên mỗi hàng:** Mỗi gói công việc WBS chỉ có **đúng 01** thành viên giữ vai trò `A` (hoặc `A/R`) để tránh chồng chéo hoặc đùn đẩy trách nhiệm.
2. **Tối thiểu 01 `R` trên mỗi hàng:** Mọi gói công việc đều phải có ít nhất 01 người trực tiếp thực hiện (`R` hoặc `A/R`).
3. **Không có hàng bỏ trống:** Tất cả 04 thành viên đều được gán rõ một trạng thái (`R`, `A`, `A/R`, `C`, hoặc `I`) ở từng gói công việc.
4. **Phù hợp vai trò thực tế:** Phân công bám sát nhiệm vụ trong `danhsachnhom.md` và đảm bảo cân bằng khối lượng công việc giữa các thành viên.

---

## 2. Ma trận trách nhiệm RACI (Ánh xạ 100% 18 gói công việc WBS từ tệp 03)

### 2.1. Bảng Ma trận RACI chi tiết

| Mã WBS | Gói công việc *(theo tệp `03_wbs_phan_ra_cong_viec.md`)* | Anh Thư (PM) | Vũ Anh (BA) | Quang Huy (Planner/Dev) | Gia Huy (Risk & QA) | Ghi chú áp dụng cho đề tài AI Study Planner (V1.0) |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `1.1.1` | Thống nhất đề tài và phạm vi | **A/R** | **R** | C | C | Chốt đề tài ứng dụng AI lập kế hoạch học tập và ranh giới 6 hạng mục Must-Have V1.0. |
| `1.1.2` | Lập kế hoạch tiến độ và phân công | **A** | C | **R** | C | Quang Huy lập Gantt, kế hoạch nhân lực/chi phí; Anh Thư điều phối và phê duyệt phân công. |
| `1.2.1` | Họp nhóm và biên bản | **A/R** | I | I | C | Anh Thư chủ trì họp định kỳ và lập biên bản họp; Gia Huy tham vấn các đầu mục rủi ro/tiến độ. |
| `1.2.2` | Báo cáo tiến độ và kiểm soát thay đổi | **A** | C | C | **R** | Gia Huy lập báo cáo tiến độ định kỳ, quản lý Change Request & rủi ro; Anh Thư kiểm duyệt. |
| `2.1.1` | Tổng quan tài liệu và nghiên cứu liên quan | I | **A/R** | **R** | I | Vũ Anh tổng hợp nghiên cứu về lập kế hoạch học tập; Quang Huy nghiên cứu giải pháp AI/thuật toán. |
| `2.1.2` | Khảo sát giải pháp tương tự | I | **A/R** | C | C | So sánh các công cụ lịch/lập kế hoạch hiện có để xác định giá trị cá nhân hóa bằng AI. |
| `2.2.1` | Thu thập yêu cầu người dùng | C | **A/R** | I | C | Khảo sát thói quen tự học, thời khóa biểu, khung giờ rảnh và kỳ vọng của sinh viên. |
| `2.2.2` | Đặc tả yêu cầu chức năng và phi chức năng | **A** | **R** | C | C | Vũ Anh chuẩn hóa Scope Statement & SRS cho 6 tính năng MVP; Quang Huy/Gia Huy phản biện kỹ thuật & QA. |
| `3.1.1` | Thiết kế kiến trúc tổng thể | C | C | **A/R** | C | Quang Huy thiết kế kiến trúc tổng thể (Frontend – Backend – CSDL – dịch vụ AI) và luồng API. |
| `3.1.2` | Thiết kế cơ sở dữ liệu | I | C | **A/R** | I | Thiết kế ERD và bảng dữ liệu cho sinh viên, môn học, khung giờ rảnh, mục tiêu và phiên học AI. |
| `3.2.1` | Thiết kế wireframe và giao diện người dùng | I | **A/R** | C | C | Vũ Anh thiết kế wireframe minh họa các màn hình cốt lõi (hồ sơ, TKB/giờ rảnh, mục tiêu, lịch AI). |
| `4.1.1` | Xây dựng API và xử lý nghiệp vụ | I | C | **A/R** | C | Xây dựng API và logic AI phân tích đề xuất kế hoạch, tự động phân bổ phiên học vào giờ rảnh. |
| `4.2.1` | Xây dựng giao diện và kết nối API | I | C | **A/R** | **R** | Quang Huy phát triển giao diện kết nối API; Gia Huy phối hợp kiểm tra luồng dữ liệu và tiêu chí QA. |
| `4.3.1` | Tích hợp và triển khai bản demo | **A** | I | **R** | **R** | Ghép nối luồng End-to-End bản mẫu (prototype), kiểm tra chạy thử và trình Anh Thư nghiệm thu. |
| `5.1.1` | Lập kịch bản và thực hiện kiểm thử | I | C | C | **A/R** | Gia Huy xây dựng kế hoạch QA, kịch bản test cho 6 chức năng MVP và ghi nhận lỗi phát sinh. |
| `5.2.1` | Phân tích kết quả và hoàn thiện sản phẩm | C | C | **R** | **A/R** | Gia Huy đánh giá kết quả kiểm thử theo tiêu chí nghiệm thu; Quang Huy hiệu chỉnh kỹ thuật & sửa lỗi. |
| `6.1.1` | Viết báo cáo tổng kết | **A/R** | **R** | C | C | Anh Thư tổng hợp báo cáo tổng kết đồ án (`baocao_doan.pdf`); Vũ Anh hỗ trợ hoàn thiện nội dung phạm vi/SRS. |
| `6.2.1` | Chuẩn bị slide và thuyết trình | **A/R** | **R** | **R** | **R** | Hoàn thiện slide thuyết trình, kịch bản bảo vệ và cả 4 thành viên cùng tham gia trình bày. |

> **Ghi chú phạm vi thực hiện theo `danhsachnhom.md`:** Hiện tại nhóm tập trung hoàn thiện bộ hồ sơ quản lý dự án (chưa triển khai mã nguồn demo); do đó các gói thuộc Giai đoạn 4 và Giai đoạn 5 (`4.1.1` $\rightarrow$ `5.2.1`) được ánh xạ trách nhiệm sẵn làm đường cơ sở kiểm soát khi dự án bước sang pha xây dựng sản phẩm mẫu (prototype).

### 2.2. Kiểm tra cân bằng tải và tính hợp lệ của ma trận RACI

> **Quy ước thống kê:** Một ô mang giá trị **`A/R`** được tính đồng thời 01 lần vào cột **Tổng số lần giữ `A`** và 01 lần vào cột **Tổng số lần giữ `R`** để phản ánh chính xác cả quyền phê duyệt lẫn khối lượng trực tiếp thực hiện.

| Thành viên | Số gói `A/R` | Số gói chỉ `A` | Số gói chỉ `R` | Tổng số lần giữ `A` | Tổng số lần giữ `R` | Số lần giữ `C` | Số lần giữ `I` | Tổng số gói tham gia |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Hoàng Thị Anh Thư (PM)** | 4 | 4 | 0 | **8** | **4** | 3 | 7 | **18 / 18** |
| **Vũ Thị Anh (BA)** | 4 | 0 | 4 | **4** | **8** | 8 | 2 | **18 / 18** |
| **Nguyễn Quang Huy (Planner/Dev)** | 4 | 0 | 5 | **4** | **9** | 7 | 2 | **18 / 18** |
| **Hoàng Lã Gia Huy (Risk & QA)** | 2 | 0 | 4 | **2** | **6** | 10 | 2 | **18 / 18** |
| **Tổng hợp toàn nhóm** | **14** | **4** | **13** | **18** | **27** | **28** | **13** | **100% hợp lệ** |

**Kết luận kiểm tra hợp lệ:**
- **Tổng số vai trò `A` toàn bảng = 18/18 gói WBS:** Mỗi gói công việc chỉ có duy nhất 01 thành viên chịu trách nhiệm phê duyệt cuối cùng.
- **Độ phủ thực thi:** Tất cả 18 gói công việc đều có từ 01 đến 04 thành viên trực tiếp thực hiện (`R` hoặc `A/R`).
- **Tính cân bằng theo chuyên môn:** **Hoàng Thị Anh Thư** giữ vai trò điều phối và phê duyệt ở các mốc quản lý/bàn giao (`A` ở 8 gói); **Vũ Thị Anh** dẫn dắt khối khảo sát, phân tích yêu cầu & wireframe (`R` ở 8 gói); **Nguyễn Quang Huy** phụ trách kế hoạch WBS/Gantt và khối thiết kế/phát triển kỹ thuật (`R` ở 9 gói); **Hoàng Lã Gia Huy** phụ trách kiểm soát tiến độ, Change Request, rủi ro và đảm bảo chất lượng (`R` ở 6 gói, `C` ở 10 gói).

---

## 3. Cơ chế kiểm soát phạm vi dự án (Scope Control)

### 3.1. Đường cơ sở phạm vi (Scope Baseline)

Sau khi Nhiệm vụ 01 được nhóm thông qua và giảng viên nghiệm thu, **Đường cơ sở phạm vi (Scope Baseline)** của dự án được khóa chuẩn dựa trên 03 tài liệu gốc:
1. **Tuyên bố phạm vi dự án (`02_tuyen_bo_pham_vi.md`):** Chốt cứng ranh giới phiên bản **V1.0 (MVP)** gồm 06 hạng mục **Must-Have**, danh mục sản phẩm bàn giao và tiêu chí nghiệm thu.
2. **Cây WBS 3 cấp (`03_wbs_phan_ra_cong_viec.md`):** Khóa cấu trúc 06 hạng mục cấp 2 và 18 gói công việc cấp 3 (`1.1.1` $\rightarrow$ `6.2.1`).
3. **Từ điển WBS (`03_wbs_phan_ra_cong_viec.md`):** Khóa mô tả phạm vi thực hiện và đầu ra dự kiến của từng gói công việc.

> **Nguyên tắc khóa chuẩn:** Mọi đề xuất thêm mới, chỉnh sửa, lược bỏ tính năng hoặc thay đổi đầu ra làm ảnh hưởng đến 03 tài liệu trên đều **không được tự ý thực hiện** trong hồ sơ hay mã nguồn mà phải đi qua quy trình **Change Request (CR)** ở Mục 4.

### 3.2. Nguyên tắc phòng chống trôi phạm vi (Scope Creep)

Dự án áp dụng kỷ luật phân tầng ưu tiên **MoSCoW** làm bộ lọc bắt buộc để bảo vệ tiến độ và chất lượng bản V1.0:

| Nhóm ưu tiên MoSCoW | Hạng mục liên quan của đề tài | Nguyên tắc kiểm soát phạm vi |
| :--- | :--- | :--- |
| **Must-Have (Bắt buộc – V1.0)** | 1. Đăng ký, đăng nhập & quản lý hồ sơ sinh viên<br>2. Quản lý môn học, thời khóa biểu & thời gian rảnh<br>3. Thiết lập mục tiêu học tập & deadline<br>4. AI phân tích dữ liệu & đề xuất kế hoạch cá nhân hóa<br>5. Tự động phân bổ thời gian học vào khung giờ rảnh<br>6. Theo dõi tiến độ & trạng thái nhiệm vụ | **Bảo vệ tuyệt đối:** Không cắt giảm chức năng cốt lõi làm gãy luồng nghiệp vụ khép kín; mọi điều chỉnh chi tiết bên trong phải giữ nguyên đầu ra đã cam kết. |
| **Should-Have (Nên có – V1.1)** | 7. Điều chỉnh kế hoạch học tập linh hoạt / dời lịch trễ hạn<br>8. Nhắc nhở lịch học & deadline<br>9. Thống kê kết quả học tập | **Kiểm soát chặt:** Chỉ xem xét bổ sung phần nhỏ (ví dụ sửa thủ công giờ học) thông qua CR mức Thấp sau khi 6 hạng mục Must-Have đã ổn định; phần còn lại dời sang V1.1. |
| **Could-Have (Có thể có – V1.2)** | 10. Gợi ý phương pháp học & tài nguyên theo môn học<br>11. Đồng bộ lịch ngoài (Google Calendar / `.ics`) | **Mặc định hoãn:** Không triển khai trong V1.0 trừ khi dư thời gian trước hạn bàn giao và có CR được phê duyệt chính thức. |
| **Won't-Have (Ngoài phạm vi V1.0)** | 12. Kết nối trực tiếp cổng đào tạo / LMS nhà trường<br>13. Học nhóm, chia sẻ kế hoạch & Gamification<br>14. Trợ lý AI hội thoại giọng nói / giải bài tập chuyên sâu | **Từ chối ngay ở bước sàng lọc:** Không tiếp nhận vào phạm vi V1.0 để tránh phình quy mô, vượt chi phí API AI và rủi ro phụ thuộc hệ thống ngoài. |

### 3.3. Nhịp kiểm soát và trách nhiệm theo dõi

- **Kiểm tra định kỳ hàng tuần (`1.2.1` & `1.2.2`):** Hoàng Thị Anh Thư (PM) chủ trì họp nhóm, Hoàng Lã Gia Huy (Risk & QA) đối chiếu tiến độ các gói WBS đang mở với tiêu chí nghiệm thu của Từ điển WBS và cập nhật các nguy cơ trôi phạm vi vào Risk Register.
- **Đối chiếu nghiệp vụ & kế hoạch:** Vũ Thị Anh (BA) đối chiếu mọi yêu cầu phát sinh với Scope Statement/SRS; Nguyễn Quang Huy (Planner/Dev) đánh giá tác động lên WBS, biểu đồ Gantt, ước lượng chi phí và tính khả thi kỹ thuật.
- **Kiểm soát trên kho GitHub (`nhom10-66httt1`):** Hoàng Thị Anh Thư kiểm soát cấu trúc thư mục và nhánh `nhom10-66httt1`; mọi commit/tài liệu cập nhật phải gắn đúng mã nhiệm vụ hoặc mã CR đã được duyệt.

---

## 4. Quy trình quản lý thay đổi phạm vi (Change Request Process)

### 4.1. Sơ đồ luồng xử lý yêu cầu thay đổi

```text
[Thành viên nhóm / GVHD Đỗ Oanh Cường / Người dùng khảo sát]
                            │
                            ▼ (1) Đề xuất thay đổi (Điền Phiếu CR)
   [Hoàng Lã Gia Huy (Risk & QA) tiếp nhận & ghi Change Log]
                            │
                            ▼ (2) Sàng lọc sơ bộ theo ranh giới MoSCoW V1.0
                  ┌─────────┴─────────┐
                  │ Thuộc Won't-Have  │
                  │ hoặc phá vỡ MVP   │──► Từ chối nhanh & lưu lý do vào Change Log
                  └─────────┬─────────┘
                            │ (Hợp lệ để xem xét)
                            ▼ (3) Đánh giá tác động 4 chiều (Gia Huy + Vũ Anh + Quang Huy)
             [Phân loại mức độ: Thấp / Trung bình / Cao]
                            │
                            ▼ (4) Phê duyệt (Hoàng Thị Anh Thư / Tập thể nhóm / GVHD)
                ┌───────────┼───────────┐
                ▼           ▼           ▼
          [Phê duyệt]  [Hoãn V1.1+] [Từ chối]
                │
                ▼ (5) Cập nhật Baseline (01..04) -> Triển khai -> Kiểm thử QA -> Đóng CR
```

### 4.2. Chi tiết 5 bước xử lý Change Request (CR)

- **Bước 1 – Đề xuất yêu cầu thay đổi (Submit CR):**
  Bất kỳ thành viên nào phát hiện nhu cầu bổ sung/điều chỉnh yêu cầu, thay đổi cấu trúc WBS/tài liệu thiết kế hoặc nhận góp ý từ **GVHD Đỗ Oanh Cường** đều phải lập **Phiếu Yêu cầu Thay đổi (CR Form)** nêu rõ nội dung, lý do và các mã WBS bị ảnh hưởng.
- **Bước 2 – Ghi nhận vào Nhật ký thay đổi & Sàng lọc sơ bộ (Log & Screen):**
  **Hoàng Lã Gia Huy (Risk & QA)** cấp mã định danh duy nhất (`CR-01`, `CR-02`, ...), ghi nhận vào **Change Log** và đối chiếu nhanh với bảng MoSCoW. Các đề xuất rơi vào nhóm **Won't-Have** (tích hợp LMS trường, Gamification, AI giải bài tập) bị từ chối ngay để tránh lãng phí nguồn lực phân tích.
- **Bước 3 – Đánh giá tác động đa chiều (Impact Analysis):**
  **Hoàng Lã Gia Huy** phối hợp với **Vũ Thị Anh (BA)** và **Nguyễn Quang Huy (Planner/Dev)** hoàn tất đánh giá tác động trong tối đa 24 giờ theo **04 tiêu chí** và phân loại mức độ như sau:

| Mức độ tác động | Phạm vi & WBS | Tiến độ (Gantt) | Chi phí / Nhân lực | Kỹ thuật & Rủi ro (AI / CSDL / QA) |
| :--- | :--- | :--- | :--- | :--- |
| **Thấp** | Tinh chỉnh nhỏ trong phạm vi 1–2 gói WBS hiện có; không thay đổi 6 tính năng Must-Have. | Không làm trễ mốc bàn giao tuần ($\le$ 0.5 ngày công). | Dùng phần dự phòng nội bộ của 1 thành viên. | Không đổi cấu trúc bảng CSDL cốt lõi, không phát sinh rủi ro QA mới. |
| **Trung bình** | Điều chỉnh giao diện/luồng xử lý ở 2–3 gói WBS; không phá vỡ đường cơ sở V1.0. | Trễ cục bộ 1–2 ngày công, bù được bằng sắp xếp lại thứ tự task trên Gantt. | Cần điều phối lại công việc giữa 2 thành viên. | Có thể bổ sung 1–2 trường dữ liệu hoặc chỉnh sửa tham số/prompt AI mức vừa. |
| **Cao** | Thêm/bớt hạng mục chức năng mới, thay đổi mục tiêu hoặc ranh giới V1.0. | Làm trễ mốc tích hợp (`4.3.1`) hoặc hạn nộp báo cáo (`> 2` ngày công). | Vượt quá quỹ thời gian/chi phí ước lượng của nhóm. | Đổi schema CSDL diện rộng, đổi dịch vụ AI ngoài hoặc tăng rủi ro lỗi hệ thống. |

- **Bước 4 – Xem xét và Phê duyệt (Review & Approval):**
  Thẩm quyền phê duyệt được phân cấp rõ ràng theo mức độ tác động:
  - **Mức Thấp:** **Hoàng Thị Anh Thư (PM)** và thành viên giữ vai trò `A` của gói WBS liên quan thống nhất phê duyệt trong ngày.
  - **Mức Trung bình:** Thảo luận và biểu quyết đồng thuận tại buổi họp nhóm (`1.2.1`) với sự xác nhận của **Hoàng Thị Anh Thư (PM)** và các bên `R/A` liên quan.
  - **Mức Cao:** Nhóm lập báo cáo phân tích tác động (kèm đánh giá rủi ro của **Hoàng Lã Gia Huy** và phương án điều chỉnh Gantt/chi phí của **Nguyễn Quang Huy**) trình **GVHD Đỗ Oanh Cường** tham vấn; chỉ thực hiện khi có xác nhận đồng ý của GVHD cùng 100% thành viên nhóm.
  - Kết quả Bước 4 rơi vào một trong 03 trạng thái: **`Phê duyệt`** (áp dụng ở V1.0), **`Hoãn sang V1.1+`** (chuyển sang backlog phiên bản sau), hoặc **`Từ chối`** (đóng yêu cầu).
- **Bước 5 – Cập nhật Baseline, triển khai và đóng CR (Implement, Verify & Close):**
  Nếu CR được **`Phê duyệt`**, nhóm cập nhật đồng bộ các tài liệu Baseline liên quan (`02_tuyen_bo_pham_vi.md`, `03_wbs_phan_ra_cong_viec.md`, bảng RACI/Gantt), triển khai chỉnh sửa hồ sơ hoặc mã nguồn, thực hiện kiểm thử/rà soát chất lượng QA (`5.1.1`) và cập nhật trạng thái **`Đã đóng (Closed)`** trong Change Log.

### 4.3. Biểu mẫu Phiếu Yêu cầu Thay đổi Phạm vi (Change Request Form)

| Trường thông tin | Nội dung kê khai |
| :--- | :--- |
| **Mã CR** | `CR-XX` |
| **Ngày đề xuất** | `DD/MM/YYYY` |
| **Người đề xuất** | `[Họ tên – Vai trò]` |
| **Tên yêu cầu thay đổi** | `[Tóm tắt ngắn gọn nội dung đề xuất]` |
| **Mã WBS bị ảnh hưởng** | `[Ví dụ: 3.2.1, 4.1.1, 4.2.1]` |
| **Phân loại theo MoSCoW** | `[Must-Have / Should-Have / Could-Have / Won't-Have]` |
| **Mô tả chi tiết thay đổi** | `[Mô tả trạng thái hiện tại (Before) và trạng thái đề xuất (After)]` |
| **Lý do & lợi ích đề xuất** | `[Giải thích nguyên nhân nghiệp vụ/kỹ thuật hoặc góp ý từ GVHD]` |
| **Đánh giá tác động 4 chiều** | - **Phạm vi:** ...<br>- **Tiến độ (Gantt):** ...<br>- **Nhân lực/Chi phí:** ...<br>- **Kỹ thuật/Rủi ro (AI/CSDL/QA):** ... |
| **Mức độ tác động** | `[Thấp / Trung bình / Cao]` |
| **Quyết định phê duyệt** | `[Phê duyệt / Hoãn sang V1.1+ / Từ chối]` |
| **Người phê duyệt & Ngày** | `[Hoàng Thị Anh Thư (PM) / Tập thể nhóm / GVHD Đỗ Oanh Cường – DD/MM/YYYY]` |

### 4.4. Nhật ký thay đổi phạm vi (Change Log)

Bảng dưới đây lưu vết toàn bộ các yêu cầu thay đổi trong suốt vòng đời dự án *(kèm 02 tình huống minh họa điển hình cho đề tài AI Study Planner)*:

| Mã CR | Ngày đề xuất | Người đề xuất | Nội dung đề xuất | WBS ảnh hưởng | Phân tích tác động tóm tắt | Mức độ | Trạng thái quyết định | Ghi chú xử lý |
| :---: | :---: | :--- | :--- | :---: | :--- | :---: | :--- | :--- |
| `CR-01` *(Minh họa)* | `12/12/2026` | Vũ Thị Anh (BA) | Tích hợp đồng bộ hai chiều lịch tự học sang Google Calendar qua OAuth2 | `3.1.1`, `4.1.1`, `4.2.1`, `5.1.1` | Thuộc nhóm *Could-Have*; phát sinh +4 ngày công cấu hình OAuth2/Google Calendar API và làm trễ mốc tích hợp `4.3.1`. | **Cao** | **Hoãn sang V1.1+** | Bảo vệ tiến độ V1.0 (MVP); ghi nhận vào backlog V1.2. |
| `CR-02` *(Minh họa)* | `15/12/2026` | Hoàng Lã Gia Huy (Risk & QA) | Cho phép sinh viên chỉnh sửa nhanh giờ bắt đầu/kết thúc của 01 phiên học đơn lẻ trên giao diện lịch tuần | `3.2.1`, `4.1.1`, `4.2.1` | Không đổi schema CSDL, công sức bổ sung $\approx$ 0.5 ngày công; giúp xử lý tình huống phát sinh việc đột xuất. | **Thấp** | **Phê duyệt** | Cập nhật đặc tả chỉnh sửa phiên học và bổ sung test case kiểm tra chống trùng giờ cố định. |

---

