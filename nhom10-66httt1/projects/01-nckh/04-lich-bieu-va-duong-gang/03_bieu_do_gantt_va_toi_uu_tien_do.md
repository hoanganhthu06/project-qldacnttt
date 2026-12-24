# 03 — BIỂU ĐỒ GANTT VÀ TỐI ƯU TIẾN ĐỘ

- **Nhóm / Lớp:** `nhom10-66httt1` — `66HTTT1`
- **Đề tài:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Ngày 0:** `02/11/2026` · **Hạn mục tiêu:** `12/01/2027` · `T_mục tiêu = 71 ngày`
- **Nguồn CPM:** [`02_mang_cong_viec_va_duong_gang_cpm.md`](./02_mang_cong_viec_va_duong_gang_cpm.md)
- **Nguồn phân công / ước lượng:** [`03_danh_gia_va_can_bang_nguon_luc.md`](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md), [`02_bang_uoc_luong_pert_wbs.md`](../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md)

## 1. Cơ sở lập lịch và giả định nén

CPM ban đầu có `T_dự án = 79 ngày` và hai đường găng song song qua `2.1.1`, `2.1.2`, trong khi hạn mục tiêu là 71 ngày. Phương án dưới đây giữ nguyên 18 gói WBS và Effort đã ước lượng ở TH3; thời gian được rút ngắn bằng cách tổ chức công việc song song và phân chia lại nguồn lực.

Các quan hệ được thay đổi có điều kiện:

| Quan hệ sau nén | Điều kiện kỹ thuật / điểm kiểm soát |
| :-- | :-- |
| `3.1.2 → 4.1.1`: `SS + 4 ngày` thay cho `FS` | Backend bắt đầu sau khi có schema/API contract sơ bộ; ERD và script CSDL vẫn phải hoàn tất trước khi kết thúc tích hợp. Chốt schema trước khi mở rộng CRUD, review thay đổi schema hằng ngày. |
| `4.3.1 → 5.1.1`: `SS + 5 ngày` và `FF 0` | QA viết/chạy smoke test trên các luồng tích hợp đã ổn định; bộ kiểm thử hoàn tất không sớm hơn bản tích hợp cuối. Regression đầy đủ chỉ chạy sau khi demo ổn định. |
| `5.2.1 → 6.1.1`: `SS + 2 ngày` và `FF 0` | Viết trước phần phương pháp, thiết kế và tổng quan; chỉ chốt kết quả, số liệu và kết luận sau khi hoàn tất đánh giá/sửa lỗi. |
| `6.1.1 → 6.2.1`: `SS + 4 ngày` và `FF 0` | Dựng slide từ nội dung báo cáo đã được duyệt; hoàn tất slide không sớm hơn báo cáo tổng kết. |

Phương án này chỉ áp dụng khi API contract, dữ liệu mẫu và môi trường tích hợp đã sẵn sàng. Nếu chưa đạt các điều kiện đó, cần giảm phần công việc làm song song và tính lại CPM.

## 2. Kịch bản trễ 7 ngày và tác động

| Thông tin kịch bản | Kết quả |
| :-- | :-- |
| Gói găng có σ lớn nhất | `4.1.1 – Xây dựng API, thuật toán lập lịch và tích hợp AI` (`#1`, `σ_E = 5.67h`, `σ_D = 1.96 ngày`) |
| Nguyên nhân giả định | Rủi ro tích hợp thuật toán chống trùng lịch với phản hồi JSON/rate limit của LLM API; cần xử lý thêm lỗi và kiểm tra hợp đồng API. |
| Trước khi trễ | `D_CP = 79 ngày`; dùng đường găng có σ lớn hơn `σ_CP = 3.38 ngày`, `Z = -2.37`, `P(X ≤ T) ≈ 0.89%`. |
| Nếu chậm 7 ngày, chưa xử lý | `D_CP = 86 ngày`; `Z = (71 − 86) / 3.38 = -4.44`; xác suất đúng hạn `< 0.01%`. |

Để tính xác suất sau nén, giữ `σ_CP = 3.38 ngày` như CPM ban đầu vì chưa có số liệu mới để ước lượng lại độ lệch chuẩn. Xác suất được tính theo xấp xỉ chuẩn PERT–CPM.

## 3. Phương án Fast Tracking và Crashing

| Kỹ thuật | Gói tác động | Biện pháp và mức nén mô hình | Utilization / chi phí | Rủi ro và kiểm soát |
| :-- | :-- | :-- | :-- | :-- |
| Fast Tracking | `4.1.1` | Bắt đầu backend sớm 3 ngày theo schema/API contract sơ bộ (`SS+4` với `3.1.2`). | Không tăng tổng Effort; không phát sinh nhân lực/chi phí trực tiếp. | Rework schema/CRUD. Chốt contract, mock data, review DB mỗi ngày; nếu contract đổi, dừng phần phụ thuộc thay vì tích lũy code sai. |
| Crashing | `4.1.1` | Chia phần Auth/CRUD và tài liệu endpoint cho Anh Thư; Quang Huy ưu tiên thuật toán lịch/AI. Mô hình D giảm `13 → 10 ngày` (`−3`). | Phân công Auth/CRUD `7h` đã có trong Task 03; không cộng lại vào tổng Effort. | Quang Huy vẫn là điểm nghẽn AI. Spike và rule-based constraint check phải có trước khi tăng tốc. |
| Fast Tracking | `5.1.1` | Bắt đầu test case/smoke test khi tích hợp đã ổn định 5 ngày; giữ `FF 0` để QA không đóng trước bản tích hợp cuối (`−3 ngày` overlap). | Không tăng tổng Effort trực tiếp. | Có thể phải chạy lại test nếu build thay đổi; đánh dấu build, giữ regression cuối sau khi E2E hoàn tất. |
| Crashing | `5.1.1` | Chia test độc lập chạy song song, D mô hình giảm `14 → 8 ngày` (`−6`). Chuyển `3h` trong Effort hiện có: Gia Huy `−3h`, Anh Thư `+2h`, Quang Huy `+1h`. | Utilization sau điều chuyển: Anh Thư `64.5/72 = 89.6%`; Vũ Ánh `61.5/72 = 85.4%`; Gia Huy `41.5/56 = 74.1%`; Quang Huy `82/90 = 91.1%`. Không ai vượt 100%; tổng E dự án vẫn `249.5h`. | Người hỗ trợ chỉ nhận test case độc lập; Gia Huy giữ vai trò QA/duyệt kết quả. Nếu tải tuần thực tế vượt kế hoạch, ưu tiên Fast Tracking, không ép làm thêm giờ. |
| Fast Tracking | `5.2.1 → 6.1.1` | Viết trước các phần ổn định của báo cáo từ ngày thứ 2 của gói đánh giá (`SS+2`, `FF 0`); kết quả cuối chỉ chốt sau khi đánh giá xong (`−2 ngày`). | Không tăng tổng Effort. | Số liệu thử nghiệm thay đổi làm phát sinh rework; khóa nội dung kết luận sau khi dữ liệu được duyệt. |
| Fast Tracking | `6.1.1 → 6.2.1` | Dựng slide từ báo cáo đã duyệt một phần từ ngày thứ 4 (`SS+4`, `FF 0`; overlap tối đa `3 ngày`). | Không tăng tổng Effort. | Slide có thể lệch báo cáo; dùng cùng bảng số liệu và kiểm tra chéo trước buổi tổng duyệt. |

**Kết quả sau xử lý:** các thay đổi trên đưa lịch theo kịch bản trễ từ `86` về `66 ngày` (tổng rút ngắn `20 ngày`, gồm overlap có điều kiện và rút ngắn lịch bằng phân chia công việc). Effort cơ sở không đổi; việc Crashing cần được xác nhận phân công trên GitHub Issues trước khi thực hiện.

## 4. CPM sau nén và kiểm tra hạn

| Chỉ số | Kết quả |
| :-- | :-- |
| Đường găng sau nén | `1.1.1 → (2.1.1 / 2.1.2) → 2.2.1 → 2.2.2 → 3.1.1 → 3.1.2 → 4.1.1 → 4.3.1 → 5.1.1 → 5.2.1 → 6.1.1 → 6.2.1` |
| Nhánh giao diện | `3.2.1 → 4.2.1` hoàn tất trước điểm hội tụ `4.3.1`; không còn quyết định ngày kết thúc trong kịch bản này. |
| Dự án kết thúc | `EF = 66 ngày`; ngày hoàn tất theo lịch là `06/01/2027`. |
| Dự trữ tới hạn mục tiêu | `71 − 66 = 5 ngày` theo quy ước CPM. |
| PERT–CPM sau nén | `Z = (71 − 66) / 3.38 = 1.48`; `P(X ≤ T) ≈ 93.1%`. |
| Kết luận | Đạt ngưỡng khuyến nghị `85%` theo giả định và quan hệ nén nêu trên; cần theo dõi mốc contract, tích hợp, QA và duyệt số liệu báo cáo. |

Ngày Gantt/bảng dưới đây dùng ngày bắt đầu tính cả ngày đó; `Target Date = Start Date + D − 1` cho các công việc liên tục. Hai gói quản lý `1.2.1` và `1.2.2` là công việc lặp: ngày Start/Target biểu thị cửa sổ theo dõi trên Roadmap, còn `D` là ngày công suất tương đương dùng trong CPM, không phải một thanh công việc liên tục dài tương ứng.

## 5. Biểu đồ Mermaid Gantt — Schedule Baseline tối ưu

```mermaid
gantt
  title Schedule Baseline - Nhom 10 66HTTT1 (kich ban da nen)
  dateFormat YYYY-MM-DD
  axisFormat %d/%m
  section M1 - Quan ly du an
  1.1.1 Chot de tai va pham vi :crit, w111, 2026-11-02, 3d
  1.1.2 Lap ke hoach va phan cong :w112, 2026-11-05, 3d
  1.2.1 Hop nhom dinh ky (D CPM 5d) :w121, 2026-11-02, 66d
  1.2.2 Bao cao dinh ky (D CPM 4d) :w122, 2026-11-10, 58d
  section M2 - Nghien cuu va yeu cau
  2.1.1 Tong quan tai lieu :crit, w211, 2026-11-05, 5d
  2.1.2 Khao sat giai phap tuong tu :crit, w212, 2026-11-05, 5d
  2.2.1 Thu thap va lam sach du lieu :crit, w221, 2026-11-10, 3d
  2.2.2 Dac ta yeu cau :crit, w222, 2026-11-13, 5d
  section M3 - Thiet ke
  3.1.1 Kien truc va thu nghiem AI API :crit, w311, 2026-11-18, 7d
  3.1.2 Thiet ke co so du lieu :crit, w312, 2026-11-25, 7d
  3.2.1 Wireframe va giao dien :w321, 2026-11-18, 11d
  section M4 - Xay dung prototype
  4.1.1 API va nghiep vu (10d ke hoach + 7d tre) :crit, w411, 2026-11-29, 17d
  4.2.1 Giao dien React va ket noi API :w421, 2026-11-29, 6d
  4.3.1 Tich hop E2E va demo :crit, w431, 2026-12-16, 8d
  section M5 - Kiem thu va danh gia
  5.1.1 Test case, smoke va regression :crit, w511, 2026-12-21, 8d
  5.2.1 Phan tich ket qua va sua loi :crit, w521, 2026-12-29, 4d
  section M6 - Bao cao va ban giao
  6.1.1 Bao cao tong ket (viet cuon chieu) :crit, w611, 2026-12-31, 7d
  6.2.1 Slide va tong duyet :crit, w621, 2027-01-04, 3d
```

Các task Fast Tracking dùng ngày bắt đầu tường minh vì Mermaid Gantt `after` biểu diễn nối tiếp theo điểm kết thúc, không biểu diễn đầy đủ `SS`, `FF` và Lag. Thanh `4.1.1` 17 ngày gồm 10 ngày thực hiện sau Crashing cộng 7 ngày trễ giả lập; đây là lịch theo tình huống đã xử lý, không phải khẳng định Effort thay đổi.

## 6. Bảng Schedule Baseline cuối cùng

| WBS | Issue | Milestone | Phụ trách chính (R) | Start Date | Target Date | D CPM / lịch tình huống | Đường găng? |
| :-- | :--: | :-- | :-- | :--: | :--: | :--: | :--: |
| `1.1.1` | [#8](https://github.com/hoanganhthu06/project-qldacnttt/issues/8) | GĐ1 | Hoàng Thị Anh Thư | 2026-11-02 | 2026-11-04 | 3 ngày | Có |
| `1.1.2` | [#9](https://github.com/hoanganhthu06/project-qldacnttt/issues/9) | GĐ1 | Hoàng Thị Anh Thư | 2026-11-05 | 2026-11-07 | 3 ngày | Không |
| `1.2.1` | [#10](https://github.com/hoanganhthu06/project-qldacnttt/issues/10) | GĐ1 | Hoàng Thị Anh Thư | 2026-11-02 | 2027-01-06 | 5 ngày công suất tương đương; lặp định kỳ | Không |
| `1.2.2` | [#11](https://github.com/hoanganhthu06/project-qldacnttt/issues/11) | GĐ1 | Hoàng Lã Gia Huy | 2026-11-10 | 2027-01-06 | 4 ngày công suất tương đương; lặp định kỳ | Không |
| `2.1.1` | [#12](https://github.com/hoanganhthu06/project-qldacnttt/issues/12) | GĐ2 | Vũ Thị Ánh | 2026-11-05 | 2026-11-09 | 5 ngày | Có |
| `2.1.2` | [#13](https://github.com/hoanganhthu06/project-qldacnttt/issues/13) | GĐ2 | Vũ Thị Ánh | 2026-11-05 | 2026-11-09 | 5 ngày | Có |
| `2.2.1` | [#14](https://github.com/hoanganhthu06/project-qldacnttt/issues/14) | GĐ2 | Vũ Thị Ánh | 2026-11-10 | 2026-11-12 | 3 ngày | Có |
| `2.2.2` | [#15](https://github.com/hoanganhthu06/project-qldacnttt/issues/15) | GĐ2 | Vũ Thị Ánh | 2026-11-13 | 2026-11-17 | 5 ngày | Có |
| `3.1.1` | [#16](https://github.com/hoanganhthu06/project-qldacnttt/issues/16) | GĐ3 | Nguyễn Quang Huy | 2026-11-18 | 2026-11-24 | 7 ngày | Có |
| `3.1.2` | [#17](https://github.com/hoanganhthu06/project-qldacnttt/issues/17) | GĐ3 | Nguyễn Quang Huy | 2026-11-25 | 2026-12-01 | 7 ngày | Có |
| `3.2.1` | [#18](https://github.com/hoanganhthu06/project-qldacnttt/issues/18) | GĐ3 | Vũ Thị Ánh | 2026-11-18 | 2026-11-28 | 11 ngày | Không |
| `4.1.1` | [#1](https://github.com/hoanganhthu06/project-qldacnttt/issues/1) | GĐ4 | Nguyễn Quang Huy | 2026-11-29 | 2026-12-15 | 17 ngày trong kịch bản (10 ngày sau Crashing + 7 ngày trễ) | Có |
| `4.2.1` | [#2](https://github.com/hoanganhthu06/project-qldacnttt/issues/2) | GĐ4 | Nguyễn Quang Huy | 2026-11-29 | 2026-12-04 | 6 ngày | Không |
| `4.3.1` | [#3](https://github.com/hoanganhthu06/project-qldacnttt/issues/3) | GĐ4 | Hoàng Lã Gia Huy | 2026-12-16 | 2026-12-23 | 8 ngày | Có |
| `5.1.1` | [#4](https://github.com/hoanganhthu06/project-qldacnttt/issues/4) | GĐ5 | Hoàng Lã Gia Huy | 2026-12-21 | 2026-12-28 | 8 ngày sau Crashing | Có |
| `5.2.1` | [#5](https://github.com/hoanganhthu06/project-qldacnttt/issues/5) | GĐ5 | Hoàng Lã Gia Huy | 2026-12-29 | 2027-01-01 | 4 ngày | Có |
| `6.1.1` | [#6](https://github.com/hoanganhthu06/project-qldacnttt/issues/6) | GĐ6 | Hoàng Thị Anh Thư | 2026-12-31 | 2027-01-06 | 7 ngày | Có |
| `6.2.1` | [#7](https://github.com/hoanganhthu06/project-qldacnttt/issues/7) | GĐ6 | Hoàng Thị Anh Thư | 2027-01-04 | 2027-01-06 | 3 ngày | Có |

### Due Date Milestone đề xuất

| Milestone | Due Date cuối theo Baseline | Căn cứ |
| :-- | :--: | :-- |
| GĐ1 – Quản lý dự án | 2027-01-06 | Gói `1.2.1`, `1.2.2` là hoạt động lặp đến khi đóng dự án; `1.2.2` kết thúc không sớm hơn báo cáo tổng kết theo quan hệ FF. |
| GĐ2 – Nghiên cứu & phân tích yêu cầu | 2026-11-17 | Ngày kết thúc muộn nhất của `2.2.2`. |
| GĐ3 – Thiết kế | 2026-12-01 | Ngày kết thúc muộn nhất của `3.1.2`. |
| GĐ4 – Xây dựng prototype | 2026-12-23 | Ngày kết thúc muộn nhất của `4.3.1`. |
| GĐ5 – Kiểm thử & đánh giá | 2027-01-01 | Ngày kết thúc của `5.2.1`. |
| GĐ6 – Báo cáo & bàn giao | 2027-01-06 | Báo cáo và slide hoàn tất cùng ngày. |

## 7. Đồng bộ GitHub Projects Roadmap

- [x] Cập nhật `Start Date` và `Target Date` cho 18 Issues theo bảng Baseline. Với `#10`, `#11`, ngày tháng thể hiện khoảng thời gian hoạt động định kỳ.
- [ ] Cập nhật Due Date cho 6 Milestones theo bảng trên.
- [x] Gắn nhãn `critical-path` màu `#B60205` cho các Issue găng: `#8`, `#12`, `#13`, `#14`, `#15`, `#16`, `#17`, `#1`, `#3`, `#4`, `#5`, `#6`, `#7`.
- [ ] Cập nhật quan hệ phụ thuộc và phân công nguồn lực theo phương án nén.
- [x] Lưu ảnh Roadmap tại `images/roadmap_baseline.png`.

![Roadmap Baseline trên GitHub Projects](./images/roadmap_baseline.png)

Roadmap hiển thị ngày bắt đầu và kết thúc của các Issue theo Baseline. Nhãn `critical-path` được gắn trong các Issue; nhãn không hiển thị trực tiếp trên thanh Roadmap.

### Nhật ký đối chiếu Roadmap

| Issue | WBS | Start Date | Target Date | `critical-path`? | Trạng thái đối chiếu |
| :--: | :--: | :--: | :--: | :--: | :-- |
| `#8` | `1.1.1` | 2026-11-02 | 2026-11-04 | Có | Đã cập nhật ngày và nhãn |
| `#9` | `1.1.2` | 2026-11-05 | 2026-11-07 | Không | Đã cập nhật ngày |
| `#10` | `1.2.1` | 2026-11-02 | 2027-01-06 | Không | Đã cập nhật ngày |
| `#11` | `1.2.2` | 2026-11-10 | 2027-01-06 | Không | Đã cập nhật ngày |
| `#12` | `2.1.1` | 2026-11-05 | 2026-11-09 | Có | Đã cập nhật ngày và nhãn |
| `#13` | `2.1.2` | 2026-11-05 | 2026-11-09 | Có | Đã cập nhật ngày và nhãn |
| `#14` | `2.2.1` | 2026-11-10 | 2026-11-12 | Có | Đã cập nhật ngày và nhãn |
| `#15` | `2.2.2` | 2026-11-13 | 2026-11-17 | Có | Đã cập nhật ngày và nhãn |
| `#16` | `3.1.1` | 2026-11-18 | 2026-11-24 | Có | Đã cập nhật ngày và nhãn |
| `#17` | `3.1.2` | 2026-11-25 | 2026-12-01 | Có | Đã cập nhật ngày và nhãn |
| `#18` | `3.2.1` | 2026-11-18 | 2026-11-28 | Không | Đã cập nhật ngày |
| `#1` | `4.1.1` | 2026-11-29 | 2026-12-15 | Có | Đã cập nhật ngày và nhãn |
| `#2` | `4.2.1` | 2026-11-29 | 2026-12-04 | Không | Đã cập nhật ngày |
| `#3` | `4.3.1` | 2026-12-16 | 2026-12-23 | Có | Đã cập nhật ngày và nhãn |
| `#4` | `5.1.1` | 2026-12-21 | 2026-12-28 | Có | Đã cập nhật ngày và nhãn |
| `#5` | `5.2.1` | 2026-12-29 | 2027-01-01 | Có | Đã cập nhật ngày và nhãn |
| `#6` | `6.1.1` | 2026-12-31 | 2027-01-06 | Có | Đã cập nhật ngày và nhãn |
| `#7` | `6.2.1` | 2027-01-04 | 2027-01-06 | Có | Đã cập nhật ngày và nhãn |

## 8. Ghi chú trước khi chốt Baseline

1. CPM ban đầu có `T_mục tiêu = 71 ngày` và thời lượng dự án `79 ngày`. `Target Date` trong bảng tính cả ngày bắt đầu.
2. Gói `4.1.1` có thời lượng `17 ngày` trong bảng tình huống vì biểu diễn `10 ngày sau Crashing + 7 ngày trễ giả lập`; Effort PERT vẫn giữ `36.33h`.
3. Việc thay đổi phân công kiểm thử là điều chuyển `3h` trong E hiện có, không cộng giờ mới vào tổng `249.5h`. Xác nhận lại bảng Capacity/Utilization và assignee trên GitHub trước khi chốt.
4. Ảnh Roadmap sau khi cập nhật ngày được lưu tại `images/roadmap_baseline.png`.
5. Mốc kết thúc sau nén là `06/01/2027`, trước hạn mục tiêu `12/01/2027`. Nếu không đáp ứng được điều kiện kỹ thuật hoặc nguồn lực, cần điều chỉnh phương án và tính lại CPM.
