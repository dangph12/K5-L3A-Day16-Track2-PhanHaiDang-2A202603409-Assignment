# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Phan Hải Đăng - 2A202603409 |
| Cloud và cách triển khai | Google Cloud, triển khai bằng script CLI từ CMD qua Git Bash |
| Tên lab và Region | `day16-2a202603409`, `us-central1` |
| Release, provider và model | `v1`, `gemini`, `gemini-3.1-flash-lite` |
| Image digest | `sha256:81c62ea59a3f26a862da6ee7e982dca5c20906569cb4c4d4bd36b40099a18b37` |

Lượt chạy ngày 30/11/2026 trên project `project-213094d8-f72d-49bf-86d`.

## Deploy và kiểm chứng API

Lệnh triển khai chạy từ CMD với Docker Desktop đang hoạt động.

```cmd
"C:\Program Files\Git\bin\bash.exe" ./gcp/lab.sh deploy v1
```

Kết quả triển khai xác nhận revision nhận 100% traffic.

```text
Service [day16-2a202603409] revision [day16-2a202603409-00002-pr6] has been deployed and is serving 100 percent of traffic.
Service URL: https://day16-2a202603409-481903384940.us-central1.run.app
Deployed v1 (sha256:81c62ea59a3f26a862da6ee7e982dca5c20906569cb4c4d4bd36b40099a18b37).
```

Chạy kiểm chứng API từ cùng phiên CMD.

```cmd
"C:\Program Files\Git\bin\bash.exe" ./gcp/lab.sh verify
```

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "79c91fd968864b078e434fef92126c01", "reply": "Theo ghi chú Day 16, các bước chính để triển khai chatbot trên AWS bao gồm:\n\n1.  **Lưu trữ hình ảnh:** Sử dụng **ECR** (Elastic Container Registry) để lưu trữ Docker image của chatbot.\n2.  **Lập lịch dịch vụ:** Sử dụng **ECS** (Elastic Container Service) để quản lý và lập lịch chạy dịch vụ chatbot.\n3.  **Cung cấp tài nguyên:** Sử dụng **Fargate** để cung cấp môi trường tính toán (serverless) cho container.\n4.  **Giám sát:** Sử dụng **CloudWatch** để thu thập và theo dõi log từ chatbot."}
```

Script kiểm tra `GET /ready`, `GET /version` và `POST /chat` bằng ID token. Kết quả xác nhận trạng thái `ok`, có nội dung trả lời và `request_id`, đồng thời cấu hình release, provider và model giữa `/version` và `/chat` khớp nhau. Nội dung chatbot trả lời về AWS được giữ nguyên theo đầu ra thực tế. Lượt triển khai này sử dụng Google Cloud.

Proxy xác thực cũng khởi động thành công.

```text
Proxying to Cloud Run service [day16-2a202603409] in project [project-213094d8-f72d-49bf-86d] region [us-central1]
http://127.0.0.1:8080 proxies to https://day16-2a202603409-xnlr7b2ihq-uc.a.run.app
```

## Đối chiếu log

Các dòng Cloud Logging tương ứng với lượt kiểm chứng thành công.

```text
2026-11-30 10:09:22 INFO:     agent_ready version=v1 provider=gemini model=gemini-3.1-flash-lite
2026-11-30 10:16:47 GET 200 https://day16-2a202603409-xnlr7b2ihq-uc.a.run.app/ready
2026-11-30 10:16:47 GET 200 https://day16-2a202603409-xnlr7b2ihq-uc.a.run.app/version
2026-11-30 10:16:48 POST 200 https://day16-2a202603409-xnlr7b2ihq-uc.a.run.app/chat
2026-11-30 10:16:50 INFO:     chat_ok request_id=79c91fd968864b078e434fef92126c01 version=v1 latency_ms=2360 tool_calls=1
```

`request_id=79c91fd968864b078e434fef92126c01` trùng với kết quả `DAY16_SMOKE`. Request chạy release `v1`, gọi tool một lần và có độ trễ xử lý 2360 ms.

## Danh tính, đường request và secret

- Danh tính deploy là tài khoản người dùng đăng nhập qua `gcloud` trên máy cá nhân. Log được lưu chưa ghi email cụ thể. Tài khoản này thực hiện các thao tác tạo tài nguyên, đẩy image và triển khai Cloud Run theo quyền IAM được cấp.
- Runtime sử dụng service account riêng `day16-2a202603409@project-213094d8-f72d-49bf-86d.iam.gserviceaccount.com`. Script gắn service account này vào Cloud Run và cấp `roles/secretmanager.secretAccessor` trên secret của lab.
- Docker build image Linux amd64 và đẩy lên Artifact Registry. Cloud Run triển khai image theo digest đã ghi ở trên.
- Client gửi HTTPS tới Cloud Run. Cloud Run kiểm tra danh tính caller qua IAM, sau đó chuyển request tới ứng dụng FastAPI trong container ở cổng 8080. Lệnh `verify` gửi Bearer ID token. Proxy cung cấp địa chỉ localhost để gọi dịch vụ bằng phiên xác thực `gcloud`.
- Caller cần quyền `run.routes.invoke`, có thể được cấp qua `roles/run.invoker` trên service. Quyền deploy dùng để quản lý tài nguyên, còn quyền runtime dùng để ứng dụng truy cập secret khi chạy.
- API key được lưu trong Secret Manager với tên `day16-2a202603409-llm-api-key`. Theo cấu hình mặc định của script, Cloud Run gắn một version cụ thể của secret vào biến môi trường `LLM_API_KEY`. Ứng dụng dùng key để gọi Gemini.

## Dọn tài nguyên

Sau khi lưu bằng chứng, chạy lệnh cleanup cho lab `day16-2a202603409`.

```cmd
"C:\Program Files\Git\bin\bash.exe" ./gcp/lab.sh destroy
```

Các dòng xác nhận hoàn tất từ đầu ra cleanup.

```text
Deleted service [day16-2a202603409].
Deleted secret [day16-2a202603409-llm-api-key].
deleted service account [day16-2a202603409@project-213094d8-f72d-49bf-86d.iam.gserviceaccount.com]
Deleted repository [day16-2a202603409].
cleanup_ok lab=day16-2a202603409
```

Đầu ra xác nhận đã xóa Cloud Run service, secret, service account và Artifact Registry repository của lab.

## Phần tự chọn hoặc lỗi còn gặp

Lượt chạy được ghi nhận triển khai và kiểm chứng release `v1`. Chưa có bằng chứng cho phần tự chọn `v1 → v2 → v1`.

Các lỗi gặp trong quá trình thực hiện và cách xử lý được ghi nhận như sau.

- Truy cập trực tiếp URL bằng trình duyệt hoặc request thiếu xác thực trả HTTP 403. Sau đó `verify` dùng ID token và proxy xác thực hoạt động thành công.
- Gửi `POST /ready` trả HTTP 405 do sai phương thức. Gửi lại `GET /ready` trả HTTP 200.
- Git Bash chuyển `/ready` thành đường dẫn Windows, khiến kiểm chứng báo `http.client.InvalidURL`. Đã loại `DAY16_HEALTH_PATH` khỏi chuyển đổi biến môi trường MSYS2 và chạy `verify` thành công.
- Kiểm tra owner của Artifact Registry báo sai vì đầu ra mô tả repository trên stderr bị ghép vào giá trị label. Đã tách stdout và stderr trong kiểm tra tài nguyên, đồng thời xử lý ký tự xuống dòng Windows. Deploy và cleanup sau đó hoàn tất.
