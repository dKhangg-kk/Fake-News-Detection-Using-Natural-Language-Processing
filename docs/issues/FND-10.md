# FND-10 · Tổng hợp kết quả và chuẩn bị báo cáo

**Người phụ trách:** Khang

**Dữ liệu trọng tâm:** Hai tệp dự đoán test, bảng thí nghiệm Reuters, số liệu chia tập và ví dụ lỗi.

**Đầu ra:** src/fake_news/evaluate.py, results/tables/metrics.csv, results/figures/ và docs/report.md

**Phụ thuộc:** FND-04 · #4, FND-05 · #5, FND-06 · #6, FND-08 · #8, FND-09 · #9

### Tiêu chí nghiệm thu

- [ ] Tính Precision, Recall, F1 và support cho từng lớp, Macro-F1 và ma trận nhầm lẫn của mỗi mô hình trên cùng tập test.
- [ ] Đối chiếu tổng ô của ma trận với số bài test, ghi phiên bản dữ liệu, cấu hình và lệnh tái tạo trong báo cáo.
- [ ] Trình bày tác động của dấu nguồn, một lỗi thực tế và giới hạn của ISOT. Chạy lại theo README trước khi chốt bản nộp.
