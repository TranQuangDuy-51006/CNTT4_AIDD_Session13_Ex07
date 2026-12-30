# Checklist review: lọc trạng thái Lịch của tôi

## Đúng yêu cầu
- [ ] Mở `Lịch của tôi`, lần lượt chọn `Tất cả`, `Đã đặt` và `Đã hủy`; kiểm tra mỗi lựa chọn chỉ hiện các thẻ đúng trạng thái và `Tất cả` hiện đủ lịch.
- [ ] Chọn `Đã đặt`, hủy một lịch và quan sát ngay không tải lại trang; kiểm tra thẻ biến mất khỏi bộ lọc `Đã đặt`, xuất hiện ở `Đã hủy`, và sau khi tải lại vẫn còn ở trạng thái `Đã hủy`.

## Đường sai
- [ ] Chọn bộ lọc không có lịch phù hợp; kiểm tra giao diện hiển thị trạng thái rỗng rõ ràng thay vì một danh sách trống không giải thích.
- [ ] Đang lọc `Đã đặt`, hủy lịch rồi kiểm tra ngay dữ liệu hiển thị được tính lại từ danh sách mới; kiểm tra cả trường hợp thao tác hủy thất bại để lịch không bị biến mất hoặc đổi trạng thái giả.

## Quyền và bảo mật
- [ ] Gửi yêu cầu `DELETE /api/bookings/:id` cho một lịch đã đặt và kiểm tra diff không tạo API xóa hoặc khả năng xóa lịch; việc hủy phải chỉ đổi trạng thái qua thao tác hủy hiện có.
- [ ] Với lịch đã hủy, kiểm tra thẻ vẫn còn sau khi tải lại và không xuất hiện nút `Xóa`; xác nhận người dùng chỉ có thể xem lịch đã hủy, không xóa dòng dữ liệu.

## Test
- [ ] Chạy test API hiện có cho hủy lịch; xác nhận kiểm tra được dòng lịch còn trong CSDL với trạng thái `cancelled` và khung giờ được mở lại để đặt.
- [ ] Chạy kiểm thử UI hoặc kiểm tra thủ công ba trạng thái lọc, đặc biệt hủy lịch ngay khi đang lọc `Đã đặt`; xác nhận kết quả cập nhật tức thời và vẫn đúng sau khi tải lại.

## Làm thừa
- [ ] Đọc `docs/change.diff` và xác nhận thay đổi chỉ thêm bộ lọc trạng thái trong `Lịch của tôi`, không thêm xóa lịch, đổi API hủy, hoặc sửa các màn hình khác.
- [ ] Kiểm tra giao diện trước và sau thay đổi ở các nội dung ngoài bộ lọc (thẻ lịch, nút hủy, thông báo và điều hướng); xác nhận chúng không đổi.
