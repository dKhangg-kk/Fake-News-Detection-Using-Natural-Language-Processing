# FND-01 · Thống nhất giao thức đánh giá

**Người phụ trách:** Khang

**Dữ liệu trọng tâm:** Các cột ISOT, nhãn FAKE = 1 và REAL = 0, cấu trúc dữ liệu giữa các bước.

**Đầu ra:** docs/protocol.md

**Phụ thuộc:** Có thể bắt đầu ngay

### Tiêu chí nghiệm thu

- [ ] Chốt đầu vào title + text, quy ước nhãn, seed 42 và tỷ lệ train/validation/test 70/15/15.
- [ ] Định nghĩa Precision, Recall và F1 cho từng lớp, Macro-F1 và thứ tự nhãn trong ma trận nhầm lẫn.
- [ ] Chốt mẫu CSV dự đoán gồm article_id, y_true, y_pred, model, variant, split. Chọn cấu hình trên validation và khóa trước khi mở test.
