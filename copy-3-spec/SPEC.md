# Đặc tả tính năng Đặt lại lịch họp (Rebook)

## 1. Bối cảnh & Mục tiêu
Cho phép người dùng (trên màn hình **Lịch của tôi**) đặt lại một cuộc họp đã có sang một ngày mới chỉ với một thao tác nhanh, giữ nguyên toàn bộ thông tin phòng, người đặt, tiêu đề và khung giờ từ lịch gốc.

## 2. Phạm vi & Quy tắc nghiệp vụ
- **Phạm vi hiển thị**: Giữ nguyên phạm vi màn hình **Lịch của tôi** (`owner=Nam`).
- **Lịch nguồn hợp lệ**:
  - Chỉ cho phép đặt lại từ các lịch chưa bị hủy (`cancelled_at IS NULL`).
  - Lịch có ngày trong quá khứ (nhưng chưa hủy) vẫn được phép dùng làm lịch nguồn để đặt lại sang một ngày mới hợp lệ.
  - Lịch gốc được giữ nguyên hoàn toàn (không bị hủy, không bị sửa đổi).
- **Dữ liệu sao chép**:
  - Giữ nguyên `roomId`, `owner`, `title`, `startTime`, `endTime` từ lịch gốc.
  - Chỉ thay đổi `date` sang ngày mới do người dùng chọn.
  - Mỗi lần thao tác chỉ tạo **1** lịch mới cho **1** ngày mới.
- **Quy tắc kiểm tra ngày mới (`date`)**:
  - Không được để trống.
  - Phải đúng định dạng `YYYY-MM-DD` và là ngày tồn tại thực tế trên lịch (ví dụ: từ chối `2026-02-30`, `2026-13-01`).
  - Không được là ngày đã qua (phải `>=` ngày hôm nay theo giờ local `YYYY-MM-DD`).
- **Quy tắc trùng lịch**:
  - Nếu phòng đó đã có lịch chưa hủy khác trùng khung giờ vào ngày mới (`start_time < newEndTime AND end_time > newStartTime`), bao gồm cả trường hợp chọn lại đúng ngày gốc của lịch đang còn hiệu lực: từ chối đặt lại và giữ nguyên form để người dùng chọn ngày khác.
- **Quy ước chung (`AGENTS.md`)**:
  - Giao diện và thông báo lỗi bằng tiếng Việt; tên biến, hàm, file bằng tiếng Anh.
  - Nút chính màu `#b3121b` (`.btn-primary`), bo góc `8px`.
  - Ngày hiển thị dạng `Thứ Hai, 14/12`; dữ liệu API và cơ sở dữ liệu dùng `YYYY-MM-DD`.
  - Danh sách lịch trình bày bằng thẻ.
  - Không thêm cột mới vào bảng `bookings`.

## 3. API Contract

### `POST /api/bookings/:id/rebook`
Tạo một lịch đặt phòng mới dựa trên thông tin của lịch có `id = :id`.

- **Request Body**:
  ```json
  {
    "date": "YYYY-MM-DD"
  }
  ```
- **Kiểm tra & Xử lý phía Server**:
  1. Parse JSON body; nếu body không hợp lệ -> `400` `{ "error": "Thông tin chưa hợp lệ" }`.
  2. Kiểm tra `date`: không rỗng, đúng định dạng `^\d{4}-\d{2}-\d{2}$` và là ngày hợp lệ trên lịch -> nếu sai trả `400` `{ "error": "Thông tin chưa hợp lệ" }`.
  3. Kiểm tra `date` với ngày hôm nay (local `YYYY-MM-DD`): nếu `date < today` -> trả `400` `{ "error": "Không thể đặt lại cho ngày đã qua" }`.
  4. Tìm lịch gốc theo `id` với điều kiện `cancelled_at IS NULL`: nếu không tìm thấy -> trả `404` `{ "error": "Không tìm thấy" }`.
  5. Kiểm tra trùng lịch trên cùng `room_id` và `date` mới với `cancelled_at IS NULL` và `start_time < existing.end_time AND end_time > existing.start_time`: nếu trùng -> trả `409` `{ "error": "Phòng đã có người đặt trong giờ này" }`.
  6. Chèn dòng mới vào `bookings` với `(room_id, owner, title, date, start_time, end_time)` lấy từ lịch gốc và `date` mới.
- **Response Thành công (`201 Created`)**:
  ```json
  {
    "ok": true,
    "booking": {
      "id": 4,
      "roomId": 1,
      "roomName": "Phòng Sen",
      "owner": "Nam",
      "title": "Họp nhóm tuần",
      "date": "2026-12-21",
      "startTime": "09:00",
      "endTime": "10:00"
    }
  }
  ```

## 4. Giao diện & Luồng thao tác (`src/MyBookings.jsx`)
1. Trên mỗi thẻ lịch trong **Lịch của tôi**, hiển thị thêm nút phụ `Đặt lại` (`.btn-secondary`) bên cạnh `Đổi giờ` và `Hủy lịch`.
2. Khi bấm `Đặt lại` trên một thẻ:
   - Đóng bất kỳ trạng thái `Đổi giờ` hoặc xác nhận `Hủy lịch` đang mở trên cùng thẻ hoặc thẻ khác; đóng form `Đặt lại` đang mở trên thẻ khác (nếu có).
   - Mở form inline ngay trong thẻ đó (dùng style `.booking-edit-form`), gồm:
     - Nhãn `Ngày mới` với `<input type="date" min={todayLocal} ... />` (mặc định để trống hoặc ngày hôm nay; nếu để trống sẽ yêu cầu chọn).
     - Nút xác nhận `Xác nhận đặt lại` (`.btn-primary`).
     - Nút `Đóng` (`.btn-secondary`) để hủy thao tác mà không tạo/sửa dữ liệu.
3. Khi bấm `Xác nhận đặt lại`:
   - Kiểm tra phía client: `date` không rỗng, hợp lệ và `>= todayLocal`; nếu sai hiển thị lỗi inline ngay trong form.
   - Gửi `POST /api/bookings/:id/rebook` với `{ date }`.
   - Trong lúc đang gửi, disable các nút trong form đặt lại để tránh bấm trùng.
   - Nếu API trả lỗi (400/404/409): giữ nguyên form và hiển thị thông báo lỗi từ server ngay trong form.
   - Nếu thành công (`201`):
     - Thêm `result.booking` vào danh sách `bookings` và sắp xếp lại theo `date` tăng dần, rồi `startTime` tăng dần.
     - Đóng form đặt lại.
     - Hiển thị thông báo thành công ngắn gọn bằng tiếng Việt (ví dụ: `"Đã đặt lại lịch"`) ở đầu danh sách.

## 5. Các trường hợp biên
- Chọn ngày quá khứ (nhập tay hoặc qua trình duyệt không chặn `min`): bị chặn ở cả client và server (`400`).
- Chọn ngày không hợp lệ (vd `2026-02-30`): bị chặn ở server (`400`).
- Chọn đúng ngày gốc của lịch đang còn hiệu lực: server phát hiện trùng chính lịch gốc -> trả `409` `"Phòng đã có người đặt trong giờ này"`.
- Lịch gốc đã bị hủy trước đó (ở tab/phiên khác): server trả `404` `"Không tìm thấy"`.
- Hai người cùng đặt lại vào một ngày trống cùng lúc: kiểm tra trùng lịch trên server đảm bảo không tạo 2 lịch chồng giờ (hoặc nếu race nhỏ trong SQLite single-process Node, transaction đảm bảo tính nhất quán).
