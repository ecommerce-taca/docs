# ecommerce-taca docs

Tài liệu thiết kế (HLD, Frontend) và tài liệu từng service (API Spec, Database, LLD, Test Plan). Mọi doc service theo chuẩn chung ở [`DOCS-TEMPLATE.md`](DOCS-TEMPLATE.md): header có repo/nhánh/commit đã đối chiếu, dòng trạng thái triển khai, bộ section cố định và thuật ngữ dùng chung.

## Trạng thái triển khai theo service

Đối chiếu ngày `2026-10-31` (Cart/Checkout/Order cập nhật `2026-11-01`). ✅ đã có code và doc khớp code · 🟡 có code nhưng còn thiếu so với thiết kế · ⏳ chưa có code, doc là thiết kế.

| Service | Docs | Repo @ nhánh (commit) | Trạng thái | Ghi chú |
|---|---|---|---|---|
| Auth User | [`auth-user-docs`](auth-user-docs/docs) | `user-auth-service` @ `develop` (`7c268a0`) | 🟡 | Endpoint nghiệp vụ đủ; health chỉ có `/actuator/health` (`/liveness`, `/readiness` chỉ khi chạy trên K8s), chưa có `/health/live`; event favorite/follow chưa phát. |
| Product Catalog | [`product-catalog-docs`](product-catalog-docs/docs) | `Product-Catalog-Service` @ `develop` (`6572ece`) | 🟡 | Contract với Search/Auth-user đã khớp (search-service#27, Product-Catalog-Service#44); chưa phát `sku.updated`, `sku.status_changed`, `category.*`; admin chưa kiểm step-up. |
| Search | [`search-docs`](search-docs/docs) | `search-service` @ `develop` (`13d36e3`) | ✅ | Một số event consumer chờ chưa được Product Catalog phát (xem dòng trên). |
| Inventory | [`inventory-docs`](inventory-docs/docs) | `inventory-services` @ `feat/reservation-status-reconciliation` | 🟡 | Reservation commit/release đã có; Phase 3 thêm GET status, event_id header và consumer `order.cancelled` envelope. |
| Cart | [`cart-docs`](cart-docs/docs) | chưa có repo (`cart-service`) | ⏳ | Tách từ Order-Commerce 2026-11-01. MongoDB, giỏ không hết hạn. |
| Checkout | [`checkout-docs`](checkout-docs/docs) | chưa có repo (`checkout-service`) | ⏳ | Tách từ Order-Commerce 2026-11-01. Tính tiền, saga đặt hàng, voucher (`checkout.md` + `voucher.md`). |
| Order | [`order-docs`](order-docs/docs) | `order-service` @ `feat/release-hardening` | 🟡 | Phase 0–7 đã có code/contract tests. Phase 8 đang làm: outbox claim/backoff/DLQ/replay, metrics và runbook. Checkout contract thật, Gateway route/header trust và staging rollout chưa nghiệm thu. Refund REQUESTED do Finance đối soát. |
| Payment Wallet | [`payment-wallet-docs`](payment-wallet-docs/docs) | `payment-wallet-service` @ `feat/order-payment-events` | 🟡 | Phase 3 route Payment results/COD per-order events, token Order, refund status GET và VNPAY expiry job; refund provider chưa có contract, giữ REQUESTED cho Finance. |
| Shipment | [`shipment-docs`](shipment-docs/docs) | `shipment-service` @ `feat/order-shipment-integration` | 🟡 | Carrier `MOCK` đã chạy Order→Shipment→Kafka→Order; GHN fail-closed, SPX/J&T chưa có adapter. |
| Notification | [`notification-docs`](notification-docs/docs) | `notification-service` @ `main` (`6c6d9a2`) | 🟡 | Chưa xử lý `payment.expired`/`payment.refunded`; chưa có template `message-received-v1`. |
| Message | [`message-docs`](message-docs/docs) | `message-service` @ `main` (`bb00012`) | ⏳ | Repo chỉ có `README.md`. |
| Rating & Comment | [`rating-comment-docs`](rating-comment-docs/docs) | `rating-comment-service` @ `main` (`355daa3`) | ⏳ | Repo chỉ có `README.md`. |
| Recommendation | [`recommendation-docs`](recommendation-docs/docs) | chưa có repo (`recommendation-service`) | ⏳ | Thiết kế 2026-12-19: Python FastAPI, 4-Stage Pipeline (ES kNN HNSW + Redis + LightGBM ONNX + Decision Layer), Training Worker tự động & A/B Gate. |
| Inventory Forecast | [`inventory-forecast-docs`](inventory-forecast-docs/docs) | chưa có repo (`inventory-forecast-service`) | ⏳ | Thiết kế 2026-12-19: Python FastAPI, dự báo nhu cầu LightGBM Quantile (P50/P90 ONNX) + Croston SBA, phân loại ABC-XYZ, tính ROP/EOQ/Safety Stock, Outbox cảnh báo tồn kho & Dev Time-Travel Simulator. |
| API Gateway | [`api-gateway-docs`](api-gateway-docs/docs) | chưa có repo | ⏳ | Thiết kế Kong 3.x DB-less. |
| Web (frontend) | [`FrontendDesign`](FrontendDesign) | `web-service` @ `develop` (`9619c4f`) | — | Ngoài phạm vi doc service. |

Contract giữa các service (Kafka topic/event, envelope, header, REST gọi chéo, health, env) và các lệch còn mở: [`CONTRACT-MATRIX.md`](CONTRACT-MATRIX.md).

Khi code thay đổi: cập nhật header của doc liên quan theo `DOCS-TEMPLATE.md` §5 và sửa dòng tương ứng ở bảng này.
