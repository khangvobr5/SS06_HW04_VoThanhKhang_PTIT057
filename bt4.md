# BÀI 4: THỰC HÀNH TÍCH HỢP API VẬN CHUYỂN BẤT ĐỒNG BỘ (TECHNICAL LEARNING PROMPTS)

## 1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao thiết kế gửi cho AI
Dưới đây là prompt học tập kiến thức kỹ thuật nâng cao được thiết kế chi tiết:

```text
[Role]
Bạn là một Chuyên gia Đào tạo Kỹ thuật (Technical Trainer) kiêm Senior Software Architect chuyên sâu về Reactive Programming và Spring WebFlux.

[Context]
Tôi là một lập trình viên đang làm việc trên hệ thống SpeedyCart. Chúng tôi cần đồng bộ đơn hàng sang đối tác vận chuyển bên thứ ba thông qua HTTP POST API. Tech Lead yêu cầu tôi sử dụng WebClient của Spring WebFlux để thực hiện cuộc gọi bất đồng bộ (Asynchronous & Non-blocking) nhằm tránh nghẽn luồng xử lý chính. Trước đây tôi chỉ sử dụng RestTemplate (Blocking).

[Task & Technical Learning Request]
Hãy hướng dẫn và giải thích cho tôi về WebClient qua các yêu cầu cụ thể sau:
1. (Level-based Explanation):
   - Cấp độ 1 (Beginner): Giải thích cơ chế hoạt động bất đồng bộ và Non-blocking của WebClient bằng một phép ẩn dụ thực tế trong đời sống (ví dụ: cách đặt món ăn tại nhà hàng truyền thống vs nhà hàng hiện đại có chuông báo hiệu). Tránh dùng thuật ngữ kỹ thuật phức tạp.
   - Cấp độ 2 (Senior Developer): Giải thích bản chất kỹ thuật sâu bên dưới WebClient, tập trung vào: Cơ chế Single-threaded Event Loop (Netty), Reactive Streams, và các kiểu dữ liệu phản xạ Reactive Types (Mono/Flux).
2. (Comparative Analysis): Lập bảng so sánh chi tiết giữa RestTemplate (Blocking) và WebClient (Non-blocking) dựa trên các tiêu chí: Số lượng Thread tối thiểu cần dùng, Mức tiêu thụ RAM, Phản ứng khi hệ thống tải cao (ví dụ: xử lý 10.000 yêu cầu đồng thời), và Khả năng chịu lỗi nghẽn I/O.
3. (Practical Examples): Viết class Spring Boot Java `DeliveryIntegrationService` sử dụng WebClient để gửi dữ liệu đơn hàng (POST request). Ràng buộc kỹ thuật:
   - Cấu hình Connection Timeout là 5 giây.
   - Có cơ chế tự động Retry 3 lần nếu gặp sự cố sập mạng hoặc Timeout trước khi ném ra ngoại lệ cuối cùng.
   - Ghi log chi tiết mỗi lần gửi, mỗi lần retry và khi lỗi bằng `@Slf4j` của Lombok.

[Output Format]
Vui lòng chia sẻ kiến thức thành 3 chương rõ ràng:
- Chương 1: Giải thích đa cấp độ về WebClient (Beginner vs Senior).
- Chương 2: Bảng so sánh hiệu năng RestTemplate vs WebClient khi chịu tải 10,000 requests.
- Chương 3: Mã nguồn Spring Boot Java `DeliveryIntegrationService` hoàn chỉnh kèm chú thích.
```

---

## 2. Minh chứng chạy thực tế (Text log phản hồi của AI)

### CHƯƠNG 1: GIẢI THÍCH ĐA CẤP ĐỘ VỀ WEBCLIENT

#### Cấp độ 1: Dành cho người mới bắt đầu (Beginner) - Phép ẩn dụ "Nhà hàng gọi món"
*   **Mô hình Blocking (RestTemplate - Nhà hàng truyền thống):**
    Bạn vào một nhà hàng, người phục vụ đi đến bàn của bạn nhận thực đơn, sau đó họ đi thẳng vào bếp và đứng đợi đầu bếp làm xong món ăn của bạn. Trong suốt 20 phút đầu bếp nấu ăn, người phục vụ đó hoàn toàn không làm gì khác, chỉ đứng chờ. Các bàn bên cạnh có khách vào nhưng không có ai phục vụ vì tất cả nhân viên phục vụ đều đang đứng chờ trong bếp để lấy món cho bàn của họ. Đây chính là cơ chế *Blocking (Nghẽn)*: Mỗi request chiếm giữ hoàn toàn 1 thread của Server cho đến khi nhận được phản hồi.
*   **Mô hình Non-blocking (WebClient - Quán cà phê tự phục vụ hiện đại):**
    Bạn đến quầy gọi đồ uống, nhân viên thu ngân nhận đơn và đưa cho bạn một cái **thiết bị báo rung tự động (tương đương với Mono/Flux)**, sau đó họ tiếp tục nhận đơn của người tiếp theo ngay lập tức. Bạn cầm thiết bị về bàn ngồi đọc sách hoặc nói chuyện. Khi nước được pha chế xong, thiết bị trên tay bạn rung lên. Bạn đi đến quầy nhận đồ. Trong suốt quá trình đó, nhân viên không cần đứng chờ bạn, và bạn cũng không cần đứng bất động tại quầy. Đây chính là cơ chế *Non-blocking (Không nghẽn)*: Một thread có thể xử lý hàng ngàn yêu cầu cùng lúc mà không bị giữ lại để chờ đợi I/O.

#### Cấp độ 2: Dành cho lập trình viên cấp cao (Senior Developer) - Cơ chế lõi
WebClient được xây dựng trên nền tảng thư viện **Project Reactor** và chạy mặc định trên web server **Netty** (mô hình Reactive Web Server).
1.  **Event Loop (Vòng lặp sự kiện):** Netty sử dụng mô hình Event-Driven. Thay vì tạo ra một Thread cho mỗi kết nối (Thread-per-request), Netty chỉ khởi tạo một số lượng Thread rất nhỏ (thường bằng số nhân CPU) chạy một vòng lặp liên tục (`Event Loop`). Khi ứng dụng tạo một yêu cầu HTTP gửi ra ngoài, luồng Event Loop sẽ đăng ký kênh I/O (Channel) đó với Hệ điều hành (thông qua cơ chế `epoll` của Linux hoặc `kqueue` của BSD/macOS) và quay lại xử lý tác vụ khác ngay lập tức.
2.  **Reactive Streams:** WebClient tuân thủ đặc tả Reactive Streams (bao gồm Publisher, Subscriber, Subscription, Processor). Dữ liệu được truyền tải dưới dạng các luồng sự kiện bất đồng bộ, hỗ trợ cơ chế điều tiết dòng chảy dữ liệu (`Backpressure`) giúp Client không bị quá tải khi nhận lượng dữ liệu lớn từ Server đối tác.
3.  **Mono và Flux:**
    *   `Mono<T>`: Đại diện cho một Publisher phát ra tối đa 1 phần tử (hoặc lỗi), rất phù hợp cho các cuộc gọi API trả về một JSON Object duy nhất (như tạo đơn hàng, lấy thông tin chi tiết).
    *   `Flux<T>`: Đại diện cho một Publisher phát ra chuỗi gồm từ $0$ đến $N$ phần tử, phù hợp cho việc truyền dữ liệu dạng Stream (như tải file lớn theo từng block, hoặc nhận dữ liệu real-time).

---

### CHƯƠNG 2: BẢNG SO SÁNH HIỆU NĂNG RESTTEMPLATE VS WEBCLIENT

Khi hệ thống đối mặt với tải cao (ví dụ: **10,000 yêu cầu đồng thời** gọi sang API đối tác có độ trễ phản hồi trung bình là 2 giây):

| Tiêu chí so sánh | RestTemplate (Blocking) | WebClient (Non-blocking) |
| :--- | :--- | :--- |
| **Mô hình luồng (Thread Model)** | **Thread-Per-Request:** Cần tối thiểu 10,000 Threads chạy đồng thời để xử lý 10,000 requests đó. | **Event Loop Pool:** Chỉ cần số luồng tương đương số nhân CPU (ví dụ: 4 hoặc 8 Threads). |
| **Tiêu thụ bộ nhớ (RAM)** | **Cực kỳ cao:** Mỗi Thread trong Java ngốn khoảng 1MB bộ nhớ cho Stack. 10,000 Threads tiêu tốn ít nhất **10GB RAM** chỉ để duy trì luồng. | **Rất thấp:** Chỉ tốn khoảng vài chục MB RAM để lưu trạng thái các kết nối I/O đăng ký với hệ điều hành. |
| **Khả năng xử lý quá tải** | **Dễ sập hệ thống:** Máy chủ cạn kiệt bộ nhớ hoặc quá tải CPU do chuyển cảnh luồng (Context Switching) liên tục. | **Mượt mà:** Hệ thống hoạt động bình thường, tài nguyên CPU và RAM duy trì ở mức ổn định cực kỳ thấp. |
| **Connection Pool Timeout** | Dễ xảy ra hiện tượng cạn kiệt Connection Pool của Database và HTTP Client. | Tận dụng cơ chế Non-blocking I/O ghép kênh kết nối, không gây nghẽn Connection. |

---

### CHƯƠNG 3: MÃ NGUỒN CLASS `DELIVERYINTEGRATIONSERVICE`

#### 1. File cấu hình Maven Dependency `pom.xml`
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

#### 2. Class cấu hình WebClient `WebClientConfig.java`
```java
package com.speedycart.config;

import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;
import io.netty.handler.timeout.WriteTimeoutHandler;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;

import java.time.Duration;
import java.util.concurrent.TimeUnit;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient webClient() {
        // Cấu hình HttpClient của Netty với Connection Timeout 5 giây
        HttpClient httpClient = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000) // 5 giây Connection Timeout
                .doOnConnected(conn -> conn
                        .addHandlerLast(new ReadTimeoutHandler(5000, TimeUnit.MILLISECONDS))
                        .addHandlerLast(new WriteTimeoutHandler(5000, TimeUnit.MILLISECONDS)));

        return WebClient.builder()
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .baseUrl("https://api.partner-delivery.com") // Domain API đối tác vận chuyển
                .build();
    }
}
```

#### 3. Class Service tích hợp `DeliveryIntegrationService.java`
```java
package com.speedycart.service;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

import java.time.Duration;

@Slf4j
@Service
public class DeliveryIntegrationService {

    private final WebClient webClient;

    // Inject WebClient đã cấu hình Connection Timeout thông qua Constructor
    public DeliveryIntegrationService(WebClient webClient) {
        this.webClient = webClient;
    }

    /**
     * Gửi yêu cầu đồng bộ đơn hàng sang đối tác vận chuyển bất đồng bộ.
     */
    public Mono<DeliveryResponse> syncOrderToDelivery(DeliveryRequest request) {
        log.info("Initiating async delivery sync for Order ID: {}", request.getOrderId());

        return this.webClient.post()
                .uri("/v1/orders/sync")
                .bodyValue(request)
                .retrieve()
                // Chuyển đổi response JSON sang đối tượng Java
                .bodyToMono(DeliveryResponse.class)
                // Cấu hình cơ chế tự động Retry khi gặp lỗi I/O (Timeout, sập mạng)
                .retryWhen(Retry.backoff(3, Duration.ofSeconds(2)) // Retry tối đa 3 lần, giãn cách tăng dần từ 2 giây
                        .filter(throwable -> isNetworkOrTimeoutError(throwable))
                        .doBeforeRetry(retrySignal -> log.warn("Retrying delivery API call. Attempt #{} after error: {}",
                                retrySignal.totalRetries() + 1, retrySignal.failure().getMessage()))
                )
                // Xử lý khi tất cả các lượt retry đều thất bại
                .doOnError(error -> log.error("Failed to sync order {} to delivery partner after 3 retries. Error: {}",
                        request.getOrderId(), error.getMessage()))
                .doOnSuccess(response -> log.info("Successfully synced order {} to delivery. Partner tracking ID: {}",
                        request.getOrderId(), response.getTrackingNumber()));
    }

    /**
     * Xác định xem lỗi xảy ra có phải lỗi hạ tầng mạng hoặc Timeout hay không để thực hiện retry.
     */
    private boolean isNetworkOrTimeoutError(Throwable throwable) {
        // Chỉ retry khi gặp lỗi kết nối (ConnectTimeout, ReadTimeout) hoặc lỗi I/O mạng
        return throwable instanceof java.io.IOException 
                || throwable instanceof io.netty.channel.ConnectTimeoutException
                || throwable.getMessage().contains("Timeout")
                || throwable.getMessage().contains("connection refused");
    }

    // Các DTO nội bộ phục vụ cho demo
    @Data
    @Builder
    @NoArgsConstructor
    @AllArgsConstructor
    public static class DeliveryRequest {
        private String orderId;
        private String recipientName;
        private String shippingAddress;
        private String phoneNumber;
        private double weightKg;
    }

    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    public static class DeliveryResponse {
        private boolean success;
        private String trackingNumber;
        private String message;
    }
}
```
