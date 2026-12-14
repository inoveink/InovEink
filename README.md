# InovEink 0.2.60

Firmware đọc sách viết mới cho **Metalio E-Ink 4 Plus** (ESP32-S31, màn 4.7" 684×1216).
Driver màn hình EPDiy, TPS65185, TCA9555 và sơ đồ chân lấy nguyên từ CloudZao/Metalio-E-INK4-Plus
(giấy phép MIT, xem LICENSE.CloudZao). Phần còn lại là mã mới, build bằng ESP-IDF 6.1.0 đúng như nhà sản xuất yêu cầu.


## Cài đặt nhanh
1. Mở trang cài đặt bằng **Chrome hoặc Edge trên máy tính** (Web Serial không chạy trên điện thoại, Firefox hay Safari): trang `index.html` của repo này trên GitHub Pages.
2. Cắm máy Metalio E-Ink 4 Plus vào máy tính bằng cáp USB, bấm nút cài trên trang và chọn cổng của máy.
3. Chờ cài xong, máy tự khởi động lại. Sách trên thẻ nhớ không bị ảnh hưởng.

Các tệp rời trong `parts/` dành cho ai muốn tự nạp bằng esptool; `SHA256SUMS` để kiểm tra tệp.

## Mới trong 0.2.60
- Trở lại giao diện như bản 0.2.58 (bỏ giao diện thử nghiệm của 0.2.59). Chức năng giữ nguyên.

## Mới trong 0.2.58
- **Đèn ban đêm** (Cài đặt → Màn hình → Đèn ban đêm):
  - Trong khung giờ đặt sẵn (mặc định 21:00 – 6:00), đèn tự tối bớt và ngả vàng.
  - Chuyển dần trong 20 phút lúc bắt đầu và lúc kết thúc.
  - Chỉnh được mức giảm sáng (Ít, Vừa, Nhiều, Rất nhiều) và độ ấm ban đêm.
  - Ban đêm vẫn chỉnh độ sáng bằng + và − như thường; dòng Độ sáng hiện độ sáng thực tế đang dùng.
  - Cần đặt ngày giờ cho máy.

## Mới trong 0.2.57
- Đèn nền dịu hơn, điều chỉnh mượt hơn:
  - Độ sáng theo cảm nhận của mắt: mỗi bước tăng giảm cùng một tỉ lệ, nửa dưới thanh trượt dành cho mức tối để đọc đêm. Mức thấp nhất tối bằng nửa mức thấp nhất cũ.
  - Điều khiển đèn mịn hơn: dùng độ phân giải PWM cao nhất mà xung nhịp cho phép, vẫn ở 20 kHz như cũ.
  - Đèn ấm và đèn trắng chia nhau độ sáng: chỉnh độ ấm không làm đèn sáng thêm nữa.
  - Bật, tắt và đổi độ sáng chuyển dần trong khoảng 0,3 giây thay vì nhảy đột ngột.
  - Lần đầu lên bản này, độ sáng đang dùng được quy đổi sang thang mới để giữ nguyên lượng ánh sáng (con số % sẽ khác, ví dụ 13% cũ thành khoảng 67%).

## Mới trong 0.2.56
- **Tô đậm đầu từ** (kiểu "bionic reading"): in đậm phần đầu mỗi từ để mắt bám chữ dễ hơn. Bật ở Cài đặt → Đọc sách → Tương phản chữ, có 3 mức Ít, Vừa, Nhiều. Mặc định tắt; không đổi cách ngắt trang.
- Tên chương ở đầu trang giờ in đậm, không chỉ to hơn.

## Mới trong 0.2.55
- Cài đặt gọn lại còn 5 nhóm, mỗi nhóm một dòng kèm giá trị chính:
  - **Màn hình**: đèn, độ ấm, tự tắt đèn, nền tối, làm mới, chống bóng mờ, chữ giao diện.
  - **Đọc sách**: kiểu chữ, cỡ chữ, tương phản, giãn dòng, lề, căn đều, mục tiêu; vào thêm Vùng lật trang (có Khóa cảm ứng) và Nghe sách (giọng, tốc độ).
  - **Kết nối**: Wi-Fi, Bluetooth, tai nghe, âm lượng, phát thử.
  - **Nguồn và khóa**: tự tắt máy, màn hình khóa, mã PIN, tắt máy.
  - **Máy**: ngày giờ, rung, kiểm tra phím, thẻ nhớ, pin, phiên bản, USB.
- Các dòng trong trang cài đặt thấp hơn, đủ chỗ cho 10 dòng không phải cuộn.

## Mới trong 0.2.54
- Thư viện gọn lại thành một kệ sách:
  - Chỉ còn ô tìm sách và bìa sách, 3 cột × 2 hàng mỗi trang.
  - Dưới mỗi bìa là thanh tiến độ và phần trăm đã đọc ("Chưa đọc" nếu chưa mở).
  - Sách mở gần nhất luôn đứng đầu, sách chưa mở xếp theo ngày thêm mới nhất.
  - Vuốt ngang hoặc bấm ‹ › để sang trang kệ.

## Mới trong 0.2.53
- Chân trang khi đọc giờ chỉ còn: phần trăm đã đọc của cả cuốn (ví dụ 12,4%), tên chương, giờ và pin. Bỏ "Chương n/N" và số trang trong chương để tên chương hiện được dài hơn.

## Mới trong 0.2.52
- Màn hình và đèn:
  - Thêm "Tự tắt đèn sau": 30 giây, 1, 2, 3 (mặc định), 5, 10, 15, 30 phút hoặc Không. Đèn tắt khi không chạm và không bấm phím, chạm lại là sáng.
  - Thêm "Tự tắt máy sau", cùng cài đặt với trang Ngủ, nguồn và khóa.
- Cỡ chữ sách lớn nhất giờ là 48. Cỡ 50 và 54 đã bỏ, máy đang để 50 sẽ tự chuyển về 48.
- Firmware nhỏ đi khoảng 1,2 MB: bỏ một font giao diện không dùng, thu gọn font tiêu đề lớn và bỏ hai cỡ chữ sách.

## Mới trong 0.2.51
- Menu, bảng vuốt và menu trình đọc quay lại dùng bảng làm mới 48 bước như khi lật trang. Bảng 30 bước của bản 0.2.50 gây in ảnh nặng khi chuyển trang.
- Vẫn giữ: chạm nhanh liên tiếp vào thanh tab không bị bỏ qua.

## Mới trong 0.2.50
- Đổi menu nhanh hơn: menu, bảng vuốt và menu trình đọc dùng bảng làm mới 30 bước thay cho 48 bước, nhanh hơn khoảng 40%. Lật trang vẫn dùng bảng đầy đủ để chữ đẹp nhất. Bóng mờ nhẹ được làm sạch sau mỗi vài lần đổi menu và khi đóng bảng.
- Chạm nhanh liên tiếp vào thanh tab dưới cùng không còn bị bỏ qua. Máy đi thẳng tới tab chạm cuối cùng.

## Mới trong 0.2.49
- Sửa nguyên nhân in ảnh (burn-in): khi lật trang hay vẽ lại menu, máy không còn kích đen thêm những điểm vốn đã đen và đứng yên (chân trang, thanh trạng thái, nút loa, khung menu).
- Khi đang đọc, việc mở bảng vuốt, menu trình đọc hay thẻ nghe sách chỉ vẽ lại phần thay đổi: nhanh hơn và không đụng tới chữ của trang. Lật trang vẫn dùng chế độ chữ như cũ, đóng các bảng vẫn làm sạch một lần.

## Mới trong 0.2.48
- Trang Lịch: dấu chấm báo ngày lễ giờ nằm bên phải số âm lịch, không còn đè lên số ở những tháng có 6 hàng.

## Mới trong 0.2.47
- Đèn nền tự tắt sau 30 giây không chạm hay bấm phím, để đỡ tốn pin. Chạm màn hình hoặc bấm phím bất kỳ thì đèn bật lại đúng mức cũ. Cài đặt độ sáng không bị đổi.
- Lịch âm thu gọn còn 5 năm, từ 2026 đến 2030. Muốn có lịch các năm sau thì cài bản mới.

## Mới trong 0.2.46
- Tai nghe và loa Bluetooth được quản lý ở Cài đặt → Kết nối → Thiết bị Bluetooth, mục "Tai nghe, loa". Mục này dùng được cả khi Bluetooth (nút lật trang) đang tắt.
- Cài đặt → Âm thanh chỉ còn âm lượng, phát thử, giọng đọc, tốc độ đọc và máy tạo giọng.

## Mới trong 0.2.45
- Trong lúc Nghe sách, hai phím cứng bên hông (Vol+/Vol−) chỉnh âm lượng, mỗi lần bấm 5%.
  - Mức âm lượng hiện ở chân trang khoảng 2,5 giây rồi tự ẩn.
  - Khi không nghe sách, hai phím vẫn lật trang như cũ.
  - Phím ảo trên viền màn hình vẫn luôn lật trang.

## Mới trong 0.2.44
- Cài đặt → Âm thanh: tên giọng đọc dài không còn đè lên nút −. Tên dài hiện chữ nhỏ hơn và được rút gọn bằng "…". Dấu "_" trong tên tệp hiện thành dấu cách.

## Mới trong 0.2.43
- Tạo giọng nhanh hơn khoảng 4–5 lần. Trước đây bộ nhớ chứa giọng đọc không căn đúng 16 byte, nên phần tăng tốc của chip bị bỏ qua và máy phải tính từng byte. Vì thế máy chỉ đạt khoảng 1x và thỉnh thoảng bị hụt tiếng.

## Mới trong 0.2.42
- Sửa tiếng rè lạo xạo và đứt quãng khi Nghe sách:
  - Nguyên nhân: khi máy tạo giọng chỉ vừa kịp, âm thanh được phát ngay từng mẩu rất nhỏ, xen giữa là khoảng lặng do bộ phát tự chèn. Tai nghe thành tiếng rè.
  - Giờ máy gom đủ 0,8 giây rồi mới phát, và luôn phát theo khối trọn vẹn.
  - Nếu máy tạo giọng không theo kịp, tiếng dừng gọn và chờ đủ 1,6 giây rồi phát tiếp, không còn rè.
- Cài đặt → Âm thanh có thêm dòng "Máy tạo giọng": tốc độ tạo giọng so với thời gian thực (cần trên 1x) và số lần bị hụt âm.

## Mới trong 0.2.41
- Bỏ gạch chân dòng đang đọc khi Nghe sách. Màn hình chỉ thay đổi khi giọng đọc sang trang mới, không còn vẽ lại vài giây một lần.

## Mới trong 0.2.40
- Sửa lỗi màn hình bị in ảnh, lưu bóng nhanh khi đang Nghe sách:
  - Nguyên nhân: mỗi lần làm mới, trình đọc đẩy thêm xung đen vào mọi điểm chữ và xung trắng vào mọi điểm nền, kể cả điểm không đổi. Việc này chống bóng mờ khi lật trang, nhưng gạch chân dòng đang đọc làm mới khoảng 1,5 giây một lần, nên chữ đứng yên bị đẩy liên tục và lưu ảnh.
  - Gạch chân và việc mở thẻ Nghe sách giờ chỉ vẽ lại đúng các điểm thay đổi.
  - Đóng thẻ Nghe sách hoặc bảng vuốt xuống khi đang ở trang sách thì làm sạch trang một lần (GC16), không để lại bóng.
- Bóng đã in từ trước: bấm vuốt lên → ⋮ → Làm tươi màn hình vài lần, hoặc để máy tắt hẳn một lúc.

## Mới trong 0.2.39
- Nút Nghe sách ở chân trang chỉ còn nét đen trên nền trắng (loa khi đang đọc, hai vạch khi tạm dừng), không còn hình tròn đen đặc. Mảng đen đứng yên lâu trên màn e-ink dễ để lại bóng mờ. Nút Tạm dừng trong thẻ Nghe sách cũng thành nút viền.

## Mới trong 0.2.38
- Tab Thống kê đổi thành **Lịch âm Việt Nam** (2000-2100, giờ GMT+7):
  - lịch tháng, mỗi ngày kèm ngày âm;
  - chạm một ngày để xem âm lịch, can chi ngày/tháng/năm, tiết khí, ngày lễ và giờ hoàng đạo;
  - vuốt ngang hoặc bấm mũi tên để đổi tháng.
- Màn hình khóa: kiểu Kệ sách được thay bằng kiểu **Lịch** (tờ lịch của hôm nay: ngày dương cỡ lớn, bên dưới căn giữa là ngày âm, can chi, tiết khí và giờ hoàng đạo). Đang khóa mà qua ngày mới thì tờ lịch tự đổi.
- Thiết kế lại điều khiển trình đọc:
  - **Vuốt xuống:** thanh Độ sáng, Độ ấm và **Âm lượng** mới, mẫu đèn nhanh, các nút bật tắt.
  - **Vuốt lên:** đầu trang hiện tên sách, chương và nút lưu sách. Thanh dưới có Quay lại, Mục lục, Tiến độ, Kiểu chữ và Thêm:
    - Mục lục: danh sách chương có lật trang.
    - Tiến độ: phần trăm cả sách, thanh tiến độ chạm để nhảy tới, Chương trước/sau, Đầu chương, Vị trí trước.
    - Kiểu chữ: cỡ chữ, giãn dòng, lề, tương phản, độ đậm, căn đều, thụt đầu dòng.
    - Thêm: Nghe sách, làm tươi màn hình, cài đặt trình đọc, trang chủ.
- Firmware dịch với tối ưu tốc độ (-O2) thay cho tối ưu kích thước.

## Mới trong 0.2.37
- Màn hình đọc gọn lại, không đọc gì từ thẻ nhớ khi đang đọc:
  - Bảng vuốt từ dưới lên chỉ còn: Nghe sách, cỡ chữ, tương phản, độ đậm (mới), giãn dòng, lề, căn đều, thụt đầu dòng.
  - Kiểu chữ chỉ còn chọn trong Cài đặt → Trình đọc.
  - Giọng đọc chỉ còn chọn trong Cài đặt → Âm thanh. Nút nổi Nghe sách còn tạm dừng, dừng, tốc độ, âm lượng.
- Cỡ chữ chỉnh từng bước 2 px, từ 24 đến 50 px (trước đây nhảy 26/30/34/38/44/50). Cỡ đang dùng được giữ nguyên.

## Mới trong 0.2.36
- Sửa máy giật, chậm khi đang Nghe sách. Phần tổng hợp giọng trước đây chạy chung nhân CPU với giao diện và được ưu tiên cao hơn giao diện, nên chiếm gần hết CPU. Thay đổi:
  - Giao diện luôn được ưu tiên trước. Phần tổng hợp giọng chạy chủ yếu ở nhân còn lại và chỉ dùng phần CPU giao diện để trống.
  - Bộ đệm âm thanh tăng từ 1 lên 3 giây, nên tiếng không bị ngắt khi màn hình đang làm mới.
  - Gạch chân không chuyển dòng trong 2 giây sau mỗi lần chạm hay bấm phím, và chuyển tối đa 1,5 giây một lần, để không chiếm màn hình lúc bạn đang thao tác.
  - Danh sách giọng đọc không còn được đọc lại từ thẻ nhớ mỗi lần vẽ màn hình.

## Mới trong 0.2.35
- Tai nghe Bluetooth đã chạy trên máy thật: tiếng ra tai nghe ngay khi tai nghe nối xong. Đã bỏ phần chẩn đoán của 0.2.34 (nút lệnh phát, tín hiệu I2S, nhật ký chip); trang tai nghe giữ lại nút **Phát thử**. Máy không còn gửi lệnh AT+PP=1 nữa.

## Mới trong 0.2.34
- Tai nghe Bluetooth: sau khi nối, máy không còn tự gửi AT+PP=1. Firmware hãng cũng không gửi lệnh này lúc nối; nó chỉ gửi khi người dùng bấm nút "Music". Nếu đây là lệnh phát/tạm dừng thì việc tự gửi ở 0.2.33 có thể đã làm tai nghe im tiếng.
- Trang Tai nghe Bluetooth có thêm phần chẩn đoán khi đã nối:
  - Nút **Phát thử** và nút **Lệnh phát AT+PP=1** để gửi lệnh này bằng tay.
  - **Tín hiệu I2S**: cho biết chip âm thanh có nhận dữ liệu tiếng hay không.
  - **Chip trả lời**: các dòng mới nhất máy gửi tới chip (→) và chip trả về.

## Mới trong 0.2.33
- Tai nghe và loa Bluetooth: vào Cài đặt → Âm thanh → **Tai nghe Bluetooth**.
  - Bật chế độ ghép đôi trên tai nghe, bấm **Tìm**, rồi chạm vào tai nghe để kết nối.
  - Khi đã nối, Nghe sách và chuông thử phát qua tai nghe, loa trong máy im.
  - Máy nhớ tai nghe đã chọn; bật lại máy thì tự nối lại ở lần phát đầu tiên. Nghe sách đợi tai nghe nối xong (tối đa 15 giây) rồi mới đọc.
  - Có nút **Dùng loa trong** và **Quên tai nghe này**. Bấm Tìm rồi thoát ra mà không chọn tai nghe nào thì máy tự quay về loa trong.
  - Cách làm giống firmware hãng: chip âm thanh của máy chuyển sang chế độ "Bluetooth transmit". Máy chỉ gửi các lệnh hãng dùng cho chế độ này: AT+TX=1, AT+MODE=2, AT+INQUIRING, AT+CONNECT (từ 0.2.35 không còn AT+PP=1). Không gửi lệnh đổi tên chip hay lệnh hiệu chỉnh nào, nên không đụng tới số VCOM màn hình lưu trong chip.
- Trang Âm thanh: tên giọng đọc gọn lại, không còn đè lên nút; ghi chú ngắn hơn.

## Mới trong 0.2.32
- Gạch chân dòng đang đọc đổi sang nét đứt dài.
- Thẻ **Nghe sách** nằm trên cùng của bảng vuốt từ dưới lên, trên phần Kiểu chữ.
- Bảng điều khiển nghe (nút tròn ở chân trang) có thêm hàng **Giọng đọc**: mỗi giọng trong thư mục voices là một thẻ, giọng tiếng Việt đứng trước. Chọn thẻ nào thì máy đọc tiếp bằng giọng đó từ câu đang nghe.

## Mới trong 0.2.31
- Nghe sách: máy gạch chân dòng đang đọc, và vạch gạch chân đi theo lời đọc. Vị trí được tính theo âm thanh đã phát ra loa, nên khớp với lời đang nghe, không chạy trước.
- Khi đang nghe, chân trang có một nút tròn. Bấm vào để mở bảng điều khiển nhanh:
  - Tạm dừng / Tiếp tục: khi tiếp tục, máy đọc lại từ đầu câu đang đọc dở.
  - Tốc độ đọc −/+ (50–200%): đổi tốc độ thì máy đọc tiếp ngay từ câu đang nghe.
  - Âm lượng −/+.
  - Dừng nghe.
  - Chạm ra ngoài bảng để đóng.
- Bảng vuốt từ dưới lên (chỉnh chữ) giờ có thẻ **Nghe sách / Dừng nghe**. Bảng vuốt từ trên xuống bỏ nút "Kiểu chữ" (kiểu chữ chỉnh ở bảng dưới) và bỏ thẻ Nghe sách.

## Mới trong 0.2.30
- Sửa: cắm cáp USB khi pin đã đầy không hiện bảng hỏi "Đã cắm cáp USB". Trước đây máy chỉ nhận ra cáp khi có dòng sạc, mà pin đầy thì không còn dòng sạc. Giờ máy đọc thêm trạng thái nguồn vào (VBUS) từ chip sạc, nên pin đầy cũng nhận ra cáp. Máy chỉ đọc chip sạc, không ghi gì vào đó.
- Rút cáp được nhận ra sau khoảng 3 giây (trước là 20 giây), nên cắm lại là hỏi lại ngay.
- Vẫn có thể vào ổ USB bằng tay: Cài đặt → Kết nối máy tính (USB).

## Mới trong 0.2.29
- Nghe sách (đọc thành tiếng tiếng Việt, hoàn toàn offline, không cần mạng):
  - Trong lúc đọc, vuốt từ dưới lên và chọn **Nghe sách** (0.2.29 đặt ở bảng vuốt xuống). Máy đọc từ đầu trang đang mở, tự lật trang theo câu đang đọc và tự sang chương sau. Chọn lại thẻ đó (lúc này là **Dừng nghe**) để dừng.
  - Lật trang bằng tay trong lúc nghe thì máy đọc tiếp từ trang mới. Khóa màn hình vẫn nghe tiếp; máy không tự tắt khi đang đọc.
  - Cài đặt → Âm thanh: chọn **Giọng đọc** và **Tốc độ đọc** (50–200%).
  - Giọng đọc là tệp `.vtts` của dự án vtts (giấy phép Apache-2.0, xem LICENSE.vtts và NOTICE.vtts). Chép thư mục `voices` chứa các tệp `.vtts` (và `lex_en.bin` để đọc được từ tiếng Anh) vào gốc thẻ nhớ, để thẻ có `/voices/<tên tệp>.vtts`. Thư mục voices dùng cho các ROM Metalio khác dùng vtts cũng chép sang dùng được.
  - Bộ đọc vtts chạy ngay trên máy, dùng lệnh SIMD của chip và cả hai nhân.

## Mới trong 0.2.28
- Loa trong máy (bước 1 của đọc sách thành tiếng): Cài đặt → Âm thanh có âm lượng, nút "Phát thử" (ba nốt chuông) và trạng thái loa.
  - Chip âm thanh chỉ được bật khi bạn phát thử lần đầu; ampli chỉ mở trong lúc đang phát rồi tự tắt sau 1,5 giây im lặng.
  - Máy chỉ gửi cho chip âm thanh đúng các lệnh mà firmware hãng vẫn gửi mỗi lần khởi động (AT+RX=2, AT+MODE=1) và lệnh đọc phiên bản (AT+GVER=1). Không đổi tên chip, không đụng tới số hiệu chỉnh VCOM màn hình lưu trong chip.

## Mới trong 0.2.27
- Hàng chờ cảm ứng tự xóa khi chuyển chức năng: bấm phím, vuốt, hoặc chạm mở màn hình khác (menu, trang chủ, bàn phím, mã PIN, USB…) sẽ bỏ các lần chạm còn đang chờ. Các lần chạm trong lúc màn hình mới đang hiện ra cũng bị bỏ, nên không lẫn vào màn hình mới. Ví dụ: đang lật trang nhanh mà bấm Home thì máy về Trang chủ và dừng ở đó.
- Bấm nhanh liên tục trên cùng một màn hình (lật trang, cuộn danh sách) vẫn được giữ đủ như 0.2.26.

## Mới trong 0.2.26
- Cảm ứng nhạy hơn khi bấm nhanh liên tục: cảm ứng và phím được đọc riêng mỗi 10 ms và xếp hàng, nên các lần chạm trong lúc màn hình đang làm mới không còn bị mất mà được xử lý ngay sau đó.

## Mới trong 0.2.25
- Thanh trạng thái hiện biểu tượng Wi-Fi và Bluetooth khi bật: xám là đang bật nhưng chưa kết nối, đen là đã kết nối. Tắt thì biểu tượng ẩn đi.

## Mới trong 0.2.24
- Wi-Fi và Bluetooth (Cài đặt → Kết nối), mặc định tắt:
  - Wi-Fi: quét mạng, nhập mật khẩu bằng bàn phím đầy đủ (chữ hoa, số, ký hiệu, nút Hiện/Ẩn), lưu tối đa 6 mạng, tự nối lại mạng đã lưu, "Quên mạng này". Có mạng thì đồng hồ tự chỉnh theo giờ Internet (GMT+7).
  - Bluetooth LE: tìm thiết bị, kết nối và ghép đôi, nhớ thiết bị để tự nối lại, "Quên thiết bị này". Chuẩn bị cho các tính năng sau (ví dụ nút lật trang Bluetooth).
  - Không ghi gì vào vùng NVS của hãng: mạng và thiết bị lưu trong phân vùng riêng của InovEink. Ghép đôi Bluetooth giữ trong bộ nhớ, bật lại máy thì thiết bị tự ghép lại.
- Sửa: từ các trang con của Cài đặt (Vùng lật trang, Màn hình khóa, Tương phản chữ) bấm quay lại một lần là về trang trước.

## Mới trong 0.2.23
- Thêm Cài đặt → Màn hình và đèn → Chống bóng mờ: Tắt / Nhẹ (1 nhịp, như bảng gốc) / Vừa (3 nhịp, như 0.2.22) / Mạnh (6 nhịp, mặc định) / Tối đa (10 nhịp). Số nhịp đẩy trắng nền mỗi lần lật trang; không nháy, không chậm hơn.

## Mới trong 0.2.22
- Giảm bóng mờ khi lật trang (học theo Tenor): mỗi lần lật, các điểm nền trắng giữ trắng được đẩy trắng thêm 3 nhịp ngắn, xóa dần vệt mờ của trang trước. Không nháy, không chậm hơn.

## Mới trong 0.2.21
- Sửa lỗi bảng hỏi "Đã cắm cáp USB" hiện lại sau khi đã chọn "Chỉ sạc": giờ mỗi lần cắm cáp chỉ hỏi một lần, rút hẳn cáp (khoảng 20 giây) rồi cắm lại mới hỏi tiếp.

## Mới trong 0.2.20
- Bỏ tùy chọn tốc độ lật trang của 0.2.19; lật trang trở lại như 0.2.18 (GL16 đầy đủ 48 nhịp).

## Mới trong 0.2.18
- Tương phản chữ kiểu Tenor (Cài đặt → Trình đọc → Tương phản chữ), có mẫu chữ xem trước:
  - Tương phản 0–10 (5 là chuẩn; thấp làm chữ nhạt, cao làm nét mờ ở viền chữ đậm lên).
  - Độ đậm nét (Tắt/Nhẹ/Vừa/Đậm): nét chữ dày hơn.
  - Độ sắc nét (Tắt → Tối đa): viền chữ gọn, bớt nhòe.
  - Chữ giao diện: tương phản riêng cho chữ ở menu.
- Bảng chỉnh chữ (vuốt lên / chạm chân trang) có nút Tương phản 0–10. Mức "Độ đậm chữ" cũ được chuyển sang tự động.

## Mới trong 0.2.17
- Màn khóa "Kệ sách": các bìa nghiêng 35 độ và nhạt đi 20% để hai nhãn nổi rõ hơn.

## Mới trong 0.2.16
- Kiểu màn khóa mới "Kệ sách": bìa các sách trong thẻ xếp thành cột so le tràn màn, nhãn "Kệ sách"
  góc trên và số cuốn góc dưới. Lần đầu dùng có thể chậm vài giây khi máy dựng ảnh bìa.

## Mới trong 0.2.15
- Tùy chỉnh màn hình khóa (Cài đặt → Ngủ, nguồn và khóa → Màn hình khóa):
  - Chạm để chọn kiểu: Tràn bìa, Có khung, Đồng hồ, Tối giản, Kệ sách (có hình xem trước).
  - Bật/tắt thanh thông tin (giờ khóa, pin, tiến độ đọc).
  - Mở khóa thì vào: Chỗ cũ, Sách đọc, hoặc Trang chủ (cả khi bật máy).
  - Mã PIN 4 số: hỏi khi mở khóa và khi bật máy; sai 5 lần phải chờ 30 giây.
    Quên mã: chép file xoa-pin.txt vào thư mục gốc thẻ nhớ rồi bật lại máy.

## Mới trong 0.2.14
- Tùy biến vùng lật trang (Cài đặt → Chạm, nút và rung → Vùng lật trang), có hình xem trước:
  - Kiểu chạm: Theo vùng, hoặc Cả màn (chạm đâu cũng sang trang).
  - Bố cục: Mặc định (trái lùi, giữa mở bảng nhanh), Trái/phải, Trên/dưới, Dưới/trên.
  - Cỡ vùng lùi trang 20–50%, và Đảo chiều.
- Chạm chân trang khi đọc mở bảng chỉnh chữ (như vuốt từ đáy lên); chạm dải trên cùng mở bảng nhanh.

## Mới trong 0.2.13
- Lật nhanh: chỉ tự làm sạch màn sau khi lật liên tục từ 10 trang trở lên (trước là 3).

## Mới trong 0.2.12
- Lật trang dùng bảng sóng GL16 đầy đủ 48 nhịp của màn E0470 (như Tenor) thay cho bảng 8 mức xám rút gọn:
  chữ trang cũ được xóa sạch hơn, ít bóng mờ; mỗi lần lật chậm hơn một chút.

## Mới trong 0.2.11
- Lật trang nhanh không còn đọng bóng mờ: lật liên tục nhiều trang (mỗi lần cách nhau dưới 1,5 giây)
  rồi dừng tay thì máy tự làm sạch trang đang đọc bằng một lần nháy. Tắt cùng với "làm tươi định kỳ" (đặt 0).

## Mới trong 0.2.10
- Sửa: "Đẩy ra" / "Safely Remove" trên máy tính giờ thật sự làm máy tự thoát chế độ ổ USB
  (bản 0.2.9 bỏ sót lệnh đẩy ra của máy tính).

## Mới trong 0.2.9
- Ổ USB: bấm "Đẩy ra" (Eject / Safely Remove) trên máy tính thì máy tự ngắt kết nối, không cần bấm lại trên máy.

## Mới trong 0.2.8
- Bớt nháy: vào/ra sách, quay lại trang đọc và làm tươi định kỳ ở menu giờ chỉ nháy một lần
  (một lượt GC16) thay vì xóa đen/trắng rồi vẽ lại. Xóa sâu chỉ còn lúc khởi động, đổi chế độ tối
  và khi bấm "Làm tươi" bằng tay.

## Mới trong 0.2.7
- Cắm cáp sạc: máy hỏi "Kết nối máy tính" (thẻ nhớ hiện như ổ USB để chép sách, font) hoặc "Chỉ sạc".
  Không trả lời trong 30 giây thì chỉ sạc. Ngắt bằng nút "Ngắt kết nối", bấm phím bất kỳ, hoặc rút cáp;
  máy tự quét lại sách và font. Cũng mở được ở Cài đặt → Bộ nhớ và máy → Kết nối máy tính (USB).
  Trong lúc kết nối, cổng nạp firmware (flash.html) tạm không dùng được.
- Chữ xám (dòng phụ, gợi ý) đậm hơn: 80% mực.
- Rung nhẹ hơn một nửa ở mọi mức (18 / 25 / 35 ms).
- Độ sáng 100% bằng một nửa mức tối đa trước đây; từ 20% trở xuống mỗi lần bấm −/+ đổi 1%.

## Mới trong 0.2.6
- Lật trang ít nháy hơn: dùng bảng làm mới 8 mức xám dành cho chữ của hãng (không chớp trắng).
  Lần làm sạch định kỳ chỉ chớp một lần (GC16) thay vì xoá đen–trắng, mặc định mỗi 20 trang;
  có thể chọn 10/20/30/50 trang hoặc "Không" trong Cài đặt → Màn hình và đèn → Làm mới toàn màn.
- Bảng chỉnh chữ (vuốt từ dưới lên) chỉ còn một hàng 5 font, font dùng gần nhất đứng đầu.
  Mọi font khác vẫn chọn được ở Thêm cài đặt trình đọc → Kiểu chữ.
- Thêm "Độ đậm chữ": Rất nhạt, Nhạt, Chuẩn, Đậm, Rất đậm (trong bảng chỉnh chữ và cài đặt trình đọc).
- Rung hoạt động: xung 35/50/70 ms theo thông số của hãng (Nhẹ/Vừa/Mạnh), rung khi chạm và khi lật trang;
  chỉnh ở Cài đặt → Chạm, nút và rung, hoặc bật/tắt nhanh trong bảng nhanh.

## Mới trong 0.2.5
- Font đọc sách lấy từ thẻ nhớ: chép file `.ttf` / `.otf` vào thư mục `fonts` ở gốc thẻ (được để trong thư mục con,
  ví dụ `fonts/Bookerly/`). Máy tự nhận theo tên họ font, tự dùng bản Bold (nếu có) cho tiêu đề và bỏ qua bản nghiêng.
- Lần đầu chọn một font hoặc một cỡ chữ mới, máy dựng chữ mất vài giây (hiện "Đang chuẩn bị phông chữ");
  kết quả được lưu vào `.inoveink` trên thẻ nên các lần sau mở ngay.
- ROM chỉ còn Google Sans (giao diện và font đọc mặc định); bỏ Epunda Slab, Merriweather, Noticia Text, Droid Serif.
  Firmware nhẹ còn khoảng 2,9 MB.

## Mới trong 0.2.4
- Khi đang đọc, vuốt từ đáy màn hình lên để mở bảng chỉnh chữ (vuốt xuống hoặc chạm phía trên để đóng):
  kiểu chữ, cỡ chữ, giãn dòng, lề, căn đều, thụt đầu dòng. Nút "Kiểu chữ" trong bảng nhanh cũng mở bảng này.
- Thêm 4 kiểu chữ cho trình đọc (bỏ ở 0.2.5, thay bằng font từ thẻ nhớ).

## Mới trong 0.2.3
- Thẻ giữa (quyển sách) ở thanh dưới mở thẳng trang sách đang đọc.
- Gán lại phím: phím ảo Home về Trang chủ; phím ảo trước/sau và Vol−/Vol+ lật trang;
  nút nguồn bấm nhanh để khóa màn hình (bấm lần nữa để mở), giữ 3 giây để tắt máy; BOOT bật/tắt đèn nền.
- Cài đặt → Chạm, nút và rung có dòng "Phím vừa bấm" để kiểm tra từng phím.

## Mới trong 0.2.2
- Sửa lỗi cảm ứng không nhận trên máy thật: bật chế độ INT giữ mức thấp của FT6336U như driver gốc, đổi tọa độ đúng như bản gốc.

## Mới trong 0.2.1
- Toàn bộ giao diện hệ thống dùng một font Google Sans (tiêu đề, số lớn, chữ nghiêng); chữ trong sách vẫn là Epunda Slab.

## Mới trong 0.2.0: giao diện kiểu tạp chí
- Thanh trạng thái: thứ ngày, giờ lớn ở giữa, đèn và pin. Thanh 5 thẻ ở đáy: Trang chủ, Thư viện, Đang đọc, Thống kê, Cài đặt.
- Trang chủ: bìa sách đang đọc, phần trăm cỡ lớn, "còn … phút trong chương", biểu đồ 7 ngày, sách mới nhất.
- Thư viện: tìm sách không dấu (bàn phím ảo), Tất cả sách, Bộ sưu tập, Thư mục, Gần đây, sách mới thêm.
- Thống kê: giờ đọc trong năm, chuỗi ngày đọc, lịch đọc 26 tuần, 7 ngày qua, mục tiêu mỗi ngày, thời gian từng cuốn.
- Cài đặt dạng thẻ: Màn hình và đèn, Kết nối, Chạm/nút/rung, Ngủ và nguồn, Ngày giờ, Bộ nhớ, Trình đọc.
- Bảng nhanh (kéo từ mép trên xuống, hoặc chạm giữa trang khi đọc): độ sáng, độ ấm, mẫu Ngày/Chiều/Tối,
  bật tắt đèn, nền tối, rung, cảm ứng, làm tươi màn hình.
- Màn tắt máy hiện bìa sách tràn màn hình kèm giờ tắt, pin và tiến độ.
- Ảnh bìa EPUB được giải mã một lần rồi lưu ở thư mục `.inoveink` trên thẻ nhớ cho lần sau mở nhanh.

## Tính năng đọc
- Đọc EPUB (2 và 3, có mục lục NCX/nav) và TXT (UTF-8, UTF-16, tự chia đoạn cho file lớn).
- Font có dấu tiếng Việt đầy đủ: Google Sans (SIL OFL) cho giao diện và đọc sách; thêm font đọc bất kỳ qua thư mục `fonts` trên thẻ.
- Căn đều hai bên, thụt đầu dòng, 4 mức giãn dòng, 3 mức lề, 6 cỡ chữ.
- Lưu vị trí đọc cho từng cuốn; bật máy là mở lại đúng trang đang đọc.
- Đèn nền 2 màu (trắng/ấm), giới hạn 10% công suất theo config.h của nhà sản xuất.
- Tự tắt máy sau 5–60 phút, làm mới toàn trang sau 5–20 trang, đặt ngày giờ (RTC PCF8563).
- Đã bỏ: trợ lý AI giọng nói, gọi điện 4G, App Store/WorkBuddy, cloud/thời tiết.

## Điều khiển
| Phím / thao tác | Tác dụng |
|---|---|
| Phím ảo tròn (trái, dưới màn) | Về Trang chủ |
| Phím ảo giữa / Vol− | Trang trước |
| Phím ảo phải / Vol+ | Trang sau |
| Nút nguồn bấm nhanh | Khóa màn hình (bấm lần nữa để mở) |
| Giữ nút nguồn 3 giây | Tắt máy (lưu trang đang đọc) |
| BOOT | Bật/tắt đèn nền |
| Chạm 1/3 phải, vuốt sang trái | Trang sau |
| Chạm 1/3 trái, vuốt sang phải | Trang trước |
| Chạm giữa trang, kéo từ mép trên xuống | Bảng nhanh |
| Vuốt từ đáy màn hình lên (khi đọc) | Bảng chỉnh chữ |

Chép sách `.epub` / `.txt` vào thẻ microSD (FAT32/exFAT), thư mục nào cũng được (quét sâu 3 cấp).

## Nạp firmware

### Cách dễ nhất: flash.html
1. Mở `flash.html` bằng Chrome hoặc Edge trên máy tính (bấm đúp là được, cần có mạng).
2. Cắm máy đọc bằng cáp USB-C, bấm **Kết nối và nạp** rồi chọn cổng của máy.
3. Chờ thanh tiến trình chạy hết; máy tự khởi động lại vào InovEink.

### Bằng esptool (dòng lệnh)
Cần `esptool` ≥ 5 (`pip install esptool`). Thay COM5 bằng cổng của máy:

```
python -m esptool --chip esp32s31 -p COM5 -b 460800 write-flash --flash-mode keep --flash-freq keep --flash-size keep 0x2000 parts/bootloader.bin 0x8000 parts/partition-table.bin 0x10000 parts/InovEink.bin
```

Nếu không kết nối được: giữ BOOT, cắm lại cáp hoặc bấm nguồn, thả BOOT rồi chạy lại.

**Không** chạy `erase-flash` và không ghi ảnh gộp từ địa chỉ 0x0. Cả hai cách này đều xóa vùng NVS của hãng ở 0x9000.
InovEink lưu cài đặt và vị trí đọc trong vùng riêng `inovdata` (0x710000), không đụng tới dữ liệu của hãng.

## Lưu ý
Bản 0.2.1 đã chạy trên máy thật (màn hình, nút, thẻ nhớ, ảnh bìa); 0.2.2 sửa cảm ứng. Nên giữ lại bản firmware gốc để nạp lại nếu cần.
