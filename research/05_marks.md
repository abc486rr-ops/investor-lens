# Howard Marks (Oaktree Capital)

> 본 문서는 "Marks라면 지금 어떤 자산/종목을 살까/팔까"를 판단하는 알고리즘적 웹페이지 제작을 목적으로 작성되었습니다. 추상적 철학보다는 종목/자산 판단에 적용 가능한 정량·정성 기준에 집중합니다.

---

## 1. 핵심 철학 (한 줄 요약)

**"Second-Level Thinking으로 군중과 다르게 사고하고, 수익률 극대화가 아니라 영구손실(permanent loss of capital) 회피를 최우선으로 한다. 무엇을 사느냐가 아니라 얼마에 사느냐가 모든 것이다(It's not what you buy, it's what you pay)."**

세부 분해:
- **2차 사고(Second-Level Thinking)** — 표면 정보가 아니라 "이미 가격에 반영된 것"과 "남들이 어떻게 틀릴 수 있는가"를 본다.
- **리스크 = 영구손실 확률** — 변동성(volatility)이 아니라 자본 영구 손실 가능성으로 정의한다.
- **사이클 인식(Calibration)** — 시장의 현재 위치를 진단하고 공격·수비 비중을 조정한다. 예측이 아니라 준비(prepare, don't predict).
- **비대칭(asymmetric) 리스크-리워드** — 다운사이드 대비 업사이드가 큰 베팅만 한다.
- **콘트라리언(Contrarian)** — "Most great investments begin in discomfort." 대다수가 동의하는 곳에 초과수익은 없다.

---

## 2. 시장 사이클(Market Cycles) 프레임워크

### 2.1 진자(Pendulum) 비유

마크스의 핵심 메타포. 시장 심리는 진자처럼 양 극단(공포 ↔ 탐욕, 비관 ↔ 낙관) 사이를 왕복하며, **중간값(평형점)에는 거의 머무르지 않는다**. 진자가 한쪽 극단에 가까울수록 반대 방향으로 회귀할 확률이 높아진다.

> "The mood swings of the securities markets resemble the movement of a pendulum. ... It is in the swinging itself, however, that the pendulum spends very little of its time at the midpoint of its arc."

실전 적용:
- **극단 진입 = 평균회귀 베팅의 호기** (낙관 극단에서는 매도, 비관 극단에서는 매수)
- **진자가 중간일 때는 어드밴티지가 작다** → 평소엔 표준(normal) 포지션 유지

### 2.2 7개 사이클 (Mastering the Market Cycle, 2018)

마크스는 서로 영향을 주고받는 7개 사이클을 식별한다. 각각이 독립적으로 움직이지 않고 **연쇄적으로 증폭**된다는 점이 핵심.

| # | 사이클 | 핵심 관찰 변수 |
|---|--------|---------------|
| 1 | **경제(Economic) 사이클** | GDP 성장률, 고용, PMI, 인플레이션 |
| 2 | **기업 이익(Profit) 사이클** | EPS 추세, 마진, operating leverage |
| 3 | **투자자 심리(Psychology) 사이클** | VIX, AAII 설문, 펀드 플로우, FOMO 강도 |
| 4 | **리스크 태도(Risk Attitude) 사이클** | 신규 IPO 양·질, SPAC, 밈주식 활동성 |
| 5 | **신용(Credit) 사이클** ★ 가장 강력 | HY 스프레드, 대출 조건(covenants), 발행량 |
| 6 | **부동산(Real Estate) 사이클** | 캡레이트, 공실률, CMBS 스프레드 |
| 7 | **시장(Market) 사이클** | P/E, P/B, Shiller CAPE, 시장 percentile |

→ 7번째인 **위기(Crisis) / 회복 사이클**을 별도 항목으로 보기도 함.

### 2.3 신용 사이클의 우위

마크스는 신용 사이클을 "가장 강력하고 변동성이 큰 힘"으로 본다. 이유:
- 자금이 무차별적으로 풀릴 때 → 부실 차주에게도 대출 → 결국 디폴트 → 신용 경색 → 자산 가격 폭락
- 신용 경색이 풀리는 시점이 **distressed debt 최대 기회**

---

## 3. Second-Level Thinking

### 3.1 1차 vs 2차 사고

| | 1차 사고 (First-Level) | 2차 사고 (Second-Level) |
|---|---|---|
| 사고방식 | "이 회사 전망 좋다 → 사자" | "전망 좋다 = 이미 모두가 알고 있다 = 주가에 반영됐다 → 추가 상승 여력은? 악재 발생 시 하락폭은?" |
| 정보원 | 표면 데이터, 컨센서스 | 컨센서스 + 컨센서스가 틀릴 가능성 |
| 결과 | 평균 수익 (시장 평균 = 0 알파) | 초과 수익 가능 (단, 자주 틀려 보임) |

### 3.2 종목 평가에 적용하는 질문 체크리스트

어떤 종목/자산을 평가할 때 마크스식으로 묻는 질문:

1. **컨센서스 식별** — 현재 시장이 이 자산에 대해 갖고 있는 합의(consensus view)는 무엇인가?
2. **가격 반영도** — 그 컨센서스가 현재 가격에 얼마나 반영되어 있나? (P/E, EV/EBITDA, spread 등을 historical percentile로 환산)
3. **컨센서스 오류 시나리오** — 컨센서스가 틀릴 경우 (a) 더 좋게 틀릴 확률 vs (b) 더 나쁘게 틀릴 확률, 그리고 각 시나리오의 손익 폭
4. **비대칭성** — 업사이드/다운사이드 비율이 2:1 이상인가? (4:1 이상이면 강력 매수)
5. **차별적 인사이트** — 내가 시장과 다르게 보는 근거는 무엇이며, 그 근거가 합리적인가? (단순 역발상은 아닌가?)

---

## 4. 리스크 관리 철학

### 4.1 리스크의 정의

> "Risk = the probability of permanent loss of capital."

- **영구손실 = 매도 시점에 원금 회복 불가**
- 일시적 가격 하락은 리스크가 아니다. (보유 지속 가능하다면)
- 따라서 "내가 끝까지 보유할 수 있는가(holding power)"가 리스크 평가의 일부.

### 4.2 변동성 ≠ 리스크

학계(특히 시카고학파, 1960s)는 표준편차 = 리스크로 정의했으나, 마크스는 명시적으로 거부:
- **변동성은 리스크의 *증상*일 수 있으나, 리스크 그 자체는 아니다.**
- 변동성이 낮은 자산도 영구손실 리스크가 클 수 있다 (예: 부실 회사채가 잠깐 안정적으로 보일 때).
- 변동성이 높은 자산도 영구손실 리스크가 작을 수 있다 (예: 우량주의 일시적 폭락).

### 4.3 비대칭 리스크-리워드 추구

**이상적 베팅 프로필**: 다운사이드 -20%, 업사이드 +300% (또는 그 이상).

판단 공식 (단순화):
```
Expected Asymmetry = (P_up × Upside) / (P_down × |Downside|)
→ ≥ 3.0 이면 매력적
→ ≥ 5.0 이면 강력 매수
```

### 4.4 방어 우선 (Defensive Investing)

- "Avoid the losers, and the winners will take care of themselves."
- **margin of safety** 없이는 매수 금지.
- 자산 평가가 합리적이라도 시장 사이클이 후기 단계라면 익스포저를 축소.

---

## 5. 종목/자산 선정 기준

### 5.1 Oaktree 전공: Distressed Debt

- 1995년 Oaktree 설립 후 세계 최대 distressed debt 투자자.
- 2025년 기준 운용자산 $223B, distressed/opportunistic credit 단일 전략으로 $50B.
- 핵심 진입 조건:
  - **신용 경색 + 광범위한 공포 + 펀더멘털 견조한 발행자가 무차별 매도되는 시점**
  - 회수가치(recovery value) 분석 가능한 담보·우선순위 확보

### 5.2 주식에 적용하는 경우

마크스는 본인 명의로 주식 종목을 콕 집어 추천하지 않지만, 원리를 주식에 적용하면:

**매수 조건 (모두 만족 시):**
1. **시장 비관 극단** — VIX > 30, AAII Bear > Bull 차이 20% 이상, 자금 유출 지속
2. **펀더멘털 견조** — 안정적 FCF, 합리적 부채, 산업 내 경쟁우위
3. **가격 매력** — Historical P/E percentile < 30 (즉, 과거 10년 대비 하위 30%)
4. **비대칭** — 업사이드/다운사이드 ≥ 3:1
5. **신용 가용성 회복 조짐** — 사이클이 최저점에서 반등 시작

**매도/회피 조건 (하나라도 해당 시 익스포저 축소):**
1. P/E percentile > 80
2. HY 스프레드 < 300 bps (역사적으로 압축)
3. 신규 IPO·SPAC 폭증, 부실 신용에도 대출 (covenant-lite 비중 폭증)
4. 모두가 "이번엔 다르다(This time it's different)"라고 말함

### 5.3 가격이 모든 것 (Price is everything)

> "Investment success doesn't come from buying good things, but from buying things well."

- 좋은 회사 ≠ 좋은 투자
- 평범한 회사도 충분히 싸면 좋은 투자
- **"품질"이 아니라 "품질 대비 가격"이 핵심**

---

## 6. 매수/매도 결정 프레임워크

### 6.1 Calibration (보정) — 공격/수비 토글

> "Toggling between aggressive and defensive is the greatest single thing that an investor can do."

기본 원칙:
- 평소(normal balance)를 정의한다 (예: 주식 60% / 채권 40%).
- 사이클 위치를 진단한다.
- **사이클 후기/극단 낙관** → 평소보다 수비적으로 (현금·우량채권 확대, 비싼 주식 축소)
- **사이클 초기/극단 비관** → 평소보다 공격적으로 (주식·HY·distressed 확대)

### 6.2 사이클 위치 진단표

**약세 신호 체크리스트 (Top-of-Cycle Indicators) — 많을수록 수비**

| # | 지표 | 위험 임계값 |
|---|------|------------|
| 1 | S&P 500 forward P/E | > 22 |
| 2 | Shiller CAPE | > 30 |
| 3 | HY 스프레드 (ICE BofA HY OAS) | < 300 bps |
| 4 | IG 스프레드 | < 100 bps |
| 5 | VIX (장기 평균) | < 13 |
| 6 | AAII Bull-Bear Spread | > +25% (낙관 우세) |
| 7 | IPO 발행량 (12개월) | 역사적 상위 20% |
| 8 | Covenant-lite 비중 (신규 LBO) | > 80% |
| 9 | M&A 프리미엄 (avg) | > 35% |
| 10 | 매크로 헤드라인 | "골디락스", "soft landing" 컨센서스 |

→ 7개 이상 적색이면 **수비 모드(Defensive)**, 5~6개면 **약간 수비(Slightly defensive)**, 3~4개면 평소, 2개 이하면 공격 가능.

**강세 신호 체크리스트 (Bottom-of-Cycle Indicators) — 많을수록 공격**

| # | 지표 | 기회 임계값 |
|---|------|------------|
| 1 | Forward P/E | < 14 |
| 2 | Shiller CAPE | < 20 |
| 3 | HY 스프레드 | > 700 bps |
| 4 | IG 스프레드 | > 200 bps |
| 5 | VIX | > 30 (지속) |
| 6 | AAII Bull-Bear Spread | < -20% (비관 우세) |
| 7 | IPO 거의 없음, 자금 회수 | 펀드 redemption 지속 |
| 8 | 신용 시장 동결 | HY 발행 거의 중단 |
| 9 | 디폴트율 상승 중 | > 6% (HY) |
| 10 | 헤드라인 톤 | "위기", "구조적 침체" 컨센서스 |

→ 7개 이상이면 **공격 모드(Aggressive)**, 5~6개면 평소보다 약간 공격.

### 6.3 결정 트리 (요약)

```
1. 사이클 위치 진단 (위 체크리스트)
2. IF 약세 신호 ≥ 7  → 수비: 현금↑, 단기채↑, 비싼 성장주↓
   ELIF 강세 신호 ≥ 7 → 공격: HY↑, distressed↑, 우량주↑
   ELSE                → 정상 포지션 유지, 종목 차원에서 비대칭 베팅만 추가
3. 종목 단위에서는 항상 "가격 대비 가치"로 필터
4. 영구손실 가능성 점검 → 최악 시나리오 -50% 이상이면 회피
```

---

## 7. 메모(Memo) 핵심 정리 (최근 3-5년)

Oaktree 메모는 [oaktreecapital.com/insights](https://www.oaktreecapital.com/insights)에서 공개.

### 7.1 "Sea Change" (2022.12)

핵심 메시지: **40년간(1980~2020)의 금리 하락 사이클이 끝났다. 우리는 세 번째 "Sea Change"의 시작점에 있다.**
- 1980~2020: Fed Funds 20% → 0%, 2,000bps 하락 → 이 기간 모든 자산수익률의 사자몫.
- 향후 10년: Fed Funds는 평균 3~3.5%에서 안정될 전망. 0% 시대는 끝.
- 결론: **"From ownership and leverage toward lending"** — 주식·LBO에서 신용·렌딩으로 자본 재배분.

### 7.2 "Further Thoughts on Sea Change" (2023.05)

- Sea Change 논지 재확인 및 강화.
- 고금리 환경에서 credit이 equity보다 매력적인 risk-adjusted return을 제공.
- HY 채권 9.5% 수익률 = "equity-like returns from credit instruments."

### 7.3 "Easy Money" (2024.01)

- Edward Chancellor의 "The Price of Time" 독후 메모.
- 저금리는 단순히 자산가격을 올리는 게 아니라 **자본 배분을 왜곡**한다.
- Fed Funds 5.5%를 "정상 또는 다소 낮은 수준"으로 평가.
- 향후 10년 Fed Funds 3~3.5% 전망 유지.

### 7.4 "Gimme Credit" (2025.03)

- HY 수익률이 2022년 9.5%에서 7%대로 압축됨에도 불구하고 **credit이 여전히 equity보다 매력적**.
- 핵심 질문: "지금 스프레드가 향후 발생할 신용손실을 충분히 보상하는가?"
- 답: 좁아진 스프레드에도 절대수익률이 견조하고 상대가치가 양호.

### 7.5 "Nobody Knows (Yet Again)" (2025.04)

- 매크로 예측의 무용성 재강조 (코로나 시기 2020.03 동명 메모의 후속).
- 관세, 지정학, AI 불확실성 속에서 **예측이 아니라 준비**.

### 7.6 "On Bubble Watch" (2025.01) & "Is It a Bubble?" (2025.12)

- 2025년 초 S&P 500 forward P/E ≈ 23 (역사적 평균 대비 높음).
- 과거 P/E 23 매수 시 향후 10년 연수익률 **-2% ~ +2%** 범위.
- 결론: **"Troublesome but not threatening"** — 거품의 광기(mania)는 아직 없으나 비싸다.
- 12월 후속: AI를 두고 두 가지 거품 가능성 — (1) 산업 내 기업 행동의 거품 (2) 투자자 행동의 거품.

### 7.7 "Cockroaches in the Coal Mine" (2025.11)

- First Brands, Tricolor 등 신용시장 균열 사례 분석.
- **"complacency and carelessness"** — 시스템 위기는 아니지만 신용 기준 이완 명백.

### 7.8 "The Calculus of Value" (2025.06) / "A Look Under the Hood" (2025.10)

- 밸류에이션 분포(dispersion)에 주목. 시장 평균 P/E는 비싸지만 종목별 격차가 크다.
- 액티브 종목선정의 부활 가능성.

---

## 8. AI 버블 논쟁에 대한 Marks의 입장

### 8.1 Mag 7 / Nvidia 평가

- **"닷컴 버블만큼은 아니다"**: 1998-2000 당시 Microsoft, Cisco, Oracle의 P/E가 현재 AI 대장주(Nvidia 등)보다 **훨씬 높았다**.
- 그러나 **"거품의 전조 조건은 갖춰져 있다"**:
  - 새로움 + 무한한 잠재력 서사 (no historical anchor)
  - "이번엔 다르다" 멘탈리티
  - lottery-ticket thinking (제품 없는 스타트업이 수십억 조달)
  - 인프라 캡엑스 폭증 ($5T급 베팅)

### 8.2 두 가지 거품 가능성 (Is It a Bubble?, 2025.12)

1. **기업 거품**: AI 기업들이 비합리적으로 캡엑스 경쟁 → 공급과잉 → 수익률 붕괴
2. **투자자 거품**: 평가가치 합리성과 무관하게 주가가 폭주

### 8.3 Inflection vs Mean-Reversion Bubbles

- **Mean-reversion bubble**: 단순히 올랐다가 떨어짐 (예: Nifty Fifty)
- **Inflection bubble**: 거품 자체가 산업의 진보를 가속화 (예: 닷컴 → 인터넷 인프라 영구 구축)
- AI가 inflection bubble일 수 있으나, **"개별 투자자가 살아남는다는 보장은 없다"**

### 8.4 Marks의 실전 조언

> "Since no one can say definitively whether this is a bubble, I'd advise that no one should go all-in without acknowledging that they face the risk of ruin if things go badly."

- All-in은 금지.
- AI 익스포저를 가지되 비대칭 손실 가능성을 인지하고 사이즈를 제한.
- "How to Invest in AI Without Getting Destroyed by the Bubble" 인터뷰(2025.12)에서 강조.

---

## 9. 현재 시장(2025년 후반)에 대한 견해

### 9.1 금리 체제

- Fed Funds 향후 10년 평균 **3~3.5%** 전망 (저금리 시대 종료).
- 5.5% = "정상 또는 낮은 수준"이라는 입장.
- 함의: 자산가격 multiple expansion이 더 이상 수익률을 견인하지 않음 → **현금흐름과 가격 디스카운트가 다시 중요**.

### 9.2 자산군별 우선순위 (Marks의 명시적·암묵적 시그널)

| 자산군 | Marks의 톤 | 근거 |
|--------|-----------|------|
| **Private Credit / Direct Lending** | 가장 긍정 | 은행 후퇴로 인한 multi-trillion $ 기회, 7~10% 절대수익률 |
| **High Yield Bonds** | 긍정 | 절대수익률 7%대로 equity-like return, 다만 스프레드 압축 주의 |
| **Investment Grade Credit** | 중립~긍정 | 보수적 포지셔닝에 적합 |
| **Distressed Debt** | 기다림 | 2018~2021 vintage LBO들의 "day of reckoning"이 2027년 예상 |
| **US Large Cap Equity (S&P 500)** | 경계 | P/E 23, AI 집중 리스크 |
| **Mag 7 / AI 대장주** | 매우 경계 | 거품 전조, all-in 금지 |
| **Real Estate (Commercial)** | 선별적 | 부분적 distress 기회 (사무실 등) |
| **현금 / 단기채** | 평소보다 비중 ↑ | 4~5% 수익률로 옵셔널리티 확보 |

### 9.3 Oaktree 최신 포지션 (2025년 기준)

- AUM $223B (2025.12 기준).
- Distressed/Opportunistic Credit 단일 전략 $50B.
- 사상 최대 distressed debt 펀드 $16B 조성.
- **방어적 포지셔닝**: 2018~2021 vintage LBO의 부실화에 대비.
- **Asset-Based Finance** 강조: 은행 후퇴로 인한 신규 기회.
- 2025.10 Brookfield가 Oaktree 잔여 지분 $3B에 완전 인수 합의.

### 9.4 신용 시장 진단 (2025.11)

- "Complacency and carelessness" — 신용 기준 이완.
- First Brands, Tricolor 등 균열 사례는 "cockroaches in the coal mine"이지만 **시스템 위기는 아님**.
- 행동: 종목/발행자 선정에서 **보수적 기준 강화**, 새로운 진입은 매우 선별적으로.

---

## 10. "지금 살 것 같은 자산/종목" 판단 알고리즘

웹페이지 구현을 위한 의사코드 형태로 정리.

### 10.1 입력 데이터

```python
inputs = {
    # 시장 심리
    "vix": float,                          # 현재 VIX
    "vix_percentile_10y": float,           # 10년 percentile (0~100)
    "aaii_bull_bear_spread": float,        # AAII 설문 차이 (%)
    
    # 밸류에이션
    "sp500_forward_pe": float,
    "sp500_pe_percentile_10y": float,
    "shiller_cape": float,
    
    # 신용
    "hy_oas_bps": float,                   # ICE BofA HY Option-Adjusted Spread
    "ig_oas_bps": float,
    "hy_default_rate": float,              # trailing 12m %
    
    # 자금흐름·발행
    "ipo_volume_12m_percentile": float,
    "covenant_lite_pct": float,
    
    # 매크로
    "fed_funds_rate": float,
    "yield_curve_2s10s": float,
}
```

### 10.2 사이클 위치 점수화

```python
def cycle_score(inputs):
    """반환: -10 (극단 비관/저점) ~ +10 (극단 낙관/고점)"""
    score = 0
    
    # 약세 신호 (+1씩, 고점 가까울수록)
    if inputs["sp500_forward_pe"] > 22: score += 1
    if inputs["shiller_cape"] > 30: score += 1
    if inputs["hy_oas_bps"] < 300: score += 1
    if inputs["ig_oas_bps"] < 100: score += 1
    if inputs["vix"] < 13: score += 1
    if inputs["aaii_bull_bear_spread"] > 25: score += 1
    if inputs["ipo_volume_12m_percentile"] > 80: score += 1
    if inputs["covenant_lite_pct"] > 80: score += 1
    
    # 강세 신호 (-1씩, 저점 가까울수록)
    if inputs["sp500_forward_pe"] < 14: score -= 1
    if inputs["shiller_cape"] < 20: score -= 1
    if inputs["hy_oas_bps"] > 700: score -= 1
    if inputs["ig_oas_bps"] > 200: score -= 1
    if inputs["vix"] > 30: score -= 1
    if inputs["aaii_bull_bear_spread"] < -20: score -= 1
    if inputs["hy_default_rate"] > 6: score -= 1
    
    return score
```

### 10.3 모드 결정

```python
def position_mode(score):
    if score >= 6:   return "DEFENSIVE_STRONG"
    if score >= 3:   return "DEFENSIVE_MILD"
    if score <= -6:  return "AGGRESSIVE_STRONG"
    if score <= -3:  return "AGGRESSIVE_MILD"
    return "NEUTRAL"
```

### 10.4 자산군별 추천

```python
ALLOCATIONS = {
    "DEFENSIVE_STRONG": {
        "cash_short_treasuries": 30,
        "investment_grade_credit": 25,
        "high_yield_credit": 10,
        "us_equity_quality": 20,
        "us_equity_growth_ai": 5,
        "distressed_debt": 5,
        "real_assets": 5,
        "rationale": "사이클 후기·낙관 극단. 영구손실 회피 우선. 신용 우위, AI 집중 제거."
    },
    "DEFENSIVE_MILD": {
        "cash_short_treasuries": 20,
        "investment_grade_credit": 20,
        "high_yield_credit": 15,
        "us_equity_quality": 25,
        "us_equity_growth_ai": 10,
        "distressed_debt": 5,
        "real_assets": 5,
        "rationale": "약간 비싸다. 평소보다 수비 강화, 비대칭 베팅만 종목 단위에서 추가."
    },
    "NEUTRAL": {
        "cash_short_treasuries": 10,
        "investment_grade_credit": 15,
        "high_yield_credit": 20,
        "us_equity_quality": 30,
        "us_equity_growth_ai": 15,
        "distressed_debt": 5,
        "real_assets": 5,
        "rationale": "평소 균형. 종목 단위 가격 디스카운트 중심."
    },
    "AGGRESSIVE_MILD": {
        "cash_short_treasuries": 5,
        "investment_grade_credit": 10,
        "high_yield_credit": 25,
        "us_equity_quality": 30,
        "us_equity_growth_ai": 15,
        "distressed_debt": 10,
        "real_assets": 5,
        "rationale": "비관 우세, 가격 매력 회복. 신용·주식 비중 확대."
    },
    "AGGRESSIVE_STRONG": {
        "cash_short_treasuries": 0,
        "investment_grade_credit": 5,
        "high_yield_credit": 25,
        "us_equity_quality": 30,
        "us_equity_growth_ai": 10,
        "distressed_debt": 25,
        "real_assets": 5,
        "rationale": "극단 비관·신용 경색. distressed 최대 기회, 공격 모드."
    },
}
```

### 10.5 종목 단위 필터 (모드와 무관하게 적용)

```python
def stock_pass_filter(stock):
    """Marks식 종목 필터. 모두 True여야 매수 후보."""
    return all([
        stock["historical_pe_percentile"] < 50,      # 평균 이하 가격
        stock["upside_downside_ratio"] >= 3.0,       # 비대칭
        stock["worst_case_drawdown"] > -50,          # 영구손실 회피
        stock["has_durable_moat"] is True,           # 펀더멘털
        stock["leverage_reasonable"] is True,        # 부채 합리적
        stock["consensus_already_priced"] is False,  # 2차 사고: 컨센서스 미반영
    ])
```

### 10.6 출력 예시

```python
def marks_recommendation(inputs):
    score = cycle_score(inputs)
    mode = position_mode(score)
    allocation = ALLOCATIONS[mode]
    
    return {
        "cycle_score": score,
        "mode": mode,
        "allocation_pct": allocation,
        "key_message": allocation["rationale"],
        "memo_alignment": [
            "Sea Change (2022): 신용 우위",
            "Bubble Watch (2025): AI 집중 경계",
            "Gimme Credit (2025): HY > Equity risk-adjusted"
        ]
    }
```

### 10.7 현재(2025년 후반) 적용 예시

대략적 입력값(2025.12 기준 추정):
- VIX ≈ 14, percentile ≈ 30
- S&P 500 forward P/E ≈ 22~23
- Shiller CAPE ≈ 35+
- HY OAS ≈ 280~320 bps (압축)
- AAII Bull-Bear ≈ +15% 내외
- IPO 12m percentile ≈ 60
- Covenant-lite > 85%

→ 약세 신호 ~6개 → **DEFENSIVE_STRONG ~ MILD**
→ 모드: **Defensive (수비)**
→ 추천: **현금·IG·HY credit 확대, AI 대장주 비중 축소, distressed는 기다림(2027 대비 dry powder 축적)**

이는 Oaktree의 실제 2025년 포지셔닝과 일치한다 (Brookfield 인수 후 private credit 강화, distressed dry powder 축적, AI 거품 경계).

---

## 부록: Marks 인용구 핵심 모음 (웹페이지 UI에 활용 가능)

- "It's not what you buy, it's what you pay."
- "You can't predict. You can prepare."
- "Most great investments begin in discomfort."
- "Avoid the losers, and the winners will take care of themselves."
- "Risk means more things can happen than will happen."
- "Being too far ahead of your time is indistinguishable from being wrong."
- "The biggest investing errors come not from factors that are informational or analytical, but from those that are psychological."
- "Investing scared will ... make you insist on adequate margin of safety."
- "Toggling between aggressive and defensive is the greatest single thing that an investor can do."

---

## 참고 소스

### Oaktree 공식 메모
- [Insights (메모 전체)](https://www.oaktreecapital.com/insights)
- [Is It a Bubble? (2025.12)](https://www.oaktreecapital.com/insights/memo/is-it-a-bubble)
- [Gimme Credit (2025.03)](https://www.oaktreecapital.com/insights/memo/gimme-credit)
- [The Calculus of Value (2025.06)](https://www.oaktreecapital.com/insights/memo/the-calculus-of-value)
- [Easy Money (2024.01)](https://www.oaktreecapital.com/insights/memo/easy-money)
- [Further Thoughts on Sea Change (2023.05)](https://www.oaktreecapital.com/insights/memo/further-thoughts-on-sea-change)
- [I Beg to Differ](https://www.oaktreecapital.com/insights/memo/i-beg-to-differ)
- [Dispersion](https://www.oaktreecapital.com/insights/insight-commentary/market-commentary/dispersion)
- [The Roundup: December 2025 Edition](https://www.oaktreecapital.com/insights/insight-commentary/market-commentary/the-roundup-top-takeaways-from-oaktree-s-quarterly-letters-december-2025-edition)

### 외부 분석·인터뷰
- [How to Think About Risk (CFA Institute, 2024)](https://blogs.cfainstitute.org/investor/2024/09/13/how-to-think-about-risk-howard-marks-s-comprehensive-guide/)
- [A Sea Change: End of Easy Money (CFA Institute, 2023)](https://blogs.cfainstitute.org/investor/2023/06/13/howard-marks-cfa-three-sea-changes/)
- [Howard Marks on credit "carelessness" (CNBC, 2025.11)](https://www.cnbc.com/2025/11/12/veteran-investor-howard-marks-warns-over-credit-carelessness.html)
- [How to Invest in AI Without Getting Destroyed (Acquirer's Multiple, 2025.12)](https://acquirersmultiple.com/2025/12/howard-marks-how-to-invest-in-ai-without-getting-destroyed-by-the-bubble/)
- [Is AI a Bubble? Howard Marks Dissects the $5T Infrastructure Bet](https://www.ernestchiang.com/en/posts/2025/is-ai-a-bubble-howard-marks-dissects-the-5-trillion-infrastructure-bet/)
- [Oaktree's Credit Playbook (Private Markets Insights)](https://www.privatemarketsinsights.com/post/oaktree-s-credit-playbook-why-this-isn-t-your-grandma-s-private-credit)
- [Oaktree raises $16bn for largest ever distressed debt fund (Private Debt Investor)](https://www.privatedebtinvestor.com/oaktree-raises-16bn-for-largest-ever-distressed-debt-fund/)
- [Mastering the Market Cycle Summary (Novel Investor)](https://novelinvestor.com/notes/mastering-the-market-cycle-by-howard-marks/)
- [DATAROMA Oaktree Holdings](https://www.dataroma.com/m/holdings.php?m=oc)

### 도서
- *The Most Important Thing* (Columbia University Press, 2011)
- *Mastering the Market Cycle: Getting the Odds on Your Side* (Houghton Mifflin Harcourt, 2018)
