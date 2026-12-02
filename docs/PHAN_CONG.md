# Phân công nhóm

Mỗi thành viên phụ trách hai issue. Mã FND dùng để tra cứu xuyên suốt dự án.

| Thành viên | Issue | Dữ liệu tập trung | Bàn giao |
|---|---|---|---|
| **Khang** | [FND-01 · #1](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/1) Thống nhất giao thức đánh giá<br>[FND-10 · #10](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/10) Tổng hợp kết quả và chuẩn bị báo cáo | Các cột ISOT, nhãn FAKE = 1 và REAL = 0, cấu trúc dữ liệu giữa các bước. | Hướng dẫn đánh giá, bảng chỉ số, ma trận nhầm lẫn và báo cáo. |
| **Ân** | [FND-02 · #2](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/2) Thu thập dữ liệu và lập hồ sơ nguồn<br>[FND-06 · #6](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/6) Khảo sát rò rỉ nhãn qua chủ đề và nguồn báo | Bản Kaggle của emineyetm, hai tệp gốc Fake.csv và True.csv, tài liệu ISOT của University of Victoria. | Hướng dẫn tải, thống kê dữ liệu và bảng đối chiếu dấu nguồn. |
| **Tuấn Anh** | [FND-03 · #3](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/3) Chuẩn hóa văn bản và xử lý bài trùng<br>[FND-07 · #7](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/7) Chốt train, validation và test dùng chung | Hai CSV gốc, title và text, các bài rỗng, bài lặp và nội dung giống nhau nhưng khác nhãn. | Mã tiền xử lý, kiểm thử và danh sách ID theo từng tập. |
| **Quốc Huy** | [FND-04 · #4](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/4) Huấn luyện TF-IDF + Logistic Regression<br>[FND-08 · #8](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/8) Đo tác động của dấu nguồn Reuters | ID train/validation, title + text đã chuẩn hóa, nhãn ISOT và mã nhóm trùng. | Pipeline Logistic Regression và bảng thí nghiệm bỏ dấu nguồn. |
| **Gia Huy** | [FND-05 · #5](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/5) Huấn luyện TF-IDF + Random Forest<br>[FND-09 · #9](https://github.com/dKhangg-kk/Fake-News-Detection-Using-Natural-Language-Processing/issues/9) Phân tích lỗi của hai mô hình | Cùng ID train/validation/test, dữ liệu đầu vào và cấu hình TF-IDF đối chứng với Logistic Regression. | Pipeline Random Forest, dự đoán theo ID và bảng phân tích lỗi. |

## Thứ tự bàn giao

1. Khang và Ân bắt đầu giao thức và hồ sơ nguồn song song.
2. Tuấn Anh làm sạch và chốt manifest. Quốc Huy và Gia Huy có thể chuẩn bị mã mô hình bằng dữ liệu mẫu trong lúc chờ.
3. Sau khi có manifest, Quốc Huy và Gia Huy huấn luyện song song. Ân khảo sát dấu nguồn trên train.
4. Quốc Huy chạy thí nghiệm bỏ dấu nguồn, Gia Huy đối chiếu lỗi. Khang dùng các bảng kết quả để chốt báo cáo.

[Quy ước PR](../CONTRIBUTING.md) · [Bản PDF](Phan_cong_ISOT.pdf)
