# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc `docs/incident.md` và mã nguồn `ex08/app`. Trước khi sửa bất kỳ dòng code nào, hãy giúp tôi tái hiện đúng 2 bước trong lời kể (lịch lẻ ngày 29/03/2027 trước, lịch lặp từ 22/03/2027 sau), chạy `node scripts/find-overlaps.js`, rồi thử đổi thứ tự (lịch lặp trước, lịch lẻ sau) để thu hẹp chỗ nghi. | Tái hiện thành công: kịch bản 1 tạo ra 1 cặp trùng (`firstId=4, secondId=6` ngày `2027-03-29` `09:00-10:00` ở Phòng Sen) vì API trả `201` mà không hỏi; kịch bản 2 (đổi thứ tự) bị chặn đúng với `409`. Xác định lỗi nằm ở nhánh đặt lịch lặp. | Kiểm tra trực tiếp đầu ra trong `evidence/reproduce-scenarios.txt` và `evidence/find-overlaps-before-fix.txt`. |
| 2 | Hãy tìm nguyên nhân gốc rễ, viết một test tái hiện lỗi trong `tests/booking.api.test.js`, chạy `npm test` để xác nhận test trượt và tạo Commit 1 (chưa sửa code ứng dụng). | Chỉ ra nguyên nhân tại `server/index.js` dòng 159 truyền nhầm `date` thay vì `candidateDate` vào `clashStmt.get(...)`. Thêm test case kiểm tra xung đột ở tuần thứ 2 và bước `skipConflicts`, chạy `npm test` trượt đúng (`Expected 409, got 201`) và commit Commit 1 (`test: add failing test for recurring booking conflict on later weeks`). | Xem `git show HEAD`, kiểm tra log `evidence/commit1-failing-test.txt` xác nhận đúng 1 test mới trượt và 27 test cũ vẫn xanh. |
| 3 | Bây giờ hãy sửa đúng nguyên nhân ở `server/index.js`, chạy `npm test` xác nhận xanh toàn bộ và tạo Commit 2. Sau đó chạy lại `node scripts/find-overlaps.js` để kiểm tra dữ liệu cũ và soạn thông báo ngắn cho lễ tân. | Sửa `date` thành `candidateDate` ở `server/index.js` dòng 159, `npm test` đạt 28/28 pass, tạo Commit 2 (`fix: check conflict against candidateDate for each recurring week`). Chạy lại `find-overlaps.js` vẫn thấy 1 cặp trùng cũ (không bị xóa) và viết hướng dẫn cho lễ tân trong `answers.md`. | Kiểm tra `git log --oneline` đủ 2 commit tách biệt, kiểm tra `evidence/commit2-passing-test.txt` và `evidence/find-overlaps-after-fix.txt`, chạy `npm run build` thành công. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Không phát hiện lỗi lệch ở bản sửa cuối cùng; tuy nhiên ở lần chạy thử kịch bản 2 ban đầu (thử đổi thứ tự ngay trên cùng CSDL với kịch bản 1), ngày bắt đầu `2027-04-05` bị đụng với tuần thứ 3 của lịch lặp ở kịch bản 1 nên chưa tách biệt hoàn toàn hai kịch bản.
- **Phát hiện bằng cách nào:** Đọc trực tiếp kết quả JSON trả về của kịch bản 2 bước 1 thấy mã `409` (`Tất cả các tuần được chọn đều đã có lịch đặt`) thay vì `201`.
- **Đã xử lý và kiểm lại ra sao:** Chọn khung ngày tách biệt (`2027-04-12`, 3 tuần; lịch lẻ ngày `2027-04-19`) để kịch bản 2 bước 1 tạo lịch lặp thành công (`201`) và bước 2 đặt lịch lẻ bị chặn đúng (`409`). Đã kiểm lại `git diff`, `npm test` (28/28 pass), `npm run build` và `node scripts/find-overlaps.js`.
