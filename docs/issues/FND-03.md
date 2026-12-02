# FND-03 · Chuẩn hóa văn bản và xử lý bài trùng

**Người phụ trách:** Tuấn Anh

**Dữ liệu trọng tâm:** Hai CSV gốc, title và text, các bài rỗng, bài lặp và nội dung giống nhau nhưng khác nhãn.

**Đầu ra:** src/fake_news/preprocess.py, tests/test_preprocess.py và data/processed/articles.csv (cục bộ)

**Phụ thuộc:** FND-02 · #2

### Tiêu chí nghiệm thu

- [ ] Gán article_id ổn định, bỏ bài thiếu cả tiêu đề lẫn nội dung. Giữ văn bản gốc bên cạnh bản dùng cho mô hình.
- [ ] Chuẩn hóa chữ, khoảng trắng và stop words tiếng Anh. Giữ các từ phủ định no, not, never. Bảo toàn dấu nguồn để chạy thí nghiệm đối chứng.
- [ ] Loại bản trùng chính xác, xử lý nhóm xung đột nhãn và tạo group_id cho bài gần trùng theo quy tắc có tài liệu. Kiểm thử phủ định, bài rỗng và bài trùng.
