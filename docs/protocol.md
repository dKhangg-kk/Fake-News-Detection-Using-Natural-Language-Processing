# Giao thức đánh giá mô hình ISOT

Áp dụng cho TF-IDF + Logistic Regression, TF-IDF + Random Forest và thí nghiệm bỏ dấu nguồn Reuters.

## Dữ liệu và cách chia tập

- Dùng hai tệp ISOT trong `data/raw/`, theo phiên bản và SHA-256 ghi ở FND-02. Gán `FAKE = 1` cho bài từ `Fake.csv` và `REAL = 0` cho bài từ `True.csv`.
- Mỗi đầu vào mô hình là tiêu đề `title` và nội dung `text` đã chuẩn hóa theo FND-03, nối theo thứ tự đó bằng một dấu cách. Nếu thiếu một trường, dùng trường còn lại. `subject` và `date` chỉ dùng để khảo sát. Dùng `article_id` để nối dữ liệu và `group_id` để chia tập.
- Chia các bài hợp lệ sau tiền xử lý thành `train` / `validation` / `test` với tỷ lệ mục tiêu **70% / 15% / 15%** và seed **42**. Giữ toàn bộ bài có cùng `group_id` trong một tập, đồng thời giữ tỷ lệ nhãn giữa các tập gần nhau nhất có thể. Ghi số bài theo nhãn và tỷ lệ chia thực tế ở FND-07.
- Mọi mô hình và biến thể dùng chung `data/splits/manifest.csv` với các cột `article_id,group_id,label,split`. Mỗi `article_id` xuất hiện một lần. Với mỗi cặp tập, kiểm tra giao của các `article_id` và giao của các `group_id` đều rỗng.

## Huấn luyện và khóa cấu hình

1. **Train** — Fit `TfidfVectorizer` và bộ phân loại trên `train`. Dùng cùng cấu hình TF-IDF cho hai mô hình đối chứng. Đặt `random_state=42` cho các bước huấn luyện có tham số này. Khi dự đoán trên `validation` hoặc `test`, gọi `transform` bằng bộ TF-IDF đã fit.
2. **Validation** — Xác định trước danh sách cấu hình theo thứ tự thử. Chọn riêng cấu hình có Macro-F1 cao nhất cho mỗi mô hình. Nếu bằng điểm trước khi làm tròn, chọn cấu hình xuất hiện trước trong danh sách. Ghi cấu hình TF-IDF, tham số mô hình, seed, phiên bản dữ liệu, phiên bản manifest, điểm validation và lệnh chạy trước khi mở test.
3. **Test** — Dùng pipeline đã chọn và fit trên `train` để dự đoán trên toàn bộ `test`. Giữ cấu hình và quy tắc xử lý văn bản cố định khi xem kết quả test và phân tích lỗi.
4. **Thí nghiệm Reuters** — Chốt quy tắc nhận diện dấu nguồn đầu bài dựa trên khảo sát `train` của FND-06. Dùng cùng manifest và cấu hình Logistic Regression đã khóa cho hai biến thể. `baseline` giữ dấu nguồn. `without_reuters` dùng cùng quy tắc bỏ dấu nguồn cho cả ba tập. Fit riêng từng pipeline trên `train`. Báo cáo F1 lớp FAKE và Macro-F1 cho cả hai biến thể, cùng chênh lệch `without_reuters − baseline` theo điểm phần trăm.

## Chỉ số đánh giá

Tính riêng cho từng lớp `REAL (0)` và `FAKE (1)`, lần lượt xem lớp đang tính là lớp dương. Với lớp `c`, `TP_c` là số bài thuộc `c` được dự đoán đúng, `FP_c` là số bài lớp kia bị dự đoán thành `c`, và `FN_c` là số bài thuộc `c` bị dự đoán thành lớp kia.

| Chỉ số | Công thức | Ý nghĩa |
| --- | --- | --- |
| Precision của lớp `c` | `TP_c / (TP_c + FP_c)` | Trong các bài được dự đoán thuộc `c`, bao nhiêu bài thực sự thuộc `c`. |
| Recall của lớp `c` | `TP_c / (TP_c + FN_c)` | Trong các bài thực sự thuộc `c`, bao nhiêu bài được nhận ra. |
| F1 của lớp `c` | `2 × TP_c / (2 × TP_c + FP_c + FN_c)` | Trung bình điều hòa của Precision và Recall. |
| Support của lớp `c` | `TP_c + FN_c` | Số bài có nhãn thật là `c`. |
| Macro-F1 | `(F1_REAL + F1_FAKE) / 2` | Trung bình F1 của hai lớp với trọng số bằng nhau. |

Nếu mẫu số của Precision, Recall hoặc F1 bằng 0, ghi chỉ số đó là `0`. Luôn tính Macro-F1 trên cả hai nhãn.

Ma trận nhầm lẫn dùng thứ tự nhãn `[0, 1]` cho cả hai trục. Hàng là nhãn thật (`y_true`), cột là nhãn dự đoán (`y_pred`). Cộng bốn ô phải bằng số bài được đánh giá.

| Nhãn thật ↓ / Dự đoán → | REAL (0) | FAKE (1) |
| --- | --- | --- |
| REAL (0) | REAL đoán đúng | FP của FAKE |
| FAKE (1) | FN của FAKE | FAKE đoán đúng |

## CSV dự đoán

Xuất CSV UTF-8 với các cột theo đúng thứ tự sau. Các dòng bên dưới chỉ minh họa định dạng.

```csv
article_id,y_true,y_pred,model,variant,split
example_001,1,1,lr,baseline,test
example_001,1,0,rf,baseline,test
example_001,1,0,lr,without_reuters,test
```

| Cột | Giá trị |
| --- | --- |
| `article_id` | ID ổn định của bài trong manifest. |
| `y_true` | Nhãn thật `0` hoặc `1`, khớp với `label` trong manifest. |
| `y_pred` | Nhãn dự đoán `0` hoặc `1`. |
| `model` | `lr` cho Logistic Regression, `rf` cho Random Forest. |
| `variant` | `baseline` giữ dấu nguồn, `without_reuters` bỏ dấu nguồn ở đầu bài cho thí nghiệm Logistic Regression. |
| `split` | `train`, `validation` hoặc `test` theo manifest. Tệp bàn giao để đánh giá cuối chỉ chứa `test`. |

FND-04 và FND-05 bàn giao dự đoán `baseline` tại `results/predictions/lr.csv` và `results/predictions/rf.csv`. Mỗi cặp `(model, variant)` phải có đúng một dự đoán cho mỗi `article_id` của tập bàn giao. Trước khi tính chỉ số, đối chiếu tập ID và `y_true` với manifest. Nối dự đoán của hai mô hình bằng `article_id` khi so sánh lỗi.
