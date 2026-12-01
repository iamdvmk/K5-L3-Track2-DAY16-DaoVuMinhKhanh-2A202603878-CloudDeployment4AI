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

Dán dòng `chat_ok` khớp `request_id`. Ghi lại release và `tool_calls`.

## Danh tính, đường request và secret

Ghi ngắn gọn ai deploy, runtime dùng danh tính nào, request tới container bằng đường nào và runtime nhận key từ đâu.

## Dọn tài nguyên

Ghi lệnh, tên lab và bằng chứng hoàn tất. Với AWS, thêm kết quả xóa secret bạn đã tạo.

## Phần tự chọn hoặc lỗi còn gặp

Nếu có, ghi kết quả `v1 → v2 → v1` hoặc bước bị chặn cùng thông báo lỗi và phần đã xác minh.
