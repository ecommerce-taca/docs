# Integration contract Checkout

Tài liệu này mô tả contract đang được dùng trong code Checkout. Xem [API](api/checkout.md), [voucher API](api/voucher.md) và [sequence diagram](sequence.md) để tích hợp FE. Phạm vi E2E qua Gateway, Payment và Shipment thật còn ở [release](release.md).

| Caller → Callee | Endpoint và dữ liệu chính | Chủ sở hữu kết quả |
|---|---|---|
| Checkout → Cart | `GET /api/v1/internal/carts/{buyerUserId}?item_ids=...` trả cart ID, item ID/revision, product/SKU/shop, giá snapshot. `POST /api/v1/internal/carts/{buyerUserId}/checked-out` nhận group, item ID và `expected_item_revisions`. | Cart chỉ xóa những dòng còn đúng revision. Cleanup có outbox để retry. |
| Checkout → Catalog | `GET /api/v1/products/{productId}` trả SKU, giá VND, trạng thái và VAT. | Checkout tính lại giá, không tin tổng tiền FE gửi. |
| Checkout → Auth | `GET /api/v1/internal/checkout-buyers/{buyerId}/addresses/{addressId}` và `GET /api/v1/internal/shops/{shopId}/pickup-address`. | Auth xác minh địa chỉ thuộc buyer và trả snapshot lấy hàng. |
| Checkout → Inventory | `GET /internal/inventory/availability?sku_ids=...`; `POST /internal/inventory/reservations` với `order_intent_id=order_id`, `expires_at`, `items` và key cố định; `POST /internal/inventory/reservations/{id}/release`. | Mỗi đơn con có một reservation. Checkout release chỉ khi Order chưa tạo đơn hoặc fence trả `ABORTED`. |
| Checkout → Shipment | `POST /api/v1/internal/shipping/quote` với hai address snapshot, item và carrier. | Shipment trả phí và thời hạn quote. Lỗi quote không được chuyển thành phí 0. |
| Checkout → Order | `POST /internal/orders`, `GET /internal/orders?checkout_group_id=...`, `POST /internal/orders/checkout-groups/{id}/abort`. | Order tạo đơn, quản lý trạng thái và payment action. Abort fence ngăn create đến muộn. |
| Order → Checkout | `POST /internal/checkout-groups/{id}/recalculate` với key và tập đơn hủy/còn lại. | Checkout cập nhật voucher redemption và trả phân bổ còn hiệu lực. |
| Order → Payment | Order gửi yêu cầu tạo payment COD hoặc VNPAY và xử lý các event kết quả. | Order là caller của Payment. Checkout không gọi Payment trực tiếp. |

Mọi lời gọi nội bộ dùng `X-Internal-Service-Token` của callee và envelope `{data,meta}`. Các request có side effect dùng ID/key cố định khi retry. Giá trị tiền là số nguyên VND. Checkout lưu snapshot, quote token và request body gửi Order trước lần gọi đầu tiên.

## Quy tắc thất bại

| Trường hợp | Hành vi |
|---|---|
| Giá hoặc tồn kho thay đổi trước place | Nạp lại Cart/Catalog/Inventory, xác minh quote token; FE lấy preview mới. |
| Reserve thiếu kho | Release reservation đã giữ và voucher, ghi group `FAILED`, trả `CHECKOUT_STOCK_UNAVAILABLE`. |
| Không rõ Order đã tạo đơn hay chưa | Giữ group `RECONCILING`, retry cùng body và group ID. Khi quá deadline, hỏi abort fence. Chỉ release khi fence là `ABORTED`. |
| Order đã tạo đơn | Checkout redeem voucher và trả response. Order sở hữu commit/release tồn kho sau đó. |
| Payment VNPAY tạm lỗi | Order giữ đơn `PENDING_PAYMENT`, trả `payment_next_action.type=RETRY_LATER`. Checkout chuyển nguyên trạng cho FE. |
| COD vừa tạo đơn | Order ban đầu `PENDING_INVENTORY`, Payment `PENDING_COD`; response tạo đơn chưa chứng minh kho đã commit. |
| Mất response tới FE | Retry cùng `Idempotency-Key` và body. Key trùng body khác trả conflict; group đang đối soát trả `CHECKOUT_IN_PROGRESS`. |
| Hủy đơn | Order gọi recalculate. Voucher được release hoặc giảm phần dùng theo snapshot; tiền của đơn còn lại giữ nguyên. |

Preview không giữ kho hoặc lượt voucher. Place giữ voucher trong transaction lưu group, reserve từng đơn con rồi tạo Order. Voucher trở thành redeemed khi group hoàn tất. Idempotency key place gắn với buyer và request hash, được lưu ít nhất 24 giờ; saga đang phục hồi không bị xóa. Gateway cần xác minh JWT thật, gỡ header actor do client gửi và chặn route nội bộ trước khi mở cho FE.
