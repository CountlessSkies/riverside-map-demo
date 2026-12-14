# riverside-map-demo

Mockup bản đồ minh hoạ tương tác (isometric) cho dự án bất động sản ven sông. Một file HTML tĩnh, không build, không thư viện ngoài (chỉ Google Fonts).

Live: https://riverside-map-demo.nguyenduydung2007.workers.dev

## 3 tab

- **Tổng quan**: map isometric, xe, tàu, metro, trực thăng chuyển động; kéo, cuộn, chụm để zoom.
- **Tiện ích & nhịp sống**: lọc theo nhóm, ghim bấm được, panel ảnh và thông tin, nút "Chỉ đường từ dự án".
- **Kết nối**: chọn điểm đến để vẽ tuyến đường kèm thời gian; bật/tắt lớp hạ tầng hiện hữu và quy hoạch.

Map, địa danh, ảnh và số liệu đều là dữ liệu mẫu. Bản thật dự kiến thay map vẽ bằng code bằng base map render (3ds Max hoặc vẽ tay), giữ lớp tương tác.

## Cấu trúc

```
public/index.html   toàn bộ trang: CSS, SVG map sinh bằng JS, UI panel
wrangler.jsonc      Worker chỉ phục vụ static assets
```

Trong `index.html`:
- Map dựng trong hệ toạ độ mặt bằng (plan), chiếu isometric bằng hàm `P(x,y)` và ma trận `GM` (góc 28°, nén dọc 0.6).
- Dữ liệu sửa ở các mảng `POIS` (tiện ích), `DESTS` (tuyến kết nối), `INFRA` (hạ tầng), `LBL` (nhãn), `Z` (khu đất landmark), `XS`/`YS` (lưới đường).
- Tab đọc từ hash: `#tong-quan`, `#tien-ich`, `#ket-noi`.

## Xem local

Mở thẳng `public/index.html` bằng trình duyệt.

## Deploy

`account_id` đã ghi cố định trong `wrangler.jsonc` (account cá nhân), không deploy sang account khác.

```
npx wrangler deploy
```
