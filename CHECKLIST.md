# Checklist Day 16

> [!IMPORTANT]
> **Thu hồi tài nguyên là bước bắt buộc, kể cả khi dừng giữa chừng.** Chọn [lệnh cleanup đúng nhánh](README.md) và giữ `.states/` đến khi thấy `cleanup_ok lab=...`.

## CP0 · Setup

- [x] Docker và CLI chạy được. Phiên đăng nhập trỏ tới đúng tài khoản cloud của bạn.
- [x] Đã chọn đúng một cloud và một phương thức deploy. Đã ghi tên lab, Region và project nếu dùng Google Cloud.
- [x] `app/read_key.py .env --settings` xác nhận đúng provider và model. Key API có sẵn trong `.env` hoặc môi trường shell.

## CP1 · Deploy

- [x] Đã tự tạo secret chứa key LLM (AWS: `create-secret`; Google Cloud: tạo khi deploy).
- [x] Dịch vụ chạy trên ECS Fargate hoặc Cloud Run.
- [x] Đã lưu release và image digest `sha256:...`.

## CP2 · Verify

- [x] `verify` cho `status: ok` và đúng release, provider, model.
- [x] `verify` có phản hồi chatbot và `request_id`.

## CP3 · Đối chiếu

- [x] `chat_ok` trong CloudWatch hoặc Cloud Logging có cùng `request_id` và release.
- [x] Báo cáo phân biệt quyền deploy và quyền runtime, chỉ ra nơi chứa key và đường request.

## CP4 · Cleanup và nộp

- [x] Đã lưu bằng chứng trước khi dọn.
- [x] Lệnh dọn đúng nhánh in `cleanup_ok lab=...`. Đã lưu dòng này cho đúng tên lab.
- [ ] AWS: đã xóa secret tự tạo và lưu đầu ra có `DeletionDate`.
  Không áp dụng cho lượt chạy Google Cloud. Bằng chứng xóa secret nằm trong `submission/REPORT.md`.
- [x] Đã điền báo cáo và kiểm tra bản nộp theo [SUBMISSION.md](SUBMISSION.md). Bằng chứng chỉ chứa dữ liệu mẫu và phần thông tin được phép chia sẻ.
