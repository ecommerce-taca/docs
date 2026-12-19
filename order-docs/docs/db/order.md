# Database — Order Service

> Migration V007 bổ sung `voucher_recalc_requests.request_snapshot/response_snapshot` để retry cùng body/key sau timeout và bảng `payment_cod_order_void_intents` để void từng COD child theo order. Cancel transaction ghi history, outbox, release/refund/void/recalc intents cùng trạng thái Order. V008 lưu reconciliation intent cho Shipment; V009 bổ sung lease, lịch retry và trạng thái dead-letter cho outbox publisher.

> Nguồn: `docs/lld/order.md` · `docs/api/order.md` · HLD `EcommercePlatform-v4(6).excalidraw` · Code source: `order-service` · Cập nhật: `2026-12-14`
> Trạng thái triển khai: Flyway migrations V001–V009 là schema hiện hành cho Order, idempotency, payment/inventory/shipment intents, cancellation, invoice và outbox retry/replay. Migration đã được kiểm tra với MySQL 8.4 theo pipeline của repository.
> Baseline: MySQL 8.4/InnoDB · database riêng `orderdb`

> Đối chiếu `database.html` (2026-12-12): đây là danh sách **field được đặt tên** trong thiết kế, chưa phải DDL hoàn chỉnh. Diagram đánh dấu `UNSPECIFIED` khi Markdown chưa cho SQL type, độ dài, nullability hoặc vai trò key; không suy diễn các thuộc tính đó thành quyết định đã chốt.

## 1. Quy ước chung

| Quy ước | Quyết định | Ràng buộc |
|---|---|---|
| ID | UUIDv7 canonical string ở API, `BINARY(16)` trong MySQL | Cross-service ID là reference, không FK (kể cả `voucher_id` sang `checkoutdb`). |
| Money | `BIGINT` integer VND | Không FLOAT; currency `VND`. |
| Time | `DATETIME(6)` UTC | API/event ISO-8601 UTC. |
| Tenant | Buyer `buyer_user_id`, seller `shop_id` | Query luôn scope theo auth context. |
| Snapshot | Product title/sku/shop/price, thuế, address, voucher đã áp | Lịch sử đơn không phụ thuộc dữ liệu hiện tại của service khác. |
| Transaction | InnoDB | Order/items/vouchers/invoice/history/outbox/idempotency atomic. |
| Observability | JSON log + W3C trace + `X-Request-ID` | Redact payment credential/raw address/token. |

## 2. Quan hệ

```mermaid
erDiagram
    ORDERS ||--o{ ORDER_ITEMS : contains
    ORDERS ||--o{ ORDER_VOUCHERS : applies
    ORDERS ||--|| INVOICES : has
    ORDERS ||--o{ ORDER_STATUS_HISTORY : timeline
    ORDERS ||--o{ VOUCHER_RECALC_REQUESTS : triggers
    ORDERS ||--o{ OUTBOX_EVENTS : emits
```

Không còn bảng giỏ hay `vouchers`/`voucher_redemptions` (đã sang `cart-service`/`checkout-service`).

## 3. Chi tiết bảng

### 3.1 `orders`

| Cột | Type | Null | Ràng buộc |
|---|---|---:|---|
| `id` | BINARY(16) | N | PK UUIDv7, do `checkout-service` sinh. |
| `order_number` | VARCHAR(32) | N | Unique, hiển thị; cũng là `order_code` trong event/Shipment. |
| `checkout_group_id` | BINARY(16) | N | Liên kết đơn con multi-shop. |
| `buyer_user_id` | BINARY(16) | N | Auth reference. |
| `buyer_email` | VARCHAR(254) | N | Snapshot từ Checkout; dùng cho `payload.buyer.email` và `buyer_email` bắt buộc của Shipment. |
| `shop_id` | BINARY(16) | N | — |
| `shop_name_snapshot` | VARCHAR(255) | N | — |
| `status` | VARCHAR(32) | N | `OrderStatus`. |
| `subtotal`, `shop_discount`, `platform_discount`, `shipping_fee`, `freeship_discount`, `discount`, `tax`, `grand_total` | BIGINT | N | `≥0`; `discount = shop_discount + platform_discount`; `grand_total = subtotal − discount + shipping_fee − freeship_discount`; `grand_total ≥ 1`; v1 không đổi sau khi tạo, kể cả sau recalculate (Payment-Wallet đã chốt `amount`, `checkout-docs/docs/lld/voucher.md` §3.3). |
| `absorbed_amount` | BIGINT | N | Mặc định 0; phần giảm sàn chịu khi mã không còn đủ `min_order` sau huỷ một phần. Chỉ để đối soát Finance, không nằm trong công thức `grand_total`. |
| `payment_method` | VARCHAR(16) | N | `VNPAY`/`COD`. |
| `payment_status` | VARCHAR(32) | N | `PaymentStatusProjection`. |
| `payment_id` | BINARY(16) | Y | Payment-Wallet reference; `null` khi tạo payment lỗi. |
| `address_snapshot` | JSON | N | Không log raw. |
| `reservation_id` | BINARY(16) | Y | Inventory reference, riêng cho từng đơn. COD `PENDING_INVENTORY` có intent tương ứng; chỉ chuyển `CONFIRMED` sau commit thành công. |
| `shipment_id`, `shipment_status`, `carrier`, `tracking_code` | Chưa định nghĩa riêng từng cột | Y | Shipment projection; không ghi `SHIPPED` khi Shipment chỉ trả `202 PENDING_RECONCILIATION`. Type/độ dài cần chốt trước migration. |
| `cancellation_reason` | VARCHAR(32) | Y | `CancellationReason`. |
| `created_at/placed_at/updated_at/delivered_at` | DATETIME(6) | Chưa tách theo cột | UTC; xác định nullability/default của từng cột trước migration. |
| `version` | BIGINT | N | Optimistic lock. |

### 3.2 `order_items`

`id` (= `order_item_id` do Checkout sinh), `order_id`, `product_id`, `sku_id`, `shop_id`, `title_snapshot`, `variant_label_snapshot`, `seller_sku_snapshot`, `unit_price`, `quantity`, `line_total`, `tax_rate_bps`, `tax_amount`, `discount_allocated`, `created_at`. Quantity 1–999; `line_total = unit_price × quantity`. Migration §6.1 nêu FK `order_id → orders`; PK của `id` và SQL type/độ dài/nullability cho từng field chưa được bảng này chốt đầy đủ.

| Field | Kiểu | Ý nghĩa |
|---|---|---|
| `tax_rate_bps` | INT | Thuế suất snapshot tại checkout (10% = `1000`), bất biến. Nguồn: `checkout-docs/docs/lld/checkout.md` §6.3. |
| `tax_amount` | BIGINT | VAT **đã nằm trong** `line_total`, tách ra để ghi hoá đơn; không cộng vào `grand_total`. |
| `discount_allocated` | BIGINT | Giảm shop + platform phân bổ về dòng này (Checkout tính). v1 không đổi sau khi tạo đơn. |

### 3.3 `order_vouchers`

| Cột | Type | Ràng buộc |
|---|---|---|
| `id`, `order_id` | BINARY(16) | FK → `orders`. |
| `voucher_id` | BINARY(16) | Reference `checkoutdb.vouchers`, không FK. |
| `scope` | VARCHAR(16) | `PLATFORM`/`SHOP`/`FREESHIP`. |
| `code_snapshot` | VARCHAR(32) | — |
| `discount_amount` | BIGINT | Phần **đã phân bổ về đơn này**. |
| `created_at/updated_at` | DATETIME(6) | Timestamp của bản ghi; trong v1 recalculate **không cập nhật** dòng `order_vouchers` của đơn còn lại, nên không đổi `updated_at` vì recalculate. |

Bất biến: `Σ discount_amount (PLATFORM, SHOP) = orders.discount` và `discount_amount (FREESHIP) = orders.freeship_discount`.

`UNIQUE(order_id, scope)` là ràng buộc **ghép**, không phải mỗi cột unique riêng. `voucher_id` là reference sang Checkout, không FK xuyên database. `id` và SQL type/nullability các field còn thiếu vai trò physical rõ ràng; chốt trong DDL trước migration.

### 3.4 `invoices`

`id`, `order_id` unique, `invoice_number` unique, `status` (`PENDING/ISSUED/VOIDED`), `total_amount`, `tax_breakdown` JSON, `pdf_url` nullable (event dùng tên `invoice_url`), `issued_at`, timestamps. Không lưu payment credential.

Invoice được tạo `PENDING` cùng Order với tax breakdown từ snapshot item. Worker Order chỉ phát hành sau payment SUCCESS và order đã xác nhận. `invoice_number=INV-<order_number>` giữ unique; `pdf_url` lưu buyer download URL ổn định, object MinIO private lưu theo invoice ID. Chuyển ISSUED và outbox `invoice.issued` atomic. Schema V001 đã đủ cột và unique, không cần migration mới.

### 3.5 `order_status_history`

`id`, `order_id`, `type` (`HistoryEntryType`), `from_status`, `to_status`, `source` (`ORDER`/`PAYMENT`/`SELLER`/`SHIPMENT`/`SYSTEM`), `detail` JSON (ví dụ `grand_total` trước/sau), `occurred_at`. Nguồn cho `GET /orders/{orderId}/status`.

`type` gồm `VOUCHER_ADJUSTED` khi ghi `absorbed_amount` mà không đổi tiền đơn (LLD §3.3/§5). Endpoint timeline fulfillment chỉ hiển thị `STATUS_CHANGED`; các loại audit khác không biến thành trạng thái order mới.

### 3.6 `voucher_recalc_requests`

`order_id` (PK), `checkout_group_id`, `idempotency_key` (`cancel-{order_id}`), `status` (`PENDING/DONE`), `attempt_count`, `last_error`, `next_attempt_at`, timestamps.

### 3.7 `processed_events`, `outbox_events`, `idempotency_keys`

| Bảng | Field chính | Rules |
|---|---|---|
| `processed_events` | `event_id`, `source_topic`, `processed_at` | Dedupe event Payment/Shipment/Inventory (Payment dùng header `event_id`). PK hiện là `event_id`; nếu producer không bảo đảm ID duy nhất xuyên topic, cần chốt lại key trước migration, không tự đổi sang composite. |
| `outbox_events` | event_id, aggregate_type/id, event_type, schema_version, payload JSON, occurred_at, published_at, attempt_count, last_error, dlq_at, claim_token, claim_until, next_attempt_at | Claim bằng lease để nhiều publisher không xử lý trùng; chỉ set `published_at` sau Kafka ack. Retry dùng lịch exponential backoff; quá `OUTBOX_MAX_ATTEMPTS` chuyển dead-letter, có thể replay có kiểm soát. `aggregate_id` là quan hệ logic, không FK tới một bảng order cụ thể. |
| `idempotency_keys` | key, user_id, operation, request_hash, response_snapshot JSON, status, expires_at | PK `(key,user_id,operation)`; giữ 24h. `operation`: `CREATE_ORDERS`, `CANCEL`, `FULFILL`, `BULK_ACCEPT`. |

## 4. Index

| Bảng | Index |
|---|---|
| `orders` | unique `order_number`; `(buyer_user_id, created_at)`; `(shop_id,status,created_at)`; `checkout_group_id`; `(status,updated_at)` (job timeout `PENDING_PAYMENT`) |
| `order_items` | `(order_id)`; `(sku_id,created_at)`; `(product_id,created_at)` |
| `order_vouchers` | unique `(order_id, scope)`; `(voucher_id, created_at)` |
| `invoices` | unique `order_id`; unique `invoice_number`; `(status,issued_at)` |
| `order_status_history` | `(order_id, occurred_at)` |
| `voucher_recalc_requests` | `(status, next_attempt_at)` |
| `processed_events` | PK `event_id` |
| `outbox_events` | `(published_at,occurred_at)`; `(aggregate_type,aggregate_id,occurred_at)` |
| `idempotency_keys` | PK `(key,user_id,operation)`; `expires_at` |

## 5. Enum và rules

Enum ở `docs/lld/order.md` §5. Transition, bất biến tiền §3.1/§3.3 và scope buyer/shop enforce ở service transaction.

## 6. Migration và seed

### 6.1 Thứ tự migration

Repo đã có `V001__order_core.sql` tạo bảng và index trên `orderdb` có sẵn. Danh sách 001–010 bên dưới là thứ tự thiết kế ban đầu, không phải các migration đã tồn tại. Local/test seed chưa được triển khai.

`V002__cod_inventory_commit_intent.sql` bổ sung hai bảng: `inventory_commit_intents` (PK `order_id`, unique `reservation_id`/`idempotency_key`, status `PENDING/COMMITTED/EXPIRED`, retry time, reservation expiry, committed time) và `shipment_create_intents` (PK `order_id`, unique idempotency key, request hash, status `PENDING_RECONCILIATION/COMPLETED/FAILED`, shipment ID, reconcile time). V002 mở CHECK `orders.status` cho `PENDING_INVENTORY`. Intent COD dùng key `commit-{order_id}`; seller chỉ xử lý sau khi commit thành công. Shipment intent là bản ghi bền vững để retry và reconcile.

`V003__create_idempotency_scope.sql` bổ sung unique `(operation, key)` cho `idempotency_keys` nhằm chặn cùng `checkout_group_id` được tạo lại dưới buyer khác. Tạo nhóm order lưu request hash và response snapshot trong cùng transaction; retry POST với cùng key/body trả lại response đã lưu.

`V004__payment_orchestration.sql` thêm `orders.reservation_expires_at`, bảng `payment_create_intents` theo `checkout_group_id` (key, payment ID/URL, trạng thái và retry), bảng `inventory_release_intents` theo `order_id` (reservation, key, trạng thái và retry), cùng index `(reservation_id,status)` cho commit intent. Worker đối soát `GET /internal/inventory/reservations/{id}` trước khi kết luận commit bị mất phản hồi là hết hạn. `V005__payment_refund_intents.sql` thêm intent hoàn tiền bền vững: một row đại diện toàn bộ checkout group, khóa theo order đầu tiên, key ổn định theo payment ID, amount là tổng `grand_total` của nhóm. V005 tách khỏi V004 để không đổi checksum migration đã áp dụng.
`V006__cod_payment_void_intents.sql` lưu lệnh void Payment COD theo checkout group (`payment_id`, key cố định, trạng thái và backoff). Nếu stock failure đến **sau** Payment create, worker POST void để Payment đánh dấu tất cả child COD `FAILED` và aggregate `FAILED`; nếu create đang chạy, `payment.created` hoặc worker create response tạo intent sau khi thấy group đã `CANCELLED`. V006 tách migration vì V004–V005 có thể đã áp dụng. V001–V006 đều đã chạy sạch trên MySQL 8.4 Testcontainers trong `mvn clean verify`.

`V008__shipment_reconciliation.sql` bổ sung `shipment_create_intents.request_snapshot`, `response_snapshot`, `carrier`, `order_version` để replay create cùng body/key sau `202` hoặc timeout; thêm index seller export `(shop_id,placed_at,id)` và `bulk_accept_items` (PK actor/key/order, result JSON). V008 mới, không sửa V001–V007 đã áp dụng. Đã xác nhận Flyway áp dụng V001–V008 trên MySQL 8.4 Testcontainers.

Quyết định physical trong V001: shipment projection lần lượt `BINARY(16)`, `VARCHAR(32)`, `VARCHAR(64)`, `VARCHAR(128)`; `created_at`, `placed_at`, `updated_at` bắt buộc và `delivered_at` nullable. `invoice_number` nullable khi `PENDING`, unique khi có giá trị; `pdf_url` nullable `VARCHAR(2048)`. `processed_events.event_id` là PK toàn cục theo contract hiện tại. Mọi UUID dùng `BINARY(16)` theo byte order chuẩn, không dùng MySQL UUID swap. Database `orderdb` do Compose/deployment tạo trước Flyway; ứng dụng không tự tạo database.

| Thứ tự | Nội dung | Phụ thuộc |
|---:|---|---|
| 001 | Tạo database `orderdb`, charset/collation | — |
| 002 | Tạo `orders` (unique `order_number`) | — |
| 003 | Tạo `order_items`, FK → `orders` | 002 |
| 004 | Tạo `order_vouchers` (unique `(order_id,scope)`), FK → `orders` | 002 |
| 005 | Tạo `invoices` | 002 |
| 006 | Tạo `order_status_history` | 002 |
| 007 | Tạo `voucher_recalc_requests` | 002 |
| 008 | Tạo `processed_events`, `outbox_events`, `idempotency_keys` | — |
| 009 | Index §4 | Tất cả |
| 010 | Seed local/test (§6.2) | Tất cả |

### 6.2 Seed tối thiểu cho local/test

| Seed | Giá trị |
|---|---|
| `orders` | 1 mỗi `OrderStatus` (COD có `PENDING_INVENTORY` và `CONFIRMED` sau commit); 1 nhóm 2 đơn khớp golden `CO-CALC-01`. |
| `order_items` | Thuế suất khác nhau (10%, 5%, 0%) trên cùng 1 đơn. |
| `order_vouchers` | Đơn golden có đủ 3 dòng `PLATFORM`+`SHOP`+`FREESHIP`. |
| `invoices` | 1 `PENDING`; 1 `ISSUED` có `pdf_url`. |
| `voucher_recalc_requests` | 1 `PENDING` để test retry. |

Không seed address/payment thật; không hard-delete lịch sử đơn trong seed/rollback.

### 6.3 Kiểm tra bắt buộc trước khi chạy migration production

1. Mọi `orders.grand_total` khớp công thức §3.1 trước khi thêm CHECK constraint.
2. Bất biến `order_vouchers` §3.3 đúng cho mọi đơn.
3. Không có `order_items`/`invoices` mồ côi trước khi thêm FK.
4. Chốt type/width/nullability/default và PK còn thiếu cho mọi field mà `database.html` ghi `UNSPECIFIED`, nhất là shipment projection, invoice, voucher, outbox, timestamps; không đưa migration production từ bảng field rút gọn này.
5. Kiểm tra intent COD và Shipment V002 khớp order, key không trùng; worker/reconciliation phải duy trì các bất biến này khi retry.

## 7. Giả định & câu hỏi mở

Migration V010 tạo `checkout_creation_fences` với PK checkout_group_id, state OPEN/CREATED/ABORTED và updated_at. Create và abort khóa cùng row trong transaction. Giữ ABORTED bền vững để từ chối create đến muộn.

| # | Nội dung | Ảnh hưởng nếu sai | Cần ai xác nhận |
|---|---|---|---|
| 1 | MySQL 8.4/InnoDB (giữ lựa chọn của Order-Commerce). | Ảnh hưởng SQL/migration/lock. | Tech lead |
| 2 | Address snapshot lưu JSON trong đơn; Auth User vẫn là nguồn địa chỉ. | Privacy/report. | Security |
| 3 | Trước khi tách, doc ghi `orders.discount = Σ order_vouchers.discount_amount` nhưng API định nghĩa `discount` không gồm freeship. Nay chốt bất biến tách riêng ở §3.3. | Code cũ theo bất biến cũ sẽ sai với đơn có freeship. | Đã sửa |
| 4 | Invoice PDF provider chưa chốt. | Ảnh hưởng `pdf_url`. | Finance/DevOps |
