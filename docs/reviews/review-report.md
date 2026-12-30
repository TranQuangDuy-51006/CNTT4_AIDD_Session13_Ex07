# Biên bản review

Phạm vi review: Bộ lọc trạng thái tại màn `Lịch của tôi`; đối chiếu `docs/change-request.md`, `docs/agent-report.md`, `docs/change.diff`, `AGENTS.md` và checklist.  
Ngày review: 30/12/2026

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | Diff thêm API `DELETE /api/bookings/:id` xóa dòng CSDL và nút `Xóa` trên lịch đã hủy; yêu cầu chỉ lọc trạng thái, quy tắc nghiệp vụ cấm xóa lịch. | High | Đối chiếu `docs/change.diff`, `server/index.js`, `src/MyBookingsView.jsx`; mở web thấy nút `Xóa` cả trước và sau khi tải lại. | đã xác nhận | Gỡ endpoint và nút xóa; chỉ giữ luồng hủy cập nhật trạng thái. |
| 2 | Khi đang lọc `Đã đặt`, hủy lịch xong thẻ cũ vẫn còn hiển thị như đã đặt cho tới khi đổi bộ lọc; `visibleBookings` memo thiếu dependency `bookings`. | Medium | Trên web chọn `Đã đặt`, hủy `Họp nhóm tuần`; ngay sau thao tác thẻ vẫn hiện `Đã đặt`, trong khi `GET /api/bookings?owner=Nam` trả trạng thái `cancelled`. | đã xác nhận | Tính lại danh sách hiển thị từ trạng thái `bookings` mới sau hủy. |
| 3 | Khi có lịch nhưng không có lịch nào khớp bộ lọc, giao diện render lưới thẻ trống mà không báo trạng thái rỗng. | Low | Hủy cả hai lịch thử trong DB tạm, chọn `Đã đặt`; giao diện có 0 thẻ và chỉ còn tiêu đề/bộ lọc. | đã xác nhận | Hiển thị thông báo rỗng khi `visibleBookings` không có phần tử. |

## Đối chiếu báo cáo agent

Báo cáo chỉ nêu đã thêm bộ lọc `Tất cả`, `Đã đặt`, `Đã hủy` và `npm test` thành công. Diff còn thêm endpoint xóa và nút xóa lịch, đồng thời có lỗi cập nhật bộ lọc ngay sau khi hủy; không nội dung nào trong số đó được báo cáo. Không có kiểm thử UI trong `tests`; test API hiện có xác nhận hủy chỉ đổi trạng thái và khung giờ được mở lại để đặt.

## Kết quả thao tác web trước khi sửa

- Ba lựa chọn lọc cho kết quả đúng khi dữ liệu không thay đổi.
- Hủy khi đang lọc `Đã đặt`: thẻ không biến mất ngay dù API đã trả trạng thái `cancelled`.
- Sau khi đổi sang `Đã hủy`, thẻ vẫn còn và hiển thị nút `Xóa`; tải lại trang vẫn còn trạng thái `Đã hủy` nhưng nút xóa cũng còn.
- Khi không có lịch khớp bộ lọc `Đã đặt`, giao diện không có thông báo rỗng.

Các bước và đầu ra quan sát được được lưu ở `evidence/manual-review.txt`.

## Đã sửa và kiểm lại

- Gỡ route `DELETE` và nút `Xóa`; test mới xác nhận yêu cầu DELETE trả 404 và bản ghi vẫn còn.
- Bộ lọc được tính từ dữ liệu hiện tại; khi hủy ở bộ lọc `Đã đặt`, thẻ biến mất ngay sau khi API trả thành công.
- Thêm thông báo khi bộ lọc không có lịch phù hợp.
- Thử hủy lịch quá hạn trả lỗi 409: giao diện báo lỗi và thẻ vẫn `Đã đặt`.
- Sau sửa: `npm test` đạt 28/28, `npm run build` thành công; thao tác web xác nhận trạng thái `Đã hủy` vẫn còn sau reload, không có nút xóa. Bằng chứng trước/sau sửa ở `evidence/manual-review.txt`.
