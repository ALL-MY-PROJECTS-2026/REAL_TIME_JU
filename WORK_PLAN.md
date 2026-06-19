# 실시간 한국 주식 대시보드 — 작업 종합 정리

> 코스피 · 코스닥 지수 + 사용자 지정 개별 종목을 **카드 대시보드**로 보여주고
> **실시간 등락률**을 갱신하는 웹앱. 백엔드 없이 **GitHub Pages(정적 호스팅)** 로 배포하고,
> 관심종목은 **localStorage** 에 저장한다.
> 참고 UI: https://alphasquare.co.kr/home/stock-summary?code=kospi

---

## 0. 프로젝트 현재 상태

- 저장소: `STOCKPICKING_REALTIME` (브랜치 `main`, 작업 브랜치 `claude/interesting-shockley-4caf63`)
- 현재 내용: `README.md` 하나뿐 (`# REAL_TIME_JU`) — **사실상 빈 신규 저장소**
- 따라서 처음부터 설계 가능하지만, **핵심 제약은 "백엔드 서버가 없다"** 는 점.

### 핵심 난점 (이 프로젝트의 본질)
GitHub Pages는 **정적 파일만** 호스팅한다. 서버 코드를 돌릴 수 없다.
그런데 "실시간 한국 주식 시세"를 받으려면 외부 API가 필요하고, 대부분의 한국 시세 API는:
- **CORS** 로 브라우저 직접 호출을 막거나,
- **인증 토큰**(앱키/시크릿)이 필요해 클라이언트에 노출하면 안 되거나,
- **약관상** 비공식 크롤링이 금지된다.

→ **"정적 호스팅에서 CORS·인증·약관 문제를 어떻게 넘느냐"가 전체 설계를 좌우한다.**

---

## 1. 진행 방식 개요 (2-트랙)

| 트랙 | 도구 | 목적 |
|---|---|---|
| A. 조사 | `/deep-research` 프롬프트 | 출처 인용 기반 단일 리서치 보고서 (가벼움) |
| B. 조사+검증+합성 | Dynamic Workflow (멀티에이전트) | 4축 병렬 조사 → 적대적 검증 → 아키텍처 합성 (강력, 토큰 소모 큼) |

> 현재 **트랙 B(Dynamic Workflow)** 를 실행 중. 완료 시 결과를 본 문서 §5 에 추가.

---

## 2. `/deep-research` 명령 프롬프트 (복사용)

````markdown
# Deep Research: GitHub Pages 정적 사이트에서 한국 주식(코스피/코스닥/개별종목) 실시간 등락률 대시보드 구현 방안

## 목표
백엔드 서버 없이 GitHub Pages(정적 호스팅)만으로, 코스피·코스닥 지수와 사용자가 지정한 개별 종목을
카드 형태 대시보드로 보여주고 실시간(또는 준실시간) 등락률을 갱신하는 웹앱을 구현하려 한다.
종목 추가/삭제는 localStorage에 저장한다. 참고 UI: https://alphasquare.co.kr/home/stock-summary?code=kospi
이 아키텍처를 실제로 동작시키기 위해 필요한 데이터 소스, CORS/인증 제약, 갱신 방식을 조사하고
구현 가능한 방안을 우선순위와 함께 제시하라.

## 반드시 답해야 할 핵심 질문
1. 데이터 소스 (가장 중요)
   - 브라우저 클라이언트에서 CORS 허용 + 인증 없이(또는 공개키로) 호출 가능한 한국 주식/지수 실시간 시세 API/소스는?
   - 후보 비교: 한국투자증권(KIS) Open API, 키움 REST API, 네이버 금융(비공식 endpoint), 다음 금융,
     KRX 정보데이터시스템, 공공데이터포털, FinanceDataReader/pykrx(서버 필요), Yahoo Finance(.KS/.KQ), Investing.com 등.
   - 각 소스: 무료 여부, 호출 한도, CORS 정책(브라우저 직접 호출 가능 여부), 인증 방식, 데이터 지연(실시간/15~20분),
     코스피·코스닥 지수 제공 여부, 개별종목 등락률 제공 여부, 약관상 사용 가능 여부 → 표로 정리.
2. GitHub Pages 제약 우회
   - CORS 프록시, 무료 서버리스 프록시(Cloudflare Workers / Vercel Edge), GitHub Actions 주기 fetch 후 JSON 커밋(준실시간) 등.
     각 방식 장단점·무료한도·지연시간.
3. 실시간 갱신 방식
   - WebSocket vs SSE vs 폴링. 데이터 소스의 WebSocket 지원 여부, 정적 사이트에서 현실적 갱신 주기(1s/5s/15s).
   - alphasquare 같은 사이트의 실시간 시세 수신 방식 추정.
4. 구현 스택
   - 바닐라 JS vs React/Vite + gh-pages. localStorage watchlist CRUD 패턴, 카드 등락률 +/- 색상 처리 모범 사례.
5. 법적/약관 리스크
   - 네이버/다음 비공식 endpoint 크롤링, KRX 데이터 사용 약관·저작권 리스크와 합법적 대안.

## 산출물 형식
- 데이터 소스 비교표 / 추천 아키텍처 3안(A 클라이언트 전용, B 서버리스 프록시, C Actions 준실시간 캐시) / 최종 추천안 1개 + 이유 / 단계별 구현 로드맵
- 모든 핵심 주장에 출처 링크 명시
````

---

## 3. Dynamic Workflow 계획 (멀티에이전트 오케스트레이션)

> elancer 블로그(https://www.elancer.co.kr/blog/detail/1109)가 소개한 Claude Code의 Dynamic Workflow =
> 여러 서브에이전트를 하나의 실행 스크립트로 조율해 병렬 조사·검증·합성하는 기능. 본 프로젝트 조사에 사용.

### Phase 1 — Research (4축 병렬 fan-out)
- **A. 데이터 소스**: KIS / 키움 / 네이버·다음 비공식 / KRX / 공공데이터 / Yahoo `.KS·.KQ` / Finnhub 등
  → 무료·CORS·인증·지연·지수제공·약관
- **B. 정적 제약 우회**: 공개 CORS 프록시 / Cloudflare Workers / Vercel·Netlify Edge / GitHub Actions 캐시
- **C. 실시간 갱신**: WebSocket vs SSE vs 폴링, KIS WebSocket 브라우저 연결 가능성, alphasquare 동작 추정
- **D. 프론트 스택**: 바닐라 vs React+Vite, localStorage watchlist CRUD, 카드 등락률 색상(상승=빨강/하락=파랑), gh-pages 배포

### Phase 2 — Verify (적대적 검증, pipeline)
Phase 1의 결정적 주장(특히 "CORS 직접호출 가능 / 무료 / 실시간 제공")을 검증 에이전트가 **반증 시도** →
`confirmed / refuted / uncertain` 판정. 살아남은 사실만 채택.

### Phase 3 — Synthesize (단일 합성)
검증된 사실로 **데이터소스 비교표 + 아키텍처 3안 + 추천안 + 단계별 구현 로드맵** 산출.

---

## 4. 구현 가이드 (조사 결과와 무관하게 확정적인 부분)

### 4-1. 디렉토리 구조(안)
```
/
├─ index.html
├─ assets/
│  ├─ css/style.css
│  └─ js/
│     ├─ app.js          # 진입점, 렌더 루프
│     ├─ api.js          # 시세 fetch (소스 추상화)
│     ├─ store.js        # localStorage watchlist CRUD
│     └─ card.js         # 카드 컴포넌트/렌더
├─ .github/workflows/    # (아키텍처 C 채택 시) 시세 캐시 cron
└─ data/                 # (아키텍처 C 채택 시) quotes.json 캐시
```

### 4-2. localStorage watchlist CRUD 패턴
```js
const KEY = 'watchlist:v1';
const load = () => JSON.parse(localStorage.getItem(KEY) || '[]');
const save = (list) => localStorage.setItem(KEY, JSON.stringify(list));
const add = (code) => { const l = load(); if (!l.includes(code)) { l.push(code); save(l); } };
const remove = (code) => save(load().filter((c) => c !== code));
```
- 항상 코스피·코스닥 지수는 고정 카드로 표시 + watchlist 종목 카드 동적 렌더.
- 직렬화는 종목코드 배열만 저장(시세는 매번 fetch). 버전 키(`:v1`)로 스키마 변경 대비.

### 4-3. 카드 등락률 색상 (한국 관례)
- 상승 = **빨강**, 하락 = **파랑**, 보합 = 회색. (미국과 반대이므로 주의)
- 접근성: 색상만으로 구분하지 말고 ▲▼ 화살표 + `+/-` 부호 병기, `aria-label` 제공.

### 4-4. 갱신 루프(폴링 기준 골격)
```js
async function tick() {
  const codes = ['KOSPI', 'KOSDAQ', ...load()];
  const quotes = await fetchQuotes(codes); // api.js
  renderCards(quotes);
}
setInterval(tick, 5000); // 주기는 소스 rate limit에 맞춰 조정
```

### 4-5. GitHub Pages 배포
- Settings → Pages → Source: `main` 브랜치 `/root` 또는 `gh-pages` 브랜치.
- React/Vite 사용 시 `base` 경로를 repo 이름으로 설정 + `gh-pages` 패키지 또는 Actions 배포.

---

## 5. Dynamic Workflow 조사 결과 (확정)

> 실행 ID: `wf_7445ac38-43b` (에이전트 15개 · 4축 병렬조사 → 핵심주장 10건 적대적 검증 → 합성).
> 아래는 검증을 통과한 사실 기준이며, `uncertain` 판정 항목은 한계를 별도 표기했다.
> CORS 직접호출 컬럼은 **2026-06-19 실측(curl)** 또는 다수 독립 출처로 확정한 값이다.

### 5-1) 데이터 소스 비교표

| 소스 | 무료/한도 | 브라우저 CORS 직접호출 | 인증 | 지연 | 코스피·코스닥 지수 | 개별종목 | 약관 리스크 |
|---|---|---|---|---|---|---|---|
| **네이버 비공식** (polling/api.finance/api.stock.naver.com) | 무료·무인증 (공개 한도 없음, 과호출 시 차단) | **불가** — Origin 부착 시 403 또는 ACAO 헤더 부재 (실측) | 없음 | 준실시간 (응답 `pollingInterval≈70초`) | O (KOSPI/KOSDAQ/KPI200 현재가·등락폭·등락률) | O (예: 005930) | **높음** — 비공식·비문서, 사전통지 없이 차단/스키마 변경 |
| **KIS (한국투자증권) Open API** | 무료(계좌 보유 시), 실전 REST 초당 20건·모의 5건, WS 세션당 41종목 | **불가** — appsecret 노출·CORS 미보장 | OAuth2 (appkey/appsecret→token, 토큰 24h) | 실시간 (WebSocket) | O | O | 낮음(공식), 단 **서버 전제** |
| **키움증권 REST/OpenAPI** | 무료 근거 미확인(*uncertain*), 호출제한(429) | **불가** — IP 화이트리스트 + 시크릿 | OAuth2 (appkey/secretkey) | 실시간 (WebSocket) | O | O | 낮음(공식), 단 **서버 전제** |
| **KRX OpenAPI** | 무료, 인증키당 약 10,000회 | 불가 — `AUTH_KEY` 헤더 노출·CORS 미지원 | 인증키(헤더) | **비실시간**(일별, 익일) | O(일별) | O(일별) | 낮음(공식), 서버 전제 |
| **공공데이터포털 금융위 주식시세** | 무료, 일 10,000건 | 불가 — 서비스키 노출 | 서비스키 | **비실시간**(익영업일 13시 이후) | 부분 | O(OHLCV·등락률) | 낮음(공식), 서버 전제 |
| **Yahoo Finance** (.KS/.KQ, ^KS11/^KQ11) | 무료(비공식) | **불가** — ACAO 부재 확정, v7은 cookie+crumb 요구 | 없음(비공식) | 지연("delayed", 통상 15~20분) | O | O | 중~높음 — 공식 아님 |
| **Twelve Data** | 무료 Basic 일 800콜·분당 8콜 | **가능**(문서상 CORS 허용, apikey 쿼리) | API 키 | 한국 무료 실시간 **불명확**(*uncertain*) | XKRX 존재 | XKRX 존재 | 중(키 노출) |
| Finnhub | 무료 분당 60콜, WS 50심볼 | 기술적 가능 | API 키 | 한국=유료 전제 | 한국 무료 근거 부족 | 한국 유료 | 중(키 노출) |
| Alpha Vantage | 무료 일 25콜 | 가능 | API 키 | — | 한국 커버 약함 | 근거 없음 | 일 25콜로 대시보드 부적합 |
| Investing.com | 공식 API 없음 | 불가 | — | — | — | — | **높음** — 스크래핑 ToS 위반 |

**핵심 출처**: 네이버 [polling.finance.naver.com](https://polling.finance.naver.com/api/realtime?query=SERVICE_INDEX:KOSPI,KOSDAQ,KPI200) · KIS [open-trading-api](https://github.com/koreainvestment/open-trading-api) · 키움 [openapi.kiwoom.com](https://openapi.kiwoom.com/main/home) · KRX [openapi.krx.co.kr](https://openapi.krx.co.kr) · 공공데이터 [data.go.kr 15094808](https://www.data.go.kr/data/15094808/openapi.do) · Yahoo CORS [yahoo-finance2](https://github.com/gadicc/yahoo-finance2) · [Twelve Data XKRX](https://twelvedata.com/exchanges/XKRX)

> **검증 한계(`uncertain`)**: ① 키움 "무료"·"토큰버킷"·엔드포인트 수치는 서드파티 래퍼 출처(공식 미대조). ② Twelve Data 무료 Basic의 한국 실시간 제공 여부 불명확 → 채택 시 사전 테스트 필수. ③ Yahoo "15~20분"은 페이지에 "delayed"로만 표기(결론엔 영향 없음).

### 5-2) 아키텍처 3안

- **A. 완전 클라이언트 전용** — Twelve Data(CORS 허용) 외 한국 시세 소스는 **전부 브라우저 직접 호출 불가**. 비용 0·난이도 최저지만 요구사항과 **구조적 충돌**. 단독 불성립.
- **B. 무료 서버리스 프록시 병용 (Cloudflare Workers)** ← **권장** — GitHub Pages → Worker(CORS 프록시+키 은닉) → 네이버 비공식. 준실시간(~1분), 비용 0(**일 10만 요청**, subrequest 무과금, 상용 제한 없음), Origin/캐싱 통제 가능. Vercel Hobby는 비상업 제한 → 대안 Netlify Free.
- **C. GitHub Actions 준실시간 JSON 캐시** — cron fetch→JSON 커밋→정적 읽기. CORS/인증 문제 원천 소멸이나 **실효 5~15분 지연**으로 등락율 카드엔 부적합. 종목 마스터·일봉 등 **저빈도 데이터에 최적**(보조용).

### 5-3) 최종 채택 아키텍처 ▶ **D안: LS증권 FN/BN 실시간 중계 (알파스퀘어식)**

> **사용자 결정(2026-06-19)**: 기존 LS_TRADER 인프라가 있으므로, 준실시간 폴링(B+C)이 아니라
> **진짜 실시간 WebSocket 중계** 구조를 채택. BN은 **내 PC + Cloudflare Tunnel**로 노출, LS API는 **조회전용 별도 앱키** 사용.

```
[FN: GitHub Pages 정적 대시보드]
        │  WSS 푸시 (Cloudflare Tunnel 경유)   ▲ 카드 렌더 + watchlist 구독요청만
   [BN: 내 PC의 별도 중계 프로세스]  ← LS_TRADER와 완전 분리 (별도 프로세스 + 조회전용 앱키)
        │  ① LS증권 OpenAPI WebSocket 상시 연결 (appkey/secret = BN에만)
        │  ② 코스피/코스닥 지수 + 구독 종목 실시간 수신
        │  ③ 다중 브라우저 fan-out 푸시 (+ 스냅샷 캐시)
   [LS증권 실시간 피드]
```

선정 이유: ① GitHub Pages만으론 한국 실시간 직접 수신이 구조적으로 불가(시크릿/CORS) → 서버측 중계 필수. ② LS_TRADER로 LS API 접근 인프라를 이미 보유 → BN을 빠르게 구성 가능. ③ WebSocket 중계라 알파스퀘어 수준의 **틱 단위 실시간** 달성. ④ 시크릿은 BN에만 남아 FN(정적) 노출 없음.

**⚠️ 절대 원칙 — LS_TRADER 격리**: BN은 LS_TRADER와 **별도 프로세스**, **조회전용 별도 앱키**를 사용한다. LS_TRADER의 소스/`.env`/DB/주문/실매매 세션·rate limit에 **일절 영향 주지 않는다.** (시세조회 한도를 매매봇과 공유하면 주문 충돌 위험)

**핵심 제약**:
- FN(HTTPS) → BN은 반드시 **`wss://` + 유효 TLS**. `ws://`/`localhost` 직결은 mixed-content로 차단 → **Cloudflare Tunnel**이 공개 wss + 자동 TLS 제공(PC가 켜져 있어야 함).
- BN 종료/PC 꺼짐 시 실시간 끊김 → FN은 재연결(backoff) + "연결 끊김" UI 상태 처리 필요.

**보조(폴백) 아키텍처**: BN 다운 시 또는 단순화가 필요하면 §5-2의 **B안(Cloudflare Worker + 네이버 폴링, ~1분)** 으로 자동 강등(degrade)하는 폴백 경로를 둘 수 있다.

> **🔍 배포 전 검증 필요(LS OpenAPI)**: ① 코스피/코스닥 **지수 실시간** TR 제공 여부 + 개별종목 실시간 TR, ② 실시간 **동시 구독 종목 수 / 초당 호출 한도**, ③ 조회전용 앱키 발급 절차. — LS증권 OpenAPI 공식 문서로 확정 필요.

### 5-4) 단계별 구현 로드맵

1. **스택**: 프론트=**바닐라 JS**(빌드/base path/SPA 404 회피), 프록시=**Cloudflare Workers**, 배포=**GitHub Pages "Deploy from a branch"** (`/docs`).
2. **디렉토리**: `docs/`(index.html, css/, js/{config,api,storage,render,app}.js, data/stock-master.json) + `worker/index.js` + `.github/workflows/refresh-master.yml`.
3. **Worker 프록시**: 서버측 네이버 호출 → **`TextDecoder("euc-kr")` 디코딩**(응답이 `text/plain; charset=EUC-KR`) → JSON 정규화 → `Access-Control-Allow-Origin`을 github.io로 한정 → `cf:{cacheTtl:60}`. 필드 `nv`=현재가/`cv`=등락폭/`cr`=등락률은 **비공식이므로 배포 전 실응답 덤프로 확정**.
4. **api.js**: Worker `/quotes?codes=KOSPI,KOSDAQ,005930` 단일 콜, 폴링 **60~70초**(네이버 권장 주기).
5. **storage.js**: `watchlist:v1` 키, JSON.parse try-catch 폴백·`QuotaExceededError` 방어·코드 중복 차단. 다중 탭은 `storage` 이벤트.
6. **render.js**: **상승=빨강·하락=파랑**(한국 관례, 미국 반대) + **색만 의존 금지**(WCAG 1.4.1) → ▲▼ 화살표·`+/-` 부호·`aria-label` 병기.
7. **배포**: `docs/` push → Settings→Pages(branch `main`/`/docs`) → 배포 URL 확인 → **그 URL을 Worker `ALLOWED_ORIGIN`에 반영 후 Worker 재배포** → (보조) Actions cron은 정각 혼잡 피해 `7,22,37,52`분, 60일 무활동 자동 비활성화 주의.

### 5-5) 리스크 & 배포 전 검증 필요 항목

- **(최대 리스크) 네이버 비공식 endpoint 의존**: 무보장·차단/스키마/인코딩 변경 가능 → Worker에 스키마 어댑터 격리 + KIS/키움 공식 WS(서버측)/KRX 일별 **폴백 경로** 설계. 상용·지속 서비스면 처음부터 공식 소스 경량 백엔드 권장.
- **인코딩**: 응답 EUC-KR — `application/json` 가정 시 한글 깨짐.
- **개별종목 SERVICE_ITEM 스키마 미확정** → 실응답 덤프로 매핑 확정.
- **무료 한도**: 동시 사용자 급증 시 Workers 일 10만 초과 가능 → 캐싱 의존.
- **미해결(`uncertain`)**: 키움 '무료' 여부, Twelve Data 무료 한국 실시간 여부, **Alphasquare 실제 프로토콜**(WS/socket.io 추정·미확인 → stock-summary 페이지 DevTools Network의 WS/EventSource 직접 관찰 필요), KRX/공공데이터 CORS 헤더 미실측.
- **UI 고지**: 준실시간(~1분) 데이터 → 매매 판단용 아닌 모니터링용임을 명시 권장.

> Worker 프록시·storage·render의 **전체 예시 코드**는 워크플로우 원문 보고서에 포함되어 있다(필요 시 구현 단계에서 그대로 차용).

---

## 6. 다음 액션 (최종 채택 D안 기준)

> 구조: **FN(GitHub Pages 정적)** + **BN(내 PC 중계 서버, Cloudflare Tunnel 노출)** + **LS증권 조회전용 앱키**. LS_TRADER와 완전 분리.

**디렉토리(안)**
```
repo-root/
├─ docs/                     # FN — GitHub Pages 배포 루트
│  ├─ index.html
│  ├─ css/styles.css
│  └─ js/{config,ws-client,storage,render,app}.js
│     # config: BN_WSS_URL  / ws-client: WSS 연결·재연결·구독  / storage: watchlist
│     # render: 카드+등락율 색상(상승빨강/하락파랑)+접근성  / app: 이벤트·상태
└─ bn/                       # BN — 내 PC에서 실행하는 별도 중계 서버 (LS_TRADER와 무관)
   ├─ server.js              # WSS 서버(브라우저 fan-out) + 구독 관리 + 스냅샷 캐시
   ├─ ls-client.js           # LS OpenAPI 인증 + 실시간 WebSocket 연결(조회전용 앱키)
   └─ .env                   # LS 조회전용 appkey/secret (절대 커밋 금지, FN에 노출 금지)
```

**단계**
1. ✅ 아키텍처 확정(D안: LS FN/BN 중계, 내 PC + Cloudflare Tunnel, 조회전용 앱키)
2. **LS OpenAPI 검증**: 지수/개별종목 실시간 TR, 동시 구독·호출 한도, **조회전용 앱키 발급**
3. **BN 구축**: `ls-client.js`(LS 실시간 수신) + `server.js`(브라우저 WSS fan-out). LS_TRADER와 별도 프로세스/포트/키로 격리
4. **Cloudflare Tunnel** 설정 → BN을 공개 `wss://` 엔드포인트로 노출 → URL을 FN `config.js`에 반영
5. **FN 구축**: `ws-client.js`(WSS 연결·재연결·watchlist 구독) + 카드 UI + localStorage + 연결상태 표시
6. **GitHub Pages 배포**(`/docs`) → BN 허용 Origin에 github.io URL 반영
7. (선택) BN 다운 시 §5-2 B안(네이버 폴링)으로 자동 강등하는 폴백 경로

**보안 체크**: LS 앱키/시크릿은 `bn/.env`에만 — `.gitignore` 등록, FN 번들·저장소에 절대 포함 금지.
