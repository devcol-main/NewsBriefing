# 📈 2026-12-16 (수) 아침 브리핑

> 생성 07:50 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(12-15, 화) 국내 증시는 엔비디아발 AI 버블 우려 재점화와 외국인 2조8,029억원 순매도(8거래일 연속)가 겹치며 코스피 -2.36%(5,010.04)로 급락한 반면, 코스닥은 +0.86%(740.52)로 반대로 올라 엇갈린 마감을 보였다. 같은 날 美 증시는 엔비디아 주가가 10월 고점 대비 50.2% 폭락(시총 2조9,000억달러 증발)한 여파로 S&P500 -1.30%(6,893.46)·나스닥 -0.87%(23,106.43) 하락 마감했다.
- 관심 종목은 테슬라(+1.00%, EU 자율주행 소프트웨어 판매 승인)·스페이스X(+1.57%)·AMD(+1.78%, 클라우드플레어와 86억달러 규모 AI 인프라 계약)는 올랐으나, 애플(-1.50%)·알파벳(-1.51%)·마이크로소프트(-1.38%, JPMorgan의 포커스리스트 편입에도 Microsoft 365 보안결함으로 하락)·삼성전자(-2.17%)·SK하이닉스(-3.02%)는 내렸다.
- 오늘(12-16)은 美 11월 소매판매(22:30 KST)·11월 산업생산·가동률(23:15 KST) 발표가 예정돼 있으며, 그 외 확인된 주요 실적·휴장 일정은 없다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,010.04 | -2.36% | 12-15 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 740.52 | +0.86% | 12-15 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 6,893.46 | -1.30% | 12-15 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 23,106.43 | -0.87% | 12-15 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(12-16)·전 거래일(12-15) 정상 개장이다(12월 중 한국·美 모두 12-25만 휴장, 美는 12-24 조기폐장 추가, [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/)·[investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), 12-16 조회). KOSPI 12-15 종가·등락률은 [tradingeconomics.com](https://tradingeconomics.com/south-korea/stock-market)으로 교차 확인했고 완전히 일치한다(5,010.04·-2.36%). 등락률은 전 거래일(12-14) 종가(KOSPI 5,131.24·KOSDAQ 734.17·S&P500 6,984.58·NASDAQ 23,308.75, 모두 [2026-12-15 일일 브리핑](2026-12-15-NewsBriefing.md)에서 이미 원문 출처와 함께 확인된 값)와 위 12-15 종가를 `python3 -c`로 직접 계산.</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 105.81 | -0.10% | 12-15 (ET) | [investing.com](https://www.investing.com/indices/usdollar-historical-data) |
| USD/JPY | 162.04 | +0.11% | 12-15 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-15?from=USD&to=JPY,KRW) |
| USD/KRW | 1,341.55 | +1.22% | 12-15 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-15?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 827.90 | +1.11% | 12-15 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-15?from=JPY&to=KRW) |

<sub>등락은 전 거래일(12-14) 값(DXY 105.92, [investing.com](https://www.investing.com/indices/usdollar-historical-data); USD/JPY 161.87·USD/KRW 1,325.38, [Frankfurter 12-14](https://api.frankfurter.dev/v1/2026-12-14?from=USD&to=JPY,KRW); JPY/KRW 818.81, [JPY 기준](https://api.frankfurter.dev/v1/2026-12-14?from=JPY&to=KRW), 모두 [2026-12-15 일일 브리핑](2026-12-15-NewsBriefing.md)에서 이미 확인된 값)과 비교해 `python3 -c`로 계산.</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플($4.76T) · 2. 알파벳($3.23T) · 3. 마이크로소프트($3.14T) ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/))

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $327.68 | -1.50% | 12-15 종가 | TipRanks는 애플이 1,000억달러 규모 美 제조 확장("새로운 챕터")을 발표했음에도 주가가 하락했다고 전했다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 알파벳 (GOOGL) | $262.57 | -1.51% | 12-15 종가 | JPMorgan이 목표주가 375달러·약 41% 상승여력을 제시했으나, AI가 검색 광고 사업을 위협한다는 투자자 우려 속에 하락했다 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 마이크로소프트 (MSFT) | $422.28 | -1.38% | 12-15 종가 | JPMorgan이 'Analyst Focus List'에 편입했음에도, 이번 주 들어 세 번째인 Microsoft 365 보안결함 발견 소식에 5개월 최저치 부근까지 밀렸다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| AMD | $415.79 | +1.78% | 12-15 종가 | 클라우드플레어가 익명의 고객사와 86억달러 이상 규모의 7년 AI 인프라 계약을 발표하며 비GPU發 AI 호재로 작용했다 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 테슬라 (TSLA) | $366.18 | +1.00% | 12-15 종가 | EU 회원국들이 일부 조건을 붙여 테슬라의 자율주행 소프트웨어(Tesla Assisted Driving) 판매를 승인했다 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $149.25 | +1.57% | 12-15 종가 | 시리아 정부가 스타링크 인터넷 서비스 라이선스를 승인했고, 머스크 CEO의 보잉 비판 발언도 영향을 미쳤다는 보도가 나왔다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 171,700원 | -2.17% | 12-15 종가 | 코스피 급락 속 외국인 매도가 반도체 대형주에 집중됐다 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,155,000원 | -3.02% | 12-15 종가 | 같은 흐름 속 외국인 매도가 집중되며 동반 하락했다 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>등락률은 전 거래일(12-14) 종가(애플 $332.67·알파벳 $266.59·마이크로소프트 $428.19·AMD $408.50·테슬라 $362.57·스페이스X $146.95·삼성전자 175,500원·SK하이닉스 1,191,000원, 모두 [2026-12-15 일일 브리핑](2026-12-15-NewsBriefing.md)에서 이미 원문 출처와 함께 확인된 값)와 위 12-15 종가를 `python3 -c`로 직접 계산. 나스닥 Top3 순위는 조회 시각(stockanalysis.com) 기준이며 종가 기준일 표기는 페이지에 없음. 알파벳·마이크로소프트는 watchlist 3번과 Top3에 중복돼 한 번만 표기. 애플 메모의 출처는 [stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 TipRanks 기사(12-15), 알파벳은 [stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Invezz·TheFly(TipRanks) 기사(12-15), 마이크로소프트는 [stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Invezz·TipRanks·Schwab Network 기사(12-15), AMD는 [stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사(12-15), 테슬라는 [stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TechCrunch·CNBC·WSJ 기사(12-15), 스페이스X는 [stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters·TipRanks 기사(12-15), 삼성전자·SK하이닉스는 [mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803)(12-15).</sub>

## 4. 주요 뉴스 (최대 5건)
1. **코스피 -2.36%(5,010.04)·코스닥 +0.86%(740.52) 엇갈린 마감 — 외국인 2조8,029억원 순매도(8거래일 연속)** — 코스피는 장중 한때 4,899.99(-4.51%)까지 밀렸다가 저점 대비 110포인트 반등해 5,010.04로 마감했다. 외국인이 2조8,029억원을 순매도(8거래일 연속)한 반면 개인(+1조6,905억원)·기관(+3,015억원)은 순매수했다. G20에서 AI 국제규제 논의가 제기된 점, 세인트루이스 연은 총재의 추가 금리인상 발언, 미국 긴축에 따른 달러 유동성 축소 우려가 하락 배경으로 꼽혔다. ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803), 12-15)
2. **엔비디아, 10월 고점 대비 50.2% 폭락 — 시총 2조9,000억달러 증발** — 엔비디아 주가는 화요일(12-15) 3.6% 추가 하락한 119.13달러로, 10월 6일 종가 기준 사상 최고가(239.24달러)보다 50.2% 낮은 수준까지 떨어졌다. 젠슨 황 CEO의 부적절한 관계 의혹과 국가안보·수출통제 우려, 11월 사임 후 이사회 복귀를 둘러싼 주가 급등락, 의회 청문회에서의 비판, SEC 회계 조사 보도 등이 복합적으로 작용했다고 보도됐다. ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2210916), 12-16 06:27)
3. **마이크로소프트, JPMorgan 포커스리스트 편입에도 이번 주 세 번째 보안결함에 5개월 최저치 — -1.38%** — JPMorgan이 2027년 최선호주 성격의 'Analyst Focus List'에 마이크로소프트를 편입했다고 밝혔음에도, Microsoft 365의 새 보안결함이 발견됐다는 소식이 겹치며 사상 최고가 대비 급락해 5개월 최저치 부근까지 밀렸다. ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Invezz·TipRanks·Schwab Network 기사, 12-15)
4. **테슬라, EU 자율주행 소프트웨어 판매 승인 소식에 +1.00%** — EU 회원국들이 일부 조건을 붙여 테슬라의 자율주행 보조 소프트웨어 판매를 승인하는 투표를 통과시켰고, 프리마켓에서는 이 소식에 2%대 상승 반응이 나왔다. 정식 롤아웃은 EU 집행위원회의 공식 승인 발표 이후 시작될 예정이다. ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TechCrunch·CNBC·WSJ 기사, 12-15)
5. **AMD, 클라우드플레어와 86억달러 규모 7년 AI 인프라 계약에 +1.78%** — 클라우드플레어가 익명의 고객사와 86억달러 이상 규모·7년짜리 AI 인프라 계약을 발표하며 GPU 공급사가 아닌 곳에서 나온 AI 인프라 투자 확대 기대로 AMD 주가가 올랐다. ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사, 12-15)

## 5. 오늘 일정
- 22:30 美 11월 소매판매 발표 예정 (컨센서스 0.0% MoM, 직전치 +0.2%(10월)) ([investing.com](https://www.investing.com/economic-calendar/retail-sales-256))
- 23:15 美 11월 산업생산·가동률(G.17) 발표 예정 (컨센서스 +0.1% MoM, 직전치 -0.4%(10월)) ([federalreserve.gov](https://www.federalreserve.gov/releases/g17/current/) · 컨센서스 [investing.com](https://www.investing.com/economic-calendar/industrial-production-161))
- 애플·알파벳·마이크로소프트·AMD·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-16)
- 국내·美 증시 휴장 없음(오늘) ([kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/)·[investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), 12-16 조회)

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-12-15](2026-12-15-NewsBriefing.md))의 전망(기간 12-15~12-16, 12건)은 기간 종료일(12-16, 오늘)의 종가가 아직 확정되지 않아(오늘 장 시작 전 작성) 점검할 수 없다. 그 이전 전망([2026-12-14](2026-12-14-NewsBriefing.md), 기간 12-14~12-15)을 12-14→12-15 종가로 점검한 결과(값은 위 2·3번 및 [2026-12-15 브리핑](2026-12-15-NewsBriefing.md) 참고), 적중 5건(알파벳 -1.51%·마이크로소프트 -1.38%는 "하락 우세"와 일치, AMD +1.78%·테슬라 +1.00%는 "상승 우세"와 일치, SK하이닉스 -3.02%는 "하락 우세"와 일치), 빗나감 7건(KOSPI -2.36%·KOSDAQ +0.86%·S&P500 -1.30%·나스닥 -0.87%·애플 -1.50%·스페이스X +1.57%·삼성전자 -2.17%는 모두 "방향성 불분명"의 ±0.5% 밴드를 벗어났다), 판단 보류 0건이었다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 하락 우세 | 12-16~12-17 | 1. 12-15 외국인이 코스피에서 2조8,029억원을 순매도하며 8거래일 연속 순매도를 이어갔다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803))<br>2. 엔비디아 주가가 10월 고점 대비 50.2% 폭락(시총 2조9,000억달러 증발)하며 글로벌 AI 밸류체인 전반의 투자심리가 악화됐다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2210916)) | 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털은 유지되고 있고, 12-15 코스피는 장중 저점(-4.51%)에서 종가까지 110포인트 반등하며 저가매수세도 확인됐다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566); [mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803)) | 보통 — 독립적 하락 근거 2개(외국인 매도 지속, 엔비디아발 AI 버블 재점화)가 있으나 반등 조짐·수출 펀더멘털이 반대 요인으로 있음 |
| KOSDAQ | 방향성 불분명 | 12-16~12-17 | 상승: 12-15 코스피 급락 속에서도 코스닥은 +0.86%(740.52)로 올라 저가매수·순환매 조짐을 보였다 ([kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data))<br>하락: 엔비디아발 AI 버블 우려가 재점화되며 반도체 비중이 큰 코스닥에도 부담이 될 수 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2210916)) | 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털은 변함없이 유지되고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566)) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 하락 우세 | 12-16~12-17 | 1. 엔비디아 주가가 10월 고점 대비 50.2% 폭락(시총 2조9,000억달러 증발)하며 AI 인프라 지출 지속 가능성에 대한 투자자 재평가가 이어지고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2210916))<br>2. 세인트루이스 연은 총재는 내년 봄까지 몇 차례 추가 금리 인상이 필요하다는 견해를 밝혔다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803)) | 오늘(12-16) 발표되는 11월 소매판매·산업생산 지표가 컨센서스(각각 0.0%·+0.1%)에 부합하면 추가 긴축 우려가 과도했다는 안도감을 줄 수 있다 ([investing.com](https://www.investing.com/economic-calendar/retail-sales-256)) | 보통 — 독립적 하락 근거 2개(엔비디아 폭락, 연준 매파 발언)가 있으나 오늘 지표 결과에 따라 분위기가 바뀔 수 있음 |
| NASDAQ | 방향성 불분명 | 12-16~12-17 | 상승: AMD(+1.78%, 클라우드플레어 계약)·테슬라(+1.00%, EU FSD 승인) 등 일부 대형 기술·성장주에는 개별 호재가 이어지고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/); [stockanalysis.com](https://stockanalysis.com/stocks/tsla/))<br>하락: 엔비디아 주가 폭락과 마이크로소프트의 반복된 보안결함 등 시가총액 상위 빅테크의 약세가 지속되고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2210916); [stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks 기사) | 오라클은 12-15 기준 매출이 전년比 38% 늘었다고 밝혀, 주가 변동성과 별개로 AI 인프라 수요 자체는 아직 견조하다는 신호도 있다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 애플 (AAPL) | 방향성 불분명 | 12-16~12-17 | 상승: 퀘스트 다이어그노스틱스 검사 서비스가 애플 건강(Health) 앱을 통해 미국 전역에서 구매 가능해지는 등 서비스 생태계가 확장되고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 TheFly 기사, 12-15)<br>하락: TipRanks는 1,000억달러 규모 美 제조 확장 발표에도 애플 주가가 하락했다고 전했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 TipRanks 기사, 12-15) | CNBC는 AI 트레이드가 흔들리는 가운데서도 애플 옵션의 내재 변동성은 비교적 잠잠하다고 분석해, 극단적 변동 기대는 크지 않다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 CNBC 기사, 12-15) | 낮음 — 상승·하락 근거가 팽팽함 |
| 알파벳 (GOOGL) | 상승 우세 | 12-16~12-17 | 1. JPMorgan이 알파벳에 목표주가 375달러(약 41% 상승여력)를 제시하며 2027년 최선호주로 유지했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Invezz·TheFly(TipRanks) 기사, 12-15)<br>2. 웰스파고는 구글 클라우드가 2027년 검색을 제치고 알파벳의 최대 매출원이 될 것으로 전망했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Barron's 기사, 12-15) | AI가 검색 광고 수익화를 위협한다는 투자자 우려가 이어지며 12-15에도 주가가 하락(-1.51%)했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Invezz 기사, 12-15) | 보통 — 독립적 상승 근거 2개(JPMorgan 목표주가 상향, 웰스파고의 클라우드 매출 전망)가 있으나 AI 검색 위협 우려가 반대 요인으로 있음 |
| 마이크로소프트 (MSFT) | 방향성 불분명 | 12-16~12-17 | 상승: JPMorgan이 마이크로소프트를 'Analyst Focus List'에 편입했고, Bloomberg는 AI 코파일럿의 상업용 주간 활성 사용자가 8,000만명을 넘어섰다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TheFly(Invezz)·TheFly(Bloomberg) 기사, 12-15)<br>하락: 이번 주 들어 세 번째인 Microsoft 365 보안결함이 발견됐고, 주가는 11월 초 사상 최고가 대비 급락해 5개월 최저치 부근까지 밀렸다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks·Schwab Network 기사, 12-15) | 12-14 발생한 Azure 스토리지 장애는 대부분 복구됐고 사이버 침해가 아닌 것으로 확인돼, 반복된 보안 이슈의 파급력이 제한적일 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 NYTimes 기사, 12-14) | 낮음 — 상승·하락 근거가 팽팽함 |
| AMD | 상승 우세 | 12-16~12-17 | 1. 클라우드플레어가 익명의 고객사와 86억달러 이상 규모의 7년 AI 인프라 계약을 발표해 비GPU發 AI 투자 확대 기대가 커졌다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사, 12-15)<br>2. Schwab Network는 Cerebras·AMD·Oracle 등을 중심으로 AI 투자 흐름에 대한 낙관적 시각을 다뤘다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Schwab Network 기사, 12-15) | 올해 약 110% 오른 AMD가 엔비디아보다 고평가됐다는 논쟁이 여전히 남아있고, 엔비디아발 AI 버블 우려가 반도체 업종 전반에 부담이 될 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사, 12-07; [kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2210916)) | 보통 — 독립적 상승 근거 2개(클라우드플레어 계약, AI 투자 낙관론)가 있으나 고밸류에이션·AI 버블 우려가 반대 요인으로 있음 |
| 테슬라 (TSLA) | 상승 우세 | 12-16~12-17 | 1. EU 회원국들이 일부 조건을 붙여 테슬라의 자율주행 소프트웨어 판매를 승인하는 투표를 통과시켰다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TechCrunch·CNBC·WSJ 기사, 12-15)<br>2. TipRanks는 머스크 CEO의 차량 유지비 관련 발언도 12-15 주가 상승(+2.5%)에 영향을 줬다고 전했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TipRanks 기사, 12-15) | Model Y L 런치 시리즈 가격이 2,000달러 인상됐다는 보도가 있어 수요에 부담이 될 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Electrek(TheFly) 기사, 12-14) | 보통 — 독립적 상승 근거 2개(EU FSD 승인, 머스크 발언)가 있으나 가격 인상에 따른 수요 부담이 반대 요인으로 있음 |
| 스페이스X (SPCX) | 상승 우세 | 12-16~12-17 | 1. 시리아 정부가 스타링크 인터넷 서비스 라이선스를 승인했다고 국영 매체가 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters 기사, 12-15)<br>2. TipRanks는 머스크 CEO의 보잉 비판 발언이 12-15 장 초반 주가 상승에 영향을 줬다고 전했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 TipRanks 기사, 12-15) | Bloomberg는 스타링크를 무선통신 사업으로 확장하려는 계획을 보도했는데, 주파수 라이선스 확보 등 아직 불확실성이 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Bloomberg Technology 기사, 12-15) | 보통 — 독립적 상승 근거 2개(시리아 라이선스 승인, 머스크의 보잉 비판 발언)가 있으나 무선통신 확장 계획의 불확실성이 반대 요인으로 있음 |
| 삼성전자 | 하락 우세 | 12-16~12-17 | 1. 12-15 코스피 급락 속 외국인 매도가 반도체 대형주에 집중되며 -2.17%(171,700원) 하락했다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803))<br>2. 엔비디아발 AI 버블 우려 재점화로 글로벌 반도체 업종 전반의 투자심리가 악화됐다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2210916)) | 삼성증권 양일우 연구원은 AI 의존도가 높은 글로벌 경제에서 반도체 공급 부족이 심각한 문제라고 진단했고, 11월 반도체 수출도 전년比 265% 급증(사상 최대)한 펀더멘털을 유지하고 있다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803); [kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566)) | 보통 — 독립적 하락 근거 2개(외국인 매도 집중, AI 버블 우려)가 있으나 공급부족 진단·수출 펀더멘털이 반대 요인으로 있음 |
| SK하이닉스 | 하락 우세 | 12-16~12-17 | 1. 12-15 코스피 급락 속 외국인 매도가 반도체 대형주에 집중되며 -3.02%(1,155,000원)로 더 크게 하락했다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803))<br>2. 엔비디아발 AI 버블 우려 재점화로 글로벌 반도체 업종 전반의 투자심리가 악화됐다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2210916)) | 삼성증권 양일우 연구원은 AI 의존도가 높은 글로벌 경제에서 반도체 공급 부족이 심각한 문제라고 진단했고, 11월 반도체 수출도 전년比 265% 급증(사상 최대)한 펀더멘털을 유지하고 있다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/15/2026121516080696803); [kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566)) | 보통 — 독립적 하락 근거 2개(외국인 매도 집중, AI 버블 우려)가 있으나 공급부족 진단·수출 펀더멘털이 반대 요인으로 있음 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
