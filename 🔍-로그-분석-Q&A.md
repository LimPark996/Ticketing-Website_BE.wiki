## 🔍 로그 분석 Q&A

---

### 1️⃣ 프론트엔드 `/status` API 호출

맞아, 최근 BE 수정 후 FE 업데이트가 안 됐을 수 있어.

**확인 포인트:**
- FE에서 `/seats/concerts/{id}/status` 호출하는 부분 찾기
- capacityType별로 다른 엔드포인트 호출하도록 수정했는지

---

### 2️⃣ 선점 API 응답 기다리지 않고 `/status` 호출

로그를 다시 보면:
```
08:06:41.646 - POST /reserve 시작
08:06:41.738 - GET /status 시작 ← reserve 완료 전!
08:06:41.701 - POST /reserve 완료
```

**현재 코드 (추정):**
```javascript
const handleSeatClick = (seatId) => {
    reserveSeat(concertId, seatId);  // await 없음!
    fetchSeatStatus(concertId);       // 바로 호출
};
```

**수정 방법:**
```javascript
const handleSeatClick = async (seatId) => {
    const result = await reserveSeat(concertId, seatId);  // 응답 대기
    
    if (result.success) {
        // 선점 성공 후에만 상태 조회
        // 또는 로컬 상태만 업데이트하고 폴링에 맡기기
    }
};
```

---

### 3️⃣ 기존 Redis 키 잔존

**상황 설명:**
```
[Before - 기존 구조]
seat:status:7 → Hash (50,000개 필드) ← 이게 아직 Redis에 남아있음!

[After - 새 구조 (파티셔닝)]  
seat:status:7:VIP:FLOOR-A → Hash (300개)
seat:status:7:VIP:FLOOR-B → Hash (300개)
seat:status:7:R:1F-106 → Hash (300개)
...
```

**문제:**
- BE 코드는 새 구조로 수정함 (capacityType별 키)
- 근데 Redis에는 **기존 키 `seat:status:7`이 아직 삭제 안 되고 남아있음**
- FE가 `/status` API 호출 → `getAllSeatStatus()` → `seat:status:7` HGETALL → 50,000개 조회 → 타임아웃!

**해결:**
```bash
# 기존 LARGE venue의 전체 좌석 키 삭제
redis-cli DEL seat:status:7
redis-cli DEL seat:status:14
```

삭제해도 새 파티션 키들(`seat:status:7:VIP:FLOOR-A` 등)은 남아있어서 정상 동작함.

---

### 4️⃣ 폴링과 `/status` 관계

로그를 다시 보면:
```
🔥 XMLHttpRequest 폴링 API 호출: /seats/concerts/14/polling?replace=true  ← 폴링
🚀 API 요청: GET /seats/concerts/14/status  ← 이건 별개의 호출!
```

**정리:**
- 폴링 (`/polling`) - 이건 계속 돌아가야 함 ✅
- `/status` API - 이건 **폴링과 별개로** 호출되고 있음 ❌

**질문에 대한 답:**
- 선점 성공 후에도 폴링은 돌아가야 해 → **맞아!**
- `/status`가 폴링에 포함되어 있어? → **아니, 별개야!**

**문제의 본질:**
FE에서 선점 성공 후 `/status` API를 **별도로** 호출하고 있음. 이게 HGETALL을 유발함.
```javascript
// FE 코드 (추정)
const handleReserveSeat = async (seatId) => {
    await reserveSeat(concertId, seatId);
    
    // 이 부분이 문제!
    await fetchSeatStatus(concertId);  // GET /status → HGETALL
};
```

**수정 방향:**
```javascript
const handleReserveSeat = async (seatId) => {
    const result = await reserveSeat(concertId, seatId);
    
    if (result.success) {
        // /status 호출 제거!
        // 대신 로컬 상태만 업데이트
        updateLocalSeatStatus(seatId, 'RESERVED', result.data);
        // 폴링이 알아서 다른 사용자 변경사항 반영함
    }
};
```

---

## 📋 정리

| 항목 | 상태 | 조치 |
|------|------|------|
| `/status` API 호출 | FE에서 별도 호출 중 | FE 코드 확인 후 제거 |
| await 누락 | reserve 응답 안 기다림 | await 추가 |
| 기존 Redis 키 | `seat:status:7` 잔존 | DEL 명령으로 삭제 |
| 폴링 | 정상 동작 | 유지 |