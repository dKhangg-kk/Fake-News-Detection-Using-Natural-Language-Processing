# FND-04 · Huấn luyện TF-IDF + Logistic Regression

**Người phụ trách:** Quốc Huy

**Dữ liệu trọng tâm:** ID train/validation, title + text đã chuẩn hóa, nhãn ISOT và mã nhóm trùng.

**Đầu ra:** src/fake_news/logistic.py và results/tables/lr_validation.csv

**Phụ thuộc:** FND-01 · #1, FND-07 · #7

### Tiêu chí nghiệm thu

- [ ] Đóng gói TfidfVectorizer và LogisticRegression trong pipeline. Chỉ fit TF-IDF trên train.
- [ ] So sánh ít nhất hai giá trị C trên validation, chọn theo Macro-F1. Lưu lệnh, seed và cấu hình TF-IDF để Gia Huy dùng chung.
- [ ] Sau khi khóa cấu hình, xuất kết quả dự đoán test theo hợp đồng tại docs/protocol.md vào results/predictions/lr.csv.
