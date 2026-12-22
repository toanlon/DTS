# Thiết kế thực nghiệm cho DTS hiện tại

## 1. Mục tiêu

Đánh giá hệ thống DTS hiện có ở bốn mặt: (1) pipeline phát hiện và xử lý lỗi dữ liệu; (2) scoring engine tính điểm theo policy và evidence; (3) xử lý evidence thiếu, có điều kiện hoặc không áp dụng; (4) hiệu năng theo quy mô. Thực nghiệm này đánh giá cách triển khai và phạm vi policy trong repo, chưa chứng minh Data Trust Score là phép đo “trust” phổ quát.

## 2. Phạm vi hệ thống

- Pipeline: `pipeline/orchestrator.py`, `pipeline/scoring_integration.py`.
- Scoring: `scoring/scoring_engine.py`, `scoring/rule_engine.py`.
- Policy scoring runtime hiện hỗ trợ **General, Healthcare, Finance** (19, 18, 17 rule theo cấu hình hiện tại).
- Generator hỗ trợ thêm **E-commerce, Education**. Hai domain này có thể dùng đánh giá pipeline, nhưng không đưa vào so sánh Data Trust Score theo domain vì chưa có policy tương ứng trong scoring runtime.
- `tests/evaluate.py` đánh giá detection, schema, relationship và transformation trên synthetic contract. `tests/run_all.py` chạy evaluator này và benchmark nhưng **không đo chất lượng điểm tổng hợp**; dòng limitation trong summary nói scoring chưa có là thông tin cũ, vì scoring đã tích hợp.
- Integration/unit tests kiểm tra nhiều luồng scoring và bằng chứng, nhưng chưa phải ma trận thực nghiệm nhiều seed/perturbation.

## 3. Câu hỏi nghiên cứu

- **RQ1:** Pipeline phát hiện lỗi và suy luận schema/quan hệ chính xác đến đâu trên dữ liệu có ground truth được kiểm soát?
- **RQ2:** Scoring engine có tính đúng điểm, trọng số, coverage, bounds, trạng thái và blocker theo policy không?
- **RQ3:** Khi thay đổi có kiểm soát tỷ lệ lỗi hoặc evidence, điểm và trạng thái thay đổi theo chiều có thể giải thích được không?
- **RQ4:** Runtime và peak RSS thay đổi thế nào theo quy mô, và cache ảnh hưởng ra sao?

## 4. Thí nghiệm A — Đánh giá pipeline

### Dữ liệu và điều kiện

Dùng generator `tests.generators.generate` tạo clean/corrupted fixture cùng mutation ledger. Nhãn lấy từ generator contract/ledger, không lấy từ output pipeline. Chạy hai điều kiện hiện có: **automatic** và **configured**. Configured chỉ được dùng schema/rule khai báo trước, tuyệt đối không đọc nhãn fixture để tạo config.

| Yếu tố | Thiết kế |
| --- | --- |
| Domain | General, Healthcare, Finance, E-commerce, Education |
| Seed | 17, 42, 73, 101, 202 |
| Kích thước | 1.000 dòng cho ma trận chính; 10.000 dòng để kiểm tra ổn định |
| Tỷ lệ mutation | 0%, 1%, 5%, 10% cho mutation áp dụng được |
| Nhóm lỗi | missing, duplicate, invalid type/format, primary/foreign key, business rule, outlier |

Không tính một mutation không áp dụng vào domain/bảng là true negative. Lưu số lượng positive và denominator theo từng loại lỗi.

### Metric

- Từng loại lỗi: TP, FP, FN, precision, recall, F1; macro-F1 giữa các lớp.
- Schema dtype accuracy và semantic accuracy theo cột.
- Relationship precision, recall, F1.
- Recall của chuyển đổi được kỳ vọng và unintended modification rate.
- Chỉ báo accuracy nếu evaluator có universe âm xác định hợp lệ; không dùng accuracy tổng làm metric chính khi lỗi hiếm.

So sánh automatic/configured trên đúng cùng fixtures, seeds và nhãn. Đây là đánh giá pipeline, không phải tác động của điểm tổng hợp.

## 5. Thí nghiệm B — Kiểm chứng scoring engine

### B1. Golden cases cho công thức

Tạo evidence cases độc lập trong đó expected score được tính thủ công theo từng rule và policy. Bao phủ các method thực tế trong `scoring/rule_engine.py`, điểm biên, mẫu số 0, unknown, not applicable, evidence direct/conditional/attested/user, trọng số dimension/rule và blocker. So expected với output engine.

Metric: tỷ lệ khớp evidence state/status; sai số tuyệt đối điểm so với expected (tolerance đề xuất `1e-8`); khớp trọng số và coverage. Đây là kiểm chứng tính đúng của implementation, không chứng minh construct validity.

### B2. Controlled perturbation end-to-end

Trên fixture đầu vào cho từng policy General/Healthcare/Finance, thay đổi một yếu tố mỗi lượt: missingness, duplicate, format/type, constraint đã xác nhận, expected row count, source evidence hoặc evidence availability. Dùng 0%, 1%, 5%, 10% cho loại lỗi có rule đo tương ứng và lặp tối thiểu 5 seeds. Ghi riêng trường hợp rule không có phép đo tương ứng.

Thu thập theo rule: score, state, basis, source/layer, affected count. Thu thập tổng hợp: `assessed_score`, `conditional_score`, `final_trust_score`, coverage, score bounds, status, blockers.

Metric: monotonicity rate và Spearman ρ giữa mức lỗi với score của rule liên quan; tỷ lệ trạng thái đúng với kịch bản evidence; spillover vào rule không liên quan; độ lặp lại của điểm/status với input/config/policy/reference date giống nhau.

Không diễn giải `assessed_score` một mình khi coverage khác nhau: điểm này chuẩn hóa trên phần đã được chấm. Trình bày coverage, bounds và status cạnh điểm. Nếu thiếu evidence khiến `final_trust_score` là null/provisional thì giữ nguyên kết quả đó, không thay bằng điểm tự tính ngoài engine.

### B3. Domain classifier

Classifier hiện là rule-based theo keyword, diversity, confidence và margin. Tạo fixture feature có nhãn cho General, Healthcare, Finance gồm tín hiệu rõ, tín hiệu mơ hồ/xung đột, tên Anh/Việt, tên bảng/cột, semantic type và description. Tách bộ chỉnh rule khỏi holdout.

Báo confusion matrix, precision/recall/F1 theo lớp, macro-F1, tỷ lệ fallback General. Đánh giá auto và override riêng; override không tính là kết quả phân loại tự động. Synthetic generator không đại diện đầy đủ tên cột trong dữ liệu thật.

## 6. Thí nghiệm C — Hiệu năng

Dùng `tests/benchmark.py` chạy uncached/cached. Mỗi cấu hình tối thiểu 3 lần; báo từng lần, median và IQR của thời gian, peak RSS, bytes đầu vào và số dòng. Quy mô mặc định 100.000 dòng; chỉ chạy cỡ lớn hơn khi đủ tài nguyên. Ghi OS, CPU/RAM, Python và dependency versions, seed, config, cache status.

Không ngoại suy kết quả 100.000 dòng thành cam kết cho 5 GiB. Tách kết quả cached và uncached; không gộp lượt cache hit vào thời gian xử lý mới.

## 7. Quy trình chạy và tái lập

1. Chốt commit code, policy/config, seeds, tỷ lệ mutation, metric và rule tính expected trước khi chạy holdout.
2. Pipeline: ma trận 5 generator domains × 5 seeds × 2 modes ở 1.000 dòng; chạy 10.000 dòng cho tập con đã định trước.
3. Scoring: ma trận 3 policy domains × 5 seeds × perturbation/evidence cases phù hợp; golden cases bao phủ mọi method và trạng thái.
4. Classifier: fixture holdout riêng, không dùng output classifier để sinh nhãn.
5. Benchmark tối thiểu ba repetitions cho cả cache miss và cache hit.
6. Lưu manifest, fixture ledger, raw outputs, logs, commit SHA, file hashes và policy/config fingerprints. Bootstrap CI theo fixture/seed, không theo từng row như thể các row độc lập.
7. Báo mọi lượt lỗi, metric null, mẫu số và lý do loại trừ.

## 8. Tiêu chí kết luận

- **Pipeline:** kết luận theo từng lỗi và domain, không dựa riêng accuracy.
- **Scoring:** công thức/status khớp golden cases; perturbation đổi đúng rule liên quan theo chiều dự đoán; không làm đổi tùy tiện rule độc lập.
- **Evidence:** unknown, not applicable, blocker và assessed được phân biệt; không trình bày provisional/conditional score như final score.
- **Domain:** chỉ kết luận trong ba policy đang hỗ trợ; không coi điểm giữa các domain là cùng một thang đã hiệu chuẩn.
- **Hiệu năng:** giới hạn kết luận ở cỡ dữ liệu và môi trường đã đo.
- **Ý nghĩa trust ngoài policy:** cần đánh giá độc lập với rubric và chuyên gia; synthetic test hiện tại không đủ để xác nhận điều đó.

## 9. Artifact báo cáo

- `experiment_manifest.json`: commit, environment, config/policy fingerprint, seed, domain, rates, size, format và command.
- `pipeline_detection.csv`: TP/FP/FN, precision/recall/F1, schema/semantic, relationship và transformation metrics.
- `scoring_scenarios.csv`: expected/observed score, evidence state/basis, coverage/bounds/status/blocker và sai số.
- `classifier_metrics.csv`: confusion matrix, per-class và macro metrics.
- `benchmark_results.csv`: từng repetition, median/IQR, RSS, input bytes và cache state.
- Báo cáo kết quả kèm số mẫu, denominator, CI và giới hạn suy rộng.

## 10. Giới hạn phải nêu

- Synthetic fixtures có contract đã biết trước, hữu ích cho kiểm soát lỗi nhưng không đại diện đầy đủ dữ liệu production.
- Điểm phụ thuộc policy, descriptor, evidence registry và manual review. Thiếu evidence có thể khiến final score null theo thiết kế.
- Automatic và configured có lượng thông tin khai báo khác nhau; đây là hai điều kiện đầu vào, cần báo riêng.
- Ba policy có tiêu chí/trọng số khác nhau; không so sánh điểm tổng giữa domain như cùng thang đo đã hiệu chuẩn.
- Hiện evaluator `tests.run_all` tập trung pipeline và benchmark, nên cần thêm harness xuất scoring scenarios/perturbation metrics để hoàn thành RQ2–RQ3.
