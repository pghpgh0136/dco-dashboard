# [1라운드 반려장 · INPUT_REQUIRED]

---

### 1. 경찰별 적발

#### 👮 1. 첫 방문자 경찰
1. **게스트 vs 로그인 이용 가능 기능 사전 구분 미흡**
   - **적발 내용**: 비회원(GUEST) 상태에서도 `AI 학습실`, `✨ AI생성`, `💬 AI 챗봇` 등 로그인 전용 기능이 잠금 표시나 사전 안내 없이 일반 버튼과 동일하게 노출되며, 클릭 후에야 `alert()`로 차단됩니다.
   - **실제 코드/화면 근거**: `https://dco-dashboard-test.onrender.com/` 첫 화면(GUEST 배지 상태) 및 [`index.html`](file:///home/pghpgh01/work/agent/dco-dashboard/index.html#L5812-L5816) (`generateQuizFromMemo` 내 `if (!currentUser) { alert(...); }`)
   - **사용자에게 미치는 영향**: 첫 방문자가 버튼을 눌렀다가 경고창을 보고 당황하거나 서비스 오류로 오해할 수 있습니다.
   - **확인 상태**: 확인

2. **첫 화면 시작 지점 및 온보딩 안내 부재**
   - **적발 내용**: 시간표, 진도율, AI 학습실(접힘), 4개 트레이닝 탭, 우측 하단 챗봇이 한 화면에 동시에 배치되어 있어 처음 방문한 사용자가 30초 안에 "어디부터 시작해야 하는지" 파악하기 어렵습니다.
   - **실제 코드/화면 근거**: `https://dco-dashboard-test.onrender.com/` 메인 레이아웃 및 [`index.html`](file:///home/pghpgh01/work/agent/dco-dashboard/index.html#L2380-L2420)
   - **사용자에게 미치는 영향**: 발표 시 청중이나 신규 사용자가 핵심 기능(메모 → AI 학습실 → 퀴즈)의 흐름을 한눈에 이해하기 어렵습니다.
   - **확인 상태**: 확인

---

#### 👮 2. 깐깐한 QA 경찰
1. **모바일 375px 화면 가로 스크롤(오버플로) 발생**
   - **적발 내용**: `375x812` 모바일 뷰포트에서 전체 문서 너비가 화면 너비를 `85px` 초과하여 가로 스크롤이 발생합니다.
   - **실제 코드/화면 근거**: Playwright MCP `375x812` 측정 결과 (`innerWidth: 375`, `scrollWidth: 460`, `hasHorizontalOverflow: true`)
   - **사용자에게 미치는 영향**: 모바일 환경에서 화면 좌우가 잘리거나 흔들려 버튼 조작과 가독성이 저하됩니다.
   - **확인 상태**: 확인

2. **Render 콜드스타트 및 API 실패 시 잘못된 API 키 입력 프롬프트 노출**
   - **적발 내용**: Render 백엔드(`/api/generate-card`, `/api/generate-quiz`)가 콜드스타트 지연이나 Gemini 오류(`500`)를 반환하면, `localhost`가 아니라는 이유로 GitHub Pages 정적 사이트용 `prompt('...Gemini API 키...')` 창이 뜹니다.
   - **실제 코드/화면 근거**: [`index.html`](file:///home/pghpgh01/work/agent/dco-dashboard/index.html#L4795-L4812) (`if (window.location.hostname === 'localhost' ...)` 외 모든 호스트에서 `prompt()` 폴백 실행)
   - **사용자에게 미치는 영향**: 정상 운영 중인 Render 사이트에서 일시적 서버 오류가 발생해도 사용자에게 엉뚱한 API 키 입력을 요구합니다.
   - **확인 상태**: 확인

---

#### 👮 3. 보안·출시 경찰
1. **프론트엔드 `localStorage`에 Gemini API 키 평문 저장 가능 경로 존재**
   - **적발 내용**: 폴백 경로에서 사용자가 입력한 `GEMINI_API_KEY`를 `localStorage`에 평문으로 저장합니다.
   - **실제 코드/화면 근거**: [`index.html`](file:///home/pghpgh01/work/agent/dco-dashboard/index.html#L4808) (`localStorage.setItem('dco_gemini_api_key', apiKey)`)
   - **사용자에게 미치는 영향**: 공용 PC나 XSS 취약점 발생 시 브라우저에 저장된 API 키가 탈취될 위험이 있습니다.
   - **확인 상태**: 확인

2. **백엔드 500 오류 응답에 내부 예외(`str(e)`) 직접 노출 및 전체 CORS 허용**
   - **적발 내용**: 모든 주요 API의 `except Exception as e:`에서 `str(e)`를 그대로 클라이언트에 반환하며, `Access-Control-Allow-Origin: *`가 전역 설정되어 있습니다.
   - **실제 코드/화면 근거**: [`server.py`](file:///home/pghpgh01/work/agent/dco-dashboard/server.py#L425) (`Access-Control-Allow-Origin: *`) 및 [`L486, L523, L589, L861, L927, L1321, L1434`](file:///home/pghpgh01/work/agent/dco-dashboard/server.py#L486)
   - **사용자에게 미치는 영향**: 장애 발생 시 내부 호스트명·엔드포인트·파이썬 예외 상세가 외부 사용자에게 그대로 노출됩니다.
   - **확인 상태**: 확인

---

### 2. 반려 사유 TOP 3

1. **모바일 375px 가로 스크롤(오버플로) 발생**
   - 적발 내용: 375px 모바일 화면에서 `scrollWidth: 460px`로 가로 스크롤이 발생함.
   - 난이도: 쉬움
   - 2라운드 통과 조건: `375x812` 뷰포트에서 `document.documentElement.scrollWidth <= window.innerWidth`를 만족하도록 CSS `overflow-x` 및 너비 초과 요소를 수정할 것.

2. **Render 운영 환경에서 서버 오류 시 엉뚱한 API 키 입력 `prompt()` 노출**
   - 적발 내용: `dco-dashboard.onrender.com` / `dco-dashboard-test.onrender.com`에서 백엔드 AI API 실패 시 정적 사이트용 `GEMINI_API_KEY` 입력창이 뜸.
   - 난이도: 쉬움
   - 2라운드 통과 조건: `onrender.com` 도메인에서는 `prompt()` 폴백을 띄우지 않고 명확한 서버 오류 안내 메시지만 표시하며 `localStorage` 키 저장을 차단할 것.

3. **게스트 사용자에게 로그인 전용 AI 기능 사전 안내 부재**
   - 적발 내용: 비회원(GUEST) 상태에서 로그인 전용 AI 버튼이 잠금 표시 없이 노출되어 클릭 후 `alert`로 차단됨.
   - 난이도: 쉬움
   - 2라운드 통과 조건: 비회원 상태에서는 AI 학습실/AI 생성 버튼에 `🔒 로그인 필요` 배지 또는 툴팁을 표시해 클릭 전 구분 가능하게 할 것.

---

### 3. 오늘은 건드리지 않을 것
- `server.py`의 PBKDF2-SHA256 인증 구조 및 Supabase 테이블 스키마(`user_accounts`, `user_memos`, `user_quizzes`, `user_knowledge_cards`) 변경
- `index.html`의 전체 2열 대시보드 레이아웃 전면 개편
- Google Drive + n8n 워크플로 구조 및 `N8N_WEBHOOK_SECRET` 인증 방식 변경
- `generate_gemini()` 모델 목록 및 프롬프트 전면 재작성

---

### 4. 검토 한계
- **실제 테스트한 항목**: `https://dco-dashboard-test.onrender.com/` 데스크톱/모바일(375px) 접속, `scrollWidth` 측정, `index.html`·`server.py`·`.gitignore` 코드 정적 검사
- **미검증 항목**: 로그인 후 실제 375px 모바일 화면에서 `아키텍처 자세히 보기 모달` 및 `메모/퀴즈` 조작 테스트, `n8n` 실제 Google Drive PDF 업로드 트리거 엔드투엔드 테스트, Supabase 네트워크 단절 상황 실측 테스트
