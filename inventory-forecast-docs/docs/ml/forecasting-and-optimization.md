# Thuật toán Dự báo & Tối ưu Tồn kho — Inventory Forecast Service

> Nguồn: `inventory-forecast-docs/docs/{api,db,lld,test}/inventory-forecast.md` · Code: chưa có repo (`inventory-forecast-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — đặc tả logic thuật toán, bộ 14 đặc trưng, tối ưu tồn kho động và quy trình huấn luyện tự động trên server.

## 1. Bộ định tuyến mô hình thông minh (Smart Model Router)

Thay vì ép mọi SKU dùng chung 1 thuật toán, `app/engine/router.py` tự động chọn phương pháp dựa trên lịch sử bán của từng SKU:

| Nhóm SKU | Điều kiện nhận diện | Thuật toán & Thư viện Python | Lý do áp dụng |
|---|---|---|---|
| **SKU bán đều** | Lịch sử `>= 28` ngày và tỷ lệ ngày có đơn `>= 30%` | **LightGBM Quantile** (`lightgbm.LGBMRegressor(objective="quantile", alpha=0.5 / 0.9)`) → xuất ONNX | Học được mùa vụ tuần, cuối tuần, ngày đôi và hiệu ứng khuyến mãi chung trên toàn bộ gian hàng. |
| **SKU bán chậm / gián đoạn** | Lịch sử `>= 14` ngày nhưng nhiều ngày bằng `0` | **Croston SBA** (`statsforecast.models.CrostonSBA()`) | Tách riêng khoảng cách giữa các lần có đơn và kích thước mỗi đơn, tránh dự báo bị kéo về `0`. |
| **SKU mới (Cold-start)** | Lịch sử `< 14` ngày | **Category Hierarchical Baseline** | Lấy tốc độ bán trung vị của nhóm sản phẩm cùng `category_id` và tầm giá, pha trộn dần với số bán thật. |

## 2. Bộ 14 đặc trưng chuẩn (`app/engine/features.py`)

| Nhóm | Đặc trưng | Ý nghĩa |
|---|---|---|
| Trễ (4) | `lag_1d`, `lag_7d`, `lag_14d`, `lag_28d` | Nắm bắt quán tính ngắn hạn và chu kỳ lặp theo tuần. |
| Thống kê trượt (4) | `rolling_mean_7d`, `rolling_mean_28d`, `rolling_std_7d`, `trend_ratio_7_28` | Đo xu hướng tăng/giảm và mức độ dao động cầu. |
| Lịch & Khuyến mãi (4) | `day_of_week`, `is_weekend`, `is_payday_or_double_day`, `discount_pct_planned` | Phản ánh các đỉnh cầu cuối tuần, ngày lương, ngày đôi và đợt giảm giá Seller khai báo. |
| Kho & Danh mục (2) | `category_avg_daily_demand`, `in_stock_ratio_7d` | Phân biệt ngày bán 0 do hết hàng với ngày không có khách mua. |

**Xử lý Stockout Censoring:** Trước khi huấn luyện, các ngày có `in_stock_ratio < 0.5` (bị hết hàng phần lớn thời gian trong ngày) được nội suy lại bằng trung bình trượt của các ngày còn hàng lân cận, tránh làm mô hình hiểu nhầm là sản phẩm bị ế.

## 3. Logic Tối ưu Tồn kho động (`app/engine/optimizer.py`)

Với đầu ra dự báo theo ngày `pred_p50(t)` và `pred_p90(t)`, thời gian giao hàng `L = lead_time_days`, chu kỳ nhập hàng `R = review_period_days`:

```python
d_p50_lead = sum(pred_p50[:L])
d_p90_lead = sum(pred_p90[:L])
d_p90_cycle = sum(pred_p90[:L + R])

safety_stock = max(0, d_p90_lead - d_p50_lead)
reorder_point = d_p90_lead
raw_soq = max(0, d_p90_cycle - current_available - on_order_qty)
suggested_order_qty = math.ceil(raw_soq / moq) * moq if raw_soq > 0 else 0
```

**Phân loại 4 mức rủi ro:**
- `STOCKOUT_CRITICAL`: `days_of_supply < lead_time_days` (nguy cơ cháy kho trước khi hàng kịp về).
- `REORDER_SOON`: `current_available + on_order_qty <= reorder_point`.
- `OVERSTOCK_SLOW_MOVING`: `days_of_supply > 60` ngày (gợi ý giảm giá/xả kho).
- `HEALTHY`: Các trường hợp còn lại.

**Ví dụ kiểm chứng (Bình giữ nhiệt Inox 750ml):**
- Tồn hiện tại `65`, hàng đang về `0`, `L = 5`, `R = 7`, `MOQ = 10`.
- Dự báo 5 ngày: `P50 = 50`, `P90 = 68`; dự báo 12 ngày: `P90 = 152`.
- `SS = 68 - 50 = 18`, `ROP = 68`. Vì `65 < 68` → cảnh báo `REORDER_SOON`.
- `raw_soq = 152 - 65 = 87` → làm tròn theo `MOQ = 10` → **đề xuất nhập 90 sản phẩm**.

## 4. Quy trình Huấn luyện tự động & Giám sát sai số

1. **Đo sai số hằng đêm (`daily_forecast_job.py`):** So sánh lượng bán thật ngày hôm qua với bản dự báo trước đó, lưu `WAPE = sum(|actual - pred_p50|) / max(sum(actual), 1)`, `MAE` và tỷ lệ bao phủ `P90` vào `forecast_accuracy_daily`.
2. **Tự động huấn luyện lại (`trainer_worker.py`):** Chạy hằng tuần (hoặc kích hoạt sớm khi `WAPE > 0.25` liên tục 3 ngày). Dùng kiểm định cuộn tiến theo thời gian (Walk-Forward Validation), huấn luyện cặp LightGBM `alpha=0.5` và `alpha=0.9`, xuất ONNX lưu MinIO/S3.
3. **Cổng duyệt mô hình:** Chỉ thăng hạng `ACTIVE` và nạp nóng khi mô hình mới có `WAPE` và độ bao phủ `P90` tốt hơn hoặc bằng bản hiện tại; nếu ngược lại giữ nguyên bản ổn định.
4. **Kiểm thử tua nhanh thời gian (Dev Time-Travel):** Toàn bộ code gọi `clock.now()` từ `app/clock.py`. Khi chạy `scripts/time_travel_simulator.py --days 90`, hệ thống nén 90 ngày bán hàng giả lập + 12 chu kỳ retrain vào khoảng 1–2 phút trên CPU để kiểm chứng độ hội tụ sai số mà không cần chờ thời gian thực.
