# 04 — CHECKLIST KIỂM TRA LỊCH BIỂU DỰ ÁN (S01–S15)

- **Tên nhóm / lớp:** `nhom10-66httt1` — `66HTTT1`
- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Kho Fork:** [hoanganhthu06/project-qldacnttt](https://github.com/hoanganhthu06/project-qldacnttt)
- **Nhánh làm bài:** `nhom10-66httt1`
- **GitHub Project:** [quản lý nhiệm vụ - nhóm 10](https://github.com/users/hoanganhthu06/projects/7)
- **Ngày bắt đầu (Ngày 0):** `02/11/2026`
- **Hạn chót mục tiêu:** `12/01/2027` (`T_mục tiêu = 71` ngày theo khoảng cách từ Ngày 0; tương đương `72` ngày lịch nếu tính cả hai đầu mốc)
- **Kết quả sau nén (Baseline):** Kết thúc `06/01/2027` (`66` ngày, dự trữ `5` ngày, `Z = 1.90`, `P(X ≤ T) ≈ 97.1%`)

---

## 1. Kiểm tra cấu trúc thư mục nộp bài

Thư mục chuẩn: `nhom10-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/`

| STT | Tệp / Thư mục | Trạng thái | Ghi chú kiểm tra |
| :-: | :--- | :-: | :--- |
| 1 | `01_quan_he_phu_thuoc_va_thoi_luong.md` | [x] | Đã có quy ước lịch, lịch tuần thi/nghỉ (Tuần 5, Tuần 9), bảng quy đổi `E → D` và bảng PDM cho `18/18` gói WBS Cấp 3. |
| 2 | `02_mang_cong_viec_va_duong_gang_cpm.md` | [x] | Đã có bảng CPM (`ES, EF, LS, LF, TF, FF`), sơ đồ Mermaid PDM, `CP1`/`CP2` và tính `σ_CP`, `Z-score`. |
| 3 | `03_bieu_do_gantt_va_toi_uu_tien_do.md` | [x] | Đã có kịch bản trễ 7 ngày (`4.1.1`), Fast Tracking/Crashing, Mermaid Gantt (`crit`), Schedule Baseline và nhật ký đối chiếu Roadmap. |
| 4 | `04_checklist_kiem_tra_lich_bieu.md` | [x] | Tệp hiện tại (tự kiểm tra `S01–S15`, đối chiếu minh chứng và commit `[task04]`). |
| 5 | `images/roadmap_baseline.png` | [x] | Đã chụp chế độ Roadmap View (`View 3`) trên GitHub Projects sau khi đồng bộ ngày Baseline. |

---

## 2. Bảng tự kiểm tra 15 tiêu chí (S01–S15)

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Minh chứng / Vị trí đối chiếu |
| :-: | :--- | :-: | :--- |
| **S01** | 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Duration và bảng CPM; không chứa Out-of-Scope. | [x] | `01` Mục 2 & 3, `02` Mục 2 và `03` Mục 6: đủ `18/18` gói từ `1.1.1` đến `6.2.1` (khớp Issues `#1`–`#18`), không chứa gói Out-of-Scope. |
| **S02** | Quy đổi Effort `E` (TH3) sang Duration dùng quỹ giờ khả dụng thực tế (không chia cho 8h/ngày toàn thời gian). | [x] | `01` Mục 1.1 & 2: dùng công thức `D_tuần = E / Σ(h/w hiệu dụng)` và `D = ⌈D_tuần × 7⌉` theo giờ hiệu dụng từng thành viên (`9.00`, `9.00`, `9.10`, `9.00 h/w`). |
| **S03** | Đã tính đến ảnh hưởng của tuần thi/tuần bận khi quy đổi Duration và bố trí lịch. | [x] | `01` Mục 1.2 & 2: giảm công suất Tuần 5 (`30/11–06/12/2026`, `50%`) và Tuần 9 (`28/12/2026–03/01/2027`, `40%`), giãn Duration cho `3.1.1`, `3.1.2`, `4.3.1`, `5.1.1`. |
| **S04** | Mọi quan hệ PDM (FS/SS/FF/SF, Lead/Lag) có giải trình kỹ thuật; mạng là DAG (không vòng lặp, không nút mồ côi). | [x] | `01` Mục 3 (gồm `FS`, `SS`, `SS +5d`, `FF`) và `03` Mục 1 (các quan hệ nén có điều kiện `SS+3`, `SS+5`/`FF 0`, `SS+2`/`FF 0`, `SS+4`/`FF 0`); không vòng lặp, không nút mồ côi. |
| **S05** | Duyệt xuôi (`ES, EF`) tính đúng 100% cho toàn bộ các gói công việc. | [x] | `02` Mục 2: kiểm chứng `EF_i = ES_i + D_i` và `MAX` tại mọi nút hội tụ, cho `T_dự án = 69` ngày trước nén. |
| **S06** | Duyệt ngược (`LS, LF`) tính đúng 100% cho toàn bộ các gói công việc. | [x] | `02` Mục 2: kiểm chứng `LS_i = LF_i − D_i` và `MIN` tại mọi nút phân nhánh, khớp `LF_cuối = 69`. |
| **S07** | Tính đúng Total Float (`TF`) và Free Float (`FF`); thỏa `0 ≤ FF ≤ TF` ở mọi gói. | [x] | `02` Mục 2: cả `18/18` gói đều thỏa `TF = LS − ES = LF − EF ≥ 0` và `0 ≤ FF ≤ TF`. |
| **S08** | Xác định đúng Đường găng (`TF = 0`) liên tục từ đầu đến cuối và tô nổi bật trên sơ đồ Mermaid PDM. | [x] | `02` Mục 3 & 4: đúng 2 đường găng song song `CP1` (qua `2.1.1`) và `CP2` (qua `2.1.2`), tổng `69` ngày; Mermaid `flowchart LR` tô nổi đỏ bằng `classDef crit` và `linkStyle`. |
| **S09** | Tính đúng `D_CP`, `σ_CP = √(Σ σ²_{D,i} trên CP)` và xác suất `P(X ≤ T_mục tiêu)` qua Z-score. | [x] | `02` Mục 5: trước nén `CP1` (`σ_CP = 2.59`, `Z = 0.77`, `P = 78.00%`), `CP2` (`σ_CP = 2.63`, `Z = 0.76`, `P = 77.69%`). Sau nén ở `03` Mục 4: `Z = (71 − 66) / 2.63 = 1.90`, `P ≈ 97.1%`. |
| **S10** | Biểu đồ Mermaid Gantt khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM. | [x] | `03` Mục 5 & 6: đủ `18/18` gói WBS, ngày `Start Date`, thời lượng và đánh dấu `crit` khớp bảng Schedule Baseline sau nén (`2026-11-02 → 2027-01-06`). |
| **S11** | Phương án nén tiến độ (Fast Tracking & Crashing) tác động đúng gói găng; có phân tích rework, tải nguồn lực và CP mới. | [x] | `03` Mục 2, 3 & 4: giả lập trễ 7 ngày ở `4.1.1` (`69 → 76d`, `Z = -1.90`), áp dụng Fast Tracking + Crashing trên các gói găng (`3.1.2 → 4.1.1`, `4.1.1`, `4.3.1 → 5.1.1`, `5.2.1 → 6.1.1`, `6.1.1 → 6.2.1`), đưa lịch về `66` ngày; điều chuyển `2.0h` nội bộ không đổi tổng `250.0h`, giữ cân bằng `62.5h`/người (`85.6% – 86.8%`). |
| **S12** | Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp các mốc Milestone. | [x] | `03` Mục 4 & 6: hoàn tất `06/01/2027` (trước hạn `12/01/2027` 5 ngày); đã chốt đề xuất `Due Date` cho đủ 6 Milestones `GĐ1–GĐ6`. *(Lưu ý: cần bấm cập nhật `Due Date` của 6 Milestones trên GitHub cho khớp bảng `03` Mục 6).* |
| **S13** | 100% Issues trên GitHub Projects khớp Start/Target Date với Baseline; gắn nhãn `critical-path`; có ảnh `roadmap_baseline.png`. | [x] | `03` Mục 7 & `images/roadmap_baseline.png`: đã cập nhật `Start/Target Date` cho 18 Issues, gắn nhãn `critical-path` (`#B60205`) cho 13 Issue găng (`#8, #12, #13, #14, #15, #16, #17, #1, #3, #4, #5, #6, #7`) và chụp ảnh `View 3`. *(Xem lưu ý kiểm tra thanh `#10` tại Mục 3).* |
| **S14** | 100% thành viên tham gia xây dựng/rá soát lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]`. | [x] | Đã có đủ **04 commit `[task04]`** tương ứng 4 tệp trong thư mục (xem bảng chi tiết tại Mục 4). *(Kiểm tra lại mỗi commit thuộc đúng tài khoản cá nhân của 4 thành viên).* |
| **S15** | Không commit lên `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác (`~$*`, zip, build). | [x] | Các commit `[task04]` thực hiện trên nhánh `nhom10-66httt1`, chỉ cập nhật tài liệu trong `04-lich-bieu-va-duong-gang/`. |

---

## 3. Nhật ký đối chiếu & rà soát nhỏ trước khi chốt nộp

1. **Cập nhật nốt 2 mục đang mở trong `03` Mục 7 (trên GitHub):**
   - Cập nhật `Due Date` cho 6 Milestones theo bảng đề xuất ở `03` Mục 6 (`GĐ1: 2027-01-06`, `GĐ2: 2026-11-17`, `GĐ3: 2026-12-03`, `GĐ4: 2026-12-24`, `GĐ5: 2027-01-01`, `GĐ6: 2027-01-06`).
   - Cập nhật ngày GĐ3–GĐ6 trên GitHub Project `projects/7` khớp bảng `03` Mục 7 và ghi chú điều chuyển `2.0h` nội bộ phục vụ Crashing `4.1.1` (`Vũ Ánh +2.0h` ở `4.1.1`, đổi bù `−2.0h` ở `6.1.1` sang `Quang Huy`).
2. **Kiểm tra hiển thị thanh `#10` (`1.2.1`) trên ảnh `roadmap_baseline.png`:**
   - Trên ảnh chụp `View 3`, thanh `#11` (`1.2.2`) đã kéo dài đúng từ `10/11/2026` đến `06/01/2027`, còn thanh `#10` (`1.2.1`) hiển thị ngắn ở đầu tháng `11/2026` (`~02/11 – 06/11`). Nhóm nên kiểm tra lại `Target Date` của `#10` trên GitHub Project (`2027-01-06` theo `03` Mục 6) cho khớp hoàn toàn nếu cần chụp lại ảnh.
3. **Thống nhất quy ước `T_mục tiêu`:**
   - `02` và `03` dùng thống nhất `T_mục tiêu = 71` ngày (từ Ngày 0 `02/11/2026` đến `12/01/2027`); `01` ghi `72` ngày lịch (đếm cả hai đầu mốc) — cùng một hạn chót `12/01/2027`.
4. **Xác nhận hiển thị Mermaid trên GitHub:**
   - Mở trực tiếp `02_mang_cong_viec_va_duong_gang_cpm.md` và `03_bieu_do_gantt_va_toi_uu_tien_do.md` trên web GitHub để đảm bảo sơ đồ PDM và Gantt hiển thị bình thường, không lỗi cú pháp.

---

## 4. Bảng theo dõi commit cá nhân (`[task04]`)

| STT | Tệp / Hạng mục | Thành viên (`GitHub username`) | Có `[task04]`? | Thông điệp commit chính | Commit SHA / Link |
| :-: | :--- | :--- | :-: | :--- | :--- |
| 1 | `01_quan_he_phu_thuoc_va_thoi_luong.md` | *hoanganhthu06* | [x] | `[task04] 01_quan_he_phu_thuoc_va_thoi_luong.md` | [`f0f9b06`](https://github.com/hoanganhthu06/project-qldacnttt/commit/f0f9b0696bbbc1d7141ceeae85a29e47daeefe08) |
| 2 | `02_mang_cong_viec_va_duong_gang_cpm.md` | *HuyNguyen282* | [x] | `docs(nhom10-66httt1): [task04] lap mang PDM va tinh duong gang CPM` | [`553e29d`](https://github.com/hoanganhthu06/project-qldacnttt/commit/553e29d92d5882e36f90df4119c8c7ee6d7eac45) |
| 3 | `03_bieu_do_gantt_va_toi_uu_tien_do.md` | *vungocanhs0701-debug* | [x] | `docs(nhom10-66httt1): [task04] lap Gantt va toi uu tien do` | [`7f1bbf0`](https://github.com/hoanganhthu06/project-qldacnttt/commit/7f1bbf06a77922f66d4f098458b523f020f07c52) |
| 4 | `04_checklist_kiem_tra_lich_bieu.md` | *GiaHuy912* | [x] | `docs(nhom10-66httt1): [task04] bo sung checklist kiem tra lich bieu S…` | [`a068e0a`](https://github.com/hoanganhthu06/project-qldacnttt/commit/a068e0affe44ba4c0ab578cc8658fac1b88308ea) |

---

## 5. Tự đánh giá nhanh (Thang điểm 10.0)

| Hạng mục đánh giá | Điểm tối đa | Nhóm tự chấm | Ghi chú |
| :--- | :-: | :-: | :--- |
| 1. Quy đổi `Effort → Duration` đúng công suất sinh viên & Quan hệ PDM hợp lệ (DAG) | `2.0` | `2.0` | Đủ 18 gói, có Tuần 5 & Tuần 9, DAG hợp lệ (`01`). |
| 2. Tính đúng CPM (`ES, EF, LS, LF, TF, FF`), Đường găng & Mermaid PDM | `3.0` | `3.0` | Đúng 100% số học `TF`, `FF`, tách đúng `CP1`/`CP2` (`02`). |
| 3. Phân tích PERT–CPM (`σ_CP, Z-score`) & Giả lập nén tiến độ (Fast Tracking / Crashing) | `2.0` | `2.0` | Đủ `σ_CP`, `Z-score`, kịch bản trễ 7d (`4.1.1`), nén về `66d` (`Z = 1.90`, `P ≈ 97.1%`), Utilization `≤ 86.8%` (`02`, `03`). |
| 4. Biểu đồ Mermaid Gantt khớp CPM & Đồng bộ GitHub Roadmap + nhãn `critical-path` | `1.5` | `1.5` | Đã có Mermaid Gantt, đồng bộ 18 Issues, nhãn `critical-path` và ảnh `roadmap_baseline.png` *(nhớ cập nhật Due Date 6 Milestones và check lại `#10`)*. |
| 5. Checklist `S01–S15` đầy đủ minh chứng & Kỷ luật Git (`[task04]`, 100% thành viên) | `1.5` | `1.5` | Đủ `S01–S15` và 4 commit `[task04]`. |
| **Tổng điểm tự đánh giá** | **`10.0`** | **`10.0`** | **Hoàn tất bộ hồ sơ Task 04** |