## Wiki 소개
안녕하세요. E-Commerce 프로젝트의 주문/결제/인증을 맡은 박성용입니다. 
단순 기능 구현을 넘어 성능 병목과 장애 상황을 적극적으로 해결하고 개선한 경험들을 Wiki에 상세히 기록했습니다.

## 🔥 성능 개선
- [재고 차감 응답시간 20배 개선 (비관적 락 → 분산락 → Lua Script)](url)
- [외부 PG사 호출 I/O 병목 해결 (가상 스레드 + 커넥션 풀)](url)
- [결제 실패 시 데이터 정합성 보장을 위한 아웃박스 패턴 도입](url)
- [주문 상품 조회 응답시간 단축을 위한 다단계 캐싱 구조 적용](url)
- [Spring Security 필터 체인 분석 및 불필요한 처리 제거](url)

## 트러블 슈팅
- [TCP 커넥션 지연 원인 분석 및 해결(Dial I/O Timeout 문제)](https://github.com/develup-psy/musinsa_server/wiki/Dial-I-O-Timeout-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
- [TCP 커넥션 거절 원인 분석 및 해결(Connection Refused 문제)](https://github.com/develup-psy/musinsa_server/wiki/Connection-%EC%88%98%EC%8B%A0-%EC%8B%A4%ED%8C%A8-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
- [HikariCP 커넥션 고갈 문제 해결](https://github.com/develup-psy/musinsa_server/wiki/HikariCP-%EC%BB%A4%EB%84%A5%EC%85%98-%EA%B3%A0%EA%B0%88-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)

## 기타
- [부하 테스트 목표 설정 및 상황에 맞는 EC2 인스턴스 선택 과정](https://github.com/develup-psy/musinsa_server/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%AA%A9%ED%91%9C-%EC%84%A4%EC%A0%95-%EB%B0%8F-%EC%83%81%ED%99%A9%EC%97%90-%EB%A7%9E%EB%8A%94-EC2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%84%A0%ED%83%9D)


## 이론 정리
- [스레드 덤프 분석으로 성능 병목 찾기](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84-%EB%B6%84%EC%84%9D%EC%9C%BC%EB%A1%9C-%EC%84%B1%EB%8A%A5-%EB%B3%91%EB%AA%A9-%EC%B0%BE%EA%B8%B0)
- [TCP IP 연결 구조와 톰캣(Tomcat)의 동작 방식에 대한 모든 것](https://github.com/develup-psy/musinsa_server/wiki/TCP-IP-%EC%97%B0%EA%B2%B0-%EA%B5%AC%EC%A1%B0%EC%99%80-%ED%86%B0%EC%BA%A3(Tomcat)%EC%9D%98-%EB%8F%99%EC%9E%91-%EB%B0%A9%EC%8B%9D%EC%97%90-%EB%8C%80%ED%95%9C-%EB%AA%A8%EB%93%A0-%EA%B2%83)