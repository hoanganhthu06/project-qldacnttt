# 03. PHÂN CÔNG VÀ CÂN BẰNG TẢI CÔNG VIỆC

## 1. Thông tin dự án

- **Đề tài:** Xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI.
- **Nhóm:** `nhom10-66httt1`.
- **GitHub Project:** [Quản lý nhiệm vụ - Nhóm 10](https://github.com/users/hoanganhthu06/projects/7).
- **Kho mã nguồn:** [hoanganhthu06/project-qldacnttt](https://github.com/hoanganhthu06/project-qldacnttt).

Thành viên nhóm:

| STT | Thành viên | Vai trò theo thông tin nhóm |
|---:|---|---|
| 1 | Hoàng Thị Anh Thư | Nhóm trưởng / PM |
| 2 | Vũ Thị Ánh | Thành viên |
| 3 | Nguyễn Quang Huy | Thành viên |
| 4 | Hoàng Lã Gia Huy | Thành viên |

## 2. Thống kê phân công và cân bằng tải

Số lượng Issue được thống kê từ bảng ánh xạ WBS – Issues trong báo cáo chung nhóm. Estimate của các Issue chưa được cung cấp nên chưa thể tính tổng nỗ lực theo ngày công/giờ.

| Thành viên | Issue phụ trách | Số Issue | Tổng Estimate | Nhận xét tải theo số lượng |
|---|---|---:|---|---|
| Hoàng Thị Anh Thư | #6, #7, #8, #9, #10, #11 | 6 | Chưa có dữ liệu | Cao nhất theo số Issue |
| Vũ Thị Ánh | #12, #13, #14, #15, #18 | 5 | Chưa có dữ liệu | Khối lượng theo số Issue tương đối cao |
| Nguyễn Quang Huy | #1, #2, #16, #17 | 4 | Chưa có dữ liệu | Mức trung bình |
| Hoàng Lã Gia Huy | #3, #4, #5 | 3 | Chưa có dữ liệu | Thấp nhất theo số Issue |

### 2.1. Nhận xét

- Hoàng Thị Anh Thư đang được giao 6/18 Issue, chiếm khoảng 33,3%.
- Vũ Thị Ánh được giao 5/18 Issue, chiếm khoảng 27,8%.
- Nguyễn Quang Huy được giao 4/18 Issue, chiếm khoảng 22,2%.
- Hoàng Lã Gia Huy được giao 3/18 Issue, chiếm khoảng 16,7%.

Xét theo số lượng Issue, phân công hiện tại chưa hoàn toàn đồng đều. Tuy nhiên, số Issue không phản ánh đầy đủ độ khó hoặc thời gian thực hiện. Ví dụ, xây dựng API, tích hợp và kiểm thử có thể cần nỗ lực khác với viết biên bản hoặc chuẩn bị tài liệu. Vì vậy, chưa thể kết luận chính xác cân bằng tải nếu chưa có Estimate của từng Issue.

### 2.2. Đề xuất đánh giá cân bằng tải

1. Bổ sung Estimate cho đủ 18 Issue, thống nhất một đơn vị (giờ hoặc ngày công).
2. Tính tổng Estimate theo từng Assignee, không chỉ đếm số Issue.
3. Đối chiếu với vai trò RACI và năng lực/chuyên môn của từng thành viên.
4. Nếu chênh lệch tải lớn, nhóm trưởng trao đổi với các thành viên để điều chỉnh người thực hiện; cập nhật đồng thời Issue và bảng ánh xạ.
5. Không tự ý thay Assignee trên báo cáo nếu chưa được nhóm thống nhất.

## 3. Mô phỏng vòng đời Issue

Task 02 yêu cầu tối thiểu hai Issue được thực hành đủ bốn bước: Nhận việc → Liên kết commit → Kiểm duyệt → Đóng hoàn tất.

Có thể chọn hai Issue giai đoạn đầu đã có trong báo cáo nhóm:

- Issue #8 – WBS 1.1.1: Thống nhất đề tài và phạm vi.
- Issue #12 – WBS 2.1.1: Tổng quan tài liệu.

### 3.1. Issue #8 – Thống nhất đề tài và phạm vi

| Bước | Nội dung cần thể hiện |
|---|---|
| 1. Nhận việc | Assignee Hoàng Thị Anh Thư chuyển Status từ Todo sang In Progress và bình luận xác nhận bắt đầu. |
| 2. Liên kết commit | Commit cập nhật tài liệu phạm vi trên nhánh `nhom10-66httt1`, message có `[task02]` và `Refs #8`. |
| 3. Kiểm duyệt | Chuyển Issue sang In Review; PM đối chiếu Deliverable và Acceptance Criteria, tick các tiêu chí đạt và bình luận phê duyệt. |
| 4. Đóng hoàn tất | Chuyển Status sang Done và Close Issue. |

**Commit tham chiếu:** Chưa được cung cấp – bổ sung SHA commit thực tế.

Mẫu commit tham khảo (chỉ sử dụng nếu nội dung commit đúng với công việc đã làm):

```bash
git commit -m "docs(nhom10-66httt1): [task02] cap nhat pham vi du an (Refs #8)"
```

### 3.2. Issue #12 – Tổng quan tài liệu

| Bước | Nội dung cần thể hiện |
|---|---|
| 1. Nhận việc | Assignee Vũ Thị Ánh chuyển Status từ Todo sang In Progress và bình luận xác nhận bắt đầu. |
| 2. Liên kết commit | Commit bổ sung tài liệu tổng quan trên nhánh `nhom10-66httt1`, message có `[task02]` và `Refs #12`. |
| 3. Kiểm duyệt | Chuyển Issue sang In Review; PM kiểm tra nội dung tổng quan tài liệu và Acceptance Criteria, tick các tiêu chí đạt. |
| 4. Đóng hoàn tất | Chuyển Status sang Done và Close Issue. |

**Commit tham chiếu:** Chưa được cung cấp – bổ sung SHA commit thực tế.

Mẫu commit tham khảo (chỉ sử dụng nếu nội dung commit đúng với công việc đã làm):

```bash
git commit -m "docs(nhom10-66httt1): [task02] bo sung tong quan tai lieu (Refs #12)"
```

> Báo cáo chung hiện ghi Issue #8 và #12 ở trạng thái Done. Tuy nhiên, chưa có SHA commit, bình luận nhận việc, ảnh review hoặc lịch sử chuyển trạng thái được cung cấp. Vì vậy, phần trên là kịch bản/khung ghi nhận cần đối chiếu với lịch sử Issue thật, không khẳng định nhóm đã thực hiện đủ bốn bước. Chỉ điền SHA và đánh dấu hoàn thành sau khi kiểm tra commit trên GitHub.

## 4. Mô phỏng Change Request – CR-01

### 4.1. Tình huống đề xuất

**Tiêu đề:** `[CR-01] Bổ sung chức năng gửi thông báo nhắc lịch học qua email`

**Nhãn:** `type:change-request`

**Mô tả yêu cầu:** Trong quá trình xây dựng ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa, nhóm giả định nhận được đề xuất bổ sung chức năng gửi email nhắc sinh viên về lịch học và nhiệm vụ sắp đến hạn. Chức năng này được xem là yêu cầu phát sinh để mô phỏng quy trình kiểm soát thay đổi phạm vi.

> Đây là tình huống giả lập để thực hành Task 02, không phải yêu cầu đã được xác nhận từ người dùng hoặc nội dung WBS ban đầu.

### 4.2. Phân tích tác động

| Khía cạnh | Tác động dự kiến |
|---|---|
| Phạm vi (WBS) | Phát sinh chức năng gửi email nhắc lịch; chưa có gói công việc tương ứng trong 18 gói WBS đã ánh xạ. |
| Tiến độ | Cần thêm thời gian phân tích, thiết kế, phát triển và kiểm thử; có thể ảnh hưởng mốc hoàn thành prototype. |
| Nhân lực | Cần người phụ trách nghiệp vụ/API, người tích hợp và người kiểm thử. |
| Nỗ lực/chi phí | Phát sinh Estimate mới; cần ước lượng trước khi quyết định đưa vào kế hoạch. |
| Rủi ro | Tăng độ phức tạp, phụ thuộc dịch vụ gửi email và phát sinh lỗi tích hợp. |

### 4.3. Phương án xử lý đề xuất

Đề xuất **không đưa chức năng gửi email vào phạm vi thực hiện của giai đoạn hiện tại**. Nhóm ghi nhận yêu cầu để xem xét ở phiên bản/giai đoạn tiếp theo, tránh Scope Creep và bảo vệ tiến độ của các gói WBS đã thống nhất.

Nếu nhóm trưởng/PM phê duyệt phương án từ chối trong giai đoạn hiện tại, thực hiện trên GitHub:

1. Tạo Issue mới với tiêu đề `[CR-01] Bổ sung chức năng gửi thông báo nhắc lịch học qua email`.
2. Gắn nhãn `type:change-request`.
3. Ghi đầy đủ nguồn phát sinh, mô tả, phân tích tác động và phương án xử lý.
4. Sau khi có quyết định từ PM, nếu từ chối: gắn thêm `out-of-scope`, bình luận lý do và đóng Issue theo lựa chọn `Close as not planned`.

### 4.4. Quyết định phê duyệt

| Nội dung | Trạng thái |
|---|---|
| Người quyết định | Hoàng Thị Anh Thư – Nhóm trưởng/PM |
| Phương án đề xuất | Từ chối đưa vào phạm vi giai đoạn hiện tại; xem xét ở giai đoạn sau |
| Quyết định thực tế | Chưa được nhóm xác nhận trong thông tin cung cấp |
| Issue CR-01 | Chưa có số Issue/link thực tế |
| Trạng thái đóng | Chỉ cập nhật sau khi PM quyết định và thao tác trên GitHub |

**Mẫu bình luận nếu PM quyết định từ chối:**

```text
Nhóm thống nhất chưa đưa yêu cầu gửi thông báo nhắc lịch học qua email
vào phạm vi thực hiện của giai đoạn hiện tại. Yêu cầu làm phát sinh thêm
công việc phân tích, phát triển, tích hợp và kiểm thử, có nguy cơ ảnh hưởng
tiến độ prototype. Nhóm ghi nhận để xem xét ở giai đoạn tiếp theo.
```

Không đăng bình luận mẫu này như quyết định đã được phê duyệt khi PM chưa xác nhận.

## 5. Tổng kết

Nhóm đã có bảng ánh xạ 18 gói công việc WBS cấp 3 sang 18 GitHub Issues, kèm người phụ trách và trạng thái theo báo cáo chung. Số lượng Issue phân công lần lượt là: Hoàng Thị Anh Thư 6, Vũ Thị Ánh 5, Nguyễn Quang Huy 4 và Hoàng Lã Gia Huy 3.

Để hồ sơ Task 02 đủ căn cứ nghiệm thu, nhóm cần bổ sung/đối chiếu các minh chứng thực tế: Estimate, Start Date, Target Date, SHA commit của tối thiểu hai Issue, lịch sử Review/đóng Issue và link Issue CR-01 cùng quyết định cuối cùng của PM.

## 6. Checklist trước khi nộp

- [ ] Số lượng Issue theo từng thành viên khớp GitHub Projects.
- [ ] Đã bổ sung Estimate cho toàn bộ Issue.
- [ ] Đã điền Start Date và Target Date.
- [ ] Đã xác minh hai Issue mô phỏng có đủ lịch sử nhận việc, commit, review và đóng.
- [ ] Đã ghi SHA commit thực tế cho Issue #8 và #12 (hoặc hai Issue khác được chọn).
- [ ] Đã tạo Issue CR-01 và gắn `type:change-request`.
- [ ] Đã ghi quyết định thực tế của PM.
- [ ] Nếu từ chối CR-01, đã gắn `out-of-scope` và đóng bằng `Close as not planned`.
- [ ] Có ảnh chụp Issue Review hoặc CR-01 trong `images/issue_review_sample.png`.
- [ ] Mỗi thành viên có ít nhất một commit hợp lệ chứa `[task02]` bằng tài khoản GitHub cá nhân.
