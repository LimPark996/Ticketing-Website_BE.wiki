### 📌 배경 및 문제점

**증상:**
- LARGE 공연장(50,000석)에서 좌석 선점 시 Redis HGETALL 타임아웃 (3초+)
- `RedisResponseTimeoutException: Redis server response timeout (3000 ms)`

**근본 원인:**
- 단일 Hash 키(`seat:status:{concertId}`)에 50,000개 필드 저장
- `HGETALL` 호출 시 전체 데이터 로드 → 타임아웃
- 사용자 선점 좌석 검증 시 불필요한 전체 조회

---

### ✅ 해결 방안

#### 1. Capacity-Type별 키 파티셔닝

| capacityType | 키 구조 | 예시 | 최대 필드 수 |
|--------------|---------|------|-------------|
| SMALL (≤1,500석) | `seat:status:{concertId}` | `seat:status:24` | 1,500 |
| MEDIUM (1,500~5,000석) | `seat:status:{concertId}:{grade}` | `seat:status:27:VIP` | 500~2,000 |
| LARGE (5,000+석) | `seat:status:{concertId}:{grade}:{section}` | `seat:status:36:VIP:FLOOR-A` | 200~500 |

#### 2. 사용자 선점 좌석 추적용 별도 Set
```
user:reserved:{concertId}:{userId} → Set (최대 6개)
```

- 기존: HGETALL 50,000개 → filter → 3초+
- 개선: SMEMBERS 6개 → <1ms

#### 3. Lazy Loading 전략

- SMALL: 전체 Eager Loading
- MEDIUM: 등급 선택 시 해당 등급만 초기화
- LARGE: 구역 선택 시 해당 구역만 초기화

---

### 📁 수정 대상 파일

#### 1. RedisKeyGenerator.java
- `getSeatStatusKey(capacityType, concertId, grade, section)` 추가
- `getUserReservedKey(concertId, userId)` 추가

#### 2. SeatStatusService.java
- `getSeatStatus()` - capacityType별 분기 처리
- `saveSeatStatus()` - capacityType별 키 저장
- `updateSeatStatus()`, `updateSeatStatusWithoutEvent()` 추가
- `getCurrentSeatStatus(concertId, grade, section)` 추가 (폴링용)
- `getLastUpdateTime(concertId)` 추가
- 사용자 선점 Set 관리 메서드 추가

#### 3. SeatCacheInitService.java
- `initializeSeatCacheFromDB()` - SMALL만 Eager, MEDIUM/LARGE는 Lazy
- `initializeSectionCache()` - 등급/구역별 Lazy 초기화
- `clearSeatCache()`, `clearAllSeatCache()` 추가

#### 4. SeatLayoutService.java
- `getGradeLayout()` - MEDIUM Lazy Loading 트리거
- `getGradeSectionLayout()` - LARGE Lazy Loading 트리거
- `getSeatStatusesFromKey()` 추가

#### 5. SeatCacheWarmupScheduler.java
- LARGE VIP 구역만 선택적 Warm-up
- SMALL/MEDIUM은 Warm-up 스킵

#### 6. SeatLockService.java
- `createPermanentlyLockedSeat()` - grade, section 필드 추가
- `createRestoredReservation()` - grade, section 필드 추가

#### 7. SeatPollingController.java
- grade, section 파라미터 추가
- capacityType별 폴링 응답 분기

---

### 📊 폴링 범위

| 화면 | 폴링 | 데이터 범위 |
|------|------|------------|
| SMALL 좌석 배치도 | ✅ | 전체 (1,500석) |
| MEDIUM 등급 선택 | ❌ | 잔여석 카운트만 |
| MEDIUM 좌석 배치도 | ✅ | 등급별 (500~2,000석) |
| LARGE 등급/구역 선택 | ❌ | 잔여석 카운트만 |
| LARGE 좌석 배치도 | ✅ | 구역별 (200~500석) |

---

### 🎯 성능 개선 예상

| 항목 | Before | After |
|------|--------|-------|
| 사용자 선점 검증 | HGETALL 50,000 → 3s+ | SMEMBERS 6 → <1ms |
| 개별 좌석 조회 | 50,000 Hash에서 HGET | 500 Hash에서 HGET |
| 캐시 초기화 | 50,000 한번에 → 타임아웃 | 500씩 분할 → 성공 |
| 첫 페이지 로드 | 3-5초 | 즉시 (Lazy) |

---

### 🔖 Labels
`refactor`, `performance`, `redis`, `backend`