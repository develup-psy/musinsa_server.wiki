## 들어가며

스레드 덤프 분석을 계속하면서 또 다른 병목을 발견했습니다. 

우선 외부 PG사(TossPayments)에 결제 승인 API를 호출할 때 사용하던 `RestTemplate`이 매 요청마다 새로운 TCP 연결을 생성하고 있었음을 확인했습니다. 

Spring Boot가 HikariCP로 데이터베이스 커넥션 풀을 관리하듯이, 외부 API 호출도 커넥션 풀을 사용하면 연결 오버헤드를 줄일 수 있다는 것을 알게된 내용에 대해 자세하게 정리했습니다. 

---

## 문제 발견: 스레드 덤프 분석

### CPU Time이 높은 스레드 확인

스레드 덤프에서 CPU Time이 가장 높은 스레드를 확인했습니다.

<img width="551.3" height="398.6" alt="스크린샷 2025-12-04 오후 4 14 50 (1)" src="https://github.com/user-attachments/assets/e8773454-956d-430e-a68f-f1db9b00a8b1" />


| 항목 | 값 | 의미 |
|------|-----|------|
| 스레드 이름 | http-nio-0.0.0.0-8080-exec-30 | 톰캣 워커 스레드 |
| 상태 | RUNNABLE | 실행 중 |
| CPU TIME | **2360.52ms** | 약 2.4초 CPU 사용 |
| ELAPSED TIME | 117.31s | 117초간 스레드 실행 중 |


비슷한 스택 트레이스를 가진 스레드를 **36개** 확인했습니다.


### 스택 트레이스 분석

<img width="512" height="253.3" alt="스크린샷 2025-12-05 오후 2 45 18 (2)" src="https://github.com/user-attachments/assets/84805cb5-4f6c-45ad-8cf9-50f3fe272093" />


**핵심 발견**: `RestTemplate.postForEntity()`를 호출할 때 `Net.poll`에서 대기하는 시간이 길다는 것을 확인했습니다. 

즉 이는 네트워크 I/O 작업, 특히 **TCP 연결 수립 과정**에서 시간이 소요되고 있다는 것을 추론할 수 있었습니다. 

---

## 원인 분석: SimpleClientHttpRequestFactory의 한계

우선 원인을 찾기 위해 기존에 사용한 RestTemplate 구현체를 분석했습니다.

### 기존 코드 확인

```java
@Configuration
public class RestTemplateConfig {
    @Bean
    public RestTemplate restTemplate() {
        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        factory.setConnectTimeout(5000);
        factory.setReadTimeout(10000);
        return new RestTemplate(factory);
    }
}
```

### SimpleClientHttpRequestFactory의 문제점

[[Spring] - RestTemplate 개념](https://0zii.tistory.com/79) 자료를 통해 `SimpleClientHttpRequestFactory`의 동작 방식을 확인할 수 있었습니다:

- REST API를 호출할 때마다 **새로운 `HttpURLConnection` 객체를 생성**
- 소켓을 재사용하지 않고, **요청마다 새로운 소켓 연결을 시도**
- **Connection Pool을 지원하지 않음**


### 매 요청마다 발생하는 연결 오버헤드

결론적으로 `SimpleClientHttpRequestFactory`를 사용하면 매 요청마다 다음 과정이 반복된다는 것을 파악했습니다:

| 단계 | 작업 | 예상 소요 시간 |
|------|------|----------------|
| 1 | TCP 3-way Handshake (SYN → SYN-ACK → ACK) | ~50ms |
| 2 | TLS Handshake (HTTPS인 경우) | ~100ms |
| 3 | HTTP 요청/응답 | 실제 작업 시간 |
| 4 | TCP 4-way Handshake (연결 종료) | ~30ms |

**결과**: 매 요청마다 대략 **~180ms의 연결 오버헤드**가 발생하는 구조임을 확인할 수 있었습니다.

### 문제 해결: Connection Pool 적용

Spring Boot가 HikariCP로 데이터베이스 커넥션 풀을 관리하듯이, **외부 API 호출도 커넥션 풀을 사용하면 연결 오버헤드를 줄일 수 있을 것**이라고 판단했습니다.

## 해결 방안 탐색

### 방식 1: HttpClientBuilder 사용 (간결한 방식)

우선 위의 블로그에서 권장하는 방식의 구조는 다음과 같습니다. 

```java
HttpClient httpClient = HttpClientBuilder.create()
        .setMaxConnTotal(50)
        .setMaxConnPerRoute(20)
        .build();

HttpComponentsClientHttpRequestFactory factory = 
        new HttpComponentsClientHttpRequestFactory(httpClient);
factory.setReadTimeout(10000);
factory.setConnectTimeout(10000);

restTemplate = new RestTemplate(factory);
```

### 방식 2: PoolingHttpClientConnectionManager 명시적 사용 (세밀한 제어)

저는 해당 방식 외에 다른 방식은 없을지 찾아본 결과 PoolingHttpClientConnectionManager를 통한 명시적인 제어 방식에 대해서도 확인할 수 있었습니다. 

[Why Spring Boot RestTemplate Requests Sometimes Hang or Timeout Unexpectedly](https://medium.com/@AlexanderObregon/why-spring-boot-resttemplate-requests-sometimes-hang-or-timeout-unexpectedly-dcc4be6cf9c6)에서 권장하는 방식:

```java
PoolingHttpClientConnectionManager connectionManager = 
        new PoolingHttpClientConnectionManager();
connectionManager.setMaxTotal(100);
connectionManager.setDefaultMaxPerRoute(20);

CloseableHttpClient httpClient = HttpClients.custom()
        .setConnectionManager(connectionManager)
        .build();

HttpComponentsClientHttpRequestFactory factory = 
        new HttpComponentsClientHttpRequestFactory(httpClient);
factory.setConnectTimeout(5000);
factory.setReadTimeout(10000);
factory.setConnectionRequestTimeout(2000);  // 중요!

return new RestTemplate(factory);
```

### 두 방식 비교

| 특징 | HttpClientBuilder.create() | PoolingHttpClientConnectionManager |
|------|---------------------------|-----------------------------------|
| 커넥션 매니저 생성 | 내부에서 자동 생성 | 개발자가 명시적으로 생성 |
| 설정 방식 | 빌더의 편의 메서드 사용 | `cm.setMaxTotal()` 등 직접 호출 |
| 코드 스타일 | 간결함 | 더 명시적이고 상세함 |
| 유연성 | 기본 설정에 최적화 | 커넥션 매니저 자체에 대한 제어력 높음 |

**결론**: 두 방식 모두 Apache HttpClient의 커넥션 풀링 기능을 활용하며, 최종 결과는 동일하다는 것을 알게 되었습니다. 

---

## 채택한 방식: PoolingHttpClientConnectionManager

향후 커넥션 매니저에 대한 세밀한 제어가 필요할 수 있다고 판단하여 **명시적으로 `PoolingHttpClientConnectionManager`를 생성하는 방식**을 채택했습니다.

### 최종 코드

```java
@Configuration
public class RestTemplateConfig {
    
    @Bean
    public RestTemplate restTemplate() {
        // 커넥션 풀 매니저 명시적 생성
        PoolingHttpClientConnectionManager connectionManager = 
                new PoolingHttpClientConnectionManager();
        connectionManager.setMaxTotal(100);           // 전체 최대 커넥션 수
        connectionManager.setDefaultMaxPerRoute(20);  // 호스트당 최대 커넥션 수
        
        CloseableHttpClient httpClient = HttpClients.custom()
                .setConnectionManager(connectionManager)
                .build();
        
        HttpComponentsClientHttpRequestFactory factory = 
                new HttpComponentsClientHttpRequestFactory(httpClient);
        factory.setConnectTimeout(5000);              // 연결 타임아웃
        factory.setReadTimeout(10000);                // 읽기 타임아웃
        factory.setConnectionRequestTimeout(2000);    // 풀에서 커넥션 대기 타임아웃
        
        return new RestTemplate(factory);
    }
}
```

---

## 중요 설정: connectionRequestTimeout

### 왜 필수인가?

위의 자료에서 파악한 내용은 다음과 같습니다. 

`connectionRequestTimeout` 옵션이 없으면:
- 연결을 요청하는 스레드가 **풀이 비어 있을 경우 무한정 대기**
- 요청이 한꺼번에 많아지면 풀에 요청이 몰리고 **모든 것이 느려지기 시작**
- 응답 본문이 처리되지 않은 채로 남아 있으면 커넥션이 반환되지 않음

### 타임아웃 설정 정리

| 설정 | 의미 | 권장값 |
|------|------|--------|
| `connectTimeout` | TCP 연결 수립 대기 시간 | 5초 |
| `readTimeout` | 응답 데이터 수신 대기 시간 | 10초 |
| `connectionRequestTimeout` | 풀에서 커넥션 획득 대기 시간 | 2초 |

---

## 추가 인사이트: RestTemplate 싱글턴 사용

### RestTemplate 객체 생성 비용

스프링 프레임워크에서 제공하는 `RestTemplate` 클래스는 객체 생성 시 내부에서 **무거운 `Charset.availableCharsets` 메서드가 실행**됩니다. 이 메서드는 여러 스레드가 동시에 사용했을 때 **스레드 간에 락 경합**이 생겨서 급격한 성능 저하를 유발합니다.

### 권장 사항

`RestTemplate`은 **Thread-Safe한 클래스**이므로:
- **싱글턴 구조**로 객체를 한 개만 생성
- 스레드 간에 공유해서 사용

### 스프링 빈이 아닌 클래스에서 사용할 때

스프링 컨테이너의 관리를 받지 않는 일반 자바 클래스에서 `RestTemplate`을 사용할 때는 `static` 초기화 블록으로 싱글턴 인스턴스를 관리하는 것이 좋다는 인사이트 또한 추가적으로 확인할 수 있었습니다. 

---

## 결과

### GC Count 변화

<img width="518" height="200" alt="스크린샷 2025-12-16 오후 2 30 41" src="https://github.com/user-attachments/assets/c8b17421-4f6e-4bef-9eba-e94ef916bafb" />

| 단계 | GC Count | 변경 사항 |
|------|----------|-----------|
| 초기 | 13개 | - |
| JwtParser 재사용 후 | 11개 | -2개 |
| **RestTemplate 커넥션 풀 적용 후** | **9개** | **-2개** |

### 성능 변화

아쉽게도 예상한것과 달리 CPU 사용률, 처리량, Latency 등은 **크게 변동되지 않았습니다**.

하지만 이 과정에서 **외부 API 호출에 대한 커넥션 개념**을 깊이 학습할 수 있었습니다:
- TCP 연결 수립 과정 (3-way handshake)
- TLS 핸드셰이크 오버헤드
- HTTP 커넥션 풀링의 중요성
- 타임아웃 설정의 의미

---

## 결론

1. **스레드 덤프 분석**으로 외부 API 호출 시 연결 오버헤드를 발견할 수 있었습니다.
2. `SimpleClientHttpRequestFactory`는 **Connection Pool을 지원하지 않아** 매 요청마다 새로운 TCP 연결을 생성한다는 것을 알게 되었습니다. 
3. `PoolingHttpClientConnectionManager`를 사용하면 **커넥션을 재사용**하여 오버헤드를 줄일 수 있다는 것을 파악했습니다. 
4. `connectionRequestTimeout` 설정은 **풀 고갈 시 무한 대기를 방지**하기 위해 필수라는 것을 알게되었습니다. 
5. `RestTemplate`은 **Thread-Safe하므로 싱글턴으로 사용**하는 것이 권장된다는 인사이트도 얻게 되었습니다. 

---

## Reference

- [[[Spring] - RestTemplate 개념](https://0zii.tistory.com/79)](https://0zii.tistory.com/79)
- [Why Spring Boot RestTemplate Requests Sometimes Hang or Timeout Unexpectedly](https://medium.com/@AlexanderObregon/why-spring-boot-resttemplate-requests-sometimes-hang-or-timeout-unexpectedly-dcc4be6cf9c6)
- [스레드 덤프 분석 정리](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84-%EB%B6%84%EC%84%9D%EC%9C%BC%EB%A1%9C-%EC%84%B1%EB%8A%A5-%EB%B3%91%EB%AA%A9-%EC%B0%BE%EA%B8%B0)
- [JwtParser 인스턴스 재사용으로 ClassLoader Lock 병목 해결](https://github.com/develup-psy/musinsa_server/wiki/JwtParser-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%9E%AC%EC%82%AC%EC%9A%A9%EC%9C%BC%EB%A1%9C-ClassLoader-Lock-%EB%B3%91%EB%AA%A9-%ED%95%B4%EA%B2%B0)