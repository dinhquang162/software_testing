# ĐẶC TẢ NGHIỆP VỤ GỐC – HỆ THỐNG QUẢN LÝ ĐẶT SÂN PICKLEBALL

- **Tên dự án:** Hệ thống Quản lý Đặt sân Pickleball (PickleBook)
- **Nhóm / Lớp:** [Điền Tên nhóm – Lớp]
- **Công nghệ:** Python, Django, SQLite3, HTML/Bootstrap 5, Pytest-Django, Playwright
- **Phiên bản:** v1.0 (Chốt Bước 1)

---

## 1. Vai trò & Phân quyền (RBAC)
1. **Customer (Khách hàng):**
   - Đăng ký, đăng nhập, đăng xuất, cập nhật thông tin cá nhân, xem hạng thành viên (`Khách thường` / `Khách cố định`).
   - Xem danh sách sân, xem lịch trống theo ngày/khung giờ.
   - Đặt sân (kèm chọn nước uống & đồ thuê Pickleball), áp mã giảm giá, xác nhận thanh toán cọc mô phỏng.
   - Xem lịch sử đặt sân, hủy lịch theo chính sách.
2. **Staff (Nhân viên sân):**
   - Xem toàn bộ lịch đặt sân theo ngày.
   - Xác nhận đơn đặt, Check-in khách nhận sân, thêm nước/đồ thuê phát sinh khi khách đang chơi, Checkout thanh toán phần còn lại & xác nhận trả đồ thuê.
   - Đặt sân hộ khách tại quầy.
   - Bán nước lẻ tại quầy cho khách vãng lai (POS – không gắn đơn đặt sân).
   - Chuyển trạng thái sân (`ACTIVE` / `MAINTENANCE`).
3. **Admin (Quản trị viên):**
   - Toàn quyền của Staff.
   - CRUD Sân Pickleball & Bảng giá (giờ thường, giờ vàng, phụ thu cuối tuần).
   - CRUD Danh mục Nước uống & Đồ thuê, nhập thêm tồn kho.
   - CRUD Mã giảm giá (Voucher).
   - Quản lý tài khoản, phân quyền Staff/Customer, bật/tắt nhãn `Khách cố định` thủ công.
   - Xem báo cáo thống kê doanh thu (tách riêng: Tiền sân / Tiền nước / Đồ thuê).

---

## 2. Luật Sân Pickleball, Khung giờ & Tính tiền sân
- **Loại sân:** Sân Pickleball trong nhà (không phân loại sân); mỗi sân có trạng thái `ACTIVE` (Hoạt động) hoặc `MAINTENANCE` (Bảo trì).
- **Giờ mở cửa:** `05:00 – 23:00` hàng ngày.
- **Khung giờ tính giá:**
  - **Giờ vàng (Peak):** `16:00 – 21:00`.
  - **Giờ thường (Off-peak):** `05:00 – 16:00` và `21:00 – 23:00`.
  - **Phụ thu cuối tuần (Thứ 7 & Chủ nhật):** Cộng thêm mức phụ thu/giờ cấu hình trên từng sân.
- **Quy tắc thời lượng & thời điểm đặt:**
  - Bước nhảy khung giờ: **30 phút** (VD: `15:30 – 17:00` = `1.5h`, hệ thống tự tách `0.5h` giờ thường + `1.0h` giờ vàng).
  - Thời lượng tối thiểu: **`1.0 giờ`** (chặn `< 1.0 giờ`).
  - Thời lượng tối đa: **Không giới hạn** (miễn nằm trong khung `05:00 – 23:00` trong ngày và không trùng lịch).
  - Thời điểm đặt: Không cho đặt trong quá khứ; cho phép đặt trước **tối đa 14 ngày**.
- **Luật chống trùng lịch (Overlap Rule):**
  - Với cùng 1 sân, chặn đặt nếu tồn tại đơn đang hiệu lực (`Pending`, `Confirmed`, `Checked-in`) thỏa: `start_new < end_old AND end_new > start_old`.
  - Đặt sát giờ (VD: `16:00–17:00` và `17:00–18:00`) là **hợp lệ**.
  - Sân đang `MAINTENANCE` không cho đặt mới.

---

## 3. Luật Khách cố định & Mã giảm giá (Hướng 3)
- **Khách cố định (`is_regular`):**
  - Tự động nâng hạng thành `Khách cố định` khi khách có **`>= 5` đơn đặt sân ở trạng thái `Completed`** (hoặc được Admin kích hoạt thủ công).
  - Giữ trường mở rộng (`recurring_group_id`) trong bảng đơn đặt để hỗ trợ đặt lịch lặp nhiều tuần ở Sprint 2.
- **Mã giảm giá (`Voucher`):**
  - **Phạm vi giảm:** Chỉ giảm trên **Tiền sân** (`field_amount`), KHÔNG giảm tiền nước & đồ thuê. Tiền sân sau giảm tối thiểu là `0đ`.
  - **Loại giảm:**
    - Theo phần trăm (`PERCENT`): có trần giảm tối đa (`max_discount`).
    - Theo số tiền cố định (`FIXED`): trừ thẳng vào tiền sân.
  - **5 điều kiện bắt buộc khi áp mã:**
    1. Mã tồn tại và đang bật (`is_active = True`).
    2. Trong thời hạn hiệu lực: `valid_from <= hiện tại <= valid_to`.
    3. Tiền sân đạt mức tối thiểu: `field_amount >= min_field_amount`.
    4. Còn lượt dùng tổng (`used_count < usage_limit`) và chưa vượt giới hạn/khách (`user_used < max_uses_per_user`).
    5. Đúng đối tượng áp dụng: `ALL` (mọi khách) hoặc `REGULAR_ONLY` (chỉ Khách cố định).
  - Mỗi đơn chỉ áp dụng tối đa **1 mã giảm giá** (không cộng dồn).

---

## 4. Luật Bán nước & Đồ thuê Pickleball (2 kênh)
- **Kênh bán:**
  1. **Gắn vào đơn đặt sân (`Booking`):** Khách chọn khi đặt sân hoặc Staff thêm phát sinh khi khách đang `Checked-in`, gộp vào hóa đơn thanh toán cuối buổi.
  2. **Bán lẻ tại quầy (`POS`):** Staff/Admin tạo đơn bán lẻ cho khách vãng lai (`booking = NULL`).
- **Phân loại & Quản lý tồn kho (`ServiceItem`):**
  - **`DRINK` (Nước uống – tiêu hao):** Có `stock_quantity`. Trừ kho khi đặt/bán; **tự động hoàn kho** nếu đơn đặt sân bị hủy trước khi `Checked-in`.
  - **`RENTAL` (Đồ thuê – vợt, bóng Pickleball):** Tính phí theo lượt, có `stock_quantity` (số lượng khả dụng). Trừ số lượng khả dụng khi đặt/nhận; **tự động hoàn lại số lượng khả dụng** khi đơn chuyển `Completed` (trả đồ) hoặc `Cancelled`.
- **Validation số lượng:** Chặn nếu `quantity <= 0` hoặc `quantity > stock_quantity`.

---

## 5. Luật Tiền cọc, Vòng đời đơn & Chính sách Hủy lịch
- **Vòng đời trạng thái đơn đặt sân:**
  `Pending` (Chờ xác nhận) → `Confirmed` (Đã xác nhận/Đã cọc) → `Checked-in` (Đang chơi) → `Completed` (Hoàn thành & Thanh toán đủ) | `Cancelled` (Đã hủy) | `No-show` (Không đến).
- **Tiền cọc theo thời lượng (Phương án 1 – chỉ tính trên Tiền sân sau giảm giá):**
  - Thời lượng `1.0h – 3.0h`: cọc **`30%`** tiền sân sau giảm giá.
  - Thời lượng `> 3.0h` (từ `3.5h` trở lên): cọc **`50%`** tiền sân sau giảm giá.
  - Phần còn lại (`tiền sân còn lại + 100% tiền nước + 100% tiền đồ thuê`) thanh toán lúc Checkout tại quầy.
- **Chính sách Hủy đơn (áp dụng trên tiền cọc sân):**
  - Hủy trước giờ chơi **`>= 24 giờ`**: hoàn **100%** tiền cọc + hoàn kho nước/đồ thuê + hoàn lượt dùng mã giảm giá.
  - Hủy trước **`6 giờ` đến `< 24 giờ`**: hoàn **50%** tiền cọc + hoàn kho nước/đồ thuê + hoàn lượt dùng mã giảm giá.
  - Hủy trước **`< 6 giờ`**: mất **100%** tiền cọc (hoàn `0đ`) + hoàn kho nước/đồ thuê (nếu chưa sử dụng).
  - Không cho phép hủy đơn ở trạng thái `Checked-in`, `Completed`, `Cancelled` hoặc đã quá giờ bắt đầu.
