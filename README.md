# Fake News Detection Using Natural Language Processing

Đồ án môn **Tính toán thông minh**. Nhóm dùng tiêu đề và nội dung bài báo tiếng Anh trong ISOT để so sánh **TF-IDF + Logistic Regression** với **TF-IDF + Random Forest**. Một thí nghiệm riêng đo mức thay đổi F1 khi bỏ phần ghi nguồn Reuters ở đầu bài.

## Bắt đầu

1. Tìm tên mình trong [bảng phân công](docs/PHAN_CONG.md), mở mã FND tương ứng để xem đầu vào, phụ thuộc và tiêu chí nghiệm thu.
2. Đọc [quy ước pull request](CONTRIBUTING.md) trước khi tạo nhánh.
3. Từ thư mục gốc, tạo môi trường Python và cài các gói dùng chung.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

4. Tải bản ISOT trên Kaggle, giải nén và đặt **Fake.csv** và **True.csv** vào `data/raw/`. Nhãn chung là `FAKE = 1`, `REAL = 0`. Ân sẽ ghi thông tin phiên bản và mã băm tệp ở FND-02. [Bản Kaggle](https://www.kaggle.com/datasets/emineyetm/fake-news-detection-datasets) · [Nhóm nghiên cứu ISOT](https://onlineacademiccommunity.uvic.ca/isot/2022/11/27/fake-news-detection-datasets/)

## Cấu trúc

| Thư mục | Nội dung |
|---|---|
| `data/raw/` | Hai tệp CSV tải từ Kaggle, lưu cục bộ |
| `data/processed/` | Bài đã làm sạch, tái tạo bằng mã nguồn |
| `data/splits/` | Manifest ID và nhãn dùng chung cho mọi mô hình |
| `notebooks/` | Khảo sát dữ liệu và minh họa |
| `src/fake_news/` | Mã tiền xử lý, chia tập, huấn luyện và đánh giá |
| `tests/` | Kiểm thử làm sạch và chia tập |
| `results/{tables,figures,predictions}/` | Bảng chỉ số, hình và dự đoán theo ID |
| `docs/` | Phân công, hồ sơ dữ liệu, giao thức thí nghiệm, báo cáo |
| `.github/` | Mẫu PR và issue |

Repo khởi đầu chứa khung làm việc. Các tệp đầu ra trong từng issue sẽ được bổ sung qua PR của thành viên phụ trách. Xem [PDF phân công](docs/Phan_cong_ISOT.pdf).
