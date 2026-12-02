# FND-07 · Chốt train, validation và test dùng chung

**Người phụ trách:** Tuấn Anh

**Dữ liệu trọng tâm:** articles.csv sau làm sạch, article_id, group_id và label.

**Đầu ra:** src/fake_news/split.py, data/splits/manifest.csv và results/tables/split_counts.csv

**Phụ thuộc:** FND-01 · #1, FND-03 · #3

### Tiêu chí nghiệm thu

- [ ] Chia gần tỷ lệ 70/15/15, ưu tiên giữ mỗi group_id trong một tập và tỷ lệ nhãn gần nhau. Ghi seed 42 cùng tỷ lệ thực tế.
- [ ] Kiểm tra giao của ID và group_id giữa từng cặp tập bằng rỗng. Mỗi bài hợp lệ xuất hiện đúng một lần.
- [ ] Commit manifest gọn gồm article_id, group_id, label, split. Chạy lại từ cùng dữ liệu tạo đúng cùng manifest.
