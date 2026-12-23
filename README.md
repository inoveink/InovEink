# InovEink 1.5.36

Firmware đọc sách viết mới cho **Metalio E-Ink 4 Plus** (ESP32-S31, màn e-ink 4.7" 684×1216), giao diện tiếng Việt.

## Tính năng
- **Đọc sách:** EPUB và TXT, có mục lục. Chỉnh kiểu chữ, cỡ chữ, giãn dòng, lề, căn đều, độ đậm, tương phản, "tô đậm đầu từ" và 7 kiểu khung sách hoa văn bao quanh màn hình. Tự nhớ trang đang đọc. Cầm ngang máy thì trang sách tự xoay theo; tắt nút "Tự xoay" trong bảng nhanh (vuốt từ mép trên xuống) để khóa hướng đang đọc.
- **Giao diện:** 6 theme chọn trong Cài đặt → Giao diện: Style, Âm nhạc (máy nghe nhạc riêng), Cổ điển, Dashboard (tiện ích bật/tắt riêng từng cái), Truyện tranh, Thư phòng (sách đóng chỉ, giá sách).
- **Thư viện:** kệ sách có ảnh bìa và % đã đọc, sách mở gần nhất lên đầu, tìm theo tên sách và tác giả.
- **Nghe nhạc:** MP3, FLAC, WAV từ thẻ nhớ, theo bài hát, album và yêu thích. Phát qua loa, tai nghe Bluetooth hoặc DAC USB-C. DAC USB Audio 2.0 phát đúng tần số gốc đến 192 kHz/24-bit, tệp 32-bit đến 96 kHz. Chuyển bài nhỏ dần rồi lớn dần, không tạp âm.
- **Nghe sách:** đọc to bằng giọng tiếng Việt, nghe qua loa hoặc tai nghe Bluetooth. Có hai giọng riêng Quỳnh Anh (nữ), Thiện Minh (nam trầm, kể chuyện) và các giọng vtts, tải ngay trên máy: Cài đặt → Âm thanh → Nghe sách → Tải giọng đọc.
- **Đèn nền:** đèn trắng/ấm chỉnh theo cảm nhận của mắt, đèn ban đêm theo giờ, tự tắt khi không dùng.
- **Cập nhật ngay trên máy:** Cài đặt → Cập nhật phần mềm. Tải bản mới qua Wi-Fi, hoặc chép `parts/InovEink.bin` vào thư mục gốc của thẻ nhớ. Bản mới lỗi thì máy tự quay về bản cũ.
- **Tiện ích:** thống kê thời gian đọc và mục tiêu mỗi ngày, lịch âm, màn hình khóa có mã PIN, nút lật trang Bluetooth, chép sách qua USB hoặc qua Wi-Fi (Cài đặt → Kết nối → Chuyển sách qua Wi-Fi: mở địa chỉ hoặc quét mã QR trên máy, kéo thả sách vào trang web, xóa sách ngay trên trang). Giữ lâu bìa sách trong Thư viện để xóa sách.

## Cài đặt
1. Mở **https://inoveink.github.io/InovEink/** bằng Chrome hoặc Edge trên máy tính.
2. Cắm máy bằng cáp USB-C có truyền dữ liệu.
3. **Chọn tệp lưu**, rồi **Kết nối và sao lưu**: trang đọc toàn bộ bộ nhớ máy (firmware cũ, dữ liệu của hãng) ra một tệp trên máy tính. Nút nạp chỉ mở sau khi sao lưu xong. Nếu đã có bản sao lưu của máy từ trước, tick **Tôi đã có bản sao lưu** để bỏ qua bước này.
4. Bấm **Nạp InovEink**, chờ xong thì máy tự khởi động lại.

Sách `.epub` và `.txt` chép vào thẻ microSD, để ở thư mục nào cũng được.

Trang cài đặt chỉ ghi bootloader, bảng phân vùng, vùng chọn khe khởi động (otadata, ghi trống) và ứng dụng. Vùng dữ liệu của hãng ở 0x9000 được giữ nguyên. **Không** dùng `erase-flash` và không ghi ảnh gộp từ địa chỉ 0x0. Tệp rời để tự nạp bằng esptool nằm trong `parts/`:

```
python -m esptool --chip esp32s31 -p COM5 -b 460800 write-flash --flash-mode keep --flash-freq keep --flash-size keep 0x2000 parts/bootloader.bin 0x8000 parts/partition-table.bin 0xd000 parts/ota_data_initial.bin 0x10000 parts/InovEink.bin
```

## Giấy phép
- Driver phần cứng lấy từ CloudZao/Metalio-E-INK4-Plus (MIT), xem `LICENSE.CloudZao`.
- Bộ đọc giọng vtts theo Apache-2.0, xem `LICENSE.vtts` và `NOTICE.vtts`.
- Giọng Quỳnh Anh và Thiện Minh do InovEink tự huấn luyện từ âm thanh tạo bằng [VieNeu-TTS v3 Turbo](https://huggingface.co/pnnbao-ump/VieNeu-TTS-v3-Turbo) (Apache-2.0).
- Font: xem `LICENSE.fonts.txt`.
