# Bài thực hành 05 – Two-Phase Commit

## 1. Thông tin sinh viên

- Trường: Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh
- Khoa: Công nghệ Thông tin 2
- Học phần: INT1405 – Hệ thống Phân tán
- Họ và tên: Nguyễn Đăng Khoa
- Mã sinh viên: N23DCCN030
- Lớp: D23CQCNPM01-N
- Email: n23dccn030@student.ptithcm.edu.vn

## 2. Nội dung bài tập

Thực hiện một giao dịch trên ba participant qua TCP. Theo dõi quyết định chung khi tất cả đồng ý, khi một participant từ chối và khi coordinator dừng giữa giao dịch.

## 3. Cách thực hiện

Ở pha bỏ phiếu, participant ghi phiếu vào WAL và đồng bộ xuống đĩa trước khi trả lời. Participant đồng ý chuyển sang READY và giữ khóa. Ở pha quyết định, coordinator ghi bền vững GLOBAL_COMMIT hoặc GLOBAL_ABORT trước khi phát quyết định. Sau khi khởi động lại, mỗi tiến trình đọc WAL để xác định bước tiếp theo.

[Báo cáo thiết kế](docs/lab5-design-report.pdf) · [Kết quả mười kịch bản](evidence/results.json) · [Trace phục hồi](evidence/coordinator-wait-crash/trace.txt)

## 4. Hướng dẫn cài đặt và chạy chương trình

Dùng Python 3.12 và thư viện chuẩn. Chạy trong PowerShell tại thư mục gốc của bài.

```powershell
py -3.12 -m twopc demo
```

Lệnh mặc định chạy ba tình huống trên. Dùng `py -3.12 -m twopc demo --scenario all` để chạy đủ mười tình huống. Dữ liệu mới nằm trong `runs/`, tách khỏi WAL mẫu trong `evidence/`.

## 5. Kết quả thực hiện

Khi cả ba đồng ý, P1, P2, P3 lần lượt lưu 10, 20, 30. Khi P3 từ chối, cả ba giữ giá trị 0. Trong ca coordinator dừng trước khi có quyết định, các participant ở READY và bị chặn. Sau khi khởi động lại, coordinator thấy WAL chỉ có START_2PC, ghi GLOBAL_ABORT và nhận đủ ba ACK.

![Ba phiếu đồng ý và GLOBAL_COMMIT](screenshots/commit.png)

![P3 bỏ phiếu hủy](screenshots/abort.png)

![Các node chờ ở READY và phục hồi từ WAL](screenshots/recovery.png)

## 6. Kiểm thử

```powershell
py -3.12 -m unittest discover -s tests -v
py -3.12 tools/check_evidence.py
```

40/40 kiểm thử đạt. Lệnh thứ hai đối chiếu 12 tệp WAL của ba tình huống với quyết định và dữ liệu cuối.
