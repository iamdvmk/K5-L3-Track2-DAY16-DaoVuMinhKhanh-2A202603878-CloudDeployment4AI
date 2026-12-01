# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | Google Cloud · gcloud CLI (`./gcp/lab.sh deploy v1`) |
| Tên lab và Region | `day16-2a202603878` · `us-central1` |
| Release, provider và model | `v1` · `openai` · `gpt-4o-mini` |
| Image digest | `sha256:7d733c1f2209255b3c0c8bdad0b9464e68d2485a13a720ef20edd5d7bbf52fbf` |

## Deploy và kiểm chứng API

```text
Service [day16-2a202603878] revision [day16-2a202603878-00001-nnk] has been deployed and is serving 100 percent of traffic.
Deployed v1 (sha256:7d733c1f2209255b3c0c8bdad0b9464e68d2485a13a720ef20edd5d7bbf52fbf).
```

## Đối chiếu log

chat_ok request_id=2660d17421a1441aac6023939c269f38 version=v1 latency_ms=7605 tool_calls=4

## Danh tính, đường request và secret

**Danh tính deploy:** tài khoản Google của tôi (d***@gmail.com, `roles/owner` trên project
`day16-2a202603878`), đăng nhập bằng `gcloud auth login`. Danh tính này bật API, tạo Artifact
Registry repo, service account, Secret Manager secret, push image (Docker login bằng access token
của gcloud) và deploy Cloud Run.

**Danh tính runtime:** service account riêng
`day16-2a202603878@day16-2a202603878.iam.gserviceaccount.com`, gắn vào service bằng
`--service-account`. Nó không có vai trò nào ở cấp project, chỉ được cấp
`roles/secretmanager.secretAccessor` trên đúng secret `day16-2a202603878-llm-api-key`
(least privilege). Container không dùng danh tính của tôi.

**Đường request:** máy tôi → HTTPS tới URL `*.run.app`, kèm header `Authorization: Bearer <ID token>`
lấy từ `gcloud auth print-identity-token` → Cloud Run kiểm tra IAM (`--no-allow-unauthenticated`,
caller cần `run.routes.invoke`; tôi là Owner nên có quyền) → revision
`day16-2a202603878-00001-nnk` → container cổng 8080 (uvicorn/FastAPI) → `/chat` → agent gọi
OpenAI qua HTTPS ra ngoài. Request không có token sẽ bị chặn trước khi tới container.

**Secret:** key chỉ nằm trong `.env` trên máy tôi (không commit). Lúc deploy, script ghi key vào
Secret Manager thành version `1` (`gcloud secrets versions add`, key không in ra terminal). Cloud Run
khai báo `--set-secrets LLM_API_KEY=day16-2a202603878-llm-api-key:1`. Khi instance khởi động, Cloud
Run dùng service account runtime để đọc đúng version đó và đưa vào biến môi trường `LLM_API_KEY`.
Key không nằm trong image, không nằm trong cấu hình revision dạng plaintext và không bị ghi vào log.

Kiểm tra lại sau khi dọn (Cloud Run service, secret, Artifact Registry repo của lab đều không còn):
 
```text
$ gcloud run services list --region us-central1 --filter="metadata.name=day16-2a202603878"
Listed 0 items.
$ gcloud secrets list --filter="name~day16-2a202603878"
Listed 0 items.
$ gcloud artifacts repositories list --location us-central1 --filter="name~day16-2a202603878"
Listed 0 items.
```
 
## Phần tự chọn hoặc lỗi còn gặp
 
**L4 (v1 → v2 → v1):** không thực hiện.
 
**Lỗi khi dọn tài nguyên (đã xử lý):** lần chạy `./gcp/lab.sh destroy` đầu tiên dừng lại trước khi xóa bất kỳ tài nguyên nào, với thông báo:
 
```text
Artifact Registry repository day16-2a202603878 belongs to another lab run. Check LAB_NAME and the checkout.
```
 
- **Xác minh:** mã owner trong biên nhận `gcp/.states/cli/.../day16-2a202603878.owner` và nhãn `day16_owner` của repo là cùng một giá trị (`50e73e96…bdb721`), tức tài nguyên đúng là của lượt chạy này.
- **Nguyên nhân:** hàm `resource_state` trong `gcp/lab.sh` lấy kết quả `describe` bằng `2>&1`. Với gcloud hiện tại, `gcloud artifacts repositories describe` in thêm `Encryption: Google-managed key` và `Repository Size: …` ra stderr, nên chuỗi đem so sánh không còn bằng mã owner.
- **Cách xử lý:** sửa cục bộ `resource_state` để chỉ so sánh stdout, còn stderr được đọc riêng để vẫn nhận diện lỗi `NOT_FOUND`. Sau khi sửa, `bash -n` hợp lệ và `tests/test_cleanup.py` vẫn qua 7/7. Chạy lại `./gcp/lab.sh destroy` thì in `cleanup_ok` như trên.
Ngoài ra, nhánh AWS bị dừng ở bước xác minh tài khoản (AWS yêu cầu tải giấy tờ, có thể mất tới 24 giờ), nên tôi chuyển sang nhánh Google Cloud. Rubric áp dụng như nhau cho hai cloud.