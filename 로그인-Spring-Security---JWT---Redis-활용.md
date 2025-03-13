## 🛡️ Spring Security + JWT + Redis 활용한 로그인 기능 정리

### 📓 개요
- 완벽한 보안은 없다고 알고 있지만 그래도 이 번엔 로그인 기능에 좀 더 보안적인 요소를 추가해보고 싶어서 Redis 를 적용해보았음
- 일단 로그인을 할 시 AccessToken(15분) SessionStorage 저장, RefreshToken(7일) Redis에 저장을 하도록 하였음

---

### ✅ JWT(Json Web Token)의 장점
- 토큰 기반 인증 방식으로, 토큰 자체에 사용자 정보가 포함되어 있어 DB 조회 없이 인증 가능
- 서버 확장성이 뛰어남 → 세션을 저장하지 않으므로 여러 서버에서도 인증 유지 가능
### ❌ JWT의 단점 (Redis 없이 사용했을 때의 문제점)
- 토큰이 탈취되면 바로 차단할 방법이 없음
- 리프레시 토큰을 DB에 저장하면 성능 저하 가능

----
❗ 이러한 문제를 해결하기 위해 Redis를 활용!
----

### 📌 Redis를 활용한 JWT 구조
#### 1️⃣ 액세스 토큰 (Access Token)
- 유효기간: 15분
- 서버에서 액세스 토큰과 함께 만료 시간(15분)을 전달하여 동기화 유지 (프론트에서 시간 처리 불필요)
- 저장 방식: 프론트엔드에서 관리 (SessionStorage 활용)
- Redis에서 세션 조회 가능 → 무효화 시 Redis에서 검증하여 차단 가능
- 15분 경과 후 자동 만료 → 만료 시 자동 로그아웃 처리
- "연장 버튼"을 통해 Refresh Token을 이용하여 새로운 Access Token 발급 가능

#### 2️⃣ 리프레시 토큰 (Refresh Token)
- 유효기간: 7일
- 저장 방식: Redis Key-Value 저장
- 액세스 토큰이 만료되면 Redis에서 리프레시 토큰 검증 후 새로운 액세스 토큰 발급

#### 🔥 이렇게 하면?
- ✅ 액세스 토큰이 탈취되더라도 Redis에서 세션을 만료하면 즉시 무효화 가능!
- ✅ DB가 아니라 Redis를 사용하므로 빠른 성능 유지 가능!

---

### 🔹 🚀 Redis를 사용했을 때의 장점
#### ✅ 1. JWT 단점 보완 (토큰 무효화 가능)
- 기본 JWT 방식에서는 서버에서 토큰을 무효화할 방법이 없음
- 하지만, Redis에 토큰을 저장하면 손쉽게 무효화 가능!
- 로그아웃 시 Redis에서 해당 토큰 삭제 → 즉시 무효화
- 블랙리스트 기능을 사용하면 탈취된 토큰도 즉시 차단 가능

#### ✅ 2. 빠른 인증 성능 (DB보다 속도 빠름)
- Redis는 인메모리 데이터베이스이므로 DB(MySQL)에 저장하는 것보다 훨씬 빠름!
- 토큰을 검증할 때 Redis에서 바로 조회하면 성능 최적화 가능

#### ✅ 3. 서버 확장성 증가
- 기본적으로 JWT는 서버 확장성이 높지만, 무효화 문제로 불편
- Redis를 활용하면 토큰 저장 & 관리 기능을 추가하면서도 확장성 유지 가능!

---

### 📌 최종 정리
- ✅ JWT의 단점(무효화 불가능, 보안 문제)을 보완하기 위해 Redis를 사용!
- ✅ Redis는 DB보다 빠르기 때문에 성능 최적화 가능!
- ✅ 토큰을 세션처럼 관리할 수 있어서 JWT의 장점을 유지하면서도 보완 가능!
- ✅ Redis를 활용하면 서버 확장성을 유지하면서도 보안 강화 가능!

### 🔥 결론:
- "JWT + Redis 조합을 활용하여 성능과 보안을 모두 잡을 수 있는 로그인 방식이라고 할 수 있음" 🚀

---

## AccessToken(15분), RefreshToken(7일) 발급
![image](https://github.com/user-attachments/assets/b0e2086c-56ec-4aeb-8385-12774d5f6d9d)
![image](https://github.com/user-attachments/assets/e8962396-f77b-48c0-bd56-0fe67b9bc84f)

## 서버에서 넘어온 로그인 정보 Redux에 저장하여 전역관리
![image](https://github.com/user-attachments/assets/87bc14d7-16d3-4c42-895f-6182df2fe435)

## Redis Insight 를 통해 RefreshToken 조회 및 남은 시간 확인
![image](https://github.com/user-attachments/assets/d1ce4ab0-85b2-49f7-977c-bfe3ca6a0a91)

