# Thuật toán & Quy trình Huấn luyện — Recommendation Service

> Nguồn: `recommendation-docs/docs/{api,db,lld,test}/recommendation.md` · Code: chưa có repo (`recommendation-service`) · Cập nhật: `2026-12-19`
> Trạng thái triển khai: ⏳ Chưa triển khai — đặc tả kỹ thuật cho mô hình AI, đặc trưng, Decision Layer và vòng lặp huấn luyện tự động trong hệ thống.

## 1. Truy xuất ngữ nghĩa: Elasticsearch kNN (HNSW)

- **Mô hình Embedding**: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384 chiều, hỗ trợ tốt tiếng Việt và tiếng Anh, chạy trực tiếp trên CPU trong `catalog_consumer.py`).
- **Đầu vào tạo vector sản phẩm**: `f"{title} | {category_name} | {brand} | {short_attributes}"`, chuẩn hoá L2 (`normalize_embeddings=True`).
- **Cấu trúc đồ thị HNSW**:
  - `similarity: cosine`, `m: 16`, `ef_construction: 100`.
  - Khi truy vấn (`Stage 1`): `k = 150`, `num_candidates = 300`, độ phức tạp `O(log N · M · d)`.
- **Tạo vector truy vấn theo phiên (Session Vector)**:
  - Với danh sách tối đa 20 SKU vừa xem gần nhất `[s_1, s_2, ..., s_m]` (mới nhất đứng đầu), tính trung bình có trọng số suy giảm theo hàm mũ `w_i = 0.85^(i-1)`:
  - `v_session = normalize(sum(w_i * v_{s_i}) / sum(w_i))`.
  - Giúp danh sách gợi ý xoay trục ngay sau 2–3 lượt nhấp xem chủ đề mới.

## 2. Bộ 16 đặc trưng chuẩn (Shared Online & Offline Features)

Định nghĩa duy nhất tại `app/ml/features.py` để tránh Training-Serving Skew:

| STT | Tên đặc trưng | Nhóm | Nguồn Online |
|---|---|---|---|
| 1 | `user_avg_order_value` | User | `rec:user:profile:{user_id}` |
| 2 | `user_price_sensitivity` | User | `rec:user:profile:{user_id}` |
| 3 | `user_total_orders_90d` | User | `rec:user:profile:{user_id}` |
| 4 | `user_top_cat_affinity` | User | `rec:user:profile:{user_id}` |
| 5 | `item_price_vnd` | Item | `rec:item:feat:{sku_id}` |
| 6 | `item_discount_pct` | Item | `rec:item:feat:{sku_id}` |
| 7 | `item_rating_avg` | Item | `rec:item:feat:{sku_id}` |
| 8 | `item_cvr_7d` | Item | `rec:item:feat:{sku_id}` |
| 9 | `cosine_sim_session` | Cross | Điểm Cosine từ ES kNN |
| 10 | `price_ratio_to_user_avg` | Cross | `item_price_vnd / max(user_avg_order_value, 1)` |
| 11 | `same_category_as_last_click` | Cross | So sánh với `session_clicks[0].category_id` |
| 12 | `co_occur_score` | Cross | `rec:cooccur:{seed_or_last_sku}` |
| 13 | `shop_affinity_score` | Cross | Điểm tương tác shop từ hồ sơ user |
| 14 | `placement_id` | Context | `0=HOME, 1=PDP, 2=CART` |
| 15 | `hour_of_day_bucket` | Context | `0..5` (mỗi khung 4 giờ) |
| 16 | `is_weekend` | Context | `0` hoặc `1` |

## 3. Xếp hạng bằng LightGBM & Xuất ONNX INT8

### 3.1 Cấu hình huấn luyện LightGBM
- **Bài toán**: Binary Classification dự đoán `pCVR` (nhãn `1` nếu user mua hàng trong 24h sau impression/click, `0` nếu không) và mô hình phụ dự đoán `pCTR`.
- **Siêu tham số khuyến nghị**:
  - `objective="binary"`, `metric="auc"`
  - `num_leaves=31`, `max_depth=6`, `min_child_samples=50` (tránh overfitting với Leaf-wise growth)
  - `learning_rate=0.05`, `n_estimators=200`, `max_bin=255`
  - `class_weight="balanced"` (xử lý mất cân bằng nhãn mua hàng).
- **Chia tập dữ liệu (Time-Based Split)**: Không dùng `random_split`. Ví dụ trên cửa sổ trượt 30 ngày: 25 ngày đầu làm tập Train, 5 ngày cuối làm tập Validation để tránh rò rỉ dữ liệu tương lai.

### 3.2 Ví dụ tính toán minh hoạ (Verification Reference)
- Giả sử ứng viên *Giày chạy bộ X* (`price = 450.000đ`, `rating = 4.8`, `cosine_sim = 0.89`, `user_avg_order_value = 420.000đ`).
- Base log-odds `F_0 = -2.00`; 3 cây đóng góp `+1.15`, `+0.65`, `-0.30` → `F_total = -0.50`.
- `pCVR = 1 / (1 + exp(0.50)) ≈ 0.378` (37,8%).
- `EV = 0.378 × 450.000đ = 170.100đ`.

### 3.3 Xuất ONNX & Nạp nóng trong hệ thống
- `trainer_worker.py` chạy tự động định kỳ trong hệ thống (server):
  1. Đọc dữ liệu Parquet cửa sổ trượt 30–45 ngày từ Lakehouse.
  2. Huấn luyện LightGBM → tính `AUC` và `NDCG@10` trên tập Validation.
  3. Nếu đạt ngưỡng Offline Gate (`AUC_new >= AUC_current`), chuyển sang định dạng ONNX INT8 bằng `onnxmltools` + `onnxruntime.quantization`.
  4. Lưu tệp `.onnx` vào MinIO/S3 và chèn bản ghi `STAGING` vào `model_registry`.
  5. Khi được kích hoạt (`CANARY` hoặc `ACTIVE`), các instance FastAPI nạp tệp mới vào `onnxruntime.InferenceSession` bằng cơ chế atomic pointer swap.

## 4. Tầng quyết định (Decision Layer — Stage 4)

1. **Expected Value (EV)**:
   - `score_ev = pCVR × item_price_vnd × strategic_weight` (trong đó `strategic_weight = 1.0` mặc định).
2. **Diversity Re-ranking (Greedy Rerank)**:
   - Duyệt danh sách đã sắp xếp theo `score_ev` giảm dần; chỉ nhận sản phẩm nếu số lượng đã chọn của `shop_id` nhỏ hơn `max_per_shop` (mặc định 2 ở `HOME`) và `category_id` nhỏ hơn `max_per_category` (mặc định 4 ở `HOME`).
3. **Contextual Bandit (Thompson Sampling)**:
   - Dành `round(limit × bandit_explore_ratio)` vị trí (15% ở `HOME`, 5% ở `CART`) cho nhóm sản phẩm mới / ít lượt hiển thị.
   - Với mỗi ứng viên khám phá `i`, lấy mẫu `theta_i ~ Beta(alpha_i, beta_i)` từ `rec:bandit:arm:{sku_id}` và chọn ứng viên có `theta_i` cao nhất.
   - Cập nhật phản hồi: có chuyển đổi → `alpha += 1`; hiển thị nhưng bỏ qua → `beta += 1`.
4. **Uplift Modeling (T-Learner cho Voucher)**:
   - Ước lượng `tau(u, i) = P(Buy | voucher=1) - P(Buy | voucher=0)`.
   - Chỉ trả `voucher_hint.eligible = true` khi `tau(u, i) >= 0.08` (nhóm Persuadables).

## 5. Kiến trúc tự cải thiện 3 nhịp & Cổng A/B tự động

| Nhịp | Tần suất | Thành phần cập nhật |
|---|---|---|
| Nhịp 1 — Online Real-time | Tức thời theo từng tương tác | Redis `session_clicks`, `cooccur`, Bandit `Beta(α, β)` |
| Nhịp 2 — Event-Driven | Ngay khi có sự kiện Kafka | Elasticsearch kNN `taca_rec_items_v1`, Redis Stock Bitmap |
| Nhịp 3 — Scheduled Retrain | Hằng đêm (02:00 UTC+7) | Training Worker huấn luyện lại LightGBM trên cửa sổ trượt 30–45 ngày → ONNX |

**Cổng kiểm duyệt A/B (Auto-Promotion Gate)**:
- Phân nhánh lưu lượng nhất quán: `bucket = sha256(experiment_id + ":" + actor_id) % 100`.
- Thăng hạng tự động lên 100% khi đạt độ tin cậy thống kê Bayesian/SPRT `>= 95%` về `CVR`/`GMV` mà không vi phạm Guardrails (tỷ lệ lỗi 5xx `< 0.1%`, tỷ lệ hủy đơn không tăng quá `+0.5%`).
- Tự động quay lui (`Auto-Rollback`) về `control_model_id` nếu vi phạm bất kỳ Guardrail nào.
