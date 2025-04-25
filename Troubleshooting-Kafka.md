## 📌 문제 요약
- **문제 제목** : Kafka Consumer 처리 성능 향상을 위한 파티션 및 멀티스레드 전략 개선 
- **발생일자** : 2025-04-25  
- **관련 모듈/서비스** : PointService, Kafka Consumer
- **우선순위** : 중간  

---

## 🧩 문제 상황 상세
- **현상 요약** : 송금 이벤트를 Kafka를 통해 처리하는 시스템에서 **데이터 정합성**을 유지하면서도 **처리 성능을 향상**시키는 방법에 대한 고민 발생

- **재현 방법** :  
  1. 기본 설정(concurrency = 1)으로 Kafka Consumer 단일 스레드 처리    
  2. 이후 파티션 수 증가 및 메시지 키 지정(key = senderUserId) 방식으로 분산 처리 테스트 진행
  3. Prometheus + Grafana로 TPS(초당 처리량) 시각화     

- **에러 메시지 / 로그 예시** :
  오류 자체는 없지만, TPS가 낮아 성능 병목 발생

---

## 🔍 원인 분석
- **원인 추정 과정** :
  - 초기 설정(concurrency = 1)은 순차적 처리에는 안전하지만, 병렬성이 떨어져 TPS가 낮음  
  - Kafka가 기본적으로 같은 key는 같은 partition에 넣는다는 점에 착안  
  - 메시지의 key를 잘 설정하면 정합성과 병렬성 모두 달성 가능  

- **최종 원인** : 
  - Consumer 병렬 처리를 위한 파티셔닝 전략 미적용  
  - Kafka key 설정을 생략한 단일 Consumer 구조   

---

## 🛠 해결 방법
- **✅ 해결 1: Consumer 단일 스레드로 제한** :
- **적용 내용**:  
  - Kafka Listener의 `concurrency` 값을 `1`로 설정하여 단일 스레드 처리  
  - Kafka의 파티션 단위 순서 보장 기능을 활용하여 정합성 확보  

- **결과**:  
  - Race condition 없이 안전한 처리 가능  
  - 단점: 처리량(TPS)이 낮고 성능 병목 발생
![image](https://github.com/user-attachments/assets/35d02f27-cd8b-4824-a770-b7bf2e17c48c)
  
---

- **✅ 해결 2: 파티션 기반 멀티 Consumer 처리** :  
- **적용 내용**:  
  - Kafka 메시지 전송 시 key를 `senderUserId`로 명시  
  - 같은 유저 ID는 동일 파티션 → 순서 보장  
  - 다른 유저 ID는 서로 다른 파티션 → 병렬 처리 가능

- **결과**:  
  - 같은 유저의 메시지는 순차 처리 (정합성 유지)
  - 서로 다른 유저는 병렬 처리되어 TPS 상승
  - 각각의 리스너 인스턴스(TPS)가 낮아 졌지만 병렬성을 높여서 전체적인 TPS가 향상했다.
![image](https://github.com/user-attachments/assets/85e7f2c7-3c05-489f-a7f0-507ff68370e5)


## 🧪 후속 조치 및 검증
- 단일 Consumer → 병렬 Consumer 구성 전환 테스트 완료  
- Prometheus + Grafana 기반 TPS 시각화 검증 완료  
- **예방 방안 / 개선 작업** : 향후 추가 파티션 확장을 고려한 설계 유지 

---

## 🗂 관련 커밋 / PR
- PR: [Feat/#5 point service](https://github.com/TimeBank-Sparta/TimeBank/pull/11)  
- 커밋: `ce17f5f - Feat : kafka 도입으로 대규모트래픽 및 비동기 수신`

---

## 🧠 회고 (선택)
- Kafka의 **key 기반 파티셔닝**을 잘 활용하면, **정합성과 처리량 향상**을 동시에 달성 가능하다는 점을 체감
- 병렬성을 높이는 전략은 단순히 스레드를 늘리는 것이 아니라, **Kafka의 파티션 구조에 맞춘 설계**가 필요함을 확인함
