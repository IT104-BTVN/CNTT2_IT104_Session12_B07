# S12-B07 [Giỏi] Thêm hai điểm ngắt 768 px và 1024 px cho trang Ô Mưa Phùn

- Mức độ: Giỏi (GOOD) · Thời gian dự kiến: 45 phút, chia 2 lượt · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: truy vấn phương tiện `min-width`, điểm ngắt 768 px và 1024 px, ưu tiên điện thoại trước; kích thước cơ sở phần trăm; `justify-content: flex-end` (Session 09; Session 11 Lesson 02, 03)

Tệp phát: `S12_B07.zip`, giải nén rồi mở thư mục `S12_B07/bai_07` (link tải gắn trên LMS)

## 1. Bối cảnh

Ô Mưa Phùn là cửa hàng trực tuyến bán ô, áo mưa cho sinh viên. Trang chủ dàn bằng Flexbox nhưng chưa có truy vấn phương tiện nên còn hai chỗ xấu: ở khoảng 1000 px lưới tám thẻ có 3, 3, 2 thẻ mỗi dòng nên hai thẻ dòng cuối rộng hơn các thẻ trên; ở 768 px nhóm tìm kiếm và giỏ hàng xuống một dòng riêng và nằm sát trái. Việc của bạn: sửa hai chỗ này bằng hai điểm ngắt, viết ưu tiên điện thoại trước. Cửa hàng và mọi tên trong bài là hư cấu.

## 2. Bạn nhận được

- `starter/index.html`: trang Ô Mưa Phùn đủ nội dung, tên lớp, thẻ viewport.
- `starter/css/style.css`: kiểu đầy đủ của trang, chưa có khối `@media`. Lưới dùng `.product-card { flex: 1 1 240px; }`. Giữ nguyên, sửa và viết tiếp như mục 3.
- `starter/images/`: 8 ảnh sản phẩm.
- `kiem_tra.py`: script tự kiểm (cần thư mục `cong_cu` nằm cạnh `bai_07`).
- `mau/nang_cao_390.png`, `mau/nang_cao_1280.png`: ảnh mẫu kết quả.

## 3. Việc cần làm

**Chia lượt làm.** Bài dài nên làm thành 2 lượt, mỗi lượt không quá 30 phút; xong lượt nào lưu lại lượt đó, nghỉ rồi làm tiếp.

| Lượt | Phút | Làm | Dừng được khi |
|---|---|---|---|
| 1 | 25 | Bước 1, 2: quy tắc gốc và khối 768 px | Ở 1000 px lưới hai thẻ mỗi dòng, nút Giỏ hàng sát phải |
| 2 | 20 | Bước 3, 4: khối 1024 px, chú thích, tự kiểm | `python kiem_tra.py nang-cao` đạt hết |

Mục tiêu: lưới 1, 2, 4 thẻ mỗi dòng (dưới 768 px, từ 768 px, từ 1024 px), ở mọi bề rộng không còn dòng thiếu thẻ; từ 768 px đến 1023 px nhóm tìm kiếm và giỏ hàng nằm ở dòng riêng, dồn sát phải; từ 1024 px phần đầu trang một hàng như cũ.

Viết ưu tiên điện thoại trước trong `starter/css/style.css`:

1. Quy tắc gốc của `.product-card`: đổi kích thước cơ sở 240px thành 100%.
2. Cuối tệp, khối `@media (min-width: 768px)`: `.product-card` cơ sở 40%; `.shop-tools` cơ sở 100% (chiếm trọn một dòng của phần đầu trang) và `justify-content: flex-end` (dồn biểu mẫu và nút Giỏ hàng sát phải bên trong nhóm).
3. Sau khối đó, khối `@media (min-width: 1024px)`: `.product-card` cơ sở 20%; `.shop-tools` cơ sở `auto` (trả nhóm về cỡ theo nội dung để ba khối nằm một hàng).
4. Mỗi khối có một dòng chú thích; quy tắc trong khối thụt thêm 2 khoảng trắng và chỉ ghi điều khác.

## 4. Kết quả mong đợi

Số đo trên lời giải mẫu: 390 px một thẻ mỗi dòng (342 px); 768 px hai thẻ (348 px), phần đầu trang hai dòng cao 129 px, nút Giỏ hàng sát mép phải nội dung (744 px); 1000 px hai thẻ mỗi dòng (464 px), trước khi sửa là 3, 3, 2; 1024 px và 1280 px bốn thẻ mỗi dòng (226 px, 290 px), phần đầu trang một hàng cao 74,6 px.

`python kiem_tra.py nang-cao` báo mọi mục đạt.

Ở điện thoại (390 px):

![Giao diện mẫu, 390 px](mau/nang_cao_390.png)

Ở máy tính (1280 px):

![Giao diện mẫu, 1280 px](mau/nang_cao_1280.png)

## 5. Tự kiểm trước khi nộp

1. Chạy `python kiem_tra.py nang-cao`. Lệnh này kiểm trang trong thư mục `starter`.
2. Trình kiểm W3C cho `index.html` (`https://validator.w3.org/nu/`, "file upload") và trình kiểm CSS cho `css/style.css` (`https://jigsaw.w3.org/css-validator/`, "by file upload"): không lỗi.
3. Chế độ thiết bị ở 390, 768, 1000, 1024, 1280 px: đếm thẻ mỗi dòng, xem vị trí nhóm tìm kiếm và giỏ hàng; không cuộn ngang.

Cách mở Terminal để chạy script:

1. VS Code: File > Open Folder, chọn thư mục `bai_07`.
2. Chọn Terminal > New Terminal.
3. Gõ lệnh rồi Enter. Windows báo không có `python` thì thử `py kiem_tra.py nang-cao`; macOS thử `python3 kiem_tra.py nang-cao`.

Lỗi thường gặp:

- Đẩy nhóm bên phải bằng `margin-left: auto` trong khối 768 px: ở 768 px trông giống, nhưng lề tự động vẫn còn từ 1024 px nên menu lệch khỏi giữa (hai khoảng trống bên menu 16 px và 89,3 px ở 1024 px). Script báo ở mục "Không đẩy nhóm bên phải bằng lề".
- Quên đặt lại `.shop-tools` cơ sở `auto` ở khối 1024: nhóm vẫn chiếm trọn một dòng, phần đầu trang không về một hàng.

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S12_B07` (ví dụ `CNTT1_IT104_S12_B07`). Ở gốc kho có thư mục `starter` gồm `index.html`, `css/style.css`, `images/`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
