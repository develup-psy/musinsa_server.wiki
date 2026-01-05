## 들어가며

동시 요청자 2100명 부하 테스트 중 발생한[connection refused 문제](https://github.com/develup-psy/musinsa_server/wiki/Connection-%EC%88%98%EC%8B%A0-%EC%8B%A4%ED%8C%A8-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)를 해결한 후에도 응답 시간이 목표치를 초과하는 문제가 있었습니다. 

서버 자체의 처리 속도가 느린 원인을 분석하고, HikariCP와 MySQL 서버 간의 연결 설정을 최적화하여 문제를 해결한 과정을 정리하고자 합니다.


## 문제 정의

**테스트 환경**
- 테스트 서버: EC2 m7i-flex.xlarge (4 Core / 16GB RAM)
- 서버 구성: WAS, MySQL, Redis 단일 인스턴스 구성
- 부하 테스트 도구: k6
- 모니터링 도구: Grafana, Prometheus, Mysqld Exporter, Node Exporter

**테스트 시나리오**
- VUser 2100명으로 피크 테스트 시나리오(주문 생성 → 주문서 조회 → 결제 승인 → 주문 상세 조회)를 5분간 실행

**모니터링 지표 확인**

이전 `connection refused` 문제 해결 후, TCP 연결 관련 지표는 정상이었습니다.


<img width="618" height="213" alt="스크린샷 2025-12-01 오후 1 34 03" src="https://github.com/user-attachments/assets/18c760ae-4194-465a-b311-57ad8d956f3a" />

<img width="618" height="213" alt="스크린샷 2025-12-01 오후 1 29 58" src="https://github.com/user-attachments/assets/b3fefa91-6490-43c1-bbd9-411f59fbdcfc" />

<img width="618" height="207" alt="스크린샷 2025-12-01 오후 1 26 57" src="https://github.com/user-attachments/assets/3144ef36-16a6-4cf4-91ec-2df016df0a91" />

<img width="618" height="207" alt="스크린샷 2025-12-01 오후 1 26 35" src="https://github.com/user-attachments/assets/f4909bf0-6268-4719-95ea-bbb45ac389d6" />

| 지표 | p95 | 판단 |
|------|-----|------|
| http_req_blocked | 0.02ms | 정상 (연결 대기 없음) |
| http_req_connecting | 0.00ms | 정상 (TCP 연결 즉시 수립) |
| http_req_sending | 0.04ms | 정상 (데이터 전송 빠름) |
| http_req_receiving | 9.79ms | 정상 (응답 수신 빠름) |
| **http_req_waiting** | **6.13s** | **비정상 (TTFB 매우 느림)** |

***문제의 서버 응답 지표***
<img width="618" height="213" alt="스크린샷 2025-12-01 오후 1 28 37" src="https://github.com/user-attachments/assets/6ea8e8f4-4b26-4419-bab1-64b1de024637" />

`http_req_waiting` (TTFB, Time To First Byte)이 p95 기준 6.13초로, **서버 자체의 응답 생성 시간이 병목**임을 파악했습니다.

---

## 단일 구조에서 3-Tier 아키텍처로 변경

### 기존 테스트 환경의 한계

이전 테스트 환경은 WAS, MySQL, Redis가 모두 하나의 EC2에 포함된 구조였기 때문에, 정확한 성능 병목 지점을 파악하기 어려웠습니다.


### 3-Tier 아키텍처로 변경

<img width="499" height="165" alt="스크린샷 2025-12-15 오후 4 46 20" src="https://github.com/user-attachments/assets/7db5d502-b1f3-4649-9b63-e7a014e511c3" />


명확한 테스트 환경 구축을 위해 3-Tier 구조로 분리했습니다.


### 구조 변경 후 결과

<img width="747" height="208" alt="스크린샷 2025-12-02 오전 10 38 36 (1)" src="https://github.com/user-attachments/assets/582078ea-ddbe-40e4-a37f-0a63ccb50c36" />

| 지표 | 단일 구조 | 3-Tier 구조 | 변화 |
|------|----------|-------------|------|
| http_req_duration (p95) | 6.13s | 1.54s | **74.9% 감소** |
| RPS (avg) | - | 1,000+ RPS | 목표치 달성 |

구조 변경만으로 p95가 목표 Latency(1.5s)에 근접하게 되었습니다.

### 새로운 문제: 높은 CPU 사용률

그러나 리소스 사용률이 과도하게 높았습니다.

<img width="502.6" height="310" alt="스크린샷 2025-12-02 오전 10 40 56" src="https://github.com/user-attachments/assets/b476e7a7-3818-4880-8e3e-acc29042504e" />

<img width="502.6" height="310" alt="스크린샷 2025-12-03 오전 10 57 02" src="https://github.com/user-attachments/assets/968ee22e-88b3-44c6-9840-449c6926a511" />


| 서버 | CPU 사용률 | 상태 |
|------|-----------|------|
| WAS (Spring Boot) | 97.9% | 위험 |
| DB (MySQL) | 76.3% | 경고 |

---

## 스케일 아웃/업이 정답일까?

### 무조건 인프라 확장?

현재 WAS와 DB의 리소스가 부족할 수 있습니다. 그러나 무작정 인프라를 늘리기보다는 다음 순서가 올바르다고 판단했습니다.

1. **현재 리소스가 무엇에 가장 많이 사용되는지 파악**
2. **현재 인스턴스에서 최적화 수행**
3. **그래도 개선되지 않으면 인프라 확장**

### HikariCP Connection Pool 지표 확인

HikariCP 메트릭을 확인한 결과, 커넥션 풀에 심각한 병목이 있었습니다.


<img width="572.5" height="172.5" alt="스크린샷 2025-12-01 오후 1 51 09 (1)" src="https://github.com/user-attachments/assets/57182067-f43d-4e22-a527-6578ea72dfb7" />

<img width="572.5" height="117" alt="스크린샷 2025-12-01 오후 1 51 48 (1)" src="https://github.com/user-attachments/assets/f6d30365-4c20-4980-bb6f-dec953f0616e" />

| 지표 | 수치 | 의미 |
|------|------|------|
| Active Connections | 10개 | 현재 사용 중인 커넥션 |
| Pending Requests | 187개 | 커넥션 대기 중인 요청 |
| Connection Acquire Time (avg) | 25ms | 커넥션 획득까지 걸린 시간 |
| Connection Acquire Time (peak) | **500ms 이상** | 비정상적으로 긴 대기 |
| Connection Usage Time (avg) | 30ms | 실제 쿼리 실행 시간 |

**핵심 문제**: Active가 10개뿐인데 Pending이 187개라는 것은, **커넥션 풀이 제대로 동작하지 않고 있음**을 의미합니다.

## 원인 탐색: 스레드 덤프 분석

### 스레드 덤프 수집

왜 커넥션 풀이 제대로 동작하지 않는지 파악하기 위해 스레드 덤프를 분석했습니다.

(스레드 덤프에 대한 학습 내용은 [스레드 덤프 분석 정리](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84-%EB%B6%84%EC%84%9D%EC%9C%BC%EB%A1%9C-%EC%84%B1%EB%8A%A5-%EB%B3%91%EB%AA%A9-%EC%B0%BE%EA%B8%B0)을 참고)

### 분석 결과

<img width="636.5" height="336" alt="스크린샷 2025-12-03 오후 5 26 31 (1)" src="https://github.com/user-attachments/assets/84de4b1e-114e-4b7e-911b-0add9e037b5b" />

| 스레드 상태 | 개수 | 설명 |
|------------|------|------|
| TIMED_WAITING | 153개 | 시간 제한 대기 중 |
| → HikariCP 커넥션 대기 | 135개 | **커넥션 풀에서 대기 중** |

<img width="839" height="38" alt="스크린샷 2025-12-05 오후 3 14 31 (1)" src="https://github.com/user-attachments/assets/e6c9dc9d-6941-4cdd-bedc-f058535afeaa" />

135개의 스레드가 HikariCP 연결 풀에서 사용 가능한 커넥션 객체를 가져오는 데 병목이 있음을 확인했습니다.

## 첫 번째 시나리오: HikariCP Pool Size의 문제

### 설정 변경

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 200  # 기존 10 → 200
```

### 결과: 여전히 Active가 50개

<img width="789" height="294.5" alt="스크린샷 2025-12-01 오후 3 41 48" src="https://github.com/user-attachments/assets/d204e789-debb-445e-989d-04c90f4ac1a4" />


Pool Size를 200으로 늘렸지만, **Active 커넥션이 50개까지만 사용**되는 것을 확인했습니다.

| 지표 | 수치 |
|------|------|
| maximum-pool-size | 200 |
| Active Connections | **50개 (최대)** |

왜 200개 중 50개밖에 Active 상태가 되지 않는 것일까?

---

## 원인 분석: MySQL 서버 연결 구조

### HikariCP와 MySQL의 연결 방식

이전에 TCP/IP 구조와 Tomcat 구조를 분석했던 경험을 바탕으로, **MySQL 서버도 서버이므로 동일한 TCP 연결 제한이 적용**된다는 것을 떠올렸습니다.

```
[Spring WAS]                    [MySQL Server]
┌─────────────┐                ┌─────────────────────┐
│  HikariCP   │ ──TCP/IP──→    │  Connection Handler │
│  Pool       │                │  max_connections    │
└─────────────┘                └─────────────────────┘
```

### 두번째 시나리오: MySQL max_connections의 부족

Tomcat의 max_connections와 동일한 역할을 MySQL의 max_connections가 한다는 것을 알게 되고 두번째로 의심한 것은 MySQL max_connections이 50개로 제한되어 있어서 문제라고 가설을 내렸습니다. 

```sql
SHOW VARIABLES LIKE 'max_connections';
-- 결과: 151
```

그런데 실제로 확인해본 결과 MySQL의 `max_connections`는 151개였습니다. 

즉 저의 가설은 또 실패를 하게 되었습니다. 

만약 `max_connections`가 병목이라면, Active 커넥션이 최소 151개까지는 올라가야 합니다. 그러나 실제로는 50개에서 멈췄으므로, **max_connections 문제가 아니라는 것을 알게되었습니다.**.

---

## 세번째 시나리오: Stale Connection 문제

원인을 찾기 위해 HikariCP 관련 국내외 블로그와 공식 문서를 확인했습니다. 

특히 다음 자료들이 문제를 이해하는 데 큰 도움이 되었습니다:

- [HikariCP keepaliveTime과 MySQL wait_timeout 관계](https://westlife0615.tistory.com/991)
- [HikariCP를 이해하면 풀 사이즈 설정이 보인다](https://myvelop.tistory.com/250)
- [HikariCP GitHub Issues #1156 - Pool seems to be handing out dead connections](https://github.com/brettwooldridge/HikariCP/issues/1156)

학습한 주요 내용은 [HikariCP와 MySQL keepalive 학습내용](https://github.com/develup-psy/musinsa_server/wiki/HikariCP%EC%99%80-MySQL-keepalive-%ED%95%99%EC%8A%B5%EB%82%B4%EC%9A%A9-%EC%A0%95%EB%A6%AC)에 정리해 두었습니다. 

저는 위 개념들을 학습한 후, 다음과 같은 가설을 세웠습니다:

> HikariCP가 "사용 가능하다"고 생각하는 커넥션이 실제로는 죽어있는 상태(Stale Connection)가 아닐까?

**Stale Connection 발생 추정 시나리오:**

<img width="704.6" height="352.6" alt="스크린샷 2025-12-15 오후 5 46 32" src="https://github.com/user-attachments/assets/a3ee447f-36bd-4fff-8dcd-b1f0f8177696" />

1. HikariCP가 MySQL에 TCP 연결을 생성
2. 시간이 지나면서 일부 연결이 네트워크 이슈 또는 MySQL 측에서 먼저 종료
3. `tcp_keepalive_time`이 2시간이므로, OS 커널이 연결이 죽었는지 확인하는 데 2시간 소요
4. HikariCP 입장에서는 해당 커넥션이 "살아있다"고 생각함 (실제로는 죽어있음)
5. Stale Connection에 쿼리를 보내면 응답이 없거나 실패
6. 결과적으로 "실제로 동작하는" 커넥션 수가 줄어들어 다른 스레드들이 대기

**이것이 Active가 50개에서 멈춘 이유라고 추정했습니다.** maximum-pool-size가 200이지만, 실제로 동작하는 커넥션은 50개뿐이고 나머지는 Stale 상태로 점유만 하고 있는 것입니다.

### MySQL 서버 OS 커널 설정 확인

| 설정 | 값 | 문제점 |
|------|-----|--------|
| tcp_keepalive_time | 7200초 (2시간) | 죽은 연결을 2시간 동안 감지 못함 |
| tcp_fin_timeout | 60초 | 연결 종료 후 60초 대기로 새 연결 생성 지연 |
| tcp_max_tw_buckets | 65536 | TIME_WAIT 소켓 누적 시 연결 거부 가능 |

그래서 저는 MySQL 서버 OS 커널 설정을 확인한 결과 tcp_keepalive_time이 비정상적으로 길다는 것을 확인했고 해당 설정이 주된 문제라고 판단했습니다.

## 해결: HikariCP와 MySQL 간 타이밍 동기화

<img width="704.6" height="142" alt="스크린샷 2025-12-15 오후 5 50 15" src="https://github.com/user-attachments/assets/9261bf99-2f2c-4896-904b-8fe1df9d3cc2" />


### MySQL 서버 OS 커널 튜닝

```bash
# TCP Keepalive 시간 단축 (2시간 → 5분)
net.ipv4.tcp_keepalive_time = 300
```

우선 기존 2시간에서 5분으로 줄여서, 네트워크 문제로 끊어진 연결을 빠르게 감지하도록 설정해주었습니다. 

### HikariCP 커넥션 생명주기 튜닝

그리고 학습한 내용을 바탕으로, HikariCP의 커넥션 생명주기가 MySQL의 연결 타임아웃보다 **짧아야** 한다는 것을 알게 되었습니다.

```
HikariCP keepalive-time < HikariCP max-lifetime < MySQL wait-timeout < tcp_keepalive_time
```

이렇게 설정해야 하는 이유:
- **HikariCP가 MySQL보다 먼저 커넥션을 갱신/폐기**: MySQL이 먼저 연결을 끊어버리면 HikariCP는 "죽은 커넥션"을 들고 있게 됨
- **keepalive로 연결 상태를 주기적으로 확인**: Idle Connection이 죽었는지 미리 확인하여 Stale Connection 방지
- **OS 레벨에서도 빠르게 죽은 연결 감지**: tcp_keepalive_time을 줄여서 네트워크 문제로 죽은 연결을 빠르게 감지


### MySQL 서버 설정

따라서 우선 MySQL의 연결 타임아웃과 추가적으로 max-connections 및 backlog 설정을 다음과 같이 했습니다. 

```yaml
# docker-compose.yml
command:
  - --character-set-server=utf8mb4
  - --collation-server=utf8mb4_unicode_ci
  - --max-connections=300
  - --back-log=1024
  - --thread-cache-size=100
  - --wait-timeout=300        # 5분
  - --interactive-timeout=300 # 5분
```

| 설정 | 값 | 설정 이유 |
|------|-----|------|
| max-connections | 300 | HikariCP pool size(200)보다 충분히 크게 |
| back-log | 1024 | Accept Queue 크기 증가 |
| thread-cache-size | 100 | 스레드 재사용으로 연결 생성 비용 감소 |
| wait-timeout | 300초 (5분) | HikariCP max-lifetime(4.5분)보다 길게 |
| interactive-timeout | 300초 (5분) | 대화형 연결도 동일하게 적용 |

### HikariCP 설정

그 다음으로 HikariCP의 커넥션 생명주기를 MySQL wait-timeout보다 짧게 설정해주는 것과 추가적인 설정들을 포함했습니다. 

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 200
      minimum-idle: 50
      
      connection-timeout: 20000   # 20초 (커넥션 획득 대기 최대 시간)
      max-lifetime: 270000        # 4.5분 (MySQL wait-timeout보다 짧게)
      keepalive-time: 240000      # 4분 (주기적으로 연결 상태 확인)
```

| 설정 | 값 | 설정 이유 |
|------|-----|------|
| maximum-pool-size | 200 | 충분한 커넥션 확보 |
| minimum-idle | 50 | 최소 유휴 커넥션 유지 |
| connection-timeout | 20초 | 커넥션 획득 대기 시간 제한 |
| **max-lifetime** | **4.5분** | **MySQL wait-timeout(5분)보다 짧게 설정하여 HikariCP가 먼저 커넥션 폐기** |
| **keepalive-time** | **4분** | **max-lifetime보다 짧게 설정하여 주기적으로 연결 상태 확인** |

### 타이밍 관계 정리

```
HikariCP keepalive-time (4분) < HikariCP max-lifetime (4.5분) < MySQL wait-timeout (5분) < tcp_keepalive_time (5분)
```

- **4분마다**: HikariCP가 Idle Connection에 ping(SELECT 1)을 보내 연결 상태 확인
- **4.5분 후**: HikariCP가 커넥션을 폐기하고 새로 생성 (MySQL이 끊기 전에 먼저 정리)
- **5분 후**: MySQL이 유휴 연결 종료 (HikariCP가 먼저 처리하므로 이 시점까지 도달하지 않음)

---

## 결과

### HikariCP Connection Pool 지표 개선

<img width="920" height="162" alt="스크린샷 2025-12-04 오후 2 16 30 (1)" src="https://github.com/user-attachments/assets/6b51bd91-2a55-4e7b-91f1-66298c57c6cc" />

| 지표 | 튜닝 전 | 튜닝 후 |
|------|---------|---------|
| Active Connections (min) | - | 129 |
| Active Connections (max) | 50 | 192 |
| Active Connections (avg) | 10 | **164** |

커넥션 풀이 정상적으로 동작하여 Active 커넥션이 크게 증가했습니다.

### MySQL Connections 지표 개선

<img width="617.3" height="200" alt="스크린샷 2025-12-04 오후 2 27 05 (2)" src="https://github.com/user-attachments/assets/5107e2b4-7a22-4738-be7a-9f741dc3f1c5" />

| 지표 | 튜닝 전 | 튜닝 후 |
|------|---------|---------|
| Connections | 51 | 133 ~ 197 |
| Max Used Connections | 51 | 133 ~ 197 |
| Max Connections | 151 | 300 |

MySQL 서버에서도 실제 연결 수가 크게 증가했습니다.

### 성능 지표 개선

<img width="719.5" height="231.5" alt="스크린샷 2025-12-06 오후 6 45 19" src="https://github.com/user-attachments/assets/7747b413-3f8e-4fb7-b59f-475fed3db31c" />



Stale Connection 문제가 해결되면서 커넥션 풀 병목이 사라졌고, 전체적인 응답 시간(p95)이 2.12배(1.54s -> 726.15ms)개선되었습니다.

### Timed Waiting 스레드 개선

<img width="523.5" height="387.5" alt="스크린샷 2025-12-04 오후 2 45 49" src="https://github.com/user-attachments/assets/3c2d119e-ba9d-427f-85f3-aee43dac3881" />

그리고 기존에 TIMED_WAITING 상태였던 135개의 스레드가 RUNNABLE로 바뀐 모습도 확인할 수 있었습니다.

---

## 결론

1. **http_req_waiting (TTFB)** 지표로 서버 자체의 처리 속도 병목을 파악할 수 있었습니다.
2. **무작정 인프라 확장보다 현재 리소스 사용 분석이 우선**이라는 것을 알게 되었습니다. HikariCP 메트릭과 스레드 덤프 분석으로 실제 병목 지점을 찾는 경험을 할 수 있었습니다. 
3. **Stale Connection 문제**는 HikariCP Pool Size만 늘린다고 해결되지 않는다는 것을 알게 되었습니다. MySQL과의 타이밍 동기화가 필요하다는 것을 알게되었습니다. 
4. **핵심 원칙!!**: `HikariCP keepalive-time < HikariCP max-lifetime < MySQL wait-timeout`
5. MySQL 서버도 일반 서버와 마찬가지로 **OS 커널 레벨의 TCP 설정**이 성능에 영향을 미친다는 것을 알게 되었습니다.

---

## Reference

- [HikariCP keepaliveTime과 MySQL wait_timeout 관계 - westlife0615](https://westlife0615.tistory.com/991)
- [HikariCP를 이해하면 풀 사이즈 설정이 보인다 - myvelop](https://myvelop.tistory.com/250)
- [HikariCP GitHub Issues #1156 - Pool seems to be handing out dead connections](https://github.com/brettwooldridge/HikariCP/issues/1156)
- [MySQL Connection Pool 관리 - cheese10yun](https://cheese10yun.github.io/mysql-connection-pool-timeout/)
- [Spring - hikariCP 옵션 정리 및 권장 설정 - backtony](https://backtony.tistory.com/58)
- [HikariCP 설정하기 - velog/tco0427](https://velog.io/@tco0427/HikariCP-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)
- [HikariCP Dead lock에서 벗어나기 - 우아한형제들 기술블로그](https://techblog.woowahan.com/2664/)
- [HikariCP GitHub - Configuration](https://github.com/brettwooldridge/HikariCP#configuration-knobs-baby)
- [MySQL 8.0 Reference Manual - Server System Variables](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html)
- [connection refused 원인 분석 및 문제 해결](./connection-refused-troubleshooting.md)