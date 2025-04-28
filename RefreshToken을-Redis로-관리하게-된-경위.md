## 📌 문제 요약
1. RefreshToken을 MySQL과 Redis 중 어디에 저장을 해서 사용할까?
2. MySQL에 저장시 낙관적 락 문제 발생
3. 비관적 락 적용으로 문제해결
4. Jmeter로 테스트 해보니 속도가 매우 더딤
5. 처리속도 개선을 위해 RefreshToken을 Redis에 저장
6. 속도가 약 7.8배 빨라짐

## 🧩 문제 상황 상세와 해결방안 적
1. 회원가입 후 로그인 시도

2. 낙관적 락 문제 발생(ObjectOptimisticLockingFailureException)!
```
2025-04-14 15:33:00 2025-04-14T06:33:00.184Z ERROR 1 --- [user-service] [o-8080-exec-141] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed: org.springframework.orm.ObjectOptimisticLockingFailureException: Row was updated or deleted by another transaction (or unsaved-value mapping was incorrect): [com.timebank.userservice.domain.model.user.User#1]] with root cause
2025-04-14 15:33:00 
2025-04-14 15:33:00 org.hibernate.StaleObjectStateException: Row was updated or deleted by another transaction (or unsaved-value mapping was incorrect): [com.timebank.userservice.domain.model.user.User#1]
```

3. 해결방안으로 RDB 업데이트에 비관적 락(Pessimistic Lock) 적용
findByUsername() 시점에 락을 적용
```
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT u FROM User u WHERE u.username = :username")
Optional<User> findByUsernameWithLock(@Param("username") String username);
```

4. 비관적 락 적용의 문제점
![image (1)](https://github.com/user-attachments/assets/0b7b5e34-d1fd-426b-9730-99fc0dea3c43)
여러 접근을 해도 하나가 기다리게 되니 성능에 큰 문제가 생김

5. RefreshToken을 Redis에 저장하고 관리하기로 결정

6. MySQL에 저장하는 로직 제거

7. 비관적 락 적용 해제 후 테스트 진행
![image (2)](https://github.com/user-attachments/assets/767374e3-f13f-4345-8437-0e011d5dd688)

## 결과
항목 | 첫 번째 결과 | 두 번째 결과 | 차이 / 평가
-- | -- | -- | --
Average | 5250ms | 584ms | 🚨 9배 이상 빠름
Max | 6949ms | 1312ms | 🚨 최대 지연 5배 감소
Throughput | 18.0/sec | 140.6/sec | 🚨 약 7.8배 증가
Std. Dev. | 642ms | 184ms | 🚨 변동성 감소

## 🧠 회고
- Redis를 사용하여 RefreshToken을 적용하는 방향에 대해서 깊은 고민을 할 수 있어서 좋은 경험이었다.
