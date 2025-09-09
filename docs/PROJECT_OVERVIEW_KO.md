# Cluefin 프로젝트 종합 개요

## 📋 목차

1. [프로젝트 소개](#-프로젝트-소개)
2. [비전과 목표](#-비전과-목표)
3. [핵심 기능](#-핵심-기능)
4. [프로젝트 구조](#-프로젝트-구조)
5. [기술 스택](#-기술-스택)
6. [개발 환경 설정](#-개발-환경-설정)
7. [사용법 가이드](#-사용법-가이드)
8. [API 클라이언트 상세](#-api-클라이언트-상세)
9. [머신러닝 파이프라인](#-머신러닝-파이프라인)
10. [개발 및 기여](#-개발-및-기여)

---

## 🚀 프로젝트 소개

### "Clearly Looking U Entered Financial Information"

**Cluefin**은 한국 금융시장에 특화된 투자 분석 도구킷입니다. 개인 투자자들이 전문가급 분석 도구를 쉽게 사용할 수 있도록 설계된 오픈소스 파이썬 프로젝트입니다.

> **⚠️ 중요한 고지사항**  
> 이 프로젝트는 **교육 및 연구 목적**으로만 제공됩니다. 실제 투자나 거래에 사용되어서는 안 되며, 투자 결정에 따른 손실에 대해 개발자는 책임을 지지 않습니다. 항상 전문 금융 고문과 상담 후 투자 결정을 내리시기 바랍니다.

### 프로젝트 철학

**"더 스마트하게 투자하세요, 더 어렵게 하지 말고 Cluefin과 함께"**

Cluefin은 다음과 같은 문제들을 해결하고자 합니다:

- **정보 파편화**: 여러 플랫폼에 흩어진 금융 데이터를 하나로 통합
- **기술적 장벽**: 복잡한 한국 금융 API를 직관적인 CLI로 단순화
- **분석 과부하**: AI 기반 인사이트로 객관적 투자 분석 제공
- **시간 비효율성**: 분석 시간을 30-60분에서 5분 미만으로 단축

---

## 🎯 비전과 목표

### 주요 목표

1. **접근성 민주화**: 전문가급 금융 분석 도구를 모든 개인 투자자에게 제공
2. **한국 시장 특화**: 한국 금융시장의 고유한 특성을 완벽 지원
3. **AI 기반 인사이트**: 머신러닝과 AI를 활용한 스마트 투자 분석
4. **개발자 친화적**: 금융 애플리케이션 개발을 위한 강력한 API 제공

### 대상 사용자

- **개인 투자자**: 포괄적인 시장 분석을 원하는 투자자
- **Python 개발자**: 금융 애플리케이션을 구축하는 개발자  
- **연구자**: 한국 금융 시장을 연구하는 학술 연구자
- **알고리즘 트레이더**: 자동화된 트레이딩 시스템 개발자

---

## ✨ 핵심 기능

### 🔥 주요 기능

#### 1. 대화형 CLI 인터페이스
- **Rich 터미널 UI**: 아름다운 컬러 출력과 테이블 형식의 데이터 표시
- **메뉴 기반 탐색**: 직관적인 메뉴 시스템으로 쉬운 주식 조회
- **실시간 데이터**: 키움증권과 KRX API를 통한 실시간 시장 데이터
- **한국 시장 최적화**: KST 시간대, 원화 표시, 한국 주식 코드 지원

#### 2. Type-Safe API 클라이언트
- **키움증권 API**: 실시간 시세, 계좌 관리, 주문 실행
- **한국거래소(KRX) API**: 시장 데이터, 지수, 섹터 정보
- **Pydantic 모델**: 한국어 필드 별칭과 타입 안전성 보장
- **오류 처리**: 포괄적인 예외 계층과 자동 재시도 메커니즘

#### 3. 기술적 분석
- **TA-Lib 통합**: 150+ 기술적 지표 (RSI, MACD, 볼린저 밴드 등)
- **차트 시각화**: 터미널 내 ASCII 차트와 가격 변동 시각화
- **패턴 인식**: 자동화된 기술적 패턴 감지
- **멀티 타임프레임**: 다양한 시간 단위 분석 지원

#### 4. AI 기반 분석
- **GPT-4 통합**: 시장 상황과 개별 종목에 대한 AI 분석
- **자연어 설명**: 복잡한 기술적 지표를 쉬운 언어로 설명
- **시장 인사이트**: AI가 생성하는 투자 아이디어와 리스크 분석
- **개인화된 조언**: 사용자 포트폴리오 기반 맞춤형 추천

#### 5. 머신러닝 예측
- **LightGBM 모델**: 다음 거래일 주가 방향 예측
- **SHAP 설명**: 예측 결과에 대한 상세한 특성 중요도 분석
- **특성 엔지니어링**: 150+ 기술적 지표 기반 특성 생성
- **모델 진단**: 정확도, 정밀도, 재현율 등 성능 지표 제공

### 📊 지원 데이터 소스

| 데이터 소스 | 제공 정보 | API 타입 |
|------------|-----------|----------|
| **키움증권** | 실시간 시세, 계좌 관리, 주문 실행 | OAuth2 기반 |
| **한국거래소(KRX)** | 시장 데이터, 지수, 섹터 정보 | API Key 기반 |
| **OpenAI** | AI 분석, 자연어 설명 | API Key 기반 |
| **TA-Lib** | 기술적 지표, 패턴 분석 | 라이브러리 |

---

## 🏗️ 프로젝트 구조

### Monorepo 아키텍처

Cluefin은 **uv workspace monorepo** 구조를 사용합니다:

```
cluefin/
├── packages/                    # 재사용 가능한 패키지들
│   └── cluefin-openapi/        # 한국 금융 API 클라이언트
│       ├── src/cluefin_openapi/
│       │   ├── kiwoom/         # 키움증권 API 모듈
│       │   │   ├── _client.py         # 메인 클라이언트
│       │   │   ├── _auth.py           # 인증 처리
│       │   │   ├── _domestic_stock_info.py  # 국내 주식 정보
│       │   │   ├── _domestic_chart.py       # 차트 데이터
│       │   │   ├── _domestic_account.py     # 계좌 관리
│       │   │   └── ... (기타 도메인 모듈)
│       │   └── krx/            # 한국거래소 API 모듈
│       │       ├── _client.py         # KRX 클라이언트
│       │       ├── _stock.py          # 주식 데이터
│       │       ├── _index.py          # 지수 정보
│       │       └── ... (기타 모듈)
│       └── tests/              # 단위/통합 테스트
├── apps/                       # 애플리케이션들
│   └── cluefin-cli/           # 명령줄 인터페이스 앱
│       ├── src/cluefin_cli/
│       │   ├── commands/      # CLI 명령어 구현
│       │   │   ├── analysis/  # 기술적 분석 및 AI 모듈
│       │   │   └── inquiry/   # 대화형 메뉴 시스템
│       │   ├── ml/           # 머신러닝 파이프라인
│       │   ├── data/         # 데이터 가져오기 추상화
│       │   ├── display/      # Rich UI 컴포넌트
│       │   ├── utils/        # 유틸리티 함수
│       │   └── config/       # 애플리케이션 설정
│       └── tests/            # 애플리케이션 테스트
└── docs/                     # 문서
    ├── PROJECT_OVERVIEW.md   # 영어 프로젝트 개요
    ├── PROJECT_OVERVIEW_KO.md # 한국어 프로젝트 개요 (이 문서)
    ├── ARCHITECTURE.md       # 기술 아키텍처
    └── TECH_STACK.md        # 기술 스택
```

### 패키지별 역할

#### cluefin-openapi 패키지
**목적**: 한국 금융 서비스를 위한 타입 안전한 OpenAPI 클라이언트

**주요 특징**:
- **모듈러 설계**: 각 API 영역별로 별도 모듈 구성
- **타입 안전성**: Pydantic 기반 강력한 타입 검증
- **응답 래핑**: `KiwoomHttpResponse[T]` 제네릭 래퍼 패턴
- **속도 제한**: 내장된 API 호출 속도 제한 기능
- **오류 처리**: 계층적 예외 구조와 자동 재시도

#### cluefin-cli 애플리케이션
**목적**: AI와 ML 기능을 갖춘 대화형 명령줄 인터페이스

**주요 컴포넌트**:
- **Click 프레임워크**: 명령어 구조와 인수 파싱
- **Rich UI**: 아름다운 터미널 출력 (테이블, 패널, 진행 표시줄)
- **대화형 조회**: 메뉴 기반 주식 연구 시스템
- **ML 파이프라인**: LightGBM 모델과 특성 엔지니어링
- **AI 통합**: 시장 분석을 위한 OpenAI GPT-4

---

## 🛠️ 기술 스택

### 핵심 기술

| 카테고리 | 기술 | 용도 |
|---------|------|------|
| **언어** | Python 3.10+ | 메인 개발 언어 |
| **패키지 관리** | uv | 의존성 관리 및 워크스페이스 |
| **웹 프레임워크** | requests | HTTP API 클라이언트 |
| **CLI 프레임워크** | Click | 명령줄 인터페이스 |
| **UI 라이브러리** | Rich | 터미널 UI 및 시각화 |
| **데이터 분석** | pandas, numpy | 데이터 처리 및 분석 |
| **머신러닝** | LightGBM, scikit-learn | 예측 모델링 |
| **설명 가능한 AI** | SHAP | 모델 해석성 |
| **기술적 분석** | TA-Lib | 기술적 지표 계산 |
| **AI** | OpenAI GPT-4 | 자연어 분석 및 인사이트 |
| **타입 안전성** | Pydantic | 데이터 검증 및 직렬화 |
| **테스팅** | pytest | 단위/통합 테스트 |
| **코드 품질** | ruff | 린팅 및 포맷팅 |

### 아키텍처 원칙

1. **타입 안전성 우선**: 한국어 필드 별칭을 가진 포괄적인 Pydantic 모델
2. **개발자 경험**: Rich UI를 가진 직관적인 CLI
3. **금융 도메인 집중**: 한국 시장 시간대 및 거래 시간 인식
4. **오픈소스**: 전문가급 금융 도구에 대한 접근 민주화

### 한국 시장 특화

- **시간대**: 한국 표준시(KST) 전용 설계
- **거래 시간**: ML 모델에서 9:00-15:30 KST 고려
- **한국어 필드**: `cont_yn: Literal["Y", "N"] = Field(..., alias="cont-yn")`
- **실제 종목코드**: 삼성전자 "005930" 등 실제 한국 주식 코드 사용

---

## 🚀 개발 환경 설정

### 사전 요구사항

- **Python 3.10 이상**
- **uv 패키지 매니저**
- **TA-Lib** (기술적 분석용)
- **LightGBM** (머신러닝용)

### 설치 과정

#### 1. 시스템 의존성 설치

**macOS**:
```bash
brew install ta-lib lightgbm
```

**Ubuntu/Debian**:
```bash
sudo apt-get install libta-lib-dev
```

#### 2. 프로젝트 클론 및 설정

```bash
# 저장소 클론
git clone https://github.com/kgcrom/cluefin.git
cd cluefin

# Python 가상환경 생성
uv venv --python 3.10
source .venv/bin/activate  # Linux/macOS
# 또는 .venv\Scripts\activate  # Windows

# 모든 워크스페이스 패키지 설치
uv sync --all-packages
```

#### 3. 환경 변수 설정

```bash
# 샘플 환경 파일 복사
cp apps/cluefin-cli/.env.sample .env

# .env 파일 편집 (API 키 입력)
vim .env
```

필요한 API 키:
```env
# 키움증권 OpenAPI (투자계좌 필요)
KIWOOM_APP_KEY=your_kiwoom_app_key
KIWOOM_SECRET_KEY=your_kiwoom_secret_key

# OpenAI API (AI 분석용)
OPENAI_API_KEY=your_openai_api_key

# 한국거래소 API (선택사항)
KRX_AUTH_KEY=your_krx_auth_key
```

#### 4. 설치 확인

```bash
# 테스트 실행
uv run pytest -m "not integration"  # 단위 테스트만

# CLI 도구 실행
uv run cluefin-cli --help

# 코드 품질 검사
uv run ruff check . --fix
uv run ruff format .
```

---

## 📖 사용법 가이드

### 기본 명령어

#### 1. 대화형 조회 시스템

```bash
# 메뉴 기반 주식 조회 시작
cluefin-cli inquiry
```

이 명령어는 다음과 같은 대화형 메뉴를 제공합니다:
- **종목 정보**: 개별 주식의 상세 정보
- **순위 정보**: 시가총액, 거래량 등 기준 순위
- **섹터 정보**: 산업별 분석 및 비교

#### 2. 종목 분석

```bash
# 기본 분석
cluefin-cli analyze 005930  # 삼성전자

# 차트와 함께 분석
cluefin-cli analyze 005930 --chart

# AI 기반 분석
cluefin-cli analyze 005930 --ai-analysis

# 머신러닝 예측
cluefin-cli analyze 005930 --ml-predict

# SHAP 설명과 함께 종합 분석
cluefin-cli analyze 005930 --chart --ai-analysis --ml-predict --shap-analysis
```

#### 3. 고급 분석 옵션

```bash
# 특성 중요도 분석
cluefin-cli analyze 035720 --feature-importance

# 모든 분석 옵션 활성화
cluefin-cli analyze 000660 --chart --ai-analysis --ml-predict --shap-analysis --feature-importance
```

### 일반적인 워크플로우

#### 초보자 워크플로우

1. **대화형 조회로 시작**: `cluefin-cli inquiry`
2. **관심 종목 발견**: 메뉴를 통해 섹터나 순위 정보 탐색
3. **기본 분석**: `cluefin-cli analyze [종목코드] --chart`
4. **AI 인사이트 확인**: `--ai-analysis` 옵션 추가

#### 고급 사용자 워크플로우

1. **종합 분석**: 모든 옵션을 활용한 깊이 있는 분석
2. **ML 예측 검토**: SHAP 설명을 통한 예측 근거 파악
3. **포트폴리오 구성**: 여러 종목 분석 결과 비교
4. **백테스팅**: 과거 데이터로 전략 검증

---

## 🔌 API 클라이언트 상세

### 키움증권 API 클라이언트

#### 주요 모듈

| 모듈 | 기능 | 주요 메서드 |
|------|------|-------------|
| `_auth.py` | 인증 관리 | `generate_token()`, `revoke_token()` |
| `_domestic_stock_info.py` | 주식 정보 | `get_price()`, `get_company_info()` |
| `_domestic_chart.py` | 차트 데이터 | `get_daily_chart()`, `get_minute_chart()` |
| `_domestic_account.py` | 계좌 관리 | `get_balance()`, `get_profit_loss()` |
| `_domestic_order.py` | 주문 관리 | `buy_order()`, `sell_order()` |

#### 사용 예제

```python
from cluefin_openapi.kiwoom import KiwoomHttpClient

# 클라이언트 초기화
client = KiwoomHttpClient(
    app_key="your_app_key",
    secret_key="your_secret_key",
    base_url="https://openapi.kiwoom.com"
)

# 토큰 생성
auth_response = client.auth.generate_token()
print(f"Access Token: {auth_response.body.access_token}")

# 주식 현재가 조회
price_response = client.stock_info.get_price("005930")  # 삼성전자
print(f"현재가: {price_response.body.stck_prpr}")

# 일봉 차트 데이터 조회
chart_response = client.chart.get_daily_chart(
    stock_code="005930",
    period_type="D",
    end_date="20241201",
    count=100
)
```

#### 응답 구조

모든 키움 API 응답은 일관된 구조를 따릅니다:

```python
@dataclass
class KiwoomHttpResponse(Generic[T_KiwoomHttpBody]):
    headers: KiwoomHttpHeader  # 응답 헤더 (연속 조회 정보 등)
    body: T_KiwoomHttpBody     # 실제 데이터
```

#### 오류 처리

```python
from cluefin_openapi.kiwoom._exceptions import (
    KiwoomAuthError,
    KiwoomRateLimitError,
    KiwoomAPIError,
    KiwoomNetworkError
)

try:
    response = client.stock_info.get_price("005930")
except KiwoomAuthError:
    print("인증 오류: 토큰을 재생성하세요")
except KiwoomRateLimitError:
    print("API 호출 한도 초과: 잠시 후 다시 시도하세요")
except KiwoomAPIError as e:
    print(f"API 오류: {e.message}")
```

### KRX API 클라이언트

#### 주요 기능

- **주식 데이터**: 시장 데이터 및 기업 정보
- **지수 정보**: KOSPI, KOSDAQ 등 주요 지수
- **섹터 분석**: 산업별 성과 및 통계
- **파생상품**: 선물, 옵션 데이터

#### 사용 예제

```python
from cluefin_openapi.krx import KRXClient

# KRX 클라이언트 초기화
krx_client = KRXClient(auth_key="your_auth_key")

# KOSPI 지수 정보
kospi_data = krx_client.index.get_index_info("KOSPI")

# 섹터별 현황
sector_data = krx_client.stock.get_sector_performance()
```

---

## 🤖 머신러닝 파이프라인

### 파이프라인 아키텍처

Cluefin의 ML 파이프라인은 다음과 같은 컴포넌트로 구성됩니다:

```
한국 주식 데이터 (OHLCV) → 특성 엔지니어링 (150+ TA-Lib 지표) → 
LightGBM 모델 → SHAP 설명기 → 예측 결과 및 해석
```

#### 1. StockMLPredictor (핵심 오케스트레이터)

**위치**: `apps/cluefin-cli/src/cluefin_cli/ml/predictor.py`

**기능**:
- 전체 ML 파이프라인 관리
- 데이터 전처리부터 예측 및 설명까지 end-to-end 처리
- 한국 시장 특성 반영 (거래 시간, 시장 휴일 등)

```python
from cluefin_cli.ml.predictor import StockMLPredictor

# ML 예측기 초기화
predictor = StockMLPredictor()

# 종목 분석 및 예측
result = predictor.analyze("005930")  # 삼성전자

print(f"예측 확률: {result.prediction_probability:.2%}")
print(f"예측 방향: {result.prediction_direction}")
```

#### 2. FeatureEngineer (특성 생성)

**위치**: `apps/cluefin-cli/src/cluefin_cli/ml/feature_engineering.py`

**생성하는 특성**:
- **가격 관련**: 이동평균, 가격 변화율, 상대적 강도
- **볼륨 관련**: 거래량 평균, 거래대금 변화
- **기술적 지표**: RSI, MACD, 볼린저 밴드, 스토캐스틱 등
- **모멘텀**: 다양한 기간의 수익률 및 변동성
- **추세**: 추세선, 지지/저항선 분석

```python
from cluefin_cli.ml.feature_engineering import FeatureEngineer

engineer = FeatureEngineer()
features = engineer.create_features(stock_data)
print(f"생성된 특성 수: {features.shape[1]}")
```

#### 3. StockPredictor (모델링)

**위치**: `apps/cluefin-cli/src/cluefin_cli/ml/models.py`

**모델 특징**:
- **LightGBM** 기반 이진 분류 모델
- **TimeSeriesSplit**을 사용한 시계열 교차 검증
- **클래스 불균형** 처리를 위한 가중치 조정
- **하이퍼파라미터 최적화**

```python
from cluefin_cli.ml.models import StockPredictor

predictor = StockPredictor()
model = predictor.train(features, targets)
prediction = predictor.predict(new_features)
```

#### 4. SHAPExplainer (모델 해석)

**위치**: `apps/cluefin-cli/src/cluefin_cli/ml/explainer.py`

**제공하는 설명**:
- **특성 중요도**: 전역적 특성 중요도 순위
- **개별 예측 설명**: 각 예측에 대한 특성별 기여도
- **방향성 분석**: 상승/하락에 기여하는 요인 분석

```python
from cluefin_cli.ml.explainer import SHAPExplainer

explainer = SHAPExplainer(model)
explanation = explainer.explain_prediction(features)

# 중요 특성 상위 10개
top_features = explanation.get_top_features(10)
```

#### 5. ModelDiagnostics (성능 평가)

**위치**: `apps/cluefin-cli/src/cluefin_cli/ml/diagnostics.py`

**평가 지표**:
- **정확도** (Accuracy)
- **정밀도** (Precision)  
- **재현율** (Recall)
- **F1 점수** (F1-Score)
- **AUC-ROC** 곡선

### ML 파이프라인 실행 과정

#### 1. 데이터 수집
```python
# 주식 데이터 가져오기
stock_data = data_fetcher.get_historical_data("005930", days=252)
```

#### 2. 특성 엔지니어링
```python
# 150+ 기술적 지표 생성
features = feature_engineer.create_features(stock_data)
```

#### 3. 모델 학습
```python
# 다음 거래일 상승/하락 예측
target = (stock_data['close'].shift(-1) > stock_data['close']).astype(int)
model = stock_predictor.train(features, target)
```

#### 4. 예측 및 설명
```python
# 예측 실행
prediction = model.predict(latest_features)

# SHAP 설명 생성
explanation = shap_explainer.explain_prediction(latest_features)
```

#### 5. 결과 시각화
```python
# Rich 터미널에 결과 표시
display_formatter.show_ml_results(prediction, explanation)
```

---

## 🧪 테스트 및 품질 관리

### 테스트 구조

#### 테스트 분류

**단위 테스트** (`test_*_unit.py`):
- API 클라이언트 개별 메서드 테스트
- ML 모델 컴포넌트 테스트
- 유틸리티 함수 테스트

**통합 테스트** (`test_*_integration.py`):
- 실제 API 호출 테스트 (API 키 필요)
- end-to-end 워크플로우 테스트
- 외부 서비스 연동 테스트

#### 테스트 실행

```bash
# 모든 단위 테스트 실행
uv run pytest -m "not integration"

# 통합 테스트 실행 (API 키 필요)
uv run pytest -m "integration"

# 특정 패키지 테스트
uv run pytest packages/cluefin-openapi/tests/ -v

# 상세한 출력과 함께 테스트
uv run pytest -v --tb=long
```

#### 테스트 현황

현재 **378개의 단위 테스트**가 통과하며, 테스트 커버리지는 다음과 같습니다:

- **cluefin-openapi**: API 클라이언트 모든 주요 기능
- **cluefin-cli**: CLI 명령어 및 ML 파이프라인
- **모의 데이터**: `requests_mock`을 사용한 API 응답 시뮬레이션

### 코드 품질

#### Ruff 설정

```toml
[tool.ruff]
line-length = 120  # 한국어 필드명 고려
fix = true
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "W", "B", "Q", "I", "ASYNC", "T20"]
ignore = ["F401", "E501"]  # 광범위한 타입 정의로 인한 미사용 import 허용
```

#### 코드 품질 검사

```bash
# 린팅 및 자동 수정
uv run ruff check . --fix

# 코드 포맷팅
uv run ruff format .

# 타입 검사 (mypy)
uv run mypy src/
```

---

## 🤝 개발 및 기여

### 개발 워크플로우

#### 1. 개발 환경 설정

```bash
# 저장소 포크 후 클론
git clone https://github.com/your-username/cluefin.git
cd cluefin

# 개발 환경 설정
uv sync --all-packages
pre-commit install  # Git 훅 설정
```

#### 2. 기능 개발

```bash
# 새 브랜치 생성
git checkout -b feature/your-feature-name

# 개발 작업 수행
# ... 코드 작성 ...

# 테스트 실행
uv run pytest -m "not integration"

# 코드 품질 검사
uv run ruff check . --fix
uv run ruff format .
```

#### 3. 풀 리퀘스트

```bash
# 변경사항 커밋
git add .
git commit -m "feat: add your feature description"

# 브랜치 푸시
git push origin feature/your-feature-name

# GitHub에서 Pull Request 생성
```

### 기여 가이드라인

#### 코드 스타일

1. **파일 명명**: 내부 모듈은 언더스코어 접두사 (`_client.py`, `_auth.py`)
2. **타입 힌트**: 모든 공개 함수에 타입 힌트 필수
3. **문서화**: 복잡한 함수에는 docstring 추가
4. **오류 처리**: 적절한 예외 타입 사용

#### 테스트 작성

1. **단위 테스트**: 새로운 함수나 클래스마다 테스트 작성
2. **모의 객체**: `requests_mock`으로 외부 API 호출 모의화
3. **테스트 데이터**: 실제 한국 주식 코드 사용 (예: 005930)

#### 한국 시장 고려사항

1. **시간대**: 모든 시간 관련 처리는 KST 기준
2. **통화**: 원화(KRW) 포맷팅 일관성 유지
3. **주식 코드**: 6자리 한국 주식 코드 형식 준수
4. **거래 시간**: 9:00-15:30 KST 고려

### 로드맵

#### 현재 단계 (Phase 2)
- ✅ 기본 API 클라이언트 구현
- ✅ CLI 인터페이스 개발
- ✅ ML 예측 파이프라인 구축
- 🔄 DART 공시 데이터 통합
- 🔄 고급 분석 기능 강화

#### 향후 계획 (Phase 3)
- 📋 웹 대시보드 개발
- 📋 실시간 알림 시스템
- 📋 포트폴리오 관리 기능
- 📋 백테스팅 프레임워크
- 📋 API 서버 모드

---

## 📚 참고 자료

### 공식 문서

- [키움증권 OpenAPI 개발자 가이드](https://apiportal.kiwoom.com/)
- [한국거래소 API 문서](https://kind.krx.co.kr/)
- [TA-Lib 문서](https://ta-lib.org/)
- [LightGBM 문서](https://lightgbm.readthedocs.io/)

### 커뮤니티

- [GitHub 이슈](https://github.com/kgcrom/cluefin/issues)
- [GitHub 토론](https://github.com/kgcrom/cluefin/discussions)

### 라이선스

이 프로젝트는 [MIT 라이선스](../LICENSE)를 따릅니다.

---

## 🔚 마무리

Cluefin은 한국 개인 투자자들에게 전문가급 분석 도구를 제공하여 더 나은 투자 결정을 도울 수 있도록 설계된 종합적인 금융 도구킷입니다. 

교육 목적으로 개발되었지만, 실제 투자 연구와 분석에 활용할 수 있는 강력한 기능들을 제공합니다. 오픈소스 프로젝트로서 커뮤니티의 기여를 환영하며, 한국 금융 시장의 민주화에 기여하고자 합니다.

> **"더 스마트하게 투자하세요, 더 어렵게 하지 말고 Cluefin과 함께"**

---

*이 문서는 Cluefin v0.1.0 기준으로 작성되었습니다. 최신 정보는 [GitHub 저장소](https://github.com/kgcrom/cluefin)를 확인해주세요.*