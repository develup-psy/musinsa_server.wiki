## 들어가며
부하 테스트 중 발생한 dial: i/o timeout 에러의 원인을 분석하고, Tomcat의 TCP 연결 처리 구조를 학습하여 문제를 해결한 과정을 정리하고합니다. 

## 문제 정의

**테스트 환경**
- 테스트 서버: EC2 m7i-flex.xlarge (4 Core / 16GB RAM)
- 서버 구성: WAS, MySQL, Redis 단일 인스턴스 구성
- 부하 테스트 도구: k6
- 모니터링 도구: Grafana, Prometheus, node_exporter, mysqld_exporter

**테스트 시나리오**
- VUser 180명으로 폴링 시나리오(주문 생성 → 주문서 조회 → 결제 승인 → 주문 상세 조회)를 5분간 실행

**테스트 결과**
- 전체 요청 중 10.18%가 실패
- 실패 로그 분석 결과, 대부분 dial: i/o timeout 에러 발생

**모니터링 지표 확인**

WAS와 DB가 같은 EC2 내부에 있으므로 가장 문제가 있을 것이라고 판단한 CPU 사용률과 Disk IO 사용률 지표를 확인했습니다.

- CPU 사용률: 정상 범위 -> 병목 아님
<img width="317.5" height="127" alt="스크린샷 2025-11-27 오후 8 32 42 (1)" src="https://github.com/user-attachments/assets/5fbb4b36-5ef2-4f7f-b07d-37f415cde5ab" />

- Disk I/O 사용률: 정상 범위 -> 병목 아님
<img width="331.5" height="226.5" alt="스크린샷 2025-11-27 오후 8 36 21" src="https://github.com/user-attachments/assets/75181ec5-5d5c-4d77-9fcf-9439da7a2ce4" />

- http_req_connecting (max): 19.02s -> 비정상
<img width="284" height="209" alt="스크린샷 2025-11-27 오후 8 50 05 (1)" src="https://github.com/user-attachments/assets/94962df3-93cc-4bd5-9404-cf39e8cf27a8" />

- http_req_blocked (max): 19.02s -> 비정상
<img width="284" height="132" alt="스크린샷 2025-11-27 오후 8 48 56 (1)" src="https://github.com/user-attachments/assets/6632b011-2c7e-42cc-9d5c-2a4fa10533eb" />

모니터링 결과 CPU와 Disk I/O는 정상이었으나, http_req_connecting과 http_req_blocked가 19초까지 치솟는 현상을 확인했습니다. 

이는 서버 리소스 문제가 아닌 TCP 연결 수립 단계에서 병목이 발생하고 있음을 확인할 수 있었습니다. 

## 초기 원인 추정

연결 수립 단계에서 제가 의심한 부분은 다음과 같습니다. 

1. **클라이언트(K6) 측 소켓 풀 지연인가?**

    우선 K6의 소켓 풀이 부족하여 연결 지연이 발생했을 가능성을 검토했습니다. 그러나 다음 근거로 서버 측 문제라고 판단했습니다. 
    - K6의 기본 설정은 충분한 동시 연결을 지원함
    - 동일한 K6 설정으로 다른 서버 테스트 시 문제가 발생하지 않음
    - http_req_connecting 지표가 19초인 것은 서버가 TCP 연결을 수락하지 못하고 있음을 의미함

2. **애플리케이션 로직 문제인가?**
    - 비즈니스 로직 수행 시간은 정상 범위
    - 트랜잭션 처리 및 락 동작 확인 결과 이상 없음

결론적으로, 소스 코드나 리소스 문제가 아닌 TCP 연결 수립 단계에서 문제가 있다고 확신했습니다. 

## 원인 탐색
클라이언트와 서버 간의 TCP 연결 구조에 대해 전혀 모르고 있었기 때문에, 연결 구조 전반을 학습했습니다. 

(상세 내용은 [TCP/IP 연결 구조와 톰캣의 구조 정리](https://github.com/develup-psy/musinsa_server/wiki/TCP-IP-%EC%97%B0%EA%B2%B0-%EA%B5%AC%EC%A1%B0%EC%99%80-%ED%86%B0%EC%BA%A3(Tomcat)%EC%9D%98-%EB%8F%99%EC%9E%91-%EB%B0%A9%EC%8B%9D%EC%97%90-%EB%8C%80%ED%95%9C-%EB%AA%A8%EB%93%A0-%EA%B2%83)을 참고해 주세요)

### TCP 연결 수립 과정 분석
TCP 3-Way Handshake 과정에서 커널은 두 개의 큐를 사용합니다. 

1. SYN Queue: 클라이언트로부터 SYN 패킷을 수신하면 여기에 저장
2. Accept Queue: 3-Way Handshake가 완료된 연결이 저장되며, Tomcat의 Acceptor가 가져감

이 구조에서 여러 시나리오를 검토했습니다. 

### 시나리오별 검토

1. Accept Queue가 가득 찬 경우
- 예상 동작: 클라이언트에 즉시 RST 패킷 전송
- dial i/o timeout 발생 가능성: 낮음 (즉시 연결 거부)

2. SYN Queue가 가득 참
- SYN 단계에서 즉시 거부
- 낮음 (즉시 연결 거부)

두 시나리오 모두 "즉시 거부"가 발생하므로, 19초간 대기 후 timeout이 발생하는 현상과는 맞지 않았습니다. 

따라서 커널 레벨의 큐 문제는 아니라고 판단했습니다. 

### Tomcat NIO Connector 구조 분석

커널 레벨 위의 Tomcat 내부 구조를 추가로 분석했습니다. 

<img width="554" height="386" alt="스크린샷 2025-12-15 오후 1 40 52" src="https://github.com/user-attachments/assets/e7c90b6e-7f29-430c-b9c1-52c0052e4154" />


여기서 핵심적인 발견이 있었습니다. 
Selector가 동시에 관리할 수 있는 최대 TCP 소켓 연결 수는 maxConnections 설정에 의해 제한된다는 것입니다.

이 한도에 도달하면:
- Selector는 더 이상 새 연결을 처리하지 않음
- Accept Queue에서 연결이 수락되어도 Selector 등록 대기 상태로 지연됨
- 결과적으로 클라이언트는 연결이 수립되지 않은 상태로 대기하다가 timeout 발생

### 가설 수립

Tomcat의 maxConnections 기본값은 8192인 상황에서 180 VUser가 폴링 시나리오(4개 API 순차 호출)를 실행하면, 동시 연결이 급격히 누적되었다고 판단했습니다. 

특히 응답 지연이 발생하면 연결이 해제되지 않고 쌓이면서 8192개 한도에 도달했을 가능성이 높다고 판단했습니다. 

정리하자면 다음과 같습니다. 

<img width="554" height="477" alt="스크린샷 2025-12-15 오후 1 40 42" src="https://github.com/user-attachments/assets/ff1463de-e672-4243-a8cd-8405810a9418" />


1. SYN Queue와 Accept Queue는 여유가 있음. 
2. 그러나 maxConnections가 8192로 제한되어 있어 Selector가 더 이상 새 연결을 등록하지 못함.
3. Accept Queue에서 수락된 연결들이 Selector 등록을 대기하며 지연됨. 
4. 클라이언트 입장에서는 TCP 연결이 수립되지 않은 상태로 계속 대기
5. 결국 timeout 임계값에 도달하여 dial: i/o timeout 발생

maxConnections를 10000으로 늘린 후, Selector가 더 많은 연결을 동시에 관리할 수 있게 되어 연결 지연 문제가 해결될 것이라고 판단했습니다.


### Tomcat 튜닝
Tomcat의 maxConnections 값을 기본값 8192에서 10000으로 상향 조정했습니다. 

```
server:
  tomcat:
    max-connections: 10000
```

## 결과

### 튜닝 전 상황

<img width="284" height="209" alt="스크린샷 2025-11-27 오후 8 50 05 (1)" src="https://github.com/user-attachments/assets/28cffd5a-b325-4738-8ce7-52ddae73f87f" />

| 지표 | 수치 | 문제점 |
|------|------|--------|
| 주문 생성 API 실패율 | 25.03% | dial i/o timeout 대량 발생 |
| 결제 승인 API 실패율 | 0.25% | 일부 연결 실패 |
| http_req_blocked (max) | 19,000ms | 커넥션 획득 불가 상태 |
| http_req_connecting (max) | 19,020ms | TCP 연결 수립 불가 |

서버가 TCP 연결을 수락할 수 없는 상태였으며, 리소스 부족이 아닌 **커넥션 레벨 병목**이 원인이었습니다.

### 튜닝 후 결과
<img width="346" height="203" alt="스크린샷 2025-11-28 오후 2 59 59" src="https://github.com/user-attachments/assets/d054e00d-76e2-4c9e-8713-62a8e7de2ea0" />

| 지표 | 튜닝 전 | 튜닝 후 | 개선율 |
|------|---------|---------|--------|
| http_req_blocked (max) | 19,000ms | 401ms | **97.9% 감소** |
| http_req_blocked (p95) | - | 0.02ms | 사실상 0 |
| 주문 생성 API 실패율 | 25.03% | 0% | **완전 해소** |
| 결제 승인 API 실패율 | 0.25% | 0% | **완전 해소** |

### 응답 시간 정상화

<img width="343" height="39.25" alt="스크린샷 2025-11-28 오후 3 03 50" src="https://github.com/user-attachments/assets/2536de91-1178-46ed-8551-8ec8f63553d8" />

| 지표 | 수치 |
|------|------|
| http_req_duration (mean) | 65ms |
| http_req_duration (median) | 39ms |
| http_req_duration (p90) | 155ms |
| http_req_duration (p95) | 200ms |

이전에 커넥션 대기로 인해 1~3초 이상 튀던 구간이 **정상적인 API 성능으로 완전히 회복**되었습니다. 

### 처리량 정상화
<img width="346" height="272" alt="스크린샷 2025-11-28 오후 3 04 23" src="https://github.com/user-attachments/assets/a09539ba-d584-492c-b316-542f980b25fa" />


| 지표 | 수치 |
|------|------|
| Requests per Second (avg) | 1.1K RPS |
| Requests per Second (max) | 2.09K RPS |

이전에는 backlog 문제로 처리량이 안정적으로 올라가지 못했으나, **180 VUser 부하에서도 처리량이 정상적으로 증가**하는 것을 확인했습니다. 

## 아쉬운 부분: 

## 결론

1. `dial: i/o timeout`은 서버 리소스 부족이 아닌 **Tomcat의 maxConnections 한도 도달**이 원인이 맞았습니다. 
2. CPU, Memory, Disk I/O가 정상이어도 **TCP 연결 레벨에서 병목**이 발생할 수 있다는 것을 알게되었습니다. 
3. 부하 테스트 시 `http_req_connecting`, `http_req_blocked` 지표를 함께 모니터링하여 연결 수립 단계의 병목을 조기에 감지해야 한다는 것을 이번에 확실하게 알게 되었습니다. 

## Reference
- [Tomcat Configuration Reference - HTTP Connector](https://tomcat.apache.org/tomcat-9.0-doc/config/http.html)
- [톰캣(Tomcat)의 구조와 동작 방식](https://mangkyu.tistory.com/422)