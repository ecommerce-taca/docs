# API Spec — Inventory Forecast Service

> Nguồn: `inventory-forecast-docs/docs/{db,lld,test}/inventory-forecast.md`, `inventory-forecast-docs/docs/ml/forecasting-and-optimization.md` · Code: chưa có repo (`inventory-forecast-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — đặc tả đầy đủ cho team triển khai `inventory-forecast-service` (Python FastAPI + LightGBM Quantile ONNX + Kafka Workers).
> Base path: `/api/v1/inventory-forecast` (qua Kong API Gateway) · Health: `/health/live`, `/health/ready`

## 1. Quy ước API chung

| Mục | Quy định |
|---|---|
| Auth (Seller) | Bắt buộc JWT qua Kong Gateway với role `SELLER` hoặc `SELLER_STAFF`. Kong tiêm `X-User-ID`, `X-User-Roles`, `X-User-Permissions`, `X-User-Shop-Scope`. Service kiểm tra bắt buộc `shop_id == X-User-Shop-Scope` (multi-tenant isolation). |
| Auth (Admin) | Bắt buộc JWT với role `SUPER_ADMIN` hoặc `ADMIN` cho nhóm `/api/v1/admin/inventory-forecast/*`. |
| Request ID & Trace | `X-Request-ID` (UUID v4), W3C `traceparent` / `tracestate`. |
| Format & Naming | JSON `snake_case`, thời gian ISO-8601 UTC, số lượng là số nguyên không âm. |
| Envelope thành công | `{ "data": ..., "meta": { "request_id": "..." } }` (có phân trang thì thêm `page, size, total, total_pages`). |
| Envelope lỗi | `{ "error": { "code": "FORECAST_*", "message": "...", "details": {}, "trace_id": "..." } }` |
| Ranh giới dữ liệu | Service **không** mutate tồn kho thật trong `inventorydb`; mọi gợi ý nhập hàng là đề xuất cho Seller xác nhận. |

## 2. Danh sách endpoint

| # | Method + Path | Quyền | Mục đích | Trạng thái |
|---|---|---|---|---|
| 1 | `GET /api/v1/inventory-forecast/dashboard` | `SELLER`, `SELLER_STAFF` | Lấy 4 KPI sức khỏe kho gian hàng, độ chính xác `1 - WAPE` và top SKU cần chú ý. | ⏳ |
| 2 | `GET /api/v1/inventory-forecast/alerts` | `SELLER`, `SELLER_STAFF` | Danh sách SKU kèm mức rủi ro, `DoS`, `ROP`, `SOQ` và lý do cảnh báo (có lọc & phân trang). | ⏳ |
| 3 | `GET /api/v1/inventory-forecast/skus/{sku_id}` | `SELLER`, `SELLER_STAFF` | Chi tiết lịch sử bán 30 ngày + đường dự báo `P50/P90` (7/14/30 ngày) + thông số tối ưu kho. | ⏳ |
| 4 | `PUT /api/v1/inventory-forecast/skus/{sku_id}/config` | `SELLER`, `SELLER_STAFF` | Seller cập nhật `lead_time_days`, `review_period_days`, `moq`, `on_order_qty`, lịch khuyến mãi → tính lại ngay `ROP/SOQ`. | ⏳ |
| 5 | `POST /api/v1/inventory-forecast/alerts/{alert_id}/acknowledge` | `SELLER`, `SELLER_STAFF` | Xác nhận đã xem hoặc đã đặt nhập hàng (tự cộng số lượng vào `on_order_qty`). | ⏳ |
| 6 | `GET /api/v1/admin/inventory-forecast/models` | `SUPER_ADMIN` | Xem danh sách phiên bản mô hình ONNX, sai số `WAPE` và tỷ lệ bao phủ `P90`. | ⏳ |
| 7 | `POST /api/v1/admin/inventory-forecast/models/{model_id}/rollback` | `SUPER_ADMIN` | Quay lui phiên bản mô hình dự báo về bản ổn định trước đó. | ⏳ |
| 8 | `POST /api/v1/dev/inventory-forecast/time-travel/advance` | Dev-only (`ENABLE_DEV_SIMULATOR=true`) | Tua nhanh đồng hồ giả lập `+N` ngày, nạp đơn hàng mô phỏng và kích hoạt retrain kiểm thử. | ⏳ |
| 9 | `GET /health/live` | Internal / K8s | Liveness probe FastAPI. | ⏳ |
| 10 | `GET /health/ready` | Internal / K8s | Readiness probe (MySQL, Redis, ONNX models). | ⏳ |

## 3. Chi tiết endpoint

### 3.1 `GET /api/v1/inventory-forecast/dashboard`

**Response `200 OK`:**
```json
{
  "data": {
    "shop_id": "shop_42",
    "summary": {
      "stockout_critical_count": 4,
      "reorder_soon_count": 7,
      "healthy_count": 53,
      "overstock_slow_moving_count": 12
    },
    "accuracy_30d": {
      "wape": 0.126,
      "accuracy_pct": 87.4,
      "p90_coverage_pct": 90.2
    },
    "top_urgent_skus": [
      {
        "sku_id": "BGN-750",
        "sku_name": "Bình giữ nhiệt Inox 750ml",
        "current_available": 65,
        "days_of_supply": 6.2,
        "reorder_point": 68,
        "suggested_order_qty": 90,
        "risk_level": "REORDER_SOON",
        "reason_text": "Tốc độ bán 7 ngày tăng +12% kết hợp lịch giảm giá cuối tuần; tồn hiện tại 65 thấp hơn ngưỡng an toàn 68."
      }
    ]
  },
  "meta": {
    "request_id": "req_01JFXA12B3C4D5E6F7G8"
  }
}
```

### 3.2 `GET /api/v1/inventory-forecast/skus/{sku_id}?horizon=14`

**Query parameters:** `horizon` thuộc `7` | `14` | `30` (mặc định `14`).

**Response `200 OK`:**
```json
{
  "data": {
    "sku_id": "BGN-750",
    "shop_id": "shop_42",
    "model_used": "LIGHTGBM_QUANTILE",
    "current_available": 65,
    "on_order_qty": 0,
    "metrics": {
      "safety_stock": 18,
      "reorder_point": 68,
      "days_of_supply": 6.2,
      "suggested_order_qty": 90,
      "risk_level": "REORDER_SOON"
    },
    "config": {
      "lead_time_days": 5,
      "review_period_days": 7,
      "moq": 10,
      "planned_promo_dates": ["2026-12-26", "2026-12-27"]
    },
    "history_30d": [
      { "date": "2026-12-18", "actual_qty": 10, "in_stock_ratio": 1.0 }
    ],
    "forecast": [
      { "date": "2026-12-20", "pred_p50": 10, "pred_p90": 13 },
      { "date": "2026-12-21", "pred_p50": 11, "pred_p90": 15 }
    ],
    "reason_text": "Tốc độ bán 7 ngày tăng +12% kết hợp lịch giảm giá cuối tuần; nên nhập 90 sản phẩm (9 thùng)."
  },
  "meta": {
    "request_id": "req_01JFXA99Z8Y7X6W5V4U3"
  }
}
```

### 3.3 `PUT /api/v1/inventory-forecast/skus/{sku_id}/config`

**Request body:**
```json
{
  "lead_time_days": 5,
  "review_period_days": 7,
  "moq": 10,
  "on_order_qty": 0,
  "planned_promo_dates": ["2026-12-26", "2026-12-27"],
  "planned_discount_pct": 15
}
```

**Response `200 OK`:** trả về cấu hình mới kèm `metrics` (`safety_stock`, `reorder_point`, `days_of_supply`, `suggested_order_qty`, `risk_level`) vừa tính lại tức thì.

### 3.4 `POST /api/v1/inventory-forecast/alerts/{alert_id}/acknowledge`

**Request body:**
```json
{
  "action": "ORDERED",
  "ordered_qty": 90,
  "note": "Đã đặt 9 thùng từ NCC Minh Phát"
}
```

## 4. Mã lỗi chung

| Mã | HTTP | Ý nghĩa | Trạng thái |
|---|---|---|---|
| `FORECAST_INVALID_HORIZON` | 400 | `horizon` không thuộc `7`, `14`, `30`. | ⏳ |
| `FORECAST_INVALID_CONFIG` | 400 | `lead_time_days` ngoài `[1, 90]`, `moq < 1` hoặc `on_order_qty < 0`. | ⏳ |
| `FORECAST_UNAUTHENTICATED` | 401 | Thiếu JWT hợp lệ từ Kong Gateway. | ⏳ |
| `FORECAST_FORBIDDEN` | 403 | `shop_id` của SKU không khớp `X-User-Shop-Scope` hoặc thiếu quyền Admin. | ⏳ |
| `FORECAST_SKU_NOT_FOUND` | 404 | Không tìm thấy SKU trong gian hàng. | ⏳ |
| `FORECAST_ALERT_NOT_FOUND` | 404 | Không tìm thấy `alert_id`. | ⏳ |
| `FORECAST_MODEL_NOT_FOUND` | 404 | Không tìm thấy `model_id` trong `forecast_model_registry`. | ⏳ |
| `FORECAST_INTERNAL_ERROR` | 500 | Lỗi hệ thống không xác định (kèm `trace_id`). | ⏳ |

## 5. Giả định & câu hỏi mở

1. `POST /api/v1/dev/inventory-forecast/time-travel/advance` chỉ được đăng ký khi `ENABLE_DEV_SIMULATOR=true`; tuyệt đối tắt trên staging/production.
2. Khi Seller bấm `action=ORDERED`, hệ thống cộng `ordered_qty` vào `on_order_qty`. Khi hàng thực tế nhập kho qua `inventory-services` (`stock_movements` tăng nhập kho), Seller hoặc event đồng bộ sẽ trừ lại `on_order_qty`.
