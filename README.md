# Đi Đây — MVP nền tảng đặt tour

Prototype web responsive theo phạm vi Foundation/MVP trong BRD/SRS: storefront tour, tìm kiếm/lọc, chi tiết tour, yêu cầu đặt chỗ, chuyến đi của khách và danh sách booking back-office.

## Chạy

Mở `index.html` trực tiếp trong trình duyệt. Không cần cài package hay chạy server.

## Luồng demo

1. Tìm điểm đến hoặc lọc theo Biển đảo, Núi rừng, Văn hóa.
2. Mở một tour, chọn chuyến đi và gửi thông tin khách/ngày đi/số lượng.
3. Yêu cầu được lưu trong `localStorage` của trình duyệt và hiện trong “Chuyến đi của tôi”.
4. Chọn “Quản trị” ở chân trang để xem hàng đợi booking.

## Giới hạn của prototype

- Booking, tour yêu thích được lưu cục bộ trên trình duyệt; chưa có backend, đăng nhập, phân quyền hay đồng bộ giữa người dùng.
- Thanh toán và xác nhận nhà cung cấp chưa kết nối. Biểu mẫu hiện chỉ ghi nhận yêu cầu đặt chỗ, không thu tiền.
- Ảnh minh họa dùng URL ảnh từ Unsplash; cần thay bằng media đã được cấp quyền trước khi phát hành thương mại.
- Dữ liệu tour hiện là dữ liệu mẫu; chưa triển khai tồn chỗ thực, chính sách hủy/hoàn, thuế/phí hoặc snapshot giá.
