# FND-06 · Khảo sát rò rỉ nhãn qua chủ đề và nguồn báo

**Người phụ trách:** Ân

**Dữ liệu trọng tâm:** Chỉ dùng tập train, nối article_id với subject, label và phần mở đầu bài gốc.

**Đầu ra:** notebooks/source_audit.ipynb và results/tables/source_audit.csv

**Phụ thuộc:** FND-02 · #2, FND-07 · #7

### Tiêu chí nghiệm thu

- [ ] Lập bảng chéo subject × label và tỷ lệ bài có dấu (Reuters) ở đầu bài theo từng lớp.
- [ ] Minh họa một trường hợp quy tắc nhận diện đúng dấu nguồn và một trường hợp nhắc Reuters trong nội dung cần giữ lại.
- [ ] Ghi mẫu nhận diện và số bài khớp để Quốc Huy dùng trong thí nghiệm. Giải thích vì sao subject và date chỉ dùng cho khảo sát.
