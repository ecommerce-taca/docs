# LLD — Recommendation Service

> Nguồn: `recommendation-docs/docs/{api,db,test}/recommendation.md`, `recommendation-docs/docs/ml/training-and-algorithms.md` · Code: chưa có repo (`recommendation-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — thiết kế chi tiết luồng xử lý, cấu trúc mã nguồn, cấu hình và Kafka event cho team triển khai.
> Tech stack: Python 3.12 · FastAPI · ONNX Runtime · LightGBM · Sentence-Transformers (MiniLM 384d) · Redis · Elasticsearch 8.x · MySQL 8.4 · aiokafka

## 1. Phạm vi

`recommendation-service` đảm nhiệm 4 trách nhiệm chính:
1. **Online Serving API**: Phục vụ danh sách sản phẩm cá nhân hoá cho `HOME`, `PDP`, `CART` qua 4-Stage Pipeline.
2. **Telemetry & Identity Stitching**: Tiếp nhận hành vi người dùng thời gian thực, cập nhật Redis session tức thì, hợp nhất phiên ẩn danh khi đăng nhập và đẩy sự kiện vào Kafka.
3. **Kafka Consumers & Sync Workers**: Lắng nghe sự kiện từ Catalog, Inventory, Order, Rating để đồng bộ vector Elasticsearch, Redis Stock Bitmap, ma trận Co-occurrence và tham số Bandit.
4. **Automated Training Worker & A/B Gate**: Tự động trích xuất dữ liệu Sliding Window, huấn luyện lại LightGBM trên server, xuất ONNX INT8, chạy kiểm định ngoại tuyến và kích hoạt A/B Canary.

## 2. Cấu trúc bên trong (Đề xuất cho repo `recommendation-service`)

```text
recommendation-service/
├── app/
│   ├── main.py                      # FastAPI entrypoint, lifespan (nạp ONNX, kết nối Redis/ES/MySQL)
│   ├── config.py                    # Pydantic BaseSettings đọc biến môi trường
│   ├── api/
│   │   ├── v1/
│   │   │   ├── recommendations.py   # GET /api/v1/recommendations
│   │   │   ├── telemetry.py         # POST /telemetry/events & /telemetry/identity/stitch
│   │   │   └── admin.py             # Models, Experiments, Policies Admin API
│   │   ├── health.py                # GET /health/live, /health/ready
│   │   └── deps.py                  # Đọc headers Kong (X-User-ID, X-Device-ID, X-Request-ID)
│   ├── pipeline/
│   │   ├── orchestrator.py          # Điều phối 4-Stage Online Pipeline + Circuit Breaker
│   │   ├── retrieval.py             # Stage 1: ES kNN HNSW + Redis Co-occurrence + Trending
│   │   ├── filter.py                # Stage 2: Redis Stock Bitmap + Bought/Cart exclusion
│   │   ├── ranker.py                # Stage 3: 16-feature builder + ONNX Runtime batch inference
│   │   └── decision.py              # Stage 4: EV, Diversity Cap, Thompson Sampling Bandit, Uplift
│   ├── ml/
│   │   ├── model_loader.py          # Tải từ MinIO/S3, hot-swap ONNX session an toàn theo lock
│   │   ├── embedder.py              # Sentence-Transformers MiniLM (384d)
│   │   ├── features.py              # Định nghĩa chuẩn 16 đặc trưng (dùng chung Online & Offline)
│   │   └── ab_router.py             # Consistent Hashing theo actor_id + Bayesian/SPRT evaluator
│   ├── storage/
│   │   ├── redis_repo.py            # Pipeline GET, Bitmap GETBIT/SETBIT, Session List
│   │   ├── es_repo.py               # kNN query builder & upsert document
│   │   ├── mysql_repo.py            # SQLAlchemy async cho Control-Plane
│   │   └── lakehouse_repo.py        # Ghi/đọc Parquet trên MinIO/S3 hoặc ClickHouse
│   └── workers/
│       ├── catalog_consumer.py      # Consume product.events.v1 -> Embed -> Upsert ES
│       ├── inventory_consumer.py    # Consume inventory.events.v1 -> SETBIT Redis Stock Bitmap
│       ├── order_consumer.py        # Consume order.events.v1 -> Co-occur, Bought Set, Bandit alpha
│       ├── clickstream_sink.py      # Consume clickstream.events.v1 -> Ghi Lakehouse Parquet
│       └── trainer_worker.py        # Scheduled Job huấn luyện LightGBM -> ONNX -> model_registry
├── migrations/                      # SQL migrations (V001, V002)
├── scripts/
│   ├── init_es_index.py             # Khởi tạo index taca_rec_items_v1
│   └── time_travel_simulator.py     # Mô phỏng tua nhanh 30 ngày ở môi trường Dev
└── tests/
```

## 3. Luồng xử lý

### 3.1 Online Serving Pipeline (4 giai đoạn)

1. **Feature Fetch (1 lượt Redis Pipeline GET)**: Lấy đồng thời `user_profile`, `session_clicks` (20 SKU gần nhất), `user_bought`, `policy` và xác định nhánh thử nghiệm A/B (`ab_bucket(actor_id)`).
2. **Stage 1 — Multi-Channel Retrieval (chạy song song `asyncio.gather`)**:
   - *Kênh ES kNN HNSW*: Tính vector trung bình có trọng số suy giảm theo thời gian từ `session_clicks` (hoặc vector của `seed_sku` ở PDP) → truy vấn Top 150 ứng viên từ `taca_rec_items_v1` (pre-filter `status=ACTIVE`, `in_stock=true`).
   - *Kênh Co-occurrence*: Lấy Top 100 ứng viên mua cùng/xem cùng từ `rec:cooccur:{sku_id}`.
   - *Kênh Trending*: Lấy Top 50 sản phẩm thịnh hành từ `rec:trending:{scope}` (bảo đảm đủ ứng viên cho Cold-start).
   - Hợp nhất và khử trùng thành tối đa ~300 ứng viên.
3. **Stage 2 — Real-Time Stock & Rule Filter**:
   - Kiểm tra đồng loạt `GETBIT rec:stock:bitmap {bit_offset}` bằng Redis Pipeline; loại toàn bộ SKU có bit `0`.
   - Loại SKU đang có trong `cart_skus`, `seed_sku` (ở PDP) và `rec:user:bought:{user_id}`.
   - Còn lại `K ≈ 150–200` ứng viên hợp lệ.
4. **Stage 3 — AI Ranker (LightGBM ONNX INT8)**:
   - Lấy đặc trưng từng SKU từ `rec:item:feat:{sku_id}` (Redis Pipeline), ghép 16 đặc trưng theo đúng thứ tự trong `app/ml/features.py`.
   - Gọi `onnxruntime.InferenceSession.run()` theo lô (1 batch ma trận `K × 16`) ngay trong tiến trình để tính `pCTR` và `pCVR`.
5. **Stage 4 — Decision Layer**:
   - Tính `EV = pCVR × item_price_vnd × weight`.
   - Áp dụng luật đa dạng từ `decision_policies` (`max_per_shop`, `max_per_category`).
   - Chèn khe khám phá **Contextual Bandit (Thompson Sampling)** theo tỷ lệ `bandit_explore_ratio` (mặc định 15% `HOME`, 5% `CART`).
   - Tính điểm Uplift Voucher (nếu bật) và gắn `reason_code` minh bạch cho từng item.
   - Phát sự kiện `recommendation.served` bất đồng bộ để đối chiếu chuyển đổi.

### 3.2 Circuit Breaker & Graceful Degradation

- Nếu Elasticsearch lỗi hoặc vượt timeout (`ES_TIMEOUT_MS`), nhánh kNN bị ngắt mạch (circuit breaker mở trong 30 giây); pipeline tự động phục vụ bằng nhánh dự phòng **Redis Co-occurrence + Trending** và trả `fallback_used: true`.
- Nếu tệp ONNX chưa sẵn sàng hoặc lỗi suy luận, hệ thống tự động xếp hạng dự phòng theo điểm Retrieval + Rating + Trending, không trả HTTP 500 cho người mua.

### 3.3 Identity Stitching (Hợp nhất danh tính khi đăng nhập)

1. Khách vãng lai tương tác bằng `X-Device-ID` → dữ liệu phiên lưu tại `rec:session:anon:{device_id}`.
2. Ngay khi khách đăng nhập thành công trên `web-service`, frontend gọi `POST /api/v1/telemetry/identity/stitch`.
3. Service đọc danh sách SKU từ `rec:session:anon:{device_id}`, gộp (prepend + dedup + cắt tối đa 20 phần tử) vào `rec:session:user:{user_id}`, sau đó xoá key tạm và trả về số phần tử đã gộp.

## 4. Hằng số & cấu hình

| Tên | Giá trị mặc định | Biến môi trường | Ghi chú |
|---|---|---|---|
| Cổng dịch vụ | `8088` | `PORT` | Cổng HTTP FastAPI. |
| Kết nối Redis | `redis://localhost:6379/0` | `REDIS_URL` | Online Feature Store & Stock Bitmap. |
| Kết nối Elasticsearch | `http://localhost:9200` | `ES_URL` | Cụm ES chứa `taca_rec_items_v1`. |
| Timeout truy vấn ES | `150` (ms) | `ES_TIMEOUT_MS` | Vượt ngưỡng sẽ kích hoạt Circuit Breaker fallback. |
| Kết nối MySQL | `mysql+aiomysql://...` | `MYSQL_DSN` | Control-Plane DB. |
| Kafka Bootstrap | `localhost:9092` | `KAFKA_BROKERS` | Cụm Kafka dùng chung với TACA. |
| Kho lưu trữ model | `http://minio:9000` | `S3_ENDPOINT_URL` | Lưu tệp `.onnx` và dữ liệu Parquet. |
| Mô hình Embedding | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | `EMBEDDING_MODEL_NAME` | Vector 384 chiều, chạy được trên CPU. |
| Cửa sổ huấn luyện | `30` (ngày) | `TRAINING_WINDOW_DAYS` | Sliding Window 30–45 ngày cho Training Worker. |
| Đồng hồ giả lập Dev | `""` (tắt) | `SIMULATED_CLOCK_ISO` | Chỉ bật ở môi trường Dev khi chạy Time-Travel Simulation. |

## 5. Enum & trạng thái

- `Placement`: `HOME`, `PDP`, `CART`
- `ReasonCode`:
  - `SIMILAR_RECENT_VIEW` ("Tương tự sản phẩm bạn vừa xem")
  - `FREQUENTLY_BOUGHT_TOGETHER` ("Thường được mua cùng")
  - `BUDGET_MATCH` ("Phù hợp ngân sách của bạn")
  - `TRENDING_NOW` ("Đang được quan tâm nhiều")
  - `NEW_DISCOVERY` ("Sản phẩm mới nổi bật")
- `ModelStatus`: `STAGING`, `CANARY`, `ACTIVE`, `ARCHIVED`, `ROLLED_BACK`

## 6. Event phát ra / lắng nghe

### 6.1 Event lắng nghe (Consume)

| Kafka Topic | Producer | Cách đọc Event ID & Xử lý |
|---|---|---|
| `product.events.v1` | `Product-Catalog-Service` (Debezium CDC) | Đọc `event_id` từ Kafka header `id` và `aggregate_id` từ message key. Khi tạo/sửa sản phẩm → mã hoá vector MiniLM 384d → upsert `taca_rec_items_v1`. |
| `inventory.events.v1` | `inventory-services` | Đọc `event_type` & `event_id` từ Kafka headers; payload snake_case (`inventory.stock_snapshot.updated`). Nếu `available_qty <= 0` → `SETBIT rec:stock:bitmap offset 0`, ngược lại `1`. |
| `order.events.v1` | `order-service` | Khi `order.created` / `order.completed` → cập nhật `rec:user:bought`, cộng điểm `rec:cooccur`, tăng `alpha` của Bandit và ghi nhãn chuyển đổi vào Lakehouse. |
| `rating.events.v1` | `rating-comment-service` | Cập nhật `item_rating_avg` vào `rec:item:feat:{sku_id}` và ES. |
| `user.events.v1` | `user-auth-service` | Khởi tạo hồ sơ người dùng mới khi có `user.registered`. |

### 6.2 Event phát ra (Produce)

| Kafka Topic | Event Type | Nội dung & Mục đích |
|---|---|---|
| `clickstream.events.v1` | `telemetry.interaction.recorded` | Nhật ký impression/click/view/dwell/add_to_cart từ `POST /telemetry/events` để đổ vào Lakehouse. |
| `recommendation.events.v1` | `recommendation.served`, `recommendation.model.promoted` | Ghi nhận lịch sử phân phối gợi ý (kèm `request_id`, `variant`, `model_version`) và sự kiện thăng hạng mô hình (qua bảng `outbox_events`). |
| `recommendation.events.dlq.v1` | `*` | Dead Letter Queue chứa bản ghi lỗi định dạng hoặc lỗi xử lý sau 3 lần retry (kèm `error_reason`, `original_topic`). |

## 7. Mã lỗi

Đồng bộ 100% với bảng mã lỗi `RECOMMENDATION_*` tại `api/recommendation.md` §4.

## 8. Giả định & câu hỏi mở

1. `inventory-services` cần bật phát sự kiện `inventory.stock_snapshot.updated` (đã có khung sẵn trong repo `inventory-services`) lên topic `inventory.events.v1`.
2. Training Worker mặc định dùng chung tập đặc trưng `app/ml/features.py` với Online Serving để loại bỏ hoàn toàn sai lệch đặc trưng (Training-Serving Skew).
