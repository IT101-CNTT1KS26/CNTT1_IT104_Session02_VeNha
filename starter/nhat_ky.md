# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Văn Hữu Luân
Lớp: CNTT1

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở Thẻ Elements.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<h2>Câu hỏi thường gặp</h2>` (dòng 94) | Giữ | Cùng cấp `h2` với mục "Đăng ký", đặt đúng sau mục "Đăng ký" và trước `<hr>` | Script `kiem_tra.py`: mục "Dàn ý của trang khớp với đề" và "Đúng một h1, cấp tiêu đề không nhảy bậc" đều đạt |
| Ba mục con `<h3>...</h3>` và đoạn trả lời `<p>...</p>` (dòng 95–100) | Giữ | Dùng đúng thẻ `h3` và `p` trong phạm vi Session 01 (không dùng `details`/`summary`, không CSS/JS), không nhảy cấp tiêu đề. Không thấy lỗi cần sửa sau khi soát từng dòng | Script `kiem_tra.py`: các mục "Thẻ mở nào cũng có thẻ đóng, đóng đúng thứ tự", "Thẻ lồng nhau đúng quan hệ cha con", "Không có CSS và JavaScript", "Chỉ dùng thẻ đã học ở buổi này" đều đạt (35/35) |
| Vị trí đặt trước `<hr>` và hiển thị trên di động (dòng 94–102) | Giữ | Đứng đúng trước đường kẻ ngang cuối trang, chữ xuống dòng gọn trên màn hình hẹp không gây tràn ngang | Edge `159.0.4402.55`: ở `390 px` có `scrollWidth` = 390 px, `clientWidth` = 390 px, `body` rộng 374 px; ở `1280 px` có `scrollWidth` = 1265 px, không cuộn ngang. (Trình kiểm W3C trực tuyến cần tự tải tệp lên trên trình duyệt do `validator.w3.org/nu/` bật xác minh Cloudflare) |
| Nội dung ba câu hỏi và câu trả lời (dòng 95–100) | Giữ | Thông tin mốc hạn (`hết ngày 20 tháng 12`), lệ phí đội tiếp sức (`80.000 đồng`), điều kiện dời lịch (`mưa to`) thống nhất với `noi_dung.txt` và bảng giá | Đối chiếu trực tiếp từng câu trong `starter/index.html` với `noi_dung.txt` và hiển thị thực tế trong Edge |

## Câu lệnh đã gửi cho AI

`@[c:\Users\lenovo\Downloads\S02_ve_nha] làm theo yêu cầu đề bài` (và chọn làm đầy đủ cả phần chính lẫn phần mở rộng mục 6: thêm mục "Câu hỏi thường gặp" và hoàn thiện `nhat_ky.md`).
