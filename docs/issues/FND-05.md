# FND-05 · Huấn luyện TF-IDF + Random Forest

**Người phụ trách:** Gia Huy

**Dữ liệu trọng tâm:** Cùng ID train/validation/test, dữ liệu đầu vào và cấu hình TF-IDF đối chứng với Logistic Regression.

**Đầu ra:** src/fake_news/forest.py và results/tables/rf_validation.csv

**Phụ thuộc:** FND-01 · #1, FND-07 · #7

### Tiêu chí nghiệm thu

- [ ] Thống nhất cấu hình TF-IDF với Quốc Huy. Fit trên train và giữ ma trận thưa để tiết kiệm bộ nhớ.
- [ ] So sánh ít nhất hai cấu hình rừng trên validation. Ghi số cây, độ sâu, seed, Macro-F1 và thời gian huấn luyện.
- [ ] Khóa cấu hình đã chọn trước khi chạy test. Xuất results/predictions/rf.csv theo đúng mẫu chung.
