# 🤖 KIS AI Trading Bot - 자동화 매매 시스템

![License](https://img.shields.io/badge/License-MIT-green.svg)
![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)
![Python](https://img.shields.io/badge/python-3.x-yellow.svg)

> AI 기반 자동 매매 시스템 | 실시간 주가 분석 | 뉴스 sentiment 분석 | Mac Mini 분산 처리 지원

## 📋 프로젝트 소개

KIS OpenAPI 를 기반으로 한 완전 자동화 주식 매매 시스템입니다. 인공지능이 시장 동향을 분석하고 매수/매도 신호를 생성합니다.

### ✨ 주요 기능

- ✅ KIS OpenAPI OAuth2 통합
- ✅ 실시간 주가 시세 조회 (삼성전자, SK 하이닉스 등)
- ✅ 네이버 증권 뉴스 sentiment 분석
- ✅ AI 기반 매매 추천 알고리즘 (STRONG_BUY/BUY/HOLD/SELL)
- ✅ Mac Mini 분산 에이전트 협업 시스템 지원
- ✅ 자동 리포트 생성 및 저장

## 🛠️ 설치 방법

### 1. Python 환경 준비

```bash
# 필요한 라이브러리 설치
pip install requests pandas numpy matplotlib

# macOS 사용자의 경우
brew install python3
```

### 2. KIS API 키 발급

[KIS OpenAPI 포털](https://openapi.koreainvestment.com) 에서 다음 작업을 수행하세요:

1. 계정 가입
2. "내 애플리케이션" → 앱 키/앱시크릿 재발급
3. API 사용 권한 설정 완료

### 3. 설정 파일 구성

```bash
# .env 파일을 프로젝트 루트에 생성
cp config.env.example .env
```

`.env` 파일에 다음 정보를 입력:
```
KIS_APP_KEY=YOUR_APP_KEY_HERE
KIS_APP_SECRET=YOUR_APP_SECRET_HERE
KIS_ACCOUNT=44151557
```

## 🚀 실행 방법

### 기본 사용법

```bash
# 실시간 매매 시스템 시작
python kis_realtime_trading.py

# 뉴스 분석 및 감정 분석
python advanced_news_collector.py

# AI 예측 모델 학습 (Mac Mini 연동)
python ai_predictive_model.py

# 완전 자동화 모드
python kis_full_automatic_trading.py
```

### Mac Mini 분산 에이전트 연동

Mac Mini 에서 다음을 설정하세요:

```bash
cd ~/.openclaw
npm install openclaw@latest

# Mac Mini Gateway 활성화 (LAN 모드)
openclaw gateway configure --mode lan --port 18789
openclaw gateway restart

# 상태 확인
openclaw status
```

메인 PC에서 연결:
```bash
# Mac Mini IP 확인
ifconfig en0 | grep "inet" | awk '{print $2}'

# 메인 PC에서 연동 테스트
python distributed_collaboration_fixed.js
```

## 📊 생성되는 리포트

### 뉴스 분석 리포트 (news_analysis_YYYY-MM-DD.md)

```markdown
📊 시그널 수집 현황
✅ 삼성전자 - positive (0.8)
✅ 반도체 - positive (0.8)

🎯 매매 추천: **STRONG_BUY**
신뢰도: HIGH
```

### 시장 종합 보고서 (kis_market_summary_YYYY-MM-DD.md)

```markdown
## 정치/경제 이슈 분석
- 정부 정책 지원 확대 ✅ 긍정적 영향
- 미-중 무역 갈등 지속 ⚠️ 부정적 요소

## AI 업계 동향
- NVIDIA, AMD, Intel 현황 및 전망

## 투자 권고사항
STRONG_BUY / BUY / HOLD / SELL
```

## 🔧 설정 커스터마이징

### 모니터링 종목 추가

`config.json` 파일을 수정:

```json
{
    "monitoring_stocks": {
        "krx": [
            {"code": "005930", "name": "삼성전자"},
            {"code": "000660", "name": "SK 하이닉스"}
        ],
        "us_ai_semi": [
            {"ticker": "NVDA", "name": "NVIDIA Corp."},
            {"ticker": "AMD", "name": "Advanced Micro Devices"},
            {"ticker": "INTC", "name": "Intel Corp."}
        ]
    },
    "news_keywords": [
        "삼성전자", 
        "SK 하이닉스", 
        "반도체", 
        "AI 주식"
    ],
    "ai_trading_settings": {
        "recommendation_threshold": 0.5,
        "confidence_level": "HIGH"
    }
}
```

## 📈 수익 모델 및 라이선스

### License: **상업적 사용 가능**

이 프로젝트는 **MIT License**로 라이선스가 부여됩니다. 개인 및 상업적 사용을 모두 허용합니다.

### 유료 버전 기능 (Pro Version)

기본 무료 버전과 Pro 버전은 다음과 같이 구분됩니다:

| 기능 | 무료 버전 | Pro 버전 |
|------|----------|-----------|
| 실시간 시세 조회 | ✅ | ✅ |
| 뉴스 sentiment 분석 | ✅ | ✅ |
| AI 예측 모델 학습 | ⚠️ 제한적 | ✅ 무제한 |
| Mac Mini 분산 처리 | ❌ | ✅ 지원 |
| API 연동 자동화 | ⚠️ 수동 | ✅ 완전 자동 |
| 커스터마이징 | ⚠️ 제한적 | ✅ 자유 |

### Pro 버전 라이선스 문의

상업적 사용을 원하시면 이메일로 문의하세요:
```
email: your-email@example.com
subject: License Inquiry - KIS AI Trading Bot Pro
body: 프로젝트명, 사용 목적, 예상 사용자 수
```

## 🎯 Roadmap

- [x] v1.0 - KIS OpenAPI 통합 및 실시간 시세 조회
- [x] v2.0 - 뉴스 sentiment 분석 및 매매 추천 알고리즘
- [ ] v2.1 - Mac Mini 분산 에이전트 연동 최적화
- [ ] v2.2 - 실제 자동 매매 실행 기능 추가
- [ ] v3.0 - 웹 UI 대시보드 추가

## ⚠️ 주의사항

본 소프트웨어는 **교육 목적**으로 제공됩니다. 실제 투자 결정은 **사용자의 판단과 책임**에 따릅니다. 투자 위험을 충분히 이해하셔야 합니다.

## 📞 문의 및 지원

프로젝트 관련 질문이 있으시면:
1. GitHub Issues 생성
2. 이메일 문의 (위 링크 참조)
3. Discord 커뮤니티 참여 예정

---

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=yourusername/kis-ai-trading-bot&type=Date)](https://star-history.com/#yourusername/kis-ai-trading-bot&Date)

---

Made with ❤️ by AI Trading Bot Team