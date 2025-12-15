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
<img width="635" height="254" alt="스크린샷 2025-11-27 오후 8 32 42 (1)" src="https://github.com/user-attachments/assets/5fbb4b36-5ef2-4f7f-b07d-37f415cde5ab" />

- Disk I/O 사용률: 정상 범위 -> 병목 아님
<img width="663" height="453" alt="스크린샷 2025-11-27 오후 8 36 21" src="https://github.com/user-attachments/assets/75181ec5-5d5c-4d77-9fcf-9439da7a2ce4" />

- http_req_connecting (max): 19.02s -> 비정상
<img width="568" height="418" alt="스크린샷 2025-11-27 오후 8 50 05 (1)" src="https://github.com/user-attachments/assets/94962df3-93cc-4bd5-9404-cf39e8cf27a8" />

- http_req_blocked (max): 19.02s -> 비정상
<img width="568" height="264" alt="스크린샷 2025-11-27 오후 8 48 56 (1)" src="https://github.com/user-attachments/assets/6632b011-2c7e-42cc-9d5c-2a4fa10533eb" />

모니터링 결과 CPU와 Disk I/O는 정상이었으나, http_req_connecting과 http_req_blocked가 19초까지 치솟는 현상을 확인했습니다. 
이는 서버 리소스 문제가 아닌 TCP 연결 수립 단계에서 병목이 발생하고 있음을 확인할 수 있었습니다. 

## 초기 원인 추정

연결 수립 단계에서 제가 의심한 부분은 다음과 같습니다. 

1. 클라이언트(K6) 측 소켓 풀 지연인가?

***
우선 K6의 소켓 풀이 부족하여 연결 지연이 발생했을 가능성을 검토했습니다. 그러나 다음 근거로 서버 측 문제라고 판단했습니다. 
- K6의 기본 설정은 충분한 동시 연결을 지원함
- 동일한 K6 설정으로 다른 서버 테스트 시 문제가 발생하지 않음
- http_req_connecting 지표가 19초인 것은 서버가 TCP 연결을 수락하지 못하고 있음을 의미함

2. 애플리케이션 로직 문제인가?
- 비즈니스 로직 수행 시간은 정상 범위
- 트랜잭션 처리 및 락 동작 확인 결과 이상 없음

결론적으로, 소스 코드나 리소스 문제가 아닌 TCP 연결 수립 단계에서 문제가 있다고 확신했습니다. 

## 원인 탐색
클라이언트와 서버 간의 TCP 연결 구조에 대해 전혀 모르고 있었기 때문에, 연결 구조 전반을 학습했습니다. 
(상세 내용은 [블로그 글](https://example.com/tcp-connection-study)을 참고)

**TCP 연결 수립 과정 분석**
TCP 3-Way Handshake 과정에서 커널은 두 개의 큐를 사용합니다. 

1. SYN Queue: 클라이언트로부터 SYN 패킷을 수신하면 여기에 저장
2. Accept Queue: 3-Way Handshake가 완료된 연결이 저장되며, Tomcat의 Acceptor가 가져감

이 구조에서 여러 시나리오를 검토했습니다. 

**시나리오별 검토**

1. Accept Queue가 가득 찬 경우
- 예상 동작: 클라이언트에 즉시 RST 패킷 전송
- dial i/o timeout 발생 가능성: 낮음 (즉시 연결 거부)

2. SYN Queue가 가득 참
- SYN 단계에서 즉시 거부
- 낮음 (즉시 연결 거부)

두 시나리오 모두 "즉시 거부"가 발생하므로, 19초간 대기 후 timeout이 발생하는 현상과는 맞지 않았습니다. 따라서 커널 레벨의 큐 문제는 아니라고 판단했습니다. 

**Tomcat NIO Connector 구조 분석**
커널 레벨 위의 Tomcat 내부 구조를 추가로 분석했습니다. 

`[커널 영역]
Accept Queue → Acceptor Thread가 accept() 호출로 연결 수락
                    ↓
[사용자 영역 - JVM]
SocketChannel 생성 → Poller 등록 큐에 추가
                    ↓
Poller Thread → Selector에 SocketChannel 등록
                    ↓
Selector → 이벤트 감지 후 Worker Thread에 전달`

여기서 핵심적인 발견이 있었습니다. 
Selector가 동시에 관리할 수 있는 최대 TCP 소켓 연결 수는 maxConnections 설정에 의해 제한된다는 것입니다.

이 한도에 도달하면:
- Selector는 더 이상 새 연결을 처리하지 않음
- Accept Queue에서 연결이 수락되어도 Selector 등록 대기 상태로 지연됨
- 결과적으로 클라이언트는 연결이 수립되지 않은 상태로 대기하다가 timeout 발생

**가설 수립**
Tomcat의 maxConnections 값을 기본값 8192에서 10000으로 상향 조정함.
그리고 maxThreads 값을 200에서 300으로 상향 조정함
`server:
  tomcat:
    max-connections: 10000
    max-threads: 300
`

## 결과