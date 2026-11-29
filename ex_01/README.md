# Bài tập 1 (SS17): Khởi tạo môi trường EFK Stack với Docker Compose

## 1. Phân tích nguyên nhân lỗi `Elasticsearch is unreachable` / `Kibana server is not ready yet`

* Elasticsearch sử dụng **2 cổng** hoàn toàn khác nhau:
  1. **Port `9200` (HTTP REST API):** Cổng giao tiếp chuẩn cho Kibana, Logstash, Beats, `curl` và các ứng dụng khách gửi truy vấn/đẩy log.
  2. **Port `9300` (Internal Transport Protocol):** Cổng giao tiếp nhị phân nội bộ giữa các node Elasticsearch trong cùng cluster, **không dùng cho giao tiếp HTTP của Kibana**.
* Cấu hình cũ đặt `ELASTICSEARCH_HOSTS=http://elasticsearch:9300` khiến Kibana gửi HTTP request vào cổng transport `9300`, dẫn đến lỗi kết nối và Kibana bị treo ở thông báo `Kibana server is not ready yet`.

---

## 2. File `docker-compose.yml` đã sửa hoàn chỉnh

Xem tệp đầy đủ tại: [`docker-compose.yml`](./docker-compose.yml)

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:7.17.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
      - xpack.security.enabled=false
      - JDK_JAVA_OPTIONS=-XX:-UseContainerSupport
    ports:
      - "9200:9200"
    volumes:
      - es_data:/usr/share/elasticsearch/data
    healthcheck:
      test: ["CMD-SHELL", "curl -sf http://localhost:9200/_cluster/health || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 20s
    restart: unless-stopped

  kibana:
    image: docker.elastic.co/kibana/kibana:7.17.0
    container_name: kibana
    environment:
      # SỬA LỖI: Sử dụng port HTTP 9200
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    ports:
      - "5601:5601"
    depends_on:
      elasticsearch:
        condition: service_healthy
    restart: unless-stopped

volumes:
  es_data:
```

---

## 3. Lệnh khởi chạy & kiểm tra kết quả

```bash
# Khởi chạy Elasticsearch và Kibana
docker compose up -d

# Kiểm tra Elasticsearch HTTP API (port 9200)
curl -s http://localhost:9200/_cluster/health

# Kiểm tra trạng thái Kibana (port 5601)
curl -s http://localhost:5601/api/status
```
*(Truy cập giao diện Kibana tại `http://localhost:5601` hoặc `http://<IP_VPS>:5601` hiển thị bình thường).*
