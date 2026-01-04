<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐛 좌석 선택 시 POST/DELETE 동시 호출 버그</h1>
<h2>📋 개요</h2>
<p>좌석을 클릭하면 <code>POST /reserve</code>와 <code>DELETE /release</code>가 동시에 호출되어 좌석 선점이 정상적으로 이루어지지 않는 버그</p>
<h2>🔍 증상</h2>
<ul>
<li>좌석 클릭 시 매번 3개의 API 요청이 동시 발생:
<ul>
<li><code>POST /seats/concerts/{id}/seats/{seatId}/reserve</code> → 400</li>
<li><code>GET /seats/concerts/{id}/prices/selected</code> → 200</li>
<li><code>DELETE /seats/concerts/{id}/seats/{seatId}/release</code> → 400</li>
</ul>
</li>
<li>에러 메시지: "해제할 수 없는 좌석 상태입니다: AVAILABLE"</li>
<li>콘서트 37에서 이전 세션의 좌석 4개가 Redis에 남아있어 "최대 4개까지만 가능합니다" 에러 발생</li>
</ul>
<h2>🎯 원인 분석</h2>
<h3>React setState 비동기 타이밍 문제</h3>
<pre><code class="language-javascript">// 초기 상태
const [timer, setTimer] = useState(0);  // timer = 0

// useEffect 1: timer 설정
useEffect(() =&gt; {
    if (selectedSeats.length &gt; 0 &amp;&amp; timer === 0) {
        setTimer(minSeconds);  // ← 다음 렌더에서 적용!
    }
}, [selectedSeats, timer]);

// useEffect 2: 만료 체크
useEffect(() =&gt; {
    if (timer &lt;= 0) {
        if (selectedSeatsRef.current.length &gt; 0) {
            handleClearSelection();  // ← DELETE 호출! 💥
        }
    }
}, [timer, handleClearSelection]);
</code></pre>
<h3>버그 발생 시퀀스</h3>
<pre><code>[렌더 사이클 1 - 좌석 클릭 시점]
├─ handleSeatClick 실행
│   ├─ setSelectedSeats([seat]) 호출
│   └─ reserveSeat() → POST 호출
│
├─ useEffect 1 실행
│   └─ 조건: selectedSeats.length &gt; 0 &amp;&amp; timer === 0 ✅
│   └─ setTimer(300) 호출
│   └─ ⚠️ 하지만 timer는 아직 0! (다음 렌더에서 반영됨)
│
├─ useEffect 2 실행
│   └─ 조건: timer &lt;= 0 (아직 0!) &amp;&amp; selectedSeats.length &gt; 0 ✅
│   └─ "만료됐다" 판단 → handleClearSelection() → DELETE 호출! 💥
│
└─ 결과: POST + DELETE 동시 발생

※ React의 setState는 비동기 → 같은 렌더 사이클 내에서는 값이 반영되지 않음
</code></pre>
<h2>✅ 해결 방법</h2>
<h3>수정 코드 (<code>useSeatReservation.js</code>)</h3>
<p><strong>1. ref 추가</strong></p>
<pre><code class="language-javascript">const timerWasRunningRef = useRef(false);
</code></pre>
<p><strong>2. useEffect 수정</strong></p>
<pre><code class="language-javascript">useEffect(() =&gt; {
    if (timer &gt; 0) {
        timerWasRunningRef.current = true;
        const interval = setInterval(() =&gt; setTimer((prev) =&gt; prev - 1), 1000);
        return () =&gt; clearInterval(interval);
    }
    
    // 타이머가 "돌다가" 0이 됐을 때만 만료 처리
    if (timer &lt;= 0 &amp;&amp; timerWasRunningRef.current) {
        if (selectedSeatsRef.current.length &gt; 0) {
            alert('선점 시간이 만료되었습니다.');
            handleClearSelection().catch(console.error);
        }
        timerWasRunningRef.current = false;
    }
}, [timer, handleClearSelection]);
</code></pre>
<h3>수정 후 동작</h3>

상황 | timer | timerWasRunning | 만료 처리?
-- | -- | -- | --
페이지 로드 | 0 | false | ❌
좌석 클릭 직후 | 0 | false | ❌
타이머 작동 중 | 300~1 | true | ❌
실제 만료 | 0 | true | ✅


<h2>📁 수정 파일</h2>
<ul>
<li><code>src/features/booking/hooks/useSeatReservation.js</code></li>
</ul>
<h2>🏷️ 라벨</h2>
<p><code>bug</code>, <code>frontend</code>, <code>race-condition</code></p></body></html><!--EndFragment-->
</body>
</html>