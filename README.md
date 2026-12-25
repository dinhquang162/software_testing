# Hệ thống Quản lý Đặt sân Pickleball (PickleBook)

Đồ án môn **Kiểm thử phần mềm** – Nhóm 5 thành viên (`Quang`, `Phú`, `Quốc`, `Tín`, `Vân`).

## 1. Công nghệ sử dụng
- **Backend / Web:** Python, Django, SQLite3
- **Frontend:** HTML5, CSS3, Bootstrap 5 (CDN), Chart.js (CDN)
- **Kiểm thử tự động:** `pytest`, `pytest-django`, `pytest-html`, `Playwright (Python)`

## 2. Cấu trúc thư mục dự kiến
- `docs/`: Đặc tả nghiệp vụ gốc (`01_BUSINESS_RULES.md`), sơ đồ `.drawio` (BPMN, UCD, Activity, Sequence, ERD), Đặc tả UC & bảng CSDL, Test Plan, Test Summary Report.
- `src/`: Mã nguồn ứng dụng Django (bắt đầu từ Tuần 3 sau khi chốt Giai đoạn 1).
- `tests/`: Unit/API test (`pytest-django`) & E2E UI test (`Playwright POM`).
- `test_artifacts/`: Bộ Test Case, Bug Tracking List & bằng chứng kiểm thử (`evidence/cycle1`, `evidence/cycle2`).

## 3. Hướng dẫn cài đặt môi trường chung
```powershell
git clone https://github.com/dinhquang162/software_testing.git
cd software_testing
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
```

## 4. Quy tắc làm việc Git
- Không push thẳng lên nhánh `main`.
- Mỗi nhiệm vụ tạo nhánh riêng (VD: `docs/system-design`, `docs/wireframe`, `test/setup`, `feat/...`, `fix/BUG-xxx`) rồi mở **Pull Request** để Leader review & merge.