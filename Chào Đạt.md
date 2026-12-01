Chào Đạt, hạn nộp là 00:00 ngày 02/12, tức là tối nay, nên mình đã soạn sẵn phần nội dung chữ để bạn dán thẳng vào FigJam. Mình không tạo được link FigJam, nên phần vẽ bạn tự dựng theo thông số bên dưới.

1. Thông số khung vẽ

Khung: 1440px, lề 80px, rãnh 24px, 12 cột. Vùng nội dung là 1280px nên mỗi cột rộng khoảng 84,67px. Trong Figma/FigJam, cài Layout grid: Columns, count 12, gutter 24, margin 80.

Cột trái (4 cột): x = 80 đến 490,67 (rộng khoảng 410,67px), chứa tóm tắt hồ sơ.

Cột phải (8 cột): x = 514,67 đến 1360 (rộng khoảng 845,33px). Khối xác thực ở trên, khối quyền lợi ở dưới, cách nhau 48px.

Khoảng cách: đệm trong thẻ 24px, giữa các trường 16px, giữa các khối lớn 48px. Ô nhập và nút cao 48px.

Chữ: 32px (tiêu đề màn hình), 24px đậm (tiêu đề khối), 16px (nội dung), 12px (ghi chú).

Màu: chữ phụ #595959 (7,00:1), viền ô nhập và nút #757575 (4,61:1).

F-Pattern: tiêu đề 32px nằm góc trên trái, nút "Gửi hồ sơ" nằm cuối khối xác thực, căn trái trên đường quét của mắt.

2. Bốn trạng thái khối xác thực

|  | Chưa gửi (màn chính) | Chờ duyệt | Đã xác thực | Cần bổ sung |
| --- | --- | --- | --- | --- |
| Nhãn | ○ Chưa gửi | ◷ Chờ duyệt | ✓ Đã xác thực | ! Cần bổ sung |
| Vùng ảnh | Trống, có hướng dẫn tải | Ảnh thu nhỏ đã gửi | Ảnh thu nhỏ đã gửi | Ảnh bị từ chối kèm khung cảnh báo |
| Nút chính | Gửi hồ sơ (mở) | Đang chờ duyệt (vô hiệu) | Xem quyền lợi | Gửi lại ảnh thẻ |
| Nút phụ | Xem điều khoản | Xem điều khoản | Xem điều khoản | Xem điều khoản |
| Dòng thông báo | Tải ảnh thẻ HSSV để nhận ưu đãi. | Đã nhận hồ sơ của bạn. Kết quả sẽ hiển thị tại đây. | Bạn được giảm 20% vé cơ bản Thứ Hai–Thứ Sáu. | Lý do + cách sửa (xem mục 3) |
Dòng định dạng ảnh luôn nằm cạnh vùng tải, cỡ 12px: "JPG hoặc PNG, dưới 5MB, thấy rõ ảnh và họ tên, không mất góc thẻ."

3. Kiểm bản nháp AI

| Bản nháp | Lỗi | Heuristic |
| --- | --- | --- |
| "Sinh viên được giảm 25% giá vé mọi ngày trong tuần." | Sai số liệu: quy tắc là 20%, không phải 25%. Sai phạm vi: chỉ áp dụng Thứ Hai–Thứ Sáu, cuối tuần không giảm. Thiếu ngoại lệ phụ thu VIP 15.000đ và thiếu "Học sinh". | #5 Phòng ngừa lỗi: hứa sai khiến khách đến cuối tuần bị tính giá đầy đủ. |
| "Lỗi 403: dữ liệu ảnh không hợp lệ." | Chỉ có mã lỗi, không nêu lý do cụ thể, không nêu cách sửa. Dùng ngôn ngữ kỹ thuật, không dùng ngôn ngữ của khách. | #9 Nhận diện, khắc phục lỗi (kèm #2 Ngôn ngữ hệ thống gần người dùng). |
4. Prompt C.R.A.F.T

[Context] Màn hình Hồ sơ hội viên của chuỗi rạp chiếu phim. Khách gửi ảnh thẻ Học sinh, Sinh viên để nhận ưu đãi. Quy tắc: giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu; cuối tuần không giảm; phụ thu ghế VIP 15.000đ không được giảm. Ảnh hợp lệ: JPG hoặc PNG, dưới 5MB, thấy rõ ảnh và họ tên, không mất góc thẻ.  [Role] Bạn là chuyên gia UX writing tiếng Việt cho ứng dụng đặt vé xem phim.  [Action] Viết 2 đoạn microcopy: (1) nhãn quyền lợi ưu đãi HSSV; (2) thông báo từ chối ảnh khi ảnh bị mất góc thẻ, nêu rõ lý do và cách sửa.  [Format] Nhãn quyền lợi tối đa 70 ký tự. Thông báo từ chối tối đa 100 ký tự. Không dùng mã lỗi. Mỗi đoạn một dòng, không giải thích thêm.  [Tone] Thân thiện, rõ ràng, xưng "bạn", không đổ lỗi cho khách.

Kết quả trả về (bản đã kiểm, đưa vào wireframe):

Nhãn quyền lợi: "Giảm 20% giá vé cơ bản Thứ Hai–Thứ Sáu; cuối tuần không giảm." (61 ký tự)

Thông báo từ chối: "Ảnh thẻ chưa hợp lệ: bị mất góc thẻ. Vui lòng chụp lại đủ 4 góc, JPG/PNG dưới 5MB." (82 ký tự)

5. Hai dòng kết quả ngày sinh

Hội viên A (15/03/2008): "✓ Đủ điều kiện xem phim T18 (18 tuổi 8 tháng)."

Hội viên B (02/12/2008): "✕ Chưa đủ điều kiện xem phim T18. Bạn đủ 18 tuổi vào 02/12/2026."

6. Ba ghi chú Heuristic

#1 Hiển thị trạng thái: nhãn trạng thái đặt cố định đầu khối xác thực ở cả 4 bản, luôn có chữ và ký hiệu (○ ◷ ✓ !), không chỉ phân biệt bằng độ đậm xám.

#5 Phòng ngừa lỗi: dòng định dạng ảnh đặt ngay cạnh vùng tải để khách biết điều kiện trước khi gửi.

#9 Nhận diện, khắc phục lỗi: thông báo từ chối nêu lý do cụ thể ("mất góc thẻ") và cách sửa ("chụp lại đủ 4 góc"), không dùng mã lỗi.


