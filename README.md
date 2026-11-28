# ChartFlow — crypto chart thời gian thực

Website tĩnh tiếng Việt dùng **dữ liệu Spot thật** từ Binance Public Market Data API và WebSocket. Không dùng dữ liệu demo, không cần API key, backend hay domain riêng. Biểu đồ chạy bằng TradingView Lightweight Charts.

## Có trong bản hiện tại

- Nến và đường giá; khung 1 phút, 5 phút, 15 phút, 1 giờ, 4 giờ, 1 ngày.
- Giá cập nhật qua WebSocket; OHLC, khối lượng, SMA 20 và thống kê 24 giờ.
- Bảng toàn bộ cặp Spot USDT đang giao dịch trên Binance, tìm kiếm và sắp xếp theo giá, biến động hoặc khối lượng 24 giờ.
- Bấm một dòng trong bảng để mở cặp đó trên biểu đồ; danh sách giá cập nhật qua WebSocket.
- Bộ quét tùy chọn tìm các cặp có giá hiện tại trên EMA200 H4 và EMA34 H1 cùng lúc; có tiến độ, lọc kết quả và cache EMA 15 phút trong trình duyệt.
- Danh sách cặp theo dõi, tìm mã giao dịch, phóng to/thu nhỏ và kéo biểu đồ.
- Tự thử kết nối lại khi WebSocket rớt; bố cục dùng được trên điện thoại.

Đây là **bản chart MVP**, không phải bản sao đầy đủ TradingView. “Toàn bộ thị trường” ở bảng là toàn bộ cặp USDT Binance Spot đang cho phép giao dịch, không phải mọi token trên mọi sàn. EMA được tính từ nến đã đóng gần nhất; điều kiện so sánh dùng giá hiện tại và kết quả EMA được cache tối đa 15 phút. Bấm quét để lấy kết quả mới; thời gian quét tùy kết nối và số cặp. Trang chỉ đọc giá Spot; không có tài khoản, đặt lệnh, ví, Futures, dữ liệu đa sàn, đồng bộ layout hoặc công cụ vẽ nâng cao. Nguồn dữ liệu là Binance nên giá/khối lượng có thể khác sàn khác. API công khai và CDN cần Internet.

## Chạy trên máy

Mở `index.html` trong trình duyệt có Internet. Nếu trình duyệt hạn chế tải file cục bộ, chạy một static server trong thư mục này, ví dụ:

```powershell
python -m http.server 8000
```

Sau đó mở `http://localhost:8000`.

## Đưa lên mạng miễn phí

GitHub Pages có thể host trang tĩnh miễn phí dưới địa chỉ dạng `https://TEN-TAI-KHOAN.github.io/chartflow-crypto/`; không cần mua tên miền.

1. Tạo repository public tên `chartflow-crypto`.
2. Đưa `index.html` lên thư mục gốc của repository.
3. Mở **Settings → Pages**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/(root)`, rồi Save.
4. Đợi GitHub Pages triển khai và mở URL được hiển thị ở mục Pages.

## Dữ liệu và giấy phép

- Binance REST market data: `https://data-api.binance.vision/api/v3`
- Binance public market WebSocket: `wss://data-stream.binance.vision/ws`
- Thư viện biểu đồ: [TradingView Lightweight Charts](https://github.com/tradingview/lightweight-charts), giấy phép Apache 2.0; attribution được hiển thị trong chân trang và logo attribution trong biểu đồ.

Giá thị trường biến động liên tục; trang chỉ cung cấp dữ liệu và công cụ hiển thị, không phải tư vấn đầu tư hoặc công cụ đặt lệnh.
