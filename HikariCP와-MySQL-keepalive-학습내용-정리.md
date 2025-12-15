### 학습한 핵심 개념

**1. MySQL의 wait_timeout**

MySQL은 Idle Connection을 `wait_timeout` 시간만큼만 유지합니다. 기본값은 8시간이며, 이 시간이 경과한 Idle Connection은 MySQL 서버에서 강제로 종료됩니다.

```sql
SHOW VARIABLES LIKE 'wait_timeout';
-- 결과: 28800 (8시간)
```

**2. HikariCP의 keepaliveTime**

HikariCP의 `keepaliveTime`은 Idle Connection에 주기적으로 ping 요청(SELECT 1 또는 JDBC4의 isValid())을 보내 연결을 유지하려는 빈도를 설정하는 옵션입니다. 이 설정은 `wait_timeout`으로 인한 Idle Connection의 강제 종료를 방지하기 위해 사용됩니다.

**3. HikariCP의 maxLifetime**

HikariCP 공식 문서에 따르면, `maxLifetime`은 **데이터베이스나 인프라에서 설정한 연결 제한 시간보다 몇 초 짧게 설정**하는 것이 좋습니다. 이렇게 하면 HikariCP가 MySQL보다 먼저 연결을 갱신/폐기하므로 "죽은 커넥션" 문제를 방지할 수 있습니다.

**4. OS 커널의 tcp_keepalive_time**

`tcp_keepalive_time`은 TCP 연결이 유휴 상태일 때 OS 커널이 연결이 살아있는지 확인하기 위해 keepalive 패킷을 보내는 주기입니다. 기본값이 2시간(7200초)으로 매우 길어서, 네트워크 문제로 연결이 끊어져도 OS 커널이 이를 감지하는 데 최대 2시간이 걸릴 수 있습니다.

### Reference
- [HikariCP keepaliveTime과 MySQL wait_timeout 관계](https://westlife0615.tistory.com/991)
- [HikariCP를 이해하면 풀 사이즈 설정이 보인다](https://myvelop.tistory.com/250)
- [HikariCP GitHub Issues #1156 - Pool seems to be handing out dead connections](https://github.com/brettwooldridge/HikariCP/issues/1156)