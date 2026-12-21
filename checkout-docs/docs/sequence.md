# Luồng Checkout thực tế

API chi tiết nằm ở [checkout](api/checkout.md) và [voucher](api/voucher.md). Sơ đồ dưới đây mô tả code hiện tại của Checkout và ranh giới trách nhiệm với Order. Gateway và FE vẫn chờ nghiệm thu tích hợp.

## Preview và đặt hàng

```mermaid
sequenceDiagram
    actor Buyer
    participant Gateway
    participant Checkout
    participant Cart
    participant Auth
    participant Catalog
    participant Inventory
    participant Shipment
    participant Order
    participant Payment

    Buyer->>Gateway: POST /api/v1/checkout/preview + JWT
    Gateway->>Checkout: Actor đã xác minh + gateway token
    Checkout->>Cart: GET giỏ theo buyer và item_ids
    Checkout->>Auth: Địa chỉ buyer và pickup của từng shop
    loop Mỗi dòng giỏ
        Checkout->>Catalog: GET /api/v1/products/{productId}
    end
    Checkout->>Inventory: GET availability theo SKU
    loop Mỗi shop
        Checkout->>Shipment: POST quote vận chuyển
    end
    Checkout-->>Buyer: Giá server, warnings, quote_token

    Buyer->>Gateway: POST /api/v1/checkout + Idempotency-Key
    Gateway->>Checkout: Actor đã xác minh + gateway token
    Checkout->>Checkout: Kiểm key, nạp lại snapshot, xác minh quote_token
    Checkout->>Checkout: Lưu group và voucher hold
    loop Mỗi đơn con
        Checkout->>Inventory: Reserve với order_intent_id = order_id
    end
    Checkout->>Checkout: Lưu nguyên body tạo Order
    Checkout->>Order: POST /internal/orders, key = checkout_group_id
    Order->>Payment: Tạo payment COD/VNPAY
    Order-->>Checkout: Orders và payment_next_action
    Checkout->>Checkout: Redeem voucher, lưu response, outbox
    Checkout->>Cart: checked-out với item revision
    Checkout-->>Buyer: 201, checkout_group_id, orders, payment_next_action
```

Checkout chỉ truyền phương thức thanh toán và số tiền sang Order. Order sở hữu lời gọi Payment, trạng thái thanh toán, invoice và việc commit hoặc release kho sau khi đơn đã được tạo. Với VNPAY, Payment tạm lỗi có thể trả `payment_next_action.type=RETRY_LATER`; Order giữ trạng thái `PENDING_PAYMENT` để phục hồi hoặc hủy khi hết hạn. Với COD, trạng thái ban đầu của đơn là `PENDING_INVENTORY` và payment là `PENDING_COD`.

## Thất bại, mất response và huỷ

```mermaid
sequenceDiagram
    participant Buyer
    participant Checkout
    participant Inventory
    participant Order
    participant Worker

    Checkout->>Inventory: Reserve từng đơn con
    alt Thiếu tồn kho trước khi tạo Order
        Inventory-->>Checkout: Stock unavailable
        Checkout->>Inventory: Release các reservation đã giữ
        Checkout->>Checkout: Release voucher, ghi FAILED
        Checkout-->>Buyer: 409 CHECKOUT_STOCK_UNAVAILABLE
    else Response Order mất hoặc kết quả chưa rõ
        Checkout->>Checkout: Ghi RECONCILING, giữ intent và key
        Checkout-->>Buyer: 409 CHECKOUT_IN_PROGRESS
        Worker->>Order: Replay create cùng group/body hoặc abort fence khi hết hạn
        alt Fence = ABORTED
            Worker->>Inventory: Release từng reservation
            Worker->>Checkout: Release voucher, ghi FAILED
        else Fence = CREATED
            Worker->>Order: Replay create để lấy response gốc
            Worker->>Checkout: Hoàn tất group và outbox
        end
    end
    Buyer->>Checkout: Retry cùng Idempotency-Key và body
    Checkout-->>Buyer: Kết quả đã lưu hoặc CHECKOUT_IN_PROGRESS
```

Sau khi Order đã tạo đơn, Order quyết định commit hoặc release tồn kho theo vòng đời đơn. Khi hủy một phần hoặc toàn bộ, Order gọi `POST /internal/checkout-groups/{id}/recalculate`; Checkout tính lại phần voucher sử dụng và trả kết quả idempotent theo key. Checkout không tự thay đổi số tiền của những đơn còn lại.

## Điều kiện tích hợp FE

FE phải gửi ID dòng giỏ và `voucher_ids`, dùng `quote_token`, giữ `Idempotency-Key` khi retry và hiển thị tiền từ response server. Sau mất response, dùng `GET /api/v1/checkout/{groupId}/status` khi đã biết group ID. Nếu chưa nhận được group ID, retry cùng key và body. Các route nội bộ không đi qua Gateway công khai.
