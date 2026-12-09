# 📈 2026-12-10 (목) 아침 브리핑

> 생성 07:49 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 美 연준(Fed)이 현지 12-09(한국시간 12-10 04:00) FOMC에서 기준금리를 0.25%p 올려 4~4.25%로 결정했다(12-0 전원일치). 성명은 "인플레이션이 여전히 높다"며 매파적 톤을 유지했고 별도의 향후 정책 경로(포워드 가이던스)는 제시하지 않았다. 발표가 있었던 12-09(현지) 美 증시는 S&P500 +0.01%(7,258.07)·나스닥 +0.16%(24,063.38)로 거의 충격 없이 마감했으나, 그에 앞서 마감한 국내 증시는 코스피 -1.27%(5,260.88)·코스닥 -0.67%(724.63)로 반도체 약세 속에 하락했다.
- 관심 종목은 마이크로소프트(-3.98%, 사이버보안 우려·EU 클라우드 규제 겹침)·테슬라(-4.30%, 스페이스X 합병 결렬 후폭풍 지속)·알파벳(-0.71%)·애플(-0.50%)이 내렸고, AMD(+4.51%, 반도체 저가매수 복귀)·스페이스X(+2.11%, 마지막 180일 보호예수 해제 물량을 흡수하며 상승)는 올랐다. 삼성전자(-2.46%)·SK하이닉스(-3.23%)는 코스피 하락 속에 동반 내렸다.
- 美 FOMC 결과는 이미 발표돼 4번 뉴스에 반영했으며, 오늘(12-10)로 그 외 확인된 주요 지표·실적 일정은 없다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,260.88 | -1.27% | 12-09 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi) |
| KOSDAQ | 724.63 | -0.67% | 12-09 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq) |
| S&P 500 | 7,258.07 | +0.01% | 12-09 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/) |
| NASDAQ | 24,063.38 | +0.16% | 12-09 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/) |

<sub>국내·美 모두 오늘(12-10)·전 거래일(12-09) 정상 개장이다(12월 중 한국·美 모두 12-25 휴장, 美는 12-24 조기폐장 외 휴장 없음, [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-10 조회). KOSPI는 [tradingeconomics.com](https://tradingeconomics.com/south-korea/stock-market)으로 교차 확인했고 값이 일치한다(5,260.88·-1.27%). 등락률은 전 거래일(12-08) 종가(KOSPI 5,328.41·KOSDAQ 729.53·S&P500 7,257.08·NASDAQ 24,026.11, 모두 [2026-12-09 일일 브리핑](2026-12-09-NewsBriefing.md)에서 이미 원문 출처와 함께 확인됨)와 위 12-09 종가를 `python3 -c`로 직접 계산. 美 FOMC 금리 결정(아래 5번 참고)은 현지 12-09 14:00 ET(한국시간 12-10 04:00)에 발표돼 12-09 美 증시 마감 전에 이미 반영됐다.</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 104.59 | -0.14% | 12-09 종가 (ET) | [investing.com](https://www.investing.com/indices/usdollar-historical-data) |
| USD/JPY | 161.19 | +0.33% | 12-09 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-09?from=USD&to=JPY,KRW) |
| USD/KRW | 1,319.41 | +0.03% | 12-09 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-09?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 818.52 | -0.30% | 12-09 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-09?from=JPY&to=KRW) |

<sub>등락은 전 거래일(12-08) 값(DXY 104.74, [investing.com](https://www.investing.com/indices/usdollar-historical-data); USD/JPY 160.66·USD/KRW 1,318.96, [Frankfurter 12-08](https://api.frankfurter.dev/v1/2026-12-08?from=USD&to=JPY,KRW); JPY/KRW 820.97, [JPY 기준](https://api.frankfurter.dev/v1/2026-12-08?from=JPY&to=KRW))과 비교해 `python3 -c`로 계산. 12-08 값은 [2026-12-09 일일 브리핑](2026-12-09-NewsBriefing.md)에서 이미 확인된 값과 일치한다.</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플($5.15T) · 2. 알파벳($3.47T) · 3. 마이크로소프트($3.40T) ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/)) — 마이크로소프트가 오늘 급락(-3.98%)하며 알파벳에 2위를 다시 내줌(12-09 브리핑까지는 애플·마이크로소프트·알파벳 순).

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $352.27 | -0.50% | 12-09 종가 | WSJ는 애플이 EU의 20억달러 규모 반독점 제재에 이의를 제기했다고 보도했고, 애플은 시애틀에서 메타의 옛 사옥 나머지를 인수해 올해 최대 규모 오피스 거래를 체결했다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 알파벳 (GOOGL) | $282.54 | -0.71% | 12-09 종가 | 구글이 새 AI 에이전트 '미니'를 출시했다고 테크크런치가 전했다 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 마이크로소프트 (MSFT) | $457.89 | -3.98% | 12-09 종가 | 사이버보안 우려와 새 EU 클라우드 규제가 겹쳐 6월 이후 최대 일일 하락폭을 기록했다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| AMD | $437.85 | +4.51% | 12-09 종가 | 3거래일 연속 하락 이후 반도체주로 저가매수세가 돌아오며 반등했다 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 테슬라 (TSLA) | $349.02 | -4.30% | 12-09 종가 | MarketWatch는 스페이스X와의 합병이 무산된 만큼 주가가 추가로 26% 더 내릴 수 있다는 애널리스트 분석을 전했다 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $137.98 | +2.11% | 12-09 종가 | 최대 7억9,780만 주 규모 마지막 180일 보호예수 해제 물량에도 주가는 올랐다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 182,400원 | -2.46% | 12-09 종가 | 코스피 반도체주 약세 속에 동반 하락했다(종목 고유의 새 뉴스는 확인되지 않음) | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd) |
| SK하이닉스 | 1,229,000원 | -3.23% | 12-09 종가 | 같은 흐름 속에 동반 하락했다(종목 고유의 새 뉴스는 확인되지 않음) | [kr.investing.com](https://kr.investing.com/equities/sk-hynix) |

<sub>등락률은 전 거래일(12-08) 종가(애플 $354.05·알파벳 $284.55·마이크로소프트 $476.88·AMD $418.96·테슬라 $364.70·스페이스X $135.13·삼성전자 187,000원·SK하이닉스 1,270,000원, 모두 [2026-12-09 일일 브리핑](2026-12-09-NewsBriefing.md)에서 이미 확인된 값)와 위 12-09 종가를 `python3 -c`로 직접 계산. 나스닥 Top3 순위는 조회 시각(stockanalysis.com) 기준이며 종가 기준일 표기는 페이지에 없음. 알파벳·마이크로소프트는 watchlist 3번과 Top3에 중복돼 한 번만 표기.</sub>

## 4. 주요 뉴스 (최대 5건)
1. **美 연준, FOMC서 기준금리 0.25%p 인상 — 4~4.25%로, 12-0 전원일치** — 연준은 성명에서 "인플레이션이 여전히 높다"며 이번 조치가 2% 목표로의 복귀를 도울 것이라고 밝혔고, 고용은 노동력 증가 속도를 유지했으며 경제활동은 강한 속도로 확장되고 있다고 평가했다. 향후 정책 경로에 대한 별도의 가이던스는 제시하지 않았다. ([federalreserve.gov](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm), 12-09)
2. **마이크로소프트, 사이버보안 우려·EU 클라우드 규제 겹쳐 -3.98% — 6월 이후 최대 일일 하락** — 사이버보안 관련 불안감과 새로운 EU 클라우드 규제가 겹치며 주가가 6월 이후 가장 큰 일일 하락폭을 기록했다. ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 보도, 12-09)
3. **테슬라, "스페이스X 합병 결렬로 추가 26% 하락 가능" 분석 나와 -4.30%** — MarketWatch는 테슬라-스페이스X 합병이 더 이상 테이블 위에 있지 않은 만큼 테슬라 주가가 추가로 26% 더 내릴 수 있다는 애널리스트 분석을 전했다. ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 MarketWatch 기사, 12-09)
4. **스페이스X, 마지막 180일 보호예수 해제에도 +2.11% — 최대 7억9,780만 주 거래 가능해져** — 상장 후 마지막 180일 보호예수 해제로 최대 7억9,780만 주가 새로 거래 가능해졌음에도 주가는 오히려 올라 시장이 물량을 큰 충격 없이 흡수했음을 보였다. ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/), 12-09)
5. **AMD, 3거래일 연속 하락 끝에 +4.51% — 반도체주로 저가매수세 복귀** — 반도체주에 대한 투자자들의 저가매수세가 돌아오며 3거래일 연속 하락을 끝내고 반등했다. ([stockanalysis.com](https://stockanalysis.com/stocks/amd/), 12-09)

## 5. 오늘 일정
- 美 FOMC 기준금리 결정(0.25%p 인상, 4~4.25%)은 이미 12-10 04:00 KST(현지 12-09 14:00 ET)에 발표됐다 — 위 4번 뉴스 참고 ([federalreserve.gov](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm))
- 애플·알파벳·마이크로소프트·AMD·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-10)
- 美·한국 모두 오늘(12-10)로 확인된 그 외 주요 경제지표 발표 일정은 찾지 못해 "확인 필요"다 (investing.com 경제캘린더가 날짜 선택 UI 기반이라 12-10 항목이 정적 조회로 확인되지 않음, 12-10 조회)
- 국내·美 증시 휴장 없음(오늘) ([kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-10 조회)

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-12-09](2026-12-09-NewsBriefing.md))의 전망(기간 12-09~12-10, 12건)을 12-08→12-09 종가로 점검한 결과(값은 위 2·2-1·3번 참고) 적중 4건(S&P500 +0.01%·나스닥 +0.16%·AMD +4.51%는 "상승 우세"와 일치, 테슬라 -4.30%는 "하락 우세"와 일치), 빗나감 8건(코스피 -1.27%·코스닥 -0.67%·스페이스X +2.11%·삼성전자 -2.46%·SK하이닉스 -3.23%는 모두 "방향성 불분명"의 ±0.5% 밴드를 벗어났고, 애플 -0.50%·알파벳 -0.71%·마이크로소프트 -3.98%는 "상승 우세" 예측과 반대 방향으로 나타났다), 판단 보류 0건. 12-09 아침 전망 시점에는 전날(12-08) 비반도체 순환매 반등과 엔비디아의 야간거래 반등을 근거로 애플·마이크로소프트·알파벳 등 대형 기술주의 상승 지속을 예상했으나, 실제로는 FOMC 결과를 앞둔 경계감과 사이버보안·EU 클라우드 규제 우려(마이크로소프트 급락)가 겹치며 다수 대형 기술주가 예상과 반대 방향인 하락으로 돌아섰다. 반도체주 중에서는 저가매수세가 유입된 AMD만 상승 예측과 일치했고, 테슬라는 합병 결렬 후폭풍이 이어지며 하락 예측대로 움직였다. 코스피·코스닥·스페이스X·삼성전자·SK하이닉스는 모두 "방향성 불분명"으로 예상했던 ±0.5% 밴드를 벗어나는 큰 변동을 보였다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 방향성 불분명 | 12-10~12-11 | 상승: SK하이닉스 등 국내 반도체 수출 펀더멘털이 11월 기준 전년比 265% 급증해 견조하다는 평가가 있었다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566))<br>하락: 연준이 "인플레이션이 여전히 높다"며 매파적으로 금리를 올렸고(12-0 가결) 향후 정책 경로에 대한 별도 가이던스를 주지 않아 불확실성이 남았으며, 번스타인은 메모리 반도체 가격이 6~12개월 내 정점을 찍을 것으로 전망하며 목표가를 낮췄다 ([federalreserve.gov](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm); [kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2202239)) | AMD가 저가매수세 복귀로 +4.51% 급등하는 등 美 반도체주 반등 신호가 있어 국내 반도체 투자심리에도 긍정적으로 작용할 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| KOSDAQ | 방향성 불분명 | 12-10~12-11 | 상승: 반도체 비중이 큰 코스닥에 11월 반도체 수출 급증(전년比 +265%) 펀더멘털이 뒷받침이 된다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566))<br>하락: 연준의 매파적 금리 인상과 번스타인의 메모리 가격 피크 전망이 겹쳐 반도체 밸류체인 전반에 부담이다 ([federalreserve.gov](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm); [kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2202239)) | AMD 등 美 반도체주 반등 신호가 코스닥 반도체주 투자심리에도 영향을 줄 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 방향성 불분명 | 12-10~12-11 | 상승: 연준의 0.25%p 인상 발표 당일 S&P500은 +0.01%(7,258.07)로 거의 보합 마감해 금리 인상이 큰 충격 없이 소화됐다 ([Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/))<br>하락: 연준 성명이 인플레이션이 "여전히 높다"는 매파적 톤을 유지하며 향후 정책 경로에 대한 가이던스를 주지 않았고, 마이크로소프트가 사이버보안·EU 클라우드 규제 우려로 -3.98% 급락해 대형 기술주 비중이 큰 지수에 부담을 줬다 ([federalreserve.gov](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm); [stockanalysis.com](https://stockanalysis.com/stocks/msft/)) | 12-10 이후 공개될 연준 위원들의 추가 발언에 따라 변동성이 커질 수 있다 ([federalreserve.gov](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)) | 낮음 — 상승·하락 근거가 팽팽함 |
| NASDAQ | 방향성 불분명 | 12-10~12-11 | 상승: 나스닥은 +0.16%(24,063.38)로 소폭 올랐고, AMD가 반도체 저가매수세 복귀로 +4.51% 급등했다 ([Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/); [stockanalysis.com](https://stockanalysis.com/stocks/amd/))<br>하락: 마이크로소프트(-3.98%)·알파벳(-0.71%)·애플(-0.50%) 등 시가총액 상위 빅테크 다수가 내렸고, 연준의 매파적 톤도 고밸류에이션 성장주에 부담이다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/); [federalreserve.gov](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)) | 연준 위원들의 추가 발언에 따라 변동성이 커질 수 있다 ([federalreserve.gov](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 애플 (AAPL) | 상승 우세 | 12-10~12-11 | 1. 애플이 시애틀에서 메타의 옛 사옥 나머지를 인수해 올해 최대 규모 오피스 거래를 체결했다고 12-09 전해져 사업 확장 투자가 이어지고 있음을 보였다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 GeekWire 기사, 12-09)<br>2. UBS는 11월 글로벌 App Store 매출이 전년比 약 7% 성장했다고 12-08 분석했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 TheFly 기사, 12-08) | 애플이 EU의 20억달러 규모 반독점 제재에 이의를 제기했다고 WSJ가 12-09 보도해 규제 리스크가 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 WSJ 기사, 12-09) | 보통 — 독립적 상승 근거 2개(시애틀 오피스 확장, App Store 매출 성장)가 있으나 EU 반독점 제재 분쟁이 반대 요인으로 있음 |
| 알파벳 (GOOGL) | 방향성 불분명 | 12-10~12-11 | 상승: 구글이 새 AI 에이전트 '미니'를 출시했다고 테크크런치가 12-09 전했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 TechCrunch 기사, 12-09)<br>하락: WSJ는 자회사 웨이모의 로보택시 확장이 전국 고속도로 서비스 중단·연방 조사 등으로 탄력을 잃고 있다고 12-06 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 WSJ 기사, 12-06) | 연준의 매파적 금리 인상이 고밸류에이션 성장주 전반에 부담을 줄 수 있다 ([federalreserve.gov](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 마이크로소프트 (MSFT) | 하락 우세 | 12-10~12-11 | 1. 사이버보안 우려와 새 EU 클라우드 규제가 겹쳐 12-09 6월 이후 최대 일일 하락폭(-3.98%)을 기록했다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/), 12-09)<br>2. EU가 Azure를 디지털시장법(DMA) '게이트키퍼'로 지정해 6개월 내 준수 의무를 부과했다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Bloomberg 기사, 12-08) | Stifel 애널리스트는 최근 한 달간 약 18% 하락한 주가에 대해 긍정적 분석을 내놓은 바 있어 저가매수 유입 가능성이 반대 요인으로 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Barron's·TipRanks 기사, 12-07) | 보통 — 독립적 하락 근거 2개(사이버보안·EU 규제 겹친 급락, DMA 게이트키퍼 지정)가 있으나 Stifel의 긍정적 분석이 반대 요인으로 있음 |
| AMD | 상승 우세 | 12-10~12-11 | 1. 3거래일 연속 하락 끝에 반도체주로 저가매수세가 돌아오며 12-09 +4.51% 반등했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/), 12-09)<br>2. 애널리스트들은 엔비디아의 中 수출통제 조사와 AMD의 노출 구조가 다르다고 12-08 평가했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사, 12-08) | 올해 약 110% 오른 AMD가 엔비디아보다 고평가됐다는 논쟁이 여전히 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사, 12-07) | 보통 — 독립적 상승 근거 2개(저가매수 복귀 반등, 수출통제 리스크 차별화 평가)가 있으나 고밸류에이션 논쟁이 반대 요인으로 있음 |
| 테슬라 (TSLA) | 하락 우세 | 12-10~12-11 | 1. MarketWatch는 스페이스X와의 합병이 더 이상 테이블 위에 있지 않은 만큼 주가가 추가로 26% 더 내릴 수 있다는 애널리스트 분석을 12-09 전했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 MarketWatch 기사, 12-09)<br>2. 로이터는 테슬라가 로보택시·휴머노이드 로봇 사업의 성과를 입증해야 할 압박이 커졌다고 12-08 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Reuters 기사, 12-08) | Dan Ives는 테슬라-스페이스X 합병이 언젠가 성사될 것으로 여전히 본다고 평가한 바 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TipRanks 기사, 12-08) | 보통 — 독립적 하락 근거 2개(추가 하락 가능성 분석, 로보택시·로봇 성과 입증 압박)가 있으나 Dan Ives의 합병 재추진 전망이 반대 요인으로 있음 |
| 스페이스X (SPCX) | 상승 우세 | 12-10~12-11 | 1. 최대 7억9,780만 주 규모 마지막 180일 보호예수 해제 물량이 12-09 풀렸음에도 주가가 +2.11% 올라 시장이 물량을 큰 충격 없이 흡수했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/), 12-09)<br>2. Barron's는 테슬라와의 합병이 무산돼도 주가에 추가 상승 여력이 있다는 분석을 12-08 냈다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Barron's 기사, 12-08) | 뉴욕타임스(NYT)는 스페이스X의 AI 부문이 기사를 무단 사용해 챗봇을 학습시켰다며 12-07 저작권 소송을 제기했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 TheFly 기사, 12-07) | 보통 — 독립적 상승 근거 2개(보호예수 해제 물량 흡수, Barron's의 추가 상승 여력 분석)가 있으나 저작권 소송이 반대 요인으로 있음 |
| 삼성전자 | 방향성 불분명 | 12-10~12-11 | 상승: 어플라이드 머티어리얼즈가 삼성전자 테일러 신공장 인근에 거점을 확보했다는 소식이 12-08 전해져 파운드리 투자 지속 신호로 해석될 수 있다 ([kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-news), 12-08)<br>하락: 번스타인이 메모리 반도체 가격이 6~12개월 내 정점을 찍을 것으로 전망하며 삼성전자 목표가를 낮췄다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2202239), 12-08) | AMD 등 美 반도체주가 저가매수세로 반등한 점은 삼성전자 등 반도체 투자심리에도 긍정적으로 작용할 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| SK하이닉스 | 방향성 불분명 | 12-10~12-11 | 상승: 11월 반도체 수출이 전년比 265% 급증한 사상 최대 실적이 바탕에 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566))<br>하락: 번스타인이 메모리 반도체 가격 피크 전망을 내놓으며 SK하이닉스 목표가를 낮췄다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2202239), 12-08) | AMD 등 美 반도체주 반등 신호가 SK하이닉스 투자심리에도 영향을 줄 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/)) | 낮음 — 상승·하락 근거가 팽팽함 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
