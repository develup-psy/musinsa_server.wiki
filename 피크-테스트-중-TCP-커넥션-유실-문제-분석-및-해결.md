## 들어가며

서버의 한계점을 확인하기 위해 진행한 피크테스트에서 발생한 TCP 커넥션 유실 문제의 원인을 분석하고, 
TCP 연결과 톰캣 NIO 구조를 학습하며 지표를 직접 확인하여 문제를 해결한 과정을 정리하고자 합니다.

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

- `Dial I/O Timeout`: TCP 연결 수립 자체가 타임아웃

<img width="505" height="56" alt="스크린샷 2026-01-12 오후 7 23 11" src="https://github.com/user-attachments/assets/8360597c-a385-4832-affc-628a859ce227" />

- `Request Timeout`: 연결은 됐으나 응답 대기 중 타임아웃

<img width="635" height="71" alt="스크린샷 2026-01-12 오후 7 22 33" src="https://github.com/user-attachments/assets/cff9489d-3838-4e0a-ba89-5aae19ee7939" />

- `connection reset by peer`: 서버가 연결을 강제 종료

이 에러들을 검색해서 확인한 결과 "TCP 연결 수립 단계에서 뭔가 문제가 있다"는 것을 직감하긴 했지만 여러 가능한 원인들을 추정해봤습니다. 

---

## 원인 탐색

### 초기 원인 추정

연결 수립 단계에서 제가 의심한 부분은 다음과 같습니다. 

1. **클라이언트(K6) 측 소켓 풀 지연인가?**
    우선 K6의 소켓 풀이 부족하여 연결 지연이 발생했을 가능성을 검토했습니다. 그러나 다음 근거로 서버 측 문제라고 판단했습니다. 
    - K6의 기본 설정은 충분한 동시 연결을 지원함
    - 동일한 K6 설정으로 다른 서버 테스트 시 문제가 발생하지 않음

2. **애플리케이션 로직 문제인가?**
    - 분산 트레이싱 도구인 Jaeger로 확인한 결과 비즈니스 로직 수행 시간은 정상 범위
    - 트랜잭션 처리 및 락 동작 확인 결과 이상 없음

결론적으로, 클라이언트나 소스코드 문제가 아닌 TCP 연결 수립 단계에서 문제가 있다고 확신했습니다. 

### 연결 수립 단계에서의 문제 추정

클라이언트와 서버 간의 TCP 연결 구조에 대해 전혀 모르고 있었기 때문에, 연결 구조 전반을 학습했습니다. 
그 결과 다음 두가지의 경우로 좁힐 수 있었습니다. 

**1. Accept Queue/SYN Queue가 가득 찬 경우**
- **검증 방법**: OS 레벨 `ListenOverflows` 지표 확인
- **결과**: `ListenOverflows = 0`
- **결론**: Accept Queue나 SYN Queue가 가득 차서 연결이 거부된 것은 아님

**2. 톰캣의 MaxConnections의 수를 넘어간 경우**

- **검증 방법**: Tomcat 연결 관련 지표 및 TCP 레벨 지표 확인

1) Tomcat 활성 연결 수
<img width="957" height="234" alt="스크린샷 2026-01-12 오후 7 21 35" src="https://github.com/user-attachments/assets/602f8d1d-e040-4a2d-9362-38c7a9c713dd" />

- 활성 연결 수: **8,192개** (기본값 상한 도달)
- KeepAlive 연결 수: **8,192개**(K6의 기본 연결)

2) SYN Retransmits (신규 연결 재시도)
<img width="725" height="608" alt="스크린샷 2026-01-12 오후 7 48 44" src="https://github.com/user-attachments/assets/b5882194-f580-45ee-ba7f-bbb3027ff707" />

- 최대 **200 packets/s** 발생
- 의미: 클라이언트가 연결 요청(SYN)을 보냈으나 서버로부터 SYN-ACK를 받지 못해 재전송
- 결과: maxConnections가 포화되어 신규 연결 요청이 처리되지 않는 상태

3) Segment Retransmits (데이터 패킷 재전송)
<img width="725" height="632" alt="스크린샷 2026-01-12 오후 7 48 54" src="https://github.com/user-attachments/assets/eda2ee84-b4f2-441e-afb4-492586ad8510" />

- 최대 **200 packets/s** 발생
- 의미: 이미 연결된 상태에서 데이터 패킷이 유실되어 재전송
- 결과: 8,192개 연결이 유지되고 있으나, 서버가 데이터를 제때 처리하지 못해 TCP 레이어에서 패킷 유실로 판단

3) TCP Timeout
<img width="725" height="745" alt="스크린샷 2026-01-12 오후 7 50 22" src="https://github.com/user-attachments/assets/d76818f3-0490-4843-8fb5-f41418aaaf37" />

- 빈번한 재전송 시도가 결국 TCP Timeout으로 이어짐
- 클라이언트와 서버 모두 "더 이상 기다릴 수 없다"고 판단하여 연결 파기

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
우선 처음 서버의 한계가 어디인지를 확인해보기 위한 피크 테스트였고 처음 보는 연결과 관련된 에러가 터져서 이 문제를 해결하긴 했지만 과연 운영환경에서는 maxConnection을 높여서 해결하는게 맞는가라는 고민을 해보았습니다. 

### 문제점
<img width="719" height="211" alt="스크린샷 2026-01-12 오후 8 37 49" src="https://github.com/user-attachments/assets/5bc74d54-af0e-42d0-bff6-943fac47dab5" />

<img width="719" height="211" alt="스크린샷 2026-01-12 오후 8 39 00" src="https://github.com/user-attachments/assets/f4832040-cff8-4d0d-9bdd-c828cf7cef86" />

maxConnections를 상향하여 실패율은 낮아졌지만 위의 성능 관련 수치를 보면 전체적인 성능과 처리량이 크게 저하된 모습을 확인할 수 있습니다. 
P95 기준 4.25초에서 26.97초로 성능이 6.35배 악화된 모습을 확인할 수 있습니다.

### Netflix의 Fail-Fast 전략

서버의 가용성에 대한 자료를 검색한 결과, Netflix 기술 블로그에서 서버가 감당할 수 없는 수준의 요청은 **즉시 거절(Fail-Fast)**하는 것이 전체 시스템 가용성 측면에서 더 우수하다는 내용을 확인했습니다.

| 전략 | 동작 | 결과 |
|------|------|------|
| maxConnections 상향 | 10,000명 모두 연결 시도 | 모두에게 느린 응답 (수 초~수십 초) |
| Fail-Fast | 2,000명 연결, 8,000명 즉시 거절 | 2,000명에게 빠른 응답 (0.1초), 나머지는 다른 서버로 재시도 가능 |

### 결론
피크 테스트에서 maxConnections 튜닝으로 실패율을 낮추는 것은 가능하지만,실제 운영 환경에서는 적절한 연결 제한과 Load Balancer를 통한 분산이 전체 시스템 가용성 확보에 더 효과적이라는 것을 알게 되었습니다.

