# Bài 08 — Gỡ lỗi dữ liệu: Hai nhóm cùng đến một phòng (`ex08/app`)

## 1. Tái hiện lỗi và thu hẹp nguyên nhân

| Kịch bản thử | Thao tác thực hiện | Kết quả trên web / API | Kết quả `node scripts/find-overlaps.js` | Kết luận thu hẹp |
|---|---|---|---|---|
| **Kịch bản 1 (Đúng 2 bước trong `docs/incident.md`)** | 1. Anh Minh đặt lịch lẻ Phòng Sen (`roomId = 1`), ngày `29/03/2027` (`2027-03-29`), `09:00–10:00`.<br>2. Chị Hà đặt lịch lặp 3 tuần Phòng Sen từ `22/03/2027` (`2027-03-22`), `09:00–10:00`. | Bước 1: `201 OK`.<br>Bước 2: `201 OK`, web **không hề hỏi** và đặt luôn cả 3 ngày `2027-03-22`, `2027-03-29`, `2027-04-05`. | Phát hiện **1 cặp trùng**: `firstId = 4`, `secondId = 6`, `roomId = 1`, `date = 2027-03-29`, `09:00-10:00`. | Lỗi tái hiện 100% đúng lời kể. |
| **Kịch bản 2 (Đổi thứ tự: đặt lịch lặp trước, lịch lẻ sau)** | 1. Đặt lịch lặp 3 tuần Phòng Sen từ `12/04/2027` (`2027-04-12`, `19/04`, `26/04`), `09:00–10:00`.<br>2. Đặt lịch lẻ Phòng Sen ngày `19/04/2027` (`2027-04-19`), `09:00–10:00`. | Bước 1: `201 OK`.<br>Bước 2: **Bị chặn đúng với mã `409`** (`Phòng đã có người đặt trong giờ này`). | Không phát sinh cặp trùng mới ở ngày `2027-04-19`. | Nhánh đặt lịch lẻ kiểm tra trùng **đúng**. Lỗi chỉ nằm ở nhánh đặt lịch lặp (`repeatWeekly: true`) khi kiểm tra xung đột cho các tuần sau tuần đầu tiên. |

## 2. Nguyên nhân gốc rễ và hai commit sửa lỗi

- **Nguyên nhân:** Tại `server/index.js` dòng 159 trong vòng lặp `for (const candidateDate of candidateDates)`:
  ```js
  if (clashStmt.get(roomId, date, endTime, startTime)) {
  ```
  Mã nguồn đã truyền nhầm biến `date` (ngày của tuần đầu tiên, ví dụ `2027-03-22`) thay vì `candidateDate` (từng ngày trong chuỗi lặp). Vì tuần đầu tiên `2027-03-22` còn trống nên mọi tuần sau (`2027-03-29`, `2027-04-05`) đều bị coi là không trùng, bỏ qua bước trả `409 partialConflict` để hỏi người dùng và ghi đè lịch chồng giờ vào CSDL.
- **Lý do `npm test` ban đầu vẫn xanh:** Bài test cũ `handles weekly recurring bookings and validation` chỉ đặt lịch lặp vào 3 tuần hoàn toàn trống, chưa có test case kiểm tra trùng lịch ở tuần thứ 2 trở đi.
- **Hai commit đã thực hiện:**
  1. **Commit 1 (`test: add failing test for recurring booking conflict on later weeks`):** Thêm test tái hiện đúng lỗi trong `tests/booking.api.test.js`. Chạy `npm test` trượt đúng như kỳ vọng (`201 !== 409`, lưu tại `evidence/commit1-failing-test.txt`).
  2. **Commit 2 (`fix: check conflict against candidateDate for each recurring week`):** Sửa `date` thành `candidateDate` tại `server/index.js` dòng 159. Chạy `npm test` xanh toàn bộ 28/28 test (`evidence/commit2-passing-test.txt`).

## 3. Kiểm tra lại dữ liệu bị ảnh hưởng & Gửi lễ tân

Sau khi sửa mã nguồn, chạy lại `node scripts/find-overlaps.js` trên CSDL hiện có vẫn trả về:
- `1 overlapping pair(s)` — `firstId = 4`, `secondId = 6`, Phòng Sen (`roomId = 1`), ngày `2027-03-29`, khung giờ `09:00-10:00` (lưu tại `evidence/find-overlaps-after-fix.txt`).

### Thông báo gửi bộ phận Lễ tân

> Chào anh/chị Lễ tân,
>
> Hệ thống đặt phòng vừa được cập nhật bản sửa lỗi để từ nay các lịch lặp sẽ kiểm tra trùng giờ ở **tất cả các tuần** và hỏi người dùng trước khi đặt các tuần còn lại, nên sự cố trùng phòng tương tự sẽ không phát sinh thêm.
>
> **Lưu ý về dữ liệu đã có:** Bản sửa **không làm mất và không tự động xóa** cặp lịch trùng đã được đặt trước đó vào thứ Hai ngày **29/03/2027 lúc 09:00–10:00 tại Phòng Sen** (gồm lịch lẻ của anh Minh — mã `#4` và lịch lặp của chị Hà — mã `#6`). Hệ thống tuân thủ nguyên tắc không tự ý xóa lịch của người dùng.
>
> **Đề xuất hướng xử lý:** Nhờ lễ tân liên hệ trực tiếp anh Minh và chị Hà để thống nhất chuyển một trong hai nhóm sang phòng còn trống cùng khung giờ (Phòng Trúc hoặc Phòng Mai) hoặc đổi sang khung giờ khác. Sau khi hai bên đồng ý, người đặt lịch (hoặc lễ tân hỗ trợ trên web) sẽ thực hiện **Hủy lịch** (đổi trạng thái sang `Đã hủy` đối với riêng buổi 29/03 nếu là chuỗi lặp của chị Hà) hoặc **Đổi giờ** rồi đặt lại phòng mới, sau đó chạy lại `node scripts/find-overlaps.js` để xác nhận còn `0 overlapping pair(s)`.

## 4. Bằng chứng kèm theo

- `evidence/reproduce-scenarios.txt`: Kết quả tái hiện kịch bản 1 (lời kể) và kịch bản 2 (đổi thứ tự).
- `evidence/find-overlaps-before-fix.txt`: Kết quả `node scripts/find-overlaps.js` trước khi sửa.
- `evidence/commit1-failing-test.txt`: Kết quả `npm test` trượt ở Commit 1.
- `evidence/commit2-passing-test.txt`: Kết quả `npm test` xanh (28/28) ở Commit 2.
- `evidence/find-overlaps-after-fix.txt`: Kết quả `node scripts/find-overlaps.js` sau khi sửa (chứng minh cặp trùng cũ không bị mất).
- `evidence/build-check.txt`: Kết quả `npm run build`.
