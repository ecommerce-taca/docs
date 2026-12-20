# Test Plan — Recommendation Service

> Nguồn: `recommendation-docs/docs/{api,db,lld}/recommendation.md`, `recommendation-docs/docs/ml/training-and-algorithms.md` · Code: chưa có repo (`recommendation-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — bộ kịch bản kiểm thử toàn diện cho team triển khai.
> Môi trường: `pytest` (Unit/Integration) · Docker Compose (Redis, Elasticsearch 8.x, MySQL 8.4, Kafka, MinIO) · `scripts/time_travel_simulator.py`

## 1. Chuẩn bị

1. Khởi chạy hạ tầng local bằng `docker compose up -d redis elasticsearch mysql kafka minio`.
2. Chạy migration MySQL (`V001`, `V002`) và khởi tạo index ES (`python scripts/init_es_index.py`).
3. Nạp tập dữ liệu mẫu (tối thiểu 100 SKU thuộc 5 danh mục, 10 shop, kèm mô hình ONNX baseline).

## 2. Manual QA (Kịch bản nghiệm thu trải nghiệm thông minh)

| Mã TC | Kịch bản | Bước thực hiện | Kết quả kỳ vọng | Trạng thái |
|---|---|---|---|---|
| QA-01 | Cold-start người dùng mới | Xoá `taca_device_id`, mở Trang chủ `HOME`. | Trả về 20 sản phẩm Trending + ~15% khe khám phá Bandit (`reason_code=TRENDING_NOW` / `NEW_DISCOVERY`), không trống trang. | ⏳ |
| QA-02 | Thích nghi sau 2–3 lượt xem | Bấm xem 3 sản phẩm thuộc danh mục "Giày chạy bộ", quay lại Trang chủ. | Danh sách gợi ý lập tức chuyển sang nhóm giày chạy bộ & phụ kiện liên quan kèm nhãn `Tương tự sản phẩm bạn vừa xem`. | ⏳ |
| QA-03 | Gợi ý PDP & Giỏ hàng | Mở PDP một đôi giày; sau đó thêm vào giỏ và mở Cart. | PDP hiện sản phẩm tương tự (loại trừ `seed_sku`); Cart hiện phụ kiện mua kèm (loại trừ toàn bộ `cart_skus`). | ⏳ |
| QA-04 | Hợp nhất danh tính khi đăng nhập | Xem 3 sản phẩm khi chưa đăng nhập → đăng nhập qua `user-auth-service`. | `web-service` gọi `/identity/stitch` trả `200 OK`; gợi ý sau đăng nhập giữ nguyên mạch sản phẩm vừa xem. | ⏳ |
| QA-05 | Lọc hết hàng tức thời | Phát sự kiện `inventory.stock_snapshot.updated` với `available_qty=0` cho 1 SKU đang ở Top 1. | Gọi lại `GET /api/v1/recommendations` lập tức không còn xuất hiện SKU đó. | ⏳ |

## 3. API Integration Tests

- `IT-01`: `GET /api/v1/recommendations?placement=PDP` thiếu `seed_sku` → trả `400 RECOMMENDATION_MISSING_SEED_SKU`.
- `IT-02`: `POST /api/v1/telemetry/events` gửi trùng `event_id` 2 lần → lần 1 `accepted=1`, lần 2 `deduplicated=1`.
- `IT-03`: `POST /api/v1/telemetry/identity/stitch` thiếu `X-User-ID` → trả `401 RECOMMENDATION_UNAUTHORIZED`.
- `IT-04`: Admin gọi `PUT /api/v1/admin/recommendations/policies/HOME` với `max_per_shop=1` → gọi lại `GET /recommendations` đảm bảo không có 2 sản phẩm cùng `shop_id`.
- `IT-05`: Kafka consumer `catalog_consumer` nhận 1 event từ `product.events.v1` (Debezium CDC header `id`) → document mới có mặt trong `taca_rec_items_v1` với vector 384 chiều.

## 4. Unit Tests

- `tests/unit/test_features.py`: Kiểm tra vector 16 đặc trưng khớp thứ tự giữa Online Serving và Offline Trainer (xử lý giá trị thiếu / user mới).
- `tests/unit/test_ranker_onnx.py`: Chạy inference trên tệp ONNX mẫu, xác nhận đầu ra `pCVR` nằm trong `[0, 1]` và khớp công thức ví dụ Giày chạy bộ X.
- `tests/unit/test_decision_layer.py`: Kiểm tra công thức EV, giới hạn `max_per_shop` / `max_per_category`, lấy mẫu Thompson Sampling `Beta(α, β)` và ngưỡng Uplift Voucher.
- `tests/unit/test_ab_router.py`: Kiểm tra Consistent Hashing đảm bảo cùng `actor_id` luôn nhận đúng 1 variant (`A` hoặc `B`) qua 1.000 lần gọi.

## 5. Contract, Security & Resilience Tests

- **Circuit Breaker (ES Down)**: Tắt container Elasticsearch → gọi `GET /api/v1/recommendations` vẫn trả `200 OK` với `fallback_used: true` từ Redis Trending/Co-occurrence.
- **Kafka DLQ**: Gửi message JSON hỏng vào `inventory.events.v1` → consumer không crash, sau 3 lần retry đẩy bản ghi sang `recommendation.events.dlq.v1`.
- **Gateway Header Trust**: Đảm bảo Admin endpoint từ chối request có `X-User-Roles: BUYER` với `403 RECOMMENDATION_FORBIDDEN`.
- **Dev Time-Travel Simulation**: Chạy `python scripts/time_travel_simulator.py --days 30 --personas 50` sử dụng `SIMULATED_CLOCK_ISO` để nén 30 chu kỳ huấn luyện Nightly LightGBM + cập nhật Bandit vào 1 phiên chạy ngắn, xác minh:
  1. `AUC` trên tập kiểm định hội tụ và tăng dần sau các chu kỳ.
  2. Bandit tự giảm tỷ lệ hiển thị SKU kém chuyển đổi và tăng SKU tốt.
  3. Cổng A/B kích hoạt `Auto-Rollback` khi tiêm mô hình lỗi giả lập.

## 6. Tiêu chí pass / phát hành

- 100% Unit Tests và API Integration Tests pass trên CI.
- Pass toàn bộ 5 kịch bản Manual QA (`QA-01` đến `QA-05`).
- Pass kiểm thử Circuit Breaker fallback và Kafka DLQ.
- Chạy thành công kịch bản Time-Travel Simulation 30 chu kỳ không lỗi bộ nhớ hoặc lỗi schema.

## 7. Giả định & câu hỏi mở

1. Bộ kiểm thử hiệu năng tải thực tế (load test) sẽ được bổ sung sau khi triển khai xong code MVP trên môi trường staging có dữ liệu thật.
