## 들어가며
부하 테스트 중 발생한 dial: i/o timeout 에러의 원인을 분석하고, Tomcat의 TCP 연결 처리 구조를 학습하여 문제를 해결한 과정을 정리하고합니다. 

## 문제 정의

### 테스트 환경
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

- CPU 사용률
<img width="635" height="254" alt="스크린샷 2025-11-27 오후 8 32 42 (1)" src="https://github.com/user-attachments/assets/5fbb4b36-5ef2-4f7f-b07d-37f415cde5ab" />

- Disk I/O
- http


## 최대 TCP 소켓 연결 수 병목

## 결과