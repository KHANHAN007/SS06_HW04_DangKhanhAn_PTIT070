# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ

## Technical Learning Prompts

## 1. Prompt học tập kiến thức kỹ thuật nâng cao

```text
Bạn là Senior Java Backend Developer kiêm giảng viên kỹ thuật có kinh nghiệm giải thích công nghệ khó theo cách dễ hiểu.

Bối cảnh:
Trong hệ thống SpeedyCart, sau khi đơn hàng đặt thành công, hệ thống cần gửi thông tin đơn hàng sang API vận chuyển của đối tác như Giao Hàng Nhanh hoặc Viettel Post. Để không làm chậm luồng xử lý chính của người dùng, Tech Lead yêu cầu gọi API này theo hướng bất đồng bộ / non-blocking bằng WebClient trong Spring WebFlux.

Mục tiêu:
Hãy giúp tôi học hiểu WebClient và viết mã nguồn Java Spring Boot để gọi API vận chuyển bất đồng bộ.

Yêu cầu:
1. Level-based Explanation:
   - Cấp độ 1: Giải thích WebClient và non-blocking cho người mới bắt đầu bằng ví dụ đời sống như đặt món ăn ở nhà hàng.
   - Cấp độ 2: Giải thích cho Senior Developer bằng các thuật ngữ Event Loop, Reactive Streams, Mono, Flux và non-blocking I/O.

2. Comparative Analysis:
   - Lập bảng so sánh RestTemplate và WebClient.
   - So sánh theo các tiêu chí:
     + Blocking hay Non-blocking
     + Mức tiêu thụ Thread
     + Mức tiêu thụ RAM
     + Khả năng xử lý 10,000 request đồng thời
     + Trường hợp phù hợp

3. Practical Example:
   - Viết class Java Spring Boot tên DeliveryIntegrationService.
   - Sử dụng WebClient để gửi POST request chứa thông tin đơn hàng sang API vận chuyển.
   - Cấu hình Connection Timeout là 5 giây.
   - Retry tối đa 3 lần nếu gặp lỗi mạng hoặc timeout.
   - Nếu retry vẫn thất bại, ném DeliveryIntegrationException.
   - Ghi log bằng @Slf4j.
   - Code cần rõ ràng và có chú thích tiếng Việt ở các bước quan trọng.

Định dạng đầu ra:
- Phần giải thích đa cấp độ.
- Bảng so sánh RestTemplate và WebClient.
- Mã nguồn Java hoàn chỉnh trong khối code markdown.
```

## 2. Minh chứng chạy thực tế - Text log phản hồi AI

````markdown
# Phản hồi AI

## 1. Giải thích đa cấp độ về WebClient

### Cấp độ 1 - Cho người mới bắt đầu

Hãy tưởng tượng bạn đi ăn ở một nhà hàng.

Nếu dùng cách **blocking** giống như `RestTemplate`, bạn gọi món xong rồi đứng chờ ngay tại quầy cho đến khi món ăn được làm xong. Trong thời gian chờ, bạn không làm được việc khác và quầy phục vụ cũng bị chiếm dụng.

Nếu dùng cách **non-blocking** giống như `WebClient`, bạn gọi món, nhận số thứ tự rồi quay về bàn. Khi món ăn xong, nhân viên sẽ gọi bạn ra nhận. Trong lúc chờ, bạn vẫn có thể làm việc khác.

Trong lập trình, `WebClient` giúp hệ thống gửi request đến API vận chuyển mà không giữ chặt một thread trong lúc chờ phản hồi. Nhờ vậy, hệ thống có thể phục vụ nhiều đơn hàng hơn với cùng lượng tài nguyên.

### Cấp độ 2 - Cho Senior Developer

`WebClient` là HTTP client thuộc Spring WebFlux, hoạt động theo mô hình reactive và non-blocking. Thay vì mỗi request chiếm một thread trong suốt thời gian chờ phản hồi từ network, WebClient dựa vào event loop và non-blocking I/O để xử lý kết quả khi response sẵn sàng.

Một số khái niệm quan trọng:

- **Event Loop:** Một nhóm nhỏ thread xử lý nhiều kết nối I/O bằng cơ chế sự kiện.
- **Reactive Streams:** Mô hình xử lý dữ liệu bất đồng bộ có hỗ trợ backpressure.
- **Mono:** Đại diện cho luồng bất đồng bộ có 0 hoặc 1 kết quả.
- **Flux:** Đại diện cho luồng bất đồng bộ có 0 đến nhiều kết quả.
- **Non-blocking I/O:** Thread không bị chặn trong lúc chờ network response.

Với bài toán gọi API vận chuyển, WebClient phù hợp vì thao tác gọi đối tác bên thứ ba thường mất thời gian chờ mạng. Non-blocking giúp giảm số lượng thread bị chiếm dụng khi hệ thống có nhiều đơn hàng cần đồng bộ cùng lúc.

---

## 2. Bảng so sánh RestTemplate và WebClient

| Tiêu chí | RestTemplate | WebClient |
|---|---|---|
| Cơ chế xử lý | Blocking | Non-blocking |
| Cách hoạt động | Thread gửi request phải chờ đến khi có response | Thread không bị giữ trong lúc chờ response |
| Mức tiêu thụ Thread | Cao khi có nhiều request đồng thời | Thấp hơn nhờ event loop |
| Mức tiêu thụ RAM | Có thể tăng mạnh vì cần nhiều thread | Tối ưu hơn khi xử lý nhiều kết nối |
| Khi có 10,000 request đồng thời | Dễ nghẽn thread pool, timeout hoặc cần cấu hình rất nhiều thread | Phù hợp hơn vì có thể quản lý nhiều kết nối bằng ít thread |
| Độ dễ học | Dễ hiểu, viết code tuyến tính | Cần hiểu Mono/Flux và reactive pipeline |
| Phù hợp khi | Hệ thống nhỏ, ít request, logic đơn giản | Hệ thống gọi nhiều API bên ngoài, cần chịu tải cao |
| Lưu ý | Không phù hợp cho non-blocking flow | Không nên gọi `.block()` nếu muốn giữ lợi ích non-blocking |

---

## 3. Mã nguồn Java DeliveryIntegrationService

```java
import io.netty.channel.ChannelOption;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.MediaType;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;
import reactor.netty.http.client.HttpClient;
import reactor.util.retry.Retry;

import java.math.BigDecimal;
import java.time.Duration;
import java.util.concurrent.TimeoutException;

@Configuration
class DeliveryWebClientConfig {

    /*
     * Cấu hình WebClient dùng Reactor Netty.
     * CONNECT_TIMEOUT_MILLIS = 5000 nghĩa là timeout kết nối sau 5 giây.
     * responseTimeout cũng đặt 5 giây để tránh chờ phản hồi quá lâu.
     */
    @Bean
    public WebClient deliveryWebClient() {
        HttpClient httpClient = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000)
                .responseTimeout(Duration.ofSeconds(5));

        return WebClient.builder()
                .baseUrl("https://api.delivery-partner.example.com")
                .clientConnector(
                        new ReactorClientHttpConnector(httpClient)
                )
                .build();
    }
}

@Service
@RequiredArgsConstructor
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient deliveryWebClient;

    public Mono<DeliveryResponse> createDeliveryOrder(
            DeliveryOrderRequest request
    ) {
        log.info(
                "Start sending delivery order: orderId={}",
                request.getOrderId()
        );

        return deliveryWebClient
                .post()
                .uri("/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(request)
                .retrieve()
                .onStatus(
                        HttpStatusCode::isError,
                        response -> response.bodyToMono(String.class)
                                .map(errorBody ->
                                        new DeliveryIntegrationException(
                                                "Delivery API returned error: "
                                                        + errorBody
                                        )
                                )
                )
                .bodyToMono(DeliveryResponse.class)
                .timeout(Duration.ofSeconds(5))
                .retryWhen(
                        Retry.backoff(3, Duration.ofSeconds(1))
                                .filter(this::isRetryableError)
                                .doBeforeRetry(retrySignal ->
                                        log.warn(
                                                "Retry delivery API. orderId={}, attempt={}, reason={}",
                                                request.getOrderId(),
                                                retrySignal.totalRetries() + 1,
                                                retrySignal.failure().getMessage()
                                        )
                                )
                )
                .doOnSuccess(response ->
                        log.info(
                                "Delivery order created successfully: orderId={}, trackingCode={}",
                                request.getOrderId(),
                                response.getTrackingCode()
                        )
                )
                .doOnError(error ->
                        log.error(
                                "Failed to create delivery order: orderId={}, reason={}",
                                request.getOrderId(),
                                error.getMessage(),
                                error
                        )
                )
                .onErrorMap(error -> {
                    if (error instanceof DeliveryIntegrationException) {
                        return error;
                    }

                    return new DeliveryIntegrationException(
                            "Cannot integrate with delivery partner",
                            error
                    );
                });
    }

    /*
     * Chỉ retry với lỗi tạm thời như timeout hoặc lỗi network.
     * Lỗi nghiệp vụ từ API đối tác có thể không nên retry tùy trường hợp.
     */
    private boolean isRetryableError(Throwable error) {
        return error instanceof TimeoutException
                || error.getCause() instanceof TimeoutException
                || !(error instanceof DeliveryIntegrationException);
    }
}
```

```java
import java.math.BigDecimal;

public class DeliveryOrderRequest {

    private Long orderId;
    private Long customerId;
    private String receiverName;
    private String receiverPhone;
    private String receiverAddress;
    private BigDecimal totalAmount;

    public Long getOrderId() {
        return orderId;
    }

    public Long getCustomerId() {
        return customerId;
    }

    public String getReceiverName() {
        return receiverName;
    }

    public String getReceiverPhone() {
        return receiverPhone;
    }

    public String getReceiverAddress() {
        return receiverAddress;
    }

    public BigDecimal getTotalAmount() {
        return totalAmount;
    }
}
```

```java
public class DeliveryResponse {

    private String trackingCode;
    private String status;

    public String getTrackingCode() {
        return trackingCode;
    }

    public String getStatus() {
        return status;
    }
}
```

```java
public class DeliveryIntegrationException extends RuntimeException {

    public DeliveryIntegrationException(String message) {
        super(message);
    }

    public DeliveryIntegrationException(
            String message,
            Throwable cause
    ) {
        super(message, cause);
    }
}
```

---

## 4. Ghi chú triển khai

Trong luồng đặt hàng thực tế, không nên gọi `.block()` trong request chính nếu mục tiêu là bất đồng bộ. Có thể phát sự kiện `OrderPlacedEvent`, sau đó một listener hoặc worker riêng gọi `DeliveryIntegrationService` bằng WebClient.

Nếu hệ thống vẫn dùng Spring MVC truyền thống, vẫn có thể dùng WebClient, nhưng nếu gọi `.block()` thì luồng hiện tại vẫn bị blocking và mất lợi ích non-blocking.

---

## 5. Kết luận

WebClient phù hợp với bài toán đồng bộ đơn hàng sang hệ thống vận chuyển vì API đối tác thường có độ trễ mạng. So với RestTemplate, WebClient giúp giảm số lượng thread bị chặn và phù hợp hơn khi SpeedyCart cần xử lý nhiều đơn hàng đồng thời.
````

## 3. Kết luận

Prompt này vận dụng đủ các kỹ năng học kiến thức kỹ thuật nâng cao:

* **Level-based Explanation:** giải thích cho cả người mới và Senior Developer.
* **Comparative Analysis:** so sánh `RestTemplate` và `WebClient`.
* **Practical Examples:** có class `DeliveryIntegrationService` hoàn chỉnh.
* **Ràng buộc kỹ thuật rõ ràng:** timeout 5 giây, retry 3 lần, exception riêng và log bằng `@Slf4j`.
