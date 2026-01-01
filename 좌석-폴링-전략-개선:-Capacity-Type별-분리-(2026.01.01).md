# 좌석 폴링 전략 개선: Capacity Type별 분리

## 📋 배경

### 기존 문제점

capacity type(SMALL/MEDIUM/LARGE) 분리 후, 폴링 시스템에 비효율이 발생했습니다.
```
상황: 콘서트 동시 접속자 3,000명, R등급에서 1명이 좌석 선점

현재 동작:
1. BE: 3,000명 모두에게 폴링 응답 전송
2. FE: 3,000명이 각자 API 호출 (자기 구역 조회)
3. 결과: 2,999명은 불필요한 조회 (R등급 변경인데 VIP, S, A 조회)

→ 1명 변경 = 3,000번 API 호출 = 서버 부하 폭발
```

### 검토한 선택지

| 방식 | 설명 | BE 수정 | FE 수정 | 효과 |
|------|------|---------|---------|------|
| A. 폴링 제거 | 선점 실패 시만 새로고침 | 거의 없음 | 폴링 코드 제거 | 서버 부하 제거 |
| B. capacity type 분기만 | FE에서 현재 구역만 조회 | 없음 | 분기 로직 추가 | 일부 개선 |
| C. 구역별 채널 분리 | BE에서 구역별 Pub/Sub 채널 관리 | 전면 수정 | 채널 구독 로직 | 대폭 개선 |

### 결정: SMALL만 폴링, MEDIUM/LARGE는 폴링 제거

**방식 A + B 조합 채택**

- SMALL (600~1,500석): 기존대로 Long Polling 유지
- MEDIUM/LARGE (1,500석 이상): 폴링 비활성화, 선점 실패 시 새로고침

**선정 이유:**
1. 대부분의 티켓팅 서비스가 대형 공연장에서 실시간 동기화를 제공하지 않음
2. 티켓팅의 핵심은 "선점 시점의 충돌 처리"이지 "실시간 상태 표시"가 아님
3. 구역별 채널 분리(방식 C)는 BE 전면 수정 필요 → 일정상 비현실적
4. SMALL은 전체 조회해도 1,500개라 부담 적음

---

## 🔧 변경 사항

### FE 수정 (2개 파일)

#### 1. `useSeatReservation.js`
```javascript
// 1. 상수 변경
const MAX_SEATS_SELECTABLE = 4;  // 기존 2 → 4

// 2. startPolling 함수 시작 부분
const startPolling = useCallback(async () => {
    // SMALL이 아니면 폴링 시작 안 함
    if (capacityType !== 'SMALL') {
        console.log('🔥 MEDIUM/LARGE는 폴링 비활성화');
        return;
    }
    
    if (isStartingPollingRef.current || isPolling || !enablePolling) {
        return;
    }
    // ... 기존 코드
});

// 3. executePollingCycle 단순화
const executePollingCycle = useCallback(async () => {
    try {
        // SMALL만 폴링하므로 조건 분기 불필요
        console.log('🔥 SMALL 좌석 상태 새로고침');
        await refreshSeatStatuses();
        setRefreshTrigger(prev => prev + 1);
        setError(null);
        setConnectionStatus('connected');
    } catch (error) {
        console.error('🔥 폴링 사이클 에러:', error);
        setError(error.message);
        setConnectionStatus('error');
    }
}, [refreshSeatStatuses]);

// 4. onUpdate 콜백 단순화
onUpdate: () => {
    console.log('🔥 폴링 업데이트 트리거');
    refreshSeatStatuses();  // 조건문 제거
    setRefreshTrigger(prev => prev + 1);
},

// 5. triggerImmediatePolling 죽은 코드 삭제
// - 함수 정의 삭제
// - handleSeatClick, handleClearSelection에서 호출 삭제
// - return에서 제거
```

#### 2. `application.yml`
```yaml
seat:
  reservation:
    ttl-minutes: 5
    max-seat-count: 4  # 기존 2 → 4
```

### BE 수정: 없음

**FE에서 폴링 호출을 하지 않으므로 BE 코드 수정 불필요**
```
MEDIUM/LARGE 사용자:
  FE: startPolling() → capacityType !== 'SMALL' → return
  FE: 폴링 API 호출 안 함
  BE: 요청 안 옴 → 아무 일도 안 일어남
```

BE 폴링 관련 코드(SeatPollingController, SeatPollingSessionManager 등)는 그대로 유지합니다.
향후 "MEDIUM도 폴링 활성화" 요구사항 시 FE만 수정하면 됩니다.

---

## 📊 결과

### Capacity Type별 동작 비교

| Capacity Type | 좌석 수 | 폴링 | 실시간 동기화 | 상태 갱신 시점 |
|---------------|---------|------|--------------|---------------|
| SMALL | 600~1,500 | ✅ 활성화 | ✅ 있음 | 다른 사용자 변경 시 즉시 |
| MEDIUM | 1,500~5,000 | ❌ 비활성화 | ❌ 없음 | 좌석 클릭/새로고침 시 |
| LARGE | 5,000+ | ❌ 비활성화 | ❌ 없음 | 좌석 클릭/새로고침 시 |

### 기대 효과
```
변경 전 (3,000명 동시 접속, 1명 좌석 변경):
- 폴링 응답: 3,000건
- API 호출: 3,000건
- 조회 데이터: 최대 30,000,000개 (10,000좌석 × 3,000명)

변경 후:
- SMALL (500명): 폴링 응답 500건, API 호출 500건
- MEDIUM/LARGE (2,500명): 폴링 응답 0건, API 호출 0건

→ 서버 부하 약 83% 감소
```

### 사용자 경험

| 상황 | SMALL | MEDIUM/LARGE |
|------|-------|--------------|
| 다른 사용자가 좌석 선점 | 즉시 화면 반영 | 클릭 시 "이미 선택된 좌석" 에러 + 새로고침 |
| 선점 만료 | 즉시 화면 반영 | 타이머 만료 시 알림 + 자동 해제 |

MEDIUM/LARGE에서 실시간 반영이 없어도 **일반적인 티켓팅 서비스와 동일한 사용자 경험**이므로 문제없습니다.

---

## ✅ 체크리스트

- [ ] `useSeatReservation.js` - MAX_SEATS_SELECTABLE 4로 변경
- [ ] `useSeatReservation.js` - startPolling에 SMALL 체크 추가
- [ ] `useSeatReservation.js` - executePollingCycle 단순화
- [ ] `useSeatReservation.js` - onUpdate 콜백 단순화
- [ ] `useSeatReservation.js` - triggerImmediatePolling 삭제
- [ ] `application.yml` - max-seat-count: 4
- [ ] 부하테스트로 개선 효과 측정