# Sprint Backlog & Quản lý

Mẫu theo dõi **Master Plan & Sprint Backlog** phân cấp **Hạng mục (Task lớn) → Công việc con (Sub-task)**, có đầy đủ ngày bắt đầu, ngày kết thúc, số ngày (tự động tính), trạng thái đổ màu theo tiến độ và tổng quan theo PIC.

> Dữ liệu công việc và tên thành viên `A, B, C` mang tính minh họa.

- **File Excel (đầy đủ định dạng màu sắc, dropdown & công thức tự động)**: [Sprint Backlog & Quản lý.xlsx](./Sprint%20Backlog%20%26%20Qu%E1%BA%A3n%20l%C3%BD.xlsx)

## Chú thích trạng thái (Legend)

| Trạng thái | Ý nghĩa |
| --- | --- |
| 🟢 Hoàn thành | Đã hoàn thành công việc |
| 🟡 Đang làm | Đang thực hiện |
| 🔴 Chưa làm | Chưa bắt đầu |
| 🟣 Bị chặn | Đang vướng / chờ xử lý |
| 🟠 Cần quyết định | Cần chốt phương án / quyết định |

## 1. Backlog (Task lớn & Task nhỏ)

| # | Hạng mục & Công việc | Sprint | Ưu tiên | PIC (Chính) | Hỗ trợ | Trạng thái | Ngày bắt đầu | Ngày kết thúc | Số ngày | Check | Đầu ra (Output / DoD) | Vướng mắc / Ghi chú | Link Spec / PR |
| --- | --- | --- | --- | --- | --- | --- | :---: | :---: | ---: | :---: | --- | --- | --- |
| **1** | **Hạng mục 1: Khởi tạo & Chuẩn bị dự án — Sprint 1 (21/12/2026 - 28/12/2026)** | | | | | | **21/12/2026** | **28/12/2026** | **10** | **3/4** | | | |
| 1.1 | Công việc 1.1 | Sprint 1 | P0 | Ngọc | | 🟢 Hoàn thành | 21/12/2026 | 23/12/2026 | 2 | ✓ | Tài liệu mẫu 1.1 | | |
| 1.2 | Công việc 1.2 | Sprint 1 | P0 | A | Ngọc, B | 🟢 Hoàn thành | 23/12/2026 | 25/12/2026 | 2 | ✓ | Tài liệu mẫu 1.2 | | |
| 1.3 | Công việc 1.3 | Sprint 1 | P0 | B | A, C | 🟡 Đang làm | 24/12/2026 | 28/12/2026 | 4 | ☐ | Tài liệu mẫu 1.3 | - Vướng mắc: đang kiểm tra lại dữ liệu mẫu | |
| 1.4 | Công việc 1.4 | Sprint 1 | P1 | Ngọc | A | 🟢 Hoàn thành | 22/12/2026 | 24/12/2026 | 2 | ✓ | Tài liệu mẫu 1.4 | | |
| **2** | **Hạng mục 2: Thiết kế & Xây dựng chức năng — Sprint 2 (29/12/2026 - 10/01/2027)** | | | | | | **29/12/2026** | **10/01/2027** | **11** | **1/4** | | | |
| 2.1 | Công việc 2.1 | Sprint 2 | P0 | A | Ngọc | 🟢 Hoàn thành | 29/12/2026 | 31/12/2026 | 2 | ✓ | Tài liệu mẫu 2.1 | | |
| 2.2 | Công việc 2.2 | Sprint 2 | P0 | C | B | 🟡 Đang làm | 01/01/2027 | 04/01/2027 | 3 | ☐ | Tài liệu mẫu 2.2 | - Đang hoàn thiện bản nháp | |
| 2.3 | Công việc 2.3 | Sprint 2 | P1 | B | A | 🟣 Bị chặn | 04/01/2027 | 07/01/2027 | 3 | ☐ | Tài liệu mẫu 2.3 | - Chờ đầu ra từ Công việc 2.2 | |
| 2.4 | Công việc 2.4 | Sprint 2 | P2 | C | Ngọc | 🔴 Chưa làm | 07/01/2027 | 10/01/2027 | 3 | ☐ | Tài liệu mẫu 2.4 | | |
| **3** | **Hạng mục 3: Kiểm thử & Nghiệm thu — Sprint 3 (11/01/2027 - 20/01/2027)** | | | | | | **11/01/2027** | **20/01/2027** | **8** | **0/2** | | | |
| 3.1 | Công việc 3.1 | Sprint 3 | P1 | Ngọc | B, C | 🟠 Cần quyết định | 11/01/2027 | 15/01/2027 | 4 | ☐ | Tài liệu mẫu 3.1 | - Cần chốt tiêu chí nghiệm thu với nhóm | |
| 3.2 | Công việc 3.2 | Sprint 3 | P2 | A | C | 🔴 Chưa làm | 16/01/2027 | 20/01/2027 | 4 | ☐ | Tài liệu mẫu 3.2 | | |

## 2. Tổng quan PIC

| PIC | Tổng task chính | Hoàn thành | Đang làm | Chưa làm | Bị chặn / Chờ QĐ | Trễ hạn | Hỗ trợ | Tổng số ngày | % Hoàn thành |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ngọc | 3 | 2 | 0 | 0 | 1 | 0 | 3 | 8 | 66.7% |
| A | 3 | 2 | 0 | 1 | 0 | 0 | 3 | 8 | 66.7% |
| B | 2 | 0 | 1 | 0 | 1 | 0 | 3 | 7 | 0.0% |
| C | 2 | 0 | 1 | 1 | 0 | 0 | 3 | 6 | 0.0% |
| **TỔNG CỘNG** | **10** | **4** | **2** | **2** | **2** | **0** | **12** | **29** | **40.0%** |

## 3. Tổng quan theo Hạng mục (Task lớn)

| # | Hạng mục (Task lớn) | Ngày bắt đầu | Ngày kết thúc | Tổng số ngày | Tổng task con | Hoàn thành | % Hoàn thành |
| :---: | --- | :---: | :---: | ---: | ---: | ---: | ---: |
| 1 | Hạng mục 1: Khởi tạo & Chuẩn bị dự án — Sprint 1 (21/12/2026 - 28/12/2026) | 21/12/2026 | 28/12/2026 | 10 | 4 | 3 | 75.0% |
| 2 | Hạng mục 2: Thiết kế & Xây dựng chức năng — Sprint 2 (29/12/2026 - 10/01/2027) | 29/12/2026 | 10/01/2027 | 11 | 4 | 1 | 25.0% |
| 3 | Hạng mục 3: Kiểm thử & Nghiệm thu — Sprint 3 (11/01/2027 - 20/01/2027) | 11/01/2027 | 20/01/2027 | 8 | 2 | 0 | 0.0% |
| | **TỔNG CỘNG TOÀN DỰ ÁN** | **21/12/2026** | **20/01/2027** | **29** | **10** | **4** | **40.0%** |
