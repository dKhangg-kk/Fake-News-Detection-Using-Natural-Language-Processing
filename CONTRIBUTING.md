# Quy ước pull request

## Từ issue đến nhánh

Mỗi PR giải quyết một issue. Mở bảng phân công, xem phụ thuộc và đầu ra. Nếu chỉ đang viết khung trước khi nhận dữ liệu, mở Draft PR và ghi phần còn chờ. Dùng số GitHub thật từ trang issue cho tên nhánh và dòng đóng issue.

```bash
git switch main
git pull --ff-only origin main
git switch -c feat/12-split-manifest
```

Trong ví dụ, 12 là số minh họa. Tiền tố nhánh gồm `feat/` cho chức năng, `data/` cho khảo sát, `docs/` cho tài liệu và `fix/` cho sửa lỗi.

## Commit và mở PR

Commit theo một thay đổi có nghĩa, ví dụ `feat: kiểm tra group_id giữa các tập`. Chỉ thêm tệp thuộc phạm vi issue rồi push nhánh bằng `git push -u origin HEAD`. Mở PR vào `main` với tiêu đề dạng `[FND-07] Chốt manifest chia tập`. Trong phần mô tả ghi `Closes #12` với số issue thực tế.

Điền mẫu PR: đầu ra, lệnh tái tạo từ thư mục gốc, cách kiểm tra và kết quả. Với thí nghiệm, ghi seed, phiên bản dữ liệu hoặc manifest, cấu hình và bảng kết quả. Với tài liệu, kiểm tra đường dẫn và thống nhất tên trường.

## Review và merge

Mời ít nhất một thành viên khác review. Người review đối chiếu checklist issue, chạy lệnh kiểm tra liên quan và kiểm tra việc chia tập hoặc dùng nhãn nếu PR thay đổi dữ liệu. Tác giả sửa trên cùng nhánh. Khi đã có một phê duyệt và các nhận xét đã xử lý, chọn **Squash and merge**. Sau merge, kiểm tra issue đã đóng và báo cho người nhận đầu ra ngay trên issue phụ thuộc.

Không commit môi trường ảo, dữ liệu báo nguyên văn, thông tin đăng nhập hoặc mô hình nhị phân lớn. Chỉ số, bảng dự đoán theo ID và manifest gọn được lưu trong Git để các thành viên có thể đối chiếu. Đây là quy ước review của nhóm.
