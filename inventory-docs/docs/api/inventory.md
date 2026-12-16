# API Spec — Inventory Service

> Nguồn: `docs/lld/inventory.md` · `docs/db/inventory.md` · Code source: `inventory-services` · Cập nhật: `2026-12-14`
> Trạng thái triển khai: Reservation create/commit/release/status, event deduplication và consumer xử lý `order.cancelled` có contract và kiểm thử liên quan MySQL/Kafka. Các API khác được đánh dấu trạng thái riêng trong danh sách endpoint.
> Base path: `/api/v1` (dự kiến; health ở `/health/*`) · Port `8080` · Internal REST cho Order/Product; seller/admin qua Gateway

## 1. Quy ước API chung

| Mục | Quy định |
|---|---|
| Auth | Internal: header `X-Internal-Service-Token` so constant-time với property `inventory.security.internal-token` (✅ `ActorContextFilter`); mTLS chưa có. Seller/admin: actor header + shop scope qua Gateway. `AuthorizationPolicy` (✅) có `requireAuthenticated`, `requireInternalService`, `requireSellerShopScope` (role `SELLER` + `X-User-Shop-Scope` bằng đúng shop), `requireAdminStepUp(permission)` (role `SUPER_ADMIN` hoặc `ADMIN` + permission — inventory-service#15); vi phạm → `401 INVENTORY_UNAUTHENTICATED` / `403 INVENTORY_FORBIDDEN`. |
| Request ID | `X-Request-ID` tối đa 64; Gateway/service tạo nếu internal job. |
| Trace | W3C `traceparent`/`tracestate` REST/Kafka; response/error có `trace_id` (do Gateway/service propagate, client không gửi). |
| Actor context | Đọc `X-User-ID`, `X-User-Roles`, `X-User-Permissions` (CSV), `X-User-Shop-Scope` (một giá trị) do Gateway inject (client không gửi được — Gateway strip). ✅ |
| Timestamp | ISO-8601 UTC; quantity integer. |
| Idempotency | `Idempotency-Key` bắt buộc reserve/commit/release/adjust; giữ 24h. |
| Atomicity | Mỗi command có transaction + optimistic lock; multi-SKU request all-or-nothing. |
| Response | `{data,meta:{request_id}}`; error chung `{error:{code,message,details,trace_id}}` (✅ `ApiResponse`, `ErrorEnvelope`; field null bị bỏ). |
| Pagination | `page` từ 1, `size` mặc định 20 tối đa 100; meta trả `request_id,page,size,total,total_pages`. |
| Log | JSON chuẩn auth-user/Gateway; không log token/full order/address/payment. |
| Accuracy | Không trả “đã giữ hàng” nếu transaction chưa commit; không partial success. |

## 2. Danh sách endpoint

| # | Method + path | Quyền | Mục đích | Trạng thái |
|---:|---|---|---|---|
| 1 | `GET /internal/inventory/availability` | Internal (`cart-service`, `checkout-service`) | Đọc availability, không reserve. | ⏳ |
| 2 | `POST /internal/inventory/reservations` | Internal (`checkout-service`) | Atomic reserve nhiều SKU. | ⏳ |
| 3 | `POST /internal/inventory/reservations/{reservationId}/commit` | Internal (`order-service`) | Commit reservation. | 🟡 Code có trên `inventory-services@develop`; chờ contract test Order↔Inventory |
| 4 | `POST /internal/inventory/reservations/{reservationId}/release` | Internal (`order-service`; `checkout-service` khi chưa tạo được đơn) | Release reservation. | 🟡 Code có trên `inventory-services@develop`; chờ contract test Order↔Inventory |
| 4a | `GET /internal/inventory/reservations/{reservationId}` | Internal (`order-service`) | Đối soát trạng thái thật sau timeout hoặc hết TTL. | 🟡 Đã triển khai; contract test Order↔Inventory cần được xác minh |
| 5 | `GET /seller/inventory` | Seller/staff | Xem stock shop. | ⏳ |
| 6 | `PATCH /seller/inventory/{skuId}/adjust` | Seller | Điều chỉnh available bằng delta. | ⏳ |
| 7 | `GET /admin/inventory/reconciliation` | Admin | Reconcile balance/ledger. | ⏳ |
| 8 | `GET /health/live` | Internal/ops | Liveness. | ✅ |
| 9 | `GET /health/ready` | Internal/ops | Readiness MySQL/Kafka. | ✅ |

Không có endpoint cho buyer tự sửa stock hoặc cho Product/Order cập nhật `qty_available` trực tiếp.

## 3. Chi tiết endpoint

### 3.1 `GET /internal/inventory/availability`

Query `sku_ids` tối đa 100. Response `200`:

```json
{"data":[{"sku_id":"sku-1","available_qty":7,"status":"ACTIVE","as_of":"2026-08-30T09:00:00Z"}],"meta":{"request_id":"01912fa0"}}
```

Read-only; quantity có thể thay đổi ngay sau response, caller không được dùng thay reserve.

### 3.2 `POST /internal/inventory/reservations`

Headers: `Idempotency-Key` bắt buộc. Request:

```json
{"order_intent_id":"intent-1","expires_at":"2026-08-30T09:15:00Z","items":[{"sku_id":"sku-1","quantity":2}]}
```

Response `201`:

```json
{"data":{"reservation_id":"reservation-1","status":"RESERVED","expires_at":"2026-08-30T09:15:00Z","items":[{"sku_id":"sku-1","quantity":2,"available_after":5}]},"meta":{"request_id":"01912f80"}}
```

`available_after` chỉ cho caller internal. Transaction update từng SKU theo thứ tự tăng dần kèm version; thiếu một SKU rollback toàn request. Không gọi Payment/Product trong transaction.

### 3.3 Commit/release

`POST /internal/inventory/reservations/{reservationId}/commit` body `{order_id,reason?}`. Response `200`:

```json
{ "data": { "reservation_id": "reservation-01912fa1", "status": "COMMITTED", "order_id": "order-01912f91", "committed_at": "2026-08-30T09:05:00Z" }, "meta": { "request_id": "01912fa2" } }
```

`RESERVED → COMMITTED`, giảm reserved, append movement.

`POST /internal/inventory/reservations/{reservationId}/release` body `{reason}`. Response `200`:

```json
{ "data": { "reservation_id": "reservation-01912fa1", "status": "RELEASED", "reason": "ORDER_CANCELLED", "released_at": "2026-08-30T09:05:00Z" }, "meta": { "request_id": "01912fa3" } }
```

`RESERVED → RELEASED`: trả available (`qty_reserved -= q`, `qty_available += q`), append movement release. Release cũng áp dụng cho reservation đã `COMMITTED` (Order huỷ đơn VNPAY sau confirm): chỉ `qty_available += q` (restock), **không** chạm `qty_reserved` vì COMMIT đã trừ, movement `release_committed`, status `RELEASED`. Gọi lại cùng command sau trạng thái hoàn tất trả idempotent result (cùng response); commit/release reservation `RELEASED` trả `409 INVENTORY_RESERVATION_STATE_INVALID`; reservation `EXPIRED` trả `409 INVENTORY_RESERVATION_EXPIRED`.

`GET /internal/inventory/reservations/{reservationId}` yêu cầu `X-Internal-Service-Token`, trả `200` với `data.reservation_id`, `order_id` (nullable trước commit), `status` (`RESERVED/COMMITTED/RELEASED/EXPIRED`), `expires_at`, `committed_at`, `released_at`, `expired_at` (các timestamp kết quả nullable). `404 INVENTORY_RESERVATION_NOT_FOUND` nếu không có reservation. Order dùng trạng thái `COMMITTED` để xác nhận commit dù HTTP response bị mất; `RESERVED` sau deadline chưa đủ để suy ra đã hết hạn, cần chờ Inventory expiry. Không sinh side effect khi GET.

### 3.4 `GET /seller/inventory`

Query `sku_id?`, `product_id?`, `status?`, `page`, `size`; seller chỉ thấy shop scope. Trả available/reserved, version, updated_at; không cho sửa reserved.

```json
{
  "data": [
    {
      "sku_id": "sku-01912f33",
      "product_id": "product-01912f31",
      "seller_sku": "AC-COTTON-01",
      "available_qty": 42,
      "reserved_qty": 5,
      "status": "ACTIVE",
      "low_stock": false,
      "version": 12,
      "updated_at": "2026-08-30T09:00:00Z"
    }
  ],
  "meta": { "request_id": "01912fb5-7a1b-7c12-9c55-8b1c34a6d921", "page": 1, "size": 20, "total": 84, "total_pages": 5 }
}
```

`low_stock` là display hint (`available_qty <= LOW_STOCK_THRESHOLD`, ngưỡng do Product Catalog quản lý — xem `product-catalog-docs/docs/lld/product-catalog.md`), **không** phải trạng thái nghiệp vụ; Inventory không tự chặn hành động dựa trên field này.

### 3.5 `PATCH /seller/inventory/{skuId}/adjust`

Headers Idempotency-Key. Request:

```json
{ "delta_available": 10, "reason": "Nhập thêm hàng", "version": 4 }
```

Response `200`:

```json
{ "data": { "sku_id": "sku-01912f33", "available_qty": 52, "reserved_qty": 5, "version": 5 }, "meta": { "request_id": "01912fa4" } }
```

Chỉ adjustment available; nếu delta âm làm quantity <0 trả `409 INVENTORY_ADJUSTMENT_INVALID/INVENTORY_STOCK_INSUFFICIENT`; append movement/audit/outbox atomically.

### 3.6 `GET /admin/inventory/reconciliation`

Query `sku_id?`, `shop_id?`, `from?`, `to?`, `status?` (`MATCHED`|`MISMATCH`), `page`, `size`. Chỉ admin; không sửa dữ liệu qua GET.

```json
{
  "data": [
    {
      "sku_id": "sku-01912f33",
      "shop_id": "shop-01912f31",
      "balance": { "available_qty": 42, "reserved_qty": 5 },
      "movement_sum": { "delta_available": 42, "delta_reserved": 5 },
      "active_reservations": 2,
      "difference": 0,
      "reconciliation_status": "MATCHED",
      "as_of": "2026-08-30T09:00:00Z"
    }
  ],
  "meta": { "request_id": "01912fb6-7a1b-7c12-9c55-8b1c34a6d921", "page": 1, "size": 20, "total": 3, "total_pages": 1 }
}
```

`difference = balance.available_qty − Σ movement_sum.delta_available` (kỳ vọng luôn `0`); khác `0` → `reconciliation_status="MISMATCH"`, dòng này cần vận hành điều tra thủ công — endpoint chỉ đọc, không tự sửa.

### 3.7 Health

✅ Đã triển khai (`HealthController`, `HealthProbeService`).

- `GET /health/live` → `200 {"status":"UP"}`; không phụ thuộc DB.
- `GET /health/ready` → `200 {"status":"UP","components":{"database":"UP","kafka":"UP"}}` khi MySQL `isValid(2s)` và Kafka `describeCluster` (timeout 2s) đều OK; nếu một cái lỗi → `503` với `status: DOWN` và component tương ứng `DOWN`.
- Health không bọc trong envelope `{data,meta}`.

## 4. Mã lỗi chung

Các mã dưới đây (trừ mã gắn ⏳) đã khai báo trong `common/error/ErrorCode.java`. `GlobalExceptionHandler` map lỗi validation/body sai → `400 INVENTORY_INVALID_INPUT`, lỗi khác → `500 INVENTORY_INTERNAL_ERROR`.

| Mã | HTTP | Ý nghĩa |
|---|---:|---|
| `INVENTORY_INVALID_INPUT` | 400 | Quantity/idempotency sai. |
| `INVENTORY_UNAUTHENTICATED` | 401 | Thiếu auth/service context. |
| `INVENTORY_FORBIDDEN` | 403 | Sai shop/permission. |
| `INVENTORY_SKU_NOT_FOUND` | 404 | SKU chưa register. |
| `INVENTORY_SKU_DISABLED` | 409 | SKU disabled/archived. |
| `INVENTORY_STOCK_INSUFFICIENT` | 409 | Không đủ available. |
| `INVENTORY_RESERVATION_NOT_FOUND` | 404 | Reservation không tồn tại/scope sai. |
| `INVENTORY_RESERVATION_STATE_INVALID` | 409 | Commit/release sai state. |
| `INVENTORY_RESERVATION_EXPIRED` | 409 | Reservation hết TTL. |
| `INVENTORY_IDEMPOTENCY_CONFLICT` | 409 | Key khác payload. |
| `INVENTORY_CONCURRENCY_CONFLICT` | 409 | Version/lock conflict. |
| `INVENTORY_ADJUSTMENT_INVALID` | 400/409 | ⏳ Chưa có trong enum `ErrorCode`; cần thêm khi code adjustment. |
| `INVENTORY_DEPENDENCY_UNAVAILABLE` | 503 | DB/Kafka/config unavailable. |
| `INVENTORY_INTERNAL_ERROR` | 500 | Lỗi chưa phân loại. |

## 5. Giả định & câu hỏi mở

| # | Nội dung | Ảnh hưởng nếu sai | Cần ai xác nhận |
|---|---|---|---|
| 1 | Inventory endpoint internal dùng service token/mTLS; Gateway route seller/admin. | Ảnh hưởng network policy/API Gateway. | Platform/Security |
| 2 | Reserve TTL 15 phút, all-or-nothing nhiều SKU. | Ảnh hưởng checkout UX/abandoned stock. | Order owner |
| 3 | Seller adjustment là signed delta; absolute target/cycle count chưa chốt. | Ảnh hưởng audit/reconciliation. | Seller owner |
| 4 | Multi-warehouse chưa có trong v1. | Nếu thêm kho cần allocation/location API. | Architecture |
| 5 | Đã chốt (2026-09-18, cập nhật khi tách Order-Commerce 2026-11-01): `checkout-service` gọi reserve (và release nếu chưa tạo được đơn); `order-service` gọi commit/release qua API command; Inventory không consume payment event. | Ảnh hưởng duplicate commit/release. | Payment/Order owner |
