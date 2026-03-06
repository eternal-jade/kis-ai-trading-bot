# 🤝 KIS AI Trading Bot - 기여 가이드

## 👋 먼저 읽어주세요!

이 프로젝트는 오픈소스입니다! 당신의 기여를 환영합니다.

---

## 📋 주요 기여 방법

### 1️⃣ **버그 리포트** 🔍

버그를 발견하시면 다음 정보를 포함하여 GitHub Issue 에 알려주세요:
- 버그 설명 (어떤 상황에서 발생했는지)
- 예상되는 결과 vs 실제 결과
- 스크린샷 또는 로그 (가능하다면)
- 환경 정보 (OS, Python 버전 등)

### 2️⃣ **기능 제안** 💡

새로운 기능이 있으면 기여하세요:
- 어떤 문제 해결을 위한 기능인지 설명
- 사용 사례 및 예시
- 구현 아이디어가 있다면 포함

### 3️⃣ **코드 기여** 🛠️

코드를 개선하고 싶으세요? 다음 절차를 따르세요:

```bash
# 1. Fork 프로젝트
git clone https://github.com/YOUR_USERNAME/kis-ai-trading-bot.git
cd kis-ai-trading-bot

# 2. 새로운 브랜치 생성 (기능명)
git checkout -b feature/amazing-feature

# 3. 변경 사항 적용
# ... code editing ...

# 4. 변경 사항 커밋 (명확한 메시지!)
git commit -m "feat: 추가된 기능 설명"

# 5. 본 브랜치에 푸시
git push origin feature/amazing-feature

# 6. Pull Request 생성
# https://github.com/ORIGINAL_USERNAME/kis-ai-trading-bot/pull/new/main
```

### 4️⃣ **문서 개선** 📖

문서가 부족하거나 개선이 필요하면:
- 오류 수정 요청
- 추가된 예시, 설명
- 번역 작업 (한국어 문서 강화!)

---

## 🔬 코드 컨벤션

### Python 스크립트

```python
# ✅ 좋은 코드
def calculate_sentiment(signals):
    """Calculate overall sentiment score from news signals
    
    Args:
        signals: List of signal dictionaries with 'sentiment' key
        
    Returns:
        float: Sentiment score between -1 and 1
    """
    positive = sum(1 for s in signals if s['sentiment'] == 'positive')
    negative = sum(1 for s in signals if s['sentiment'] == 'negative')
    
    return (positive - negative) / len(signals) if signals else 0.0

# ❌ 나쁜 코드
def calc(s):
    a=0
    b=0
    for i in s:
        if i['s']=='pos': a+=1
        if i['s']=='neg': b+=1
    return (a-b)/len(s)
```

### JavaScript 스크립트

```javascript
// ✅ 좋은 코드
async function calculateStockQuotes(token) {
    try {
        const response = await fetch('/api/stocks', {
            headers: { 'Authorization': `Bearer ${token}` }
        });
        return await response.json();
    } catch (error) {
        console.error('Failed to fetch stock quotes:', error);
        throw error;
    }
}

// ❌ 나쁜 코드
async function getStk(t){
    try{
        let r=await fetch('/api/stocks', {headers:{'Auth':`Bearer ${t}`}});
        return await r.json();
    }catch(e){
        console.log('err');
    }
}
```

### Python 스타일 가이드 (PEP 8)
- 함수명: `snake_case`
- 클래스명: `PascalCase`
- 상수: `UPPER_CASE`
- 줄 길이: 최대 100 자 (권장)
- 빈줄: 두 개 이상 사용하지 않기

---

## 📝 커밋 컨벤션

### Git Commit Messages

```bash
# ✅ 좋은 커밋 메시지
feat: 추가된 AI 예측 모델 학습 기능
fix: KIS API 연결 타임아웃 해결
docs: README.md 문서 업데이트
test: 뉴스 분석 스크립트 테스트 추가
refactor: 코드 리팩토링 및 가독성 개선
chore: 설정 파일 업데이트

# ❌ 나쁜 커밋 메시지
update
fixed
changed
wip
```

### 커밋 유형:
| 접두사 | 설명 | 예시 |
|--------|------|------|
| `feat` | 새 기능 추가 | `feat: add AI sentiment analysis` |
| `fix` | 버그 수정 | `fix: resolve token timeout issue` |
| `docs` | 문서 수정 | `docs: update installation guide` |
| `style` | 코드 스타일 (포맷팅, 세미콜론 등) | `style: remove unused semicolons` |
| `refactor` | 리팩토링 | `refactor: simplify sentiment calculation` |
| `test` | 테스트 추가/수정 | `test: add unit tests for stock quotes` |
| `chore` | 기타 작업 (빌드, 도구 등) | `chore: update package dependencies` |

---

## 🐛 Issue 템플릿

### Bug Report Template

```markdown
**설명:**
어떤 버그가 발생했는지 간결하게 설명하세요.

**재현 방법:**
1. 어떤 파일을 실행하셨나요?
2. 어떤 설정이셨나요?
3. 어떤 오류 메시지를 보셨나요?

**기대하는 동작:**
정상 작동 시 어떻게 되어야 하는지 설명하세요.

**환경 정보:**
- OS: (예: Windows 10, macOS 14)
- Python 버전: (예: 3.9.7)
- Node.js 버전: (있는 경우)

**스크린샷/로그:**
가능하다면 첨부해주세요!
```

### Feature Request Template

```markdown
**기능 요청 주제:**
간단히 어떤 기능이 필요한지 설명하세요.

**이유:**
왜 이 기능이 필요한지, 어떤 문제를 해결할지 설명하세요.

**예시:**
어떤 상황에서 사용할 수 있는지 예시를 들어주세요.

**추가 자료:**
관련 링크나 참고 자료가 있다면 첨부해주세요!
```

---

## 📚 개발 환경 설정

### 기본 요구 사항
- Python 3.8+ 
- Node.js 16+ (스크립트 실행용)
- Git (버전 관리)

### 로컬에서 테스트 방법

```bash
# 1. Fork 후 clone
git clone https://github.com/YOUR_USERNAME/kis-ai-trading-bot.git
cd kis-ai-trading-bot

# 2. 가상환경 생성 (Python)
python -m venv venv
source venv/bin/activate  # Linux/macOS
# or: venv\Scripts\activate  # Windows

# 3. 의존성 설치
pip install -r requirements.txt

# 4. 환경 변수 설정
cp config.env.example .env
# Edit .env with your KIS API credentials

# 5. 테스트 실행
python test_all_features.py

# 6. 코드 포맷팅 (선택사항)
black .
flake8 .
```

---

## 🎯 기여자의 권리

### 당신이 가질 수 있는 권리:
- ✅ 코드를 자유롭게 수정하고 배포 가능 (MIT License)
- ✅ 상업적 사용 가능 (개별 라이선스 구매 시)
- ✅ 커뮤니티 지원 및 피드백 받기
- ✅ 프로젝트 발전에 기여한 것으로 인정받기

### 우리가 요구하는 것:
- ✅ 코드 품질 유지 (PEP 8, ESLint 준수)
- ✅ 명확한 커밋 메시지 작성
- ✅ 테스트 커버리지 유지 또는 향상
- ✅ 다른 기여자를 존중하고 피드백을 수용하기

---

## 📞 문의 및 지원

추가 질문이 있으시면:
- GitHub Issues 에서 질문
- 이메일: contributor@example.com
- Discord 커뮤니티 참여 예정!

---

## 🌟 감사의 말

모든 기여자에게 진심으로 감사드립니다! 당신의 도움이 이 프로젝트를 더 좋게 만듭니다.

**Happy coding! 🚀**