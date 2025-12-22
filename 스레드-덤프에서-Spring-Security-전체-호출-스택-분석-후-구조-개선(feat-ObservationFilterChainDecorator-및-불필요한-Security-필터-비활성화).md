## 들어가며

앞으로의 분산 환경과 MSA 환경을 고려하여 Pinpoint와 같은 APM 도구가 아닌 **분산 트레이싱 도구인 Jaeger**를 도입했습니다. 

Jaeger로 요청부터 응답까지의 duration을 측정하던 중 예상치 못한 병목을 발견하게 되었습니다.

---

## 문제 발견: Security FilterChain에서 357ms 소요

### Jaeger 트레이싱에서 이상 징후 발견
<img width="784" height="242.5" alt="image (1)" src="https://github.com/user-attachments/assets/81607c93-e90c-4148-8d9f-3324d323b181" />

Jaeger에서는 Operation에서 모니터링 하고 싶은 대상을 선택할 수 있는데 Security FilterChain Before 전체를 분석한 결과, 가장 큰 duration이 **357.16ms**나 소요되는 것을 확인할 수 있었습니다.

- **전체 Duration**: 384.84ms
- **Security FilterChain Before**: 357.16ms (전체의 92.8%)
- **주문서 조회**: 20.65ms
- **주문서 캐시 조회**: 20.61ms
- **상품목록 캐시 조회**: 10μs

실제 비즈니스 로직은 20ms 정도밖에 안 걸리는데, Security FilterChain에서 357ms나 소요되고 있다는 사실을 발견했습니다. 

### 50ms 이상 트레이스 검색

<img width="755" height="338.5" alt="스크린샷 2025-12-20 오후 4 09 27" src="https://github.com/user-attachments/assets/6e523b54-8718-4201-b31b-11a5a65b9296" />


그리고 Security FilterChain Before duration을 기준으로 **50ms 이상인 API**를 검색해본 결과, **187개의 트레이스**가 50ms를 넘는 것을 확인할 수 있었습니다.

이것은 제 소스코드가 아니라 **Spring Security Filter에 의한 병목**이 있다는 것을 알게되어, 구체적으로 Jaeger에서 표시되는 `Security FilterChain Before`와 `Secured Request`에 해당하는 것들이 각각 무엇인지 파악하게 되었습니다. 

---

## 문제 분석: Jaeger가 보여주는 것은 무엇인가?

### Jaeger와 Spring Security Observability의 관계

Jaeger 공식 문서를 찾아본 결과, Jaeger는 단지 **Spring Security Observability에서 수집한 데이터를 그냥 보여주고 있음**을 확인했습니다.

Spring Security Observability 공식 문서를 기반으로, 현재 제 WAS 애플리케이션에서 Jaeger에 표시되는 각 span에 포함되는 내용을 정리했습니다:

**security filterchain before**에 포함되는 필터들:
- DisableEncodeUrlFilter
- WebAsyncManagerIntegrationFilter
- SecurityContextHolderFilter
- HeaderWriterFilter
- CorsFilter
- LogoutFilter
- JwtAuthenticationFilter 
- RequestCacheAwareFilter
- SecurityContextHolderAwareRequestFilter
- AnonymousAuthenticationFilter
- SessionManagementFilter
- ExceptionTranslationFilter

**secured request**에 포함되는 내용:
- DispatcherServlet
- HandlerMapping
- HandlerAdapter
- Controller 실행
- Service 실행
- Repository 실행
- 응답 직렬화

---

## 1단계: JwtParser 재사용 효과 확인

이전에 [[JwtParser ClassLoader Lock 병목](https://github.com/develup-psy/musinsa_server/wiki/JwtParser-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%9E%AC%EC%82%AC%EC%9A%A9%EC%9C%BC%EB%A1%9C-ClassLoader-Lock-%EB%B3%91%EB%AA%A9-%ED%95%B4%EA%B2%B0)을 스레드 덤프 분석을 통해 발견하고 JwtParser 재사용으로 해결한 적이 있습니다.

JwtParser 생성에 의한 모니터락 경합 문제 또한 제가 JWT 기반 인증 메커니즘에서 커스텀 필터로 추가한 JwtAuthenticationFilter 내부에 포함되는 문제이기 때문에 JwtParser 재사용에 의해 filterchain before가 개선되기를 기대했습니다. 

### JwtParser 재사용 후 결과

<img width="754.5" height="409.5" alt="스크린샷 2025-12-20 오후 5 04 12" src="https://github.com/user-attachments/assets/b4bb8fb3-d4d1-4f30-a95b-311cbb35e259" />

**50ms 이상 Security FilterChain 트레이스 수**: 187개 → **17개**로 감소

<img width="754.5" height="350" alt="스크린샷 2025-12-20 오후 5 06 38" src="https://github.com/user-attachments/assets/39ab0acb-ae03-4619-870d-b65a84a040c6" />

**가장 긴 Security FilterChain Before duration**: 300ms 이상 → **74ms**로 감소

정말 기쁘게도 제가 기대한 것과 같이 JwtParser 재사용한 것이 인증 단계에서의 병목을 해결하는 모습을 확인할 수 있었습니다. 

하지만 **아직도 50ms 이상인 API가 17개 존재**했기 때문에 이것을 더 최적화하기 위해 Security FilterChain에 대해 더 깊이 분석하기로 했습니다.

---

## 2단계: JWT 기반 인증에서 불필요한 필터 분석

### 현재 구현한 JWT 인증 메커니즘

제가 현재 구현한 메커니즘은 Spring Security의 기본 Form Login 메커니즘이 아니라 **JWT 기반 인증 메커니즘**입니다. 

구체적으로 정리하면 다음과 같습니다:

```
[Request: Any endpoint with Authorization: Bearer {token}]
        │
        ▼
┌─────────────────────────────────────────┐
│     JwtAuthenticationFilter             │  ← OncePerRequestFilter 상속
│  - getJwtFromRequest(): 헤더에서 토큰 추출│
│  - 토큰 없으면 → 그냥 통과 (permitAll 판단은 뒤에서)│
└─────────────────────────────────────────┘
        │ 토큰 있음
        ▼
┌─────────────────────────────────────────┐
│       JwtTokenProvider                  │
│  - validateToken(): 서명/만료 검증      │
│  - getUserIdFromToken(): subject 추출   │
│  - getRoleFromToken(): claim 추출       │
└─────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────┐
│       CustomUserDetails 생성            │
│  - userId, role만으로 구성              │
│  - DB 조회 없음 (토큰이 곧 신원증명)    │
└─────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────┐
│  PreAuthenticatedAuthenticationToken    │
│  - 이미 인증된 것으로 간주하는 토큰 타입 │
│  - SecurityContextHolder에 직접 저장    │
└─────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────┐
│     AuthorizationFilter                 │
│  - authorizeHttpRequests() 설정에 따라  │
│  - SecurityContext의 Authentication 확인│
│  - 권한 검사 수행                       │
└─────────────────────────────────────────┘
```

### 스레드 덤프 기반 필터 체인 분석

이전에 스레드 덤프를 분석하면서 스레드 실행부터 가장 위에서 호출 중인 부분까지 모두 확인할 수 있었는데, 이때 **호출 스택에 찍히는 필터 체인**을 분석했습니다:

```
[요청 진입]
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│  서블릿 컨테이너 레벨 (Tomcat)                               │
├─────────────────────────────────────────────────────────────┤
│  1. CharacterEncodingFilter                                 │
│  2. ServerHttpObservationFilter  ← Micrometer 관측          │
│  3. FormContentFilter                                       │
│  4. RequestContextFilter                                    │
│  5. DelegatingFilterProxy → FilterChainProxy 진입           │
└─────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│  Spring Security FilterChain (제가 설정한 것)               │
├─────────────────────────────────────────────────────────────┤
│  6.  DisableEncodeUrlFilter                                 │
│  7.  WebAsyncManagerIntegrationFilter                       │
│  8.  SecurityContextHolderFilter    ← Context 초기화          │
│  9.  HeaderWriterFilter             ← 보안 헤더 추가           │
│  10. CorsFilter                     ← CORS 설정              │
│  11. LogoutFilter                                           │
│  12. JwtAuthenticationFilter        ← 커스텀 필터              │
│  13. RequestCacheAwareFilter                                │
│  14. SecurityContextHolderAwareRequestFilter                │
│  15. AnonymousAuthenticationFilter  ← 미인증시 Anonymous 부여  │
│  16. SessionManagementFilter                                │
│  17. ExceptionTranslationFilter     ← 예외→응답 변환           │
│  18. AuthorizationFilter            ← 권한 검사 (최종 관문)      │
└─────────────────────────────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────┐
│  DispatcherServlet → Controller                             │
└─────────────────────────────────────────────────────────────┘
```

위의 스레드 덤프 기반 호출 스택을 분석하면서 **과연 JWT 기반 인증 메커니즘에서 위에서 호출한 모든 필터들이 필요할까?**라는 생각이 들었습니다.

### JWT 기반에서 불필요한 필터 식별

현재 제가 구현한 메커니즘은 JWT 기반 인증 메커니즘이므로, **세션 기반일 때 필요한 필터들**을 정리한 뒤 걸러냈습니다.

**확실히 불필요한 필터들:**

**1. LogoutFilter**
- **역할**: `/logout` 요청 시 세션 무효화, SecurityContext 클리어
- **JWT에서 불필요한 이유**: 서버 세션이 없음. 로그아웃은 클라이언트가 토큰 삭제하거나 서버에서 Redis 블랙리스트로 처리해야 함

**2. RequestCacheAwareFilter**
- **역할**: 인증 전 요청 URL 저장 → 인증 후 해당 URL로 리다이렉트 (로그인 페이지로 갔다가 돌아오는 플로우)
- **JWT에서 불필요한 이유**: API 서버는 리다이렉트 안 함. 401 던지면 클라이언트가 처리

**3. SessionManagementFilter**
- **역할**: 세션 고정 공격 방지, 동시 세션 제어
- **JWT에서 불필요한 이유**: `STATELESS` 설정했는데도 기본 등록됨. 완전히 무의미

**4. AnonymousAuthenticationFilter**
- **역할**: 미인증 요청에 `AnonymousAuthenticationToken` 부여 → SecurityContext가 null이 아니게 됨
- **JWT에서 제거해도 되는 케이스**:
  - JwtAuthenticationFilter가 토큰 없으면 SecurityContext를 비워둠
  - AuthorizationFilter가 permitAll 경로는 통과시킴
- **제거하면 안 되는 케이스**:
  - `@PreAuthorize`에서 `isAnonymous()` 사용할 때
  - `SecurityContext.getAuthentication()`이 null이면 안 되는 레거시 코드
- **내 경우**: 위 케이스에 해당하지 않으므로 제거 가능

**5. SecurityContextHolderAwareRequestFilter**
- **역할**: HttpServletRequest를 Security 래퍼로 감싸기
- **JWT에서 불필요한 이유**: 현재 사용하지 않는 기능

### 불필요한 필터 비활성화 코드

분석 결과를 바탕으로 filterchain 설정에서 불필요한 필터들을 비활성화했습니다:

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    JwtAuthenticationFilter jwtFilter = new JwtAuthenticationFilter(jwtTokenProvider);
    
    http
        .cors(cors -> cors.configurationSource(corsConfigurationSource()))
        .csrf(AbstractHttpConfigurer::disable)
        .sessionManagement(session -> 
            session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        
        // JWT 기반 인증에서 불필요한 필터 비활성화
        .logout(AbstractHttpConfigurer::disable)           // LogoutFilter 제거
        .requestCache(AbstractHttpConfigurer::disable)     // RequestCacheAwareFilter 제거
        .securityContext(context -> 
            context.requireExplicitSave(true))             // 세션 저장 비활성화
        .anonymous(AbstractHttpConfigurer::disable)        // AnonymousAuthenticationFilter 제거
        .servletApi(AbstractHttpConfigurer::disable)       // SecurityContextHolderAwareRequestFilter 제거
        
        .exceptionHandling(exception -> exception
            .authenticationEntryPoint(restAuthenticationEntryPoint)
            .accessDeniedHandler(restAccessDeniedHandler))
        .authorizeHttpRequests(auth -> auth
            // ... 기존 설정
        )
        .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class);
    
    return http.build();
}
```

### 불필요한 필터 제거 후 결과

<img width="784" height="356" alt="image (2)" src="https://github.com/user-attachments/assets/ec9eb64a-7e40-4b9b-bd89-c6c3827a4a2a" />

| 지표 | JwtParser 재사용 후 | 필터 제거 후 | 변화 |
|------|-------------------|-------------|------|
| http_req_duration (p95) | 867.44ms | **630.64ms** | **-27.3%** |
| RPS 평균 | 1,810 | 5,770 | +218% |

<img width="784" height="341" alt="image (3)" src="https://github.com/user-attachments/assets/a9260e1d-5238-4d4d-9c20-b9cd3deaff89" />

- **가장 긴 Security FilterChain Before duration**: 74ms → **69ms**로 감소

<img width="784" height="341" alt="image (4)" src="https://github.com/user-attachments/assets/0729386c-079f-4b2c-9e26-506fa46db105" />

- **50ms 이상 Security FilterChain 트레이스**: 17개 → **9개**로 감소

---

## 3단계: ObservationFilterChainDecorator 오버헤드 분석

불필요한 필터를 제거했지만, **스레드 덤프를 더 분석해보니 이상한 패턴**을 발견했습니다.

### 스레드 덤프에서 ObservationFilterChainDecorator 반복 발견

<img width="602" height="494.5" alt="image (5)" src="https://github.com/user-attachments/assets/f1cc3a76-2dec-4428-9c58-c98db752d14e" />

스레드 덤프에서 `ObservationFilterChainDecorator`가 계속해서 반복되는 모습을 확인할 수 있었습니다.

이건 뭘까...?

찾아보니 이것은 **Spring Security 6.x의 Observability 기능** 때문인 것으로 확인되었습니다.

**필터당 ObservationFilterChainDecorator가 3번씩 감싸고 있는 것을 확인할 수 있었습니다:**

```java
// 필터 하나당 이 3개가 스택에 쌓임
ObservationFilterChainDecorator$VirtualFilterChain.doFilter()
ObservationFilterChainDecorator$ObservationFilter.doFilter()
ObservationFilterChainDecorator$ObservationFilter.wrapFilter()
└── 실제필터.doFilter()
```

그래서 저는 이러한 **Observation 오버헤드가 고부하에서 병목이 될 수 있다**고 판단했습니다.

### OncePerRequestFilter 반복은 병목이 아님

<img width="612" height="490" alt="image (6)" src="https://github.com/user-attachments/assets/1baa456b-3371-4ea0-92b1-a6c0d6db4266" />

그리고 스레드 덤프를 분석하다보니 **OncePerRequestFilter도 계속 반복되는 모습**을 확인할 수 있었습니다.

`OncePerRequestFilter.doFilter:116`이 계속 반복되는 것처럼 보였습니다.

그런데 **내부 소스 코드를 확인한 결과**, OncePerRequestFilter의 내부 구조를 확인해보면:

<img width="616.5" height="476" alt="image (7)" src="https://github.com/user-attachments/assets/b8c55935-55b6-4322-8cb7-5dcf7c612549" />

`OncePerRequestFilter`를 상속받은 자식 클래스가 구현해야 하는 메서드는 `doFilterInternal`이고, Spring Security 필터 중 OncePerRequestFilter를 상속하는 것들이 많다는 것을 알게 되었습니다. 

저 역시 `JwtAuthenticationFilter`가 `OncePerRequestFilter`를 상속하고 있으므로 `doFilterInternal` 메서드를 구현했었습니다.

**Spring Security 필터 중 OncePerRequestFilter를 상속하는 것들:**
- DisableEncodeUrlFilter
- WebAsyncManagerIntegrationFilter
- HeaderWriterFilter
- CorsFilter
- JwtAuthenticationFilter (내가 구현)

그래서 **각각 다른 필터인데 부모 클래스가 같아서** `OncePerRequestFilter.doFilter:116`이 반복되는 것처럼 보이는 것뿐이었습니다.

`OncePerRequestFilter`는 Spring 프레임워크에서 제공하는 필터 구현체로, **사용자의 동일한 요청 내에서 필터 로직이 단 한 번만 실행되도록 보장**하기 위해 사용되는 것이고, **이것은 병목이 아니라는 것**을 알게 되었습니다.

### Spring Security Observability 비활성화

ObservationFilterChainDecorator가 병목의 원인이라고 판단하여 비활성화 작업을 진행했습니다.

Spring Security Observability 공식문서에 따르면, **Spring Boot 3.2+ 버전부터** 초기에는 `spring.security.observability` 형태의 제안이 있었으나, 최종적으로는 Micrometer와 통합되면서 `management.observations.enable.<prefix>` 구조가 표준이 되었다고 정리되어 있었습니다. 

그래서 다음과 같은 설정을 해주고 observations를 false로 설정하여 비활성화했습니다:

```yaml
management:
  server:
    port: ${SERVER_PORT:8080}
  endpoints:
    web:
      exposure:
        include: "*"
  metrics:
    enable:
      tomcat: true
      cache: true
    cache:
      instrument: true
  observations:
    enable:
      spring:
        security: ${OBSERVABILITY_ENABLED:true}  # 환경변수로 제어
  endpoint:
    metrics:
      enabled: true
  tracing:
    enabled: ${TRACING_ENABLED:true}
    sampling:
      probability: ${TRACING_SAMPLING_PROBABILITY:0.01}
```

### Observability 비활성화 후 결과

<img width="710" height="218" alt="스크린샷 2025-12-22 오후 1 31 19" src="https://github.com/user-attachments/assets/501d7fb5-a0b8-4b02-899b-d8005db7a552" />


| 지표 | 필터 제거 후 | Observability 비활성화 후 | 변화 |
|------|-------------|-------------------------|------|
| http_req_duration (p95) | 630.64ms | **551.77ms** | **-12.5%** |
| RPS 평균 | 5,770 | 1,970 | - |

성능은 기존 630.64ms에서 **551.77ms로 개선**된 것을 확인할 수 있었습니다.

### 트레이드오프: Jaeger에서 Security 정보 손실

<img width="569.5" height="221.5" alt="스크린샷 2025-12-22 오후 1 20 29" src="https://github.com/user-attachments/assets/a8cc40f5-3a4f-490f-9381-386477252b79" />

그런데 문제는 **Observability를 비활성화하니 Jaeger에서 Security FilterChain Before를 확인할 수 없게 되었습니다**.
위의 이미지에서 원래는 Operation 목록에서 `security filterchain before`가 있었는데 Observability 비활성화 후 사라진것을 확인할 수 있었습니다. 

그래서 아직 명확하지게 Spring Security Before가 얼만큼 성능이 향상되었는지는 확인할 수 않지만 가장 유력한 이유로 **ObservabilityDecorator 스택이 줄어들면서** 전체적인 성능이 좋아진 것으로 추정하고 있습니다. 

---

## 운영 전략: 환경변수로 프로필 분리

Observation 오버헤드에 의해 부하 테스트 시 병목이 있다는 것을 확인하긴 했지만, 사실 **운영 환경에서는 이것을 완전히 비활성화해버리면 문제를 더 찾기 어려워진다**고 판단했습니다.

따라서 다음과 같은 전략을 채택했습니다:
- **부하 테스트 시**: 성능을 확인해야 할 때는 비활성화
- **운영 환경**: 샘플링을 0.01(1%)로 하여 정확히 어디가 문제인지 검토할 수 있도록 살려둠

이를 위해 **프로필 분리에 따라 설정을 환경변수로 관리**할 수 있도록 일부러 application 설정에서 `${}`로 값을 받는 구조로 구현했습니다:

```yaml
management:
  observations:
    enable:
      spring:
        security: ${OBSERVABILITY_ENABLED:true}  # 환경변수로 제어 (기본값: true)
  tracing:
    enabled: ${TRACING_ENABLED:true}
    sampling:
      probability: ${TRACING_SAMPLING_PROBABILITY:0.01}  # 기본 1% 샘플링
```

**환경별 설정:**

| 환경 | OBSERVABILITY_ENABLED | TRACING_SAMPLING_PROBABILITY | 목적 |
|------|----------------------|------------------------------|------|
| 부하 테스트 | `false` | - | 순수 성능 측정 |
| 운영 환경 | `true` | `0.01` (1%) | 문제 발생 시 원인 분석 |
| 개발/디버깅 | `true` | `1.0` (100%) | 상세 트레이싱 |


이렇게 환경변수로 분리함으로써:
- **부하 테스트**: 순수 애플리케이션 성능 측정 가능
- **운영 환경**: 낮은 샘플링으로 오버헤드 최소화하면서 문제 발생 시 트레이싱 데이터 확보
- **디버깅**: 모든 요청을 트레이싱하여 상세 분석 가능

---

## 최종 결과 요약

### 단계별 성능 개선

| 단계 | http_req_duration (p95) | 개선율 |
|------|------------------------|--------|
| JwtParser 재사용 후 | 867.44ms | (기준) |
| 불필요한 필터 제거 | 630.64ms | -27.3% |
| **Observability 비활성화** | **551.77ms** | **-36.4%** |

### Security FilterChain 최적화 효과

| 지표 | 최적화 전 | 최적화 후 |
|------|----------|----------|
| 50ms 이상 트레이스 수 | 187개 | 9개 |
| 최대 Security FilterChain duration | 357ms | 69ms |
| 제거된 필터 수 | - | 5개 |

---

## 결론

### 배운 점

1. **Jaeger 트레이싱으로 Spring Security FilterChain 병목을 명확하게 식별**하는 경험을 갖게 되었습니다. 
   - Jaeger가 보여주는 것은 Spring Security Observability에서 수집한 데이터
   - `security filterchain before`와 `secured request`에 각각 어떤 것들이 포함되는지 이해 필요

2. **JWT 기반 인증에서는 세션 관련 필터가 불필요**하다는 것을 알게 되었습니다.:
   - LogoutFilter: 서버 세션 없으므로 불필요
   - RequestCacheAwareFilter: API 서버는 리다이렉트 안 함
   - SessionManagementFilter: STATELESS 설정해도 기본 등록됨
   - AnonymousAuthenticationFilter: JwtAuthenticationFilter가 SecurityContext 관리
   - SecurityContextHolderAwareRequestFilter: 사용하지 않는 기능

3. **Spring Security 6.x의 Observability는 성능 오버헤드**가 있다는 것을 알게 되었습니다.:
   - 필터당 ObservationFilterChainDecorator가 3번씩 스택에 쌓임
   - 고부하 환경에서 비활성화 고려 필요
   - 단, 운영 환경에서 완전히 비활성화하면 문제 원인 분석이 어려우므로 **환경변수로 프로필 분리** 필요

4. **OncePerRequestFilter 반복은 병목이 아니라는 것을 알게 되었습니다**:
   - 각각 다른 필터가 같은 부모 클래스를 상속해서 반복되는 것처럼 보이는 것
   - 내부 소스 코드를 확인하여 동작 방식 이해 필요

5. **스레드 덤프와 분산 트레이싱을 함께 사용**하면 더 정확한 병목 분석이 가능하다는 것을 알게되었습니다. :
   - Jaeger로 전체적인 duration 파악
   - 스레드 덤프로 호출 스택 상세 분석

### 트레이드오프와 운영 전략

- Observability 비활성화 시 Jaeger에서 Security FilterChain 정보를 볼 수 없음
- **환경변수로 프로필 분리**: 부하 테스트 시 비활성화, 운영 환경에서는 1% 샘플링으로 유지
- `${OBSERVABILITY_ENABLED}`, `${TRACING_SAMPLING_PROBABILITY}`로 유연하게 제어

---

## Reference

- [[Spring Security Observability 공식 문서](https://docs.spring.io/spring-security/reference/servlet/integrations/observability.html)](https://docs.spring.io/spring-security/reference/servlet/integrations/observability.html)
- [[Spring Boot Observability 설정](https://docs.spring.io/spring-boot/reference/actuator/observability.html)](https://docs.spring.io/spring-boot/reference/actuator/observability.html)
- [[스레드 덤프 분석으로 성능 병목 찾기](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84-%EB%B6%84%EC%84%9D%EC%9C%BC%EB%A1%9C-%EC%84%B1%EB%8A%A5-%EB%B3%91%EB%AA%A9-%EC%B0%BE%EA%B8%B0)
- [[JwtParser 인스턴스 재사용으로 ClassLoader Lock 병목 해결](https://github.com/develup-psy/musinsa_server/wiki/JwtParser-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%9E%AC%EC%82%AC%EC%9A%A9%EC%9C%BC%EB%A1%9C-ClassLoader-Lock-%EB%B3%91%EB%AA%A9-%ED%95%B4%EA%B2%B0)