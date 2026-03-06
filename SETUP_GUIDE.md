# 🚀 KIS AI Trading Bot - 빠른 시작 가이드 (SETUP_GUIDE)

## ⏱️ 5 분 안에 시작하기

### 단계별 설치 및 실행

---

## 1️⃣ **환경 준비** (2 분)

### Python 환경 설치
```bash
# Python 3.8 이상 확인
python --version

# 필요한 패키지 설치
pip install requests pandas numpy beautifulsoup4 python-dotenv
```

### Node.js 환경 설치 (선택사항 - 자동화 스크립트용)
```bash
# Node.js 확인
node --version

# 필요한 경우 설치:
# https://nodejs.org/
```

---

## 2️⃣ **KIS OpenAPI 계정 설정** (1 분)

### API 키 발급
1. [https://openapi.koreainvestment.com](https://openapi.koreainvestment.com) 접속
2. 회원가입 및 로그인
3. "내 애플리케이션" → 앱 키/앱시크릿 재발급
4. API 사용 권한 설정 완료

### 환경 변수 설정
```bash
cd C:\Users\hazel\.openclaw\workspace
cp config.env.example .env
nano .env  # 또는 메모장 열기
```

`.env` 파일에 다음 입력:
```
KIS_APP_KEY=YOUR_APP_KEY_HERE
KIS_APP_SECRET=YOUR_APP_SECRET_HERE
KIS_ACCOUNT=44151557
MAC_MINI_IP=192.168.0.38
REPORTS_DIR=./reports
```

---

## 3️⃣ **Mac Mini 설정** (선택사항, 1 분)

### OpenClaw 설치 및 활성화
```bash
# Mac Terminal 실행
brew install openclaw

cd ~/.openclaw

# Gateway 설정 (LAN 모드)
openclaw gateway configure --mode lan --port 18789
openclaw gateway restart

# 상태 확인
openclaw status
```

### 메인 PC에서 연결 확인
```bash
# Mac Mini IP 확인
ifconfig en0 | grep "inet" | awk '{print $2}'

# 연결 테스트 실행
node check_macmini_connection.js
```

---

## 4️⃣ **시스템 실행** (1 분)

### 기본 트레이딩 시스템
```bash
# 실시간 시세 조회 및 매매 시스템
node kis_realtime_trading.js
```

### 뉴스 분석 및 감정 분석
```bash
# 네이버 증권 뉴스 sentiment 분석
node advanced_news_collector.js
```

### AI 예측 모델 학습
```bash
# AI 패턴 인식 및 미래 가격 예측
node ai_predictive_model.js
```

### 완전 자동화 모드
```bash
# 모든 기능 통합 실행
node kis_full_automatic_trading.js
```

---

## 📊 **생성되는 리포트들**

### 1. 뉴스 분석 리포트
- 파일명: `news_analysis_2026-03-06.md`
- 내용: 시그널 수집, 감정 점수, 매매 추천
- 생성 스크립트: `advanced_news_collector.js`

### 2. 시장 종합 보고서
- 파일명: `kis_market_summary_2026-03-06.md`
- 내용: 정치/경제 이슈, AI 업계 동향, 반도체 전망, 투자 권고사항
- 생성 스크립트: `create_market_report_fixed.js`

### 3. 토큰 발급 로그
- 파일명: `kis_token_result_2026-03-06.log`
- 내용: 토큰 발급 상태, 만료 시간
- 생성 스크립트: `kis_realtime_trading.js`

### 4. AI 예측 리포트
- 파일명: `ai_prediction_2026-03-06_[STOCK].md`
- 내용: 패턴 분석, 가격 예측, 투자 권고사항
- 생성 스크립트: `ai_predictive_model.js`

---

## 🎯 **사용 예시**

### 실시간 시세 조회
```bash
node kis_realtime_trading.js --stocks 005930,000660
```

### 뉴스 분석 실행
```bash
node advanced_news_collector.js --keywords samsung,sk_hynix,semiconductor
```

### Mac Mini 연동 테스트
```bash
node distributed_collaboration_fixed.js
```

### 종합 보고서 생성
```bash
node create_market_report_fixed.js --include ai,semiconductor,policy
```

---

## 🔧 **문제 해결**

### 연결 문제
- **증상:** KIS API 타임아웃 발생
- **해결:** VPN 사용 또는 다른 네트워크 환경 시도
- **지속적 문제:** 16:00 이후 재시도 권장 (서버 부하 감소)

### 토큰 발급 실패
- **증상:** 401, 403 에러 발생
- **해결:** 앱 키/앱시크릿 다시 발급, 계정 권한 확인
- **자동화:** 6 시간마다 자동 재발급 시스템 적용됨

### Mac Mini 연결 불가
- **증상:** TCP 연결 실패
- **해결:** 
  - OpenClaw 상태 확인 (`openclaw status`)
  - Gateway 재시작 (`openclaw gateway restart`)
  - 방화벽 설정 확인

---

## 📚 **추가 문서**

### 상세 가이드
- **[README.md](file://C:\Users\hazel\.openclaw\workspace\README.md)** - 전체 프로젝트 설명 및 사용법
- **[CONTRIBUTING.md](file://C:\Users\hazel\.openclaw\workspace\CONTRIBUTING.md)** - 기여 방법 및 코드 컨벤션
- **[reports_structure.md](file://C:\Users\hazel\.openclaw\workspace\reports_structure.md)** - 리포트 디렉토리 구조 상세 설명
- **[PRICING.md](file://C:\Users\hazel\.openclaw\workspace\PRICING.md)** - 라이선스 및 가격 정보

### 설정 파일
- **[config.env.example](file://C:\Users\hazel\.openclaw\workspace\config.env.example)** - 환경 변수 템플릿
- **[PRO_FEATURES.md](file://C:\Users\hazel\.openclaw\workspace\PRO_FEATURES.md)** - Pro 버전 기능 설명

### 문서화
- **[LICENSE](file://C:\Users\hazel\.openclaw\workspace\LICENSE)** - MIT License (상업적 사용 가능)
- **[requirements.txt](file://C:\Users\hazel\.openclaw\workspace\requirements.txt)** - Python 의존성 목록

---

## 🎁 **Quick Start Cheat Sheet**

```bash
# 1. Clone 및 설정
git clone https://github.com/YOUR_USERNAME/kis-ai-trading-bot.git
cd kis-ai-trading-bot
cp config.env.example .env
# Edit .env with your credentials

# 2. 설치
pip install -r requirements.txt

# 3. 기본 실행
node kis_realtime_trading.js

# 4. Advanced 분석
node advanced_news_collector.js

# 5. Mac Mini 연동 (선택)
openclaw gateway restart && node distributed_collaboration_fixed.js

# 6. 리포트 확인
cat reports/news_analysis_2026-03-06.md
```

---

## 💬 **도움말**

추가 질문이 있으시면:
- 📧 이메일: support@example.com
- 🐛 GitHub Issues: https://github.com/YOUR_USERNAME/kis-ai-trading-bot/issues
- 💬 Discord 커뮤니티 참여 예정!

---

**Happy trading! 🚀📈**