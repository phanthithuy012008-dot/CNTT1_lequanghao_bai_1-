# Phiếu kết quả đo trang cũ

Họ tên: Lê Quang Hào
Lớp: CNTT1
Trình duyệt và phiên bản (chrome://version hoặc edge://version): chrome://version

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px; khung lọc 240 px và thẻ 200 px làm nhiều phần tử vượt mép phả |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu khoảng 25 px (nội tuyến, có thể bẻ hai dòng); nút "Thêm vào giỏ" khoảng 25 px  |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | `innerWidth`: 390; `document.documentElement.scrollWidth`: 390 px |
