# 02 — MẠNG CÔNG VIỆC VÀ ĐƯỜNG GĂNG (CPM)

- **Nhóm / Lớp:** `nhom10-66httt1` — `66HTTT1`
- **Đề tài NCKH:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI
- **Ngày 0:** 02/11/2026 · **Hạn chót mục tiêu:** 12/01/2027 (T_mục tiêu = 71 ngày)
- **Đầu vào:** `01_quan_he_phu_thuoc_va_thoi_luong.md` (D, quan hệ PDM) và `../03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` (O, P, E)

## 1. Quy ước tính

Đơn vị là ngày lịch. Gói chiếm các ngày từ ES đến EF − 1. `T_dự án = max(EF)`.

| Quan hệ i → j | Duyệt xuôi | Duyệt ngược | FF của i theo quan hệ này |
| :-- | :-- | :-- | :-- |
| FS | ES_j ≥ EF_i + Lag | LF_i ≤ LS_j − Lag | ES_j − Lag − EF_i |
| SS | ES_j ≥ ES_i + Lag | LS_i ≤ LS_j − Lag | ES_j − Lag − ES_i |
| FF | EF_j ≥ EF_i + Lag | LF_i ≤ LF_j − Lag | EF_j − Lag − EF_i |

Nhiều tiền nhiệm lấy MAX, nhiều kế tiếp lấy MIN. Gói cuối có `FF = T_dự án − EF`.

## 2. Bảng CPM cho 18 gói WBS Cấp 3

| Mã WBS | D (ngày) | Tiền nhiệm | ES | EF | LS | LF | TF | FF | Găng? | Lịch sớm (2026–2027) |
| :-- | --: | :-- | --: | --: | --: | --: | --: | --: | :--: | :-- |
| `1.1.1` | 3 | — | 0 | 3 | 0 | 3 | 0 | 0 | **Có** | 02/11 – 04/11 |
| `1.1.2` | 3 | 1.1.1 | 3 | 6 | 59 | 62 | 56 | 2 | Không | 05/11 – 07/11 |
| `1.2.1` | 5 | 1.1.1 | 3 | 8 | 57 | 62 | 54 | 0 | Không | 05/11 – 09/11 |
| `1.2.2` | 4 | 1.1.2, 1.2.1 (SS+5) | 8 | 12 | 62 | 66 | 54 | 54 | Không | 10/11 – 13/11 |
| `2.1.1` | 5 | 1.1.1 | 3 | 8 | 3 | 8 | 0 | 0 | **Có** | 05/11 – 09/11 |
| `2.1.2` | 5 | 2.1.1 (SS) | 3 | 8 | 3 | 8 | 0 | 0 | **Có** | 05/11 – 09/11 |
| `2.2.1` | 3 | 2.1.1, 2.1.2 | 8 | 11 | 8 | 11 | 0 | 0 | **Có** | 10/11 – 12/11 |
| `2.2.2` | 5 | 2.2.1 | 11 | 16 | 11 | 16 | 0 | 0 | **Có** | 13/11 – 17/11 |
| `3.1.1` | 11 | 2.2.2 | 16 | 27 | 16 | 27 | 0 | 0 | **Có** | 18/11 – 28/11 |
| `3.1.2` | 5 | 2.2.2, 3.1.1 | 27 | 32 | 27 | 32 | 0 | 0 | **Có** | 29/11 – 03/12 |
| `3.2.1` | 5 | 2.2.2 | 16 | 21 | 31 | 36 | 15 | 0 | Không | 18/11 – 22/11 |
| `4.1.1` | 10 | 3.1.1, 3.1.2 | 32 | 42 | 32 | 42 | 0 | 0 | **Có** | 04/12 – 13/12 |
| `4.2.1` | 6 | 3.2.1 | 21 | 27 | 36 | 42 | 15 | 15 | Không | 23/11 – 28/11 |
| `4.3.1` | 8 | 4.1.1, 4.2.1 | 42 | 50 | 42 | 50 | 0 | 0 | **Có** | 14/12 – 21/12 |
| `5.1.1` | 7 | 4.3.1 | 50 | 57 | 50 | 57 | 0 | 0 | **Có** | 22/12 – 28/12 |
| `5.2.1` | 4 | 5.1.1 | 57 | 61 | 57 | 61 | 0 | 0 | **Có** | 29/12 – 01/01 |
| `6.1.1` | 5 | 5.2.1, 1.2.2 (FF) | 61 | 66 | 61 | 66 | 0 | 0 | **Có** | 02/01 – 06/01 |
| `6.2.1` | 3 | 5.2.1, 6.1.1 | 66 | 69 | 66 | 69 | 0 | 0 | **Có** | 07/01 – 09/01 |

Tiền nhiệm không ghi ký hiệu là FS, Lag 0.

**T_dự án = 69 ngày**, kết thúc sớm nhất ngày **09/01/2027**, trước hạn 12/01/2027 (`T_mục tiêu = 71 ngày`) **2 ngày**.

**Tự kiểm tra:**

- [x] `EF = ES + D` và `LS = LF − D` ở cả 18 gói.
- [x] `TF = LS − ES = LF − EF ≥ 0` ở cả 18 gói.
- [x] `0 ≤ FF ≤ TF` ở cả 18 gói.
- [x] Tổng D trên mỗi đường găng bằng 69 ngày.

## 3. Sơ đồ mạng PDM

```mermaid
flowchart LR
    W111["1.1.1 Thống nhất đề tài, phạm vi (3d)<br/>ES:0 EF:3<br/>LS:0 LF:3 TF:0"]:::crit
    W112["1.1.2 Lập kế hoạch, phân công (3d)<br/>ES:3 EF:6<br/>LS:59 LF:62 TF:56"]
    W121["1.2.1 Họp nhóm, biên bản (5d)<br/>ES:3 EF:8<br/>LS:57 LF:62 TF:54"]
    W122["1.2.2 Báo cáo tiến độ, rủi ro (4d)<br/>ES:8 EF:12<br/>LS:62 LF:66 TF:54"]
    W211["2.1.1 Tổng quan tài liệu (5d)<br/>ES:3 EF:8<br/>LS:3 LF:8 TF:0"]:::crit
    W212["2.1.2 Khảo sát giải pháp (5d)<br/>ES:3 EF:8<br/>LS:3 LF:8 TF:0"]:::crit
    W221["2.2.1 Thu thập, làm sạch dữ liệu (3d)<br/>ES:8 EF:11<br/>LS:8 LF:11 TF:0"]:::crit
    W222["2.2.2 Đặc tả yêu cầu (5d)<br/>ES:11 EF:16<br/>LS:11 LF:16 TF:0"]:::crit
    W311["3.1.1 Kiến trúc và thử AI API (11d)<br/>ES:16 EF:27<br/>LS:16 LF:27 TF:0"]:::crit
    W312["3.1.2 Thiết kế CSDL (5d)<br/>ES:27 EF:32<br/>LS:27 LF:32 TF:0"]:::crit
    W321["3.2.1 Wireframe, giao diện (5d)<br/>ES:16 EF:21<br/>LS:31 LF:36 TF:15"]
    W411["4.1.1 API và tích hợp AI (10d)<br/>ES:32 EF:42<br/>LS:32 LF:42 TF:0"]:::crit
    W421["4.2.1 Giao diện React (6d)<br/>ES:21 EF:27<br/>LS:36 LF:42 TF:15"]
    W431["4.3.1 Tích hợp E2E, demo (8d)<br/>ES:42 EF:50<br/>LS:42 LF:50 TF:0"]:::crit
    W511["5.1.1 Kiểm thử (7d)<br/>ES:50 EF:57<br/>LS:50 LF:57 TF:0"]:::crit
    W521["5.2.1 Phân tích, sửa lỗi (4d)<br/>ES:57 EF:61<br/>LS:57 LF:61 TF:0"]:::crit
    W611["6.1.1 Báo cáo tổng kết (5d)<br/>ES:61 EF:66<br/>LS:61 LF:66 TF:0"]:::crit
    W621["6.2.1 Slide, demo, bảo vệ (3d)<br/>ES:66 EF:69<br/>LS:66 LF:69 TF:0"]:::crit
    W111 --> W112
    W111 --> W121
    W111 --> W211
    W112 --> W122
    W211 --> W221
    W212 --> W221
    W221 --> W222
    W222 --> W311
    W222 --> W312
    W222 --> W321
    W311 --> W312
    W311 --> W411
    W312 --> W411
    W321 --> W421
    W411 --> W431
    W421 --> W431
    W431 --> W511
    W511 --> W521
    W521 --> W611
    W521 --> W621
    W611 --> W621
    W121 -->|"SS +5d"| W122
    W211 -->|"SS"| W212
    W122 -->|"FF"| W611
    classDef crit fill:#FEF2F2,stroke:#B91C1C,stroke-width:2.5px,color:#991B1B;
    linkStyle 2,4,5,6,7,10,12,14,16,17,18,20,22 stroke:#B91C1C,stroke-width:3px;
```

Nút và mũi tên màu đỏ thuộc đường găng.

## 4. Đường găng và nhánh cận găng

| Loại nhánh | Chuỗi mã WBS | Thời lượng (ngày) | TF nhỏ nhất | Nhận xét |
| :-- | :-- | --: | --: | :-- |
| **Đường găng CP1** | 1.1.1 → 2.1.1 → 2.2.1 → 2.2.2 → 3.1.1 → 3.1.2 → 4.1.1 → 4.3.1 → 5.1.1 → 5.2.1 → 6.1.1 → 6.2.1 | 69 | 0 | Trễ 1 ngày là dự án trễ 1 ngày |
| **Đường găng CP2** | 1.1.1 → 2.1.2 → 2.2.1 → 2.2.2 → 3.1.1 → 3.1.2 → 4.1.1 → 4.3.1 → 5.1.1 → 5.2.1 → 6.1.1 → 6.2.1 | 69 | 0 | Song song với CP1 ở đoạn nghiên cứu (`2.1.1` SS `2.1.2`) |
| Nhánh có dự trữ gần nhất | 2.2.2 → 3.2.1 → 4.2.1 → 4.3.1 | — | 15 | Trễ quá 15 ngày sẽ thành găng |
| Nhánh quản lý | 1.1.2 / 1.2.1 → 1.2.2 → 6.1.1 | — | 54 | Rủi ro tiến độ thấp |

Không có nhánh cận găng với TF từ 1 đến 3 ngày.

`1.2.1` và `1.2.2` là công việc định kỳ, D chỉ là số ngày công tương đương. TF lớn của hai gói này không có nghĩa là được dời toàn bộ việc họp và báo cáo về cuối dự án.

## 5. PERT–CPM và Z-score

`σ_D = σ_E / quỹ giờ tuần × 7`, với `σ_E = (P − O) / 6`. Số hiển thị 2 chữ số, phép tính giữ nguyên độ chính xác.

### 5.1. Độ lệch chuẩn của các gói găng

| Mã WBS | E (h) | σ_E (h) | Quỹ giờ (h/w) | D (ngày) | σ_D (ngày) | σ²_D |
| :-- | --: | --: | --: | --: | --: | --: |
| `1.1.1` | 5.33 | 0.67 | 18.00 | 3 | 0.26 | 0.07 |
| `2.1.1` | 11.67 | 1.67 | 18.00 | 5 | 0.65 | 0.42 |
| `2.1.2` | 6.33 | 1.00 | 9.00 | 5 | 0.78 | 0.60 |
| `2.2.1` | 9.50 | 1.50 | 27.10 | 3 | 0.39 | 0.15 |
| `2.2.2` | 11.50 | 1.50 | 18.00 | 5 | 0.58 | 0.34 |
| `3.1.1` | 10.67 | 1.67 | 9.00 | 11 | 1.30 | 1.68 |
| `3.1.2` | 8.50 | 1.17 | 18.10 | 5 | 0.45 | 0.20 |
| `4.1.1` | 36.33 | 5.67 | 27.10 | 10 | 1.46 | 2.14 |
| `4.3.1` | 13.50 | 2.83 | 27.10 | 8 | 0.73 | 0.54 |
| `5.1.1` | 12.50 | 1.83 | 18.10 | 7 | 0.71 | 0.50 |
| `5.2.1` | 16.00 | 2.67 | 36.10 | 4 | 0.52 | 0.27 |
| `6.1.1` | 17.50 | 2.17 | 27.10 | 5 | 0.56 | 0.31 |
| `6.2.1` | 11.50 | 1.50 | 36.10 | 3 | 0.29 | 0.08 |

Phương sai chỉ cộng theo từng đường găng, không cộng cả `2.1.1` và `2.1.2` vào cùng một đường.

### 5.2. Z-score

| Thông số | CP1 (qua `2.1.1`) | CP2 (qua `2.1.2`) |
| :-- | --: | --: |
| D_CP (ngày) | 69 | 69 |
| Σσ²_D (ngày²) | 6.71 | 6.89 |
| σ_CP (ngày) | 2.59 | 2.63 |
| T_mục tiêu (ngày) | 71 | 71 |
| Z = (71 − D_CP) / σ_CP | 0.77 | 0.76 |
| P(X ≤ T_mục tiêu) | 78.00% | 77.69% |

**Kết luận:** Dù `D_CP = 69 < 71`, xác suất đúng hạn chỉ khoảng **77.7–78.0%**, vẫn thấp hơn ngưỡng an toàn 85%.

- ☐ Đạt chuẩn (P ≥ 85%)
- [x] **Cần nén tiến độ ở Bước 6** (Fast Tracking / Crashing) để đạt `P ≥ 85%` và có đệm dự phòng rủi ro trễ trước khi chốt Baseline.

Muốn đạt `P ≥ 85%` (`Z ≥ 1.04`) thì `D_CP` cần khoảng **68 ngày** trở xuống; để chịu được kịch bản trễ và đạt `P ≥ 95%`, mục tiêu nén trong tệp 03 đưa `D_CP` về **66 ngày** (`06/01/2027`).

## 6. Lưu ý về giả định Duration

D trong tệp này lấy nguyên từ tệp 01, nơi phần giãn do tuần thi/nghỉ được tính theo Start Date của TH2. Ngày ES tính bằng CPM có thể lệch nhẹ so với ngày TH2 (ví dụ `4.3.1` chạy 14/12–21/12 theo CPM, không còn rơi vào Tuần 9). Nếu giãn lại D động theo lịch CPM thì `3.1.1` = 9, `3.1.2` = 4, `4.1.1` = 13, `4.3.1` = 4, `5.1.1` = 5, `6.1.1` = 9 ngày và `T_dự án = 67 ngày`. Kết luận cần nén tiến độ để đạt đệm an toàn `P ≥ 85%` không thay đổi.
