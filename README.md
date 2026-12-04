# My Bot — AI 출근길 브리핑 봇

ROKEY 12기 파이썬 심화 보충반 프로젝트로, 주식 시세와 지역 날씨, 오늘의 운세를 하나의 Slack 브리핑으로 제공하는 Python 기반 서비스입니다. Slack 명령어와 Gemini Function Calling을 활용한 자연어 질의를 지원하며, GitHub Actions를 통해 평일 아침 브리핑을 자동 발송하도록 설계되었습니다.

## 1. 주요 기능

| 기능 | 설명 |
| --- | --- |
| 주가 조회 | Finnhub API를 이용한 종목별 현재가, 등락폭 및 등락률 조회 |
| 날씨 조회 | 기상청 단기예보 API를 이용한 최저·최고 기온, 최대 강수확률, 강수 형태 및 우산 필요 여부 안내 |
| 오늘의 운세 | 생일 기반 별자리 산출 및 날짜 기반 난수 생성으로 하루 동안 동일한 운세 제공 |
| 통합 브리핑 | 주가, 날씨, 운세를 하나의 Slack 메시지로 구성 |
| 자동 발송 | GitHub Actions와 Slack Incoming Webhook을 이용한 평일 오전 6시 30분(KST) 예약 발송 |
| AI 질의응답 | Gemini API 및 Function Calling을 이용해 자연어 질문에 필요한 조회 함수를 선택하고 결과 기반으로 응답 |

## 2. 기술 스택

| 구분 | 기술 |
| --- | --- |
| Language | Python 3.12 (강의 배포 환경 기준) |
| Libraries | requests, python-dotenv, slack-bolt |
| External APIs | Finnhub, 기상청 단기예보, Google Gemini |
| Messaging | Slack Bolt, Socket Mode, Incoming Webhook |
| Automation | GitHub Actions, cron |
| Version Control | Git, GitHub |

## 3. 시스템 아키텍처

```mermaid
flowchart TD
    U[Slack 사용자] -->|Slash Command / App Mention| B[bot.py / Socket Mode]
    B --> S[stock.py]
    B --> R[briefing.py]
    B --> A[agent.py]
    A <-->|Function Calling| L[Gemini API]
    A --> S
    A --> W[weather.py]
    A --> F[fortune.py]
    R --> S
    R --> W
    R --> F
    S --> Q[Finnhub API]
    W --> K[기상청 단기예보 API]
    G[GitHub Actions] --> P[send_briefing.py]
    P --> R
    P -->|Incoming Webhook| C[Slack 채널]
    B -->|응답| U
```

대화형 봇과 예약 발송 기능을 분리합니다. 대화형 봇은 `bot.py`가 실행되는 동안 Socket Mode를 통해 Slack 명령과 멘션에 응답합니다. 예약 브리핑은 GitHub Actions에서 별도로 실행되므로 로컬 PC가 꺼져 있어도 발송할 수 있습니다.

## 4. 프로젝트 구조

아래는 1~5차시 강의 자료를 통합한 기준 구조입니다.

```text
my_bot/
├── .github/
│   └── workflows/
│       └── briefing.yml       # 브리핑 예약 발송 워크플로
├── app/
│   ├── config.py              # 환경 변수 및 로그 관리
│   ├── stock.py               # 주가 조회 및 메시지 포맷팅
│   ├── weather.py             # 기상청 예보 조회 및 데이터 처리
│   ├── fortune.py             # 별자리 및 일일 운세 생성
│   ├── briefing.py            # 통합 브리핑 메시지 생성
│   └── agent.py               # LLM 호출 및 Function Calling
├── samples/
│   └── forecast_20261127.json # 실습용 예보 데이터
├── bot.py                     # Slack 명령어 및 멘션 이벤트 처리
├── send_briefing.py            # 브리핑 발송 스크립트
├── check_*.py                  # 회차별 실습 점검 스크립트
├── .env                       # API 키 및 사용자 설정 (로컬 전용)
├── .gitignore
├── requirements.txt
└── README.md
```

## 5. 설치 및 환경 설정

### 5.1 가상환경 생성

프로젝트 루트 디렉터리에서 실행합니다.

```bash
python3 -m venv .py12_venv
source .py12_venv/bin/activate
```

Windows에서는 다음 명령으로 활성화합니다.

```powershell
.py12_venv\Scripts\activate
```

### 5.2 라이브러리 설치

```bash
python -m pip install -r requirements.txt
```

설치 목록이 준비되지 않았다면 강의에서 사용한 주요 라이브러리를 직접 설치합니다.

```bash
python -m pip install requests python-dotenv slack-bolt
python -m pip freeze > requirements.txt
```

### 5.3 환경 변수 설정

프로젝트 루트에 `.env` 파일을 생성합니다. 아래 값은 설정 예시이며 실제 발급받은 키와 사용자 설정으로 변경해야 합니다.

```dotenv
FINNHUB_API_KEY=YOUR_FINNHUB_API_KEY
SLACK_BOT_TOKEN=xoxb-YOUR_BOT_TOKEN
SLACK_APP_TOKEN=xapp-YOUR_APP_TOKEN
SLACK_WEBHOOK_URL=YOUR_WEBHOOK_URL
KMA_SERVICE_KEY=YOUR_DECODING_KEY
NX=60
NY=127
MY_BIRTHDAY=03-21
MY_SYMBOLS=TSLA,AAPL
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
LLM_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/
LLM_MODEL=gemini-3.5-flash-lite
```

`LLM_MODEL`은 강의 자료의 설정값입니다. 실제 이용 가능한 모델에 맞게 변경할 수 있습니다.

| 설정 | 발급처 및 용도 |
| --- | --- |
| FINNHUB_API_KEY | [Finnhub](https://finnhub.io/) 주가 조회 |
| KMA_SERVICE_KEY | [공공데이터포털](https://www.data.go.kr/) 기상청 단기예보 조회서비스의 Decoding 인증키 |
| SLACK_BOT_TOKEN / SLACK_APP_TOKEN | [Slack API](https://api.slack.com/apps) 봇 인증 및 Socket Mode 연결 |
| SLACK_WEBHOOK_URL | Slack Incoming Webhooks 메시지 전송 |
| GEMINI_API_KEY | [Google AI Studio](https://aistudio.google.com/) LLM 호출 |
| NX / NY | 기상청 예보 격자 좌표 |
| MY_BIRTHDAY / MY_SYMBOLS | 생일(MM-DD) 및 관심 종목(쉼표 구분) |

### 5.4 Slack 앱 설정

1. 프로젝트용 Slack 앱을 생성합니다.
2. Bot Token Scopes에 `commands`, `chat:write`, `app_mentions:read`를 추가합니다.
3. Socket Mode를 활성화하고 App-Level Token을 발급합니다.
4. Slash Commands에 `/stock`, `/briefing`을 등록합니다.
5. Event Subscriptions에서 `app_mention` 이벤트를 등록합니다.
6. 앱을 워크스페이스에 설치(권한 변경 시 재설치)하고 봇을 채널에 초대합니다.
7. Incoming Webhooks를 활성화하고 발송 대상 채널의 Webhook URL을 발급합니다.

## 6. 실행 방법

### 개별 기능 확인

```bash
python -m app.stock
python -m app.weather
python -m app.fortune
```

### Slack 대화형 봇

```bash
python bot.py
```

Slack 채널에서 다음과 같이 사용할 수 있습니다.

| 입력 예시 | 동작 |
| --- | --- |
| `/stock TSLA` | 테슬라 주가 조회 |
| `/stock AAPL` | 애플 주가 조회 |
| `/briefing` | 통합 브리핑 조회 |
| `@봇 오늘 우산 필요해?` | 날씨 데이터를 기반으로 우산 필요 여부 응답 |
| `@봇 테슬라랑 애플 중에 뭐가 더 올랐어?` | 종목별 등락률 조회 및 비교 응답 |

### 브리핑 미리보기 및 발송

```bash
# 실제 Slack 메시지를 보내지 않고 미리보기
python send_briefing.py --dry-run

# Slack 채널에 실제 발송
python send_briefing.py
```

출력 예시 (강의 자료의 예시 데이터이며 실시간 정보가 아닙니다):

```text
☀️ 11월 30일(월) 출근길 브리핑
🌤️ 날씨: 기온 2~13°C | 강수확률 최대 70% | 강수 비 → 우산 꼭 챙기세요
📈 주가: TSLA $412.30 ▼ -3.21 (-0.77%)
🔮 오늘의 운세: 양자리 | 계획보다 직감을 믿어도 좋은 날 (79점, 행운의 색 초록)
```

## 7. 핵심 구현 방식

### API 요청 및 예외 처리

- HTTP 요청의 URL, Method, Parameters/Body, Headers를 구성하고 JSON 응답을 파싱합니다.
- HTTP 상태 코드 및 API 응답 결과를 확인합니다.
- API 키 오류, 네트워크 오류, 잘못된 종목 등의 실패 상황을 처리하고 로그를 남깁니다.
- 조회 함수는 정상 처리 시 `dict`, 실패 시 `None`을 반환하도록 구성하여 다른 기능에서 재사용합니다.

### 날씨 데이터 처리

| 단계 | 처리 내용 |
| --- | --- |
| Selection | 당일 예보와 TMP, POP, PTY 항목 선별 |
| Transformation | 문자열 형태의 기온과 강수확률을 숫자로 변환 |
| Filtering | 비정상 기온 제외 및 강수 형태 중복 제거 |
| Aggregation | 최저·최고 기온, 최대 강수확률 요약 |

강의의 우산 안내 기준은 최대 강수확률 60%입니다. 기상청 발표 시각과 조회 가능 시점을 고려하여 예보 데이터를 요청합니다.

## 8. GitHub Actions 자동 발송

워크플로 경로: `.github/workflows/briefing.yml`

강의 기준 예약 설정:

```yaml
on:
  schedule:
    - cron: '30 6 * * 1-5'
      timezone: 'Asia/Seoul'
  workflow_dispatch:
```

- 월요일~금요일 오전 6시 30분(KST) 실행 예약
- `workflow_dispatch`로 수동 실행 가능
- GitHub Actions에서 Python 환경 구성 및 라이브러리 설치 후 `send_briefing.py` 실행
- 예약 실행은 서비스 상황에 따라 지연될 수 있음

GitHub 저장소의 **Settings → Secrets and variables → Actions**에서 아래 값을 등록합니다.

| 구분 | 이름 |
| --- | --- |
| Repository Secrets | `FINNHUB_API_KEY`, `KMA_SERVICE_KEY`, `SLACK_WEBHOOK_URL` |
| Repository Variables | `NX`, `NY`, `MY_BIRTHDAY`, `MY_SYMBOLS` |

대화형 봇은 로컬 실행 방식이며, 예약 발송 워크플로와 별개입니다.

## 9. 테스트 및 보안

강의에서 제공하는 점검 스크립트로 회차별 기능을 검사할 수 있습니다.

```bash
python check_02.py
python check_03.py
python check_04.py
python check_05.py
```

실제 API 키 없이 샘플 데이터 또는 가짜 AI 응답으로 검사할 수 있는 항목이 포함되어 있습니다.

API 키, Slack 토큰, Webhook URL은 GitHub에 공개하지 않습니다. `.gitignore`에 다음 항목을 포함합니다.

```gitignore
.env
.py12_venv/
__pycache__/
*.pyc
```


## 11. 참고 자료

- ROKey 12기 파이썬 심화 보충반 1~5회차 강의 자료 (2026.11.23~2026.12.02)
- [Finnhub](https://finnhub.io/)
- [Slack API](https://api.slack.com/)
- [공공데이터포털](https://www.data.go.kr/)
- [Google AI Studio](https://aistudio.google.com/)
- [GitHub Actions](https://docs.github.com/actions)

