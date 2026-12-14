# 📈 2026-12-15 (화) 아침 브리핑

> 생성 07:50 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(12-14, 월) 국내 증시는 기관 순매수에 힘입어 코스피 +1.32%(5,131.24)·코스닥 +3.71%(734.17)로 반등했다(외국인은 코스피에서 9,643억원 순매도 지속). 같은 날 美 증시는 마이크로소프트 Azure의 11시간 스토리지 장애와 AI 설비투자 지속 가능성에 대한 우려가 겹치며 S&P500 -1.15%(6,984.58)·나스닥 -1.18%(23,308.75)로 하락 마감했다.
- 관심 종목은 테슬라(+3.84%, 합병 결렬 후폭풍 매도세 진정)·스페이스X(+1.51%, 골드만삭스 강세 의견 유지)·SK하이닉스(+2.23%, 코스피 상승 주도주 중 하나)는 올랐으나, 마이크로소프트(-2.66%, Azure 장애·보안 우려)·AMD(-2.80%)·애플(-1.77%)·알파벳(-0.84%)·삼성전자(-0.23%, 나홀로 하락)는 내렸다.
- 오늘(12-15)은 美 11월 PPI(생산자물가지수)가 22:30 KST 발표 예정이며, 그 외 확인된 주요 지표·실적·휴장 일정은 없다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,131.24 | +1.32% | 12-14 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 734.17 | +3.71% | 12-14 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 6,984.58 | -1.15% | 12-14 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 23,308.75 | -1.18% | 12-14 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(12-15)·전 거래일(12-14) 정상 개장이다(12월 중 한국·美 모두 12-25만 휴장, 美는 12-24 조기폐장 추가, [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/)·[investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), 12-15 조회). KOSPI 12-14 종가·등락률은 [tradingeconomics.com](https://tradingeconomics.com/south-korea/stock-market)으로 교차 확인했고 완전히 일치한다(5,131.24·+1.32%). 등락률은 전 거래일(12-11) 종가(KOSPI 5,064.32·KOSDAQ 707.88·S&P500 7,066.17·NASDAQ 23,587.96, 모두 [2026-12-14 일일 브리핑](2026-12-14-NewsBriefing.md)에서 이미 원문 출처와 함께 확인된 값)와 위 12-14 종가를 `python3 -c`로 직접 계산.</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 105.92 | +0.39% | 12-14 (ET) | [investing.com](https://www.investing.com/indices/usdollar-historical-data) |
| USD/JPY | 161.87 | +0.42% | 12-14 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-14?from=USD&to=JPY,KRW) |
| USD/KRW | 1,325.38 | -0.01% | 12-14 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-14?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 818.81 | -0.42% | 12-14 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-14?from=JPY&to=KRW) |

<sub>등락은 전 거래일(12-11) 값(DXY 105.51, [investing.com](https://www.investing.com/indices/usdollar-historical-data); USD/JPY 161.20·USD/KRW 1,325.50, [Frankfurter 12-11](https://api.frankfurter.dev/v1/2026-12-11?from=USD&to=JPY,KRW); JPY/KRW 822.26, [JPY 기준](https://api.frankfurter.dev/v1/2026-12-11?from=JPY&to=KRW), 모두 [2026-12-14 일일 브리핑](2026-12-14-NewsBriefing.md)에서 이미 확인된 값)과 비교해 `python3 -c`로 계산.</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플($4.83T) · 2. 알파벳($3.28T) · 3. 마이크로소프트($3.27T) ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/))

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $332.67 | -1.77% | 12-14 종가 | MarketWatch는 나스닥100 기술적 지표에서 애플에도 약세 신호가 나타난다고 분석했으나, Citi는 2027년 아이폰 수요 회복력을 근거로 낙관적 전망을 유지했다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 알파벳 (GOOGL) | $266.59 | -0.84% | 12-14 종가 | 구글이 범용 AI 비서를 지향하는 새 Gemini 에이전트를 출시했다 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 마이크로소프트 (MSFT) | $428.19 | -2.66% | 12-14 종가 | Azure 스토리지가 11시간 장애를 겪은 데 이어 해커가 보안 취약점을 악용해 정부기관 80곳을 공격했다는 보도가 겹쳤다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| AMD | $408.50 | -2.80% | 12-14 종가 | 장중 한때 브로드컴과 함께 대형 기술주 복귀 매수세로 반등했으나 결국 하락 마감했다 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 테슬라 (TSLA) | $362.57 | +3.84% | 12-14 종가 | 스페이스X와의 합병 결렬 후폭풍 매도세가 진정되며 반등했다 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $146.95 | +1.51% | 12-14 종가 | 골드만삭스가 강세 의견을 유지한 가운데 트럼프 계좌 대상 아동 약 200만명에게 주식 1주씩을 증여했다는 보도가 나왔다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 175,500원 | -0.23% | 12-14 종가 | 코스피 반등에도 나홀로 하락 마감했고, 4분기 실적이 시장 기대치를 밑돌 것이라는 전망에 목표주가가 낮아졌다 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,191,000원 | +2.23% | 12-14 종가 | 코스피 상승을 이끈 대형주 중 하나로 꼽히며 반등세에 동참했다 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>등락률은 전 거래일(12-11) 종가(애플 $338.65·알파벳 $268.85·마이크로소프트 $439.91·AMD $420.28·테슬라 $349.17·스페이스X $144.76·삼성전자 175,900원·SK하이닉스 1,165,000원, 모두 [2026-12-14 일일 브리핑](2026-12-14-NewsBriefing.md)에서 이미 원문 출처와 함께 확인된 값)와 위 12-14 종가를 `python3 -c`로 직접 계산. 나스닥 Top3 순위는 조회 시각(stockanalysis.com) 기준이며 종가 기준일 표기는 페이지에 없음. 알파벳·마이크로소프트는 watchlist 3번과 Top3에 중복돼 한 번만 표기. 애플 메모의 출처는 [stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 MarketWatch·Invezz 기사(12-14), 알파벳은 [stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 PYMNTS·CNBC 기사(12-14), 마이크로소프트는 [finance.yahoo.com](https://finance.yahoo.com/markets/stocks/articles/microsoft-stocks-move-lower-11-175110712.html)(GuruFocus 재게재, 12-14)·[stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 NY Post 기사(12-14), AMD는 [stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사(12-14), 테슬라는 [stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Invezz 기사(12-14), 스페이스X는 [stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Invezz·TipRanks 기사(12-14), 삼성전자는 [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-news) 뉴스, SK하이닉스는 [seoul.co.kr](https://www.seoul.co.kr/news/economy/securities/2026/12/14/20261214500235)(12-14 16:49) 기사.</sub>

## 4. 주요 뉴스 (최대 5건)
1. **코스피·코스닥, 기관 순매수에 동반 반등 — 코스피 +1.32%(5,131.24)·코스닥 +3.71%(734.17)** — 유가증권시장에서 기관이 4,183억원을 순매수하며 지수 반등을 주도했고(외국인은 9,643억원·개인은 3,922억원 순매도), LG에너지솔루션·삼성바이오로직스·셀트리온·SK하이닉스 등 대형주가 상승을 이끌었다. 코스닥은 코스피보다 더 강한 흐름을 보이며 3.71% 올랐다. ([seoul.co.kr](https://www.seoul.co.kr/news/economy/securities/2026/12/14/20261214500235), 12-14 16:49)
2. **美 3대 지수 하락 — 나스닥 -1.18%·S&P500 -1.15%, MS Azure 11시간 장애·AI 설비투자 우려 겹쳐** — 마이크로소프트 Azure 스토리지가 약 11시간(12-13 17:20~12-14 04:30 UTC) 장애를 겪어 가상머신·데이터베이스 등으로 영향이 번졌으나, 시장의 더 큰 우려는 장애 자체보다 AI 설비투자 지속 가능성에 있다는 평가가 나왔다. ([finance.yahoo.com](https://finance.yahoo.com/markets/stocks/articles/microsoft-stocks-move-lower-11-175110712.html), 12-14)
3. **마이크로소프트, Azure 장애에 보안 우려까지 겹쳐 -2.66%** — Azure 스토리지 장애(사이버공격 아닌 소프트웨어 결함으로 확인) 여파가 이어진 가운데, 해커가 마이크로소프트 취약점을 악용해 AI를 이용, 정부기관 80곳을 공격했다는 보도가 나왔다. ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 NY Post 기사, 12-14)
4. **테슬라, 합병 결렬 후폭풍 매도세 진정되며 +3.84% 반등** — 스페이스X와의 합병 협상 결렬(12-08) 이후 이어지던 매도세가 진정되며 주가가 반등했고, Stifel은 목표가를 낮췄지만 매수 의견과 로보택시·옵티머스 로봇 가치 평가는 유지했다. ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Invezz·Barron's 기사, 12-14)
5. **스페이스X, 골드만삭스 강세 의견 유지 속 트럼프 계좌 아동 200만명에 주식 증여 — +1.51%** — 골드만삭스의 지속적인 강세 의견에 힘입어 장중 약 1.4% 올랐고, SpaceX 사장이 트럼프 계좌 대상 미국 아동 약 200만명에게 SPCX 주식 1주씩을 증여했다는 보도가 나왔다. ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Invezz·TipRanks 기사, 12-14)

## 5. 오늘 일정
- 22:30 美 11월 PPI(생산자물가지수) 발표 예정(현지 12-15 08:30 ET) ([bls.gov](https://www.bls.gov/news.release/ppi.nr0.htm))
- 애플·알파벳·마이크로소프트·AMD·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-15)
- 국내·美 증시 휴장 없음(오늘) ([kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/)·[investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), 12-15 조회)
- 특이 일정 없음

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-12-14](2026-12-14-NewsBriefing.md))의 전망(기간 12-14~12-15, 12건)은 기간 종료일(12-15, 오늘)의 종가가 아직 확정되지 않아(오늘 장 시작 전 작성) 점검할 수 없다. 그 이전 전망([2026-12-10](2026-12-10-NewsBriefing.md), 기간 12-10~12-11)은 [2026-12-14 브리핑](2026-12-14-NewsBriefing.md)에서 이미 점검을 마쳤다(적중 4건·빗나감 8건·보류 0건). 2026-12-11(금)과 2026-12-12·13(주말) 사이에 일일 브리핑 한 건(12-11분)이 생성되지 않아, 기간 12-11~12-14의 전망 역시 점검 대상이 없다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 방향성 불분명 | 12-15~12-16 | 상승: 12-14 기관이 4,183억원을 순매수하며 반등을 주도했고 LG에너지솔루션·삼성바이오로직스·셀트리온·SK하이닉스 등 대형주가 상승을 이끌었다 ([seoul.co.kr](https://www.seoul.co.kr/news/economy/securities/2026/12/14/20261214500235))<br>하락: 외국인은 12-14에도 코스피에서 9,643억원을 순매도하며 매도세를 이어갔고, 美 증시는 AI 설비투자 우려 속에 S&P500·나스닥이 각각 1%대 하락했다 ([seoul.co.kr](https://www.seoul.co.kr/news/economy/securities/2026/12/14/20261214500235); [finance.yahoo.com](https://finance.yahoo.com/markets/stocks/articles/microsoft-stocks-move-lower-11-175110712.html)) | 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털은 변함없이 유지되고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566)) | 낮음 — 상승·하락 근거가 팽팽함 |
| KOSDAQ | 방향성 불분명 | 12-15~12-16 | 상승: 12-14 코스닥은 코스피보다 더 강한 흐름을 보이며 +3.71%(734.17)로 급반등했다 ([seoul.co.kr](https://www.seoul.co.kr/news/economy/securities/2026/12/14/20261214500235))<br>하락: 반도체 비중이 큰 코스닥에 부담이 되는 美 반도체주(AMD -2.80%)가 12-14 장중 반등에도 결국 하락 마감했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/)) | 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털은 변함없이 유지되고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566)) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 방향성 불분명 | 12-15~12-16 | 상승: 12-14 AMD·브로드컴 등 대형 기술주가 장중 한때 투자자들의 복귀 매수세로 반등을 시도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사)<br>하락: GuruFocus(Yahoo Finance 재게재)는 시장의 더 큰 우려가 Azure 장애 자체보다 AI 설비투자 지속 가능성에 있다고 짚었다 ([finance.yahoo.com](https://finance.yahoo.com/markets/stocks/articles/microsoft-stocks-move-lower-11-175110712.html)) | 마이크로소프트는 Azure 장애가 사이버공격이 아닌 소프트웨어(Host Agent) 결함이라고 선을 그어, 금융시스템 전반의 보안 우려로 번질 가능성은 제한적이라고 설명했다 (같은 출처) | 낮음 — 상승·하락 근거가 팽팽함 |
| NASDAQ | 방향성 불분명 | 12-15~12-16 | 상승: 12-14 AMD·브로드컴이 장중 대형 기술주 복귀 매수세로 반등을 시도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사)<br>하락: 마이크로소프트(-2.66%)·애플(-1.77%) 등 시가총액 상위 빅테크가 Azure 장애·보안 우려·기술적 약세 신호 속에 부진했다 ([finance.yahoo.com](https://finance.yahoo.com/markets/stocks/articles/microsoft-stocks-move-lower-11-175110712.html); [stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 MarketWatch 기사) | 테슬라(+3.84%)·스페이스X(+1.51%)는 올라 나스닥 내 일부 성장주에는 저가매수세가 유입되고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/); [stockanalysis.com](https://stockanalysis.com/stocks/spcx/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 애플 (AAPL) | 방향성 불분명 | 12-15~12-16 | 상승: Citi는 아이폰 수요 회복력을 근거로 애플이 2027년에도 시장을 웃돌 수 있다고 봤다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 Invezz 기사, 12-14)<br>하락: MarketWatch는 나스닥100 기술적 지표에서 애플에도 약세 신호가 나타난다고 분석했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 MarketWatch 기사, 12-14) | CEO John Ternus는 Siri 비판에 반박하며 "기술을 위한 기술은 내놓지 않겠다"고 자신감을 보였다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 Business Insider 기사, 12-14) | 낮음 — 상승·하락 근거가 팽팽함 |
| 알파벳 (GOOGL) | 방향성 불분명 | 12-15~12-16 | 상승: 구글이 범용 AI 비서를 지향하는 새 Gemini 에이전트를 출시했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 PYMNTS·CNBC 기사, 12-14)<br>하락: 12-11 알파벳 주가는 AI 검색광고 수익화 우려로 하락했고, 구글이 AI 데이터 라벨링업체 Mercor와의 협력을 중단했다는 보도도 나왔다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Invezz·TechCrunch 기사, 12-11~12) | Wells Fargo는 알파벳 목표주가를 소폭 올렸다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Schwab Network 기사, 12-14) | 낮음 — 상승·하락 근거가 팽팽함 |
| 마이크로소프트 (MSFT) | 하락 우세 | 12-15~12-16 | 1. Azure 스토리지가 약 11시간 장애를 겪어 가상머신·데이터베이스 등으로 영향이 번졌다 ([finance.yahoo.com](https://finance.yahoo.com/markets/stocks/articles/microsoft-stocks-move-lower-11-175110712.html), 12-14)<br>2. 해커가 마이크로소프트 취약점을 악용해 AI로 정부기관 80곳을 공격했다는 보도가 나왔다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 NY Post 기사, 12-14) | 마이크로소프트는 이번 장애가 사이버공격이 아닌 소프트웨어(Host Agent) 결함이라고 선을 그었다 ([finance.yahoo.com](https://finance.yahoo.com/markets/stocks/articles/microsoft-stocks-move-lower-11-175110712.html), 12-14) | 보통 — 독립적 하락 근거 2개(Azure 장애, 정부기관 공격 보도)가 있으나 사이버공격이 아니라는 해명이 반대 요인으로 있음 |
| AMD | 방향성 불분명 | 12-15~12-16 | 상승: 12-14 장중 한때 브로드컴과 함께 대형 기술주 복귀 매수세로 반등을 시도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사, 12-14)<br>하락: 마이크로소프트 Azure 장애·보안 우려 등으로 기술주 전반에 대한 경계감이 남아있다 ([finance.yahoo.com](https://finance.yahoo.com/markets/stocks/articles/microsoft-stocks-move-lower-11-175110712.html), 12-14) | 올해 약 110% 오른 AMD가 엔비디아보다 고평가됐다는 논쟁이 여전히 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사, 12-07) | 낮음 — 상승·하락 근거가 팽팽함 |
| 테슬라 (TSLA) | 상승 우세 | 12-15~12-16 | 1. 스페이스X와의 합병 결렬 후폭풍 매도세가 진정되며 12-14 반등했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Invezz 기사, 12-14)<br>2. Stifel은 목표가를 낮췄지만 매수 의견과 로보택시(주당 120달러)·옵티머스 로봇(주당 138달러) 가치 평가는 유지했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Barron's 기사, 12-14) | 애널리스트들이 테슬라에 대해 다시 신중한 입장으로 돌아섰다는 보도가 나왔다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TheFly 기사, 12-14) | 보통 — 독립적 상승 근거 2개(매도세 진정 반등, Stifel의 매수의견·가치평가 유지)가 있으나 애널리스트 신중론이 반대 요인으로 있음 |
| 스페이스X (SPCX) | 상승 우세 | 12-15~12-16 | 1. 골드만삭스의 지속적인 강세 의견에 힘입어 12-14 장중 약 1.4% 올랐다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Invezz 기사, 12-14)<br>2. SpaceX 사장이 트럼프 계좌 대상 미국 아동 약 200만명에게 SPCX 주식 1주씩을 증여했다는 보도가 나왔다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 TipRanks 기사, 12-14) | BofA 구독자 추적 자료에 따르면 할인에도 Starlink 신규 가입자 증가세가 둔화된 것으로 나타났다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 TipRanks 기사, 12-14) | 보통 — 독립적 상승 근거 2개(골드만삭스 강세 의견, 트럼프 계좌 주식 증여)가 있으나 Starlink 가입자 둔화가 반대 요인으로 있음 |
| 삼성전자 | 방향성 불분명 | 12-15~12-16 | 상승: 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털이 유지되고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566))<br>하락: 12-14 코스피 반등에도 삼성전자는 나홀로 하락 마감했고, 4분기 실적이 시장 기대치를 밑돌 것이라는 전망에 목표주가가 낮아졌다 ([kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-news), 12-14) | SK하이닉스 등 반도체 대형주가 12-14 코스피 상승을 이끌며 반등한 점은 투자심리에 긍정적으로 작용할 수 있다 ([seoul.co.kr](https://www.seoul.co.kr/news/economy/securities/2026/12/14/20261214500235), 12-14) | 낮음 — 상승·하락 근거가 팽팽함 |
| SK하이닉스 | 상승 우세 | 12-15~12-16 | 1. 12-14 코스피 상승을 이끈 대형주 중 하나로 꼽히며 반등세에 동참했다 ([seoul.co.kr](https://www.seoul.co.kr/news/economy/securities/2026/12/14/20261214500235), 12-14)<br>2. 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털이 유지되고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566)) | 자사주매입 프로그램이 이르면 이번 주 종료될 수 있다는 전망이 남아있다 ([서울신문](https://www.seoul.co.kr/news/economy/securities/2026/12/11/20261211500209), 12-11) | 보통 — 독립적 상승 근거 2개(코스피 상승 주도, 수출 펀더멘털)가 있으나 자사주매입 종료 가능성이 반대 요인으로 있음 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
