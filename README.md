# AlgoPulse — Personal SNS Algorithm & Real-Time Trend Intelligence

> **안내:** 본 저장소는 **AlgoPulse**의 주요 기능과 실행 화면을 소개하기 위한 **쇼케이스(Showcase) 저장소**입니다. 실제 전체 코드는 별도의 비공개 저장소에서 관리하고 있습니다.

<img width="480" alt="AlgoPulse" src="docs/04_algopulse_arcade_bevel_animated.gif" />


**`Agent-Reach`와 AI를 결합해 내 SNS 계정의 추천 알고리즘을 역분석하고, 실시간 트렌드 기반 콘텐츠 공략 가이드를 도출하는 Zero-Trust 로컬 데스크톱 애플리케이션**

![AlgoPulse 시연 영상](docs/demo.gif)

---

## 1. 프로젝트 개요

**AlgoPulse**는 크리에이터·마케터·리서처가 본인의 SNS 계정에 직접 로그인한 세션을 안전하게 활용해:
1. **내 계정의 홈 추천 피드**(알고리즘이 실제로 나에게 노출하는 콘텐츠)와
2. **관심 분야의 실시간 트렌드 게시물**을 수집·정제한 뒤,
3. **AI 역분석 엔진**(Gemini API / 웹 AI 로그인 세션 브릿지)으로 계정 성향 진단, 바이럴 흥행 공식, 오늘 바로 올릴 콘텐츠 기획안까지 도출하는 **CustomTkinter 기반 모던 데스크톱 앱**입니다.

---

## 2. 실행 화면 미리보기

- **좌측 — SNS 및 AI 연결 허브**: 7개 SNS 채널별 격리 브라우저 `[로그인 연결]`, 연결 상태 배지(`연결됨`/`미연결`), Gemini API 키 / 웹 AI 토글, `[모든 로그인 세션 및 로컬 데이터 완전 초기화]`
- **우측 — 시스템 진단 및 데이터 수집·분석 대시보드**:
  - 상단 `[📂 격리 저장소 열기]` / `[연결 상태 새로고침]` 및 계정·엔진 요약 카드
  - `분석 대상 채널` 선택 필터(드롭다운 단일 선택 + 7개 채널 미니 체크박스 다중 선택) & `30분 주기 실시간 자동 모니터링`
  - 탭 전환 뷰(`[수집 데이터 미리보기]` / `[AI 알고리즘 분석 리포트]`) + `[🔍 리포트 크게 보기]` 모달 + `[💾 .md 파일로 저장]`
  - 하단 실시간 안전 로그(개인 경로·API 키·쿠키 자동 마스킹)

---

## 3. 핵심 아키텍처 및 보안 설계

### 1) Zero-Trust 하이브리드 로컬 격리 저장소 (`security_manager.py`)
- **실행 환경별 자동 경로 분기**:
  - **개발 실행 (`python main.py`)**: 프로젝트 루트 하위 `./local_vault/`에 저장해 `collected_data/`, `reports/` 결과 JSON을 에디터에서 바로 확인할 수 있습니다. (`.gitignore`에 의해 Git 추적에서 완전 제외)
  - **배포 `.exe` 실행 (`getattr(sys, 'frozen', False)`)**: OS 표준 격리 경로인 `%LOCALAPPDATA%\AlgoPulse\local_vault` (POSIX는 `~/.local/share/AlgoPulse/local_vault`)에만 저장해 소스/실행 파일과 완전히 분리합니다.
- **실시간 민감정보 마스킹**: 로그 출력 및 수집 JSON 저장 시 `mask_sensitive_text()`가 Windows/POSIX 사용자 계정명 경로(`C:\Users\***`), API 키(`AIza***`), Bearer 토큰, 쿠키 문자열을 자동으로 마스킹합니다.
- **원클릭 완전 초기화**: `browser_profile/`, `config.json`, `collected_data/`, `reports/`를 즉시 파기하고 초기 상태로 복구합니다.

### 2) 7개 SNS 멀티 인증 & 하이브리드 수집 엔진 (`reach_connector.py`, `data_collector.py`)
- **7대 SNS 채널 격리 로그인**: `X (트위터)`, `YouTube`, `Reddit`, `Instagram`, `TikTok`, `Xiaohongshu (샤오홍슈)`, `Bilibili (빌리빌리)` 전용 `--user-data-dir` 브라우저 창을 제공합니다.
- **하이브리드 세션 상태 검증**: `Agent-Reach` CLI(`agent-reach doctor --json`)와 격리된 `browser_profile/` 내부 SQLite 쿠키 DB(임시 복사본 읽기 방식)를 교차 검증하며, 브라우저가 열려 있어 DB가 잠긴 경우 안내 메시지를 표시합니다.
- **무중단 다중 폴백 수집**: `Agent-Reach` CLI(`read` / `search`) → **Playwright** 격리 프로필(`launch_persistent_context`) DOM 스크롤 추출 → **`yt-dlp`** (`ytsearch`) → **YouTube `ytInitialData`** 파싱까지 단계별 폴백을 지원합니다.

### 3) 하이브리드 AI 알고리즘 역분석 엔진 (`algo_analyzer.py`)
- **모드 A — Gemini API 자동 분석**: `google-genai` SDK로 `gemini-3.5-flash-lite`를 기본 호출하며, `404` / `429` 오류 발생 시 `["gemini-3.5-flash-lite", "gemini-3.8-flash-lite", "gemini-3.8-flash"]` 폴백 체인으로 자동 재시도합니다.
- **모드 B — 웹 AI 로그인 세션 브릿지**: API 키 없이도 분석 프롬프트와 수집 데이터를 클립보드(`pyperclip`)에 복사하고 격리된 웹 AI 창을 열어, 붙여넣은 JSON/마크다운 응답을 파싱해 동일한 리포트로 생성합니다.

---

## 4. 주요 기능

- **7개 SNS 멀티 인증 허브 & 자동 연결 감지**: 주요 글로벌·아시아 SNS 계정을 기본 브라우저와 분리된 `browser_profile/`로 안전하게 연결하며, 로그인 중 2초 간격 실시간 쿠키 폴링 및 브라우저 창 종료 감지를 통해 수동 새로고침 없이 자동으로 `연결됨` 상태로 전환합니다.
- **단일·다중 채널 선택 라우팅**: `CTkOptionMenu` 드롭다운 빠른 단독 선택 및 미니 체크박스 바를 통한 원하는 채널 조합 다중 교차 분석
- **이중 데이터 수집 파이프라인**:
  - 타겟 키워드 미입력 시: **내 계정 홈 추천 피드 순수 알고리즘 집중 수집**(`pure_personal_algorithm`, 최대 22건)
  - 타겟 키워드 입력 시: **내 계정 추천 피드(15건) + 실시간 키워드 트렌드(15건)** 교차 수집
- **4단 AI 알고리즘 역분석 리포트**:
  1. `algorithm_profile`: 주제 편중 비율(%), 핵심 페르소나, 선호 포맷, 타겟 시청자 군집
  2. `viral_patterns`: 상위 노출 제목 후킹 구조·키워드 조합·포맷 패턴 3가지
  3. `trending_opportunities`: 내 계정 알고리즘과 시너지가 나는 급상승 키워드 Top 3
  4. `actionable_ideas`: 오늘 바로 올릴 제목 초안, 후킹 멘트, 썸네일 구도, 추천 해시태그 2가지
- **UX & 자동 모니터링**: 30분 주기 백그라운드 자동 스캔 및 AI 분석 스케줄러, `800x650` 리포트 확대 모달, `.md` 보고서 내보내기, `[📂 격리 저장소 열기]`

---

## 5. 기술 스택

| 구분 | 기술 |
| :--- | :--- |
| **Language & GUI** | Python 3.10+, `customtkinter`, `pillow` |
| **Browser & Scraping** | `Agent-Reach` CLI, `playwright`, `yt-dlp`, `sqlite3` |
| **AI Engine** | `google-genai` (`gemini-3.5-flash-lite` 폴백 체인), `pyperclip` |
| **Packaging & Security** | `PyInstaller` (`--onefile --noconsole`), Zero-Trust Local Vault |

---

## 6. 설치 및 실행 방법

### 방법 1: 일반 사용자 (GitHub Releases `.exe` 다운로드)
1. 저장소의 **Releases** 페이지에서 최신 `AlgoPulse.exe`를 다운로드합니다.
2. Python 설치 없이 `AlgoPulse.exe`를 실행합니다.
   *(모든 로그인 세션과 데이터는 `%LOCALAPPDATA%\AlgoPulse\local_vault`에 안전하게 격리 저장됩니다.)*

### 방법 2: 개발자 로컬 실행
```powershell
# 1. 저장소 클론 및 디렉터리 이동
git clone https://github.com/<your-username>/algo-pulse.git
cd algo-pulse

# 2. 의존성 설치 (Agent-Reach GitHub 아카이브 포함)
pip install -r requirements.txt

# 3. (선택) Playwright 격리 홈 피드 직접 수집용 브라우저 설치
playwright install chromium

# 4. 애플리케이션 실행 (로컬 개발 시 ./local_vault 사용)
python main.py
```

### 방법 3: 단일 실행 파일(`.exe`) 직접 빌드
```powershell
# 소스 트리 내 민감 파일(local_vault/ 등) 부재 및 .gitignore 검증 후 dist/AlgoPulse.exe 생성
python build_exe.py
```

### 기본 사용 흐름
1. 좌측 허브에서 원하는 SNS의 **`[로그인 연결]`**을 눌러 격리 브라우저에서 로그인합니다. *(수동 새로고침 없이 실시간 쿠키 폴링 및 창 종료 감지로 자동 `연결됨` 전환)*
2. 우측 **분석 대상 채널** 필터에서 단일 채널 또는 원하는 다중 채널 조합을 선택하고, 필요 시 타겟 키워드를 입력합니다.
3. **`[📡 내 계정 피드 & 실시간 트렌드 수집 시작]`**으로 데이터를 수집한 뒤 **`[🧠 AI 역분석 실행]`**으로 4단 전략 리포트를 확인·저장(`.md`)합니다.

---

## 7. 프로젝트 폴더 구조

```text
algo-pulse/
├── main.py               # CustomTkinter 데스크톱 GUI, 채널 필터, 30분 자동 모니터링
├── security_manager.py   # 실행 환경별 local_vault 분기, config.json 관리, 민감정보 마스킹
├── reach_connector.py    # 7개 SNS 격리 브라우저 실행 및 CLI/쿠키 하이브리드 상태 점검
├── data_collector.py     # 내 계정 추천 피드 & 키워드 트렌드 수집 및 다중 폴백 엔진
├── algo_analyzer.py      # Gemini API(폴백 체인) & 웹 AI 브릿지 역분석 리포트 생성
├── build_exe.py          # 클린 소스 검증 기반 PyInstaller 단일 .exe 빌드 스크립트
├── requirements.txt      # 의존성 목록 (GitHub Agent-Reach 포함)
├── .gitignore            # local_vault/, browser_profile/, config.json, build/, dist/ 등 제외
├── docs/                 # README 스크린샷 및 시연 미디어 자산
└── README.md             # 프로젝트 문서
```

---

## 8. 라이선스

Copyright (c) 2026 och7905. **All Rights Reserved.**

본 저장소의 모든 문서, 이미지, 시연 GIF 및 관련 AlgoPulse 소프트웨어의 저작권은 **och7905**에게 있으며, 저작권자의 사전 서면 동의 없는 무단 복제, 수정, 재배포 및 상업적 이용을 금지합니다. 자세한 내용은 [LICENSE](./LICENSE) 파일을 참고해 주세요.
