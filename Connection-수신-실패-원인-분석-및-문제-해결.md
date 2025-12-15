## 들어가며

피크 테스트 중 발생한 `connection refused` 에러의 원인을 분석하고, TCP Accept Queue 구조를 학습하여 문제를 해결한 과정을 정리하고자 합니다.


## 문제 정의

**테스트 환경**
- 테스트 서버: EC2 m7i-flex.xlarge (4 Core / 16GB RAM)
- 서버 구성: WAS, MySQL, Redis 단일 인스턴스 구성
- 부하 테스트 도구: k6
- 모니터링 도구: Grafana, Prometheus, node_exporter, mysqld_exporter

**테스트 시나리오**
- VUser 2100명으로 피크 테스트 시나리오(주문 생성 → 주문서 조회 → 결제 승인 → 주문 상세 조회)를 5분간 실행

**테스트 결과**

<img width="452" height="125" alt="스크린샷 2025-12-15 오후 2 27 15" src="https://github.com/user-attachments/assets/0bc13976-138a-4b6d-90f0-7c6f1f81c085" />

- 전체 요청 중 **67.86%가 실패**
- 실패 로그 분석 결과, `connection refused` 에러 발생

**모니터링 지표 확인**

이전 [dial i/o timeout 문제](https://github.com/develup-psy/musinsa_server/wiki/Dial-I-O-Timeout-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)와 달리, 이번에는 연결 관련 지표가 크지 않았습니다.

<img width="349.5" height="190.5" alt="스크린샷 2025-11-28 오후 3 16 18" src="https://github.com/user-attachments/assets/64693ca5-8e9d-4354-afc2-5485d8e86169" />

- http_req_blocked (max): 337.27ms → 크지 않음
- http_req_connecting (max): 334.85ms → 크지 않음
- CPU 사용률: 여유로움
- Memory 사용률: 여유로움
- Disk I/O: 병목 없음

연결 대기 시간이 길지 않은데 67%나 실패했다는 것은, **요청이 대기하지 않고 즉시 거부**되고 있음을 이전에 dial i/o timeout 문제를 해결하기 위해 TCP/IP 연결 구조를 공부했던 개념과 연결하여 의심해볼 수 있었습니다. 

---

## 원인 탐색

### 이전 학습 내용 활용

이전에 dial i/o timeout 문제를 해결하면서 TCP 연결 수립 과정을 학습했습니다. 

그때 검토했던 시나리오를 다시 살펴보았습니다.

| 시나리오 | 예상 동작 | 특징 |
|----------|----------|------|
| Accept Queue가 가득 찬 경우 | 클라이언트에 즉시 RST 패킷 전송 | **즉시 거부** |
| SYN Queue가 가득 참 | SYN 단계에서 즉시 거부 | **즉시 거부** |

이번 증상은 정확히 "즉시 거부" 패턴과 일치했습니다.

### dial i/o timeout vs Connection Refused 비교

| 구분 | dial i/o timeout (이전) | connection refused (이번) |
|------|-------------------------|---------------------------|
| VUser | 180명 | 2100명 |
| http_req_blocked | 19,000ms (19초) | 337ms |
| http_req_connecting | 19,020ms (19초) | 334ms |
| 원인 | maxConnections 한도 도달 → Selector 등록 지연 | Accept Queue 가득 참 → 커널이 즉시 거부 |
| 특징 | 오래 대기 후 실패 | 즉시 실패 |

### 가설 수립

모니터링 지표와 연결해서 생각해보면, 이번에는 **Accept Queue가 가득 차서 OS 커널이 즉시 연결을 거부**한 것으로 추정됩니다.

Accept Queue(완료 연결 큐)가 가득 찼고, 이후에 도착하는 클라이언트의 연결 요청(SYN 패킷)을 서버 OS 커널이 거부했기 때문에 발생한 것입니다.

즉, 서버 애플리케이션이 큐에 쌓인 완료된 연결을 `accept()` 시스템 호출을 이용해 가져가는 속도보다, 클라이언트의 연결 요청이 완료되어 큐에 쌓이는 속도가 더 빨랐던 것입니다.

### Connection Refused 발생 시나리오
<img width="585.3" height="429.3" alt="스크린샷 2025-12-15 오후 2 32 47" src="https://github.com/user-attachments/assets/3bccf216-250c-4197-822c-34d928a6e567" />



정확한 순서는 다음과 같습니다.

1. **클라이언트**: `SYN` 패킷 전송
2. **서버 (OS 커널)**: `SYN`을 받음. Accept Queue가 꽉 찼는지 확인
3. **서버 (OS 커널)**: 큐가 꽉 찼다면, 3-Way Handshake를 진행하는 대신 즉시 `RST` (Reset) 패킷을 클라이언트에게 전송
4. **클라이언트**: `RST`를 받고 연결 시도를 즉시 중단하며 `Connection refused` 에러 출력

결론적으로, `Connection refused`가 발생할 때는 연결이 `ESTABLISHED` 상태가 되지 않으며, Accept Queue에도 들어가지 않았다고 판단했습니다. 

왜냐하면 OS 커널 수준에서 요청을 즉시 거부하기 때문입니다.

---

## WAS측 설정 및 OS 커널 튜닝

### Accept Queue 크기 결정 방식

Accept Queue의 크기는 다음 두 값 중 **작은 값**으로 결정됩니다.

```
Accept Queue Size = min(somaxconn, backlog)
```

| 설정 | 설명 | 기본값 |
|------|------|--------|
| `somaxconn` | OS 커널 설정. 시스템 전체에서 최대로 허용할 수 있는 대기열 크기 | 128 (Linux 5.4 이전), 4096 (Linux 5.4 이후) |
| `backlog` (accept-count) | 애플리케이션 설정. Tomcat의 경우 `accept-count` | 100 (Spring Boot 내장 Tomcat 기본값) |

즉, 아무리 애플리케이션에서 `accept-count`를 높게 설정해도, OS의 `somaxconn`이 낮으면 그 값으로 제한됩니다.

(참고: [TCP SYN Queue and Accept Queue Overflow Explained](https://www.alibabacloud.com/blog/tcp-syn-queue-and-accept-queue-overflow-explained_599203))

### Tomcat 튜닝

```yaml
server:
  tomcat:
    accept-count: 4096
```

### OS 커널 튜닝

```bash
# Accept Queue 최대 크기
net.core.somaxconn = 4096          # 기본값: 128

# SYN Queue 최대 크기
net.ipv4.tcp_max_syn_backlog = 65535   # 기본값: 1024
```

적용 방법:

```bash
# 즉시 적용 (재부팅 시 초기화)
sudo sysctl -w net.core.somaxconn=4096
sudo sysctl -w net.ipv4.tcp_max_syn_backlog=65535

# 영구 적용 (/etc/sysctl.conf에 추가 후)
sudo sysctl -p
```

---

## 결과

### 튜닝 전 상황

| 지표 | 수치 |
|------|------|
| 전체 실패율 | 67.86% |
| 실패 원인 | connection refused |
| http_req_blocked (max) | 337.27ms |
| http_req_connecting (max) | 334.85ms |

Accept Queue가 가득 차서 OS 커널이 대부분의 연결 요청을 즉시 거부한 상태였습니다.

### 튜닝 후 결과

| 지표 | 튜닝 전 | 튜닝 후 | 개선율 |
|------|---------|---------|--------|
| 전체 실패율 | 67.86% | **0.01%** | **99.98% 감소** |

connection refused 에러가 거의 완전히 해소되었습니다.

### Latency는 미충족 -> 개선 필요

<img width="620" height="77" alt="스크린샷 2025-12-01 오후 1 22 46 (1)" src="https://github.com/user-attachments/assets/fa24d068-b99f-41dd-b4d1-fa5b6a7797e8" />

튜닝 후 실패율은 0.01%로 크게 개선되었지만, **http_req_duration (p95)가 6.13s**로 나타났습니다. 

모든 요청을 수신하는데는 성공하긴 했지만 응답 시간은 목표한 Latency에 턱없이 부족하다는 것을 확인할 수 있었습니다. 

이는 추가적인 모니터링을 통해 문제를 해결해야 하는 부분입니다. 

---

## 결론

1. `connection refused`는 **Accept Queue가 가득 차서 OS 커널이 즉시 연결을 거부**하여 발생한 것이 맞았습니다.
2. Accept Queue 크기는 `min(somaxconn, accept-count)`로 결정되므로, **애플리케이션 설정과 OS 커널 설정을 함께 튜닝**해야 한다는 것을 알았습니다.
3. `dial i/o timeout`과 `connection refused`는 같은 TCP 연결 문제지만, 발생 지점과 증상이 다르다는 것을 학습했습니다. 
   - dial i/o timeout: 연결 후 Selector 등록 대기 → 오래 대기 후 실패
   - connection refused: Accept Queue 초과 → 즉시 실패
4. 부하 테스트 시 `http_req_blocked`와 `http_req_connecting` 지표의 **절대값과 패턴**을 함께 분석해야 정확한 병목 지점을 정확히 파악할 수 있음을 알게 되었습니다. 

---

## Reference

- [syn_backlog와 somaxconn 파라미터](https://brunch.co.kr/@alden/6)
- [리눅스 서버의 TCP 네트워크 성능을 결정짓는 커널 파라미터 이야기 - 1편](https://meetup.nhncloud.com/posts/53)
- [Tomcat Configuration Reference - HTTP Connector](https://tomcat.apache.org/tomcat-9.0-doc/config/http.html)
- [TCP SYN Queue and Accept Queue Overflow Explained](https://www.alibabacloud.com/blog/tcp-syn-queue-and-accept-queue-overflow-explained_599203)
- [dial i/o timeout 원인 분석 및 문제 해결](https://github.com/develup-psy/musinsa_server/wiki/Dial-I-O-Timeout-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
