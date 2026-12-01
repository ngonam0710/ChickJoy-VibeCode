# ChickJoy Việt Nam — Fast Food Ordering Web App

Trang web đặt món trực tuyến lấy cảm hứng từ phong cách chuỗi cửa hàng thức ăn nhanh hiện đại, được xây dựng hoàn toàn bằng HTML5, CSS3 và Vanilla JavaScript (không cần cài đặt framework hay build tools).

## Tính năng nổi bật

- **Giao diện thương hiệu ChickJoy**: Bảng màu đỏ-vàng-kem nổi bật, linh vật chú gà con, mega-menu danh mục món ăn và responsive trên cả desktop lẫn mobile.
- **Carousel khuyến mãi & Chế độ đặt món**: Chuyển đổi giữa **Giao hàng tận nơi** và **Đặt đến lấy**.
- **Thực đơn tương tác & Giỏ hàng**: Lọc theo 8 danh mục món ăn, thêm/bớt số lượng trong ngăn kéo giỏ hàng.
- **Đăng ký & Đăng nhập (`localStorage`)**: Hỗ trợ tạo tài khoản mới, kiểm tra hợp lệ, lưu phiên đăng nhập và tài khoản trải nghiệm nhanh (`0901234567` / `123456`).
- **Bắt buộc đăng nhập khi đặt hàng**: Chặn thanh toán nếu chưa đăng nhập và tự động chuyển tiếp sau khi đăng nhập thành công.
- **Thanh toán sáng tạo & Theo dõi đơn hàng**: Áp dụng mã giảm giá (`CHICKJOY20`, `FREESHIP`, `GIONRUM15`), chọn phương thức thanh toán, theo dõi tiến trình giao hàng 4 bước và xem lại lịch sử đơn hàng.
- **Tìm cửa hàng & Đa ngôn ngữ**: Lọc cửa hàng theo Tỉnh/Thành phố & Quận/Huyện, chuyển đổi ngôn ngữ `VN | EN`.

## Chạy thử trên máy cá nhân

```bash
python3 -m http.server 8787
```

Sau đó mở trình duyệt tại `http://localhost:8787/`.
