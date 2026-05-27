# Ray Dalio

> "He who lives by the crystal ball is destined to eat ground glass."
> — Ray Dalio

> "The biggest mistake investors make is to believe that what happened in the recent past is likely to persist."

본 문서는 Bridgewater Associates 창업자 Ray Dalio(1949~)의 매크로 투자 철학과 자산배분 프레임워크를 정리한다. 최종 목적은 "지금 Dalio라면 어떤 자산/종목을 살까/팔까"를 알고리즘화하여 웹페이지로 구현하는 것이므로, 추상적 원칙보다는 매크로 입력값 → 자산배분 출력으로 매핑되는 구체적 의사결정 기준에 초점을 둔다.

---

## 1. 핵심 철학 (한 줄 요약)

**"분산(diversification)이 투자에서 유일한 공짜 점심이며, 미래는 알 수 없으므로 모든 경제 환경에서 살아남을 수 있는 균형 포트폴리오를 짜라."**

Dalio의 투자 세계관은 세 축으로 구성된다.

1. **Principles(원칙)** — 의사결정은 감정이 아니라 명문화된 규칙(rules)으로. 실패 → 진단 → 원칙화 → 알고리즘화의 루프. Bridgewater 운용의 80% 이상이 시스템화된 규칙으로 작동한다.
2. **Pure Alpha** — 매크로 환경에 대한 적극적(active) 베팅. 30~40개 비상관(uncorrelated) 트레이드를 통화/채권/주식/원자재 시장에 동시 분산. 2025년 +33% 수익(역사상 최고 수준)을 기록.
3. **All Weather** — 매크로 환경을 맞히지 못해도 살아남는 패시브(passive) 균형 포트폴리오. 리스크 패리티(Risk Parity) 개념을 1996년 처음 정립. 2025년 +20.4% 수익.

핵심 명제는 **"미래의 매크로 환경(성장↑↓ × 인플레↑↓)은 4분면 중 어디로든 갈 수 있으니, 자본(capital) 비중이 아닌 **리스크(risk) 기여도**를 4분면에 균등 배분하라"** 이다.

---

## 2. 매크로 프레임워크

### 2.1 경제 머신(Economic Machine)

Dalio는 경제를 세 가지 힘의 합성으로 본다.

```
경제 = 생산성 성장(추세선) + 단기 부채 사이클(5~8년) + 장기 부채 사이클(50~75년)
```

| 구분 | 주기 | 본질 |
|------|------|------|
| **생산성 성장** | 추세선 | 장기적으로 경제 성장의 원천. 기술/교육/제도. 단기에는 거의 변동 없음 |
| **단기 부채 사이클** | 5~8년 | 연준의 금리 조정에 의한 신용 확장/수축. 일반적 경기침체-회복 사이클 |
| **장기 부채 사이클** | 50~75년 | 부채/GDP 누적 한계 → 통화정책 무력화 → 디레버리징 강제. 대공황(1929), 2008, 그리고 Dalio가 보는 2025~2035 |

세 가지 실용 원칙:
- 부채가 소득보다 빨리 늘면 안 됨 → 결국 부채 부담이 무너뜨림
- 소득이 생산성보다 빨리 늘면 안 됨 → 경쟁력 상실
- 무엇보다 **생산성을 끌어올리는 것**이 장기적으로 가장 중요

### 2.2 4 Quadrant 프레임워크 (성장 × 인플레이션)

매크로 환경을 결정하는 두 변수는 **(1) 성장률(기대 대비)** 과 **(2) 인플레이션(기대 대비)** 이다. 이로부터 4분면이 나온다.

|  | 성장 ↑ (기대 상회) | 성장 ↓ (기대 하회) |
|--|------------------|------------------|
| **인플레 ↑** | Q1: 원자재, 신흥국 주식, 금, 인플레 연동채(TIPS) | Q2(스태그플레이션): 금, 원자재, TIPS, 단기물 |
| **인플레 ↓** | Q4(골디락스): 주식, 회사채, 신흥국 채권 | Q3(디플레/침체): 장기 미국채(US Treasuries), 현금 |

**핵심 통찰**: 4개 환경 각각에서 잘 작동하는 자산이 다르므로, 4개 환경에 **리스크 기여도가 균등**하도록 자본을 배분하면, 어떤 환경이 오든 큰 손실 없이 통과할 수 있다. 이것이 All Weather의 본질이다.

### 2.3 자산의 본질적 성격

| 자산 | 본질 | 잘 작동하는 환경 |
|------|------|----------------|
| **주식(Equities)** | 미래 현금흐름의 현재가치, 명목 GDP 성장에 베팅 | 성장↑ 인플레↓ (Q4) |
| **장기 명목채(Nominal LT Bonds)** | 미래 금리 하락에 베팅, 디플레 헷지 | 성장↓ 인플레↓ (Q3) |
| **인플레 연동채(TIPS, ILBs)** | 실질금리에 베팅, 인플레 헷지 | 성장↑↓ 인플레↑ |
| **원자재(Commodities)** | 현물 수급, 인플레 헷지 | 성장↑ 인플레↑ (Q1) |
| **금(Gold)** | 통화 디베이스먼트 헷지, 비신용(non-credit) 자산 | 인플레↑, 실질금리↓, 위기 |
| **현금** | 실질금리에 베팅 | 단기 위기 |

---

## 3. All Weather Portfolio

### 3.1 자산배분 비율 (소매 버전)

| 자산 | 비중 | 대표 ETF |
|------|-----|---------|
| 미국 주식 | **30%** | VTI, SPY, IVV |
| 장기 미국채(20~25년) | **40%** | TLT, VGLT |
| 중기 미국채(7~10년) | **15%** | IEF, VGIT |
| 금 | **7.5%** | GLD, IAU |
| 광범위 원자재 | **7.5%** | DBC, PDBC, GSG |

### 3.2 왜 이 비율인가 — Risk Parity의 본질

**잘못된 직관**: "60% 주식 + 40% 채권 = 균형 잡힌 포트폴리오"

**Dalio의 반박**: 60/40 포트폴리오의 **리스크 기여도**를 분해하면 주식이 90% 이상을 차지한다. 주식의 변동성(15~16%)이 채권 변동성(4~5%)의 3~4배이기 때문이다. 따라서 60/40은 사실상 **주식 단일 베팅**이다.

**Risk Parity의 해법**:
1. 저변동성 자산(채권)에 **자본 비중을 더 크게** 배분 → 리스크 기여도 균등화
2. 그래도 부족하면 안전자산을 **레버리지** (Bridgewater 기관 버전)
3. 소매 버전은 레버리지 없이 채권 비중 55%(장기 40 + 중기 15)로 근사

**4 Quadrant 리스크 균등 배분**:
- 성장↑ → 주식 30%
- 성장↓ → 채권 55%
- 인플레↑ → 금 + 원자재 15%
- 인플레↓ → 명목채(채권 55%가 동시에 커버)

**역사적 성과**:
- 표준편차: 약 7~8% (S&P 500의 절반)
- 최대 손실(drawdown): -15% 내외 (S&P 500은 -50%)
- CAGR: 약 6~8% (장기)
- 트레이드오프: 강세장에서는 주식 100%보다 수익률 낮음

---

## 4. 부채 사이클(Big Debt Cycle) 분석

### 4.1 6단계 부채 사이클

Dalio는 『How Countries Go Broke』(2025)와 『Principles for Navigating Big Debt Crises』(2018)에서 부채 위기를 6단계로 정리.

| 단계 | 명칭 | 특징 |
|------|------|------|
| **1** | The Early Part of the Cycle | 부채 대비 자산이 견조, 신중한 차입, 부채/GDP 안정 |
| **2** | The Bubble | 자산 가격 상승, 차입 확대, 모두가 부유해진다고 믿음 |
| **3** | The Top | 중앙은행 금리 인상, 자산 가격 정점 |
| **4** | The Depression | 디레버리징, 자산 가격 폭락, 신용 경색, 디플레 압력 |
| **5** | The Beautiful Deleveraging | 부채 구조조정 + QE + 통화 절하의 균형. 명목 성장률 > 명목 금리 |
| **6** | Pushing on a String / Great Disorder | 통화정책 무력화, 통화 디베이스먼트, 사회적 갈등, 지정학적 충돌, 통화/자산 가치 붕괴 |

### 4.2 Beautiful vs Ugly Deleveraging

**Beautiful Deleveraging (Stage 5)**:
- 부채 재조정(restructuring)으로 시간 분산
- 중앙은행이 화폐를 찍어 부채를 매입(QE)
- 두 가지를 **균형 있게** 시행
- 결과: 부채 부담↓, 명목 성장↑, 자산 가격 회복
- 예: 2010~2019 미국

**Ugly Deleveraging**:
- 부채가 외화 표시일 때 발생 (자국 통화로 찍을 수 없음)
- 통화가치 붕괴, 인플레 폭주
- 예: 1990년대 신흥국, 2002 아르헨티나

### 4.3 현재 미국 진단 (2024~2025 Dalio 발언)

Dalio는 2025년 발언에서 미국이 **Stage 5의 후반부(highly dangerous)에서 Stage 6의 진입부**에 있다고 명시.

핵심 수치(Dalio 인용):
- 미 정부 부채가 세수의 **6배**
- 연간 약 **$2조 적자** + **$1조 이자 비용** + **$9조 만기 차환** = **연 $12조 신규 국채 발행** 필요
- 부채 한도 협상, 정치 양극화 → "debt death spiral"

Stage 5→6의 마커:
1. 거대하고 빠르게 증가하는 정부 부채 → 기축통화 가치 우려 → 법정통화 이탈 → 금/비법정자산으로 이동
2. 국내 소득/부의 격차 → 좌우 포퓰리즘 → 타협 불가능한 갈등
3. 단일 패권 질서 → 강대국 충돌 질서 (미중 갈등)

Dalio는 향후 **5~10년 내 "great disorder"(대혼란)** 시기가 거의 확실하다고 예측.

---

## 5. 종목/자산 선정 기준

Dalio는 **개별 종목 픽커가 아니다**. 의사결정은 (1) 매크로 환경 진단 → (2) 자산군(asset class) 배분 → (3) ETF/대표 종목으로 구현 순으로 흐른다.

### 5.1 매크로 환경에 따른 자산 선호 매트릭스

| 매크로 진단 | 비중 확대 | 비중 축소 |
|-----------|---------|---------|
| **인플레이션 우려 ↑** | 금(GLD/IAU), TIPS, 원자재(DBC), 광산주 | 명목 장기채(TLT), 성장주 |
| **성장 둔화 / 침체 우려** | 장기 미국채(TLT), 금, 방어주(필수소비, 헬스케어) | 경기민감주, 고PE 기술주 |
| **달러 약세 / 디베이스먼트** | 금, 비미국 자산, 신흥국 통화, 비트코인(소량) | 미국채(특히 장기), 달러 현금 |
| **부채 위기 후반(Stage 5/6)** | 금 10~15%, 비신용 자산, 실물자산 | 정부 명목채, 통화 |
| **지정학 갈등 격화** | 금, 방위(LMT, RTX), 에너지, 본국 자산 | 적대국 노출 자산 |
| **AI 생산성 혁명** | AI 인프라(NVDA, AVGO 등 — 단 밸류에이션 주의) | 대체될 노동집약 섹터 |

### 5.2 인플레이션 헷지 비중 결정 규칙

Dalio의 **2025년 갱신된 권고**: **포트폴리오의 10~15%를 금에 배분**. 이는 전통 All Weather의 7.5%에서 상향된 것으로, Stage 5/6 진입에 대한 반영.

| 부채/GDP 상황 | 금 권고 비중 |
|-------------|-----------|
| 정상기 (Stage 1~3) | 5~7.5% |
| Stage 4~5 진입 | 10% |
| Stage 5 후반~6 | **15%** (현재 권고) |
| Stage 6 본격화 | 15%+ + 다양한 실물자산 |

추가 헷지 옵션:
- **TIPS**: 인플레 연동, 실질금리 헷지
- **원자재 광범위 ETF**: DBC, PDBC, GSG
- **비트코인**: Dalio는 한때 회의적이었으나 2024년 이후 "금의 대안 중 하나"로 일부 인정. 단, 변동성/규제 리스크로 권고 비중은 낮음
- **광산주**: 금/은 광산주는 금 가격에 대한 레버리지 효과

---

## 6. 매수/매도 결정 프레임워크

### 6.1 사이클 단계별 자산 회전

| 사이클 단계 | 매수 | 매도 |
|-----------|------|------|
| **사이클 초기 (회복기)** | 주식↑, 회사채, 신흥국 | 현금↓, 장기채↓ |
| **사이클 중반 (확장기)** | 주식, 원자재(인플레 시작) | 장기채(금리 상승) |
| **사이클 정점 (인플레 가속)** | 금, 원자재, TIPS, 단기물 | 성장주, 장기채 |
| **사이클 정점 (금리 인상 후반)** | 단기 현금, 금 | 위험자산 전반 |
| **침체 진입** | 장기 미국채(TLT), 금 | 주식, 회사채, 신흥국 |
| **침체 깊은 단계 / Beautiful Deleveraging** | 주식(공포 매수), 회사채, 신흥국 | 현금 |
| **Stage 5/6 부채 위기** | **금, 실물자산, 비신용 자산** | **명목 정부채, 통화** |

### 6.2 의사결정 트리거 지표

Dalio가 자주 언급하는 모니터링 지표:
1. **부채/GDP 비율** 변화율
2. **명목 금리 vs 명목 성장률** (둘의 격차가 부채 지속가능성 결정)
3. **실질금리** (특히 10년물 TIPS 수익률)
4. **달러 인덱스(DXY)** 및 외환보유고 다변화
5. **금/S&P 비율** (위험자산 대비 금의 상대 매력)
6. **신용 스프레드** (회사채 - 국채)
7. **수익률 곡선** (10년-2년)
8. **연준 자산 규모 / GDP** (통화 디베이스먼트 정도)

### 6.3 리밸런싱 원칙

- 연 1~2회 정기 리밸런싱 (목표 비중에서 ±5%p 이탈 시)
- 사이클 단계 전환 신호 포착 시 비중 조정 (예: Stage 4→5 진입 시 금 7.5% → 15%)
- 절대 **레버리지 없이** 시작 (기관 버전은 안전자산 레버리지 사용)

---

## 7. Bridgewater 13F 최근 포지션 (2024~2025)

> 13F는 미국 주식 long-only 포지션만 공시하므로, Bridgewater 전체 운용(글로벌 매크로, 채권, 통화, 파생)의 일부분에 불과함에 유의.

### 7.1 Q4 2024 (2025년 2월 13일 공시)

- 총 보유 종목 수: 691개
- 총 운용 규모(13F 기준): $21.8B (Q3 $17.7B → Q4 $21.8B, +23.5%)
- 168개 포지션 청산, 86개 신규 진입

**상위 보유**:
| 순위 | 종목 | 코멘트 |
|-----|------|-------|
| 1 | **SPY** (SPDR S&P 500 ETF) | Q4에 $4.3B 매수 — 10배 확대, 단일 포지션이 다른 상위 20개 합보다 큼 |
| 2 | **IVV** (iShares S&P 500) | SPY와 함께 미국 주식 광범위 노출 |
| 3 | **IEMG** (iShares Core MSCI Emerging Markets) | 신흥국 노출 (Q3 2025에 -93% 청산) |
| 4 | **GOOGL** | 비중 축소 (차익 실현) |
| 5 | **NVDA** | 비중 축소 |

**비중 확대**: Vistra (전력/AI 데이터센터), AMD, Constellation Energy (원전), PayPal, McKesson
**비중 축소**: Alphabet, Nvidia, Meta, Microsoft, Amazon (Mag 7 차익 실현)

### 7.2 Q2 2025

- 상위 보유: SPY, IVV, IEMG, NVDA 등
- 신흥국(IEMG) 보유 유지, 금/산업금속 헷지 유지

### 7.3 Q3~Q4 2025 (전략 전환)

- **IEMG -93%**: 신흥국 노출 대폭 축소 (부채 사이클/성장 둔화 우려)
- **NVDA -2/3**: 엔비디아 2/3 청산
- **MSFT, GOOGL** 추가 축소
- **알리바바, 바이두 등 중국 종목** 청산
- 대신 **미국 주식(S&P)** 더블다운
- **GLD** 일부 차익 실현 (가격 급등 후)

### 7.4 Q4 2025

- 1,040개 종목, $27.4B
- 상위: SPY, IVV, NVDA, LRCX (Lam Research, 반도체 장비), CRM (Salesforce)

### 7.5 펀드별 2025 성과

| 펀드 | 2025 수익률 |
|------|----------|
| **Pure Alpha** | **+33%** (역사적 최고 수준) |
| **All Weather** | **+20.4%** |
| **Asia Total Return** | **+36.9%** |
| **China Total Return** | **+34.2%** |

흥미로운 점: Bridgewater는 13F 미국 주식에서는 신흥국/중국 노출을 줄였지만, 별도 운용 펀드(Asia/China Total Return)에서는 30%+ 수익을 기록 — 즉 시점/방법론에 따라 별개 베팅을 운용.

---

## 8. 미중 갈등과 "Changing World Order" 관점

### 8.1 핵심 가설

Dalio의 『Principles for Dealing with the Changing World Order』(2021)의 핵심:

> "지난 500년간 패권국은 평균 200~300년 주기로 흥망성쇠한다. 미국은 지금 쇠퇴기, 중국은 부상기에 있다."

흥망 지표 (8개):
교육 → 혁신/기술 → 경쟁력 → 군사력 → 무역 → 산업 생산 → 금융 중심 → 기축통화 (순서대로 흥하고, 역순으로 쇠함)

미국은 현재 **기축통화 지위**가 마지막 보루이며, 이것마저 흔들리고 있다는 것이 Dalio의 진단.

### 8.2 중국에 대한 견해

**긍정**:
- 거대한 내수 시장, 생산성 향상, 기술 경쟁력
- 2010년대~2020년대 초 Dalio는 적극적 중국 투자 옹호자
- 위안화의 기축통화 잠재력

**부정 (2024~2025 입장 변화)**:
- 중국도 자체적인 부채 사이클 문제 (부동산, 지방정부)
- 미중 갈등으로 인한 디커플링
- 자본 통제, 정치적 리스크
- → Bridgewater 13F에서 중국 종목 청산은 이런 관점의 반영

**현재 권고**: 중국 노출은 **소량 유지**(글로벌 분산 차원), but 과거처럼 큰 베팅은 자제

### 8.3 신흥국 투자 기회

- 미중 갈등의 **수혜국**: 인도, 베트남, 멕시코, 인도네시아
- "China + 1" 전략의 수혜
- 단, 2025년 들어 Bridgewater는 신흥국 노출도 줄임 → 글로벌 성장 둔화 우려가 미중 디커플링 수혜를 압도한다는 판단

### 8.4 5대 글로벌 메가 트렌드 (Dalio, WEF 2024)

1. **부채 사이클** (현재 진행형)
2. **국내 정치 갈등** (포퓰리즘, 양극화)
3. **국제 질서 재편** (미중 갈등)
4. **자연 재해/기후 변화**
5. **기술 혁명** (AI, 생산성 잠재력 — 단 부채 문제를 자체적으로 해결하기엔 부족)

---

## 9. 현재 시장(2025년 후반) 견해

### 9.1 미국 부채 위기

Dalio의 최근 LinkedIn/X/Fortune 인터뷰 핵심 메시지:

> "The U.S. is in a debt death spiral. The next big debt crisis won't come from banks. It will come from governments."

수치적 진단:
- 부채/GDP 약 125% (2차대전 정점 수준)
- 연간 이자 비용이 국방 예산 초과
- 만기 차환 압력 누적
- 정치적 양극화로 재정 긴축 불가능

### 9.2 통화 디베이스먼트 트레이드

> "Long gold returned 65% in dollar terms in 2025, outperforming the S&P (+18%). In gold-money terms, the S&P fell 28%."

Dalio의 권고:
- **포트폴리오의 10~15%를 금 또는 비트코인**에 배분
- 명목 정부채 비중 축소
- 실물자산(원자재, 인프라) 비중 유지

### 9.3 AI/기술주 견해

- Mag 7은 AI 기대로 **고평가** 상태
- 생산성 혁명은 실재하나, 미국 부채 문제를 자체적으로 풀 만큼 빠르지 않음
- AI는 **노동시장 양극화**를 가속 → 사회 갈등 → Stage 5/6 진행 가속화

### 9.4 지정학적 견해

- 1930년대와 유사한 "great disorder" 진입
- 미중 갈등은 경제 전쟁(관세, 제재, 기술 통제) 형태
- 대만 리스크 잠재
- → **금**, **방위주**, **에너지 안보** 종목 매력

### 9.5 2025년 Dalio 권고 포트폴리오 (요약)

전통 All Weather에서 다음 조정:
- 미국 주식 30% → **25%** (고평가 + Stage 5/6 리스크)
- 장기 미국채 40% → **25%** (통화 디베이스먼트 우려)
- 중기 미국채 15% → **10%**
- 금 7.5% → **15%**
- 원자재 7.5% → **10%**
- **신규**: 신흥국/비미국 주식 **10%**, 비트코인/대안 **5%**

(이는 Dalio의 명시적 단일 권고가 아니라, 최근 발언들을 종합한 추정치)

---

## 10. "지금 Dalio라면 어떤 자산/종목을 살까/팔까" 판단 알고리즘

### 10.1 입력 변수

```typescript
interface MacroInputs {
  // 성장 지표
  gdpGrowthYoY: number          // 실질 GDP YoY %
  gdpGrowthVsExpected: number   // 컨센서스 대비 편차
  pmiManufacturing: number      // 50 기준
  unemploymentRate: number

  // 인플레이션 지표
  cpiYoY: number                // 헤드라인 CPI YoY %
  coreCpiYoY: number
  inflationVsExpected: number   // 컨센서스 대비 편차

  // 금리/통화
  fedFundsRate: number
  yield10y: number
  real10yYield: number          // 10y TIPS yield
  dxy: number                   // Dollar Index

  // 부채 사이클
  debtToGdp: number             // 정부 부채/GDP
  interestToRevenue: number     // 이자비용/세수
  fiscalDeficitPct: number      // 재정적자/GDP

  // 시장 가격
  sp500Pe: number               // Shiller CAPE 권장
  goldPrice: number
  creditSpread: number          // HY - Treasury

  // 지정학
  geopoliticalRiskIndex: number // GPR Index
}
```

### 10.2 진단 로직

```pseudocode
function diagnoseDalio(inputs: MacroInputs): Diagnosis {
  // Step 1: 부채 사이클 단계 판정
  let debtCycleStage
  if (inputs.debtToGdp < 60) stage = 1-2
  else if (inputs.debtToGdp < 90) stage = 3
  else if (inputs.debtToGdp < 110) stage = 4
  else if (inputs.debtToGdp < 130 && inputs.interestToRevenue < 0.20) stage = 5_early
  else if (inputs.interestToRevenue >= 0.20) stage = 5_late_to_6  // 현재 미국

  // Step 2: 4 Quadrant 판정
  const growthSurprise = inputs.gdpGrowthVsExpected
  const inflationSurprise = inputs.inflationVsExpected
  let quadrant
  if (growthSurprise > 0 && inflationSurprise > 0) quadrant = Q1  // 성장↑ 인플레↑
  if (growthSurprise < 0 && inflationSurprise > 0) quadrant = Q2  // 스태그플레이션
  if (growthSurprise < 0 && inflationSurprise < 0) quadrant = Q3  // 침체/디플레
  if (growthSurprise > 0 && inflationSurprise < 0) quadrant = Q4  // 골디락스

  return { debtCycleStage, quadrant, riskFlags: [...] }
}
```

### 10.3 자산배분 출력

```pseudocode
function dalioAllocation(diagnosis): Allocation {
  // 기본: All Weather
  let alloc = {
    stocks: 30, longBonds: 40, midBonds: 15,
    gold: 7.5, commodities: 7.5
  }

  // 부채 사이클 단계별 조정
  switch (diagnosis.debtCycleStage) {
    case 5_late_to_6:  // 현재 미국
      alloc.stocks       -= 5    // 25%
      alloc.longBonds    -= 15   // 25%
      alloc.midBonds     -= 5    // 10%
      alloc.gold         += 7.5  // 15%
      alloc.commodities  += 2.5  // 10%
      alloc.emergingMkts = 10    // 신규
      alloc.crypto       = 5     // 신규 (BTC)
      break
    // ...
  }

  // 4분면별 추가 틸트
  switch (diagnosis.quadrant) {
    case Q1: // 성장↑ 인플레↑
      alloc.commodities += 5; alloc.gold += 2.5; alloc.longBonds -= 7.5
      break
    case Q2: // 스태그플레이션
      alloc.gold += 5; alloc.tips += 10; alloc.stocks -= 5; alloc.longBonds -= 10
      break
    case Q3: // 침체
      alloc.longBonds += 10; alloc.stocks -= 10
      break
    case Q4: // 골디락스
      alloc.stocks += 10; alloc.longBonds -= 5; alloc.commodities -= 5
      break
  }

  return normalize(alloc)
}
```

### 10.4 종목/ETF 추천 매핑

```pseudocode
function pickInstruments(allocation): TickerList {
  return {
    stocks_us:      ['SPY', 'IVV', 'VTI'],
    stocks_em:      ['IEMG', 'VWO'],     // 신흥국 비중 ↑ 시
    longBonds:      ['TLT', 'VGLT'],
    midBonds:       ['IEF', 'VGIT'],
    tips:           ['SCHP', 'VTIP'],    // 인플레↑ 시
    gold:           ['GLD', 'IAU'],
    miners:         ['GDX', 'GDXJ'],     // 금 레버리지 시
    commodities:    ['DBC', 'PDBC'],
    energy:         ['XLE'],             // 인플레↑ 시
    defense:        ['ITA', 'LMT', 'RTX'], // 지정학 리스크↑ 시
    crypto:         ['IBIT', 'BTC'],     // 디베이스먼트 헷지
    ai_infra:       ['NVDA', 'AVGO'],    // 단 PE 50 이상이면 비중 제한
  }
}
```

### 10.5 매수/매도 신호 룰셋

```pseudocode
function generateSignals(current, target): Signal[] {
  const signals = []

  // 디베이스먼트 트리거
  if (inputs.real10yYield < 1.0 && inputs.dxy < 95) {
    signals.push({ action: 'BUY', asset: 'GLD',
                   reason: '실질금리 하락 + 달러 약세 → 금 강세' })
  }

  // 부채 위기 트리거
  if (inputs.interestToRevenue > 0.20) {
    signals.push({ action: 'SELL', asset: 'TLT',
                   reason: '이자비용 급증 → 장기 국채 위험' })
    signals.push({ action: 'BUY', asset: 'GLD/BTC',
                   reason: '통화 디베이스먼트 헷지' })
  }

  // 침체 트리거
  if (inputs.yieldCurve < 0 && inputs.unemploymentRate > 4.5) {
    signals.push({ action: 'BUY', asset: 'TLT',
                   reason: '침체 진입 → 장기채 강세' })
    signals.push({ action: 'SELL', asset: 'HY 회사채',
                   reason: '신용 스프레드 확대 우려' })
  }

  // 인플레이션 트리거
  if (inputs.coreCpiYoY > 4.0 && trend === 'rising') {
    signals.push({ action: 'BUY', asset: 'TIPS/DBC',
                   reason: '인플레 가속' })
    signals.push({ action: 'SELL', asset: 'TLT',
                   reason: '명목 장기채 손실 우려' })
  }

  // Mag 7 / AI 과열
  if (inputs.sp500Pe > 35 && magSevenConcentration > 0.30) {
    signals.push({ action: 'TRIM', asset: 'NVDA/MSFT/GOOGL',
                   reason: 'AI 거품 우려, 차익 실현' })
  }

  return signals
}
```

### 10.6 현재(2025년 후반) Dalio의 실제 시그널 (요약)

| 액션 | 자산/종목 | 근거 |
|------|---------|------|
| **BUY** | GLD, IAU (금 ETF) | Stage 5/6 부채 위기, 통화 디베이스먼트 |
| **BUY** | DBC, 광범위 원자재 | 인플레 헷지, 실물자산 선호 |
| **BUY** | TIPS (SCHP) | 인플레 연동, 실질금리 헷지 |
| **BUY (소량)** | IBIT/BTC | 비법정 통화 대안 (10~15% 중 일부) |
| **HOLD/TRIM** | SPY, IVV | 분산 유지하되 고평가 주의 |
| **TRIM** | NVDA, MSFT, GOOGL (Mag 7) | AI 거품 + 차익 실현 |
| **SELL** | TLT, 장기 미국채 | 부채 위기, 통화 디베이스먼트로 명목채 위험 |
| **SELL/REDUCE** | IEMG, 신흥국 광범위 | 글로벌 성장 둔화 우려 (Bridgewater 13F 행보) |
| **SELL** | 중국 개별주(BABA, BIDU) | 미중 디커플링, 정치 리스크 |
| **NEUTRAL** | 방위주(LMT, RTX, ITA) | 지정학 갈등 → 매력 ↑ |
| **NEUTRAL** | 에너지(XLE) | 인플레/지정학 → 매력 ↑ |

---

## 11. Dalio 투자 철학 핵심 인용

> "He who lives by the crystal ball is destined to eat ground glass."
> — 미래는 예측 불가, 분산하라

> "Diversification is the only free lunch in investing."

> "The biggest mistake investors make is to believe that what happened in the recent past is likely to persist."

> "Cash is trash."
> — 인플레/디베이스먼트 환경에서 현금은 가치 손실

> "If you don't own gold, you know neither history nor economics."

> "Pain + Reflection = Progress."

> "I'd rather be the one with the principles than the one with the answers."

---

## 12. 참고 자료

### 1차 자료
- Dalio, Ray. *Principles: Life and Work* (2017)
- Dalio, Ray. *Principles for Navigating Big Debt Crises* (2018) — [무료 PDF](https://www.principles.com/big-debt-crises)
- Dalio, Ray. *Principles for Dealing with the Changing World Order* (2021)
- Dalio, Ray. *How Countries Go Broke* (2025)
- Ray Dalio LinkedIn / X (@RayDalio) — 정기 매크로 분석
- Bridgewater Associates Research — bridgewater.com/research-and-insights

### 13F / 운용 데이터
- [Bridgewater Q4 2024 13F](https://13f.info/13f/000117266125000823-bridgewater-associates-lp-q4-2024)
- [Bridgewater Q2 2025 13F](https://13f.info/13f/000117266125003151-bridgewater-associates-lp-q2-2025)
- [Whalewisdom — Bridgewater](https://whalewisdom.com/filer/bridgewater-associates-inc)

### 최근 인터뷰/기사
- [CNBC (2025-09): Gold and non-fiat as stronger stores of value](https://www.cnbc.com/2025/09/19/ray-dalio-says-gold-non-fiat-currencies-will-be-stronger-stores-of-value-as-us-debt-mounts.html)
- [Fortune (2025-07): 15% gold/crypto allocation](https://fortune.com/2025/07/30/ray-dalio-stocks-bonds-federal-deficit-portfolio-gold-bitcoin/)
- [Fortune (2026-03): "Most dangerous phase of the Big Cycle"](https://fortune.com/2026/03/14/ray-dalio-big-cycle-debt-crisis-political-disorder-world-order/)
- [Global Times (2025-09): US in "highly dangerous fifth stage"](https://www.globaltimes.cn/page/202509/1342951.shtml)
- [Hedgeweek: Pure Alpha +33% in 2025](https://www.hedgeweek.com/bridgewaters-pure-alpha-outpaces-peers-with-33-2025-gain/)

### 해설/리서치
- [Optimized Portfolio — All Weather Review](https://www.optimizedportfolio.com/all-weather-portfolio/)
- [Bridgewater — The All Weather Story](https://www.bridgewater.com/research-and-insights/the-all-weather-story)
- [Macro-Ops — Holy Grail Allocation](https://macro-ops.com/ray-dalio-portfolio-allocation-strategy-holy-grail/)
- [Allio — The Macro Masterpiece](https://www.alliocapital.com/macroscope/the-macro-masterpiece)

---

*문서 작성일: 2026-05-27. 시장 데이터 및 Dalio 발언은 2025년 후반~2026년 초 기준.*
