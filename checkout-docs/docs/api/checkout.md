# API Spec — Checkout Service

## Ghi chú nghiệm thu Giai đoạn 9

Route công khai cần Gateway inject actor và `X-Gateway-Service-Token`. Các route internal cần `X-Internal-Service-Token` và phải bị chặn ở Gateway. Preview trả `quote_token`; place yêu cầu token và `Idempotency-Key`. Sau mất response, truy vấn status theo group nếu đã biết group ID, hoặc retry cùng key và body. Xem [integration contract](../integration-contract.md), [sequence diagram](../sequence.md) và [hướng dẫn triển khai](../release.md).

> Nguồn: `docs/lld/checkout.md` · `docs/db/checkout.md` · `docs/test/checkout.md` · Code: checkout-service · Xem trạng thái nghiệm thu tại [release](../release.md)
> Trạng thái triển khai: Đã có mã Checkout cho các giai đoạn 1–8. Giai đoạn 9 đang nghiệm thu tích hợp; xem release.md.
> Base path: `/api/v1` · Spring Boot/Java 25 · Auth qua Gateway · `X-Request-ID`/W3C trace dùng chuẩn chung

Tài liệu này là **tổng quan** API của Checkout Service và chi tiết endpoint checkout. Chi tiết endpoint voucher ở `docs/api/voucher.md`.

## 1. Quy ước API chung

| Mục | Quy định |
|---|---|
| Auth | Endpoint buyer/seller/admin cần JWT (Gateway verify), riêng `GET /vouchers` auth tuỳ chọn. Endpoint `/internal/**` bắt buộc `X-Internal-Service-Token` khớp `CHECKOUT_INTERNAL_TOKEN`; Gateway không expose. |
| Request ID | `X-Request-ID` tối đa 64; Gateway tạo/propagate. |
| Trace | `traceparent` hợp lệ được chuyển sang Cart/Order/Product/Inventory/Shipment/Auth; không ghi nhận `tracestate` hoặc trace Kafka trong code Checkout hiện tại. |
| Actor context | `X-User-ID`, `X-User-Roles`, `X-User-Permissions`, `X-User-Shop-Scope`, `X-MFA-Step-Up` do Gateway inject (client không gửi được). |
| Timestamp | ISO-8601 UTC; DB UTC `DATETIME(6)`. |
| Money | Integer VND, `currency=VND`; không float. |
| Pagination | `page` từ 1, `size` mặc định 20, max 100; meta trả `request_id,page,size,total,total_pages`. |
| Idempotency | `Idempotency-Key` bắt buộc với `POST /checkout`, voucher mutation và recalculate; giữ ít nhất 24h, không xoá khi saga còn phục hồi. |
| Response | `{data,meta:{request_id}}`; error `{error:{code,message,details,trace_id}}`. |
| Log | JSON theo LLD §2.1; không log token/address/payload giỏ. |
| Retry | Gateway không retry mutation; service dùng saga/idempotency. |

## 2. Danh sách endpoint

| # | Method + path | Quyền | Mục đích | Trạng thái |
|---:|---|---|---|---|
| 1 | `GET /checkout/shipping-fee` | Buyer | Preview shipping fee. | ✅ Có code, chờ E2E |
| 2 | `POST /checkout/preview` | Buyer | Tính preview tổng tiền. | ✅ Có code, chờ E2E |
| 3 | `POST /checkout` | Buyer + Idempotency | Giữ voucher, reserve Inventory, tạo đơn ở `order-service`. | ✅ Có code, chờ E2E |
| 4 | `GET /vouchers/validate` | Buyer | Preview một mã trên giỏ. | ✅ Có code, chờ E2E |
| 5 | `GET /vouchers` | Public (auth tuỳ chọn) | Danh sách voucher khả dụng. | ✅ Có code, chờ E2E |
| 6 | `GET /vouchers/redemptions` | Buyer | Lịch sử voucher đã dùng + tổng tiết kiệm. | ✅ Có code, chờ E2E |
| 7 | `POST /seller/vouchers` | Seller | Tạo shop voucher. | ✅ Có code, chờ E2E |
| 8 | `GET /seller/vouchers` | Seller | List voucher của shop. | ✅ Có code, chờ E2E |
| 9 | `PUT /seller/vouchers/{voucherId}` | Seller | Sửa voucher. | ✅ Có code, chờ E2E |
| 10 | `DELETE /seller/vouchers/{voucherId}` | Seller | Soft inactivate. | ✅ Có code, chờ E2E |
| 11 | `POST /admin/vouchers` | Admin (`VOUCHER_MANAGE`) | Tạo platform/freeship voucher. | ✅ Có code, chờ E2E |
| 12 | `GET /admin/vouchers` | Admin (`VOUCHER_MANAGE`) | List + usage metric. | ✅ Có code, chờ E2E |
| 13 | `PUT /admin/vouchers/{voucherId}` | Admin (`VOUCHER_MANAGE`) | Sửa voucher. | ✅ Có code, chờ E2E |
| 14 | `DELETE /admin/vouchers/{voucherId}` | Admin (`VOUCHER_MANAGE`) | Soft inactivate/archive. | ✅ Có code, chờ E2E |
| 15 | `POST /internal/checkout-groups/{checkoutGroupId}/recalculate` | Internal (`order-service`) | Tính lại voucher khi huỷ đơn con. | ✅ Có code, chờ E2E |
| 16 | `GET /health/live` | Internal/ops | Liveness process-only (Gateway active healthcheck). | ✅ Có code, chờ E2E |
| 17 | `GET /health/ready` | Internal/ops | Readiness MySQL/Kafka. | ✅ Có code, chờ E2E |
| 18 | `GET /checkout/{checkoutGroupId}/status` | Buyer | Trạng thái đơn và payment action hiện tại. | ✅ Có code, chờ E2E |

Chi tiết #4–#14 ở `docs/api/voucher.md`. Path buyer/seller/admin giữ nguyên như thời Order-Commerce; Gateway chỉ đổi upstream.

## 3. Chi tiết endpoint

### 3.1 `GET /checkout/shipping-fee`

| Query | Kiểu | Bắt buộc | Ràng buộc |
|---|---|---|---|
| `from_shop_id` | string | Có | — |
| `to_address_id` | string | Có | Phải thuộc buyer, nếu không → `400 CHECKOUT_ADDRESS_INVALID` |
| `items` | array | Có | Lặp query `items=product_id:sku_id:quantity`, tối đa 100 dòng |

```json
{
  "data": {
    "shipping_fee": 32000,
    "currency": "VND",
    "estimate": { "min_days": 2, "max_days": 4 },
    "quote_expires_at": "2026-08-30T09:30:00Z"
  },
  "meta": { "request_id": "01912fa2-7a1b-7c12-9c55-8b1c34a6d921" }
}
```

Giá lấy từ Shipment `POST /api/v1/internal/shipping/quote` (`shipment-docs/docs/api/shipment.md` §3.2; header `X-Internal-Service-Token`). Dependency down → `503 CHECKOUT_DEPENDENCY_UNAVAILABLE` (UI phải cho retry, không tự đặt fee = 0).

Checkout đọc Catalog theo product_id để xác minh SKU thuộc shop và lấy title cho quote. Truyền địa chỉ buyer và pickup snapshot từ Auth User. Quote có fee null thì trả 503.

### 3.2 `POST /checkout/preview`

Tính lại toàn bộ tiền trước khi đặt. **Không reserve kho, không charge.**

| Field | Kiểu | Bắt buộc | Ràng buộc |
|---|---|---|---|
| `cart_id` | string | Có | Thuộc buyer |
| `selected_item_ids` | string[] | Có | 1–100 phần tử, thuộc cart |
| `address_id` | string | Có | Thuộc buyer |
| `voucher_ids` | string[] | Không | `voucher_id` lấy từ `GET /vouchers` hoặc `GET /vouchers/validate` (`docs/api/voucher.md`). Tối đa 1 voucher mỗi `scope`; giỏ nhiều shop được nhiều voucher `SHOP`. Không áp được → `warning`, không lỗi |

```json
{
  "data": {
    "shops": [
      {
        "shop_id": "shop-01912f31",
        "shop_name": "Anker Official",
        "items": [
          {
            "item_id": "item-1",
            "product_id": "product-01912f31",
            "sku_id": "sku-01912f33",
            "title": "Sạc Anker 65W",
            "variant_label": "Đen / 65W",
            "unit_price": 590000,
            "quantity": 2,
            "line_total": 1180000,
            "available_qty": 7
          }
        ],
        "subtotal": 1180000,
        "shipping_fee": 32000,
        "discount": 118000,
        "shop_total": 1094000
      }
    ],
    "quote_token": "<signed-preview-token>",
    "summary": {
      "subtotal": 1180000,
      "shipping_fee": 32000,
      "discount": 118000,
      "tax": 0,
      "grand_total": 1094000,
      "currency": "VND"
    },
    "warnings": [
      { "code": "PRICE_CHANGED", "item_id": "item-1", "old_price": 620000, "new_price": 590000 }
    ],
    "expires_at": "2026-08-30T09:10:00Z"
  },
  "meta": { "request_id": "01912fa3-7a1b-7c12-9c55-8b1c34a6d921" }
}
```

`warnings` không tạo đơn; UI hiển thị để buyer xác nhận lại. Mã warning: `PRICE_CHANGED`, `STOCK_LOW`, `ITEM_UNAVAILABLE`, `VOUCHER_NOT_APPLICABLE`. Khi place, item không còn bán trả 409 CHECKOUT_PRODUCT_UNAVAILABLE; buyer phải sửa lựa chọn.

### 3.3 `POST /checkout`

Headers: `Idempotency-Key` bắt buộc. Request gồm `quote_token` từ preview để xác nhận giá và phí đã hiển thị. Ví dụ

```json
{
  "cart_id":"cart-01912f80",
  "selected_item_ids":["item-1","item-2"],
  "address_id":"address-1",
  "payment_method":"VNPAY",
  "quote_token":"<signed-preview-token>",
  "voucher_ids":["vch-01912fc7","vch-01912fc3","vch-01912fc9"]
}
```

`voucher_ids` dùng **id**, không dùng mã: `code` chỉ unique trong `(scope, shop_id)` nên hai shop có thể cùng có `SAVE10`, và `PLATFORM`/`FREESHIP` có thể trùng mã nhau. Buyer nhập mã tay thì FE gọi `validate` để lấy `voucher_id` trước. `voucher_ids` là mảng theo mô hình 3 slot ở `docs/lld/voucher.md` §3.2: tối đa 1 mã `PLATFORM`, tối đa 1 mã `FREESHIP`, và tối đa 1 mã `SHOP` **cho mỗi shop** trong `selected_item_ids`. Vì vậy độ dài tối đa là `2 + số shop được chọn` (giỏ 1 shop → tối đa 3; giỏ 3 shop → tối đa 5). Vượt giới hạn này luôn có hai mã cùng slot → `400 CHECKOUT_VOUCHER_SLOT_CONFLICT`.

| Lỗi | HTTP | Khi nào |
|---|---:|---|
| `CHECKOUT_VOUCHER_SLOT_CONFLICT` | 400 | Hai mã cùng `scope` (2 mã `PLATFORM`, hoặc 2 mã `SHOP` cho cùng một shop) |
| `CHECKOUT_VOUCHER_INVALID` | 400 | Mã không tồn tại / hết hạn / sai trạng thái |

Mã hợp lệ nhưng không áp được cho giỏ này (sai shop, chưa đủ `min_order`) **không** chặn đặt hàng: mã đó bị bỏ qua và trả `warning VOUCHER_NOT_APPLICABLE` kèm `code` để UI hiển thị.

`payment_method` nhận `VNPAY` hoặc `COD`. Hai giá trị này cho ra hai response khác nhau về `status` — FE phải xử lý cả hai.

Response `201` — **VNPAY** (chờ thanh toán):

```json
{"data":{"checkout_group_id":"group-1","orders":[{"order_id":"order-1","order_number":"TC-20260830-0001","shop_id":"shop-1","status":"PENDING_PAYMENT","reservation_id":"reservation-1","payment_status":"PENDING"}],"payment_next_action":{"type":"VNPAY_QR","payment_id":"payment-1"},"reservation_expires_at":"2026-08-30T09:15:00Z"},"meta":{"request_id":"01912f81"}}
```

Response `201` — **COD** (đơn chốt ngay):

```json
{"data":{"checkout_group_id":"group-2","orders":[{"order_id":"order-2","order_number":"TC-20260830-0002","shop_id":"shop-1","status":"PENDING_INVENTORY","reservation_id":"reservation-2","payment_status":"PENDING_COD"}],"payment_next_action":{"type":"NONE"},"reservation_expires_at":"2026-08-30T09:15:00Z"},"meta":{"request_id":"01912f82"}}
```

| Field | VNPAY | COD |
|---|---|---|
| `status` | `PENDING_PAYMENT` | `PENDING_INVENTORY` cho đến khi Order xác nhận commit |
| `payment_status` | `PENDING` | `PENDING_COD` |
| `payment_next_action.type` | `VNPAY_QR` | `NONE` |
| `reservation_expires_at` | timestamp | timestamp thực khi tạo đơn |

Checkout đọc lại Product/giá, giữ lượt voucher, reserve Inventory rồi gọi `order-service` `POST /internal/orders` (saga ở `docs/lld/checkout.md` §3.3). Inventory được reserve **riêng cho từng đơn con** nên mỗi phần tử `orders[]` có `reservation_id` riêng. Reserve fail ở bất kỳ shop nào thì không tạo đơn, release các reservation đã giữ và nhả voucher; retry cùng `Idempotency-Key` trả cùng response. Retry trong lúc kết quả tạo đơn chưa rõ (group `RECONCILING`) → `409 CHECKOUT_IN_PROGRESS`. `order_id`, `order_number`, `status`, `payment_status`, `payment_next_action` lấy nguyên từ response của `order-service`.

Với COD, Order lưu commit intent và xác nhận sau khi Inventory trả COMMITTED. FE không hiển thị đồng hồ đếm ngược thanh toán cho COD. Response 201 chưa bảo đảm đơn đã CONFIRMED.

Nếu Payment-Wallet lỗi khi `order-service` tạo payment cho đơn VNPAY, đơn vẫn được tạo và `payment_next_action.type = "RETRY_LATER"`; FE hiển thị đơn chờ thanh toán, đơn tự huỷ khi hết hạn (`docs/lld/checkout.md` §3.3).

### 3.4 `POST /internal/checkout-groups/{checkoutGroupId}/recalculate`

Gọi bởi `order-service` sau khi huỷ một hoặc nhiều đơn con. Headers: `X-Internal-Service-Token`, `Idempotency-Key` (`cancel-{order_id}`).

```json
{
  "cancelled_order_ids": ["order-01912f92"],
  "remaining_orders": [
    { "order_id": "order-01912f91", "payment_captured": false }
  ]
}
```

Response `200`:

```json
{
  "data": {
    "checkout_group_id": "group-01912f90",
    "orders": [
      {
        "order_id": "order-01912f91",
        "amounts": {
          "subtotal": 800000,
          "shop_discount": 300000,
          "platform_discount": 111111,
          "shipping_fee": 30000,
          "freeship_discount": 30000,
          "discount": 411111,
          "tax": 35354,
          "grand_total": 388889
        },
        "items": [
          { "order_item_id": "oi-01912f9a", "discount_allocated": 256944, "tax_amount": 22096 },
          { "order_item_id": "oi-01912f9b", "discount_allocated": 154167, "tax_amount": 13258 }
        ],
        "applied_vouchers": [
          { "voucher_id": "vch-01912fc3", "scope": "SHOP", "code": "APPLE300K", "discount_amount": 300000 },
          { "voucher_id": "vch-01912fc7", "scope": "PLATFORM", "code": "TACA200K", "discount_amount": 111111 },
          { "voucher_id": "vch-01912fc9", "scope": "FREESHIP", "code": "FREESHIPMAX", "discount_amount": 30000 }
        ],
        "absorbed_amount": 111111,
        "adjustment": "VOUCHER_ADJUSTMENT_ABSORBED"
      }
    ],
    "released_vouchers": [],
    "redemption_updates": [
      { "voucher_id": "vch-01912fc7", "code": "TACA200K", "discount_amount_before": 200000, "discount_amount_after": 111111 },
      { "voucher_id": "vch-01912fc9", "code": "FREESHIPMAX", "discount_amount_before": 60000, "discount_amount_after": 30000 }
    ]
  },
  "meta": { "request_id": "01912fd0-7a1b-7c12-9c55-8b1c34a6d921" }
}
```

- **v1: số tiền của đơn còn lại không đổi** (`amounts`, `items[]`, `applied_vouchers` trả đúng giá trị đang có), vì Payment-Wallet đã chốt `orders[].amount` lúc tạo payment và không có API sửa. Quy tắc đầy đủ ở `docs/lld/voucher.md` §3.3. Nhờ vậy `grand_total`, `cod_amount` gửi Shipment và số Payment capture luôn bằng nhau.
- Phần giảm `PLATFORM`/`FREESHIP` của đơn bị huỷ được trả lại (redemption giảm, xem `redemption_updates`), **không** chuyển sang đơn còn lại. Mã `SHOP` của đơn bị huỷ nằm trong `released_vouchers`.
- `absorbed_amount` > 0 khi mã đơn còn lại đang dùng không còn đủ `min_order` trên base mới: buyer vẫn được giảm, sàn chịu; `adjustment = VOUCHER_ADJUSTMENT_ABSORBED`. Không có gì đổi thì `absorbed_amount = 0`, `adjustment = "NONE"`. `absorbed_amount` chỉ để Finance đối soát, **không** nằm trong công thức `grand_total`.
- `payment_captured` chỉ ghi audit, v1 không dùng để tính.
- `remaining_orders` rỗng (huỷ cả nhóm) → `orders=[]`, mọi voucher trong `released_vouchers`.
- Group không tồn tại → `404 CHECKOUT_GROUP_NOT_FOUND`; gọi lặp cùng key trả cùng response; cùng key khác body → `409 CHECKOUT_IDEMPOTENCY_CONFLICT`.

Ví dụ trên là nhóm golden `CO-CALC-01` (COD) sau khi huỷ đơn Shop B, giả định `TACA200K` có `min_order` 900.000: base còn 500.000 nên mã không còn đủ điều kiện, nhưng đơn Shop A vẫn giữ 111.111 đã phân bổ (sàn chịu). Phần 88.889 của Shop B và 30.000 freeship của Shop B được trả lại cho redemption. Shop B không có mã `SHOP` nên `released_vouchers` rỗng.

## 4. Mã lỗi chung

Bảng đầy đủ ở `docs/lld/checkout.md` §7 (prefix `CHECKOUT_`, đổi từ `ORDER_` ngày 2026-11-01). Endpoint checkout trả: `CHECKOUT_FORBIDDEN`, `CHECKOUT_CART_EMPTY`, `CHECKOUT_PRODUCT_UNAVAILABLE`, `CHECKOUT_PRICE_CHANGED`, `CHECKOUT_STOCK_UNAVAILABLE`, `CHECKOUT_RESERVATION_EXPIRED`, `CHECKOUT_VOUCHER_INVALID`, `CHECKOUT_VOUCHER_SLOT_CONFLICT`, `CHECKOUT_VOUCHER_LIMIT_REACHED`, `CHECKOUT_ADDRESS_INVALID`, `CHECKOUT_IDEMPOTENCY_CONFLICT`, `CHECKOUT_IN_PROGRESS`, `CHECKOUT_DEPENDENCY_UNAVAILABLE`.

## 5. Giả định & câu hỏi mở

| # | Nội dung | Ảnh hưởng nếu sai | Cần ai xác nhận |
|---|---|---|---|
| 1 | `POST /checkout` tạo đơn qua `order-service` sau Inventory reserve; Payment do `order-service` gọi. | Ảnh hưởng saga/compensation/payment UX. | Order/Payment/Inventory owner |
| 2 | Multi-shop checkout split đơn theo shop, chung `checkout_group_id`. | Ảnh hưởng invoice/shipment/voucher. | Product owner |
| 3 | Shipping fee dùng Shipment quote; carrier thật chưa có adapter. | Ảnh hưởng total/timeout. | Shipment owner |
| 4 | Đã chốt: 3 slot voucher (`PLATFORM`/`SHOP`/`FREESHIP`), thứ tự shop→platform→freeship (`docs/lld/checkout.md` §3.2). | — | Đã đóng |
| 5 | Seller cancel/refund policy chưa đủ trong HLD. | Ảnh hưởng recalculate/compensation. | Product/Finance |

### Quy tắc tích hợp

- Khi đặt, địa chỉ được đọc qua Auth User `GET /api/v1/internal/checkout-buyers/{buyerId}/addresses/{addressId}` với token nội bộ. 404 được ánh xạ thành lỗi địa chỉ không hợp lệ. `district` có thể null. Buyer ID lấy từ Gateway.
- Nếu một shop có `cod_enabled=false`, trả 409 `CHECKOUT_COD_UNAVAILABLE` trước khi giữ kho.
- Giá trị thuế null từ Catalog và phí ship null từ Shipment trả 503 `CHECKOUT_DEPENDENCY_UNAVAILABLE`. Thuế 0 và phí 0 chỉ hợp lệ khi nguồn trả rõ số 0.
- Replay cùng key trả response place đã lưu. Sau `RETRY_LATER`, FE gọi `GET /checkout/{checkoutGroupId}/status` để lấy payment action hiện tại.
- Sau deadline, chỉ nhả kho/voucher khi Order xác nhận abort fence `ABORTED`; xem LLD §9.2–9.3.

### 3.5 `GET /checkout/{checkoutGroupId}/status`

Buyer chỉ đọc group thuộc mình. Checkout gọi Order lookup và trả `{data:{checkout_group_id,orders,payment_next_action},meta}`. Nếu chưa có QR, trả `RETRY_LATER`; COD trả `NONE`. Group đang phục hồi trả 409 CHECKOUT_IN_PROGRESS. Không tạo payment hoặc thay đổi đơn.
