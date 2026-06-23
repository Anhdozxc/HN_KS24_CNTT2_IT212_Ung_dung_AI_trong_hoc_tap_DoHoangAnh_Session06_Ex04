# SS06_HW04_DoHoangAnh_HN-PTIT-031

## Thông tin bài làm

- Học phần: IT212 - Ứng dụng AI trong học tập
- Session 06: Thực hành kỹ thuật đặt Prompt nâng cao (Phần 1)
- Bài tập 04: Thực hành Tích hợp API Vận chuyển Bất đồng bộ
- Họ và tên: Đỗ Hoàng Anh

---

## 1. Nội dung Prompt học kiến thức kỹ thuật nâng cao

### Prompt gửi AI

**1. Vai trò và mục tiêu học tập**  
Bạn là Senior Java Spring Boot Developer, có kinh nghiệm Spring WebFlux, Reactor Netty và tích hợp API đối tác vận chuyển. Hãy hướng dẫn tôi học và áp dụng `WebClient` để đồng bộ đơn hàng từ SpeedyCart sang hệ thống vận chuyển bên thứ ba theo cách bất đồng bộ, không chặn luồng xử lý chính.

**2. Giải thích theo cấp độ**  
Hãy giải thích cùng một cơ chế ở hai cấp độ:

- **Cấp độ 1 - Người mới bắt đầu:** Giải thích Asynchronous và Non-blocking của `WebClient` bằng ví dụ đặt món tại nhà hàng. Nêu rõ vì sao nhân viên không phải đứng chờ trong bếp cho đến khi món hoàn thành.
- **Cấp độ 2 - Senior Developer:** Giải thích `Event Loop`, `Reactive Streams`, `Mono`, `Flux`, connection pool, backpressure và lý do không được gọi `.block()` trong reactive flow. Phân biệt “asynchronous” với “non-blocking”.

**3. Phân tích so sánh**  
Lập bảng so sánh `RestTemplate` và `WebClient` theo các tiêu chí: mô hình xử lý, mức tiêu thụ Thread, RAM, hành vi khi có 10.000 yêu cầu đồng thời, số lượng kết nối tối đa, khả năng mở rộng và trường hợp nên dùng. Không đưa ra con số kết nối cố định nếu chưa biết cấu hình connection pool, hệ điều hành, HTTP/1.1 hay HTTP/2 và năng lực của đối tác API.

**4. Ví dụ thực hành**  
Viết mã Java Spring Boot hoàn chỉnh gồm:

1. `WebClientConfig` tạo `WebClient` cho đối tác vận chuyển.
2. `DeliveryIntegrationService` gửi POST request chứa thông tin đơn hàng tới endpoint `/api/v1/shipments`.
3. Connection Timeout là 5 giây và Response Timeout là 5 giây.
4. Service trả về `Mono<DeliveryResponse>`, không gọi `.block()`.
5. Tự động retry tối đa 3 lần khi lỗi mạng hoặc timeout; dùng exponential backoff ngắn.
6. Không retry lỗi 4xx; ánh xạ lỗi 4xx/5xx thành ngoại lệ nghiệp vụ rõ ràng.
7. Dùng Lombok `@Slf4j` ghi log INFO, WARN, ERROR; không log token, số điện thoại hoặc địa chỉ đầy đủ.
8. Với POST retry, thêm `X-Idempotency-Key` theo mã đơn hàng và giải thích rằng đối tác phải hỗ trợ idempotency để tránh tạo shipment trùng.
9. Nêu dependency Maven cần thiết.

**5. Kiểm chứng đầu ra**  
Sau khi sinh code, hãy tự kiểm tra và liệt kê ngắn gọn:

- Code có giữ non-blocking end-to-end hay không.
- Có cấu hình đúng timeout 5 giây không.
- Retry có giới hạn đúng 3 lần và chỉ áp dụng lỗi mạng/timeout không.
- POST có biện pháp tránh trùng lặp khi retry không.
- Những giới hạn nào vẫn cần cấu hình theo môi trường production.

Định dạng câu trả lời theo thứ tự: giải thích cấp độ 1, giải thích cấp độ 2, bảng so sánh, mã nguồn, kiểm chứng kỹ thuật.

---

## 2. Minh chứng chạy thực tế - Log phản hồi của AI

### 2.1. Giải thích cấp độ 1 - Dành cho người mới bắt đầu

Hãy hình dung hệ thống SpeedyCart là một nhà hàng.

- `RestTemplate` giống một nhân viên phục vụ nhận món rồi đứng yên trước cửa bếp chờ món làm xong mới quay ra nhận đơn tiếp theo. Nếu có rất nhiều khách gọi món, cần rất nhiều nhân viên đứng chờ.
- `WebClient` giống một nhân viên phục vụ nhận món, gửi phiếu vào bếp rồi quay ra phục vụ bàn khác ngay. Khi bếp làm xong, nhân viên được báo để giao món cho đúng khách.

Trong ví dụ này:

- Gửi yêu cầu API vận chuyển là đưa phiếu gọi món vào bếp.
- Chờ đối tác vận chuyển trả kết quả là chờ bếp hoàn thành món.
- `WebClient` không bắt luồng xử lý đứng chờ phản hồi mạng. Luồng đó có thể phục vụ công việc khác.
- `Mono<DeliveryResponse>` là lời hứa rằng sau này sẽ có tối đa một kết quả tạo vận đơn hoặc một lỗi.
- Khi đối tác phản hồi, hệ thống tiếp tục xử lý kết quả qua các bước đã khai báo.

Bất đồng bộ nghĩa là chương trình không cần hoàn tất việc này mới bắt đầu việc khác. Non-blocking nghĩa là luồng không bị giữ lại trong khi chờ I/O như gọi HTTP, đọc mạng hoặc chờ phản hồi.

### 2.2. Giải thích cấp độ 2 - Dành cho Senior Developer

`WebClient` là HTTP client reactive của Spring, thường chạy cùng Reactor Netty trong ứng dụng WebFlux. Thay vì gán một thread đang chờ cho mỗi HTTP request, Reactor Netty sử dụng các `Event Loop` để theo dõi nhiều socket I/O. Khi socket chưa có dữ liệu, Event Loop không bị block; khi có sự kiện kết nối, có dữ liệu hoặc timeout, callback/pipeline tương ứng được xử lý.

`Mono<T>` là Reactive Streams Publisher phát ra tối đa một phần tử hoặc lỗi; phù hợp với POST tạo một shipment. `Flux<T>` phát ra từ 0 đến nhiều phần tử, phù hợp với stream dữ liệu hoặc danh sách sự kiện. Reactive Streams hỗ trợ cơ chế demand/backpressure để downstream biểu đạt tốc độ tiếp nhận dữ liệu; tuy nhiên, một REST API đối tác thông thường vẫn cần connection pool, timeout, retry, bulkhead và giới hạn concurrency để tránh tự làm quá tải hệ thống.

Asynchronous và non-blocking không hoàn toàn đồng nghĩa:

- Một tác vụ có thể asynchronous nhưng vẫn tốn thread chờ, ví dụ đẩy một lời gọi blocking sang `ExecutorService`.
- Non-blocking là không giữ thread trong thời gian chờ I/O. Khi dùng `WebClient`, lợi ích này chỉ được duy trì nếu toàn bộ luồng xử lý không gọi `.block()`, không dùng JDBC blocking trực tiếp trên Event Loop và không thực hiện tác vụ CPU nặng trong callback.

Với POST, retry có thể gây gửi lặp nếu request đã tới đối tác nhưng phản hồi bị timeout. Vì vậy, `X-Idempotency-Key` theo mã đơn hàng phải được đối tác vận chuyển dùng để nhận diện và trả về kết quả cũ thay vì tạo shipment mới.

### 2.3. Bảng so sánh `RestTemplate` và `WebClient`

| Tiêu chí                                | RestTemplate                                                                                                                                                                      | WebClient                                                                                                                                                |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mô hình                                 | Synchronous, blocking HTTP client                                                                                                                                                 | Reactive, asynchronous và có thể non-blocking                                                                                                            |
| Khi chờ phản hồi API                    | Thread gọi request bị chờ đến khi có response hoặc timeout                                                                                                                        | Event Loop có thể xử lý I/O khác trong lúc socket đang chờ                                                                                               |
| Thread khi 10.000 yêu cầu đồng thời     | Nếu phát 10.000 request blocking cùng lúc, cần số lượng lớn worker thread đang chờ hoặc phải giới hạn qua thread pool; dễ tăng context switching                                  | Không cần một thread chờ cho mỗi request; dùng số Event Loop thread nhỏ hơn nhiều, thường phụ thuộc CPU và cấu hình runtime                              |
| RAM                                     | Tăng đáng kể theo số worker thread và stack của thread; còn phụ thuộc HTTP client bên dưới                                                                                        | Chủ yếu tăng theo số request đang xử lý, buffer và connection pool; không miễn phí nhưng thường hiệu quả hơn khi nhiều I/O-bound request                 |
| Số kết nối tối đa với 10.000 request    | Không có một giới hạn cố định của RestTemplate. Phụ thuộc HTTP client, connection pool, file descriptor, OS và đối tác. Không cấu hình pool có thể tạo rất nhiều kết nối ngắn hạn | Không có một giới hạn cố định của WebClient. Connection pool phải đặt `maxConnections`; các request vượt mức sẽ chờ pool hoặc bị từ chối theo chính sách |
| Khả năng mở rộng với I/O-bound workload | Phù hợp lưu lượng vừa hoặc hệ thống MVC truyền thống; cần quản lý thread pool cẩn thận khi tải lớn                                                                                | Phù hợp khi có nhiều kết nối I/O đồng thời, streaming hoặc reactive end-to-end                                                                           |
| Trường hợp nên dùng                     | Code legacy, request đồng bộ đơn giản, lưu lượng không quá lớn                                                                                                                    | Tích hợp API bất đồng bộ, nhiều request đồng thời, WebFlux hoặc cần streaming                                                                            |
| Điểm cần tránh                          | Không tạo thread không giới hạn để che lỗi blocking                                                                                                                               | Không gọi `.block()` trong Event Loop; không retry POST nếu không có idempotency                                                                         |

Kết luận với 10.000 request đồng thời: không thể khẳng định WebClient sẽ mở đúng 10.000 connection hoặc xử lý tốt mọi trường hợp chỉ bằng việc đổi thư viện. Cần cấu hình `maxConnections`, pending acquire, timeout, giới hạn concurrency, dung lượng máy chủ và kiểm tra năng lực API của đối tác. Điểm mạnh của WebClient là không cần giữ một thread chờ cho từng request I/O.

### 2.4. Dependency Maven

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webflux</artifactId>
    </dependency>

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

### 2.5. Mã cấu hình `WebClientConfig`

```java
package com.speedycart.delivery.config;

import io.netty.channel.ChannelOption;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;
import reactor.netty.resources.ConnectionProvider;

import java.time.Duration;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient deliveryWebClient(
            @Value("${delivery.partner.base-url}") String baseUrl) {

        ConnectionProvider connectionProvider = ConnectionProvider.builder("delivery-pool")
                .maxConnections(200)
                .pendingAcquireTimeout(Duration.ofSeconds(5))
                .build();

        HttpClient httpClient = HttpClient.create(connectionProvider)
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5_000)
                .responseTimeout(Duration.ofSeconds(5));

        return WebClient.builder()
                .baseUrl(baseUrl)
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .build();
    }
}
```

Cấu hình `application.yml`:

```yaml
delivery:
  partner:
    base-url: ${DELIVERY_PARTNER_BASE_URL}
```

Trong production, URL, API key và token phải lấy từ biến môi trường hoặc Secret Manager, không hard-code trong source code.

### 2.6. Mã `DeliveryIntegrationService`

```java
package com.speedycart.delivery.service;

import com.speedycart.delivery.dto.DeliveryCreateRequest;
import com.speedycart.delivery.dto.DeliveryResponse;
import com.speedycart.delivery.exception.DeliveryClientException;
import com.speedycart.delivery.exception.DeliveryIntegrationException;
import com.speedycart.delivery.exception.DeliveryRemoteException;
import io.netty.handler.timeout.ReadTimeoutException;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatusCode;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientRequestException;
import reactor.core.Exceptions;
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

import java.net.ConnectException;
import java.net.SocketTimeoutException;
import java.time.Duration;
import java.util.concurrent.TimeoutException;

@Service
@Slf4j
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient deliveryWebClient;

    public Mono<DeliveryResponse> createShipment(DeliveryCreateRequest request) {
        validateRequest(request);

        log.info(
                "Sending shipment request. orderCode={}, partner={}",
                request.orderCode(),
                "delivery-partner"
        );

        return deliveryWebClient.post()
                .uri("/api/v1/shipments")
                .header("X-Idempotency-Key", request.orderCode())
                .bodyValue(request)
                .retrieve()
                .onStatus(
                        HttpStatusCode::is4xxClientError,
                        response -> response.bodyToMono(String.class)
                                .defaultIfEmpty("No response body")
                                .map(body -> new DeliveryClientException(
                                        "Delivery partner rejected request. status="
                                                + response.statusCode()
                                ))
                )
                .onStatus(
                        HttpStatusCode::is5xxServerError,
                        response -> response.bodyToMono(String.class)
                                .defaultIfEmpty("No response body")
                                .map(body -> new DeliveryRemoteException(
                                        "Delivery partner is unavailable. status="
                                                + response.statusCode()
                                ))
                )
                .bodyToMono(DeliveryResponse.class)
                .retryWhen(
                        Retry.backoff(3, Duration.ofMillis(300))
                                .maxBackoff(Duration.ofSeconds(2))
                                .filter(this::isRetryableNetworkError)
                                .doBeforeRetry(signal -> log.warn(
                                        "Retrying delivery request. orderCode={}, retryAttempt={}, reason={}",
                                        request.orderCode(),
                                        signal.totalRetries() + 1,
                                        rootMessage(signal.failure())
                                ))
                                .onRetryExhaustedThrow((spec, signal) ->
                                        new DeliveryIntegrationException(
                                                "Delivery request failed after 3 retries. orderCode="
                                                        + request.orderCode(),
                                                signal.failure()
                                        ))
                )
                .doOnSuccess(response -> log.info(
                        "Shipment created successfully. orderCode={}, shipmentCode={}",
                        request.orderCode(),
                        response.shipmentCode()
                ))
                .doOnError(error -> log.error(
                        "Shipment creation failed. orderCode={}, errorType={}, reason={}",
                        request.orderCode(),
                        error.getClass().getSimpleName(),
                        rootMessage(error)
                ));
    }

    private boolean isRetryableNetworkError(Throwable error) {
        Throwable rootCause = Exceptions.unwrap(error);

        while (rootCause != null) {
            if (rootCause instanceof ConnectException
                    || rootCause instanceof SocketTimeoutException
                    || rootCause instanceof TimeoutException
                    || rootCause instanceof ReadTimeoutException
                    || rootCause instanceof WebClientRequestException) {
                return true;
            }
            rootCause = rootCause.getCause();
        }

        return false;
    }

    private void validateRequest(DeliveryCreateRequest request) {
        if (request == null
                || request.orderCode() == null
                || request.orderCode().isBlank()) {
            throw new IllegalArgumentException("orderCode must not be blank");
        }
    }

    private String rootMessage(Throwable error) {
        Throwable root = Exceptions.unwrap(error);
        while (root.getCause() != null) {
            root = root.getCause();
        }
        return root.getMessage() == null ? root.getClass().getSimpleName() : root.getMessage();
    }
}
```

### 2.7. DTO và ngoại lệ tối thiểu

```java
package com.speedycart.delivery.dto;

import java.math.BigDecimal;

public record DeliveryCreateRequest(
        String orderCode,
        String receiverName,
        String receiverPhone,
        String deliveryAddress,
        BigDecimal codAmount
) {
}

public record DeliveryResponse(
        String shipmentCode,
        String status
) {
}
```

```java
package com.speedycart.delivery.exception;

public class DeliveryClientException extends RuntimeException {
    public DeliveryClientException(String message) {
        super(message);
    }
}

public class DeliveryRemoteException extends RuntimeException {
    public DeliveryRemoteException(String message) {
        super(message);
    }
}

public class DeliveryIntegrationException extends RuntimeException {
    public DeliveryIntegrationException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### 2.8. Kiểm chứng kỹ thuật

1. `createShipment` trả về `Mono<DeliveryResponse>` và không gọi `.block()`, nên service không chặn thread trong khi chờ phản hồi HTTP.
2. `CONNECT_TIMEOUT_MILLIS` là 5.000 ms và `responseTimeout` là 5 giây.
3. `Retry.backoff(3, ...)` thực hiện tối đa 3 lần retry sau lần gọi đầu tiên, chỉ retry lỗi mạng hoặc timeout thông qua `filter`.
4. Lỗi HTTP 4xx được chuyển thành `DeliveryClientException` và không retry. Lỗi 5xx được chuyển thành `DeliveryRemoteException`; theo yêu cầu hiện tại cũng không retry để tránh làm tăng tải cho đối tác đang lỗi.
5. POST dùng `X-Idempotency-Key` theo `orderCode`. Cơ chế này chỉ chống tạo shipment trùng khi đối tác vận chuyển có hỗ trợ idempotency.
6. Production nên bổ sung API key/OAuth2, TLS, circuit breaker, metrics, distributed tracing, giới hạn concurrency, message queue/Outbox để gửi lại khi đối tác ngừng hoạt động lâu và kiểm thử tải trước khi đặt `maxConnections`.

---

## 3. Kết luận

`WebClient` phù hợp để gọi API vận chuyển bất đồng bộ khi hệ thống có nhiều request I/O đồng thời. Tuy nhiên, hiệu quả chỉ đạt được khi không chặn reactive flow, có timeout, connection pool, retry có chọn lọc và idempotency cho POST. Với mã nguồn trên, SpeedyCart có thể gửi đơn sang đối tác vận chuyển mà không làm chậm luồng xử lý chính của khách hàng.
