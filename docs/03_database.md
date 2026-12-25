# ĐẶC TẢ CHI TIẾT CƠ SỞ DỮ LIỆU (8 BẢNG) – HỆ THỐNG ĐẶT SÂN PICKLEBALL

- **Người thực hiện:** Quang (Leader / Lead Dev)
- **Hệ quản trị CSDL:** SQLite3 (Django ORM)
- **Tài liệu gốc tham chiếu:** `docs/01_BUSINESS_RULES.md (v1.1)`

---

## 0. Tóm tắt quan hệ giữa 8 bảng (dùng vẽ ERD)
- **Người dùng (1) — (0..N) Đơn đặt sân** *(Khách hàng đặt sân; `Mã người dùng` có thể `NULL` nếu Nhân viên đặt hộ khách vãng lai)*
- **Người dùng (1) — (0..N) Đơn đặt sân** *(vai trò `Người tạo đơn`: Khách tự đặt hoặc Nhân viên đặt hộ)*
- **Người dùng (1) — (0..N) Đơn dịch vụ** *(vai trò `Người tạo đơn`)*
- **Người dùng (1) — (0..N) Thanh toán** *(vai trò `Nhân viên xử lý`)*
- **Sân Pickleball (1) — (0..N) Đơn đặt sân**
- **Mã giảm giá (0..1) — (0..N) Đơn đặt sân**
- **Đơn đặt sân (0..1) — (0..N) Đơn dịch vụ** *(`NULL` nếu là đơn bán lẻ tại quầy POS)*
- **Đơn dịch vụ (1) — (1..N) Chi tiết đơn dịch vụ**
- **Nước uống & Đồ thuê (1) — (0..N) Chi tiết đơn dịch vụ**
- **Đơn đặt sân (0..1) — (0..N) Thanh toán** & **Đơn dịch vụ (0..1) — (0..N) Thanh toán**

---

## 1. Bảng `Người dùng`
| STT | Thuộc tính | Kiểu dữ liệu | Ràng buộc |
| :---: | :--- | :--- | :--- |
| 1 | Mã người dùng | INTEGER | PK, Auto Increment |
| 2 | Tên đăng nhập | VARCHAR(50) | NOT NULL, UNIQUE |
| 3 | Mật khẩu | VARCHAR(128) | NOT NULL (băm Django Hasher; đầu vào `>= 6` ký tự) |
| 4 | Họ và tên | VARCHAR(100) | NOT NULL |
| 5 | Email | VARCHAR(100) | NOT NULL, UNIQUE, đúng định dạng Email |
| 6 | Số điện thoại | VARCHAR(10) | NOT NULL, UNIQUE, `CHECK (đủ 10 chữ số, bắt đầu bằng '0')` |
| 7 | Vai trò | VARCHAR(20) | NOT NULL, `CHECK IN ('Khách hàng', 'Nhân viên', 'Quản trị viên')`, mặc định `'Khách hàng'` |
| 8 | Là khách cố định | BOOLEAN | NOT NULL, mặc định `False` (`True` khi `>= 5` đơn Hoàn thành hoặc Admin bật) |
| 9 | Ngày tạo | DATETIME | NOT NULL, mặc định thời điểm hiện tại |

---

## 2. Bảng `Sân Pickleball`
| STT | Thuộc tính | Kiểu dữ liệu | Ràng buộc |
| :---: | :--- | :--- | :--- |
| 1 | Mã sân | INTEGER | PK, Auto Increment |
| 2 | Tên sân | VARCHAR(100) | NOT NULL, UNIQUE (VD: `"Sân Pickleball 1"`) |
| 3 | Mô tả | TEXT | Cho phép NULL |
| 4 | Giá giờ thường | DECIMAL(12,0) | NOT NULL, `CHECK (Giá giờ thường > 0)` (VNĐ/giờ) |
| 5 | Giá giờ vàng | DECIMAL(12,0) | NOT NULL, `CHECK (Giá giờ vàng >= Giá giờ thường)` (khung `16:00–21:00`) |
| 6 | Phụ thu cuối tuần | DECIMAL(12,0) | NOT NULL, mặc định `0`, `CHECK (Phụ thu cuối tuần >= 0)` (T7 & CN) |
| 7 | Trạng thái | VARCHAR(20) | NOT NULL, `CHECK IN ('Hoạt động', 'Bảo trì')`, mặc định `'Hoạt động'` |
| 8 | Ngày tạo | DATETIME | NOT NULL |
| 9 | Ngày cập nhật | DATETIME | NOT NULL |

---

## 3. Bảng `Mã giảm giá`
| STT | Thuộc tính | Kiểu dữ liệu | Ràng buộc |
| :---: | :--- | :--- | :--- |
| 1 | Mã khuyến mãi | INTEGER | PK, Auto Increment |
| 2 | Mã nhập (Code) | VARCHAR(30) | NOT NULL, UNIQUE (viết hoa, không dấu cách, VD: `VIP15`) |
| 3 | Mô tả | VARCHAR(255) | Cho phép NULL |
| 4 | Loại giảm | VARCHAR(20) | NOT NULL, `CHECK IN ('Phần trăm', 'Số tiền cố định')` |
| 5 | Giá trị giảm | DECIMAL(12,0) | NOT NULL, `CHECK (> 0)`; nếu `Phần trăm` thì `CHECK (1 <= Giá trị giảm <= 100)` |
| 6 | Mức giảm tối đa | DECIMAL(12,0) | Cho phép NULL (dùng làm trần khi `Loại giảm = 'Phần trăm'`), `CHECK (> 0)` |
| 7 | Tiền sân tối thiểu | DECIMAL(12,0) | NOT NULL, mặc định `0`, `CHECK (>= 0)` |
| 8 | Đối tượng áp dụng | VARCHAR(20) | NOT NULL, `CHECK IN ('Tất cả', 'Chỉ khách cố định')`, mặc định `'Tất cả'` |
| 9 | Thời gian bắt đầu | DATETIME | NOT NULL |
| 10 | Thời gian kết thúc | DATETIME | NOT NULL, `CHECK (Thời gian kết thúc > Thời gian bắt đầu)` |
| 11 | Giới hạn lượt dùng tổng | INTEGER | NOT NULL, `CHECK (> 0)` |
| 12 | Số lượt đã dùng | INTEGER | NOT NULL, mặc định `0`, `CHECK (0 <= Số lượt đã dùng <= Giới hạn lượt dùng tổng)` |
| 13 | Giới hạn lượt/khách | INTEGER | NOT NULL, mặc định `1`, `CHECK (> 0)` |
| 14 | Trạng thái kích hoạt | BOOLEAN | NOT NULL, mặc định `True` |

---

## 4. Bảng `Đơn đặt sân`
| STT | Thuộc tính | Kiểu dữ liệu | Ràng buộc |
| :---: | :--- | :--- | :--- |
| 1 | Mã đơn đặt | INTEGER | PK, Auto Increment |
| 2 | Mã hiển thị đơn | VARCHAR(20) | NOT NULL, UNIQUE (VD: `PB20261227-001`) |
| 3 | Mã người dùng | INTEGER | FK → `Người dùng`, cho phép NULL (nếu đặt hộ khách vãng lai) |
| 4 | Tên khách vãng lai | VARCHAR(100) | Cho phép NULL (bắt buộc nếu `Mã người dùng IS NULL`) |
| 5 | SĐT khách vãng lai | VARCHAR(10) | Cho phép NULL (bắt buộc 10 số bắt đầu bằng `'0'` nếu `Mã người dùng IS NULL`) |
| 6 | Người tạo đơn | INTEGER | FK → `Người dùng`, NOT NULL |
| 7 | Mã sân | INTEGER | FK → `Sân Pickleball`, NOT NULL (`ON DELETE PROTECT`) |
| 8 | Mã giảm giá | INTEGER | FK → `Mã giảm giá`, cho phép NULL (`ON DELETE SET NULL`) |
| 9 | Ngày chơi | DATE | NOT NULL (`Hôm nay <= Ngày chơi <= Hôm nay + 14 ngày` khi tạo mới) |
| 10 | Giờ bắt đầu | TIME | NOT NULL (`>= 05:00`, phút `IN (00, 30)`) |
| 11 | Giờ kết thúc | TIME | NOT NULL (`<= 23:00`, phút `IN (00, 30)`, `Giờ kết thúc > Giờ bắt đầu`) |
| 12 | Tổng số giờ | DECIMAL(4,1) | NOT NULL, `CHECK (Tổng số giờ >= 1.0)` |
| 13 | Tiền sân gốc | DECIMAL(12,0) | NOT NULL, `CHECK (>= 0)` |
| 14 | Tiền được giảm | DECIMAL(12,0) | NOT NULL, mặc định `0`, `CHECK (>= 0)` |
| 15 | Tiền sân sau giảm | DECIMAL(12,0) | NOT NULL, `CHECK (>= 0)` (`= max(0, Tiền sân gốc - Tiền được giảm)`) |
| 16 | Tỷ lệ cọc | INTEGER | NOT NULL, `CHECK IN (30, 50)` (`30` nếu `<= 3.0h`, `50` nếu `> 3.0h`) |
| 17 | Tiền cọc phải đóng | DECIMAL(12,0) | NOT NULL, `CHECK (>= 0)` |
| 18 | Đã thanh toán cọc | BOOLEAN | NOT NULL, mặc định `False` |
| 19 | Tiền hoàn cọc | DECIMAL(12,0) | NOT NULL, mặc định `0`, `CHECK (0 <= Tiền hoàn cọc <= Tiền cọc phải đóng)` |
| 20 | Trạng thái đơn | VARCHAR(20) | NOT NULL, `CHECK IN ('Chờ xác nhận', 'Đã xác nhận', 'Đang chơi', 'Hoàn thành', 'Đã hủy', 'Không đến')` |
| 21 | Ghi chú | TEXT | Cho phép NULL |
| 22 | Thời điểm hủy | DATETIME | Cho phép NULL |
| 23 | Ngày tạo | DATETIME | NOT NULL |
| 24 | Ngày cập nhật | DATETIME | NOT NULL |

---

## 5. Bảng `Nước uống & Đồ thuê`
| STT | Thuộc tính | Kiểu dữ liệu | Ràng buộc |
| :---: | :--- | :--- | :--- |
| 1 | Mã mặt hàng | INTEGER | PK, Auto Increment |
| 2 | Tên mặt hàng | VARCHAR(100) | NOT NULL, UNIQUE (VD: `"Nước Revive"`, `"Thuê vợt Pickleball"`) |
| 3 | Nhóm mặt hàng | VARCHAR(20) | NOT NULL, `CHECK IN ('Nước uống', 'Đồ thuê')` |
| 4 | Đơn vị tính | VARCHAR(30) | NOT NULL (VD: `"Chai"`, `"Lon"`, `"Vợt/lượt"`, `"Bóng/lượt"`) |
| 5 | Đơn giá | DECIMAL(12,0) | NOT NULL, `CHECK (Đơn giá > 0)` |
| 6 | Số lượng tồn/khả dụng | INTEGER | NOT NULL, mặc định `0`, `CHECK (Số lượng tồn/khả dụng >= 0)` |
| 7 | Trạng thái kinh doanh | BOOLEAN | NOT NULL, mặc định `True` |
| 8 | Ngày tạo | DATETIME | NOT NULL |
| 9 | Ngày cập nhật | DATETIME | NOT NULL |

---

## 6. Bảng `Đơn dịch vụ`
| STT | Thuộc tính | Kiểu dữ liệu | Ràng buộc |
| :---: | :--- | :--- | :--- |
| 1 | Mã đơn dịch vụ | INTEGER | PK, Auto Increment |
| 2 | Mã hiển thị đơn | VARCHAR(20) | NOT NULL, UNIQUE (VD: `DV20261227-001`) |
| 3 | Mã đơn đặt sân | INTEGER | FK → `Đơn đặt sân`, cho phép NULL (`NULL` nếu bán lẻ tại quầy POS) |
| 4 | Loại đơn | VARCHAR(20) | NOT NULL, `CHECK IN ('Kèm đặt sân', 'Bán lẻ tại quầy')` |
| 5 | Người tạo đơn | INTEGER | FK → `Người dùng`, NOT NULL |
| 6 | Tổng tiền dịch vụ | DECIMAL(12,0) | NOT NULL, mặc định `0`, `CHECK (>= 0)` |
| 7 | Trạng thái | VARCHAR(20) | NOT NULL, `CHECK IN ('Chờ thanh toán', 'Đã thanh toán', 'Đã hủy')` |
| 8 | Đã hoàn kho | BOOLEAN | NOT NULL, mặc định `False` (chống hoàn kho đúp theo `BR-13`) |
| 9 | Ngày tạo | DATETIME | NOT NULL |

---

## 7. Bảng `Chi tiết đơn dịch vụ`
| STT | Thuộc tính | Kiểu dữ liệu | Ràng buộc |
| :---: | :--- | :--- | :--- |
| 1 | Mã chi tiết | INTEGER | PK, Auto Increment |
| 2 | Mã đơn dịch vụ | INTEGER | FK → `Đơn dịch vụ`, NOT NULL (`ON DELETE CASCADE`) |
| 3 | Mã mặt hàng | INTEGER | FK → `Nước uống & Đồ thuê`, NOT NULL (`ON DELETE PROTECT`) |
| 4 | Số lượng | INTEGER | NOT NULL, `CHECK (Số lượng > 0)` |
| 5 | Đơn giá tại thời điểm bán | DECIMAL(12,0) | NOT NULL, `CHECK (> 0)` (chốt giá lúc bán theo `BR-12`) |
| 6 | Thành tiền | DECIMAL(12,0) | NOT NULL, `CHECK (> 0)` (`= Số lượng * Đơn giá tại thời điểm bán`) |

---

## 8. Bảng `Thanh toán`
| STT | Thuộc tính | Kiểu dữ liệu | Ràng buộc |
| :---: | :--- | :--- | :--- |
| 1 | Mã giao dịch | INTEGER | PK, Auto Increment |
| 2 | Mã đơn đặt sân | INTEGER | FK → `Đơn đặt sân`, cho phép NULL |
| 3 | Mã đơn dịch vụ | INTEGER | FK → `Đơn dịch vụ`, cho phép NULL |
| 4 | Loại giao dịch | VARCHAR(25) | NOT NULL, `CHECK IN ('Thu tiền cọc', 'Thanh toán cuối', 'Bán lẻ tại quầy', 'Hoàn tiền cọc')` |
| 5 | Số tiền | DECIMAL(12,0) | NOT NULL, `CHECK (Số tiền > 0)` |
| 6 | Phương thức | VARCHAR(30) | NOT NULL, `CHECK IN ('Tiền mặt', 'Chuyển khoản mô phỏng', 'Ví điện tử mô phỏng')` |
| 7 | Thời điểm giao dịch | DATETIME | NOT NULL |
| 8 | Nhân viên xử lý | INTEGER | FK → `Người dùng`, cho phép NULL (nếu khách tự cọc online) |
| 9 | Ghi chú | VARCHAR(255) | Cho phép NULL |