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