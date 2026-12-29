# Phiếu kết quả đo trang cũ

Họ tên: Trần Đức Long
Lớp: CNTT1
Trình duyệt và phiên bản: Google Chrome 159.0.8154.113

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 px; trang bị thu nhỏ nên chữ rất nhỏ. |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px; các thẻ sản phẩm 200 px trong bố cục flex với khung lọc 240 px bị vượt mép phải 390 px. |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết Sản phẩm cao 42,26 px do bị xuống 2 dòng; nút Thêm vào giỏ đầu tiên cao 24,67 px (đo bằng getBoundingClientRect trong Console). |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | 390 px và 390 px; không cuộn ngang. |
