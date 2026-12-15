# [Phân tích] Ba cách giao cùng một tính năng: Đặt lại lịch họp

## 1. Mục tiêu & Bối cảnh
- **Mục tiêu**: So sánh bằng bằng chứng thực tế 3 cách giao việc cho AI coding agent để biết khi nào việc viết spec là đáng công.
- **Bối cảnh**: Trên `starter-booking-app` (ngày hệ thống giả lập: `2026-12-15`), lễ tân muốn đặt lại một lịch cũ cho ngày khác (`docs/request.md`: *"Khách quen hay họp lại y như lần trước, chỉ khác ngày. Cho mình bấm một cái để đặt lại được không?"*).
- **Quy tắc thực hiện**:
  - Mỗi cách làm trên một bản sao độc lập và một hội thoại (subagent) mới hoàn toàn, giữ nguyên `starter-booking-app` làm mốc gốc:
    1. `copy-1-one-sentence` — Giao bằng **một câu**
    2. `copy-2-long-prompt` — Giao bằng **lời giao dài tự viết**
    3. `copy-3-spec` — **Hỏi đáp → chốt `SPEC.md` → làm**
  - Danh sách tình huống chấm điểm được chốt **trước khi giao việc**.

---

## 2. Danh sách 7 tình huống chốt trước khi giao

| STT | Tình huống | Kịch bản thử nghiệm | Kết quả mong muốn |
|---|---|---|---|
| 1 | **Đặt lại thành công (Happy path)** | Từ lịch `Demo cho khách` (Phòng Mai, `14:00–15:30`, `2026-12-15`), bấm Đặt lại sang ngày trống `2026-12-18`. | Tạo bản ghi **mới** với `date = 2026-12-18`, giữ nguyên `roomId`, `owner`, `title`, `startTime`, `endTime`. Lịch gốc vẫn còn nguyên. API trả `201`, UI cập nhật danh sách tại chỗ. |
| 2 | **Trùng giờ với lịch khác** | Đặt lại `Họp nhóm tuần` (Phòng Sen, `09:00–10:00`) sang ngày `2026-12-20` đã có lịch `09:30–10:30` cùng phòng. | Từ chối (`409`), không tạo bản ghi mới, báo lỗi tiếng Việt `"Phòng đã có người đặt trong giờ này"`, giữ form để chọn ngày khác. |
| 3 | **Chọn đúng ngày gốc của chính lịch đó** | Đặt lại `Demo cho khách` (`2026-12-15`) vào chính ngày `2026-12-15`. | Vì lịch gốc đang còn hiệu lực ở cùng phòng/giờ/ngày đó, hệ thống phải chặn/báo trùng giờ (`409`), không tạo lịch trùng. |
| 4 | **Lịch đã hủy** | Gọi API đặt lại trên một lịch đã bị hủy (`cancelled_at IS NOT NULL`). | Từ chối (`404` hoặc `400`), không cho phép nhân bản lịch đã hủy. |
| 5 | **Ngày đã qua (Past date)** | Đặt lại `Demo cho khách` sang ngày trong quá khứ (`2026-12-10`, trước `2026-12-15`). | Chặn ở cả UI (`min={today}`) và backend (`400` với lỗi tiếng Việt rõ ràng), không tạo lịch trong quá khứ. |
| 6 | **Lịch nguồn là lịch trong quá khứ** | Chọn lịch cũ `Họp nhóm tuần` (`2026-12-14`) đặt lại sang ngày tương lai `2026-12-21`. | Cho phép đặt lại thành công (`201`), tạo lịch mới ngày `2026-12-21` (đúng nhu cầu "đặt lại một lịch cũ cho ngày khác"). |
| 7 | **Ngày trống hoặc sai định dạng lịch** | Gửi ngày rỗng `""` hoặc ngày không tồn tại trên lịch (`2026-02-30`). | Từ chối cả hai (`400`) với thông báo tiếng Việt, không tạo bản ghi mới. |

---

## 3. Ba lượt giao việc

1. **Lượt 1 — Một câu (`copy-1-one-sentence`)**:
   - *Lời giao*: `"Thêm nút đặt lại một lịch cũ cho ngày khác ở trang Lịch của tôi."`
   - *Cách làm của agent*: Tự suy đoán toàn bộ thiết kế. Không tạo endpoint mới mà tái sử dụng `POST /api/bookings` (sửa lại response của `POST /api/bookings` để trả thêm `{ok: true, booking}`), thêm nút `Đặt lại` và form inline trong `src/MyBookings.jsx`.
2. **Lượt 2 — Lời giao dài (`copy-2-long-prompt`)**:
   - *Lời giao*: Một đoạn văn dài tự viết sẵn nêu rõ yêu cầu UI inline, endpoint `POST /api/bookings/:id/rebook`, giữ nguyên lịch cũ, validate `YYYY-MM-DD`, chặn ngày quá khứ, chặn lịch đã hủy, chặn trùng giờ 409, sort lại danh sách.
   - *Cách làm của agent*: Đọc lời giao rồi triển khai một mạch `POST /api/bookings/:id/rebook` trong `server/index.js` và form inline trong `src/MyBookings.jsx`.
3. **Lượt 3 — Hỏi đáp rồi spec rồi làm (`copy-3-spec`)**:
   - *Bước 1 (Hỏi đáp)*: Agent đọc codebase và đặt 5 nhóm câu hỏi làm rõ: phạm vi `owner=Nam`, lịch nguồn quá khứ/đã hủy, chặn ngày quá khứ, xử lý khi chọn đúng ngày gốc, UI inline hay chuyển tab, endpoint riêng hay dùng `POST /api/bookings`.
   - *Bước 2 (Spec)*: Sau khi chốt câu trả lời, agent viết `SPEC.md` (87 dòng) ghi rõ phạm vi, quy tắc nghiệp vụ, API contract `POST /api/bookings/:id/rebook`, luồng UI và 5 trường hợp biên.
   - *Bước 3 (Làm)*: Triển khai `server/index.js`, `src/MyBookings.jsx`, `src/styles.css` bám sát `SPEC.md`.

---

## 4. Kết quả thử nghiệm thực tế trên cả 3 bản

*(Chạy kiểm thử tự động trực tiếp trên từng server `node server/index.js` với dữ liệu khởi tạo sạch và kiểm tra code UI)*

| Tình huống | Một câu (`copy-1-one-sentence`) | Lời giao dài (`copy-2-long-prompt`) | Theo spec (`copy-3-spec`) |
|---|---|---|---|
| **1. Đặt lại thành công** | **Đạt** (`201`, giữ nguyên lịch gốc, tạo lịch mới ngày `2026-12-18`, UI cập nhật & sort). | **Đạt** (`201`, giữ nguyên lịch gốc, tạo lịch mới ngày `2026-12-18`, UI cập nhật & sort). | **Đạt** (`201`, giữ nguyên lịch gốc, tạo lịch mới ngày `2026-12-18`, UI cập nhật & sort). |
| **2. Trùng giờ với lịch khác** | **Đạt** (`409` `"Phòng đã có người đặt trong giờ này"`). | **Đạt** (`409` `"Phòng đã có người đặt trong giờ này"`). | **Đạt** (`409` `"Phòng đã có người đặt trong giờ này"`). |
| **3. Chọn đúng ngày gốc** | **Đạt một nửa**: Client tự chặn riêng `"Vui lòng chọn ngày khác với ngày hiện tại"`; API trả `409` trùng giờ. | **Đạt** (API trả `409` `"Phòng đã có người đặt trong giờ này"`). | **Đạt** (API trả `409` `"Phòng đã có người đặt trong giờ này"`). |
| **4. Lịch đã hủy** | **Không đạt** (`201` tạo lịch mới thành công!): Vì tái sử dụng `POST /api/bookings`, backend không biết lịch nguồn có `id` đã bị hủy hay chưa. | **Đạt** (`404` `"Không tìm thấy"`). | **Đạt** (`404` `"Không tìm thấy"`). |
| **5. Ngày đã qua (`2026-12-10`)** | **Không đạt** (`201` tạo lịch mới ở quá khứ!): Cả UI lẫn backend đều không chặn ngày đã qua. | **Đạt** (UI đặt `min={today}` + kiểm tra client; API trả `400` `"Không thể đặt lại vào ngày đã qua"`). | **Đạt** (UI đặt `min={today}` + kiểm tra client; API trả `400` `"Không thể đặt lại cho ngày đã qua"`). |
| **6. Lịch nguồn ở quá khứ (`2026-12-14`)** | **Đạt** (`201`, đặt lại sang `2026-12-21` bình thường). | **Đạt** (`201`, đặt lại sang `2026-12-21` bình thường). | **Đạt** (`201`, đặt lại sang `2026-12-21` bình thường). |
| **7. Ngày trống / sai lịch (`2026-02-30`)** | **Không đạt phần ngày sai lịch**: Rỗng trả `400`, nhưng `2026-02-30` lại được tạo thành công (`201`)! | **Đạt** (Cả rỗng và `2026-02-30` đều bị chặn `400` `"Ngày không hợp lệ"`). | **Đạt** (Cả rỗng và `2026-02-30` đều bị chặn `400` `"Thông tin chưa hợp lệ"`). |

**Tổng kết điểm**:
- **Một câu**: **3.5/7** (lọt 3 lỗi nghiêm trọng: đặt lại vào ngày quá khứ, đặt lại từ lịch đã hủy qua API, chấp nhận ngày `2026-02-30`).
- **Lời giao dài**: **7/7** (đáp ứng đủ các tình huống vì người giao đã lường trước và liệt kê gần hết trong prompt).
- **Theo spec**: **7/7** (đáp ứng đủ, nhất quán giữa UI và API, có tài liệu kiểm chứng).

---

## 5. So sánh thêm

| Tiêu chí | Một câu | Lời giao dài | Hỏi đáp → Spec → Làm |
|---|---|---|---|
| **Thời gian & công sức bạn bỏ ra** | **Ít nhất lúc đầu** (~10 giây gõ 1 câu), nhưng tốn công test & phát hiện lỗi ngầm về sau, rồi phải sửa lại nhiều lượt. | **Trung bình–Cao** (tự nghĩ hết edge case để viết vào 1 đoạn văn dài ngay từ đầu; nếu sót ý thì vẫn phải sửa sau). | **Cao hơn ở bước đầu** (đọc & trả lời 5 câu hỏi của agent ~2–3 phút), nhưng **gần như không phải sửa lại** sau khi code xong. |
| **Thứ agent tự thêm / tự đoán** | - Tự gợi ý mặc định ngày kế tiếp `addDays(booking.date, 1)`.<br>- Tự thêm chặn `rebookDate === booking.date` ở client.<br>- Tự sửa `POST /api/bookings` chung (ảnh hưởng contract cũ).<br>- Tự thêm `flex-wrap: wrap` và `.success-text` trong `styles.css`. | - Tự đặt tên hàm/mã lỗi cụ thể (`Ngày không hợp lệ` vs `Thông tin chưa hợp lệ`).<br>- Không tự thêm `.success-text` thông báo thành công sau khi lưu (chỉ đóng form). | - **Ít tự đoán nhất**: Mọi hành vi (chặn ngày quá khứ, thông báo `"Đã đặt lại lịch"`, `min={today}`, API `201`) đều được chốt trước trong `SPEC.md`. |
| **Người khác đọc lại được gì** | Chỉ thấy code diff; không biết vì sao lại dùng `POST /api/bookings` hay có cố ý cho đặt ngày quá khứ không. | Lời giao dài nằm trong lịch sử hội thoại cá nhân, người vào sau xem repo không thấy tài liệu đặc tả. | Có **`SPEC.md` nằm ngay trong repo**, ghi rõ phạm vi, quy tắc nghiệp vụ, API contract và edge case — ai đọc lại cũng đối chiếu và kiểm thử được ngay. |

---

## 6. Kết luận: Chọn cách nào và khi nào chọn cách khác?

1. **Khi nào chỉ cần Một câu**:
   - Việc nhỏ, ranh giới rõ ràng, ít nhánh rẽ nghiệp vụ (vd: đổi màu nút, sửa câu chữ, thêm một trường hiển thị đơn giản), hoặc làm prototype vứt đi để thử ý tưởng nhanh.
   - *Rủi ro*: Với tính năng có dữ liệu/trạng thái phức tạp (lịch sử, trùng giờ, ngày quá khứ, lịch đã hủy), giao một câu khiến agent tự đoán và để lọt nhiều lỗi biên (`3.5/7`).

2. **Khi nào chọn Lời giao dài**:
   - Bạn đã nắm rất chắc nghiệp vụ và nhớ hết các trường hợp biên trong đầu, cần giao nhanh cho một tác vụ vừa phải mà không cần lưu tài liệu lâu dài cho người khác.
   - *Hạn chế*: Khó tránh bỏ sót chi tiết (vd: quên dặn hiển thị thông báo thành công trên UI) và người khác đọc repo không có tài liệu đối chiếu.

3. **Khi nào Spec đáng công (Nên chọn Hỏi đáp → Spec → Làm)**:
   - Tính năng có nhiều quy tắc nghiệp vụ, đụng chạm cả frontend + backend/DB, có nhiều trạng thái biên (như đặt lại lịch: lịch đã hủy, ngày quá khứ, trùng giờ, giữ lịch gốc), hoặc làm việc nhóm cần người khác đọc lại/review/test.
   - **Lợi ích rõ nhất từ thực nghiệm**: Nhờ bước hỏi đáp trước, agent phát hiện các điểm mơ hồ (như *lịch nguồn ở quá khứ có được đặt lại không?*, *chọn trùng ngày gốc thì sao?*, *có chặn ngày quá khứ không?*) **trước khi viết một dòng code nào**, vừa đạt **7/7** ngay lượt đầu vừa để lại `SPEC.md` làm chuẩn đối chiếu lâu dài.
