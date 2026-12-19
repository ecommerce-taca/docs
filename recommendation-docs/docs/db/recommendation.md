# Database — Recommendation Service

> Nguồn: `recommendation-docs/docs/{api,lld,test}/recommendation.md` · Code: chưa có repo (`recommendation-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — thiết kế kiến trúc lưu trữ 4 tầng chuyên biệt (Redis + Elasticsearch + MySQL 8.4 + ClickHouse/Parquet).
> Engine/DB: Redis 7.x · Elasticsearch 8.x · MySQL 8.4 (InnoDB, `utf8mb4`) · ClickHouse + MinIO/S3 (Parquet)

## 1. Quy ước chung

- Tách biệt hoàn toàn **tầng phục vụ trực tuyến (Online Serving)** dùng Redis + Elasticsearch với **tầng quản trị (Control-Plane)** dùng MySQL 8.4 và **tầng phân tích/huấn luyện (Offline Lakehouse)** dùng ClickHouse + Parquet.
- Mọi timestamp lưu theo UTC (`DATETIME(3)` trong MySQL, ISO-8601 UTC trong JSON/ES/ClickHouse).
- Khóa chính MySQL dùng `CHAR(36)` UUID v4 hoặc `BIGINT UNSIGNED AUTO_INCREMENT` cho bảng ánh xạ bit tồn kho.

## 2. Quan hệ (Control-Plane MySQL 8.4)

```mermaid
erDiagram
    model_registry ||--o{ experiments : "control_model_id"
    model_registry ||--o{ experiments : "treatment_model_id"
    experiments ||--o{ experiment_metrics_daily : "has_daily_metrics"

    model_registry {
        char_36 model_id PK
        varchar_100 model_name
        varchar_50 version
        varchar_32 placement
        varchar_32 framework
        varchar_512 artifact_uri
        json metrics_json
        varchar_24 status
        datetime created_at
    }

    experiments {
        char_36 experiment_id PK
        varchar_120 name
        varchar_32 placement
        char_36 control_model_id FK
        char_36 treatment_model_id FK
        tinyint traffic_split_pct
        varchar_24 status
        datetime start_at
        datetime end_at
    }

    experiment_metrics_daily {
        date metric_date PK
        char_36 experiment_id PK
        varchar_16 variant PK
        bigint impressions
        bigint clicks
        bigint add_to_carts
        bigint orders
        bigint gmv_vnd
        decimal error_rate
    }

    decision_policies {
        varchar_32 placement PK
        tinyint max_per_shop
        tinyint max_per_category
        decimal bandit_explore_ratio
        int min_stock_threshold
        boolean enable_uplift_voucher
        varchar_64 updated_by
        datetime updated_at
    }

    sku_bit_mapping {
        bigint bit_offset PK
        varchar_64 sku_id UK
        datetime created_at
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

## 3. Chi tiết bảng & kho lưu trữ 4 tầng

### 3.1 Tầng 1 — Redis 7.x (Online Feature Store & Stock Mask)

| Key Pattern | Kiểu dữ liệu | TTL | Nội dung & Mục đích |
|---|---|---|---|
| `rec:stock:bitmap` | `Bitmap` | Không TTL | 1 bit/SKU theo `sku_bit_mapping.bit_offset` (`1` = còn hàng, `0` = hết hàng). Kiểm tra tồn kho `O(1)`. |
| `rec:sku:bit:{sku_id}` | `String` (int) | 30 ngày (LRU) | Ánh xạ nhanh `sku_id -> bit_offset`. |
| `rec:session:{actor_id}` | `List` (max 20) | 7 ngày | 20 SKU vừa xem gần nhất (kèm `category_id`, `price`, `ts`) phục vụ cá nhân hoá tức thì trong phiên. |
| `rec:user:profile:{user_id}` | `Hash` | 30 ngày | Đặc trưng dài hạn: `avg_order_value`, `price_sensitivity`, `total_orders_90d`, `top_categories_json`. |
| `rec:user:bought:{user_id}` | `Set` | 30 ngày | Danh sách SKU user vừa mua gần đây để loại trừ khỏi gợi ý trùng lặp. |
| `rec:item:feat:{sku_id}` | `Hash` | 14 ngày (LRU) | Hot-Set Caching cho SKU đang hoạt động: `price_vnd`, `discount_pct`, `rating_avg`, `ctr_7d`, `cvr_7d`, `shop_id`, `category_id`. |
| `rec:cooccur:{sku_id}` | `ZSet` (top 50) | 14 ngày | Điểm đồng xuất hiện (mua cùng / xem cùng) cho kênh Co-occurrence (PDP & Cart). |
| `rec:trending:{scope}` | `ZSet` (top 200) | 1 giờ | Top sản phẩm thịnh hành theo `global` hoặc `cat:{category_id}` (Cold-start & Circuit Breaker fallback). |
| `rec:bandit:arm:{sku_id}` | `Hash` | 30 ngày | Tham số `alpha` (số chuyển đổi + 1) và `beta` (số bỏ qua + 1) cho Thompson Sampling `Beta(α, β)`. |
| `rec:dedup:evt:{event_id}` | `String` | 24 giờ | Khử trùng sự kiện telemetry và Kafka consumer idempotency. |
| `rec:policy:{placement}` | `String` (JSON) | 5 phút | Cache bảng `decision_policies` từ MySQL. |

### 3.2 Tầng 2 — Elasticsearch 8.x (Vector Search Index `taca_rec_items_v1`)

```json
{
  "mappings": {
    "properties": {
      "sku_id": { "type": "keyword" },
      "product_id": { "type": "keyword" },
      "shop_id": { "type": "keyword" },
      "category_id": { "type": "keyword" },
      "title": { "type": "text" },
      "price_vnd": { "type": "long" },
      "rating_avg": { "type": "float" },
      "status": { "type": "keyword" },
      "in_stock": { "type": "boolean" },
      "embedding": {
        "type": "dense_vector",
        "dims": 384,
        "index": true,
        "similarity": "cosine",
        "index_options": {
          "type": "hnsw",
          "m": 16,
          "ef_construction": 100
        }
      },
      "updated_at": { "type": "date" }
    }
  }
}
```

### 3.3 Tầng 3 — MySQL 8.4 (Control-Plane DDL)

```sql
CREATE TABLE model_registry (
  model_id CHAR(36) PRIMARY KEY,
  model_name VARCHAR(100) NOT NULL,
  version VARCHAR(50) NOT NULL,
  placement VARCHAR(32) NOT NULL,
  framework VARCHAR(32) NOT NULL DEFAULT 'LIGHTGBM_ONNX',
  artifact_uri VARCHAR(512) NOT NULL,
  metrics_json JSON NOT NULL,
  status VARCHAR(24) NOT NULL DEFAULT 'STAGING',
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  UNIQUE KEY uq_model_name_version (model_name, version),
  KEY idx_model_placement_status (placement, status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE experiments (
  experiment_id CHAR(36) PRIMARY KEY,
  name VARCHAR(120) NOT NULL,
  placement VARCHAR(32) NOT NULL,
  control_model_id CHAR(36) NOT NULL,
  treatment_model_id CHAR(36) NOT NULL,
  traffic_split_pct TINYINT UNSIGNED NOT NULL DEFAULT 10,
  status VARCHAR(24) NOT NULL DEFAULT 'DRAFT',
  start_at DATETIME(3) NULL,
  end_at DATETIME(3) NULL,
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  CONSTRAINT fk_exp_control FOREIGN KEY (control_model_id) REFERENCES model_registry(model_id),
  CONSTRAINT fk_exp_treatment FOREIGN KEY (treatment_model_id) REFERENCES model_registry(model_id),
  KEY idx_exp_placement_status (placement, status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE experiment_metrics_daily (
  metric_date DATE NOT NULL,
  experiment_id CHAR(36) NOT NULL,
  variant VARCHAR(16) NOT NULL,
  impressions BIGINT UNSIGNED NOT NULL DEFAULT 0,
  clicks BIGINT UNSIGNED NOT NULL DEFAULT 0,
  add_to_carts BIGINT UNSIGNED NOT NULL DEFAULT 0,
  orders BIGINT UNSIGNED NOT NULL DEFAULT 0,
  gmv_vnd BIGINT UNSIGNED NOT NULL DEFAULT 0,
  error_rate DECIMAL(6,4) NOT NULL DEFAULT 0.0000,
  updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3),
  PRIMARY KEY (metric_date, experiment_id, variant),
  CONSTRAINT fk_emd_exp FOREIGN KEY (experiment_id) REFERENCES experiments(experiment_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE decision_policies (
  placement VARCHAR(32) PRIMARY KEY,
  max_per_shop TINYINT UNSIGNED NOT NULL DEFAULT 2,
  max_per_category TINYINT UNSIGNED NOT NULL DEFAULT 4,
  bandit_explore_ratio DECIMAL(4,3) NOT NULL DEFAULT 0.150,
  min_stock_threshold INT UNSIGNED NOT NULL DEFAULT 1,
  enable_uplift_voucher BOOLEAN NOT NULL DEFAULT TRUE,
  updated_by VARCHAR(64) NOT NULL,
  updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3) ON UPDATE CURRENT_TIMESTAMP(3)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE sku_bit_mapping (
  bit_offset BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  sku_id VARCHAR(64) NOT NULL,
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  UNIQUE KEY uq_sku_id (sku_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE outbox_events (
  event_id CHAR(36) PRIMARY KEY,
  aggregate_id VARCHAR(64) NOT NULL,
  event_type VARCHAR(64) NOT NULL,
  payload_json JSON NOT NULL,
  status VARCHAR(24) NOT NULL DEFAULT 'PENDING',
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  published_at DATETIME(3) NULL,
  KEY idx_outbox_status_created (status, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 3.4 Tầng 4 — Offline Data Lakehouse (ClickHouse + MinIO/S3 Parquet)

- **Bảng `rec_clickstream_events`** (phân vùng theo `toYYYYMM(occurred_at)`, sort key `(placement, actor_id, occurred_at)`): lưu toàn bộ sự kiện từ `clickstream.events.v1` và `recommendation.events.v1`.
- **Bảng `rec_order_conversions`**: lưu nhãn chuyển đổi thật từ `order.events.v1` (gồm `order_id`, `user_id`, `sku_id`, `price_vnd`, `voucher_applied`, `order_status`, `occurred_at`) để join theo `request_id` / cửa sổ thời gian 24h tạo tập huấn luyện Parquet (Sliding Window 30–45 ngày).

## 4. Index

- MySQL: `idx_model_placement_status`, `idx_exp_placement_status`, `uq_sku_id`, `idx_outbox_status_created`.
- Elasticsearch: HNSW index trên field `embedding` (`m=16`, `ef_construction=100`, `cosine`) kết hợp keyword index trên `status`, `category_id`, `shop_id`, `in_stock` cho pre-filter.
- Redis: Cấu hình `maxmemory-policy volatile-lru` để tự động giải phóng key đặc trưng sản phẩm ít truy cập (có TTL), tuyệt đối không đặt TTL cho `rec:stock:bitmap`.

## 5. Enum và rules

- `model_registry.status`: `STAGING` | `CANARY` | `ACTIVE` | `ARCHIVED` | `ROLLED_BACK`
- `experiments.status`: `DRAFT` | `RUNNING` | `PAUSED` | `COMPLETED` | `ROLLED_BACK`
- `placement`: `HOME` | `PDP` | `CART`
- Ràng buộc nghiệp vụ: Tại mỗi thời điểm chỉ tối đa **1** `model_registry` ở trạng thái `ACTIVE` và tối đa **1** `experiments` ở trạng thái `RUNNING` cho mỗi `placement`.

## 6. Migration và seed

- **Alembic (Python) / Flyway**:
  - `V001__init_control_plane_tables.sql`: tạo 6 bảng MySQL ở §3.3.
  - `V002__seed_default_policies.sql`: seed 3 dòng mặc định vào `decision_policies`:
    - `HOME`: `max_per_shop=2`, `max_per_category=4`, `bandit_explore_ratio=0.150`
    - `PDP`: `max_per_shop=3`, `max_per_category=6`, `bandit_explore_ratio=0.050`
    - `CART`: `max_per_shop=3`, `max_per_category=4`, `bandit_explore_ratio=0.050`
- **Elasticsearch init script**: `scripts/init_es_index.py` tạo index `taca_rec_items_v1` với alias `taca_rec_items_active`.

## 7. Giả định & câu hỏi mở

1. Giai đoạn đầu chưa cần cụm ClickHouse lớn: Training Worker có thể đọc trực tiếp file Parquet lưu trên MinIO/S3 bằng `duckdb` / `polars` rồi nâng lên ClickHouse khi lượng dữ liệu tăng.
