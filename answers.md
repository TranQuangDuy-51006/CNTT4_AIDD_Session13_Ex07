# answers

## Đối chiếu báo cáo agent với thay đổi thật

| Báo cáo agent | Bằng chứng trong diff/mã | Kết quả review |
|---|---|---|
| “Đã thêm bộ lọc trạng thái ở màn Lịch của tôi (Tất cả, Đã đặt, Đã hủy).” | Bộ lọc có trong `src/MyBookingsView.jsx`; ngoài ra diff thêm `DELETE /api/bookings/:id`, `handleDelete` và nút `Xóa` cho lịch hủy. | Báo cáo bỏ sót thay đổi ngoài yêu cầu và trái quy tắc không xóa dòng lịch. |
| “`npm test` qua toàn bộ.” | Trước khi sửa, `npm test` pass 27 test API/ngày; không có test UI cho bộ lọc. | Kết quả test đúng với các test hiện có nhưng không phát hiện lỗi memo cập nhật sau hủy, trạng thái rỗng, hay chức năng xóa ngoài phạm vi. |

Sau sửa, `npm test` pass 28/28 (có test DELETE trả 404 và record vẫn còn), `npm run build` thành công. Trên web, hủy khi lọc `Đã đặt` loại thẻ ngay; `Đã hủy` hiển thị bền sau reload và không có nút xóa; bộ lọc không khớp báo trạng thái rỗng.

## Kết quả tự kiểm tra trên web

Chạy ứng dụng với DB tạm, mở `Lịch của tôi`, thử lọc theo trạng thái và hủy các lịch seed. Khi đang chọn `Đã đặt`, thẻ đã hủy vẫn hiện ngay sau thao tác, trong khi API trả `status: "cancelled"`. Chuyển sang `Đã hủy` thì thẻ vẫn có nút `Xóa`; tải lại trang trạng thái đã hủy vẫn còn. Sau khi hủy cả hai lịch, chọn `Đã đặt` cho 0 thẻ nhưng không có thông báo rỗng.

Biên bản chi tiết: `docs/reviews/review-report.md`; checklist: `docs/reviews/review-checklist.md`; bằng chứng trước/sau sửa: `evidence/manual-review.txt`.

## Hướng xử lý

Đã gỡ endpoint/nút xóa; danh sách lọc phản ánh ngay trạng thái mới sau hủy; có thông báo khi không có lịch phù hợp; test và thao tác web sau sửa đều đạt.
