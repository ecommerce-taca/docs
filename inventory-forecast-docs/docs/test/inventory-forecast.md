# Test Plan — Inventory Forecast Service

> Nguồn: `inventory-forecast-docs/docs/{api,db,lld}/inventory-forecast.md`, `inventory-forecast-docs/docs/ml/forecasting-and-optimization.md` · Code: chưa có repo (`inventory-forecast-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — bộ kịch bản kiểm thử toàn diện cho team triển khai.
> Môi trường: `pytest` · Docker Compose (MySQL 8.4, Redis, Kafka, MinIO) · `scripts/time_travel_simulator.py`

## 1. Chuẩn bị

1. Khởi chạy hạ tầng local: `docker compose up -d mysql redis kafka minio`.
2. Chạy migration `V001__init_forecast_tables.sql` và nạp dữ liệu mẫu `python scripts/seed_demo_skus.py`.

## 2. Manual QA (Kịch bản nghiệm thu kênh người bán)

| Mã TC | Kịch bản | Bước thực hiện | Kết quả kỳ vọng | Trạng thái |
|---|---|---|---|---|
| QA-01 | Xem tổng quan kho & dự báo | Đăng nhập Seller trên `apps/seller`, mở Dashboard Dự báo kho. | Hiển thị đủ 4 thẻ KPI, độ chính xác `1 - WAPE` và bảng danh sách SKU ưu tiên nhập hàng. | ⏳ |
| QA-02 | Xem biểu đồ dự báo P50–P90 | Bấm vào SKU `BGN-750`, chuyển đổi qua lại `7N / 14N / 30N`. | Hiện đường bán thực tế nối tiếp đường P50 + dải bóng mờ P90, đường ngang ROP và câu giải thích `reason_text`. | ⏳ |
| QA-03 | Đổi cấu hình kho & tính lại tức thì | Sửa `lead_time_days` từ `5` lên `8` hoặc thêm ngày giảm giá cuối tuần → bấm Lưu. | `ROP` và `SOQ` tự động tăng tương ứng ngay trên màn hình sau khi lưu. | ⏳ |
| QA-04 | Xác nhận đặt nhập hàng | Bấm **Xác nhận đã đặt nhập** 90 sản phẩm cho cảnh báo `REORDER_SOON`. | `on_order_qty` cộng thêm 90, trạng thái cảnh báo chuyển `ORDERED`, mức rủi ro hạ xuống `HEALTHY`. | ⏳ |
| QA-05 | Cảnh báo đột biến & chạm ROP | Phát sự kiện giảm tồn kho xuống dưới `ROP` hoặc tăng đơn đột biến 6 giờ. | Tạo bản ghi `replenishment_alerts` mới và phát event sang `inventory.forecast.events.v1`. | ⏳ |

## 3. API Integration Tests

- `IT-01`: Seller A gọi `GET /api/v1/inventory-forecast/skus/{sku_of_shop_B}` → trả `403 FORECAST_FORBIDDEN` (kiểm tra cô lập `X-User-Shop-Scope`).
- `IT-02`: `PUT /skus/{sku_id}/config` với `lead_time_days = 0` → trả `400 FORECAST_INVALID_CONFIG`.
- `IT-03`: Kafka consumer nhận `inventory.stock_snapshot.updated` với `available_qty = 10` (< ROP 68) → cập nhật `sku_replenishment_configs` và ghi `outbox_events` `inventory.forecast.alert_raised`.

## 4. Unit Tests

- `tests/unit/test_optimizer.py`: Kiểm tra ví dụ chuẩn Bình giữ nhiệt 750ml (`SS=18`, `ROP=68`, `SOQ=90`, `risk=REORDER_SOON`), trường hợp `OVERSTOCK_SLOW_MOVING` (`DoS > 60`) và làm tròn `MOQ`.
- `tests/unit/test_router.py`: Kiểm tra định tuyến đúng 3 nhánh (`LIGHTGBM_QUANTILE`, `CROSTON_SBA`, `CATEGORY_BASELINE`).
- `tests/unit/test_stockout_censoring.py`: Kiểm tra nội suy ngày bán `0` có `in_stock_ratio = 0`.
- `tests/unit/test_spike_detector.py`: Kiểm tra phát hiện đột biến không bị nhiễu bởi 1 ngày Flash Sale cũ.

## 5. Resilience & Dev Time-Travel Simulation

- **Fallback mô hình**: Tắt hoặc xoá tệp ONNX → `router.py` tự động dự báo bằng `CrostonSBA` / `Category Baseline`, API không lỗi 500.
- **Kafka DLQ**: Đẩy message lỗi JSON vào `order.events.v1` → sau 3 lần retry chuyển sang `inventory.forecast.events.dlq.v1`.
- **Time-Travel 90 ngày**: Chạy `python scripts/time_travel_simulator.py --days 90 --skus 30` (hoặc gọi `POST /api/v1/dev/inventory-forecast/time-travel/advance` với `days=7`):
  1. Xác minh toàn bộ 90 ngày + 12 chu kỳ retrain hoàn tất trong 1–2 phút.
  2. Xác minh `WAPE` giảm dần và ổn định sau các chu kỳ tự học.
  3. Xác minh hệ thống phát cảnh báo sớm trước khi SKU giả lập chạm tồn kho `0`.

## 6. Tiêu chí pass / phát hành

- 100% Unit Tests & API Integration Tests pass.
- Pass đủ 5 kịch bản Manual QA (`QA-01` đến `QA-05`).
- Pass kiểm thử cô lập gian hàng (`X-User-Shop-Scope`), fallback mô hình, DLQ và Time-Travel Simulation 90 ngày.

## 7. Giả định & câu hỏi mở

1. Đánh giá hiệu năng tải thật sẽ bổ sung sau khi triển khai MVP cùng dữ liệu thực tế trên môi trường staging.
