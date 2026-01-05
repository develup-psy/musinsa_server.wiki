## Wiki 소개
안녕하세요. E-Commerce 프로젝트의 주문/결제/인증을 맡은 박성용입니다. 
단순 기능 구현을 넘어 성능 병목과 장애 상황을 적극적으로 해결하고 개선한 경험들을 Wiki에 상세히 기록했습니다.

## 성능 개선
- [가상 스레드 도입을 통한 외부 PG사 호출 시 I/O Wait 병목 구조 개선](https://github.com/develup-psy/musinsa_server/wiki/%EA%B0%80%EC%83%81-%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8F%84%EC%9E%85%EC%9D%84-%ED%86%B5%ED%95%9C-%EC%99%B8%EB%B6%80-PG%EC%82%AC-%ED%98%B8%EC%B6%9C-I-O-Wait-%EB%B3%91%EB%AA%A9-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%EC%84%A0)
- [결제 사용 경험 향상을 위한 아웃박스 패턴 구조 도입](https://github.com/develup-psy/musinsa_server/wiki/%EA%B2%B0%EC%A0%9C-%EC%82%AC%EC%9A%A9-%EA%B2%BD%ED%97%98-%ED%96%A5%EC%83%81%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%95%84%EC%9B%83%EB%B0%95%EC%8A%A4-%ED%8C%A8%ED%84%B4-%EA%B5%AC%EC%A1%B0-%EB%8F%84%EC%9E%85)
- [멀티 분산락 적용을 통한 성능 개선](https://github.com/develup-psy/musinsa_server/wiki/%EB%A9%80%ED%8B%B0-%EB%B6%84%EC%82%B0%EB%9D%BD-%EC%A0%81%EC%9A%A9%EC%9D%84-%ED%86%B5%ED%95%9C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)
- [다단계 캐싱 조회 구조를 통한 성능 개선](https://github.com/develup-psy/musinsa_server/wiki/%EB%8B%A4%EB%8B%A8%EA%B3%84-%EC%BA%90%EC%8B%B1-%EA%B5%AC%EC%A1%B0%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)
- [JwtParser 인스턴스 재사용으로 ClassLoader Lock 병목 해결](https://github.com/develup-psy/musinsa_server/wiki/JwtParser-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%9E%AC%EC%82%AC%EC%9A%A9%EC%9C%BC%EB%A1%9C-ClassLoader-Lock-%EB%B3%91%EB%AA%A9-%ED%95%B4%EA%B2%B0)
- [RestTemplate 커넥션 풀 적용으로 외부 API 호출 최적화](https://github.com/develup-psy/musinsa_server/wiki/RestTemplate-%EC%BB%A4%EB%84%A5%EC%85%98-%ED%92%80-%EC%A0%81%EC%9A%A9%EC%9C%BC%EB%A1%9C-%EC%99%B8%EB%B6%80-API-%ED%98%B8%EC%B6%9C-%EC%B5%9C%EC%A0%81%ED%99%94)
- [스레드 덤프에서 Spring Security 전체 호출 스택 분석 후 구조 개선(feat ObservationFilterChainDecorator 및 불필요한 Security 필터 비활성화)](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84%EC%97%90%EC%84%9C-Spring-Security-%EC%A0%84%EC%B2%B4-%ED%98%B8%EC%B6%9C-%EC%8A%A4%ED%83%9D-%EB%B6%84%EC%84%9D-%ED%9B%84-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%EC%84%A0(feat-ObservationFilterChainDecorator-%EB%B0%8F-%EB%B6%88%ED%95%84%EC%9A%94%ED%95%9C-Security-%ED%95%84%ED%84%B0-%EB%B9%84%ED%99%9C%EC%84%B1%ED%99%94))

## 트러블 슈팅
- [HikariCP 튜닝 및 MySQL 서버와 커널 튜닝(feat. 좀비 커넥션 FailOver한 경험)](https://github.com/develup-psy/musinsa_server/wiki/HikariCP-%ED%8A%9C%EB%8B%9D-%EB%B0%8F-MySQL-%EC%84%9C%EB%B2%84%EC%99%80-%EC%BB%A4%EB%84%90-%ED%8A%9C%EB%8B%9D(feat.-%EC%A2%80%EB%B9%84-%EC%BB%A4%EB%84%A5%EC%85%98-FailOver-%EA%B2%BD%ED%97%98))
- [Dial I/O Timeout 원인 분석 및 문제 해결 ](https://github.com/develup-psy/musinsa_server/wiki/Dial-I-O-Timeout-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
- [커넥션 수신 실패 원인 분석 및 문제 해결](https://github.com/develup-psy/musinsa_server/wiki/Connection-%EC%88%98%EC%8B%A0-%EC%8B%A4%ED%8C%A8-%EC%9B%90%EC%9D%B8-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)
- [외부 PG사 호출 Rate Limit 구조 개선](url)



## 이론 정리
- [HikariCP와 MySQL keepalive 학습내용 정리](https://github.com/develup-psy/musinsa_server/wiki/HikariCP%EC%99%80-MySQL-keepalive-%ED%95%99%EC%8A%B5%EB%82%B4%EC%9A%A9-%EC%A0%95%EB%A6%AC)
- [스레드 덤프 분석으로 성능 병목 찾기](https://github.com/develup-psy/musinsa_server/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%8D%A4%ED%94%84-%EB%B6%84%EC%84%9D%EC%9C%BC%EB%A1%9C-%EC%84%B1%EB%8A%A5-%EB%B3%91%EB%AA%A9-%EC%B0%BE%EA%B8%B0)
- [TCP IP 연결 구조와 톰캣(Tomcat)의 동작 방식에 대한 모든 것](https://github.com/develup-psy/musinsa_server/wiki/TCP-IP-%EC%97%B0%EA%B2%B0-%EA%B5%AC%EC%A1%B0%EC%99%80-%ED%86%B0%EC%BA%A3(Tomcat)%EC%9D%98-%EB%8F%99%EC%9E%91-%EB%B0%A9%EC%8B%9D%EC%97%90-%EB%8C%80%ED%95%9C-%EB%AA%A8%EB%93%A0-%EA%B2%83)