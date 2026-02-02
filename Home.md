## Wiki 소개
안녕하세요. E-Commerce 프로젝트의 주문/결제/인증을 맡은 박성용입니다. 
단순 기능 구현을 넘어 성능 병목과 장애 상황을 적극적으로 해결하고 개선한 경험들을 Wiki에 상세히 기록했습니다.

## 성능 개선
- [재고 차감 응답 시간 개선(비관적 락 → 분산락 → Lua Script)](url)
- [외부 PG사 호출 I/O 병목 해결 (가상 스레드 + 커넥션 풀)](url)
- [Transactional Outbox 패턴을 활용한 결제 서비스의 데이터 일관성 및 안정성 확보](url)
- [주문 상품 조회 응답시간 단축을 위한 다단계 캐싱 구조 적용](url)
- [Spring Security 필터 체인 분석 및 불필요한 처리 제거](https://github.com/develup-psy/musinsa_server/wiki/Spring-Security-%EB%B3%91%EB%AA%A9-%EB%B0%8F-%EC%98%A4%EB%B2%84%ED%97%A4%EB%93%9C-%ED%95%B4%EA%B2%B0)

## 트러블 슈팅
- [피크 테스트 중 TCP 커넥션 유실 문제 분석 및 해결](https://github.com/develup-psy/musinsa_server/wiki/%ED%94%BC%ED%81%AC-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A4%91-TCP-%EC%BB%A4%EB%84%A5%EC%85%98-%EC%9C%A0%EC%8B%A4-%EB%AC%B8%EC%A0%9C-%EB%B6%84%EC%84%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0)
- [Rate Limiting 도입을 통한 외부 API 호출 안정화](url)
- [HikariCP 커넥션 고갈 문제 해결](https://github.com/develup-psy/musinsa_server/wiki/HikariCP-%EC%BB%A4%EB%84%A5%EC%85%98-%EA%B3%A0%EA%B0%88-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)

## 장애 극복 및 보안 강화
- [분산 WAS 환경의 회복탄력성을 위한 Fail Fast 및 Failover 자동화](url)
- [서킷 브레이커 도입으로 시스템 장애 전파 문제 해결](url)
- [SAST와 ASPM을 활용한 계층별 보안 강화 전략](url)
- [데이터베이스 고가용성을 위한 Master-Slave 자동 Failover 구현](url)

## 기타
- [부하 테스트 목표 설정 및 상황에 맞는 EC2 인스턴스 선택 과정](https://github.com/develup-psy/musinsa_server/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%AA%A9%ED%91%9C-%EC%84%A4%EC%A0%95-%EB%B0%8F-%EC%83%81%ED%99%A9%EC%97%90-%EB%A7%9E%EB%8A%94-EC2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%84%A0%ED%83%9D)

## 이론 정리
- [스레드 덤프 분석으로 성능 병목 찾기](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84-%EB%B6%84%EC%84%9D%EC%9C%BC%EB%A1%9C-%EC%84%B1%EB%8A%A5-%EB%B3%91%EB%AA%A9-%EC%B0%BE%EA%B8%B0)
- [TCP IP 연결 구조와 톰캣(Tomcat)의 동작 방식에 대한 모든 것](https://github.com/develup-psy/musinsa_server/wiki/TCP-IP-%EC%97%B0%EA%B2%B0-%EA%B5%AC%EC%A1%B0%EC%99%80-%ED%86%B0%EC%BA%A3(Tomcat)%EC%9D%98-%EB%8F%99%EC%9E%91-%EB%B0%A9%EC%8B%9D%EC%97%90-%EB%8C%80%ED%95%9C-%EB%AA%A8%EB%93%A0-%EA%B2%83)