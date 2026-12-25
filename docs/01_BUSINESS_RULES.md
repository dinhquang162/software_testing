# ĐẶC TẢ NGHIỆP VỤ GỐC – HỆ THỐNG QUẢN LÝ ĐẶT SÂN PICKLEBALL (v1.1)

- **Tên dự án:** Hệ thống Quản lý Đặt sân Pickleball (PickleBook)
- **Nhóm (5 TV):** Quang (Leader/Dev 1), Phú (Dev 2), Quốc (QA Auto), Tín (SA/Test Lead), Vân (QA Manual/Docs)
- **Công nghệ:** Python, Django, SQLite3, HTML/Bootstrap 5, Chart.js, Pytest-Django, Playwright
- **Mục đích file:** Bản gốc duy nhất (Single Source of Truth) để cả 5 thành viên chạy song song không lệch nhau.

---

## 1. Phạm vi ngoài dự án (Out-of-scope – ghi rõ vào Test Plan)
- **Đổi lịch trực tiếp (Reschedule):** Khách muốn đổi giờ sẽ hủy đơn cũ theo chính sách `BR-15` và đặt đơn mới.
- **Đặt lịch lặp tự động nhiều tuần (Recurring Booking):** Chỉ áp dụng cơ chế phân hạng Khách cố định (`BR-08`).
- **Cổng thanh toán ngân hàng/ví điện tử thật:** Sử dụng luồng xác nhận thanh toán cọc mô phỏng.

---

## 2. Danh sách 8 Use Case chính 

| Mã UC | Tên Use Case chính | Tác nhân (Actor) | Mô tả phạm vi | Người viết Đặc tả UC |
| :--- | :--- | :--- | :--- | :--- |
| **UC01** | Quản lý Tài khoản & Phân quyền | Customer, Staff, Admin | Đăng ký, đăng nhập/xuất, phân quyền 3 role, quản lý hồ sơ/lịch sử khách, xét hạng Khách cố định (`BR-01, BR-08`). | **Tín** |
| **UC02** | Quản lý Sân & Bảng giá | Admin, Staff | CRUD Sân Pickleball trong nhà, thiết lập giá giờ thường/giờ vàng/phụ thu cuối tuần, chuyển trạng thái `ACTIVE`/`MAINTENANCE` (`BR-02, BR-03`). | **Tín** |
| **UC03** | Tra cứu Sân & Lịch trống | Customer, Staff | Tìm kiếm/lọc sân và xem bảng khung giờ trống theo ngày `05:00–23:00` theo ô 30 phút (`BR-02, BR-03, BR-06`). | **Tín** |
| **UC04** | Đặt sân, Áp mã giảm giá & Thanh toán cọc | Customer, Staff | Chọn sân/khung giờ, kiểm tra trùng lịch, tính tiền sân, áp Voucher (5 đk), chọn kèm nước/đồ thuê, tính cọc 2 mức `30%/50%` & xác nhận cọc mô phỏng; gồm đặt hộ tại quầy (`BR-03`–`BR-12`). | **Quang** |
| **UC05** | Quản lý Đơn đặt, Hủy lịch & Check-in/Checkout | Customer, Staff | Khách xem lịch sử & Hủy sân (hoàn cọc `24h/6h`, hoàn kho, hoàn lượt mã); Staff xác nhận, Check-in, thêm nước/vợt phát sinh, Checkout & xác nhận trả đồ thuê (`BR-11`–`BR-15`). | **Quang** |
| **UC06** | Quản lý Nước uống, Đồ thuê & Bán lẻ (POS) | Admin, Staff | Admin CRUD Nước (`DRINK`), Đồ thuê (`RENTAL` – vợt/bóng Pick) & nhập kho; Staff bán lẻ nước vãng lai tại quầy (`POS`, `booking = NULL`) và trừ kho tự động (`BR-11, BR-12`). | **Quang** |
| **UC07** | Quản lý Mã giảm giá (Voucher) | Admin | CRUD mã giảm giá (`PERCENT` có trần / `FIXED`), hạn dùng, giá trị tối thiểu, giới hạn lượt dùng & phân loại `ALL` / `REGULAR_ONLY` (`BR-09, BR-10`). | **Tín** |
| **UC08** | Thống kê & Báo cáo Doanh thu | Admin | Thống kê doanh thu & lượt đặt theo ngày/tháng, tách rõ 3 nguồn (Tiền sân – Nước uống – Đồ thuê) kèm biểu đồ `Chart.js` (`BR-14`). | **Tín** |

---

## 3. Quy tắc nghiệp vụ chi tiết 

| Mã BR | Nhóm | Nội dung quy tắc bắt buộc |
| :--- | :--- | :--- |
| **BR-01** | Phân quyền | Hệ thống có 3 vai trò (`Customer`, `Staff`, `Admin`). Truy cập URL ngoài thẩm quyền bị chặn (`HTTP 403` / chuyển hướng). |
| **BR-02** | Sân Pick | Toàn bộ là sân Pickleball trong nhà (không phân loại sân). Mỗi sân có trạng thái `ACTIVE` (Hoạt động) hoặc `MAINTENANCE` (Bảo trì). |
| **BR-03** | Khung giá | Giờ mở cửa `05:00–23:00`. Giờ vàng `16:00–21:00`; giờ thường `05:00–16:00` & `21:00–23:00`. Thứ 7 & Chủ nhật cộng phụ thu cuối tuần/giờ theo cấu hình sân. |
| **BR-04** | Thời lượng | Bước nhảy khung giờ `30 phút`; thời lượng tối thiểu `1.0 giờ`; không giới hạn tối đa (miễn trong `05:00–23:00`). Tự động tách tiền theo từng khối 30 phút vắt ngang giờ thường/giờ vàng. |
| **BR-05** | Thời hạn đặt | Không cho đặt thời điểm trong quá khứ; cho phép đặt trước tối đa `14 ngày` kể từ ngày hiện tại. |
| **BR-06** | Trùng lịch | Chặn đặt cùng 1 sân nếu tồn tại đơn hiệu lực (`PENDING`, `CONFIRMED`, `CHECKED_IN`) thỏa `start_new < end_old AND end_new > start_old`. Đặt sát giờ (`16:00–17:00` & `17:00–18:00`) hợp lệ. Sân `MAINTENANCE` không cho đặt mới. |
| **BR-07** | Tiền cọc | Tiền cọc chỉ tính trên **Tiền sân sau giảm giá**: thời lượng `1.0h–3.0h` cọc **`30%`**; thời lượng `> 3.0h` (từ `3.5h` trở lên) cọc **`50%`**. Phần còn lại + 100% tiền nước/đồ thuê thanh toán lúc Checkout. |
| **BR-08** | Khách cố định | Tài khoản tự động trở thành Khách cố định (`is_regular = True`) khi có **`>= 5` đơn ở trạng thái `COMPLETED`** (hoặc Admin bật/tắt thủ công). |
| **BR-09** | Phạm vi giảm | Mã giảm giá **chỉ giảm trên Tiền sân** (`final_field_amount = max(0, field_amount - discount)`), không giảm tiền nước/đồ thuê. Loại `PERCENT` có trần `max_discount`, hoặc `FIXED`. Tối đa 1 mã/đơn. |
| **BR-10** | 5 đk Voucher | Áp mã hợp lệ khi thỏa đủ 5 điều kiện: (1) `is_active = True`, (2) `valid_from <= now <= valid_to`, (3) `field_amount >= min_field_amount`, (4) `used_count < usage_limit` & `user_used < max_uses_per_user`, (5) đúng đối tượng (`ALL` hoặc `REGULAR_ONLY`). |
| **BR-11** | Bán nước & Thuê | Danh mục `ServiceItem` gồm 2 nhóm `DRINK` (nước tiêu hao) & `RENTAL` (vợt/bóng Pickleball tính theo lượt). Hỗ trợ 2 kênh: gắn vào `Booking` (`BOOKING_ADDON`) và bán lẻ vãng lai tại quầy (`WALK_IN`, `booking = NULL`). |
| **BR-12** | Tồn kho & Giá | Chặn nếu `quantity <= 0` hoặc `quantity > stock_quantity`. Lưu `unit_price_snapshot` tại thời điểm tạo đơn để đổi giá về sau không làm lệch hóa đơn cũ. |
| **BR-13** | Hoàn kho | Dùng cờ `stock_restored` chống hoàn kho đúp. Khi đơn bị `CANCELLED` trước `CHECKED_IN` → hoàn kho cả `DRINK` & `RENTAL`. Khi đơn `COMPLETED` (khách trả đồ) → chỉ hoàn lại số lượng `RENTAL`. |
| **BR-14** | Vòng đời đơn | Luồng hợp lệ: `PENDING → CONFIRMED → CHECKED_IN → COMPLETED` (hoặc `CANCELLED` / `NO_SHOW`). Chặn mọi thao tác chuyển trạng thái ngược/không hợp lệ. Mọi giao dịch tiền đều lưu vào bảng `Payment`. |
| **BR-15** | Hủy lịch | Chỉ áp dụng trên tiền cọc sân: hủy trước **`>= 24h`** hoàn `100%` cọc + hoàn kho + hoàn lượt mã; trước **`6h` đến `< 24h`** hoàn `50%` cọc + hoàn kho + hoàn lượt mã; trước **`< 6h`** mất `100%` cọc (hoàn `0đ`) + hoàn kho nếu chưa dùng. Không cho hủy đơn `CHECKED_IN`, `COMPLETED`, `CANCELLED` hoặc quá giờ bắt đầu. |

---

## 4. Yêu cầu phi chức năng 

### 4.1. Giao diện & Khả năng tương thích (Usability & Compatibility)
- **NFR-01 (Giao diện trực quan):** Thiết kế bằng Bootstrap 5 đồng nhất màu sắc, bố cục gọn; bảng lịch trống phân biệt rõ 3 trạng thái bằng màu (`Xanh = Trống`, `Đỏ = Đã đặt`, `Xám = Bảo trì`).
- **NFR-02 (Đáp ứng đa màn hình – Responsive):** Hiển thị tốt, không vỡ bố cục trên cả màn hình máy tính (`>= 1280px`) và điện thoại di động.
- **NFR-03 (Chuẩn hóa hiển thị Tiếng Việt):** Tiền tệ định dạng rõ theo VNĐ (VD: `150.000 đ`), ngày giờ chuẩn `dd/mm/yyyy HH:mm`; mọi thông báo thành công/lỗi validate hiển thị bằng Tiếng Việt nêu rõ nguyên nhân & cách sửa.
- **NFR-04 (Tương thích trình duyệt):** Vận hành ổn định trên các trình duyệt web phổ biến (`Google Chrome`, `Microsoft Edge`).

### 4.2. Bảo mật & Phiên làm việc (Security)
- **NFR-05 (Bảo mật tài khoản & phân quyền):** Mật khẩu được băm bảo mật (Django Password Hasher); bật chống tấn công CSRF trên mọi biểu mẫu; chặn tuyệt đối truy cập trái vai trò (`Customer / Staff / Admin`).
- **NFR-06 (Quản lý phiên đăng nhập):** Khi người dùng nhấn Đăng xuất, hệ thống xóa hoàn toàn phiên (Session) trên máy chủ; nhấn nút `Back` trên trình duyệt không thể xem lại hoặc thao tác trên trang nội bộ.

### 4.3. Hiệu năng & Độ tin cậy (Performance & Reliability)
- **NFR-07 (Tốc độ phản hồi):** Thời gian phản hồi các trang tra cứu sân, đặt sân, bán hàng POS và báo cáo doanh thu `<= 2 giây` trên môi trường local.
- **NFR-08 (Toàn vẹn dữ liệu):** Các thao tác đặt sân (kiểm tra trùng lịch + lưu đơn), trừ kho/hoàn kho và thanh toán được bọc trong giao dịch nguyên tử (`transaction.atomic()`); ngăn lỗi tạo trùng đơn khi người dùng nhấn đúp nút gửi (double-submit).

### 4.4. Bảo trì & Triển khai độc lập (Maintainability & Portability)
- **NFR-09 (Cấu trúc mã nguồn sạch):** Tách rõ tầng dữ liệu, xử lý nghiệp vụ, điều khiển và giao diện; kịch bản kiểm thử tự động tổ chức theo mô hình Page Object Model (POM).
- **NFR-10 (Triển khai độc lập):** Chạy ổn định trên môi trường local chỉ với Python + SQLite3 (không phụ thuộc máy chủ CSDL ngoài), có lệnh tạo/khôi phục dữ liệu mẫu (`seed_data`) dùng ngay cho kiểm thử và demo.

---

## 5. Khung 8 bảng Cơ sở dữ liệu 

1. **Người dùng:** Mã người dùng, Tên đăng nhập, Mật khẩu, Họ và tên, Email, Số điện thoại, Vai trò (`Khách hàng` / `Nhân viên` / `Quản trị viên`), Là khách cố định (`Có` / `Không`), Ngày tạo.
2. **Sân Pickleball:** Mã sân, Tên sân, Mô tả, Giá giờ thường (VNĐ/giờ), Giá giờ vàng (VNĐ/giờ), Phụ thu cuối tuần (VNĐ/giờ), Trạng thái (`Hoạt động` / `Bảo trì`), Ngày tạo, Ngày cập nhật.
3. **Mã giảm giá:** Mã khuyến mãi, Mã nhập (Code), Mô tả, Loại giảm (`Phần trăm` / `Số tiền cố định`), Giá trị giảm, Mức giảm tối đa, Tiền sân tối thiểu, Đối tượng áp dụng (`Tất cả` / `Chỉ khách cố định`), Thời gian bắt đầu, Thời gian kết thúc, Giới hạn lượt dùng tổng, Số lượt đã dùng, Giới hạn lượt/khách, Trạng thái kích hoạt.
4. **Đơn đặt sân:** Mã đơn đặt, Mã hiển thị đơn, Mã người dùng *(để trống nếu đặt hộ khách vãng lai)*, Tên khách vãng lai, SĐT khách vãng lai, Người tạo đơn, Mã sân, Mã giảm giá *(nếu có)*, Ngày chơi, Giờ bắt đầu, Giờ kết thúc, Tổng số giờ, Tiền sân gốc, Tiền được giảm, Tiền sân sau giảm, Tỷ lệ cọc (`30%` / `50%`), Tiền cọc phải đóng, Đã thanh toán cọc (`Có` / `Không`), Tiền hoàn cọc, Trạng thái đơn (`Chờ xác nhận` / `Đã xác nhận` / `Đang chơi` / `Hoàn thành` / `Đã hủy` / `Không đến`), Ghi chú, Thời điểm hủy, Ngày tạo, Ngày cập nhật.
5. **Nước uống & Đồ thuê:** Mã mặt hàng, Tên mặt hàng, Nhóm mặt hàng (`Nước uống` / `Đồ thuê`), Đơn vị tính (`Chai` / `Lon` / `Vợt/lượt` / `Bóng/lượt`), Đơn giá, Số lượng tồn/khả dụng, Trạng thái kinh doanh, Ngày tạo, Ngày cập nhật.
6. **Đơn dịch vụ:** Mã đơn dịch vụ, Mã hiển thị đơn, Mã đơn đặt sân *(để trống nếu bán lẻ tại quầy POS)*, Loại đơn (`Kèm đặt sân` / `Bán lẻ tại quầy`), Người tạo đơn, Tổng tiền dịch vụ, Trạng thái (`Chờ thanh toán` / `Đã thanh toán` / `Đã hủy`), Đã hoàn kho (`Có` / `Không`), Ngày tạo.
7. **Chi tiết đơn dịch vụ:** Mã chi tiết, Mã đơn dịch vụ, Mã mặt hàng, Số lượng, Đơn giá tại thời điểm bán, Thành tiền.
8. **Thanh toán:** Mã giao dịch, Mã đơn đặt sân *(nếu có)*, Mã đơn dịch vụ *(nếu có)*, Loại giao dịch (`Thu tiền cọc` / `Thanh toán cuối` / `Bán lẻ tại quầy` / `Hoàn tiền cọc`), Số tiền, Phương thức (`Tiền mặt` / `Chuyển khoản mô phỏng` / `Ví điện tử mô phỏng`), Thời điểm giao dịch, Nhân viên xử lý, Ghi chú.
---