# Homework Session 17 - ELK/EFK Stack, Logstash Pipeline & Async Logging

Kho lưu trữ bài tập thực hành **Session 17 - DevOps** (thiết lập cụm Elasticsearch + Kibana, cấu hình Logstash TCP `json_lines`, phân loại Index động theo `app_name` và tối ưu `AsyncAppender` chống nghẽn/mất log).

---

## Danh Mục Bài Tập

| Bài tập | Nội dung chính | Thư mục | Tệp nộp chính | Trạng thái |
| :--- | :--- | :--- | :--- | :---: |
| **Bài tập 1** | Sửa `ELASTICSEARCH_HOSTS=http://elasticsearch:9200` cho Kibana (thay vì `9300`) | [`ex_01/`](ex_01/) | [`docker-compose.yml`](ex_01/docker-compose.yml), [`README.md`](ex_01/README.md) | Hoàn thành |
| **Bài tập 2** | Cấu hình Logstash TCP port `5000` nhận chuẩn `codec => json_lines` | [`ex_02/`](ex_02/) | [`logstash.conf`](ex_02/logstash.conf), [`README.md`](ex_02/README.md) | Hoàn thành |
| **Bài tập 3** | Phân loại Index động trên Elasticsearch bằng `%{[app_name]}-%{+YYYY.MM.dd}` | [`ex_03/`](ex_03/) | [`logstash.conf`](ex_03/logstash.conf), [`README.md`](ex_03/README.md) | Hoàn thành |
| **Bài tập 4** | Bọc `LogstashTcpSocketAppender` trong `AsyncAppender` (`neverBlock=true`) | [`ex_04/`](ex_04/) | [`logback-spring.xml`](ex_04/logback-spring.xml), [`README.md`](ex_04/README.md) | Hoàn thành |
