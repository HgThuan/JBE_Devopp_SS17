# Bài tập 4 (SS17): Phân tích và sửa lỗi Lost Log khi Logstash nghẽn

## 1. Phân tích: Vì sao `LogstashTcpSocketAppender` đồng bộ làm chậm hoặc treo ứng dụng chính?

1. **Chặn trực tiếp luồng xử lý nghiệp vụ (Blocking I/O trên Request Thread):**
   - Trong cấu hình cũ không có hàng đợi bất đồng bộ, mỗi khi một API của Spring Boot gọi `log.info(...)` / `log.error(...)`, chính **Thread xử lý HTTP Request (Tomcat Worker Thread)** phải trực tiếp ghi dữ liệu vào TCP socket gửi tới `logstash:5000`.
2. **Hiệu ứng tắc nghẽn (Backpressure) ở mức 10.000 log/giây:**
   - Khi Logstash xử lý không kịp ở đợt Sale, bộ đệm nhận (TCP Receive Buffer) phía Logstash đầy $\rightarrow$ TCP phát tín hiệu **Zero Window** về máy gửi $\rightarrow$ bộ đệm gửi (TCP Send Buffer) trên container Spring Boot cũng đầy theo.
   - Kết quả: Thao tác ghi log bị treo chờ hoặc Timeout trên TCP socket. Toàn bộ hàng trăm Tomcat Worker Threads bị giữ kẹt tại dòng gọi `log.info()`, dẫn đến **cạn kiệt Thread Pool** — mọi request đặt hàng/thanh toán của khách hàng đều bị chậm hoặc lỗi `504 Gateway Timeout`.

---

## 2. Giải pháp: Cấu hình `AsyncAppender` trong `logback-spring.xml`

Xem tệp cấu hình đầy đủ tại: [`logback-spring.xml`](./logback-spring.xml)

```xml
<appender name="LOGSTASH" class="net.logstash.logback.appender.LogstashTcpSocketAppender">
    <destination>logstash:5000</destination>
    <reconnectionDelay>5 second</reconnectionDelay>
    <keepAliveDuration>5 minutes</keepAliveDuration>
    <ringBufferSize>16384</ringBufferSize>
    <encoder class="net.logstash.logback.encoder.LogstashEncoder">
        <customFields>{"app_name":"order-service","env":"production"}</customFields>
    </encoder>
</appender>

<appender name="ASYNC_LOGSTASH" class="ch.qos.logback.classic.AsyncAppender">
    <queueSize>8192</queueSize>
    <discardingThreshold>0</discardingThreshold>
    <neverBlock>true</neverBlock>
    <includeCallerData>false</includeCallerData>
    <appender-ref ref="LOGSTASH" />
</appender>
```

### Giải thích cơ chế & các tham số quan trọng:
* **`AsyncAppender`:** Hoạt động theo mô hình Producer–Consumer. Request Thread chỉ mất vài nanosecond để đẩy sự kiện log vào hàng đợi trong RAM (`BlockingQueue`) rồi trả kết quả HTTP ngay cho khách hàng; một Background Worker Thread riêng của Logback sẽ âm thầm lấy log từ hàng đợi gửi qua TCP tới Logstash.
* **`<queueSize>8192</queueSize>`:** Sức chứa hàng đợi đệm 8.192 log events để hấp thụ các đợt tăng tải đột biến. *(Lưu ý thêm: `LogstashTcpSocketAppender` bản thân nó cũng có `ringBufferSize` nội bộ dùng LMAX Disruptor — cấu hình `16384` giúp tăng thêm độ chịu tải).*
* **`<discardingThreshold>0</discardingThreshold>`:** Mặc định khi queue còn trống dưới 20%, Logback tự vứt bỏ log `TRACE`/`DEBUG`/`INFO`. Đặt `0` giúp giữ lại tất cả log `INFO` cho tới khi queue đầy hẳn.
* **`<neverBlock>true</neverBlock>` *(Chốt chặn an toàn tối thượng)*:** Ngay cả khi Logstash sập hoàn toàn khiến queue đầy 100%, luồng xử lý HTTP chính của Spring Boot **tuyệt đối không bị block**, bảo vệ dịch vụ đặt hàng sống sót qua đợt Sale.
* **Kiến trúc khuyến nghị bổ sung cho Production để không mất log khi tràn RAM:** Kết hợp ghi ra file JSON cuộn cục bộ (`RollingFileAppender`) rồi dùng **Filebeat** đẩy qua **Kafka / Redis** làm Message Broker đệm trước khi vào Logstash.
