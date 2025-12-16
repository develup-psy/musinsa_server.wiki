## 들어가며

스레드 덤프를 분석하던 중, CPU를 가장 많이 사용하는 스레드에서 예상치 못한 병목을 발견했습니다. 

JWT 토큰 검증을 위해 매번 `Jwts.parser()`를 호출하는 코드가 ClassLoader의 synchronized 블록에서 Lock 경합을 일으키고 있었습니다.

이 글에서는 스레드 덤프 분석을 통해 문제를 발견하고, 원인을 파악하고, 해결하는 과정을 자세하게 정리하고자 합니다.

---

## 문제 발견: CPU Time이 높은 스레드 분석

### 스레드 덤프에서 이상 징후 발견

스레드 덤프를 분석하면서 CPU Time이 가장 큰 스레드를 확인했습니다.

<img width="611.3" height="526.6" alt="스크린샷 2025-12-04 오후 3 43 37 (1)" src="https://github.com/user-attachments/assets/275cc0a8-e12e-4a51-9ea0-cc8084d7c463" />


| 항목 | 값 | 의미 |
|------|-----|------|
| 스레드 이름 | http-nio-0.0.0.0-8080-exec-130 | 톰캣 워커 스레드 |
| 상태 | RUNNABLE | 실행 중 |
| CPU TIME | 1591.31ms | **약 1.6초 CPU 사용** |
| ELAPSED TIME | 86.54s | 86초간 스레드 실행 중 |

### 스택 트레이스 분석

스택 트레이스를 확인한 결과, 다음과 같은 호출 흐름이 보였습니다:

```
at TomcatEmbeddedWebappClassLoader.loadClass(TomcatEmbeddedWebappClassLoader.java:68)
  - locked <0x00000005223fc160> (a java.lang.Object)
at WebappClassLoaderBase.loadClass(WebappClassLoaderBase.java:1189)
at Classes$ExceptionIgnoringAccessor.loadClass(Classes.java:377)
at Classes.forName(Classes.java:72)
at Classes.newInstance(Classes.java:173)
at Jwts.parser(Jwts.java:1069)                          ← jjwt 라이브러리
at JwtTokenProvider.validateToken(JwtTokenProvider.java:92)  ← 내 코드
at JwtAuthenticationFilter.doFilterInternal(...)         ← Spring Security 필터
```

**문제 추적**: `Jwts.parser()` 메서드를 호출할 때마다 `TomcatEmbeddedWebappClassLoader.loadClass`가 호출되고 비슷한 스택 트레이스를 가진 스레드가 **30개 이상** 확인되었습니다.

---

## 원인 분석: TomcatEmbeddedWebappClassLoader.loadClass 메서드 분석

### TomcatEmbeddedWebappClassLoader 소스 코드 확인

정확한 원인을 분석하기 위해 소스코드를 분석하려고 했지만 인텔리제이에서는 실제 구현체에 대한 소스코드를 확인할 수 없어 Tomcat GitHub에서 소스 코드를 찾았습니다. 

<img width="645" height="407" alt="스크린샷 2025-12-04 오후 4 00 34 (1)" src="https://github.com/user-attachments/assets/a3eb0e29-d29b-4bf8-87c4-9a183cd9340b" />


**핵심 발견**: 

`loadClass` 메서드는 `synchronized` 블록으로 보호되어 있다는 사실을 확인했습니다. 

즉 여러 스레드가 동시에 같은 클래스를 로딩하려고 하면서 **Lock 경합**이 발생하는 구조라는 것을 알게되었습니다. 

### 기존 코드의 문제점

```java
public boolean validateToken(String token) {
    try {
        Jwts.parser()  // ← 매번 새로운 JwtParser 인스턴스 생성!
            .verifyWith(secretKey)
            .build()
            .parseSignedClaims(token);
        return true;
    } catch (SecurityException | MalformedJwtException e) {
        throw new CustomJwtException(ErrorCode.INVALID_JWT);
    } catch (ExpiredJwtException e) {
        throw new CustomJwtException(ErrorCode.EXPIRED_JWT);
    } catch (UnsupportedJwtException e) {
        throw new CustomJwtException(ErrorCode.UNSUPPORTED_JWT);
    } catch (IllegalArgumentException e) {
        throw new CustomJwtException(ErrorCode.EMPTY_JWT);
    }
}
```

**문제 발견**: 

저는 모든 API 요청마다 생성한 JWT Token에 대한 유효성을 확인하는 로직이 JWTAuthenticationFilter의 doFilterInternal 메서드 내부에 포함시키는 로직을 구현했었습니다. 

이때 호출되는 JwtTokenProvider 인스턴스의 validateToken 메서드에서 `Jwts.parser()`를 매번 호출하면서 ClassLoader의 `loadClass`가 매 호출마다 사용되는 구조였고, 이에 따라 Lock 경합에 의한 병목이었음을 확인할 수 있었습니다. 

---

## 병목 시나리오

### Lock 경합 발생 과정

제가 생각하는 Lock 경합 시나리오는 다음과 같습니다. 

<img width="710" height="419.3" alt="스크린샷 2025-12-16 오후 12 54 36" src="https://github.com/user-attachments/assets/20ba3fe3-410e-4cbc-8461-98e79d74af25" />


모든 요청 처리 스레드가 **단 하나의 TomcatEmbeddedWebappClassLoader**를 공유하면서 Lock 경합이 발생했고 동시 요청이 많을수록 Lock 대기 시간이 길어지고, CPU는 Lock 경합에 낭비되는 구조라고 판단했습니다.

---

## 해결 방안 검토: JwtParser 재사용 가능 여부

결국에는 제가 생각한 문제의 원인이 매 요청마다 JwtParser 인스턴스를 생성하는 것이 문제였기 때문에 JwtParser를 재사용하면 문제가 해결된다고 판단했습니다.

따라서 해당 인스턴스를 재사용해도 되는지를 검토했습니다. 

### JwtParser 인스턴스 분석

`Jwts.parser()`가 반환하는 `DefaultJwtParser` 클래스를 분석했습니다.

<img width="585.3" height="421.3" alt="스크린샷 2025-12-05 오후 2 32 43 (1)" src="https://github.com/user-attachments/assets/cf696e7f-43f4-49a5-bac4-a9f101168316" />


**분석 결과**:
- 모든 인스턴스 변수와 정적 변수가 `final`로 선언됨
- **Immutable(불변) 객체**로 설계됨
- 여러 스레드에서 동시에 사용해도 Thread-Safe

DefaultJwtParser 구현체는 불변 객체로 설계되어 있음을 확인했으므로 **재사용 가능** 하다는 결론을 내릴 수 있었습니다. 

---

## 해결: 인스턴스 재사용

### 변경된 코드

```java
@Component
@RequiredArgsConstructor
public class JwtTokenProvider {
    
    private final SecretKey secretKey;
    private JwtParser jwtParser;  // 재사용할 인스턴스
    
    @PostConstruct
    public void init() {
        // 애플리케이션 시작 시 한 번만 생성
        jwtParser = Jwts.parser()
                .verifyWith(secretKey)
                .build();
    }
    
    public boolean validateToken(String token) {
        try {
            jwtParser.parseSignedClaims(token);  // ← 재사용!
            return true;
        } catch (SecurityException | MalformedJwtException e) {
            throw new CustomJwtException(ErrorCode.INVALID_JWT);
        } catch (ExpiredJwtException e) {
            throw new CustomJwtException(ErrorCode.EXPIRED_JWT);
        } catch (UnsupportedJwtException e) {
            throw new CustomJwtException(ErrorCode.UNSUPPORTED_JWT);
        } catch (IllegalArgumentException e) {
            throw new CustomJwtException(ErrorCode.EMPTY_JWT);
        }
    }
}
```

### 변경 포인트

| 항목 | 기존 | 변경 후 |
|------|------|---------|
| JwtParser 생성 시점 | 매 요청마다 | 애플리케이션 시작 시 1회 |
| ClassLoader.loadClass 호출 | 매 요청마다 | 시작 시 1회 |
| Lock 경합 | 동시 요청 수만큼 발생 | 없음 |

---

## 결과: GC Count 감소

### 개선 효과

<img width="558" height="209" alt="스크린샷 2025-12-16 오후 12 39 04" src="https://github.com/user-attachments/assets/18d6f5a5-659b-46e5-9acc-1ebed48d8349" />

결과적으로 JwtParser 인스턴스를 재사용한 후 모니터링 상 다른 지표에서는 큰 차이가 없었는데 이례적으로 **GC(Garbage Collection) Count가 감소**하는 것을 확인했습니다.

그렇다면 도대체 왜 GC Count가 감소했던 것일까요?

### GC Count 감소 원인 분석

**기존 코드의 메모리 사용 패턴:**

```
요청 1 → new JwtParser 생성 → 사용 후 참조 해제 → GC 대상
요청 2 → new JwtParser 생성 → 사용 후 참조 해제 → GC 대상
요청 3 → new JwtParser 생성 → 사용 후 참조 해제 → GC 대상
   ...
요청 N → new JwtParser 생성 → 사용 후 참조 해제 → GC 대상
```

고부하 상황에서 초당 수천 개의 요청이 들어오면:
1. **수천 개의 JwtParser 인스턴스**가 생성됨
2. 각 인스턴스는 요청 처리 후 더 이상 참조되지 않음
3. 참조되지 않는 객체들이 **Young Generation**에 누적됨
4. Young Gen이 가득 차면 **Minor GC** 발생
5. GC 동안 애플리케이션 스레드가 일시 정지 (**Stop-The-World**)

**변경 후 메모리 사용 패턴:**

```
애플리케이션 시작 → JwtParser 인스턴스 1개 생성 (Old Generation으로 이동)

요청 1 → 기존 JwtParser 재사용 → GC 대상 없음
요청 2 → 기존 JwtParser 재사용 → GC 대상 없음
   ...
요청 N → 기존 JwtParser 재사용 → GC 대상 없음
```

**결과**:
- 단 하나의 JwtParser 인스턴스만 유지
- 요청마다 새로운 객체가 생성되지 않음
- Young Generation에 단기 객체가 쌓이지 않음
- **Minor GC 빈도 감소**
- GC로 인한 Stop-The-World 시간 감소

### 추가 효과

| 항목 | 기존 | 개선 후 |
|------|------|---------|
| 객체 생성 비용 | 매 요청마다 발생 | 없음 |
| ClassLoader Lock 경합 | 심각 | 없음 |
| GC 빈도 | 높음 | 감소 |
| CPU 사용률 | Lock 대기로 낭비 | 효율적 사용 |

---

## 결론

1. **스레드 덤프 분석**으로 예상치 못한 병목(ClassLoader Lock)을 발견할 수 있었습니다.
2. `Jwts.parser()`를 매번 호출하면 **synchronized 블록에서 Lock 경합**이 발생할 수 있음을 확인했습니다. 
3. JwtParser는 **Immutable 객체**이므로 Thread-Safe하게 재사용 가능하다는 것을 확인했습니다. 
4. 인스턴스 재사용으로 **Lock 경합 해소 + GC 빈도 감소** 효과를 얻었습니다.
5. 라이브러리를 사용할 때는 **인스턴스 생성 비용**과 **Thread-Safety**를 확인하는 것이 중요하다는 것을 깨달았습니다.

---

## Reference

- [Tomcat GitHub - WebappClassLoaderBase.java](https://github.com/apache/tomcat/blob/main/java/org/apache/catalina/loader/WebappClassLoaderBase.java)
- [스레드 덤프 분석 정리](https://github.com/develup-psy/musinsa_server/wiki/TCP-IP-%EC%97%B0%EA%B2%B0-%EA%B5%AC%EC%A1%B0%EC%99%80-%ED%86%B0%EC%BA%A3(Tomcat)%EC%9D%98-%EB%8F%99%EC%9E%91-%EB%B0%A9%EC%8B%9D%EC%97%90-%EB%8C%80%ED%95%9C-%EB%AA%A8%EB%93%A0-%EA%B2%83)
- [GC 정리](https://codingdreamtree.tistory.com/111)
- [[10분 테코톡] 나는 GC를 모르고 개발했다.](https://howisitgo1ng.tistory.com/entry/10%EB%B6%84-%ED%85%8C%EC%BD%94%ED%86%A1-%EC%A0%95%EB%A6%AC-%EB%82%98%EB%8A%94-GCGarbage-Collection%EB%A5%BC-%EB%AA%A8%EB%A5%B4%EA%B3%A0-%EA%B0%9C%EB%B0%9C%ED%96%88%EB%8B%A4)

