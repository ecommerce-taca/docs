# LLD — Inventory Forecast Service

> Nguồn: `inventory-forecast-docs/docs/{api,db,test}/inventory-forecast.md`, `inventory-forecast-docs/docs/ml/forecasting-and-optimization.md` · Code: chưa có repo (`inventory-forecast-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — thiết kế kiến trúc mã nguồn, luồng xử lý, cấu hình và Kafka contracts cho team triển khai.
> Tech stack: Python 3.12 · FastAPI · LightGBM · ONNX Runtime · statsforecast (CrostonSBA) · MySQL 8.4 · Redis · aiokafka · MinIO/S3 (Parquet)

## 1. Phạm vi

`inventory-forecast-service` đảm nhiệm 4 nhiệm vụ chính:
1. **Seller & Admin REST API**: Phục vụ dashboard sức khỏe kho, biểu đồ dự báo P50/P90, form cập nhật cấu hình kho và xác nhận nhập hàng.
2. **Real-time Velocity & ROP Monitor**: Tiêu thụ `order.events.v1` và `inventory.events.v1` để phát hiện sớm đột biến cầu hoặc tồn kho chạm ngưỡng `ROP`, đẩy cảnh báo sang `notification-service`.
3. **Daily Forecast & Accuracy Batch**: Hằng đêm tổng hợp `daily_sku_demand`, đối chiếu sai số `WAPE` hôm qua và sinh dự báo 30 ngày mới.
4. **Automated Training Worker**: Tự động huấn luyện lại cặp mô hình LightGBM Quantile (P50/P90) trên server theo định kỳ hoặc khi sai số vượt ngưỡng, xuất ONNX và nạp nóng an toàn.

## 2. Cấu trúc bên trong (Đề xuất cho repo `inventory-forecast-service`)

```text
inventory-forecast-service/
├── app/
│   ├── main.py                      # FastAPI entrypoint, lifespan (nạp ONNX, kết nối DB/Redis)
│   ├── config.py                    # Pydantic BaseSettings
│   ├── clock.py                     # ClockProvider (hỗ trợ giờ thật & SIMULATED_CLOCK_ISO ở Dev)
│   ├── api/
│   │   ├── v1/
│   │   │   ├── seller_forecast.py   # Dashboard, Alerts, SKU detail, PUT config, Acknowledge
│   │   │   ├── admin_models.py      # Model registry list & rollback
│   │   │   └── dev_simulator.py     # Chỉ bật khi ENABLE_DEV_SIMULATOR=true
│   │   ├── health.py                # GET /health/live, /health/ready
│   │   └── deps.py                  # Xác thực headers Kong & kiểm tra X-User-Shop-Scope
│   ├── engine/
│   │   ├── router.py                # Smart Model Router (LightGBM / Croston SBA / Category Baseline)
│   │   ├── features.py              # Tạo bộ 14 đặc trưng chuỗi thời gian & xử lý stockout censoring
│   │   ├── forecaster_onnx.py       # Nạp nóng & suy luận cặp mô hình ONNX (P50, P90)
│   │   ├── optimizer.py             # Tính SS, ROP, DoS, SOQ (làm tròn MOQ), Risk Level & reason_text
│   │   └── spike_detector.py        # So sánh tốc độ bán 6h gần nhất với mức trung vị cùng khung giờ
│   ├── storage/
│   │   ├── mysql_repo.py            # SQLAlchemy async cho forecastdb
│   │   ├── redis_repo.py            # Velocity counter, dashboard cache, event dedup
│   │   └── parquet_repo.py          # Đọc/ghi daily_sku_demand trên MinIO/S3
│   └── workers/
│       ├── order_consumer.py        # Consume order.events.v1 -> Velocity + spike check
│       ├── inventory_consumer.py    # Consume inventory.events.v1 -> Update stock + ROP check
│       ├── product_consumer.py      # Consume product.events.v1 -> Register SKU & category
│       ├── daily_forecast_job.py    # Batch 01:00 hằng đêm: tổng hợp + chấm WAPE + sinh dự báo
│       ├── trainer_worker.py        # Scheduled Job huấn luyện lại LightGBM P50/P90 -> ONNX
│       └── outbox_relay.py          # Phát outbox_events lên Kafka inventory.forecast.events.v1
├── migrations/                      # V001__init_forecast_tables.sql
├── scripts/
│   ├── seed_demo_skus.py            # Nạp dữ liệu mẫu 60 ngày cho Dev
│   └── time_travel_simulator.py     # Mô phỏng tua nhanh 90 ngày + retrain trong 1–2 phút
└── tests/
```

## 3. Luồng xử lý chính

### 3.1 Luồng Real-time Velocity & ROP Monitor
1. Khi nhận `order.events.v1` (`order.created` / `order.confirmed`): tăng bộ đếm `fc:vel:{sku_id}:{YYYYMMDDHH}` trong Redis; gọi `spike_detector` so sánh tổng 6 giờ gần nhất với mức trung vị cùng khung giờ các tuần trước. Nếu tăng đột biến → ghi `replenishment_alerts` + `outbox_events`.
2. Khi nhận `inventory.events.v1` (`inventory.stock_snapshot.updated`): cập nhật `current_available` trong `sku_replenishment_configs` và so sánh ngay với `reorder_point`. Nếu `current_available + on_order_qty <= reorder_point` và chưa có alert `OPEN` → tạo alert `REORDER_SOON` / `STOCKOUT_CRITICAL` và phát sự kiện cảnh báo.

### 3.2 Luồng Seller cập nhật cấu hình (`PUT /skus/{sku_id}/config`)
1. Xác thực `shop_id == X-User-Shop-Scope`, validate input bằng Pydantic.
2. Lưu cấu hình mới vào `sku_replenishment_configs`.
3. Chạy lại ngay `forecaster_onnx` (nếu thay đổi lịch khuyến mãi) và `optimizer.py` để tính lại tức thì `SS`, `ROP`, `DoS`, `SOQ`, `risk_level` và `reason_text`.
4. Xoá cache `fc:dashboard:{shop_id}` và trả kết quả mới về cho giao diện `apps/seller`.

### 3.3 Cơ chế dự phòng (Graceful Degradation) & DLQ
- Nếu mô hình LightGBM ONNX lỗi hoặc chưa được huấn luyện ở giai đoạn khởi đầu, `router.py` tự động chuyển sang `CrostonSBA` hoặc `Category Baseline`, bảo đảm luôn có kết quả dự báo hợp lệ cho Seller.
- Mọi sự kiện Kafka hỏng định dạng sau 3 lần retry được đẩy sang `inventory.forecast.events.dlq.v1`.

## 4. Hằng số & cấu hình

| Tên | Giá trị mặc định | Biến môi trường | Ghi chú |
|---|---|---|---|
| Cổng dịch vụ | `8089` | `PORT` | Cổng HTTP FastAPI. |
| Kết nối MySQL | `mysql+aiomysql://...` | `MYSQL_DSN` | Database `forecastdb`. |
| Kết nối Redis | `redis://localhost:6379/1` | `REDIS_URL` | Velocity counter & cache. |
| Kafka Bootstrap | `localhost:9092` | `KAFKA_BROKERS` | Dùng chung cụm Kafka TACA. |
| Kho lưu trữ Parquet/ONNX | `http://minio:9000` | `S3_ENDPOINT_URL` | Bucket `taca-forecast`. |
| Ngưỡng tồn đọng | `60` (ngày) | `OVERSTOCK_DOS_THRESHOLD` | `DoS > 60` gắn nhãn `OVERSTOCK_SLOW_MOVING`. |
| Ngưỡng drift WAPE | `0.25` | `WAPE_DRIFT_THRESHOLD` | Vượt ngưỡng 3 ngày liên tiếp → kích hoạt retrain sớm. |
| Chế độ giả lập Dev | `false` | `ENABLE_DEV_SIMULATOR` | Bật `true` ở Dev để dùng `SIMULATED_CLOCK_ISO` và API tua nhanh. |
| Đồng hồ giả lập | `""` | `SIMULATED_CLOCK_ISO` | Chuỗi ISO UTC cho `ClockProvider` khi chạy Time-Travel. |

## 5. Enum & trạng thái

- `RiskLevel`: `STOCKOUT_CRITICAL`, `REORDER_SOON`, `HEALTHY`, `OVERSTOCK_SLOW_MOVING`
- `AlertStatus`: `OPEN`, `ACKNOWLEDGED`, `ORDERED`, `RESOLVED`
- `ModelUsed`: `LIGHTGBM_QUANTILE`, `CROSTON_SBA`, `CATEGORY_BASELINE`

## 6. Event phát ra / lắng nghe

| Kafka Topic | Chiều | Producer / Consumer | Xử lý chính |
|---|---|---|---|
| `order.events.v1` | Consume | `order-service` | Cộng bộ đếm bán theo giờ/ngày, kiểm tra đột biến nhu cầu. |
| `inventory.events.v1` | Consume | `inventory-services` | Cập nhật `current_available`, ghi nhận `in_stock_ratio` và kiểm tra chạm `ROP`. |
| `product.events.v1` | Consume | `Product-Catalog-Service` | Đăng ký SKU mới, cập nhật `sku_name`, `category_id`. |
| `inventory.forecast.events.v1` | Produce | Outbox → `notification-service` | Phát `inventory.forecast.alert_raised` khi có nguy cơ cháy kho, đột biến cầu hoặc tồn đọng. |
| `inventory.forecast.events.dlq.v1` | Produce | Consumers | Chứa message lỗi sau 3 lần retry. |

## 7. Mã lỗi

Đồng bộ 100% với bảng mã lỗi `FORECAST_*` tại `api/inventory-forecast.md` §4.

## 8. Giả định & câu hỏi mở

1. Toàn bộ truy xuất thời gian trong code phải đi qua `app/clock.py` (`ClockProvider`) để đảm bảo kiểm thử tua nhanh thời gian (Time-Travel Simulation) hoạt động nhất quán trên mọi module.
