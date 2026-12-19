# LLD — Order Service

> Policy hủy: buyer được hủy trước `SHIPPED`; seller chỉ được hủy ở `CONFIRMED` hoặc `PROCESSING`. Mutation dùng version và Idempotency-Key, ghi `CANCELLED`, history, outbox và intent trong cùng transaction Order. Inventory release, VNPAY partial refund `REQUESTED`, COD void theo order và Checkout voucher recalculate được retry sau commit. Recalculate chỉ cập nhật `absorbed_amount` và history `VOUCHER_ADJUSTED` khi response hợp lệ. Trạng thái `REQUESTED` không chứng minh provider đã hoàn tiền.

> VNPAY `PENDING_PAYMENT` có một payment chung group: buyer cancel một child sẽ hủy cả group cùng transaction; sau `SUCCESS`, buyer hủy riêng child và refund theo `grand_total` child. COD cancel riêng child chỉ void đúng PaymentOrder đó.

> Nguồn: `docs/api/order.md` · `docs/db/order.md` · `docs/test/order.md` · HLD `EcommercePlatform-v4(6).excalidraw` · Penpot `New File 1.penpot.zip` · Code source: `order-service` · Cập nhật: `2026-12-14`
> Trạng thái triển khai: Order runtime gồm tạo đơn nội bộ có idempotency/replay, buyer/seller reads, cancellation, fulfillment, invoice, Payment/Inventory/Shipment event handling, transactional outbox và vận hành readiness/metrics. Tích hợp Checkout đầu-cuối phụ thuộc cấu hình và contract tương ứng của Checkout.
> Tech stack đã chốt: Java 25 · Spring Boot · MySQL 8.4 `orderdb` · Kafka outbox · REST với Checkout/Inventory/Payment/Shipment

> Đối chiếu diagram HTML Order (HLD, LLD, database, business và API; 2026-12-12). Các điểm chưa có contract/provider authoritative được ghi rõ ở §8; không suy diễn thêm policy hoặc kết quả từ provider.

## 1. Phạm vi

Create và abort Checkout dùng chung `checkout_creation_fences` (V010). Mỗi transaction khóa row theo group ID trước khi tạo đơn hoặc đóng tạo đơn. ABORTED là trạng thái cuối và được giữ bền vững. Nếu create thắng khóa và commit, abort trả CREATED. Nếu abort thắng, create trả 409 ORDER_CHECKOUT_ABORTED. Checkout chỉ nhả kho sau ABORTED.

Order chấp nhận district null/vắng trong address snapshot. Worker recalculate bỏ qua kết quả cũ khi có request bền vững khác bao phủ toàn bộ tập đơn đã huỷ. Checkout phải hợp nhất tập huỷ theo hướng đơn điệu.

### 1.1 Trách nhiệm và ranh giới

Order-Commerce cũ được tách làm 3 service ngày 2026-11-01: `cart-service` (giỏ), `checkout-service` (tính tiền + voucher) và `order-service` (file này: đơn + invoice).

| Mục | Nội dung |
|---|---|
| Trách nhiệm chính | Order aggregate và state machine; tạo đơn từ `checkout-service`; buyer order read/cancel; seller order read/fulfill/bulk-accept/export/cancel; invoice; payment projection; event `order.events.v1`/`invoice.events.v1`; xử lý event Payment/Inventory/Shipment. |
| Database | MySQL 8.4 `orderdb`: `orders`, `order_items`, `order_vouchers`, `invoices`, `order_status_history`, `voucher_recalc_requests`, `processed_events`, `outbox_events`, `idempotency_keys`. |
| Payment | Payment-Wallet sở hữu giao dịch. `order-service` là **internal caller duy nhất** của Payment (`InternalService.ORDER_COMMERCE` trong code Payment): tạo payment, refund. Lưu payment projection. |
| Inventory | Inventory sở hữu stock. `checkout-service` reserve; `order-service` **commit/release** khi đơn đã tồn tại (đúng chốt 2026-09-18 "Order là bên gọi commit/release"). |
| Shipment | Shipment sở hữu carrier/tracking. `order-service` gọi carrier-quotes, tạo và huỷ shipment; lưu shipment projection. |
| Checkout | `checkout-service` sở hữu tiền và voucher; `order-service` lưu đúng số tiền nhận được, không tự tính, và gọi `recalculate` khi huỷ đơn con. |
| Không thuộc service | Giỏ, tính tiền, voucher, Auth/KYC, product CRUD, inventory ledger, payment gateway, carrier, rating/message/notification. |

### 1.2 Boundary

```text
mfe-buyer/mfe-seller ──Gateway /orders/**, /seller/orders/**──► order-service
checkout-service ──REST POST /internal/orders──────────────────► order-service
                                 order-service
                                 ├─ MySQL orderdb
                                 ├─ REST Payment-Wallet: POST /api/v1/payments, /payments/{id}/refunds
                                 ├─ REST Inventory: reservations/{id}/commit|release
                                 ├─ REST Shipment: carrier-quotes, shipments, shipments/{id}/cancel
                                 ├─ REST checkout-service: /internal/checkout-groups/{id}/recalculate
                                 ├─ Kafka outbox → order.events.v1, invoice.events.v1
                                 └─ Kafka consume ← payment.events.v1, shipment.events.v1, inventory.events.v1, user.events.v1
```

- Snapshot và các số tiền trên đơn bất biến sau khi tạo trong v1. Recalculate chỉ ghi `absorbed_amount` và audit; không sửa `grand_total`, item hoặc voucher của đơn còn lại.
- Topic, tên event và payload giữ **nguyên** như thời Order-Commerce: Notification, Shipment, Rating-Comment, Message, Inventory, Payment không phải đổi gì.

### 1.3 Mapping HLD/Penpot

| Nguồn | Requirement | Quyết định |
|---|---|---|
| HLD Order | Order + Invoice | Gom trong `order-service`. |
| Buyer Orders | List/detail/status/cancel/invoice | Buyer scope từ JWT; cancel trước shipping. |
| Seller Orders | List/detail/fulfill/cancel/invoice/export/bulk-accept | Shop scope; seller không đổi payment/inventory trực tiếp. |
| Payment | VNPAY QR hoặc COD | `order-service` tạo payment ngay khi tạo đơn. |

## 2. Cấu trúc bên trong

Các package nghiệp vụ dưới đây mô tả ranh giới và trách nhiệm runtime của service.

```text
com.taca.order
├── order/                # OrderController, SellerOrderController, OrderStateMachine, query
├── creation/             # InternalOrderController: POST /internal/orders
├── cancellation/         # cancel buyer/seller/system, VoucherRecalcJob
├── fulfillment/          # accept/ship, carrier façade, bulk-accept, export
├── invoice/              # invoice number/metadata/PDF reference
├── integrations/         # PaymentClient, InventoryClient, ShipmentClient, CheckoutClient
├── consumer/             # payment/shipment/inventory/user event handlers + processed_events
├── outbox/               # transactional outbox → order.events.v1, invoice.events.v1
├── security/             # actor/shop ownership, internal token, idempotency
└── observability/        # JSON log/trace/metric contract
```

| Thành phần | Trách nhiệm | Ràng buộc |
|---|---|---|
| `InternalOrderController` | Tạo đơn từ checkout (§3.2) | `X-Internal-Service-Token`; Idempotency-Key = `checkout_group_id`. |
| `OrderController` | Buyer list/detail/status/cancel/invoice | Chỉ own orders. |
| `SellerOrderController` | Shop list/detail/fulfill/cancel/invoice/export/carriers | Filter theo `X-User-Shop-Scope`. |
| `OrderStateMachine` | `PENDING_PAYMENT/CONFIRMED/PROCESSING/SHIPPED/DELIVERED/CANCELLED` | Không bypass transition. |
| `PaymentClient` | Create/refund | Request đúng `CreatePaymentRequest` của Payment (đã có code). |
| `InventoryClient` | Commit/release | Idempotent; lỗi không đánh dấu đơn sai trạng thái. |
| `VoucherRecalcJob` | Gọi `checkout-service` recalculate sau huỷ | Retry tới khi thành công; key `cancel-{order_id}`. |
| `OutboxPublisher` | Publish event | Claim theo lease; chỉ mark `published_at` sau Kafka ack; retry exponential backoff, chuyển DLQ sau ngưỡng cấu hình và hỗ trợ replay có kiểm soát. |

### 2.1 Chuẩn observability dùng chung

- Log JSON stdout với field bắt buộc: `timestamp`, `level`, `service`, `env`, `version`, `event`, `trace_id`, `span_id`, `request_id`, `route`, `method`, `status_code`, `duration_ms`.
- REST propagate `traceparent`/`tracestate` và `X-Request-ID`; Kafka headers giữ `traceparent`, `request_id`, `event_id`.
- Không log Authorization, token nội bộ, full address/phone/email, payment credential, VNPAY signature hoặc full order payload.
- Chỉ log `order_id`, `checkout_group_id`, `shop_id`, `sku_id` theo allowlist; metric label không dùng `user_id/order_id`.
- `/health/live` không phụ thuộc DB; `/health/ready` kiểm MySQL, Kafka.
- Error envelope `{error:{code,message,details,trace_id}}`.

## 3. Luồng xử lý

### 3.1 Order lifecycle

`OrderStatus` là trạng thái **fulfillment**, không phải trạng thái tiền. Trạng thái tiền nằm ở `PaymentStatusProjection` và do Payment-Wallet sở hữu. Hai phương thức thanh toán vào cùng một cửa fulfillment (`CONFIRMED`) nhưng thu tiền ở hai thời điểm khác nhau.

```text
VNPAY:  [checkout] → PENDING_PAYMENT --payment.succeeded--> CONFIRMED → PROCESSING → SHIPPED → DELIVERED
                            │                                                                      (tiền đã thu từ trước)
                            └──timeout──> CANCELLED

COD:    [checkout] → PENDING_INVENTORY --Inventory COMMITTED--> CONFIRMED → PROCESSING → SHIPPED → DELIVERED
                                                                                                   │
                                                                          capture tiền mặt ────────┘
                                                                          → payment.succeeded → payment_status=SUCCESS
```

| Transition | Actor | Điều kiện |
|---|---|---|
| `→ PENDING_PAYMENT` | `POST /internal/orders` từ `checkout-service` (VNPAY) | Order tạo với phương thức trả trước; reservation `RESERVED`, chưa commit. |
| `→ PENDING_INVENTORY` | `POST /internal/orders` từ `checkout-service` (COD) | Order và commit intent được lưu cùng transaction; payment projection `PENDING_COD`. |
| `PENDING_INVENTORY → CONFIRMED` | Inventory commit result | Chỉ khi đúng reservation đã `COMMITTED`; dùng key `commit-{order_id}`. Timeout/lost response giữ pending và đối soát bằng cùng key. |
| `PENDING_INVENTORY → CANCELLED` | System | Reservation hết TTL mà chưa commit được; ghi lý do `STOCK_FAILURE`, bù trừ theo saga. |
| `PENDING_PAYMENT → CONFIRMED` | Payment event | `payment.succeeded` từ Payment-Wallet; commit reservation; payment projection `SUCCESS`. |
| `PENDING_PAYMENT → CANCELLED` | System/buyer timeout hoặc `payment.expired` | **Chỉ áp dụng cho đơn trả trước.** Release reservation; `PAYMENT_TIMEOUT`. Đơn COD không bao giờ ở trạng thái này nên không bị job này chạm tới. |
| `CONFIRMED → PROCESSING` | Seller/system | Seller accept đơn (hàng đợi "Chờ xác nhận" gồm **cả** đơn VNPAY đã trả và đơn COD). |
| `PROCESSING → SHIPPED` | Seller/Shipment | Shipment created/tracking valid. |
| `SHIPPED → DELIVERED` | Shipment event (`shipment.delivered`) | Carrier confirms delivered. Với COD, đây là điểm kích hoạt capture tiền ở Payment-Wallet — **không** đổi `OrderStatus` thêm lần nữa. |
| `SHIPPED` (giữ nguyên) | Shipment event (`shipment.failed`) | Carrier báo giao thất bại: order giữ `SHIPPED`, ghi timeline; refund/return do Payment/Support workflow xử lý (không tự huỷ/hiển thị mới). |
| `CONFIRMED/PROCESSING → CANCELLED` | Buyer/seller/system theo policy | Buyer chỉ cancel trước shipping. VNPAY: release reservation đã commit + refund. COD: release/hoàn kho, không refund vì chưa thu tiền. |
| `CANCELLED/DELIVERED` | Không reopen | Tạo refund/return workflow ở Payment/Support nếu cần. |

Ràng buộc bổ sung:

- `PAID` **không còn là một `OrderStatus`**. Trước đây trạng thái này vừa mang nghĩa "đã thu tiền" vừa mang nghĩa "được phép giao", làm COD không có đường đi. Nghĩa "đã thu tiền" nay đọc ở `payment_status = SUCCESS`; nghĩa "được phép giao" là `CONFIRMED`.
- Event `order.paid` vẫn giữ nguyên ngữ nghĩa **tiền đã về** và vẫn phát khi `payment.succeeded` — với VNPAY là lúc vào `CONFIRMED`, với COD là sau `DELIVERED`. Consumer nào cần "đơn đã chốt, chuẩn bị giao" phải dùng `order.confirmed`, không dùng `order.paid`.
- Không service nào được suy ra quyền fulfillment từ `payment_status`; chỉ đọc `OrderStatus`. COD chỉ đạt `CONFIRMED` sau Inventory `COMMITTED`. `PENDING_INVENTORY` không cho seller ACCEPT/SHIP; retry có giới hạn bởi `reservation_expires_at` (không có API gia hạn trong Inventory v1).
- Nếu stock failure làm hủy toàn bộ COD group sau khi đã tạo Payment, `payment_cod_void_intents` V006 gọi `POST /api/v1/payments/{paymentId}/cod/void` bằng key ổn định. Payment phát per-order failed và kết thúc aggregate FAILED, tránh COD payment kẹt `PENDING_COD`. Lệnh này chỉ áp dụng trước fulfillment/capture; hủy một COD child dùng endpoint void theo order.

### 3.2 Tạo đơn từ checkout

`POST /internal/orders` (`docs/api/order.md` §3.7), gọi bởi `checkout-service` sau khi đã reserve kho (`checkout-docs/docs/lld/checkout.md` §3.3).

1. Kiểm `X-Internal-Service-Token` và `Idempotency-Key` (= `checkout_group_id`). Key đã xử lý → trả response cũ.
2. MySQL transaction: tạo `orders` (dùng `order_id` do Checkout sinh), `order_items`, `order_vouchers`, `invoices` (`PENDING`), `order_status_history`, outbox `order.created`; COD còn tạo `inventory_commit_intents`.
   - VNPAY: `status=PENDING_PAYMENT`, `payment_status=PENDING`.
   - COD: `status=PENDING_INVENTORY`, `payment_status=PENDING_COD`; chưa phát `order.confirmed`.
3. Sau commit, gọi Payment-Wallet `POST /api/v1/payments` (Idempotency-Key = `checkout_group_id`) với đúng shape `CreatePaymentRequest` đã có code:

   ```json
   {
     "checkout_group_id": "group-01912f90",
     "buyer_user_id": "user-01912f10",
     "method": "VNPAY",
     "amount": 700000,
     "currency": "VND",
     "orders": [
       { "order_id": "order-01912f91", "shop_id": "shop-01912f31", "amount": 388889, "shipping_fee": 0 },
       { "order_id": "order-01912f92", "shop_id": "shop-01912f32", "amount": 311111, "shipping_fee": 0 }
     ]
   }
   ```

   `orders[].amount = grand_total` của đơn con, `orders[].shipping_fee = shipping_fee − freeship_discount`, `amount = Σ`. Checkout đã bảo đảm `amount > 0` và `shipping_fee < amount` (`checkout-docs/docs/lld/checkout.md` §3.2). Payment lỗi → lưu `payment_id = null`, trả `payment_next_action.type = RETRY_LATER`; job retry tạo payment với cùng key, đơn VNPAY vẫn bị huỷ nếu quá hạn.
4. COD: gọi Inventory `POST /internal/inventory/reservations/{reservationId}/commit` ngay với `body.order_id` của từng đơn và key cố định `commit-{order_id}`. Chỉ sau kết quả `COMMITTED` mới cập nhật intent và chuyển `CONFIRMED`, phát `order.confirmed`. Timeout/lost response giữ `PENDING_INVENTORY`, retry cùng key trước `reservation_expires_at`; `EXPIRED` thì `CANCELLED/STOCK_FAILURE` và compensation. Không có cơ chế gia hạn reservation trong v1.
5. Trả `orders[]` (id, `order_number`, status, payment status), `payment_next_action`, `reservation_expires_at`. COD còn pending phải trả đúng `PENDING_INVENTORY` cùng thời hạn reservation; không trả `CONFIRMED` giả.

### 3.3 Huỷ đơn và tính lại voucher

1. Buyer (`PATCH /orders/{id}/cancel`), seller (`POST /seller/orders/{id}/cancel`) hoặc hệ thống (`payment.expired`, timeout) huỷ theo state machine §3.1.
2. MySQL transaction: `status=CANCELLED`, `order_status_history`, outbox `order.cancelled`, tạo `voucher_recalc_requests` (`PENDING`) nếu đơn có `checkout_group_id`.
3. Compensation sau commit, không nằm trong điều kiện trả `200`: Inventory `release` reservation của chính đơn bị huỷ; VNPAY đã capture → Payment `POST /api/v1/payments/{paymentId}/refunds`; shipment còn `CREATED` → Shipment có thể tự huỷ khi nhận `order.cancelled` **nếu consumer opt-in được bật**. Với lỗi stock, Order hủy **toàn bộ checkout group**, ghi `inventory_release_intents` cho từng reservation và đúng một `payment_refund_intents` bằng tổng tiền đã capture, cùng transaction với history/outbox. Worker retry bằng key ổn định, tra `GET /payments/refunds/{refundId}` sau `202` hoặc mất phản hồi. `REQUESTED` chưa phải đã hoàn tiền; chỉ provider/Finance xác minh kết quả mới chuyển `SUCCESS`. COD chưa thu tiền không refund; hủy COD child dùng Payment void API theo order.
4. `VoucherRecalcJob` gọi `checkout-service` `POST /internal/checkout-groups/{checkoutGroupId}/recalculate` (Idempotency-Key `cancel-{order_id}`) với `cancelled_order_ids` và `remaining_orders[]` kèm `payment_captured` (= `payment_status = SUCCESS`).
5. Ghi kết quả cho các đơn còn lại: v1 số tiền **không đổi** (`grand_total`, `amounts`, `order_items`, `order_vouchers` giữ nguyên; `checkout-docs/docs/lld/voucher.md` §3.3). Chỉ lưu `absorbed_amount` và ghi `order_status_history` loại `VOUCHER_ADJUSTED` khi `adjustment ≠ NONE`. Vì vậy `cod_amount` gửi Shipment lúc ship và `amount` Payment-Wallet đã chốt luôn bằng `grand_total`.
6. Checkout down → request giữ `PENDING`, retry backoff; không chặn việc huỷ.

### 3.4 Fulfill và shipment

- `from_address_snapshot` cho cả carrier quote và SHIP: đọc auth-user `GET /api/v1/internal/shops/{shopId}/pickup-address` (`auth-user-docs/docs/api/auth-user.md` §3.52), header `X-Internal-Service-Token`.
- `GET /seller/orders/{orderId}/shipment/carriers`: façade, kiểm đơn thuộc shop, `CONFIRMED` hoặc `PROCESSING`, chưa có shipment, rồi gọi Shipment `POST /api/v1/internal/shipping/carrier-quotes`.
- `ACCEPT`: `CONFIRMED → PROCESSING`.
- `SHIP`: gọi Shipment `POST /api/v1/internal/shipments` với `carrier` seller chọn và `order_code = order_number`. Lưu `shipment_create_intents` gồm request JSON, hash, key, carrier, order version trước HTTP. Chỉ chuyển `PROCESSING → SHIPPED` khi nhận `CREATED` có tracking/order ID hợp lệ hoặc event `shipment.created` tương đương. Shipment `202`/timeout → Order `202 PENDING_RECONCILIATION`, Order vẫn `PROCESSING`; worker replay đúng body và key, Shipment chịu trách nhiệm đối soát carrier. Trùng request dùng snapshot đã lưu, không lấy lại pickup address có thể đã thay đổi.
- `bulk-accept`: mỗi order dùng transaction riêng cho transition, history, outbox và result item; khóa replay theo actor/key/hash. Một đơn thất bại không rollback đơn khác. Giới hạn 100 order/request.
- Export seller: lọc shop scope/status/thời gian, chặn >10.000 dòng, tạo CSV/XLSX trong MinIO local theo S3 contract, trả presigned GET URL TTL mặc định 30 phút; không truyền nội dung file qua Gateway.
- `DELIVERED` chỉ đến từ `shipment.delivered`.

### 3.5 Invoice

- Invoice có số unique, total/tax breakdown snapshot và `pdf_url` nullable; tạo `PENDING` cùng transaction tạo đơn.
- `invoice.issued` phát khi chuyển `ISSUED`. Gọi invoice khi còn `PENDING` → `409 ORDER_INVOICE_NOT_READY`.
- Worker Order chuyển `PENDING → ISSUED` khi `payment_status=SUCCESS` và order đã `CONFIRMED` trở đi, trừ `CANCELLED`. Với COD, điều kiện này chỉ đạt sau Payment capture. Số hóa đơn `INV-<order_number>` ổn định, unique. PDF tạo bằng PDFBox từ snapshot Order rồi ghi vào bucket MinIO private với key cố định theo invoice ID. Cập nhật ISSUED và ghi outbox `invoice.issued` trong cùng MySQL transaction. Retry ghi lại cùng object key và không phát event trùng. Notification gửi email khi nhận event, `invoice_url` trỏ đến buyer download API có kiểm quyền.
- Recalculate v1 không đổi số tiền đơn còn lại nên invoice không phải cập nhật hay phát hành lại (§8 mục 6).

Không dùng distributed transaction giữa MySQL/Inventory/Payment/Checkout; dùng idempotency, outbox, compensation và reconcile.

## 4. Hằng số & cấu hình

| Tên | Giá trị mặc định | Biến môi trường/property | Ghi chú |
|---|---:|---|---|
| `PAGE_SIZE_DEFAULT` | 20 | — | Max 100. |
| `ORDER_NUMBER_MAX_LENGTH` | 32 | — | Unique; cũng là `order_code` gửi Shipment (≤32). |
| `ORDER_EXPORT_MAX_ROWS` | 10000 | `ORDER_EXPORT_MAX_ROWS` | Vượt trả `400 ORDER_EXPORT_TOO_LARGE`. |
| `ORDER_EXPORT_URL_TTL` | 30 phút | `ORDER_EXPORT_URL_TTL_SECONDS` | MinIO presigned GET URL. |
| `SELLER_BULK_ACCEPT_MAX_ORDERS` | 100 | — | `POST /seller/orders/bulk-accept`. |
| `PAYMENT_TIMEOUT` | 15 phút | ⏳ chưa có | Job huỷ đơn `PENDING_PAYMENT`; bằng `INVENTORY_RESERVATION_TTL`. |
| `OUTBOX_MAX_ATTEMPTS` | `10` | — | Số lần publish trước khi đưa event vào DLQ; replay là thao tác vận hành có kiểm soát. |
| `INTEGRATION_TIMEOUT` | 5s | ⏳ chưa có | Payment/Inventory/Shipment/Checkout. |
| `IDEMPOTENCY_RETENTION` | 24h | — | Create/cancel/fulfill/bulk-accept. |
| `AUDIT_RETENTION` | 365 ngày | — | — |
| `ORDER_INTERNAL_TOKEN` | — | ⏳ chưa có | Token `checkout-service` dùng khi gọi `/internal/**`. |
| `CHECKOUT_SERVICE_BASE_URL` | — | ⏳ chưa có | Địa chỉ nội bộ. |
| `KAFKA_BOOTSTRAP_SERVERS`, `KAFKA_CONSUMER_GROUP_ID` | — | ⏳ chưa có | Convention Java ở `CONTRACT-MATRIX.md` §8. |

## 5. Enum & trạng thái

| Enum | Giá trị |
|---|---|
| `OrderStatus` | `PENDING_INVENTORY`, `PENDING_PAYMENT`, `CONFIRMED`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`. `PENDING_INVENTORY` chỉ cho COD chờ commit kho; `PENDING_PAYMENT` chỉ cho VNPAY. |
| `PaymentStatusProjection` | `PENDING`, `PENDING_COD`, `SUCCESS`, `FAILED`, `EXPIRED`, `REFUNDED`, `PARTIALLY_REFUNDED`. `EXPIRED` → đơn `PENDING_PAYMENT` chuyển `CANCELLED`. `PARTIALLY_REFUNDED` không đổi `OrderStatus`. |
| `InvoiceStatus` | `PENDING`, `ISSUED`, `VOIDED`. |
| `CancellationReason` | `BUYER_REQUEST`, `SELLER_REQUEST`, `PAYMENT_TIMEOUT`, `STOCK_FAILURE`, `SYSTEM`. |
| `HistoryEntryType` | `STATUS_CHANGED`, `AMOUNT_ADJUSTED`, `VOUCHER_ADJUSTED`, `DELIVERY_FAILED`. `VOUCHER_ADJUSTED` ghi `absorbed_amount` sau recalculate (§3.3), không hàm ý đã đổi số tiền đơn. |

Order state là source of truth của `order-service`; payment/shipment/inventory statuses chỉ là projection, client không tự set.

## 6. Event phát ra / lắng nghe

### 6.1 Event phát ra

| Topic | Event | Payload chính |
|---|---|---|
| `order.events.v1` | `order.created` | order/group, buyer, shop, items snapshot, total, payment method |
| `order.events.v1` | `order.confirmed` | order/group, `order_code`, `display_name`, `buyer` (`user_id`, `email`), shop, payment method, confirmed_at |
| `order.events.v1` | `order.paid` | order, `order_code`, `amount`, `buyer` (`user_id`, `email` có thể `null`), payment reference, paid_at |
| `order.events.v1` | `order.processing` | order, shop |
| `order.events.v1` | `order.shipped` | order, shipment reference |
| `order.events.v1` | `order.delivered` | order snapshot + `buyer` (`user_id`, `email`) + `items[]` (`product_id`, `sku_id`) + `delivered_at` — `buyer`/`items[]` là bắt buộc để Rating-Comment dựng eligibility |
| `order.events.v1` | `order.cancelled` | order, `order_code`, `buyer` (`user_id`, `email`), reason, cancelled_at, compensation action |

Publisher gửi value dưới dạng envelope `{event_id, schema_version, event_type, occurred_at, aggregate_type, aggregate_id, payload}`; các field nghiệp vụ nằm trong `payload`. Header Kafka cũng có `event_id`, `event_type`, `schema_version`. `order.confirmed` lấy `display_name` từ `address_snapshot.recipient_name` (fallback `Quý khách`) để đáp ứng template Notification; nếu product muốn tên buyer thay vì người nhận hàng thì cần bổ sung nguồn tên authoritative vào snapshot/contract.
| `invoice.events.v1` | `invoice.issued` | invoice/order/number, `order_code`, `buyer` (`user_id`, `email`), total, `invoice_url` |

Phân biệt bắt buộc giữa hai event dễ nhầm:

| Event | Nghĩa | VNPAY phát lúc | COD phát lúc | Dùng cho |
|---|---|---|---|---|
| `order.confirmed` | Đơn đã chốt, **được phép giao** | Sau `payment.succeeded` và Inventory `COMMITTED` | Sau Inventory `COMMITTED`, không phát lúc còn `PENDING_INVENTORY` | Fulfillment, email xác nhận đơn, hàng đợi seller |
| `order.paid` | **Tiền đã về** | Cùng lúc `order.confirmed` | Sau `DELIVERED`, khi capture tiền mặt | Đối soát, ledger, settlement |

Với VNPAY hai event trùng thời điểm; với COD chúng cách nhau cả vòng đời giao hàng. Consumer nào cần "đơn sẵn sàng giao" mà dùng `order.paid` sẽ bỏ sót toàn bộ đơn COD.

### 6.2 Payload chi tiết — `order.confirmed` / `order.paid` / `order.cancelled` / `invoice.issued` / `order.delivered`

Field `buyer` **đã chốt** cho các consumer cần recipient (đặc biệt Notification Service —
xem `notification-docs/docs/lld/notification.md` §6.2) — **gồm** `order.delivered`: `buyer.user_id` bắt buộc, `buyer.email`
optional (`null` cho phép ở event chỉ phát `IN_APP`, ví dụ `order.paid`). Field khác trong `payload`
lấy tên đúng theo response `GET /orders/{orderId}` (`docs/api/order.md` §3.1) và bảng `invoices` (`docs/db/order.md` §3.4).

**Field cho template Notification (bắt buộc, top-level trong `payload`).** Notification chỉ lấy key
**top-level** của `payload` có trong placeholder template (`TemplateService.pickAllowedFields`,
template seed ở `notification-service/src/infrastructure/persistence/seed.ts`), không đổi tên hay đọc
field lồng. Order chưa có code nên phát đúng tên placeholder mà Notification đang dùng:

| Event | Template | Field top-level bắt buộc | Lấy từ |
|---|---|---|---|
| `order.confirmed` | `order-success-v1` | `order_code`, `display_name` | `order_code` = `orders.order_number`; `display_name` = `recipient_name` trong `address_snapshot` |
| `order.paid` | `payment-received-v1` | `order_code`, `amount` | `amount` = số tiền đã thu cho đơn này (VND, integer) = `orders.grand_total` |
| `order.cancelled` | `order-cancelled-v1` | `order_code` | `orders.order_number` |
| `invoice.issued` | `invoice-issued-v1` | `order_code`, `invoice_url` | `invoice_url` = `invoices.pdf_url` (tên field trong event là `invoice_url`, không phải `pdf_url`) |

`order_number` vẫn giữ trong payload cho consumer khác; `order_code` mang **cùng giá trị**, chỉ để khớp template.

`order.confirmed`:

```json
{
  "order_id": "order-01912f91",
  "order_number": "TC-20260830-0001",
  "order_code": "TC-20260830-0001",
  "display_name": "Nguyễn Văn A",
  "checkout_group_id": "group-01912f90",
  "buyer": { "user_id": "user-01912f10", "email": "buyer@example.com" },
  "shop": { "shop_id": "shop-01912f31", "shop_name": "Anker Official" },
  "payment_method": "VNPAY",
  "confirmed_at": "2026-08-30T09:05:00Z"
}
```

`order.paid` (chỉ phát `IN_APP` — xem bảng phân biệt ở trên — nên `buyer.email` có thể `null`):

```json
{
  "order_id": "order-01912f91",
  "order_number": "TC-20260830-0001",
  "order_code": "TC-20260830-0001",
  "amount": 1094000,
  "buyer": { "user_id": "user-01912f10", "email": null },
  "payment_reference": "payment-01912f95",
  "paid_at": "2026-08-30T09:05:00Z"
}
```

`order.cancelled`:

```json
{
  "order_id": "order-01912f91",
  "order_number": "TC-20260830-0001",
  "order_code": "TC-20260830-0001",
  "buyer": { "user_id": "user-01912f10", "email": "buyer@example.com" },
  "reason": "Hết hàng",
  "cancelled_at": "2026-08-30T10:00:00Z"
}
```

> `compensation action` (nhắc ở bảng §6.1) chưa có schema field cụ thể — phụ thuộc seller
> cancel/refund policy chưa chốt (xem §8 mục 5), nên chưa đưa vào ví dụ JSON để tránh set field
> giả không đúng thực tế.

`invoice.issued`:

```json
{
  "invoice_id": "invoice-01912fb0",
  "order_id": "order-01912f91",
  "order_code": "TC-20260830-0001",
  "invoice_number": "INV-20260830-0001",
  "buyer": { "user_id": "user-01912f10", "email": "buyer@example.com" },
  "total_amount": 1094000,
  "invoice_url": "https://cdn.taca.vn/invoices/invoice-01912fb0.pdf",
  "issued_at": "2026-08-30T09:10:00Z"
}
```

`order.delivered`:

```json
{
  "event_id": "01912f99-7a1b-7c12-9c55-8b1c34a6d921",
  "schema_version": 1,
  "event_type": "order.delivered",
  "occurred_at": "2026-08-31T10:20:00Z",
  "aggregate_type": "ORDER",
  "aggregate_id": "order-01912f91",
  "payload": {
    "order_id": "order-01912f91",
    "buyer": { "user_id": "user-01912f10", "email": "buyer@example.com" },
    "items": [
      { "product_id": "product-01912f31", "sku_id": "sku-01912f33" },
      { "product_id": "product-01912f41", "sku_id": "sku-01912f43" }
    ],
    "delivered_at": "2026-08-31T10:20:00Z"
  }
}
```

### 6.3 Event lắng nghe

| Nguồn | Event | Xử lý |
|---|---|---|
| Payment-Wallet | `payment.succeeded`, `payment.failed`, `payment.refunded` | Update payment projection, transition order, commit/release Inventory. |
| Payment-Wallet | `payment.expired` | Order ở `PENDING_PAYMENT` chuyển sang `CANCELLED` (payment_status projection = `EXPIRED`); không hoàn kho nếu Inventory tự xử lý expire riêng qua `inventory.reservation.expired`. |
| Inventory | `inventory.reservation.created`, `inventory.reservation.committed`, `inventory.reservation.released`, `inventory.reservation.expired` | Reconcile order intent/reservation; không tự sửa quantity. Tên event lấy đúng catalog của Inventory — **không có** `reservation.confirmed`/`reservation.rejected`/`stock_committed`: reserve thành công/thất bại là kết quả **đồng bộ** của `POST /internal/inventory/reservations`, event chỉ dùng để reconcile khi mất response. |
| Shipment | `shipment.created`, `shipment.status_changed` | Update shipment projection/order status. |
| Shipment | `shipment.delivered` | Order chuyển `SHIPPED → DELIVERED`; cập nhật `delivered_at`. |
| Shipment | `shipment.failed` | Ghi nhận delivery failed vào timeline/shipment projection; **giữ** `OrderStatus = SHIPPED` (enum không có FAILED) — xử lý tiếp qua refund/return workflow ở Payment/Support, không tự đổi order status. |
| Auth User | `user.status_changed` (mock policy) | Chặn hành động account mới nếu suspended; không đổi order history. |

> Payment-Wallet phát result events có `event_type` header; `payment.cod_order_captured`/`payment.cod_order_failed` chứa `orderId`. Payload dùng camelCase (`paymentId.value`, `orderId.value`, `capturedAmount.amount`), header `event_id` là khóa dedupe. Order cập nhật COD theo từng order; không suy ra trạng thái của mọi đơn con từ aggregate event của cả nhóm.

`processed_events` dedupe bằng event ID/header của producer; event đến trễ hoặc lặp không được tạo thêm transition/commit. Order xử lý `payment.failed/expired` bằng hủy group và release, nhưng bỏ qua failure đến sau payment `SUCCESS`. Nếu success đến sau stock cancellation, Order tạo full refund intent. `payment.refunded` chỉ gán `REFUNDED` cho cả group khi Payment báo `newStatus=REFUNDED`; `PARTIALLY_REFUNDED` không gán sai từng order. Job timeout chỉ quét `PENDING_PAYMENT`, đọc Payment trước khi kết luận failure; Payment còn `PENDING` thì giữ nguyên để đối soát, không hủy chỉ vì TTL Order qua hạn.

## 7. Mã lỗi

⏳ Chưa có code: mọi mã dưới đây là thiết kế. Mã `CART_*` và `CHECKOUT_*` (trước là `ORDER_CART_*`, `ORDER_VOUCHER_*`…) chuyển sang service tương ứng.

| Mã | HTTP | Ý nghĩa |
|---|---:|---|
| `ORDER_INVALID_INPUT` | 400 | Payload/query sai. |
| `ORDER_UNAUTHENTICATED` | 401 | Thiếu login hoặc token nội bộ. |
| `ORDER_FORBIDDEN` | 403 | Không thuộc buyer/shop scope. |
| `ORDER_NOT_FOUND` | 404 | Đơn không tồn tại hoặc không thuộc actor (anti-enumeration). |
| `ORDER_STATE_INVALID` | 409 | Transition không hợp lệ. |
| `ORDER_CANCEL_NOT_ALLOWED` | 409 | Đã shipping hoặc policy không cho huỷ. |
| `ORDER_VERSION_CONFLICT` | 409 | `version` trong body cũ. |
| `ORDER_IDEMPOTENCY_CONFLICT` | 409 | Key dùng lại với payload khác. |
| `ORDER_EXPORT_TOO_LARGE` | 400 | Vượt `ORDER_EXPORT_MAX_ROWS`. |
| `ORDER_INVOICE_NOT_READY` | 409 | Invoice chưa issued. |
| `ORDER_DEPENDENCY_UNAVAILABLE` | 503 | Shipment/Inventory down ở thao tác đồng bộ (fulfill, carriers). |
| `ORDER_INTERNAL_ERROR` | 500 | Lỗi chưa phân loại. |
| `SHIPMENT_CARRIER_UNAVAILABLE_FOR_ORDER` | 400 | Pass-through nguyên trạng từ Shipment (`docs/api/order.md` §3.4). |

## 8. Giả định & câu hỏi mở

| # | Nội dung | Ảnh hưởng nếu sai | Cần ai xác nhận |
|---|---|---|---|
| 1 | Đã chốt (2026-11-01): `order-service` gồm order + invoice; nhận tạo đơn qua REST từ Checkout; gọi Checkout khi huỷ đơn con. | — | Đã đóng |
| 2 | `order-service` là caller `ORDER_COMMERCE` duy nhất của Payment-Wallet; transport service-auth của Payment (`InternalCallerContext`) vẫn là contract mở. | Khi chốt transport, cấu hình cho `order-service`. | Architecture |
| 3 | Repo được chốt tên `order-service`; local repository đã khởi tạo. Remote URL chưa được cấu hình. | Cần thêm remote khi repository host được tạo/chốt. | Tech lead |
| 4 | Một checkout nhiều shop split thành đơn con theo shop. | Ảnh hưởng voucher, shipment, invoice. | Product owner |
| 5 | Buyer huỷ được trước shipping; seller cancel policy cần rule chi tiết. Return/dispute **ngoài v1** — service `dispute` (v1.1); nếu cần sớm làm module trong `order-service` (quyết định 2026-09-18). | Ảnh hưởng refund/stock release. | Product/Finance |
| 6 | Đã chốt (2026-11-01, đóng S11): recalculate không đổi số tiền đơn còn lại vì Payment-Wallet không sửa được `amount`; mã không còn đủ điều kiện thì sàn chịu (`absorbed_amount`). Hạn chế còn lại: Payment-Wallet chưa có API huỷ `PaymentOrder` COD của **đơn bị huỷ**, nên dòng đó nằm ở `PENDING_COD` (không có `shipment.delivered`). | Đối soát Payment thấy dòng COD treo của đơn đã huỷ; không lệch tiền vì chưa capture. | Payment owner |
| 7 | Thuế: snapshot theo danh mục từ Checkout; tax authority/provider chưa chốt; invoice PDF provider chưa chốt. | Ảnh hưởng invoice compliance, `pdf_url`. | Finance/DevOps |
| 8 | COD tạo ở `PENDING_INVENTORY`; V002 lưu commit intent/deadline; chỉ `COMMITTED` mới `CONFIRMED`, `EXPIRED` thì hủy/bù trừ. Không gia hạn TTL trong contract hiện tại. | Worker retry/reconciliation xử lý intent; Checkout cần hiển thị trạng thái chờ. | Contract đã chốt |
| 9 | Shipment create có thể trả `202 PENDING_RECONCILIATION`; Order API mới mô tả nhánh `200 SHIPPED` có tracking. Chưa chốt response và reconcile khi carrier outcome mơ hồ. | Có thể đánh dấu đã ship hoặc retry create sai. | Order/Shipment owners |
| 10 | Trigger phát hành invoice/PDF và thời điểm gửi invoice email chưa chốt; test COD-07 hiện nói gửi hoá đơn ngay lúc checkout trong khi invoice khởi tạo `PENDING`. | Test và Notification mong đợi sai thời điểm. | Finance/Order/Notification owners |
| 11 | Payment xử lý failed/expired/late signed success và ghi refund `REQUESTED`. Chưa có contract VNPAY refund authoritative; Finance đối soát kết quả thật. Local expiry không chứng minh provider chưa capture. | Không gán refund `SUCCESS` hoặc kết luận provider chưa thu tiền chỉ từ local timeout. | Payment/Finance owners |
| 12 | Stock failure dùng release/refund intents cho cả group; hủy từng order có intent và amount riêng, voucher recalculate, partial refund hoặc COD child void theo policy tương ứng. | Refund `REQUESTED` chờ đối soát; không dùng chung số tiền toàn group cho hủy một order. | Order/Inventory/Payment owners |
