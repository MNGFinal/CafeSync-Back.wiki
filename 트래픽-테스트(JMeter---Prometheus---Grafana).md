## 📌 개요
- 개발이 예상보다 빨리 끝나서 추가적인 성능 개선 방안을 고민하던 중, JMeter + Prometheus + Grafana를 활용하여 성능 저하 구간을 분석하고 최적화하기로 결정함.
- 이를 통해 트래픽이 급증하는 특정 시간대에서의 처리 성능을 개선하고자 함.

---

<html>
<body>
<!--StartFragment--><h2 data-start="189" data-end="239"><strong data-start="192" data-end="237">❓ 왜 JMeter + Prometheus + Grafana를 활용했는가?</strong></h2>

도구 | 역할
-- | --
JMeter | 트래픽 부하 테스트 도구 (다양한 요청을 발생시켜 성능 측정)
Prometheus | 서버에서 트래픽 관련 메트릭 수집 및 분석
Grafana | Prometheus 데이터를 UI 기반으로 시각화하여 직관적 분석 가능


<p data-start="432" data-end="476">👉 <strong data-start="435" data-end="474">이러한 장점 때문에 성능 분석 및 개선을 위해 활용하기로 결정!</strong></p><!--EndFragment-->
</body>
</html>

---

## ⚡ 상황 → 확인 → 개선 과정
### 1️⃣ 상황 (문제점 분석)
- 특정 시간대에 가맹점들이 대량의 발주 신청을 하면 서버가 이를 원활히 처리할 수 있는가?
- 트래픽이 급증할 경우, **서버의 처리량 한계(변곡점)**가 어디인지 확인하고자 함.

<html>
<body>
<!--StartFragment--><h3 data-start="652" data-end="682"><strong data-start="656" data-end="680">2️⃣ 확인 (성능 테스트 결과 분석)</strong></h3>
<p data-start="683" data-end="717"><strong data-start="685" data-end="715">JMeter를 활용하여 단계별 부하 테스트 진행</strong></p>

테스트 조건 | 요청량 증가 방식 | 평균 응답 시간
-- | -- | --
100명 | 초당 10명씩 증가 | 100ms 이하 ✅
300명 | 초당 30명씩 증가 | 100ms 이하 ✅
500명 | 초당 50명씩 증가 | 100ms 이하 ✅
1000명 | 초당 100명씩 증가 | 160ms (변곡점 발생) 🚨


<p data-start="976" data-end="1093">📌 <strong data-start="979" data-end="1034">트래픽이 1000명을 초과할 경우, 평균 응답 시간이 160ms로 증가하며 성능 저하 발생!</strong><br data-start="1034" data-end="1037">
👉 <strong data-start="1040" data-end="1091">한 명당 평균 응답 시간이 100ms 이하로 유지되어야 최적의 성능을 보장할 수 있음</strong></p><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3 data-start="1100" data-end="1127"><strong data-start="1104" data-end="1125">3️⃣ 개선 (성능 최적화 적용)</strong></h3>
<p data-start="1129" data-end="1144">✅ <strong data-start="1131" data-end="1142">기존 문제점:</strong></p>
<ul data-start="1145" data-end="1245">
<li data-start="1145" data-end="1196">대량의 트래픽이 발생해도 <strong data-start="1161" data-end="1188">각 요청을 개별적으로 DB에 저장하는 방식</strong>을 사용함.</li>
<li data-start="1197" data-end="1245"><strong data-start="1199" data-end="1243">즉, 요청마다 <code data-start="1209" data-end="1217">save()</code> 호출이 반복적으로 실행되어 DB 부하 발생</strong></li>
</ul>
<p data-start="1247" data-end="1261">✅ <strong data-start="1249" data-end="1259">개선 방법:</strong></p>
<ul data-start="1262" data-end="1398">
<li data-start="1262" data-end="1295"><strong data-start="1264" data-end="1293">Redis를 활용하여 중복 요청 방지 및 캐싱</strong></li>
<li data-start="1296" data-end="1347"><strong data-start="1298" data-end="1345">단건 <code data-start="1303" data-end="1311">save()</code>가 아닌, <code data-start="1317" data-end="1328">saveAll()</code>을 이용하여 배치 저장 처리</strong></li>
<li data-start="1348" data-end="1398"><strong data-start="1350" data-end="1396">멀티스레드(<code data-start="1358" data-end="1377">CompletableFuture</code>)를 활용하여 비동기 처리 적용</strong></li>
</ul>
<hr data-start="1400" data-end="1403">
<h2 data-start="1405" data-end="1430"><strong data-start="1408" data-end="1428">⚡ 성능 비교 (최적화 전후)</strong></h2>

항목 | 기존 코드 (비최적화) | 개선 코드 (최적화) | 개선 효과
-- | -- | -- | --
Redis 사용 여부 | ❌ 없음 | ✅ Redis 활용 (중복 요청 방지) | 불필요한 DB 호출 제거 → 성능 향상
Order 저장 방식 | save() 반복 호출 | saveAll() 배치 저장 | SQL 실행 횟수 감소 → 성능 향상
OrderDetail 저장 방식 | saveAll() 사용 | saveAll() + 비동기 처리 | 비동기 처리로 병렬 실행 → 속도 향상
멀티스레드 지원 | ❌ 없음 | ✅ CompletableFuture 적용 | DB I/O 대기 시간 단축 → 처리량 증가
전체 성능 개선 | 평균 160ms | 평균 49ms | 🔥 69.38% 성능 향상 🚀


<p data-start="1955" data-end="2013">📌 <strong data-start="1958" data-end="2011">성능 테스트 결과, 평균 응답 시간이 160ms → 49ms로 69.38% 성능 향상됨!</strong></p>
<hr data-start="2015" data-end="2018">
<h2 data-start="2020" data-end="2037"><strong data-start="2023" data-end="2035">📌 최종 정리</strong></h2>
<p data-start="2038" data-end="2227">✅ <strong data-start="2040" data-end="2081">Redis를 활용하여 중복 요청을 방지하고 불필요한 DB 호출 제거</strong><br data-start="2081" data-end="2084">
✅ <strong data-start="2086" data-end="2127"><code data-start="2088" data-end="2099">saveAll()</code>을 활용한 배치 저장으로 SQL 실행 횟수 감소</strong><br data-start="2127" data-end="2130">
✅ <strong data-start="2132" data-end="2182">멀티스레드(<code data-start="2140" data-end="2159">CompletableFuture</code>)를 적용하여 DB I/O 처리량 증가</strong><br data-start="2182" data-end="2185">
✅ <strong data-start="2187" data-end="2225">성능 테스트 결과 평균 응답 시간 <code data-start="2208" data-end="2216">69.38%</code> 단축! 🚀</strong></p>
<p data-start="2229" data-end="2286">🔥 <strong data-start="2232" data-end="2284">이러한 개선을 통해 대량 트래픽 환경에서도 안정적인 성능을 유지할 수 있도록 최적화함.</strong></p><!--EndFragment-->
</body>
</html>

## JMeter 테스트
#### 💻 테스트 사양
- 운영체제: Window11 Home 64비트
- CPU : Intel(R) Core(TM) i7 1355U 12CPUs,~17GHz
- 메모리 : 16GB

### 🔥 (개선 전) 1000명 초당 100명씩 트래픽 부하 테스트 -> 평균 160ms
![image](https://github.com/user-attachments/assets/fd4a5f44-a820-4e88-b2cf-cbc21c6af339)

### ✈️ (개선 후) 1000명 초당 100명씩 트래픽 부하 테스트 -> 평균 49ms 감소 (약 69% 성능 향상)
![image](https://github.com/user-attachments/assets/f25b625c-b2dd-4575-b0a3-7709f9400839)

### ✅ 개선 코드
![image](https://github.com/user-attachments/assets/30007965-85af-481d-acf9-0b0c6c12f311)


