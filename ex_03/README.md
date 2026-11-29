# Bài tập 3 (SS17): Phân loại Log theo Index trên Elasticsearch

## 1. File `logstash.conf` đã sửa khối `output`

Xem tệp đầy đủ tại: [`logstash.conf`](./logstash.conf)

```conf
input {
  tcp {
    port => 5000
    codec => json_lines
  }
}

filter {
  if ![app_name] {
    mutate {
      add_field => { "app_name" => "unknown-service" }
    }
  }
  mutate {
    lowercase => [ "app_name" ]
  }
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "%{[app_name]}-%{+YYYY.MM.dd}"
    ilm_enabled => false
  }
}
```

---

## 2. Giải thích cơ chế Index động

* **`index => "%{[app_name]}-%{+YYYY.MM.dd}"`:**
  - `%{[app_name]}`: Lấy giá trị từ trường `app_name` bên trong sự kiện JSON do `logback-spring.xml` (`<customFields>`) gửi lên.
  - `%{+YYYY.MM.dd}`: Tự động điền ngày theo trường `@timestamp` của sự kiện để tách index theo ngày (dễ dàng áp dụng chính sách xóa log cũ ILM).
* **`ilm_enabled => false`:**
  - Bắt buộc tắt ILM mặc định trên Logstash 7.x khi dùng tên `index` động, giúp Logstash không tự chuyển hướng log về alias `logstash-*` mặc định thay cho `%{[app_name]}-%{+YYYY.MM.dd}`.
* **Khối `filter` bổ sung an toàn:**
  - Nếu bản ghi thiếu `app_name`, gán giá trị dự phòng `unknown-service` để tránh Elasticsearch tạo ra index tên lỗi `%{[app_name]}-...`.
  - `lowercase => [ "app_name" ]`: Elasticsearch **cấm tuyệt đối** ký tự in hoa trong tên index, nên chuyển toàn bộ sang chữ thường giúp đảm bảo không bị lỗi `InvalidIndexNameException`.

---

## 3. Kiểm tra Index trên Elasticsearch

```bash
curl -s "http://localhost:9200/_cat/indices?v"
```
*Kết quả mong muốn hiển thị tách biệt 2 index theo từng microservice:*
```text
health status index                    uuid                   pri rep docs.count ...
yellow open   user-service-2026.11.29  ...                    1   1   1          ...
yellow open   order-service-2026.11.29 ...                    1   1   1          ...
```
*(Lưu ý: Trên các hệ thống Elasticsearch cài mới mặc định `0` replica hoặc `1` replica single-node sẽ có health `green`/`yellow`).*
