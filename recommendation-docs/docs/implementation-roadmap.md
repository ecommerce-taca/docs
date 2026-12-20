# Lộ trình Triển khai & Tích hợp — Recommendation Service

> Cập nhật: `2026-12-19` · Dành cho toàn đội ngũ kỹ thuật TACA Ecommerce (Backend, AI/ML, Frontend, DevOps)

Tài liệu này hướng dẫn thứ tự triển khai `recommendation-service` theo từng Phase và liệt kê chính xác những thay đổi nhỏ cần phối hợp ở các dịch vụ liên quan trong `ecommerce-taca`.

## 1. Lộ trình triển khai `recommendation-service` (5 Phases)

### Phase 0 — Khởi tạo khung dự án & Hạ tầng dữ liệu
- Khởi tạo repo `ecommerce-taca/recommendation-service` (Python 3.12, FastAPI, Poetry/uv, Dockerfile, `docker-compose.yml`).
- Viết SQL migrations (`V001`, `V002`) cho 6 bảng MySQL Control-Plane và script `scripts/init_es_index.py` tạo `taca_rec_items_v1`.
- Triển khai `GET /health/live` và `GET /health/ready`.

### Phase 1 — Kafka Consumers & Đồng bộ dữ liệu nền
- Xây dựng `catalog_consumer.py` (consume `product.events.v1` từ Debezium CDC → tạo vector MiniLM 384d → upsert ES).
- Xây dựng `inventory_consumer.py` (consume `inventory.events.v1` → cập nhật `rec:stock:bitmap` qua `sku_bit_mapping`).
- Xây dựng `order_consumer.py` & `rating_consumer.py` (cập nhật `rec:cooccur`, `rec:user:bought`, `rec:item:feat`, `rec:bandit:arm`).
- Thêm cơ chế idempotency (`rec:dedup:evt:{event_id}`) và DLQ (`recommendation.events.dlq.v1`).

### Phase 2 — Telemetry API & Online Serving Pipeline (MVP)
- Triển khai `POST /api/v1/telemetry/events` (cập nhật `rec:session:{actor_id}` tức thì + đẩy `clickstream.events.v1`) và `POST /api/v1/telemetry/identity/stitch`.
- Triển khai Stage 1 (ES kNN + Redis Co-occurrence + Trending), Stage 2 (Stock Bitmap + Rule Filter) và Circuit Breaker fallback.
- Triển khai `GET /api/v1/recommendations` cho `HOME`, `PDP`, `CART`.

### Phase 3 — AI Ranker (LightGBM ONNX) & Decision Layer
- Hoàn thiện `app/ml/features.py` (16 đặc trưng) và Stage 3 (nạp nóng tệp `.onnx` bằng ONNX Runtime in-process).
- Hoàn thiện Stage 4: Expected Value (EV), Diversity Caps (`max_per_shop`, `max_per_category`), Thompson Sampling Bandit (`Beta(α, β)`), Uplift Voucher và gắn `reason_code`.

### Phase 4 — Automated Training Worker, Admin A/B & Time-Travel Test
- Xây dựng `clickstream_sink.py` (ghi Parquet xuống MinIO/S3) và `trainer_worker.py` (huấn luyện tự động LightGBM trên server → xuất ONNX INT8 → kiểm định Offline Gate → đăng ký `model_registry`).
- Xây dựng Admin API (`/admin/recommendations/{models,experiments,policies}`) và cổng A/B Auto-Promotion / Auto-Rollback.
- Viết `scripts/time_travel_simulator.py` để kiểm thử vòng lặp 30 ngày tự học trên môi trường Dev.

## 2. Checklist phối hợp với các dịch vụ hiện hữu của TACA

| Repo / Service | Công việc cần làm | Ghi chú |
|---|---|---|
| `inventory-services` | Bật phát sự kiện `inventory.stock_snapshot.updated` lên Kafka topic `inventory.events.v1` khi tồn kho thay đổi (đặc biệt khi chạm `0` hoặc có hàng lại). | Khung sự kiện đã có sẵn trong repo; không đổi API REST. |
| `api-gateway` (Kong 3.x) | Thêm route `/api/v1/recommendations`, `/api/v1/telemetry/events` (JWT optional, forward `X-Device-ID`), `/api/v1/telemetry/identity/stitch` (JWT required + `X-Device-ID`) và `/api/v1/admin/recommendations/*` (Admin JWT). | Áp rate-limit cho `POST /telemetry/events`. |
| `web-service` (`apps/buyer`, `mobile/`) | 1. Sinh và lưu `taca_device_id` (UUID v4) gửi qua header `X-Device-ID`.<br>2. Gọi `POST /telemetry/identity/stitch` ngay sau callback đăng nhập.<br>3. Tích hợp Telemetry SDK gửi lô sự kiện (impression, click, view, dwell, add_to_cart).<br>4. Nhúng 3 khối UI: Trang chủ ("Gợi ý dành riêng cho bạn"), PDP ("Sản phẩm tương tự" & "Thường được mua cùng"), Giỏ hàng ("Mua kèm tiện lợi"). | Hiển thị nhãn `reason_label` trả về từ API trên thẻ sản phẩm. |
| `web-service` (`apps/admin`) | Tạo màn hình quản trị AI Recommendations (bảng `models`, biểu đồ so sánh A/B `CTR/ATC/CVR/GMV`, form sửa `decision_policies`, nút Promote/Rollback). | Gọi nhóm API `/api/v1/admin/recommendations/*`. |
| 9 backend services còn lại | **Không cần sửa mã nguồn (0% thay đổi).** | `user-auth-service`, `Product-Catalog-Service`, `search-service`, `cart-service`, `order-service`, `payment-wallet-service`, `rating-comment-service`, `shipment-service`, `notification-service`. |
