## Wiki 소개
안녕하세요. E-Commerce 프로젝트의 주문/결제/인증을 맡은 박성용입니다. 
단순 기능 구현을 넘어 성능 병목과 장애 상황을 적극적으로 해결하고 개선한 경험들을 Wiki에 상세히 기록했습니다.

## 성능 개선
- [재고 차감 응답 시간 개선(DB락 → 분산락 → Lua Script)](url)
- [가상스레드 도입을 통한 스레드 점유 문제 해결](url)
- [주문 상품 조회 응답시간 단축을 위한 다단계 캐싱 구조 적용](https://github.com/develup-psy/musinsa_server/wiki/%EB%8B%A4%EB%8B%A8%EA%B3%84-%EC%BA%90%EC%8B%B1-%EA%B5%AC%EC%A1%B0%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)
- [Spring Security 필터 체인 분석 및 불필요한 처리 제거](https://github.com/develup-psy/musinsa_server/wiki/Spring-Security-%EB%B3%91%EB%AA%A9-%EB%B0%8F-%EC%98%A4%EB%B2%84%ED%97%A4%EB%93%9C-%ED%95%B4%EA%B2%B0)

## 트러블 슈팅
- [TCP 커넥션 유실 문제 분석 및 해결](https://github.com/develup-psy/musinsa_server/wiki/%ED%94%BC%ED%81%AC-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A4%91-TCP-%EC%BB%A4%EB%84%A5%EC%85%98-%EC%9C%A0%EC%8B%A4-%EB%AC%B8%EC%A0%9C-%EB%B6%84%EC%84%9D-%EB%B0%8F-%ED%95%B4%EA%B2%B0)
- [분산환경에서의 외부 PG사 장애 전파 문제 해결](url)
- [HikariCP 커넥션 고갈 문제 해결 및 MySQL 서버 튜닝](https://github.com/develup-psy/musinsa_server/wiki/HikariCP-%EC%BB%A4%EB%84%A5%EC%85%98-%EA%B3%A0%EA%B0%88-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)

## 장애 극복
- [서킷 브레이커 도입으로 시스템 장애 전파 문제 해결](url)
- [DB 장애 극복 전략](url)
- [Redis 장애 극복 전략](url)

## 이론 정리
- [스레드 덤프 분석으로 성능 병목 찾기](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84-%EB%B6%84%EC%84%9D%EC%9C%BC%EB%A1%9C-%EC%84%B1%EB%8A%A5-%EB%B3%91%EB%AA%A9-%EC%B0%BE%EA%B8%B0)
- [TCP IP 연결 구조와 톰캣(Tomcat)의 동작 방식에 대한 모든 것](https://github.com/develup-psy/musinsa_server/wiki/TCP-IP-%EC%97%B0%EA%B2%B0-%EA%B5%AC%EC%A1%B0%EC%99%80-%ED%86%B0%EC%BA%A3(Tomcat)%EC%9D%98-%EB%8F%99%EC%9E%91-%EB%B0%A9%EC%8B%9D%EC%97%90-%EB%8C%80%ED%95%9C-%EB%AA%A8%EB%93%A0-%EA%B2%83)