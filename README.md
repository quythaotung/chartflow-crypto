# ChartFlow Futures — biểu đồ và bộ lọc Binance

Website tĩnh tiếng Việt sử dụng dữ liệu **Binance USDⓈ-M Futures thật** qua public REST API và WebSocket. Trang chỉ đọc dữ liệu thị trường; không dùng dữ liệu giả, không yêu cầu API key hay backend.

## Chức năng

- Biểu đồ nến và đường giá khung 1 phút, 5 phút, 15 phút, 1 giờ, 4 giờ, 1 ngày; dữ liệu nến và giá từ USDⓈ-M Futures.
- Bảng các hợp đồng perpetual ký quỹ USDT đang giao dịch, Futures volume 24 giờ, tìm kiếm và sắp xếp.
- Năm bộ lọc có checkbox bật/tắt riêng: volume Futures tối thiểu (mặc định 8M USDT), H4 trend, H1 trend, volume spike H1 (mặc định 1.5×), EMA20 reclaim H1.
- H4/H1 có thể bật tắt từng điều kiện con. Chọn chỉ hiện coin đạt tất cả hoặc đạt một phần điều kiện; trạng thái từng bộ lọc và số lượng khớp được hiển thị trong bảng.
- Nút **ÁP DỤNG BỘ LỌC** quét nến Futures cần thiết; **XÓA BỘ LỌC** đưa bảng về toàn bộ hợp đồng.

## Cách tính tín hiệu

- H4/H1 lấy nến USDⓈ-M Futures đã đóng từ `/fapi/v1/klines`; EMA tính theo công thức chuẩn `alpha = 2 / (period + 1)` trên chuỗi close nhận từ API. Giá hiện tại dùng ticker Futures.
- H4 kiểm tra giá Futures hiện tại trên EMA200 và EMA20 trên EMA50, tùy checkbox.
- H1 kiểm tra giá Futures hiện tại trên EMA20, EMA20 trên EMA50 và EMA20 mới nhất cao hơn EMA20 của nến H1 đóng trước.
- Volume spike so sánh quote volume USDT của nến H1 đã đóng gần nhất với trung bình 20 nến H1 đã đóng liền trước.
- EMA20 reclaim chỉ dùng hai nến H1 đã đóng gần nhất: nến trước đóng dưới EMA20, nến mới nhất đóng trên EMA20, thân nến chiếm ít nhất 60% biên độ và close nằm trong 20% phía trên của biên độ.
- Kết quả chỉ báo được cache trong trình duyệt đến lần đóng H1 kế tiếp (cộng 30 giây để Binance cập nhật nến). Bấm áp dụng lại sau đó để quét dữ liệu mới. Lần quét đầu cần tải nến cho các hợp đồng và có thể mất thời gian tùy mạng.

EMA khởi tạo từ close đầu tiên trong cửa sổ lịch sử đã tải, sau đó tính đệ quy trên các close thực của Binance. Vì vậy nền tảng có lượng lịch sử khác nhau có thể hiển thị EMA hơi khác ở rìa; trang không tạo hoặc nội suy nến.

## Nguồn dữ liệu

- Binance USDⓈ-M Futures REST: `https://fapi.binance.com/fapi/v1`
- Binance USDⓈ-M Futures WebSocket: `wss://fstream.binance.com/ws`
- Biểu đồ: [TradingView Lightweight Charts](https://github.com/tradingview/lightweight-charts), giấy phép Apache 2.0; attribution được hiển thị trên trang.

Public API Futures dùng cho market data không cần API key. Xem [Binance Futures API docs](https://developers.binance.com/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data) và [Futures WebSocket docs](https://developers.binance.com/en/docs/products/derivatives-trading-usds-futures/websocket-market-streams/Connect).

## Chạy trên máy

Mở `index.html` trong trình duyệt có Internet. Nếu cần static server:

```powershell
python -m http.server 8000
```

Sau đó mở `http://localhost:8000`.

Giá Futures biến động nhanh và có rủi ro đòn bẩy; trang chỉ cung cấp dữ liệu tham khảo, không phải tư vấn đầu tư hay công cụ đặt lệnh.
