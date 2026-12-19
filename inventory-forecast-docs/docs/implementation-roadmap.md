# Lộ trình Triển khai & Tích hợp — Inventory Forecast Service

> Cập nhật: `2026-12-19` · Dành cho toàn đội ngũ kỹ thuật TACA Ecommerce (Backend, AI/ML, Frontend, DevOps)

## 1. Lộ trình triển khai `inventory-forecast-service` (5 Phases)

### Phase 0 — Khởi tạo dự án & CSDL `forecastdb`
- Tạo repo `ecommerce-taca/inventory-forecast-service` (Python 3.12, FastAPI, Dockerfile, `docker-compose.yml`).
- Viết migration `V001__init_forecast_tables.sql`, `app/clock.py` (`ClockProvider`), `GET /health/live` và `GET /health/ready`.

### Phase 1 — Kafka Consumers & Đồng bộ dữ liệu nền
- Triển khai `order_consumer.py`, `inventory_consumer.py`, `product_consumer.py` kèm Redis dedup và DLQ (`inventory.forecast.events.dlq.v1`).
- Xây dựng `spike_detector.py` (Redis Velocity Counter) và `outbox_relay.py` phát `inventory.forecast.alert_raised`.

### Phase 2 — Engine Dự báo & Tối ưu kho (Core Logic)
- Triển khai `features.py` (14 đặc trưng + Stockout Censoring), `router.py` (LightGBM Quantile ONNX / Croston SBA / Category Baseline) và `optimizer.py` (`SS`, `ROP`, `DoS`, `SOQ`, 4 mức rủi ro + `reason_text`).
- Triển khai nhóm Seller REST API (`dashboard`, `alerts`, `skus/{sku_id}`, `PUT config`, `acknowledge`) có kiểm tra `X-User-Shop-Scope`.

### Phase 3 — Batch hằng đêm, Training Worker & Admin API
- Triển khai `daily_forecast_job.py` (tổng hợp `daily_sku_demand`, chấm `WAPE` hằng đêm, sinh dự báo 30 ngày mới).
- Triển khai `trainer_worker.py` (Walk-Forward Backtesting, huấn luyện cặp LightGBM `alpha=0.5/0.9`, xuất ONNX lưu MinIO/S3, cổng duyệt mô hình & nạp nóng).
- Triển khai Admin API (`/admin/inventory-forecast/models` & rollback).

### Phase 4 — Dev Time-Travel Simulator & Nghiệm thu
- Hoàn thiện `scripts/time_travel_simulator.py` và endpoint Dev `/dev/inventory-forecast/time-travel/advance` (chỉ bật khi `ENABLE_DEV_SIMULATOR=true`) để test nhanh 90 ngày và demo trực tiếp.

## 2. Checklist phối hợp với các dịch vụ hiện hữu của TACA

| Repo / Service | Công việc cần làm | Ghi chú |
|---|---|---|
| `inventory-services` | Bật phát sự kiện `inventory.stock_snapshot.updated` lên Kafka `inventory.events.v1`. | Giữ nguyên 100% logic atomic reservation và `inventorydb`. |
| `notification-service` | Thêm consumer lắng nghe `inventory.forecast.events.v1` (`inventory.forecast.alert_raised`) và mẫu thông báo cho Seller. | Thông báo nguy cơ cháy kho, đột biến đơn hoặc tồn đọng. |
| `api-gateway` (Kong 3.x) | Khai báo route `/api/v1/inventory-forecast/*` (JWT bắt buộc + `X-User-Shop-Scope`) và `/api/v1/admin/inventory-forecast/*` (Admin JWT). | Không mở route `/dev/*` ra ngoài production. |
| `web-service` (`apps/seller`) | 1. 4 thẻ KPI tổng quan sức khỏe kho + độ chính xác AI.<br>2. Bảng gợi ý nhập hàng (kèm nút **Xác nhận đã đặt nhập**).<br>3. Biểu đồ lịch sử 30N nối tiếp dự báo P50–P90 (chuyển 7N/14N/30N) + `reason_text`.<br>4. Form nhập `lead_time_days`, `review_period_days`, `MOQ`, `on_order_qty` và lịch khuyến mãi. | Gọi trực tiếp nhóm API `/api/v1/inventory-forecast/*`. |
| `web-service` (`apps/admin`) | Màn hình giám sát `WAPE`/độ bao phủ `P90` toàn sàn và nút rollback phiên bản mô hình. | Gọi `/api/v1/admin/inventory-forecast/*`. |
| 8 backend services còn lại | **Không cần sửa mã nguồn (0% thay đổi).** | `user-auth-service`, `Product-Catalog-Service`, `search-service`, `cart-service`, `order-service`, `payment-wallet-service`, `rating-comment-service`, `shipment-service`. |
