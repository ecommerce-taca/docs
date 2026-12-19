# API Spec — Recommendation Service

> Nguồn: `recommendation-docs/docs/{db,lld,test}/recommendation.md`, `recommendation-docs/docs/ml/training-and-algorithms.md` · Code: chưa có repo (`recommendation-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — đặc tả đầy đủ cho team triển khai `recommendation-service` (Python FastAPI + ONNX Runtime + Kafka Workers).
> Base path: `/api/v1` (qua Kong API Gateway) · Health: `/health/live`, `/health/ready`

## 1. Quy ước API chung

| Mục | Quy định |
|---|---|
| Auth (Public Buyer) | JWT **tuỳ chọn** qua Kong Gateway. Nếu đã đăng nhập, Kong tiêm `X-User-ID`, `X-User-Roles`, `X-User-Permissions`. Nếu là khách vãng lai (Guest), client gửi `X-Device-ID` (UUID v4 do `web-service` sinh và lưu cục bộ `taca_device_id`). |
| Auth (Admin) | Bắt buộc JWT với role `SUPER_ADMIN` hoặc `CATALOG_ADMIN` (Kong tiêm `X-User-Roles`). |
| Actor Resolution | `actor_id = "user:" + X-User-ID` nếu có `X-User-ID`; ngược lại `actor_id = "anon:" + X-Device-ID`. Nếu thiếu cả hai, fallback sang danh sách Trending công khai (không cá nhân hoá). |
| Request ID & Trace | `X-Request-ID` (UUID v4, tự sinh nếu thiếu), W3C `traceparent` / `tracestate`. |
| Format & Naming | JSON `snake_case`, thời gian ISO-8601 UTC. |
| Envelope thành công | `{ "data": ..., "meta": { "request_id": "...", "variant": "A|B" } }` |
| Envelope lỗi | `{ "error": { "code": "RECOMMENDATION_*", "message": "...", "details": {}, "trace_id": "..." } }` |
| Idempotency | `POST /api/v1/telemetry/events` khử trùng theo `events[].event_id` (UUID v4, cửa sổ 24h trong Redis). `POST /api/v1/telemetry/identity/stitch` lũy đẳng tự nhiên theo cặp `(user_id, device_id)`. |

## 2. Danh sách endpoint

| # | Method + Path | Quyền | Mục đích | Trạng thái |
|---|---|---|---|---|
| 1 | `GET /api/v1/recommendations` | Public (Optional JWT + `X-Device-ID`) | Lấy danh sách sản phẩm đề xuất cho `HOME`, `PDP`, hoặc `CART`. | ⏳ |
| 2 | `POST /api/v1/telemetry/events` | Public (Optional JWT + `X-Device-ID`) | Ghi nhận lô sự kiện hành vi (impression, click, view, dwell_time, add_to_cart). | ⏳ |
| 3 | `POST /api/v1/telemetry/identity/stitch` | Buyer (JWT + `X-Device-ID`) | Hợp nhất lịch sử phiên khách vãng lai vào hồ sơ user ngay sau khi đăng nhập. | ⏳ |
| 4 | `GET /api/v1/admin/recommendations/models` | Admin (`SUPER_ADMIN`, `CATALOG_ADMIN`) | Xem danh sách phiên bản mô hình ONNX trong `model_registry`. | ⏳ |
| 5 | `POST /api/v1/admin/recommendations/models/{model_id}/promote` | Admin (`SUPER_ADMIN`) | Thăng hạng thủ công một phiên bản mô hình lên `ACTIVE` (nạp nóng). | ⏳ |
| 6 | `POST /api/v1/admin/recommendations/models/{model_id}/rollback` | Admin (`SUPER_ADMIN`) | Quay lui tức thời về phiên bản mô hình ổn định trước đó. | ⏳ |
| 7 | `GET /api/v1/admin/recommendations/experiments` | Admin (`SUPER_ADMIN`, `CATALOG_ADMIN`) | Xem danh sách chiến dịch A/B testing và chỉ số KPI (`CTR`, `ATC`, `CVR`, `GMV`). | ⏳ |
| 8 | `POST /api/v1/admin/recommendations/experiments` | Admin (`SUPER_ADMIN`) | Tạo mới chiến dịch A/B testing giữa `control_model_id` và `treatment_model_id`. | ⏳ |
| 9 | `PATCH /api/v1/admin/recommendations/experiments/{experiment_id}` | Admin (`SUPER_ADMIN`) | Cập nhật tỷ lệ chia lưu lượng (`traffic_split_pct`) hoặc dừng chiến dịch A/B. | ⏳ |
| 10 | `GET /api/v1/admin/recommendations/policies` | Admin (`SUPER_ADMIN`, `CATALOG_ADMIN`) | Xem cấu hình luật kinh doanh Decision Layer theo từng `placement`. | ⏳ |
| 11 | `PUT /api/v1/admin/recommendations/policies/{placement}` | Admin (`SUPER_ADMIN`) | Cập nhật luật đa dạng (`max_per_shop`, `max_per_category`) và tỷ lệ khám phá Bandit. | ⏳ |
| 12 | `GET /health/live` | Internal / K8s | Liveness probe tiến trình FastAPI. | ⏳ |
| 13 | `GET /health/ready` | Internal / K8s | Readiness probe (kiểm tra Redis, Elasticsearch, MySQL và mô hình ONNX đã nạp). | ⏳ |

## 3. Chi tiết endpoint

### 3.1 `GET /api/v1/recommendations`

**Query parameters:**
- `placement` (bắt buộc): `HOME` | `PDP` | `CART`
- `seed_sku` (bắt buộc khi `placement=PDP`): mã SKU đang xem tại trang chi tiết sản phẩm.
- `cart_skus` (tuỳ chọn khi `placement=CART`): danh sách SKU hiện có trong giỏ hàng, phân tách bằng dấu phẩy (ví dụ `sku_101,sku_205`).
- `category_id` (tuỳ chọn): lọc theo danh mục cụ thể.
- `limit` (tuỳ chọn, mặc định `20`, tối đa `50`): số lượng sản phẩm trả về.
- `offset` (tuỳ chọn, mặc định `0`): hỗ trợ cuộn vô hạn trên `HOME`.

**Response `200 OK`:**
```json
{
  "data": {
    "placement": "HOME",
    "items": [
      {
        "sku_id": "sku_90124",
        "product_id": "prod_8812",
        "shop_id": "shop_42",
        "rank": 1,
        "score": 0.8742,
        "reason_code": "SIMILAR_RECENT_VIEW",
        "reason_label": "Tương tự sản phẩm bạn vừa xem",
        "source_channel": "ES_KNN",
        "voucher_hint": null
      },
      {
        "sku_id": "sku_77310",
        "product_id": "prod_5510",
        "shop_id": "shop_19",
        "rank": 2,
        "score": 0.7915,
        "reason_code": "BUDGET_MATCH",
        "reason_label": "Phù hợp ngân sách của bạn",
        "source_channel": "CO_OCCURRENCE",
        "voucher_hint": {
          "eligible": true,
          "uplift_score": 0.14
        }
      }
    ],
    "fallback_used": false
  },
  "meta": {
    "request_id": "req_01JFX9K2M8W3T4B7N2Q5",
    "experiment_id": "exp_home_lgbm_v2",
    "variant": "B",
    "model_version": "lgbm_home_v20261219"
  }
}
```

### 3.2 `POST /api/v1/telemetry/events`

**Request body:**
```json
{
  "events": [
    {
      "event_id": "550e8400-e29b-41d4-a716-446655440000",
      "event_type": "CLICK",
      "sku_id": "sku_90124",
      "product_id": "prod_8812",
      "category_id": "cat_running_shoes",
      "shop_id": "shop_42",
      "placement": "HOME",
      "request_id": "req_01JFX9K2M8W3T4B7N2Q5",
      "rank_position": 1,
      "dwell_time_sec": null,
      "occurred_at": "2026-12-19T12:15:30Z"
    }
  ]
}
```

**Giá trị hợp lệ của `event_type`:** `IMPRESSION`, `VIEW_PDP`, `CLICK`, `DWELL`, `ADD_TO_CART`, `SKIP`.
Tối đa `50` sự kiện mỗi batch request.

**Response `202 Accepted`:**
```json
{
  "data": {
    "accepted": 1,
    "deduplicated": 0
  },
  "meta": {
    "request_id": "req_01JFX9N0P1Q2R3S4T5U6"
  }
}
```

### 3.3 `POST /api/v1/telemetry/identity/stitch`

Gọi bởi `web-service` ngay sau khi người dùng đăng nhập thành công qua `user-auth-service`. Yêu cầu có cả `X-User-ID` (Kong tiêm từ JWT) và `X-Device-ID`.

**Request body:** rỗng `{}` (đọc danh tính từ headers).

**Response `200 OK`:**
```json
{
  "data": {
    "user_id": "usr_10492",
    "device_id": "dev_9a8b7c6d",
    "merged_session_items": 5,
    "status": "STITCHED"
  },
  "meta": {
    "request_id": "req_01JFX9P9Z1X2C3V4B5N6"
  }
}
```

### 3.4 `PUT /api/v1/admin/recommendations/policies/{placement}`

**Request body:**
```json
{
  "max_per_shop": 2,
  "max_per_category": 4,
  "bandit_explore_ratio": 0.15,
  "min_stock_threshold": 1,
  "enable_uplift_voucher": true
}
```

**Response `200 OK`:** trả về bản ghi policy đã cập nhật và làm mới cache Redis ngay lập tức.

## 4. Mã lỗi chung

| Mã | HTTP | Ý nghĩa | Trạng thái |
|---|---|---|---|
| `RECOMMENDATION_INVALID_PLACEMENT` | 400 | Giá trị `placement` không thuộc `HOME`, `PDP`, `CART`. | ⏳ |
| `RECOMMENDATION_MISSING_SEED_SKU` | 400 | Thiếu `seed_sku` khi gọi `placement=PDP`. | ⏳ |
| `RECOMMENDATION_INVALID_TELEMETRY_BATCH` | 400 | Batch rỗng, vượt quá 50 sự kiện hoặc sai schema Pydantic. | ⏳ |
| `RECOMMENDATION_STITCH_MISSING_IDENTITY` | 400 | Thiếu `X-User-ID` hoặc `X-Device-ID` khi gọi identity stitch. | ⏳ |
| `RECOMMENDATION_UNAUTHORIZED` | 401 | Truy cập Admin API hoặc Stitch API khi chưa xác thực JWT. | ⏳ |
| `RECOMMENDATION_FORBIDDEN` | 403 | Không có role `SUPER_ADMIN` / `CATALOG_ADMIN` cho Admin API. | ⏳ |
| `RECOMMENDATION_MODEL_NOT_FOUND` | 404 | Không tìm thấy `model_id` trong `model_registry`. | ⏳ |
| `RECOMMENDATION_EXPERIMENT_CONFLICT` | 409 | Đã tồn tại chiến dịch A/B đang `RUNNING` trên cùng `placement`. | ⏳ |
| `RECOMMENDATION_RATE_LIMITED` | 429 | Vượt ngưỡng rate-limit telemetry từ cùng thiết bị/IP. | ⏳ |
| `RECOMMENDATION_INTERNAL_ERROR` | 500 | Lỗi hệ thống không xác định (kèm `trace_id`). | ⏳ |

## 5. Giả định & câu hỏi mở

1. `api-gateway` (Kong 3.x) cần cấu hình plugin JWT chế độ **optional** cho `GET /api/v1/recommendations` và `POST /api/v1/telemetry/events` (nếu có Bearer token hợp lệ thì tiêm `X-User-ID`; nếu không có token thì vẫn cho qua kèm `X-Device-ID`).
2. `web-service` chịu trách nhiệm sinh `taca_device_id` (UUID v4) lưu ở `localStorage` / cookie `SameSite=Lax` và gửi trong header `X-Device-ID` ở mọi request gợi ý và telemetry.
