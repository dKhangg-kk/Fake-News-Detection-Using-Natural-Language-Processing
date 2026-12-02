# FND-08 · Đo tác động của dấu nguồn Reuters

**Người phụ trách:** Quốc Huy

**Dữ liệu trọng tâm:** Cùng bài, cùng phép chia và cấu hình Logistic Regression đã chốt. So sánh văn bản giữ và bỏ dấu nguồn đầu bài.

**Đầu ra:** src/fake_news/source_ablation.py và results/tables/source_ablation.csv

**Phụ thuộc:** FND-04 · #4, FND-06 · #6

### Tiêu chí nghiệm thu

- [ ] Tạo hai biến thể chỉ khác ở bước bỏ dấu nguồn của phần đầu bài. Áp dụng cùng quy tắc cho cả train, validation và test.
- [ ] Huấn luyện lại từng pipeline trên train. Ghi số bài bị tác động ở mỗi tập, F1 lớp FAKE, Macro-F1 và chênh lệch theo điểm phần trăm.
- [ ] Trình bày một ví dụ trước/sau. Diễn giải giới hạn của phép đo vì phần văn phong riêng của nguồn báo vẫn còn.
