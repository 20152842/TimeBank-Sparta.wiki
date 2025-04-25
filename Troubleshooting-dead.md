## 📌 문제 요약
- **문제 제목** : 포인트 송금 시스템의 동시성 이슈 및 데드락 발생 
- **발생일자** : 2025-04-24
- **관련 모듈/서비스** : PointService (포인트 송금 서비스) 
- **우선순위** : 높음

---

## 🧩 문제 상황 상세
- **현상 요약** : 여러 사용자가 동시에 포인트를 송금할 때 데이터 정합성 문제와 데드락이 발생함  

- **재현 방법** :  
  1. 하나의 송신자 계좌에서 수신자 계좌로 50포인트씩 송금 
  2. 총 10개의 쓰레드가 동시에 PointService.transferPoints() 메서드를 호출하여 동시성 테스트 수행

- **에러 메시지 / 로그 예시** :
  ```text
  SQL Error: 1213, SQLState: 40001
  Deadlock found when trying to get lock; try restarting transaction
  ```

---

## 🔍 원인 분석
- **원인 추정 과정** : 
  - JPA를 통한 update 쿼리 시 여러 트랜잭션이 동일 자원(송신자 계좌 row)을 동시에 갱신하려 하며 DB 내부에서 교착 상태 발생
  - 교차 송금 (A→B, B→A) 상황에서 락 획득 순서가 쓰레드마다 달라 데드락 유발 

- **최종 원인** :  
  1. 자원(계좌)에 대한 비일관적인 락 획득 순서
  2. 동시에 동일 계좌를 수정하려는 트랜잭션 충돌

---

## 🛠 해결 방법
**✅ 해결 1 : 비관적 락 (Pessimistic Lock) 도입**
- **적용 내용** 
  - @Transactional 범위 내에서 @Lock(LockModeType.PESSIMISTIC_WRITE)를 사용하여 송신자/수신자 계좌 row에 락 적용
  - 락 순서를 고정해 일관성 있게 자원 접근

![image](https://github.com/user-attachments/assets/b62d324e-66a8-46dc-9db4-1dc648c275e2)


- **결과** :
  - 10개의 쓰레드가 동시에 송금 요청 시에도 모든 송금 정확하게 처리
  - 송신자/수신자 잔고: 각 500 → 0, 0 → 500으로 정확히 계산됨
  - 데드락 발생 없음

---
**✅ 해결 2 : 락 획득 순서 고정 (Lock Ordering)**
- **적용 내용** 
  - 교차 송금(A→B, B→A)이 동시에 발생할 경우에도 데드락을 방지하기 위해 항상 **userId 오름차순**으로 락을 획득하도록 설계
  - 데이터 정합성 확보 및 데드락 방지

![image](https://github.com/user-attachments/assets/531bc4ee-98bb-4eff-a14f-a1ce915128b5)


- **결과** :
  - 송신자/수신자 ID를 오름차순으로 정렬
  - 낮은 ID 계좌부터 순서대로 SELECT ... FOR UPDATE 실행
  - 트랜잭션 내에서 송금 처리 수행

## 🧪 후속 조치 및 검증
- 문제 재현 테스트 완료 (멀티 쓰레드 환경에서도 데드락 없음)  
- 운영/배포 환경에서 정상 작동 확인  

---

## 🗂 관련 커밋 / PR
- PR : [Feat/#5 point service](https://github.com/TimeBank-Sparta/TimeBank/pull/11)  
- 커밋 : `4eafd00 - Feat : point-service 구현, 동시성 문제 발생`
- 커밋 : `f8f516d - Feat : 비관적 락 도입으로 동시성 제어`

---

## 🧠 회고 (선택)
- 단순한 트랜잭션 경계 지정만으로는 동시성 문제를 해결하기 어렵고, 실질적인 락 전략과 자원 접근 순서 설계가 필요하다는 교훈을 얻음
