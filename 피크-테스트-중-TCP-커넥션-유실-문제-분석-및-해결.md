## 들어가며

서버의 한계점을 확인하기 위해 진행한 피크 테스트에서 발생한 TCP 커넥션 유실 문제의 원인을 분석하고, TCP 연결과 톰캣 NIO 구조를 학습하며 지표를 직접 확인하여 문제를 해결한 과정을 정리하고자 합니다.

## 상황

**목표**: 운영 환경 피크 트래픽(VUser 3,500) 대비 약 3배 수준의 부하에서 시스템 가용성을 검증하고자 함

**테스트 환경**

- WAS 서버: EC2 m7i-flex.xlarge (4 Core / 16GB RAM)
- MySQL 서버: EC2 m7i-flex.xlarge (4 Core / 16GB RAM)
- Redis: t3.small
- Fake Server (외부 API Mock): t3.small

**테스트 조건**

- 부하 테스트 도구: k6
- 모니터링 도구: Grafana, Prometheus, node_exporter, mysqld_exporter
- 시나리오: 주문 생성 → 주문서 조회 → 결제 승인 → 주문 상세 조회

**테스트 결과**

<img width="544" height="109" alt="스크린샷 2026-01-12 오후 7 22 53" src="https://github.com/user-attachments/assets/99682324-50b5-4ff3-9ce8-977df31750ed" />

- 전체 요청 중 8.96% 실패

**에러 유형**

<img width="511" height="49" alt="스크린샷 2026-01-12 오후 7 23 36" src="https://github.com/user-attachments/assets/972d4662-237e-4ef3-bbe1-bd74be0d11bd" />

- `Dial I/O Timeout`: TCP 연결 수립 자체가 타임아웃. 클라이언트가 SYN을 보냈으나 서버로부터 SYN-ACK를 받지 못하는 상태

<img width="505" height="56" alt="스크린샷 2026-01-12 오후 7 23 11" src="https://github.com/user-attachments/assets/8360597c-a385-4832-affc-628a859ce227" />

- `Request Timeout`: TCP 연결은 수립되었으나, HTTP 요청에 대한 응답을 받지 못하고 타임아웃된 상태.

<img width="635" height="71" alt="스크린샷 2026-01-12 오후 7 22 33" src="https://github.com/user-attachments/assets/cff9489d-3838-4e0a-ba89-5aae19ee7939" />

- `connection reset by peer`: 서버가 연결을 강제로 종료(RST 패킷 전송). 서버가 더 이상 연결을 유지할 수 없는 상태.

세 가지 에러 모두 **TCP 연결 수립 또는 유지 단계**에서 문제가 발생했음을 나타내고 있습니다. 
- `Dial I/O Timeout`: 연결 수립 실패
- `Request Timeout`: 연결은 됐으나 서버 응답 불가
- `Connection Reset`: 서버가 연결을 강제 종료

이 에러들을 검색해서 확인한 결과, **"TCP 연결 수립 단계에서 뭔가 문제가 있다"**는 것을 직감했습니다. 하지만 여러 가능한 원인들을 추정해봐야 했습니다.

---

## 원인 탐색

### 초기 원인 추정

TCP 연결 문제를 서버 측 문제로 단정하기 전에, 다른 가능성들을 먼저 검토했습니다.

1. **클라이언트(K6) 측 소켓 풀 지연인가?(X)**
    > K6의 소켓 풀이 부족하여 연결 지연이 발생했을 가능성을 검토했습니다. 
    - K6의 기본 설정은 충분한 동시 연결을 지원함
    - 동일한 K6 설정으로 다른 서버 테스트 시 문제가 발생하지 않음
→ **클라이언트 문제 아님**

2. **애플리케이션 로직 문제인가?(X)**
    > 비즈니스 로직이 느려서 연결이 쌓이는 것인지 확인했습니다.
    - 분산 트레이싱 도구인 Jaeger로 확인한 결과 비즈니스 로직 수행 시간은 정상 범위
    - 트랜잭션 처리 및 락 동작 확인 결과 이상 없음
→ **애플리케이션 로직 문제 아님**

**결론**
결론적으로, 클라이언트나 소스코드 문제가 아닌 TCP 연결 수립 단계에서 문제가 있다고 확신했습니다. 

## 원인 분석 

### TCP 연결 수립 구조 학습 

클라이언트와 서버 간의 TCP 연결 구조에 대해 전혀 모르고 있었기 때문에, 연결 구조 전반을 학습했습니다.

### TCP 연결 수립 과정과 병목 지점

```
[클라이언트]                    [서버 - Linux]                [서버 - Tomcat]
    │                               │                              │
    │──── SYN ────────────────────→ │                              │
    │                          SYN Queue                           │
    │                               │                              │
    │←─── SYN-ACK ────────────────  │                              │
    │                               │                              │
    │──── ACK ────────────────────→ │                              │
    │                         Accept Queue                         │
    │                               │                              │
    │                               │ ───── accept() ────────────→ │
    │                               │                        maxConnections
    │                               │                              │
    │←───────────────────── HTTP 응답 ─────────────────────────────│
```

학습 결과, TCP 연결 수립 단계에서 문제가 발생할 수 있는 지점을 **두 가지**로 좁힐 수 있었습니다:

1. **OS 레벨**: Accept Queue 또는 SYN Queue가 가득 찬 경우
2. **Tomcat 레벨**: maxConnections 한도를 초과한 경우

### 가설 1 검증: Accept Queue/SYN Queue 포화 여부

**가설**
만약 **Accept Queue나 SYN Queue가 가득 찼다면**, 새로운 연결 요청이 큐에 들어가지 못하고 **Linux 커널이 연결을 거부**해야 합니다.
이 경우 Linux 커널은 `ListenOverflows` 카운터를 증가시킨다는 사실을 확인했습니다. 

**ListenOverflows 지표 확인**

WAS 서버에 SSH 접속하여 `netstat` 명령어로 `ListenOverflows` 지표를 확인했습니다:

```
ListenOverflows = 0
```

**Accept Queue나 SYN Queue가 가득 차서 연결이 거부된 적이 없다는 것을 지표로 확인했습니다.**

-> **가설 1 기각**: OS 레벨 큐 문제가 아님

### 가설 2 검증: Tomcat maxConnections 포화 여부

### 가설

만약 **Tomcat의 maxConnections 한도에 도달했다면**, Tomcat은 더 이상 새로운 연결을 `accept()`하지 않습니다.

이 경우:
- 새로운 연결 요청은 Accept Queue에 쌓이다가 타임아웃
- 클라이언트는 SYN-ACK를 받지 못해 **SYN Retransmit** 발생
- 기존 연결도 서버 과부하로 인해 응답 지연 → **Segment Retransmit** 발생
- 결국 **TCP Timeout**으로 연결 파기

### 검증 방법

Prometheus + Grafana로 Tomcat 연결 관련 지표를 확인했습니다.

1) Tomcat 활성 연결 수
<img width="957" height="234" alt="스크린샷 2026-01-12 오후 7 21 35" src="https://github.com/user-attachments/assets/602f8d1d-e040-4a2d-9362-38c7a9c713dd" />

- 활성 연결 수: **8,192개** (기본값 상한 도달)
- KeepAlive 연결 수: **8,192개**(K6의 기본 연결)

Tomcat의 `maxConnections` 기본값은 **8,192**입니다. 이 값에 정확히 도달한 것을 확인했습니다.

2) SYN Retransmits (신규 연결 재시도)
<img width="725" height="608" alt="스크린샷 2026-01-12 오후 7 48 44" src="https://github.com/user-attachments/assets/b5882194-f580-45ee-ba7f-bbb3027ff707" />

최대 **200 packets/s** 발생했음을 확인했습니다. 
이는 클라이언트가 연결 요청(SYN)을 보냈으나 서버로부터 SYN-ACK를 받지 못해 재전송했음을 의미합니다. 

**결과**
maxConnections가 포화되어 Tomcat이 `accept()`를 호출하지 않으므로, Accept Queue에서 대기 중인 연결이 처리되지 않고 있다는 것을 알 수 있습니다.

3) Segment Retransmits (데이터 패킷 재전송)
<img width="725" height="632" alt="스크린샷 2026-01-12 오후 7 48 54" src="https://github.com/user-attachments/assets/eda2ee84-b4f2-441e-afb4-492586ad8510" />

최대 **200 packets/s** 발생했음을 확인했습니다. 
이는 이미 연결된 상태에서 데이터 패킷이 유실되어 재전송되었음을 의미합니다. 

**결과**
8,192개 연결이 유지되고 있으나, 서버가 과부하 상태로 데이터를 제때 처리하지 못해 TCP 레이어에서 패킷 유실로 처리했음을 확인했습니다. 

3) TCP Timeout
<img width="725" height="745" alt="스크린샷 2026-01-12 오후 7 50 22" src="https://github.com/user-attachments/assets/d76818f3-0490-4843-8fb5-f41418aaaf37" />

**결과**
결과적으로 빈번한 재전송 시도가 결국 TCP Timeout으로 이어졌습니다. 
클라이언트와 서버 모두 "더 이상 기다릴 수 없다"고 판단하여 연결을 파기하여 에러가 발생했음을 최종적으로 확인했습니다.

### 원인 확정

**maxConnections(기본값 8,192) 포화로 인한 연결 지연 및 유실**
```
VUser 10,000 동시 접속
    ↓
maxConnections 8,192 도달 (포화)
    ↓
신규 연결 요청 처리 불가 → SYN Retransmits 발생
    ↓
기존 연결도 서버 과부하로 응답 지연 → Segment Retransmits 발생
    ↓
재전송 한계 초과 → TCP Timeout → 연결 파기
    ↓
Dial I/O Timeout, connection reset by peer 에러 발생
```

## 해결

### 행동

Tomcat의 `maxConnections` 값을 기본값 8,192에서 10,000으로 상향 조정했습니다.

```yaml
server:
  tomcat:
    max-connections: 10000
```

### 결과

<img width="468" height="105" alt="스크린샷 2026-01-12 오후 8 22 00" src="https://github.com/user-attachments/assets/e98741be-f6e8-4d40-8e4c-0f9354c91099" />

<img width="965" height="235" alt="스크린샷 2026-01-12 오후 8 23 00" src="https://github.com/user-attachments/assets/193c85d1-7e13-4765-a8bc-962895b7daab" />

| 지표 | 변경 전 | 변경 후 |
|------|--------|--------|
| 실패율 | 8.96% | 0.01% |
| 최대 활성 연결 수 | 8,192 | 9,723 |
| TCP Errors | 다수 발생 | 거의 없음 |

### 참고: 모니터링 지표 끊김 현상
변경 후에도 활성 연결 수 그래프가 중간중간 끊기는 현상이 관찰되었습니다. 
이는 WAS가 10,000개의 연결을 처리하느라 과부하 상태가 되어, 
Prometheus의 메트릭 스크래핑 요청(`/actuator/prometheus`)조차 
제때 처리하지 못했기 때문으로 추정됩니다.

## 운영환경에서의 가용성에 대한 고민

### 고민
우선 처음 서버의 한계가 어디인지를 확인해보기 위한 피크 테스트였고 처음 보는 연결과 관련된 에러가 터져서 이 문제를 해결하긴 했지만 과연 운영환경에서는 maxConnection을 높여서 해결하는게 맞는가라는 고민이 생겼습니다.

### 문제점 발견: 성능 급격히 악화
<img width="719" height="211" alt="스크린샷 2026-01-12 오후 8 37 49" src="https://github.com/user-attachments/assets/5bc74d54-af0e-42d0-bff6-943fac47dab5" />

<img width="719" height="211" alt="스크린샷 2026-01-12 오후 8 39 00" src="https://github.com/user-attachments/assets/f4832040-cff8-4d0d-9bdd-c828cf7cef86" />

| 지표 | maxConnections 8,192 | maxConnections 10,000 | 변화 |
|------|---------------------|----------------------|------|
| p95 응답 시간 | 4.25초 | **26.97초** | **6.35배 악화** |
| 실패율 | 8.96% | 0.01% | 개선 |

maxConnections를 상향하여 실패율은 낮아졌지만, **전체적인 성능과 처리량이 크게 저하**된 모습을 확인할 수 있습니다.
**실패율은 낮아졌지만, 성공한 요청들의 응답 시간이 6.35배나 느려졌습니다.**

### Netflix의 Fail-Fast 전략

서버의 가용성에 대한 자료를 검색한 결과, Netflix 기술 블로그에서 서버가 감당할 수 없는 수준의 요청은 **즉시 거절(Fail-Fast)**하는 것이 전체 시스템 가용성 측면에서 더 우수하다는 내용을 확인했습니다.

| 전략 | 동작 | 결과 |
|------|------|------|
| maxConnections 상향 | 10,000명 모두 연결 시도 | 모두에게 느린 응답 (수 초~수십 초) |
| Fail-Fast | 2,000명 연결, 8,000명 즉시 거절 | 2,000명에게 빠른 응답 (0.1초), 나머지는 다른 서버로 재시도 가능 |

### Fail-Fast 구현 방안

Netflix의 Fail-Fast 전략을 적용하기 위해 다음과 같은 구현 방안을 검토했습니다:

**1. Tomcat 레벨: maxConnections 적정 값 유지**
```yaml
server:
  tomcat:
    max-connections: 4096  # 기본값보다 작게 유지
    accept-count: 10      # Accept Queue 크기 제한
```

**2. Load Balancer: 헬스체크 기반 분산**
- ALB/NLB에서 서버 상태를 모니터링
- 과부하 서버로의 신규 요청 차단
- 여유 있는 서버로 트래픽 분산

**3. Circuit Breaker: 장애 전파 방지**
- Resilience4j 등을 활용한 서킷 브레이커 패턴 적용
- 특정 서버 장애 시 빠르게 다른 서버로 전환

### 결론
피크 테스트에서 maxConnections 튜닝으로 실패율을 낮추는 것은 가능하지만,실제 운영 환경에서는 적절한 연결 제한과 Load Balancer를 통한 분산이 전체 시스템 가용성 확보에 더 효과적이라는 것을 알게 되었습니다.

