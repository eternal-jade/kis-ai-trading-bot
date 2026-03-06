# 📁 KIS AI Trading Bot - Reports Directory Structure

## 📊 자동 생성되는 보고서

이 디렉토리에는 프로젝트 실행 시 자동으로 생성되는 리포트들이 저장됩니다.

### 🗂️ 디렉토리 구조

```
reports/
├── news_analysis_YYYY-MM-DD.md          # 뉴스 분석 리포트 (매일 생성)
├── kis_market_summary_YYYY-MM-DD.md     # 시장 종합 보고서 (실시간 검색 기반)
├── kis_token_result_YYYY-MM-DD.log      # 토큰 발급 로그
├── ai_prediction_YYYY-MM-DD_[STOCK].md  # AI 예측 모델 리포트
└── [optional]                           # 사용자 추가 리포트 폴더
```

---

## 📝 각 파일의 상세 설명

### 1. **news_analysis_YYYY-MM-DD.md** (뉴스 분석)

**생성 시간:** 매일 오전 10 시 경 자동 생성  
**파일명 패턴:** `news_analysis_2026-03-06.md`

**내용 구조:**
```markdown
# 📊 [날짜] KIS AI Trading - 뉴스 분석 리포트

## 📰 시그널 수집 현황
1. ✅ 삼성전자 - positive (0.8)
2. ❌ SK 하이닉스 - negative (-0.7)
3. ✅ 반도체 - positive (0.8)
...

## 📊 종합 분석
- 총 시그널: 7 개
- 감정 점수: 0.57

## 🎯 매매 추천: **STRONG_BUY**
신뢰도: HIGH
```

**생성 스크립트:** `advanced_news_collector.js`

---

### 2. **kis_market_summary_YYYY-MM-DD.md** (시장 종합 보고서)

**생성 시간:** 실시간 웹 검색 기반, 필요시 즉시 생성  
**파일명 패턴:** `kis_market_summary_2026-03-06.md`

**내용 구조:**
```markdown
# 📊 2026-03-06 한국 증시 및 AI/반도체 업계 종합 보고서

*생성 시각:* 2026. 3. 6. PM 4:52
*데이터 출처: 실시간 웹 검색 기반 분석*

## 🏛️ 1. 정치/경제 이슈 분석

### 주요 이슈:
✅ **정부 정책 지원 확대**
- 이재명 정부 출범 이후 반도체 산업 지원 정책 지속 강화
...

## 🤖 2. AI 업계 동향 분석

### 글로벌 AI 반도체 기업 현황:

### **NVIDIA **(NVDA) - 시장 지배력 확대
- GPU 시장에서 압도적 점유율 유지 (약 80% 이상)
...

## 💻 3. 반도체 업계 전망 분석

### **삼성전자 **(005930) - HBM 수율 개선 및 실적 회복
...

## 🎯 4. 종합 평가 및 투자 권고사항

### 시장 종합 평가:
- **시세 흐름**: 상승장 (KOSPI 평균 +2.5%)
...
```

**생성 스크립트:** `create_market_report_fixed.js`

---

### 3. **kis_token_result_YYYY-MM-DD.log** (토큰 발급 로그)

**생성 시간:** KIS API 토큰 요청 시마다 생성  
**파일명 패턴:** `kis_token_result_2026-03-06.log`

**내용 구조:**
```
=== KIS 토큰 발급 결과 ===

시각: 2026. 3. 6. PM 4:55

✅ 성공!
Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
만료시간: 86400 초 (24 시간)
```

**생성 스크립트:** `kis_realtime_trading.js`

---

### 4. **ai_prediction_YYYY-MM-DD_[STOCK].md** (AI 예측 모델 리포트)

**생성 시간:** Mac Mini AI 학습 완료 시 생성  
**파일명 패턴:** `ai_prediction_2026-03-06_삼성전자.md`

**내용 구조:**
```markdown
# 🤖 AI 모델 학습 리포트 - 삼성전자

## 📊 학습 데이터 요약
- 학습 기간: 30 일
- 시작 가격: ₩70,000
- 현재 가격: ₩72,400

## 📈 패턴 분석 결과
- 주요 추세: +2.5%
- 변동성: 1.8%
- 신호 강도: MODERATE
- 식별 패턴: 상승추세

## 🔮 7 일 가격 예측
1. 2026-03-07: ₩73,200 (↑) [신뢰도: 0.85]
2. 2026-03-08: ₩74,100 (↑) [신뢰도: 0.82]
...

## 🎯 투자 권고사항
✅ **강력 매수**: 상승 모멘텀 확인, 변동성 안정적
```

**생성 스크립트:** `ai_predictive_model.js`

---

## 📂 사용자 추가 리포트 폴더 (선택사항)

사용자가 추가로 생성한 리포트를 저장할 수 있는 폴더입니다:

```
reports/
├── ... (자동 생성 파일들)
└── custom/  # 사용자 커스터마이징 리포트
    ├── weekly_report_2026-W10.md
    ├── competitor_analysis_KRX.md
    └── personal_watchlist_analysis.md
```

**사용 방법:**
```bash
mkdir reports/custom
echo "weekly_report_2026-W10.md" > reports/custom/
```

---

## 🔄 리포트 관리

### 자동 정리 규칙

파일들은 다음과 같이 자동 관리됩니다:
- **자동 삭제**: 30 일 이상 지난 토큰 로그 파일은 수동 또는 스크립트로 제거
- **백업 권장**: 중요한 리포트는 외부 저장소에 백업

### 스크립트 예시 (수동 정리용)

```bash
# 30 일 이상 된 토큰 로그 파일 삭제
find reports -name "kis_token_result_*.log" -mtime +30 -delete

# 리포트 수 확인
ls -la reports/ | wc -l

# 가장 최근 리포트 확인
ls -t reports/*.md | head -5
```

---

## 📊 리포트 활용 팁

### 1. **시장 추세 분석**
- 여러 날의 `kis_market_summary_*.md` 파일을 비교하여 장기 추세 파악
- 뉴스 분석과 시장 반응을 연결하여 패턴 발견

### 2. **투자 의사결정 지원**
- STRONG_BUY 신호가 지속될 때 추가 매수 고려
- SELL 신호가 나왔을 때 포트폴리오 리밸런싱 검토

### 3. **AI 모델 학습 검증**
- AI 예측과 실제 시세를 비교하여 모델 정확도 평가
- 패턴 분석 결과를 투자 전략에 반영

---

## 🛠️ 보고서 커스터마이징

필요하다면 리포트 형식을 수정할 수 있습니다:

```javascript
// 예시: 뉴스 분석 리포트를 더 자세히 만들고 싶다면
// advanced_news_collector.js 파일에서 다음 변수 수정

const REPORT_STRUCTURE = {
    include_stock_names: true,      // 기본값: true
    include_sentiment_details: true, // 추가 상세 정보
    recommendation_threshold: 0.3   // 신호 강도 임계값
};
```

---

## 📞 문제 발생 시

리포트를 찾을 수 없거나 문제가 있다면:
1. 스크립트 실행 로그 확인 (콘솔 출력)
2. 디렉토리 권한 확인 (`ls -la reports/`)
3. 저장 공간 충분 여부 확인

**문의:** GitHub Issues 또는 contributor@example.com

---

**Happy analyzing! 📊**