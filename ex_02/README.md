# Bài tập 2 (SS17): Cấu hình Logstash nhận log từ Spring Boot

## 1. File `logstash.conf` đã sửa hoàn chỉnh

Xem tệp đầy đủ tại: [`logstash.conf`](./logstash.conf)

```conf
input {
  tcp {
    port => 5000
    codec => json_lines
  }
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
  }
  stdout {
    codec => rubydebug
  }
}
```

---

## 2. Giải thích nguyên nhân & cơ chế của `codec => json_lines`

* **Lỗi trước khi sửa:** Plugin `tcp` mặc định sử dụng codec `line` / `plain`, coi toàn bộ chuỗi JSON do Spring Boot (`LogstashEncoder`) gửi qua TCP là một **chuỗi văn bản thô (raw string)** gắn vào trường `message` duy nhất (hoặc lỗi parse nếu dùng nhầm `json` không tách dòng trên luồng TCP liên tục).
* **Tác dụng của `codec => json_lines`:** Đọc luồng TCP liên tục phân tách theo ký tự xuống dòng `\n`, giải mã (parse) từng dòng thành **JSON object có cấu trúc** (tách riêng từng field `@timestamp`, `level`, `logger_name`, `message`, `stack_trace`, `app_name`...) trước khi đẩy sang Elasticsearch.

---

## 3. Kiểm tra cú pháp & Gửi log thử nghiệm

```bash
# Kiểm tra cú pháp file logstash.conf
docker run --rm -e XPACK_MONITORING_ENABLED=false \
  -v "$(pwd)/logstash.conf:/usr/share/logstash/pipeline/logstash.conf:ro" \
  docker.elastic.co/logstash/logstash:7.17.0 \
  logstash -f /usr/share/logstash/pipeline/logstash.conf --config.test_and_exit
```
