## Wiki 소개
안녕하세요. E-Commerce 프로젝트의 주문/결제/인증을 맡은 박성용입니다. 
단순 기능 구현을 넘어 성능 병목과 장애 상황을 적극적으로 해결하고 개선한 경험들을 Wiki에 상세히 기록했습니다.

## 개선사항
- [이벤트 기반 비동기 처리 및 수동 트랜잭션 제어 구조 도입](https://github.com/develup-psy/musinsa_server/wiki/%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B8%B0%EB%B0%98-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC-%EB%B0%8F-%EC%88%98%EB%8F%99-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%A0%9C%EC%96%B4-%EA%B5%AC%EC%A1%B0-%EB%8F%84%EC%9E%85)
- [아웃박스 패턴 구조 도입](https://github.com/develup-psy/musinsa_server/wiki/%EC%95%84%EC%9B%83%EB%B0%95%EC%8A%A4-%ED%8C%A8%ED%84%B4-%EA%B5%AC%EC%A1%B0-%EB%8F%84%EC%9E%85)
- [멀티 분산락 적용을 통한 성능 개선](https://github.com/develup-psy/musinsa_server/wiki/%EB%A9%80%ED%8B%B0-%EB%B6%84%EC%82%B0%EB%9D%BD-%EC%A0%81%EC%9A%A9%EC%9D%84-%ED%86%B5%ED%95%9C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)
- [HikariCP 튜닝 및 MySQL 서버와 커널 튜닝(feat. 좀비 커넥션 FailOver한 경험)](https://github.com/develup-psy/musinsa_server/wiki/HikariCP-%ED%8A%9C%EB%8B%9D-%EB%B0%8F-MySQL-%EC%84%9C%EB%B2%84%EC%99%80-%EC%BB%A4%EB%84%90-%ED%8A%9C%EB%8B%9D(feat.-%EC%A2%80%EB%B9%84-%EC%BB%A4%EB%84%A5%EC%85%98-FailOver-%EA%B2%BD%ED%97%98))
- [다단계 캐싱 조회 구조를 통한 성능 개선](https://github.com/develup-psy/musinsa_server/wiki/%EB%8B%A4%EB%8B%A8%EA%B3%84-%EC%BA%90%EC%8B%B1-%EA%B5%AC%EC%A1%B0%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)
- [JwtParser 인스턴스 재사용으로 ClassLoader Lock 병목 해결](https://github.com/develup-psy/musinsa_server/wiki/JwtParser-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%9E%AC%EC%82%AC%EC%9A%A9%EC%9C%BC%EB%A1%9C-ClassLoader-Lock-%EB%B3%91%EB%AA%A9-%ED%95%B4%EA%B2%B0)
- [RestTemplate 커넥션 풀 적용으로 외부 API 호출 최적화](https://github.com/develup-psy/musinsa_server/wiki/RestTemplate-%EC%BB%A4%EB%84%A5%EC%85%98-%ED%92%80-%EC%A0%81%EC%9A%A9%EC%9C%BC%EB%A1%9C-%EC%99%B8%EB%B6%80-API-%ED%98%B8%EC%B6%9C-%EC%B5%9C%EC%A0%81%ED%99%94)
- [스레드 덤프에서 Spring Security 전체 호출 스택 분석 후 구조 개선(feat ObservationFilterChainDecorator 및 불필요한 Security 필터 비활성화)](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84%EC%97%90%EC%84%9C-Spring-Security-%EC%A0%84%EC%B2%B4-%ED%98%B8%EC%B6%9C-%EC%8A%A4%ED%83%9D-%EB%B6%84%EC%84%9D-%ED%9B%84-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%EC%84%A0(feat-ObservationFilterChainDecorator-%EB%B0%8F-%EB%B6%88%ED%95%84%EC%9A%94%ED%95%9C-Security-%ED%95%84%ED%84%B0-%EB%B9%84%ED%99%9C%EC%84%B1%ED%99%94))

## 트러블 슈팅
- [Dial I/O Timeout 원인 분석 및 문제 해결 ](https://github.com/develup-psy/musinsa_server/wiki/Dial-I-O-Timeout-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
- [커넥션 수신 실패 원인 분석 및 문제 해결](https://github.com/develup-psy/musinsa_server/wiki/Connection-%EC%88%98%EC%8B%A0-%EC%8B%A4%ED%8C%A8-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
- [부하 분산 환경에서의 Failover 처리](https://github.com/develup-psy/musinsa_server/wiki/%EB%B6%80%ED%95%98%EB%B6%84%EC%82%B0-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C%EC%9D%98-FailOver-%EC%B2%98%EB%A6%AC)


## 기타
- [부하 테스트 목표 설정 및 EC2 인스턴스 벤치마킹](https://github.com/develup-psy/musinsa_server/wiki/%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%AA%A9%ED%91%9C-%EC%84%A4%EC%A0%95-%EB%B0%8F-EC2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%B2%A4%EC%B9%98%EB%A7%88%ED%82%B9)
- [주요 테스트 시나리오 설계 및 테스트 커버리지 90% 이상 신뢰도 있는 코드 개발](https://github.com/develup-psy/musinsa_server/wiki/%EC%A3%BC%EC%9A%94-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-90%25-%EC%9D%B4%EC%83%81-%EC%8B%A0%EB%A2%B0%EB%8F%84-%EC%9E%88%EB%8A%94-%EC%BD%94%EB%93%9C-%EA%B0%9C%EB%B0%9C)
- [진짜 DDD와 OOP를 고려한 MVP 개발](https://github.com/develup-psy/musinsa_server/wiki/%EC%A7%84%EC%A7%9C-DDD%EC%99%80-OOP%EB%A5%BC-%EA%B3%A0%EB%A0%A4%ED%95%9C-MVP-%EA%B0%9C%EB%B0%9C)
- [유지보수성을 고려한 Strategy Factory 패턴을 통한 외부 PG사 호출](https://github.com/develup-psy/musinsa_server/wiki/%EC%9C%A0%EC%A7%80%EB%B3%B4%EC%88%98%EC%84%B1%EC%9D%84-%EA%B3%A0%EB%A0%A4%ED%95%9C-Strategy-Factory-%ED%8C%A8%ED%84%B4%EC%9D%84-%ED%86%B5%ED%95%9C-%EC%99%B8%EB%B6%80-PG%EC%82%AC-%ED%98%B8%EC%B6%9C)
- [모니터링 지표를 통한 스케일 업/아웃 기준 설정](https://github.com/develup-psy/musinsa_server/wiki/%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%A7%80%ED%91%9C%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%8A%A4%EC%BC%80%EC%9D%BC-%EC%97%85-%EC%95%84%EC%9B%83-%EA%B8%B0%EC%A4%80-%EC%84%A4%EC%A0%95)
- [PG사 호출을 가장 마지막에 해야 하는 이유에 대하여(결제 시스템 구축 여정기)](https://github.com/develup-psy/musinsa_server/wiki/PG%EC%82%AC-%ED%98%B8%EC%B6%9C%EC%9D%84-%EA%B0%80%EC%9E%A5-%EB%A7%88%EC%A7%80%EB%A7%89%EC%97%90-%ED%95%B4%EC%95%BC-%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC(%EA%B2%B0%EC%A0%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95-%EC%97%AC%EC%A0%95%EA%B8%B0))

## 이론 정리
- [HikariCP와 MySQL keepalive 학습내용 정리](https://github.com/develup-psy/musinsa_server/wiki/HikariCP%EC%99%80-MySQL-keepalive-%ED%95%99%EC%8A%B5%EB%82%B4%EC%9A%A9-%EC%A0%95%EB%A6%AC)
- [스레드 덤프 분석으로 성능 병목 찾기](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84-%EB%B6%84%EC%84%9D%EC%9C%BC%EB%A1%9C-%EC%84%B1%EB%8A%A5-%EB%B3%91%EB%AA%A9-%EC%B0%BE%EA%B8%B0)
- [TCP IP 연결 구조와 톰캣(Tomcat)의 동작 방식에 대한 모든 것](https://github.com/develup-psy/musinsa_server/wiki/TCP-IP-%EC%97%B0%EA%B2%B0-%EA%B5%AC%EC%A1%B0%EC%99%80-%ED%86%B0%EC%BA%A3(Tomcat)%EC%9D%98-%EB%8F%99%EC%9E%91-%EB%B0%A9%EC%8B%9D%EC%97%90-%EB%8C%80%ED%95%9C-%EB%AA%A8%EB%93%A0-%EA%B2%83)