# FND-09 · Phân tích lỗi của hai mô hình

**Người phụ trách:** Gia Huy

**Dữ liệu trọng tâm:** Dự đoán test đã khóa của Logistic Regression và Random Forest, nối bài bằng article_id.

**Đầu ra:** results/tables/error_examples.csv và docs/error_analysis.md

**Phụ thuộc:** FND-04 · #4, FND-05 · #5

### Tiêu chí nghiệm thu

- [ ] Kiểm tra hai tệp dự đoán bao phủ cùng ID và cùng y_true. Tách FP (tin thật bị gắn giả) và FN (tin giả bị bỏ sót).
- [ ] Chọn ví dụ đại diện cho FP, FN và trường hợp hai mô hình bất đồng nếu có. Ghi ID, nhãn và trích đoạn ngắn.
- [ ] Mô tả mẫu lỗi quan sát được và giới hạn của cách gán nhãn theo nguồn. Giữ nguyên mô hình khi phân tích test.
