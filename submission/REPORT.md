# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Lê Thanh Hà · 2A202603901 (lấy từ tên repo, hãy kiểm tra lại) |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy v1`) |
| Tên lab và Region | `day16-2a202603901` · `us-east-1` |
| Release, provider và model | `v1` · `deepseek` · `deepseek-flash` |
| Image digest | `sha256:a68a8fea5d36d089e0e48cfcb547bd5b126ac2c39e748ed59ff2a6010e88db81` |

## Deploy và kiểm chứng API

Dòng xác nhận deploy:

```
Deployed v1 (sha256:a68a8fea5d36d089e0e48cfcb547bd5b126ac2c39e748ed59ff2a6010e88db81). Run aws/lab.sh endpoint to get the task URL.
```

Bằng chứng dịch vụ chạy trên cloud (`aws ecs describe-services`, cluster `day16-2a202603901`, service `chatbot`):

```
{ "status": "ACTIVE", "desired": 1, "running": 1, "launchType": "FARGATE" }
```

Kết quả `./aws/lab.sh verify`:

```
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "deepseek-flash", "provider": "deepseek", "request_id": "3b88d96537d34b6b8f4b72894cf25aec", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud là:\n\n**AWS**\n1. Đóng gói ứng dụng thành container image và lưu trong **ECR**.\n2. Dùng **ECS** để điều phối (schedule) service.\n3. **Fargate** cung cấp compute (không cần quản lý server).\n4. Logs được gửi về **CloudWatch**.\n\n**Google Cloud**\n1. Đóng gói container image và lưu trong **Artifact Registry**.\n2. **Cloud Run** phục vụ container.\n3. Logs được gửi về **Cloud Logging**.\n\nLưu ý: nhớ xử lý secrets (không hard-code key/API key vào image) — bạn muốn mình xem thêm phần secrets trong ghi chú không?"}
```

## Đối chiếu log

Dòng `chat_ok` từ CloudWatch (`./aws/lab.sh logs`, lọc theo `request_id`):

```
2026-12-01T09:54:41.491000+00:00 ecs/chatbot/1b0575de74f9494cbb7eaea59d847d96 INFO:     chat_ok request_id=3b88d96537d34b6b8f4b72894cf25aec version=v1 latency_ms=2673 tool_calls=2
```

Release: `v1` · `tool_calls`: 2 · `latency_ms`: 2673.

## Danh tính, đường request và secret

Có hai danh tính khác nhau: một cái để **triển khai**, một cái để **chạy** chatbot.

- **Danh tính deploy:** IAM user `day16-2a202603901` do mình tự tạo, có `AdministratorAccess`, dùng qua profile CLI `day16b`. Danh tính này chạy `./aws/lab.sh deploy v1` trên máy mình: build image, đẩy lên ECR, rồi tạo stack CloudFormation (VPC, ECS, IAM role, log group). Nó chỉ dùng lúc deploy và dọn, không nằm trong container.
- **Danh tính runtime:** `TaskExecutionRole` do stack CloudFormation tạo cho ECS. Role này chỉ có ba quyền, đúng như `aws/infra.yaml`: kéo image từ đúng ECR repo của stack (và `ecr:GetAuthorizationToken`, vì action này không giới hạn theo resource), ghi log vào log group của stack, và đọc đúng ARN secret chứa key (`secretsmanager:GetSecretValue`). Template không đặt task role cho container, vì code chỉ gọi nhà cung cấp LLM qua HTTPS và không cần quyền AWS nào khác.
- **Đường request:** máy mình → địa chỉ IPv4 công khai của task Fargate, cổng TCP 8080 → security group chỉ cho phép IPv4 `/32` của mình (`STUDENT_CIDR`) đi vào, nên IP khác bị chặn → FastAPI trong container → gọi ra provider DeepSeek qua HTTPS (cổng 443, security group cho phép outbound 443). Task có public IP (`AssignPublicIp: ENABLED`) để kéo image và gọi LLM; không có load balancer hay NAT.
- **Nơi lưu và cách nhận key:** key DeepSeek nằm trong AWS Secrets Manager, secret `day16/day16-2a202603901/llm-api-key/deepseek` do `./aws/lab.sh create-secret` tạo từ `.env` trên máy mình (deploy chạy với `KeyStore=secretsmanager`). Khi task khởi động, ECS dùng execution role đọc secret theo ARN và đưa vào biến môi trường `LLM_API_KEY` của container qua trường `Secrets` trong task definition. Key không nằm trong image, không nằm trong template và không xuất hiện trong log.

## Dọn tài nguyên

Lệnh dọn (cùng terminal, `AWS_REGION=us-east-1`, `LAB_NAME=day16-2a202603901`):

```
./aws/lab.sh destroy
cleanup_ok lab=day16-2a202603901
```

Xoá secret đã tự tạo:

```
aws secretsmanager delete-secret --region us-east-1 --secret-id <ARN secret của lab>
{
    "ARN": "arn:aws:secretsmanager:us-east-1:<account>:secret:day16/day16-2a202603901/llm-api-key/deepseek-dwwMeU",
    "Name": "day16/day16-2a202603901/llm-api-key/deepseek",
    "DeletionDate": "2026-12-31T16:58:05.831000+07:00"
}
```

Kiểm tra sau khi dọn: không còn ECS cluster, stack CloudFormation, ECR repository hay log group `/ecs/day16*` nào của lab.

## Phần tự chọn hoặc lỗi còn gặp

Không làm L4. Ghi chú về quá trình: tài khoản AWS đầu tiên (gói Free, sau đó nâng cấp lên Paid) bị một service control policy của tổ chức chặn các dịch vụ ECR, ECS, EC2, CloudFormation và Secrets Manager (`explicit deny in a service control policy`, kể cả sau khi nâng cấp). Lượt chạy chính thức dùng một tài khoản AWS khác, không thuộc tổ chức nào.
