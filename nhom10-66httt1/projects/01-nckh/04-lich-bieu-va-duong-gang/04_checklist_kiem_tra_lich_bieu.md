# 04 — CHECKLIST KIỂM TRA LỊCH BIỂU DỰ ÁN (S01–S15)

- **Tên nhóm / lớp:** `nhom10-66httt1` — `66HTTT1`
- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Kho Fork:** [hoanganhthu06/project-qldacnttt](https://github.com/hoanganhthu06/project-qldacnttt)
- **Nhánh làm bài:** `nhom10-66httt1`
- **GitHub Project:** [quản lý nhiệm vụ - nhóm 10](https://github.com/users/hoanganhthu06/projects/7)
- **Ngày bắt đầu (Ngày 0):** `02/11/2026`
- **Hạn chót mục tiêu:** `12/01/2027` (`T_mục tiêu = 71` ngày theo quy ước khoảng cách từ Ngày 0; `72` ngày lịch nếu tính cả hai đầu mốc `02/11/2026` và `12/01/2027`)

---

## 1. Kiểm tra cấu trúc thư mục nộp bài

Thư mục chuẩn: `nhom10-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/`

| STT | Tệp / Thư mục | Trạng thái | Ghi chú kiểm tra |
| :-: | :--- | :-: | :--- |
| 1 | `01_quan_he_phu_thuoc_va_thoi_luong.md` | [x] | Đã có quy ước lịch, lịch tuần thi/nghỉ (Tuần 5, Tuần 9), bảng quy đổi `E → D` và bảng PDM cho 18/18 gói WBS Cấp 3. |
| 2 | `02_mang_cong_viec_va_duong_gang_cpm.md` | [x] | Đã có bảng CPM (`ES, EF, LS, LF, TF, FF`), sơ đồ Mermaid PDM, phân tích `CP1`/`CP2` và tính `σ_CP`, `Z-score`. |
| 3 | `03_bieu_do_gantt_va_toi_uu_tien_do.md` | [ ] | *Chưa cung cấp/đối chiếu* — cần có Mermaid Gantt (`crit`), kịch bản trễ 7 ngày (Fast Tracking/Crashing) và bảng Schedule Baseline sau nén. |
| 4 | `04_checklist_kiem_tra_lich_bieu.md` | [x] | Tệp hiện tại (tổng hợp tự kiểm tra `S01–S15` và nhật ký đối chiếu). |
| 5 | `images/roadmap_baseline.png` | [ ] | *Chưa cung cấp/đối chiếu* — cần chụp màn hình GitHub Projects Roadmap sau khi đồng bộ Baseline và gắn nhãn `critical-path`. |

---

## 2. Bảng tự kiểm tra 15 tiêu chí (S01–S15)

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Minh chứng / Vị trí đối chiếu |
| :-: | :--- | :-: | :--- |
| **S01** | 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Duration và bảng CPM; không chứa Out-of-Scope. | [x] | `01` Mục 2 & 3 và `02` Mục 2: đủ `18/18` gói từ `1.1.1` đến `6.2.1` (khớp Issues `#1`–`#18`), không chứa gói Out-of-Scope. |
| **S02** | Quy đổi Effort `E` (TH3) sang Duration dùng quỹ giờ khả dụng thực tế (không chia cho 8h/ngày toàn thời gian). | [x] | `01` Mục 1.1 & 2: dùng công thức `D_tuần = E / Σ(h/w hiệu dụng)` và `D = ⌈D_tuần × 7⌉` theo giờ hiệu dụng từng thành viên (`9.00`, `9.00`, `7.00`, `11.25 h/w`). Ví dụ `4.1.1` (`36.33h / 20.25h/w` → `13d`), `5.1.1` (`12.50h / 7.00h/w` → `14d` có xét Tuần 9). |
| **S03** | Đã tính đến ảnh hưởng của tuần thi/tuần bận khi quy đổi Duration và bố trí lịch. | [x] | `01` Mục 1.2 & 2: tính giảm công suất Tuần 5 (`30/11–06/12/2026`, `50%`) và Tuần 9 (`28/12/2026–03/01/2027`, `40%`), giãn Duration cho `3.1.2`, `3.2.1`, `4.3.1`, `5.1.1` và ghi chú tính định kỳ của `1.2.1`, `1.2.2`. *(Xem thêm lưu ý đồng bộ tại Mục 3).* |
| **S04** | Mọi quan hệ PDM (FS/SS/FF/SF, Lead/Lag) có giải trình kỹ thuật; mạng là DAG (không vòng lặp, không nút mồ côi). | [x] | `01` Mục 3: có đủ lý do kỹ thuật cho cả 18 gói, gồm `FS`, `SS` (`2.1.1 → 2.1.2`), `SS +5d` (`1.2.1 → 1.2.2`), `FF` (`1.2.2 → 6.1.1`). Đã kiểm chứng không vòng lặp và không nút mồ côi. |
| **S05** | Duyệt xuôi (`ES, EF`) tính đúng 100% cho toàn bộ các gói công việc. | [x] | `02` Mục 2: đã kiểm chứng `EF_i = ES_i + D_i` và `MAX` tại mọi nút hội tụ (`1.2.2`, `2.2.1`, `3.1.2`, `4.1.1`, `4.3.1`, `6.1.1`, `6.2.1`), cho `T_dự án = 79` ngày. |
| **S06** | Duyệt ngược (`LS, LF`) tính đúng 100% cho toàn bộ các gói công việc. | [x] | `02` Mục 2: đã kiểm chứng `LS_i = LF_i − D_i` và `MIN` tại mọi nút phân nhánh (`1.1.1`, `2.1.1`, `2.2.2`, `3.1.1`, `5.2.1`), khớp `LF_cuối = 79`. |
| **S07** | Tính đúng Total Float (`TF`) và Free Float (`FF`); thỏa `0 ≤ FF ≤ TF` ở mọi gói. | [x] | `02` Mục 2: cả 18/18 gói đều thỏa `TF = LS − ES = LF − EF ≥ 0` và `0 ≤ FF ≤ TF` (ví dụ `1.1.2`: `TF=66, FF=2`; `1.2.1`: `TF=64, FF=0`; `3.2.1`: `TF=10, FF=0`; `4.2.1`: `TF=10, FF=10`). |
| **S08** | Xác định đúng Đường găng (`TF = 0`) liên tục từ đầu đến cuối và tô nổi bật trên sơ đồ Mermaid PDM. | [x] | `02` Mục 3 & 4: xác định đúng 2 đường găng song song `CP1` (qua `2.1.1`) và `CP2` (qua `2.1.2`), đều có tổng `D = 79` ngày; Mermaid `flowchart LR` tô nổi `classDef crit` và `linkStyle` đỏ. *(Kiểm tra lại hiển thị Mermaid thực tế trên web GitHub).* |
| **S09** | Tính đúng `D_CP`, `σ_CP = √(Σ σ²_{D,i} trên CP)` và xác suất `P(X ≤ T_mục tiêu)` qua Z-score. | [x] | `02` Mục 5: `CP1` có `D_CP = 79`, `Σσ²_D = 11.22`, `σ_CP = 3.35`, `Z = -2.39`, `P = 0.85%`; `CP2` có `D_CP = 79`, `Σσ²_D = 11.41`, `σ_CP = 3.38`, `Z = -2.37`, `P = 0.89%`. Cộng phương sai tách riêng từng đường găng, không cộng dồn toàn dự án. |
| **S10** | Biểu đồ Mermaid Gantt khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM. | [ ] | Chờ hoàn thiện/đối chiếu tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md` (đảm bảo Gantt khớp 18 gói, ngày `Start/Target`, thời lượng và từ khóa `crit`). |
| **S11** | Phương án nén tiến độ (Fast Tracking & Crashing) tác động đúng gói găng; có phân tích rework, tải nguồn lực và CP mới. | [ ] | Bắt buộc thực hiện trong tệp `03` vì hiện `Z < 0` (`D_CP = 79 > T_mục tiêu = 71`, cần rút tối thiểu `8` ngày để kịp hạn và rút về `≤ 67` ngày nếu muốn `P ≥ 85%`). |
| **S12** | Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp các mốc Milestone. | [ ] | Hiện lịch trước nén trong `02` kết thúc ngày `19/01/2027` (trễ 7 ngày so với `12/01/2027`). Chỉ đánh dấu đạt sau khi nén xong ở tệp `03` và cập nhật lại hạn các Milestone `GĐ1–GĐ6`. |
| **S13** | 100% Issues trên GitHub Projects khớp Start/Target Date với Baseline; gắn nhãn `critical-path`; có ảnh `roadmap_baseline.png`. | [ ] | Cần đồng bộ đủ 18 Issues `#1`–`#18` trên [projects/7](https://github.com/users/hoanganhthu06/projects/7), tạo nhãn `critical-path` (`#B60205`) gắn cho các gói găng sau nén, và lưu ảnh `images/roadmap_baseline.png`. |
| **S14** | 100% thành viên tham gia xây dựng/rá soát lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]`. | [ ] | Cần kiểm tra lịch sử `git log` của cả 4 thành viên (`hoanganhthu06`, `vungocanhs0701-debug`, `HuyNguyen282`, `GiaHuy912`) và điền SHA commit ở Mục 4. |
| **S15** | Không commit lên `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác (`~$*`, zip, build). | [ ] | Chạy `git status` và kiểm tra diff nhánh `nhom10-66httt1` trước khi push bản cuối. |

---

## 3. Nhật ký đối chiếu và điểm cần lưu ý trước khi chốt nộp

1. **Thống nhất diễn giải `T_mục tiêu` giữa `01` và `02`:**
   - Tệp `01` ghi tổng khung lịch là **`72` ngày** (đếm cả ngày `02/11/2026` và `12/01/2027`).
   - Tệp `02` dùng **`T_mục tiêu = 71` ngày** (hiệu số từ Ngày 0 `02/11/2026` đến `12/01/2027`). Đây là hai cách diễn đạt cùng một mốc `12/01/2027`; khi trình bày ở tệp `03`, nên ghi rõ quy ước `Ngày 0 = 02/11/2026, T_mục tiêu = 71 ngày (tương đương 72 ngày lịch tính cả hai đầu mốc)`.
2. **Kiểm tra chênh lệch giãn tuần thi theo `Start Date` TH2 vs. `ES` của CPM:**
   - Đã được nhóm ghi chú trung thực ở `02` Mục 6: nếu tính lại phần giao với Tuần 5/Tuần 9 theo đúng `ES` của CPM thì `3.1.2 = 6d`, `3.2.1 = 9d`, `4.1.1 = 16d`, `4.2.1 = 9d`, `4.3.1 = 4d`, `5.1.1 = 17d`, khi đó `T_dự án = 80` ngày. Khi lập tệp `03`, nhóm cần giữ **một bộ số nhất quán** giữa bảng Schedule Baseline, Gantt và GitHub Roadmap.
3. **Điểm ưu tiên để đạt `S11–S12`:**
   - Hai gói có phương sai lớn nhất trên Đường găng là **`4.1.1`** (`σ_D = 1.96`, `σ²_D = 3.84`) và **`5.1.1`** (`σ_D = 1.83`, `σ²_D = 3.36`) — phù hợp nhất để chọn làm kịch bản giả lập trễ 7 ngày và áp dụng nén tiến độ (Fast Tracking / Crashing) ở tệp `03`.
4. **Cập nhật GitHub sau khi chốt Baseline (để đạt `S13`):**
   - Bổ sung nhãn `critical-path` màu đỏ `#B60205` cho các gói thuộc đường găng cuối cùng (sau khi nén).
   - Cập nhật `Start Date` / `Target Date` của 18 Issues và `Due Date` của 6 Milestones cho khớp tệp `03`.
   - Chụp ảnh Roadmap View và lưu đúng tên `images/roadmap_baseline.png`, sau đó nhúng vào tệp `03`.

---

## 4. Bảng theo dõi commit cá nhân (`[task04]`)

| STT | Họ và tên thành viên | GitHub username | Có `[task04]`? | Thông điệp commit chính | Commit SHA / Link |
| :-: | :--- | :--- | :-: | :--- | :--- |
| 1 | Hoàng Thị Anh Thư | `hoanganhthu06` | [ ] | *Điền sau khi commit* | *Chưa có* |
| 2 | Vũ Thị Ánh | `vungocanhs0701-debug` | [ ] | *Điền sau khi commit* | *Chưa có* |
| 3 | Nguyễn Quang Huy | `HuyNguyen282` | [ ] | *Điền sau khi commit* | *Chưa có* |
| 4 | Hoàng Lã Gia Huy | `GiaHuy912` | [ ] | *Điền sau khi commit* | *Chưa có* |

---

## 5. Tự đánh giá nhanh trước khi nộp (Thang điểm 10.0)

| Hạng mục đánh giá | Điểm tối đa | Trạng thái hiện tại | Ghi chú |
| :--- | :-: | :--- | :--- |
| 1. Quy đổi `Effort → Duration` đúng công suất sinh viên & Quan hệ PDM hợp lệ (DAG) | `2.0` | Sẵn sàng (`01`) | Đủ 18 gói, có Tuần 5 & Tuần 9, DAG hợp lệ. |
| 2. Tính đúng CPM (`ES, EF, LS, LF, TF, FF`), Đường găng & Mermaid PDM | `3.0` | Sẵn sàng (`02`) | Đúng 100% số học `TF`, `FF`, tách đúng `CP1`/`CP2`. |
| 3. Phân tích PERT–CPM (`σ_CP, Z-score`) & Giả lập nén tiến độ (Fast Tracking / Crashing) | `2.0` | Đạt 1/2 | Đã xong `σ_CP`, `Z-score` ở `02`; còn chờ nén tiến độ ở `03`. |
| 4. Biểu đồ Mermaid Gantt khớp CPM & Đồng bộ GitHub Roadmap + nhãn `critical-path` | `1.5` | Chờ hoàn thiện | Chờ tệp `03` và ảnh `images/roadmap_baseline.png`. |
| 5. Checklist `S01–S15` đầy đủ minh chứng & Kỷ luật Git (`[task04]`, 100% thành viên) | `1.5` | Đang hoàn thiện | Cập nhật đủ SHA commit của 4 thành viên khi nộp. |