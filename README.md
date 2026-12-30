# PickleBook

Website quản lý đặt sân Pickleball và dịch vụ đi kèm.

## 1. Thông tin dự án

- Trường Đại học Kinh tế – Đại học Đà Nẵng
- Học phần: Kiểm thử phần mềm
- Lớp: 50K14.2
- Nhóm: 12
- Giảng viên hướng dẫn: TS. Trần Thị Thúy Trinh
- Thời gian thực hiện: 20/12/2026 – 14/03/2027

## 2. Thành viên nhóm

| STT | Họ và tên | Vai trò |
| --- | --- | --- |
| 1 | Nguyễn Đình Quang | Scrum Master, Backend Developer |
| 2 | Nguyễn Đặng Phú | Frontend Developer |
| 3 | Nguyễn Văn Tín | Business Analyst, Test Lead |
| 4 | Phạm Phú Quốc | Automation Tester |
| 5 | Hoàng Lê Khánh Vân | Manual Tester |

## 3. Giới thiệu

PickleBook là website hỗ trợ quản lý đặt sân và dịch vụ
tại Sân Năm Tạo, Đà Nẵng. Hệ thống giúp khách hàng tra cứu
lịch trống, đặt sân trực tuyến và hỗ trợ nhân viên quản lý
lịch sân, dịch vụ, thanh toán và công nợ.

## 4. Chức năng chính

- Quản lý tài khoản và phân quyền.
- Quản lý sân, bảng giá và ưu đãi.
- Đặt sân trực tuyến và đặt sân tại quầy.
- Quản lý lịch đặt sân cố định.
- Quản lý đơn đặt sân.
- Quản lý dịch vụ đi kèm.
- Quản lý thanh toán, hoàn tiền và công nợ.

## 5. Công nghệ sử dụng

| Thành phần | Công nghệ |
| --- | --- |
| Backend | Python, Django |
| Frontend | HTML, CSS, JavaScript, Bootstrap 5 |
| Cơ sở dữ liệu | SQLite |
| Kiểm thử | Pytest, Playwright |
| Quản lý mã nguồn | Git, GitHub |

## 6. Cấu trúc dự án

| Thư mục | Nội dung |
| --- | --- |
| docs/ | Tài liệu phân tích, thiết kế và kiểm thử |
| src/ | Mã nguồn ứng dụng |
| tests/ | Mã nguồn kiểm thử tự động |
| test_artifacts/ | Test Case, Bug Report và minh chứng kiểm thử |

## 7. Phương pháp phát triển Scrum

Dự án PickleBook áp dụng Scrum trong quá trình phát triển
và kiểm thử phần mềm. Nhóm thực hiện phân tích, thiết kế,
lập trình và kiểm thử trong từng Sprint.

### 7.1. Vai trò trong Scrum

| Vai trò | Người phụ trách |
| --- | --- |
| Product Owner | Anh Thịnh – Chủ Sân Năm Tạo |
| Scrum Master | Nguyễn Đình Quang |
| Developers | Quang, Phú, Tín, Quốc, Vân |

### 7.2. Kế hoạch Sprint

| Giai đoạn | Thời gian | Mục tiêu |
| --- | --- | --- |
| Chuẩn bị | 21/12/2026 – 03/01/2027 | Khảo sát, xác định yêu cầu và thiết lập dự án |
| Sprint 1 | 04/01 – 17/01/2027 | Tài khoản, quản lý sân, tra cứu và đặt sân |
| Sprint 2 | 18/01 – 31/01/2027 | Quản lý đơn, đặt cọc, thanh toán và hoàn tiền |
| Sprint 3 | 01/02 – 14/02/2027 | Lịch cố định, dịch vụ và cấn trừ công nợ |
| Sprint 4 | 15/02 – 28/02/2027 | Tích hợp hệ thống, quản lý công nợ và kiểm thử vòng 1 |
| Sprint 5 | 01/03 – 14/03/2027 | Kiểm thử vòng 2, hoàn thiện và bàn giao |

### 7.3. Các sự kiện Scrum

- Sprint Planning: Xác định mục tiêu và lập kế hoạch Sprint.
- Daily Scrum: Trao đổi tiến độ và điều chỉnh kế hoạch trong
  15 phút mỗi ngày làm việc.
- Sprint Review: Đánh giá sản phẩm và tiếp nhận phản hồi.
- Sprint Retrospective: Rút kinh nghiệm và cải tiến cách làm việc.

### 7.4. Tiêu chí hoàn thành (Definition of Done)

Một yêu cầu được xem là hoàn thành khi:

- Đáp ứng đầy đủ tiêu chí chấp nhận.
- Mã nguồn đã được kiểm tra và tích hợp vào nhánh main.
- Chạy được trên môi trường thử nghiệm.
- Các ca kiểm thử liên quan đạt yêu cầu.
- Có minh chứng kiểm thử.
- Tài liệu liên quan được cập nhật khi cần thiết.

## 8. Quy trình làm việc nhóm

- Google Sheets: Quản lý nhiệm vụ và tiến độ Sprint.
- GitHub: Quản lý mã nguồn, nhánh và Pull Request.
- Figma: Thiết kế giao diện người dùng.
- Draw.io: Thiết kế sơ đồ hệ thống.

Xem chi tiết [Hướng dẫn sử dụng Git](docs/GIT_WORKFLOW.md).