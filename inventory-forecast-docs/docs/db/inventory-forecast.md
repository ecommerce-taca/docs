# Database — Inventory Forecast Service

> Nguồn: `inventory-forecast-docs/docs/{api,lld,test}/inventory-forecast.md` · Code: chưa có repo (`inventory-forecast-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — kiến trúc cơ sở dữ liệu 3 tầng tách biệt hoàn toàn với `inventorydb`.
> Engine/DB: MySQL 8.4 (`forecastdb`, InnoDB, `utf8mb4`) · Redis 7.x · Parquet trên MinIO/S3 (hoặc ClickHouse)

## 1. Quy ước chung

- Không đọc/ghi trực tiếp vào `inventorydb` của `inventory-services`; đồng bộ trạng thái tồn kho qua Kafka `inventory.events.v1`.
- Cô lập dữ liệu đa gian hàng bằng cột `shop_id` có chỉ mục trên toàn bộ bảng nghiệp vụ.
- Timestamp lưu UTC (`DATETIME(3)`), ngày dự báo/đánh giá dùng kiểu `DATE`.

## 2. Quan hệ (MySQL 8.4 `forecastdb`)

```mermaid
erDiagram
    sku_replenishment_configs ||--o{ demand_forecasts : "has_forecasts"
    sku_replenishment_configs ||--o{ replenishment_alerts : "triggers_alerts"
    forecast_model_registry ||--o{ demand_forecasts : "generated_by"
    forecast_model_registry ||--o{ forecast_accuracy_daily : "evaluated_by"

    sku_replenishment_configs {
        varchar_64 sku_id PK
        varchar_64 shop_id
        varchar_64 category_id
        int current_available
        int lead_time_days
        int review_period_days
        int moq
        int on_order_qty
        json planned_promo_dates_json
        decimal planned_discount_pct
        datetime updated_at
    }

    demand_forecasts {
        char_36 forecast_id PK
        varchar_64 sku_id FK
        varchar_64 shop_id
        date forecast_date
        tinyint horizon_day
        int pred_p50
        int pred_p90
        varchar_32 model_used
        varchar_50 model_version
        datetime generated_at
    }

    replenishment_alerts {
        char_36 alert_id PK
        varchar_64 sku_id FK
        varchar_64 shop_id
        varchar_32 risk_level
        int current_available
        decimal days_of_supply
        int safety_stock
        int reorder_point
        int suggested_order_qty
        varchar_500 reason_text
        varchar_24 status
        datetime created_at
    }

    forecast_model_registry {
        char_36 model_id PK
        varchar_100 model_name
        varchar_50 version
        varchar_16 quantile_type
        varchar_512 artifact_uri
        decimal wape_val
        decimal coverage_p90_val
        varchar_24 status
        datetime trained_at
    }

    forecast_accuracy_daily {
        date eval_date PK
        varchar_64 shop_id PK
        varchar_50 model_version
        int total_actual_qty
        int total_pred_p50
        decimal wape
        decimal mae
        decimal coverage_p90_rate
    }

    outbox_events {
        char_36 event_id PK
        varchar_64 aggregate_id
        varchar_64 event_type
        json payload_json
        varchar_24 status
        datetime created_at
        datetime published_at
    }
```

## 3. Chi tiết 3 tầng lưu trữ

### 3.1 Tầng 1 — MySQL 8.4 (`forecastdb`)

```sql
CREATE TABLE sku_replenishment_configs (
  sku_id VARCHAR(64) PRIMARY KEY,
  shop_id VARCHAR(64) NOT NULL,
  category_id VARCHAR(64) NULL,
  sku_name VARCHAR(255) NULL,
  current_available INT UNSIGNED NOT NULL DEFAULT 0,
  lead_time_days TINYINT UNSIGNED NOT NULL DEFAULT 5,
  review_period_days TINYINT UNSIGNED NOT NULL DEFAULT 7,
  moq INT UNSIGNED NOT NULL DEFAULT 1,
  on_order_qty INT UNSIGNED NOT NULL DEFAULT 0,
  planned_promo_dates_json JSON NULL,
  planned_discount_pct DECIMAL(5,2) NOT NULL DEFAULT 0.00,
  updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
  KEY idx_cfg_shop (shop_id),
  KEY idx_cfg_shop_cat (shop_id, category_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE demand_forecasts (
  forecast_id CHAR(36) PRIMARY KEY,
  sku_id VARCHAR(64) NOT NULL,
  shop_id VARCHAR(64) NOT NULL,
  forecast_date DATE NOT NULL,
  horizon_day TINYINT UNSIGNED NOT NULL,
  pred_p50 INT UNSIGNED NOT NULL,
  pred_p90 INT UNSIGNED NOT NULL,
  model_used VARCHAR(32) NOT NULL,
  model_version VARCHAR(50) NOT NULL,
  generated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  UNIQUE KEY uq_sku_forecast_date (sku_id, forecast_date),
  KEY idx_df_shop_date (shop_id, forecast_date)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE replenishment_alerts (
  alert_id CHAR(36) PRIMARY KEY,
  sku_id VARCHAR(64) NOT NULL,
  shop_id VARCHAR(64) NOT NULL,
  risk_level VARCHAR(32) NOT NULL,
  current_available INT UNSIGNED NOT NULL,
  days_of_supply DECIMAL(6,1) NOT NULL,
  safety_stock INT UNSIGNED NOT NULL,
  reorder_point INT UNSIGNED NOT NULL,
  suggested_order_qty INT UNSIGNED NOT NULL,
  reason_text VARCHAR(500) NOT NULL,
  status VARCHAR(24) NOT NULL DEFAULT 'OPEN',
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
  KEY idx_alert_shop_risk_status (shop_id, risk_level, status),
  KEY idx_alert_sku_status (sku_id, status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE forecast_model_registry (
  model_id CHAR(36) PRIMARY KEY,
  model_name VARCHAR(100) NOT NULL,
  version VARCHAR(50) NOT NULL,
  quantile_type VARCHAR(16) NOT NULL,
  artifact_uri VARCHAR(512) NOT NULL,
  wape_val DECIMAL(6,4) NOT NULL,
  coverage_p90_val DECIMAL(6,4) NULL,
  status VARCHAR(24) NOT NULL DEFAULT 'STAGING',
  trained_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  UNIQUE KEY uq_fmr_name_ver_q (model_name, version, quantile_type),
  KEY idx_fmr_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE forecast_accuracy_daily (
  eval_date DATE NOT NULL,
  shop_id VARCHAR(64) NOT NULL,
  model_version VARCHAR(50) NOT NULL,
  total_actual_qty INT UNSIGNED NOT NULL DEFAULT 0,
  total_pred_p50 INT UNSIGNED NOT NULL DEFAULT 0,
  wape DECIMAL(6,4) NOT NULL DEFAULT 0.0000,
  mae DECIMAL(8,2) NOT NULL DEFAULT 0.00,
  coverage_p90_rate DECIMAL(6,4) NOT NULL DEFAULT 0.0000,
  PRIMARY KEY (eval_date, shop_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE outbox_events (
  event_id CHAR(36) PRIMARY KEY,
  aggregate_id VARCHAR(64) NOT NULL,
  event_type VARCHAR(64) NOT NULL,
  payload_json JSON NOT NULL,
  status VARCHAR(24) NOT NULL DEFAULT 'PENDING',
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  published_at DATETIME(3) NULL,
  KEY idx_fc_outbox_status (status, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 3.2 Tầng 2 — Redis 7.x (Real-time Velocity & Cache)

| Key Pattern | Kiểu dữ liệu | TTL | Mục đích |
|---|---|---|---|
| `fc:vel:{sku_id}:{YYYYMMDDHH}` | `String` (int counter) | 48 giờ | Đếm số lượng bán theo từng giờ để phát hiện đột biến 6 giờ gần nhất. |
| `fc:vel:baseline:{sku_id}:{dow}:{hour}` | `List` (8 tuần gần nhất) | 60 ngày | Lưu lịch sử cùng khung giờ các tuần trước để lấy mức trung vị đối chiếu đột biến. |
| `fc:dashboard:{shop_id}` | `String` (JSON) | 5 phút | Cache kết quả tóm tắt dashboard cho `apps/seller`. |
| `fc:dedup:evt:{event_id}` | `String` | 24 giờ | Khử trùng sự kiện Kafka (consumer idempotency). |

### 3.3 Tầng 3 — Offline Time-Series Store (Parquet trên MinIO/S3)

- Phân vùng theo tháng `s3://taca-forecast/daily_sku_demand/month=YYYY-MM/*.parquet`.
- Cột chính: `demand_date`, `sku_id`, `shop_id`, `category_id`, `sold_qty`, `in_stock_ratio` (`0.0..1.0`), `avg_price_vnd`, `discount_pct`, `is_weekend`, `is_payday_or_double_day`.

## 4. Index

- MySQL: `idx_cfg_shop`, `uq_sku_forecast_date`, `idx_alert_shop_risk_status`, `idx_fmr_status`, `idx_fc_outbox_status`.

## 5. Enum và rules

- `risk_level`: `STOCKOUT_CRITICAL` (`DoS < lead_time_days`) | `REORDER_SOON` (`available + on_order <= ROP`) | `HEALTHY` | `OVERSTOCK_SLOW_MOVING` (`DoS > 60` ngày).
- `replenishment_alerts.status`: `OPEN` | `ACKNOWLEDGED` | `ORDERED` | `RESOLVED`.
- `model_used`: `LIGHTGBM_QUANTILE` | `CROSTON_SBA` | `CATEGORY_BASELINE`.

## 6. Migration và seed

- `V001__init_forecast_tables.sql`: tạo 6 bảng MySQL trên.
- `scripts/seed_demo_skus.py`: tạo 30 SKU mẫu kèm lịch sử bán 60 ngày cho môi trường Dev.

## 7. Giả định & câu hỏi mở

1. Nếu một SKU mới có mặt lần đầu qua `product.events.v1` hoặc `inventory.events.v1`, hệ thống tự động chèn dòng mặc định vào `sku_replenishment_configs` (`lead_time_days=5`, `review_period_days=7`, `moq=1`).
