# Hướng dẫn sử dụng Git – PickleBook

## 1. Nguyên tắc chung

- Không push trực tiếp lên nhánh main.
- Mỗi nhiệm vụ thực hiện trên một nhánh riêng.
- Cập nhật main trước khi tạo nhánh mới.
- Tạo Pull Request sau khi hoàn thành nhiệm vụ.
- Nhóm trưởng kiểm tra và merge Pull Request.
- Không đưa mật khẩu, file .env và dữ liệu cá nhân lên GitHub.

## 2. Quy ước đặt tên nhánh

| Tiền tố | Mục đích | Ví dụ |
| --- | --- | --- |
| feat/ | Phát triển chức năng | feat/login |
| fix/ | Sửa lỗi | fix/booking-conflict |
| docs/ | Tài liệu | docs/use-case |
| test/ | Kiểm thử | test/login |
| chore/ | Cấu hình dự án | chore/setup-django |

## 3. Quy trình thực hiện nhiệm vụ

### Bước 1. Cập nhật mã nguồn

```bash
git switch main
git pull origin main
```

### Bước 2. Tạo nhánh mới

```bash
git switch -c feat/login
```

### Bước 3. Thực hiện công việc và commit

```bash
git status
git add .
git commit -m "feat: xây dựng chức năng đăng nhập"
```

### Bước 4. Push lên GitHub

```bash
git push -u origin feat/login
```

### Bước 5. Tạo Pull Request

- Truy cập repository trên GitHub.
- Chọn Compare & pull request.
- Chọn nhánh đích là main.
- Mô tả công việc đã thực hiện.
- Chọn Create pull request.
- Chờ nhóm trưởng kiểm tra và merge.

### Bước 6. Sau khi Pull Request được merge

```bash
git switch main
git pull origin main
git branch -d feat/login
```

## 4. Quy ước commit

| Tiền tố | Ý nghĩa |
| --- | --- |
| feat: | Thêm chức năng |
| fix: | Sửa lỗi |
| docs: | Cập nhật tài liệu |
| test: | Thêm hoặc cập nhật kiểm thử |
| chore: | Cấu hình môi trường, thư viện |
| refactor: | Cải thiện cấu trúc mã nguồn |

## 5. Quy trình làm việc theo Scrum

### 5.1. Đầu Sprint

- Tham gia Sprint Planning.
- Nắm rõ mục tiêu Sprint (Sprint Goal).
- Thống nhất nhiệm vụ và thời hạn trên Google Sheets.
- Đọc User Story và tiêu chí chấp nhận liên quan.
- Cập nhật nhánh main trước khi bắt đầu công việc.

### 5.2. Trong Sprint

- Tạo nhánh riêng cho từng nhiệm vụ.
- Cập nhật trạng thái công việc trên Google Sheets.
- Tham gia Daily Scrum trong 15 phút mỗi ngày làm việc.
- Thông báo những khó khăn ảnh hưởng đến tiến độ.
- Thực hiện kiểm thử và lưu minh chứng.
- Tạo Pull Request khi hoàn thành nhiệm vụ.

### 5.3. Cuối Sprint

- Kiểm tra các tiêu chí hoàn thành (Definition of Done).
- Trình diễn sản phẩm tại Sprint Review.
- Cập nhật kết quả và tiếp nhận phản hồi.
- Đưa yêu cầu chưa hoàn thành trở lại Product Backlog.
- Tham gia Sprint Retrospective để cải tiến cách làm việc.

## 6. Quy ước liên kết User Story

### 6.1. Đặt tên nhánh

Cấu trúc: <loại công việc>/<mã user story>-<mô tả>

| Tên nhánh | Nội dung |
| --- | --- |
| feat/us01-register | Xây dựng chức năng đăng ký |
| feat/us02-login | Xây dựng chức năng đăng nhập |
| feat/us11-booking | Xây dựng chức năng đặt sân |
| test/us11-booking | Kiểm thử chức năng đặt sân |
| fix/us11-booking-conflict | Sửa lỗi trùng lịch |
| docs/us11-booking | Cập nhật tài liệu đặt sân |

Với nhiệm vụ chung không gắn với User Story cụ thể,
sử dụng quy ước đặt tên nhánh tại mục 2.

### 6.2. Đặt tên commit

Cấu trúc: loại công việc(mã US): nội dung thực hiện

Ví dụ:

```text
feat(US01): xây dựng chức năng đăng ký
feat(US02): xử lý đăng nhập bằng số điện thoại
test(US11): kiểm tra hai khách đặt trùng sân
fix(US11): khắc phục lỗi giữ chỗ trùng giờ
docs(US11): cập nhật đặc tả đặt sân
```

### 6.3. Nội dung Pull Request

```markdown
## Thông tin
- Sprint:
- User Story:
- Mã công việc:

## Nội dung thực hiện
-

## Kết quả kiểm tra
-

## Minh chứng
-

## Checklist
- [ ] Đã kiểm tra nội dung thay đổi.
- [ ] Đã đáp ứng tiêu chí chấp nhận liên quan.
- [ ] Đã thực hiện kiểm thử nếu có thay đổi mã nguồn.
- [ ] Đã cập nhật tài liệu liên quan.
- [ ] Đã cập nhật tiến độ trên Google Sheets.
```

## 7. Quy định cập nhật tiến độ

| Trạng thái | Ý nghĩa |
| --- | --- |
| Cần làm | Nhiệm vụ đã được lên kế hoạch |
| Đang làm | Thành viên đang thực hiện |
| Đang vướng | Có vấn đề cần hỗ trợ |
| Chờ kiểm tra | Đã hoàn thành phần việc và chờ kiểm tra |
| Hoàn thành | Đã được kiểm tra và merge nếu có PR |

Mỗi thành viên cập nhật tiến độ và nhật ký sau mỗi buổi làm việc.
Đính kèm đường dẫn Pull Request hoặc minh chứng tương ứng.