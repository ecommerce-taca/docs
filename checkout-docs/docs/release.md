# Nghiệm thu và tích hợp Checkout

## Contract Gateway

| Route công khai | Quyền |
|---|---|
| `/api/v1/checkout`, `/api/v1/checkout/**` | Buyer đã xác thực |
| `GET /api/v1/vouchers` | JWT tùy chọn; truy vấn theo giỏ cần buyer |
| `/api/v1/vouchers/validate`, `/api/v1/vouchers/redemptions` | Buyer đã xác thực |
| `/api/v1/seller/vouchers`, `/api/v1/seller/vouchers/**` | SELLER, shop scope từ danh tính |
| `/api/v1/admin/vouchers`, `/api/v1/admin/vouchers/**` | ADMIN và VOUCHER_MANAGE; mutation cần MFA step-up |

Upstream là Checkout qua mạng nội bộ. Gateway xóa `X-User-*`, `X-Auth-*`, `X-MFA-Step-Up`, `X-Gateway-Service-Token` và `X-Internal-Service-Token` từ client. Sau khi kiểm JWT, Gateway inject actor, quyền và shop scope, thêm `X-Gateway-Service-Token` từ secret. Chỉ inject step-up khi đã xác minh. Chặn `/internal/**` và `/api/v1/internal/**` tại biên, kể cả khi route wildcard trùng. Kiểm tra thứ tự plugin và JWT thật trước rollout. Gateway phải chuyển `Idempotency-Key`, `X-Request-ID`, `traceparent` hợp lệ. Timeout place lớn hơn ngân sách 8 giây của Checkout, không tự retry mutation.

Mã phát access JWT hiện tại của Auth có `roles` và `shop_id` cho seller. Chưa thấy claim `permissions` hoặc bằng chứng MFA trong token đó. Owner Auth/Gateway cần chốt nguồn quyền admin và xác minh step-up trước khi mở route mutation admin.

## Contract FE

1. Dùng `cart_id`, `selected_item_ids` là ID dòng giỏ, `address_id` và `voucher_ids` là ID voucher cho `POST /api/v1/checkout/preview`. Hiển thị số tiền và cảnh báo từ server.
2. Gửi cùng dữ liệu, `quote_token` và `payment_method` (`COD` hoặc `VNPAY`) đến `POST /api/v1/checkout` với `Idempotency-Key` ổn định cho một lần đặt hàng. Giữ key khi mất response. Khi quote thay đổi, lấy preview mới và tạo lần đặt hàng mới sau khi xác nhận trạng thái lần cũ.
3. Dùng `checkout_group_id` để đọc `GET /api/v1/checkout/{id}/status`. Hiển thị hành động thanh toán theo `payment_next_action`; không tự đánh dấu đã thanh toán.
4. UI hiện có trong `web-service` còn gửi mã voucher, tổng tiền tự tính và gọi `orderApi.createOrder`. Cần tích hợp contract trên, xác minh mapping ID giỏ và bỏ luồng đánh dấu thanh toán giả trước khi nghiệm thu FE.

## Rollout và bằng chứng

Order V010 thêm `checkout_creation_fences`. Rollout Order trước Checkout, kiểm create/replay/abort và migration từ V009. Runbook và rules nằm trong `checkout-service/ops/`. CI chạy `mvn -B verify` với MySQL 8.4 và Kafka 3.9.1. Các live test cần môi trường seed riêng và cờ bật tương ứng.

Gate còn mở gồm Kong với JWT thật, FE tích hợp, COD/VNPAY đến Payment và Kafka, commit kho và invoice, tải tranh SKU/voucher, mất response, hủy và restart toàn chuỗi, staging canary/rollback và thử cảnh báo. Provider thật và refund cần credentials và contract từ owner. Chưa đạt production-ready khi thiếu bằng chứng các gate này.
