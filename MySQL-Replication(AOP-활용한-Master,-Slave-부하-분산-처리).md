## 📌 개요
- ERP 시스템은 데이터 정합성이 매우 중요하므로 Replication(데이터 복제) 및 백업 처리를 도입함.
- Docker를 활용하여 Master-Slave 구조로 MySQL Replication을 설정하여 데이터 안정성을 확보하고, 장애 발생 시 신속한 복구가 가능하도록 설계함.

---

## ❓ 왜 Replication을 사용했는가?
#### ✅ 1. 데이터 정합성 및 안정성 확보
- ERP 시스템에서는 데이터 무결성 및 정확성 유지가 필수적
- Replication을 통해 데이터가 지속적으로 동기화되도록 설정하여 장애 발생 시에도 안전한 복구 가능

#### ✅ 2. 읽기 부하 분산 (성능 최적화)
- Master DB에서 쓰기(INSERT, UPDATE, DELETE) 연산 수행
- Slave DB에서 읽기(SELECT) 연산 수행하여 쿼리 성능 최적화

#### ✅ 3. 장애 대응 및 백업 시스템 구축
- Master DB 장애 발생 시, Slave를 새로운 Master로 승격(Failover)하여 서비스 지속 가능
- Slave를 활용하여 백업을 수행 → Master에 직접 영향을 주지 않으면서 데이터 보호 가능

#### ✅ 4. Docker 기반의 손쉬운 배포 및 관리
- Docker를 활용하여 MySQL Master-Slave 환경을 컨테이너로 구축
- 쉽게 배포 및 관리 가능하며, 환경 구성이 단순해짐

## 📌 최종 정리
- ✅ ERP 데이터 정합성을 유지하기 위해 MySQL Replication을 도입
- ✅ 읽기 부하를 Slave로 분산하여 성능 최적화
- ✅ Master DB 장애 발생 시, Slave를 승격하여 서비스 연속성 보장
- ✅ Docker를 활용하여 손쉽게 Master-Slave 구조를 구축 및 관리 가능

🔥 이러한 구조를 통해 ERP 시스템의 데이터 무결성을 유지하고, 장애 대응력을 강화할 수 있도록 설계함! 🚀

## Docker 활용
![3  Docker DB 레플리케이션 모습](https://github.com/user-attachments/assets/2ff82f1d-8c5a-444a-b746-0499849c64ca)

## GET 요청은 Slave 로 처리 AOP 로그
![1  GET 요청은 SLAVE DB로 조회 로그](https://github.com/user-attachments/assets/59456691-7859-4231-9b88-024dbf5dacd3)

## POST, PUT, DELETE는 Master 로 처리 AOP 로그
![2  POST, PUT, DELETE 는 Master DB 로그](https://github.com/user-attachments/assets/8413028f-46bc-40ac-b116-8f67ae487870)

 ## AOP 활용한 부하 분산 처리 로직
![image](https://github.com/user-attachments/assets/237fa201-e0b1-44f2-928c-334dd958bb05)
