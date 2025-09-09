# Cluefin 사용법 완전 가이드

## 📋 목차

1. [시작하기 전에](#-시작하기-전에)
2. [환경 설정](#-환경-설정)
3. [기본 사용법](#-기본-사용법)
4. [대화형 조회 시스템](#-대화형-조회-시스템)
5. [고급 분석 기능](#-고급-분석-기능)
6. [실전 활용 예제](#-실전-활용-예제)
7. [문제 해결](#-문제-해결)
8. [팁과 요령](#-팁과-요령)

---

## 🚀 시작하기 전에

### 필요한 계정 및 API 키

Cluefin을 완전히 활용하기 위해서는 다음 서비스의 API 키가 필요합니다:

#### 1. 키움증권 OpenAPI (필수)
- **목적**: 실시간 주식 데이터, 계좌 정보, 주문 실행
- **신청 방법**: 키움증권 계좌 개설 후 OpenAPI 사용 신청
- **신청 링크**: [키움 OpenAPI 포털](https://apiportal.kiwoom.com/)
- **필요 정보**: `KIWOOM_APP_KEY`, `KIWOOM_SECRET_KEY`

#### 2. OpenAI API (선택사항 - AI 분석용)
- **목적**: AI 기반 시장 분석 및 자연어 설명
- **신청 방법**: OpenAI 웹사이트에서 API 키 발급
- **신청 링크**: [OpenAI API](https://openai.com/api/)
- **필요 정보**: `OPENAI_API_KEY`

#### 3. 한국거래소(KRX) API (선택사항)
- **목적**: 시장 통계, 지수 정보
- **신청 방법**: KRX 데이터 포털에서 신청
- **필요 정보**: `KRX_AUTH_KEY`

### 기능별 API 키 요구사항

| 기능 | 키움증권 | OpenAI | KRX |
|------|----------|---------|-----|
| 기본 주식 정보 조회 | ✅ 필수 | ❌ | ❌ |
| 실시간 차트 데이터 | ✅ 필수 | ❌ | ❌ |
| AI 분석 | ✅ 필수 | ✅ 필수 | ❌ |
| ML 예측 | ✅ 필수 | ❌ | ❌ |
| 시장 통계 | ❌ | ❌ | ✅ 권장 |

---

## ⚙️ 환경 설정

### 1. 시스템 요구사항

```bash
# Python 버전 확인 (3.10 이상 필요)
python --version

# 시스템 패키지 설치 (macOS)
brew install ta-lib lightgbm

# 시스템 패키지 설치 (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install build-essential
sudo apt-get install libta-lib-dev
```

### 2. 프로젝트 설치

```bash
# 1. 저장소 클론
git clone https://github.com/kgcrom/cluefin.git
cd cluefin

# 2. 가상환경 생성 및 활성화
uv venv --python 3.10
source .venv/bin/activate  # Linux/macOS
# 또는
.venv\Scripts\activate     # Windows

# 3. 의존성 설치
uv sync --all-packages

# 4. 설치 확인
uv run cluefin-cli --version
```

### 3. 환경 변수 설정

```bash
# 환경 파일 생성
cp apps/cluefin-cli/.env.sample .env

# .env 파일 편집
vim .env  # 또는 원하는 에디터 사용
```

**.env 파일 예제**:
```env
# 키움증권 API (필수)
KIWOOM_APP_KEY=your_kiwoom_app_key_here
KIWOOM_SECRET_KEY=your_kiwoom_secret_key_here
KIWOOM_BASE_URL=https://openapi.kiwoom.com

# OpenAI API (AI 분석용 - 선택사항)
OPENAI_API_KEY=your_openai_api_key_here

# KRX API (시장 데이터용 - 선택사항)
KRX_AUTH_KEY=your_krx_auth_key_here

# 캐시 설정
CACHE_DIR=.cache
CACHE_TTL=3600

# 로깅 설정
LOG_LEVEL=INFO
LOG_DIR=logs
```

### 4. 설정 확인

```bash
# 기본 테스트 (인터넷 연결 불필요)
uv run pytest -m "not integration" --tb=short

# CLI 도움말 확인
uv run cluefin-cli --help
uv run cluefin-cli analyze --help
uv run cluefin-cli inquiry --help
```

---

## 📖 기본 사용법

### CLI 명령어 구조

Cluefin CLI는 두 가지 주요 명령어를 제공합니다:

```bash
cluefin-cli
├── analyze    # 개별 종목 분석
└── inquiry    # 대화형 시장 탐색
```

### 1. analyze 명령어 - 개별 종목 분석

#### 기본 구문
```bash
cluefin-cli analyze [OPTIONS] STOCK_CODE
```

#### 사용 가능한 옵션
- `-c, --chart`: 터미널 차트 표시
- `-a, --ai-analysis`: AI 기반 분석 포함
- `-m, --ml-predict`: ML 기반 가격 예측
- `-f, --feature-importance`: 기본 특성 중요도 표시
- `-s, --shap-analysis`: 상세 SHAP 분석 및 설명

#### 예제 명령어들

```bash
# 기본 분석 (삼성전자)
cluefin-cli analyze 005930

# 차트와 함께 분석
cluefin-cli analyze 005930 --chart

# AI 분석 포함
cluefin-cli analyze 005930 --ai-analysis

# ML 예측과 기본 특성 중요도
cluefin-cli analyze 005930 --ml-predict --feature-importance

# 모든 기능을 포함한 종합 분석
cluefin-cli analyze 005930 --chart --ai-analysis --ml-predict --shap-analysis
```

### 2. inquiry 명령어 - 대화형 조회

#### 기본 사용법
```bash
# 대화형 메뉴 시작
cluefin-cli inquiry
```

이 명령어는 메뉴 기반 인터페이스를 시작하여 다음 기능들을 제공합니다:
- **순위정보**: 거래량 순위, 외국인 매매 동향
- **업종정보**: 섹터 성과 및 투자자 동향
- **종목정보**: 개별 종목 상세 분석

---

## 🔍 대화형 조회 시스템

### 메뉴 구조

```
📊 Cluefin 대화형 조회 시스템
├── 📈 순위정보 조회
│   ├── 거래량 상위 종목
│   ├── 상승률 상위 종목
│   ├── 외국인 매수 상위
│   └── 기관 매수 상위
├── 🏭 업종정보 조회
│   ├── 업종별 등락률
│   ├── 업종별 거래대금
│   └── 업종별 투자자 동향
├── 📊 종목정보 조회
│   ├── 개별 종목 상세정보
│   ├── 재무 정보
│   └── 기술적 지표
└── ⚙️ 설정
    ├── API 키 확인
    └── 캐시 관리
```

### 실행 예제

```bash
$ cluefin-cli inquiry
```

**화면 출력 예제**:
```
Cluefin CLI - Korean Stock Analysis Tool
Use --help to see available commands

🎯 Cluefin 대화형 조회 시스템에 오신 것을 환영합니다!

원하는 기능을 선택하세요:
  📊 종목 정보 조회
  📈 순위 정보 조회  
  🏭 섹터 정보 조회
  ⚙️  설정
  ❌ 종료

선택: 
```

### 종목 정보 조회 워크플로우

1. **종목 선택**
   ```
   종목코드를 입력하세요 (예: 005930): 005930
   ```

2. **정보 표시**
   ```
   ┌─────────────────────────────────────────┐
   │           📈 삼성전자 (005930) 기본 정보          │
   ├─────────────────────────────────────────┤
   │ 종목명      │ 삼성전자                     │
   │ 종목코드    │ 005930                      │
   │ 현재가      │ 71,000원                    │
   │ 전일대비    │ ▲ 1,000원 (+1.43%)          │
   │ 거래량      │ 12,345,678주                │
   │ 시가총액    │ 4,235,000억원               │
   └─────────────────────────────────────────┘
   ```

3. **추가 분석 옵션**
   ```
   추가로 원하는 분석을 선택하세요:
   • 기술적 분석 보기
   • 재무 정보 보기
   • ML 예측 실행
   • AI 분석 실행
   • 돌아가기
   ```

### 순위 정보 조회

```
📈 순위 정보 메뉴

원하는 순위 정보를 선택하세요:
• 거래량 상위 20개 종목
• 상승률 상위 20개 종목
• 하락률 상위 20개 종목
• 외국인 매수 상위 종목
• 기관 매수 상위 종목

선택: 거래량 상위 20개 종목
```

**출력 예제**:
```
┌──────────────────────────────────────────────────────────────┐
│                    📊 거래량 상위 20개 종목                      │
├──────┬─────────────┬──────────┬──────────┬────────────────────┤
│ 순위  │    종목명     │   현재가   │ 전일대비  │      거래량          │
├──────┼─────────────┼──────────┼──────────┼────────────────────┤
│  1   │ 삼성전자      │  71,000   │ +1.43%   │   12,345,678주     │
│  2   │ SK하이닉스    │ 125,500   │ -0.79%   │    8,765,432주     │
│  3   │ NAVER        │ 185,000   │ +2.15%   │    6,543,210주     │
└──────┴─────────────┴──────────┴──────────┴────────────────────┘
```

---

## 🚀 고급 분석 기능

### 1. 머신러닝 예측

ML 예측 기능은 150+ 기술적 지표를 사용하여 다음 거래일의 주가 방향을 예측합니다.

```bash
# ML 예측 실행
cluefin-cli analyze 005930 --ml-predict
```

**출력 예제**:
```
🤖 ML 예측 결과
┌─────────────┬──────────────────────────┐
│ 항목         │ 값                        │
├─────────────┼──────────────────────────┤
│ 예측 방향    │ 🚀 상승                   │
│ 신뢰도       │ 67.3%                    │
│ 모델 정확도  │ 61.2%                    │
│ 예측 일자    │ 2024-12-02               │
└─────────────┴──────────────────────────┘

주요 상승 요인:
• RSI(14): 45.2 (중립적 수준에서 상승 여력)
• MACD: 긍정적 신호 확인
• 볼린저 밴드: 하단 근처에서 반등 시도

주요 하락 위험:
• 거래량: 평균 대비 70% 수준 (관심도 저조)
• 이동평균: 20일선 근처 저항
```

### 2. SHAP 분석

SHAP 분석은 ML 예측의 근거를 상세히 설명합니다.

```bash
# SHAP 분석 포함
cluefin-cli analyze 005930 --ml-predict --shap-analysis
```

**출력 예제**:
```
🔍 SHAP 예측 설명 분석

기준값 (평균 예측): 50.0%
현재 예측값: 67.3%

상승 기여 요인 (상위 10개):
┌─────────────────────┬──────────┬─────────────┬──────────┐
│      특성명          │   현재값  │  SHAP 기여도 │ 영향도   │
├─────────────────────┼──────────┼─────────────┼──────────┤
│ RSI_14              │   45.2   │    +8.7%    │ ████████ │
│ MACD_histogram      │    0.12  │    +5.3%    │ █████    │
│ bollinger_position  │    0.23  │    +4.1%    │ ████     │
│ volume_sma_ratio    │    0.85  │    +3.2%    │ ███      │
│ price_momentum_5    │    1.02  │    +2.8%    │ ███      │
└─────────────────────┴──────────┴─────────────┴──────────┘

하락 기여 요인 (상위 5개):
┌─────────────────────┬──────────┬─────────────┬──────────┐
│      특성명          │   현재값  │  SHAP 기여도 │ 영향도   │
├─────────────────────┼──────────┼─────────────┼──────────┤
│ sma_20_slope        │   -0.15  │    -2.1%    │ ██       │
│ volatility_30       │    0.28  │    -1.5%    │ █        │
│ williams_r          │   -65.3  │    -1.2%    │ █        │
└─────────────────────┴──────────┴─────────────┴──────────┘

💡 해석:
• RSI가 45.2로 과매도 수준 근처에서 반등 신호
• MACD 히스토그램이 양수로 전환되며 모멘텀 개선
• 볼린저 밴드 하단 근처에서 매수 신호
• 하지만 20일 이동평균 기울기가 음수로 중기 추세는 약세
```

### 3. AI 분석

OpenAI GPT-4를 활용한 시장 분석 및 투자 인사이트를 제공합니다.

```bash
# AI 분석 실행
cluefin-cli analyze 005930 --ai-analysis
```

**출력 예제**:
```
🧠 AI 투자 분석 결과

📊 현재 시장 상황 분석:
삼성전자는 현재 71,000원에서 거래되고 있으며, 전일 대비 1.43% 상승했습니다. 
반도체 업황 회복에 대한 기대감이 주가에 긍정적으로 작용하고 있는 것으로 보입니다.

🔍 기술적 분석 관점:
• RSI 45.2는 중립적 수준으로 과매수/과매도 구간을 벗어남
• MACD가 신호선을 상향 돌파하며 단기 모멘텀 개선
• 거래량은 평균 대비 다소 저조하여 상승 동력 제한적

💰 투자 의견:
단기적으로는 기술적 반등 가능성이 있으나, 거래량 부족으로 인해 
상승폭은 제한적일 것으로 예상됩니다. 70,000원 지지선 확인 후 
분할 매수 전략을 고려해볼 수 있습니다.

⚠️ 주요 리스크:
• 글로벌 반도체 수요 불확실성
• 중국 경제 회복 속도
• 환율 변동성

📅 주요 일정:
• 12월 15일: 4분기 예비실적 발표 예정
• 1월 30일: 정기주주총회
```

### 4. 터미널 차트

ASCII 기반 터미널 차트로 주가 동향을 시각화합니다.

```bash
# 차트 표시
cluefin-cli analyze 005930 --chart
```

**출력 예제**:
```
📊 삼성전자 주가 차트 (최근 60일)

     74000 ┤                                    ╭─╮                     
     73000 ┤                                 ╭──╯ ╰─╮                   
     72000 ┤                               ╭─╯      ╰─╮                 
     71000 ┤                             ╭─╯          ╰─╮ ●             
     70000 ┤                           ╭─╯              ╰─╮             
     69000 ┤                         ╭─╯                  ╰─╮           
     68000 ┤                       ╭─╯                      ╰─╮         
     67000 ┤                     ╭─╯                          ╰─╮       
     66000 ┤                   ╭─╯                              ╰─╮     
     65000 ┤                 ╭─╯                                  ╰─╮   
     64000 ┤               ╭─╯                                      ╰─╮ 
     63000 ┼─────────────╭─╯                                          ╰
           └┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬
           10-01 10-15 11-01 11-15 12-01 12-15 01-01 01-15 02-01 02-15 03

범례:
● 현재가 (71,000원)
━ 5일 이동평균선
━ 20일 이동평균선

거래량:
     15M ┤     ●                                              
     10M ┤   ● │ ●     ●                                      
      5M ┤ ● │ │ │ ● ● │ ●   ● ●                              
        └┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬
```

---

## 💼 실전 활용 예제

### 시나리오 1: 일일 시장 점검

매일 아침 주요 종목들을 빠르게 점검하는 루틴:

```bash
# 1. 코스피 대형주 점검
cluefin-cli analyze 005930 --chart --ml-predict  # 삼성전자
cluefin-cli analyze 000660 --chart --ml-predict  # SK하이닉스  
cluefin-cli analyze 035720 --chart --ml-predict  # 카카오

# 2. 관심 종목 AI 분석
cluefin-cli analyze 005490 --ai-analysis  # POSCO홀딩스
cluefin-cli analyze 006400 --ai-analysis  # 삼성SDI

# 3. 대화형 순위 정보 확인
cluefin-cli inquiry
# → 순위정보 → 거래량 상위 20개 종목
```

### 시나리오 2: 종목 발굴 및 심화 분석

새로운 투자 아이디어를 찾고 검증하는 과정:

```bash
# 1. 대화형 시스템으로 시장 탐색
cluefin-cli inquiry
# → 섹터 정보 → 업종별 등락률
# → 순위 정보 → 외국인 매수 상위

# 2. 발견한 종목 기본 분석
cluefin-cli analyze 123456 --chart

# 3. 심화 분석 (모든 기능 활용)
cluefin-cli analyze 123456 --chart --ai-analysis --ml-predict --shap-analysis

# 4. 동일 섹터 타 종목과 비교
cluefin-cli analyze 234567 --chart --ml-predict
cluefin-cli analyze 345678 --chart --ml-predict
```

### 시나리오 3: 포트폴리오 모니터링

보유 종목들의 상태를 정기적으로 점검:

```bash
#!/bin/bash
# 포트폴리오 모니터링 스크립트 (portfolio_check.sh)

echo "=== 일일 포트폴리오 점검 ==="
echo "날짜: $(date)"

# 주요 보유 종목들
STOCKS=("005930" "000660" "035720" "005490" "096770")

for stock in "${STOCKS[@]}"; do
    echo "----------------------------------------"
    echo "🔍 분석 중: $stock"
    cluefin-cli analyze $stock --ml-predict --feature-importance
    echo
done

echo "=== 점검 완료 ==="
```

실행:
```bash
chmod +x portfolio_check.sh
./portfolio_check.sh
```

### 시나리오 4: 특정 이벤트 대응

실적 발표, 뉴스 등 특정 이벤트 발생 시 신속한 분석:

```bash
# 긴급 상황 대응 - 삼성전자 실적 발표 직후
echo "🚨 긴급 분석: 삼성전자 실적 발표 대응"

# 1. 즉시 현재 상황 파악
cluefin-cli analyze 005930 --chart

# 2. AI 분석으로 실적 영향 평가  
cluefin-cli analyze 005930 --ai-analysis

# 3. ML 예측으로 향후 전망 확인
cluefin-cli analyze 005930 --ml-predict --shap-analysis

# 4. 동종업계 영향 확인
cluefin-cli analyze 000660 --chart --ml-predict  # SK하이닉스
```

---

## 🔧 문제 해결

### 자주 발생하는 오류들

#### 1. API 키 관련 오류

**오류 메시지**:
```
❌ 인증 오류: 유효하지 않은 API 키입니다
```

**해결 방법**:
```bash
# 1. .env 파일 확인
cat .env | grep KIWOOM

# 2. API 키 형식 확인 (공백, 특수문자 등)
# 3. 키움증권 포털에서 API 키 상태 확인
# 4. 환경 변수 다시 로드
source .env
```

#### 2. 네트워크 연결 오류

**오류 메시지**:
```
❌ 네트워크 연결 실패: Connection timeout
```

**해결 방법**:
```bash
# 1. 인터넷 연결 상태 확인
ping google.com

# 2. 키움 API 서버 상태 확인
curl -I https://openapi.kiwoom.com

# 3. 방화벽 설정 확인
# 4. VPN 사용 중인 경우 VPN 해제 후 재시도
```

#### 3. 종목코드 오류

**오류 메시지**:
```
❌ 잘못된 종목코드: 종목코드는 6자리 숫자여야 합니다
```

**해결 방법**:
```bash
# 올바른 형식 예제
cluefin-cli analyze 005930  # ✅ 정확 (삼성전자)
cluefin-cli analyze 5930    # ❌ 틀림 (앞에 0 필요)
cluefin-cli analyze 005930A # ❌ 틀림 (숫자만 가능)

# 종목코드 확인 방법
# 1. 한국거래소 종목코드 검색
# 2. 증권사 HTS/MTS에서 확인
# 3. 네이버 금융, 다음 금융에서 확인
```

#### 4. 의존성 설치 오류

**TA-Lib 설치 오류**:
```bash
# macOS
brew install ta-lib

# Ubuntu/Debian  
sudo apt-get install libta-lib-dev

# 설치 확인
python -c "import talib; print('TA-Lib 설치 완료')"
```

**LightGBM 설치 오류**:
```bash
# macOS
brew install lightgbm

# pip로 설치
pip install lightgbm

# 설치 확인
python -c "import lightgbm; print('LightGBM 설치 완료')"
```

### 성능 최적화

#### 1. 캐시 활용

```bash
# 캐시 디렉토리 확인
ls -la .cache/

# 캐시 통계 보기
du -sh .cache/

# 오래된 캐시 정리 (7일 이상)
find .cache -type f -mtime +7 -delete
```

#### 2. 로그 관리

```bash
# 로그 디렉토리 확인
ls -la logs/

# 로그 레벨 조정 (환경 변수)
export LOG_LEVEL=WARNING  # 덜 상세한 로그

# 오래된 로그 정리
find logs -name "*.log" -mtime +30 -delete
```

#### 3. 메모리 사용량 최적화

```bash
# 메모리 사용량 모니터링
python -c "
import psutil
import os
process = psutil.Process(os.getpid())
print(f'메모리 사용량: {process.memory_info().rss / 1024 / 1024:.1f} MB')
"

# 대용량 분석 시 배치 크기 조정
# (ML 예측에서 한 번에 처리하는 데이터 양 제한)
export BATCH_SIZE=1000
```

---

## 💡 팁과 요령

### 효율적인 사용법

#### 1. 별칭(Alias) 설정

자주 사용하는 명령어들을 짧게 만들어 생산성 향상:

```bash
# ~/.bashrc 또는 ~/.zshrc에 추가
alias cfa='cluefin-cli analyze'
alias cfi='cluefin-cli inquiry'
alias cfml='cluefin-cli analyze --ml-predict --shap-analysis'
alias cfai='cluefin-cli analyze --ai-analysis'
alias cfaio='cluefin-cli analyze --chart --ai-analysis --ml-predict --shap-analysis'

# 사용 예제
cfa 005930 --chart           # 기본 분석
cfml 005930                  # ML 예측
cfai 005930                  # AI 분석  
cfaio 005930                 # 종합 분석
```

#### 2. 자주 분석하는 종목 스크립트

```bash
# 관심종목 일괄 분석 스크립트
cat > analyze_watchlist.sh << 'EOF'
#!/bin/bash

# 관심 종목 리스트
WATCHLIST=(
    "005930"  # 삼성전자
    "000660"  # SK하이닉스
    "035720"  # 카카오
    "005490"  # POSCO홀딩스
    "006400"  # 삼성SDI
)

echo "📊 관심 종목 일괄 분석 시작"
echo "=========================="

for stock in "${WATCHLIST[@]}"; do
    echo "🔍 분석 중: $stock"
    cluefin-cli analyze $stock --ml-predict --feature-importance
    echo "------------------------"
done

echo "✅ 분석 완료"
EOF

chmod +x analyze_watchlist.sh
./analyze_watchlist.sh
```

#### 3. 결과 저장 및 공유

```bash
# 분석 결과를 파일로 저장
cluefin-cli analyze 005930 --chart --ai-analysis > analysis_005930_$(date +%Y%m%d).txt

# 여러 종목 분석 결과 비교
{
    echo "=== 삼성전자 ==="
    cluefin-cli analyze 005930 --ml-predict
    echo -e "\n=== SK하이닉스 ==="  
    cluefin-cli analyze 000660 --ml-predict
    echo -e "\n=== 카카오 ==="
    cluefin-cli analyze 035720 --ml-predict
} > semiconductor_analysis_$(date +%Y%m%d).txt
```

#### 4. 정기 분석 자동화

cron을 사용한 정기 분석:

```bash
# crontab 편집
crontab -e

# 매일 오전 9시에 주요 종목 분석
0 9 * * 1-5 /path/to/cluefin/analyze_watchlist.sh > /path/to/logs/daily_analysis.log 2>&1

# 매주 월요일 오전 8시에 시장 전체 동향 분석
0 8 * * 1 /usr/local/bin/cluefin-cli inquiry > /path/to/logs/weekly_market.log 2>&1
```

### 고급 활용 팁

#### 1. 다양한 분석 조합

```bash
# 기술적 분석 중심
cluefin-cli analyze 005930 --chart --ml-predict

# 펀더멘털 중심  
cluefin-cli analyze 005930 --ai-analysis

# 종합 분석 (모든 기능)
cluefin-cli analyze 005930 --chart --ai-analysis --ml-predict --shap-analysis

# 빠른 스크리닝 (ML만)
cluefin-cli analyze 005930 --ml-predict
```

#### 2. 섹터별 분석 전략

```bash
# 반도체 섹터 분석
echo "🔬 반도체 섹터 분석"
for stock in 005930 000660 042700; do
    echo "--- $stock ---"
    cluefin-cli analyze $stock --ml-predict --feature-importance
done

# 바이오 섹터 분석  
echo "🧬 바이오 섹터 분석"
for stock in 207940 326030 145720; do
    echo "--- $stock ---"
    cluefin-cli analyze $stock --ai-analysis
done
```

#### 3. 시장 상황별 대응

```bash
# 급락장 대응 - AI 분석 중심
echo "📉 급락장 대응 분석"
cluefin-cli analyze 005930 --ai-analysis --ml-predict

# 박스권 시장 - 기술적 분석 중심  
echo "📊 박스권 기술적 분석"
cluefin-cli analyze 005930 --chart --ml-predict --shap-analysis

# 강세장 - 모멘텀 확인
echo "📈 강세장 모멘텀 분석"
cluefin-cli analyze 005930 --chart --feature-importance
```

### 투자 의사결정 프로세스

#### 1. 1단계: 초기 스크리닝

```bash
# 빠른 ML 예측으로 관심 종목 필터링
cluefin-cli analyze 005930 --ml-predict  # 신뢰도 60% 이상만 통과
```

#### 2. 2단계: 상세 분석

```bash
# 통과된 종목에 대해 종합 분석
cluefin-cli analyze 005930 --chart --ai-analysis --ml-predict --shap-analysis
```

#### 3. 3단계: 최종 검증

```bash
# 대화형 시스템으로 섹터 및 시장 전체 맥락 확인
cluefin-cli inquiry
```

---

## 🎯 결론

Cluefin은 한국 주식 투자자들을 위한 강력하고 포괄적인 분석 도구입니다. 이 가이드에서 소개한 기능들을 조합하여 자신만의 투자 분석 워크플로우를 구축해보세요.

### 추천 학습 순서

1. **기본 사용법 익히기** (1-2일)
   - analyze 명령어 기본 옵션들
   - inquiry 대화형 시스템 탐색

2. **고급 기능 활용** (1주)
   - ML 예측 결과 해석 방법
   - AI 분석 활용 전략
   - SHAP 분석 이해

3. **자동화 및 최적화** (지속적)
   - 스크립트 작성 및 자동화
   - 성능 최적화 기법
   - 개인화된 워크플로우 구축

### 주의사항

- 모든 분석 결과는 참고용이며, 실제 투자 결정 시에는 반드시 추가 검증이 필요합니다
- API 호출 한도를 고려하여 과도한 요청을 피하세요
- 정기적으로 API 키와 설정을 점검하세요

**더 자세한 정보나 문의사항이 있으시면 [GitHub 이슈](https://github.com/kgcrom/cluefin/issues)를 통해 문의해주세요.**

---

> 💡 **팁**: 이 가이드는 지속적으로 업데이트됩니다. 최신 버전은 항상 GitHub 저장소에서 확인하세요.