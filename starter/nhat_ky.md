# Nhật ký tự thực hiện: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Văn Hoàng Luân
Lớp: HCM-KS26-CNTT1 (MSSV: N26DTCN077)

Ghi chú: Phần mở rộng (mục 6 của đề) được tự viết tay hoàn toàn trong VS Code, không sử dụng công cụ AI tạo mã. Tệp đặt cạnh `index.html`, trong thư mục `starter`.

| Hạng mục tự triển khai | Trạng thái | Chi tiết thực hiện | Bằng chứng kiểm tra |
|---|---|---|---|
| Tạo tiêu đề mục `<h2>Câu hỏi thường gặp</h2>` (dòng 94) | Hoàn thành | Tự viết thẻ `<h2>` cùng cấp với các mục chính phía trên ("Đăng ký"), đặt ngay sau hai liên kết đăng ký/sơ đồ và phía trên thẻ `<hr>` cuối trang (dòng 102) để giữ đúng cấu trúc phân cấp văn bản. | Chạy `python kiem_tra.py`: các mục "Dàn ý của trang khớp với đề" và "Đúng một h1, cấp tiêu đề không nhảy bậc" đều báo đạt. |
| Xây dựng 3 cặp câu hỏi - trả lời bằng `<h3>` và `<p>` (dòng 95–100) | Hoàn thành | Tự gõ tay 3 tiêu đề con `<h3>` cho ba câu hỏi và 3 đoạn `<p>` tương ứng cho phần giải đáp. Chỉ sử dụng các thẻ HTML cơ bản đã học (không dùng `details`/`summary`, không chèn CSS hay JavaScript). | Chạy `python kiem_tra.py`: đạt toàn bộ các tiêu chí kiểm tra cấu trúc thẻ ("Thẻ mở nào cũng có thẻ đóng, đóng đúng thứ tự", "Thẻ lồng nhau đúng quan hệ cha con", "Không có CSS và JavaScript"). |
| Biên tập và đối chiếu nội dung thông tin (dòng 95–100) | Hoàn thành | Tự đối chiếu dữ liệu từ `noi_dung.txt` và các bảng phía trên để đảm bảo tính thống nhất: điều kiện dời lịch (`mưa to`), hạn chót đăng ký (`hết ngày 20 tháng 12`), và lệ phí đội tiếp sức 4 km (`80.000 đồng` cho cả đội). | Kiểm tra chéo nội dung dòng 95–100 với đoạn mở đầu (dòng 11), bảng lệ phí (dòng 56) và câu ghi chú cuối trang (dòng 103) đều trùng khớp số liệu. |
| Kiểm tra hiển thị trên trình duyệt và khung nhìn di động (dòng 94–103) | Hoàn thành | Mở tệp `starter/index.html` trên trình duyệt và dùng DevTools (F12) kiểm tra độ rộng khung nhìn `390px` và `1280px` để đảm bảo văn bản tự xuống dòng gọn gàng, không xuất hiện thanh cuộn ngang. | Kiểm tra bằng DevTools trên trình duyệt: ở `390px` cho `scrollWidth = 390px`, `clientWidth = 390px` (không tràn ngang); thẻ `<hr>` ngăn cách rõ ràng phần mở rộng với dòng lưu ý cuối trang. |
