# 📈 2026-12-07 (월) 아침 브리핑

> 생성 07:55 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(12-04) 국내외 증시는 WSJ의 OpenAI 매출 정체 보도·엔비디아의 SEC 분기보고서(10-Q) 제출 연기·美 11월 비농업고용 쇼크(-6천명)가 겹치며 매도 사이드카가 발동돼 코스피 -5.01%(5,241.55)·코스닥 -5.92%(711.39)로 급락했고, 美 증시도 S&P500 -1.47%(7,297.07)·나스닥 -2.37%(24,186.78)로 동반 내렸다.
- 관심 종목은 전종목이 내렸다. AMD(-8.01%)·엔비디아(-7.81%)가 가장 크게 내렸고, SK하이닉스(-6.28%)·삼성전자(-6.07%)도 코스피 급락에 동반 하락했다. 애플(-0.28%)은 상대적으로 하락폭이 가장 작았다.
- 주말 사이 美 법무장관 블랜치가 엔비디아·황 CEO의 "범죄 증거는 없다"고 밝혔으나 조사는 계속된다고 했고(12-06), 일본은행은 기준금리를 1.25%→1.5%로 올리는 계획을 정부에 전달했다(12-06). 오늘은 알파벳 배당 제외일이며, 그 외 확인된 주요 지표·실적 일정은 없다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,241.55 | −5.01% | 12-04 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 711.39 | −5.92% | 12-04 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 7,297.07 | −1.47% | 12-04 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 24,186.78 | −2.37% | 12-04 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(12-07)·전 거래일(12-04) 정상 개장이다(12-05·12-06은 주말, 그 사이 국내·美 모두 휴장 없음, [investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-07 조회). 등락률은 12-03 종가(KOSPI 5,518.27·KOSDAQ 756.13, [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) 등; S&P500 7,405.98·NASDAQ 24,773.02, [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/))와 12-04 종가를 `python3 -c`로 직접 계산. 이 값들은 [2026-12-04 일일 브리핑](2026-12-04-NewsBriefing.md)·[2026-12-05 주간 요약](2026-12-05-NewsBriefing.md)에서 이미 원문 출처와 함께 확인됐고(S&P500은 investing.com 교차확인 결과 7,296.81~7,405.87로 소수점 수준 불일치가 있었으나 등락률은 동일), 12-04 코스피·코스닥은 오후 매도 사이드카가 발동된 급락 마감이었다([Infostock Daily(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2199347), 12-04 17:41).</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 104.94 | −0.11% | 12-04 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/) |
| USD/JPY | 161.05 | +0.44% | 12-04 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-04?from=USD&to=JPY,KRW) |
| USD/KRW | 1,319.85 | −0.12% | 12-04 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-04?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 819.53 | −0.56% | 12-04 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-04?from=JPY&to=KRW) |

<sub>등락은 12-03 값(DXY 105.06, [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/); USD/JPY 160.35·USD/KRW 1,321.50, [Frankfurter 12-03](https://api.frankfurter.dev/v1/2026-12-03?from=USD&to=JPY,KRW); JPY/KRW 824.14, [JPY 기준](https://api.frankfurter.dev/v1/2026-12-03?from=JPY&to=KRW))과 비교해 `python3 -c`로 계산(두 값 모두 [2026-12-04 일일 브리핑](2026-12-04-NewsBriefing.md)·[2026-12-05 주간 요약](2026-12-05-NewsBriefing.md)에서 이미 확인됨). 주말 사이 교도통신 보도에 따르면 일본은행이 기준금리를 1.25%→1.5%로 올리는 계획을 정부에 전달해(12-06 18:05, [kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200638)) 엔화 관련 변동성이 커질 수 있다.</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플($5.03T) · 2. 알파벳($3.51T) · 3. 엔비디아($3.35T) ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/)) — 엔비디아가 마이크로소프트($3.34T)를 근소하게 앞서 3위를 유지.

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $345.87 | −0.28% | 12-04 종가 | AI 밸류체인 전반 매도세 속에서도 다른 빅테크보다 하락폭이 작았다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 알파벳 (GOOGL) | $285.39 | −2.17% | 12-04 종가 | Waymo 텐더오퍼·Gemini Neon 호평에도 빅테크 전반 AI 밸류체인 매도세에 내렸다 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 엔비디아 (NVDA) | $138.81 | −7.81% | 12-04 종가 | 10-Q 제출 연기·내부통제 "중대한 미비점" 공시 여파가 이어졌다 | [stockanalysis.com](https://stockanalysis.com/stocks/nvda/history/) |
| AMD | $451.14 | −8.01% | 12-04 종가 | OpenAI 매출 정체 우려가 반도체 밸류체인 전반으로 전이되며 동반 매도됐다 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 마이크로소프트 (MSFT) | $450.00 | −3.66% | 12-04 종가 | OpenAI(최대 피투자사) 매출 정체 보도의 영향이 직접 전이됐다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| 테슬라 (TSLA) | $410.65 | −3.32% | 12-04 종가 | 머스크가 주주총회에서 스페이스X 합병 언급을 피하며 투자자 실망감이 나왔다 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $132.01 | −4.85% | 12-04 종가 | Bernstein의 긍정적 커버리지에도 합병 불확실성·AI주 매도세에 내렸다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 188,800원 | −6.07% | 12-04 종가 | 코스피 전체 매도 사이드카 속에 동반 급락했다 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,253,000원 | −6.28% | 12-04 종가 | 같은 매도 사이드카 속에 동반 급락했다 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>등락률은 12-03 종가(애플 $346.85·알파벳 $291.71·엔비디아 $150.57·AMD $490.43·마이크로소프트 $467.11·테슬라 $424.76·스페이스X $138.74, 모두 각 종목 history 페이지; 삼성전자 201,000원·SK하이닉스 1,337,000원, kr.investing.com)와 12-04 종가를 `python3 -c`로 직접 계산(모두 [2026-12-04 일일 브리핑](2026-12-04-NewsBriefing.md)·[2026-12-05 주간 요약](2026-12-05-NewsBriefing.md)에서 이미 확인된 값). 나스닥 Top3 순위는 조회 시각(stockanalysis.com) 기준이며 종가 기준일 표기는 페이지에 없음. 알파벳은 watchlist 3번과 Top3에 중복돼 한 번만 표기.</sub>

## 4. 주요 뉴스 (최대 5건)
1. **美 법무장관 블랜치, 엔비디아·황 CEO "범죄 증거 없다"면서도 조사는 계속** — 토드 블랜치 법무장관이 엔비디아·젠슨 황 CEO의 범죄 혐의를 뒷받침할 증거는 없다고 밝혔으나, 조사 자체는 계속되고 있다고 말했고, CIA가 별도로 엔비디아 관련 보안 우려를 제기했다고 전해졌다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 CNBC·TechCrunch·Bloomberg 기사, 12-06). 하원 정보위원회는 12-10 황 CEO의 추가 출석을 요구했다 ([kr.investing.com](https://kr.investing.com/news/assorted/article-2200321), 12-05 10:49).
2. **일본은행, 기준금리 1.25%→1.5% 인상 계획 정부에 전달** — 교도통신에 따르면 일본은행이 기준금리를 1.25%에서 1.5%로 올리는 계획을 정부에 전달했다. 12월 17~18일 금융정책결정회의에서 0.25%포인트 인상이 예상되며, 美 긴축 전망 속 엔화 약세가 이어지자 일본 재무상도 과도한 환율 변동에 대응할 준비가 돼 있다고 경고했다. ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200638), 12-06 18:05)
3. **SK하이닉스 자회사 솔리다임, 美 뉴욕주 60조원 규모 낸드팹 계획 백지화** — SK하이닉스의 美 낸드플래시 자회사 솔리다임이 뉴욕주 마시 지역에 최대 450억~1,000억달러를 투입해 공장 2곳을 짓는 계획을 철회했다. 中 다롄 공장 증설용 美산 반도체 장비 반입 라이선스를 둘러싼 美 정부와의 수출허가 협상이 교착된 데다 낸드 시장 성장세 둔화까지 겹친 영향으로 분석된다. ([kr.investing.com](https://kr.investing.com/news/assorted/article-2200321), 12-05 10:49)
4. **UBS, 최근 기술주 급락 이후 일부 종목 밸류에이션 매력 거론 — 삼성전자·SK하이닉스·엔비디아 포함** — UBS는 최근 기술주 매도세로 일부 종목의 밸류에이션이 낮아졌다고 평가하며 삼성전자·SK하이닉스 등 한국 메모리 반도체 업체와 엔비디아·마이크론·델을 정량 기준을 충족하는 종목으로 꼽았다. 다만 반도체 기업의 이례적 고수익성 유지 여부, 데이터센터 설비투자 조정 가능성 등을 주요 위험으로 짚었다. ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200599), 12-06 12:01)
5. **삼성전자, 美 데이터센터 냉각업체 모덱서스 인수 추진 — 약 20조원(150억달러) 규모** — 블룸버그에 따르면 삼성전자가 데이터센터 사업 확장을 위해 美 냉각업체 모덱서스(Modexus, 옛 Modine)와 약 150억달러(약 20조원) 규모 인수를 논의 중이다. 아직 공식 발표된 거래 조건은 없다. ([kr.investing.com](https://kr.investing.com/news/pro/article-432SI-2200088), 12-05 06:10)

## 5. 오늘 일정
- 알파벳(GOOGL) 배당 제외일(ex-dividend, 주당 $0.88) ([stockanalysis.com](https://stockanalysis.com/stocks/googl/))
- 美·한국 모두 오늘(12-07)로 확인된 주요 경제지표 발표 일정은 찾지 못해 "확인 필요"다 (investing.com 경제캘린더가 날짜 선택 UI 기반이라 12-07 항목이 정적 조회로 확인되지 않음, 12-07 조회)
- 애플·엔비디아·AMD·마이크로소프트·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-07)
- 국내·美 증시 휴장 없음(오늘) ([investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-07 조회)

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-12-04](2026-12-04-NewsBriefing.md))의 전망(기간 12-04~12-05, 13건)을 12-03→12-04 종가로 점검한 결과(값은 위 2·2-1·3번 참고) 적중 3건(애플 −0.28%·엔비디아 −7.81%·마이크로소프트 −3.66%는 모두 "하락 우세"와 일치), 빗나감 10건(KOSPI −5.01%·KOSDAQ −5.92%·AMD −8.01%·삼성전자 −6.07%·SK하이닉스 −6.28%는 모두 "상승 우세" 예측과 반대 방향으로, S&P500 −1.47%·NASDAQ −2.37%·알파벳 −2.17%·테슬라 −3.32%·스페이스X −4.85%는 모두 "방향성 불분명"의 ±0.5% 밴드를 벗어났다), 판단 보류 0건. 12-04 아침 전망 시점에는 이번 주 이어진 외국인·기관 쌍끌이 매수세가 계속될 것으로 봤으나, 그날 중 WSJ의 OpenAI 매출 정체 보도·엔비디아 SEC 제출 연기·美 고용 쇼크가 동시에 겹치며 매도 사이드카가 발동돼 거의 모든 대상이 예상과 반대 방향 또는 좁은 밴드를 크게 벗어나는 큰 폭의 하락을 보였다. 하락 우세로 봤던 애플·엔비디아·마이크로소프트만 방향이 일치했다(다만 엔비디아는 예상보다 훨씬 큰 폭으로 내렸다).

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 방향성 불분명 | 12-07~12-08 | 상승: UBS가 12-06 보고서에서 최근 기술주 급락 이후 삼성전자·SK하이닉스 등 한국 메모리 반도체주의 밸류에이션이 낮아졌다고 짚었다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200599))<br>하락: 美 법무장관이 엔비디아·황 CEO의 범죄 증거는 없다고 밝혔음에도 조사가 계속되는 가운데, SK하이닉스 자회사 솔리다임이 美 수출허가 협상 교착으로 뉴욕주 60조원 규모 낸드팹 계획을 백지화해 반도체 밸류체인 불확실성이 지속되고 있다 ([kr.investing.com](https://kr.investing.com/news/assorted/article-2200321)) | 12-10(KST) FOMC 금리 결정·CPI 발표 결과에 따라 이번 주 변동성이 커질 수 있다 ([investing.com](https://www.investing.com/economic-calendar/interest-rate-decision-168)) | 낮음 — 상승·하락 근거가 팽팽함 |
| KOSDAQ | 방향성 불분명 | 12-07~12-08 | 상승: UBS가 12-06 반도체 밸류체인 일부 종목의 밸류에이션이 낮아졌다고 짚었다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200599))<br>하락: 금요일(12-04) 매도 사이드카 발동 충격이 아직 소화되지 않았고, SK하이닉스 낸드팹 백지화 소식도 부담이다 ([kr.investing.com](https://kr.investing.com/news/assorted/article-2200321)) | 12-10 FOMC·CPI 결과에 따라 변동성이 커질 수 있다 ([investing.com](https://www.investing.com/economic-calendar/interest-rate-decision-168)) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 방향성 불분명 | 12-07~12-08 | 상승: 美 법무장관 블랜치가 엔비디아·황 CEO의 범죄 증거는 없다고 밝혀 엔비디아를 둘러싼 법적 리스크 일부가 완화됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 CNBC 기사, 12-06)<br>하락: UBS는 반도체 기업의 이례적 고수익성 유지 여부·대형 데이터센터 운영사의 설비투자 조정 가능성을 주요 위험으로 짚었고 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200599)), 하원 정보위원회의 황 CEO 추가 출석 요구(12-10)도 남아있다 ([kr.investing.com](https://kr.investing.com/news/assorted/article-2200321)) | 12-10(현지 12-09) FOMC 결과에 따라 변동성이 커질 수 있다 ([investing.com](https://www.investing.com/economic-calendar/interest-rate-decision-168)) | 낮음 — 상승·하락 근거가 팽팽함 |
| NASDAQ | 방향성 불분명 | 12-07~12-08 | 상승: Schwab Network에 따르면 투자자 조지 시이는 마이크론·AMD·인텔에 낙관적 평가를 내리며 반도체 전반에 대해 긍정적으로 전망했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Schwab Network 기사, 12-06)<br>하락: CNBC에 출연한 폴 믹스는 엔비디아는 과매도, AMD는 과매수 상태라고 평가해 반도체 밸류체인 내 쏠림 되돌림 가능성을 제기했다 (같은 출처 관련 CNBC International TV 기사, 12-06) | 12-10 FOMC 결과·OpenAI 매출 둔화 우려 재부각 여부에 따라 변동성이 커질 수 있다 ([investing.com](https://www.investing.com/economic-calendar/interest-rate-decision-168)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 애플 (AAPL) | 판단 보류 | 12-07~12-08 | 최근 5일 애플 고유 뉴스를 확인한 결과 제품 전략 관련 보도(Engadget, "새 시대는 제품 중심이 될 것")와 폭스콘의 11월 매출 +49%(AI 수요 호조) 보도만 있었고, 둘 다 주가 방향과 직접 연결되는 사실이 아니어서 판단을 보류한다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 Engadget·StockAnalysis 기사, 12-05~06) | 빅테크 전반의 AI 밸류체인 매도세가 재발하면 고유 뉴스가 없어도 동반 하락할 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/)) | 낮음 — 방향과 연결되는 고유 근거를 찾지 못해 판단 보류 |
| 알파벳 (GOOGL) | 상승 우세 | 12-07~12-08 | 1. 배런스는 구글이 제미나이에 광고를 도입할 가장 뚜렷한 신호를 내놓았다고 12-05 보도해 신규 수익원 기대가 부각됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Barron's 기사, 12-05)<br>2. 로이터는 유튜브가 광고 판매를 외부 업체에 개방하는 방안을 검토 중이라고 12-04 보도해 광고 사업 확장 기대를 더했다 (같은 출처 관련 Reuters 기사, 12-04) | 오늘(12-07) 주당 0.88달러 배당 제외일이 있어 단기 수급에 일부 영향을 줄 수 있고, 빅테크 전반의 AI 밸류체인 매도세가 재발할 경우 영향을 받을 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/)) | 보통 — 독립적 상승 근거 2개(제미나이 광고 신호, 유튜브 광고 판매 개방 검토)가 있으나 배당 제외일·업종 전반 매도 리스크가 반대 요인으로 있음 |
| 엔비디아 (NVDA) | 방향성 불분명 | 12-07~12-08 | 상승: 美 법무장관 블랜치가 엔비디아·황 CEO의 범죄 증거는 없다고 밝혔다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 CNBC·TechCrunch 기사, 12-06)<br>하락: 다만 조사는 계속되며, CIA가 별도로 엔비디아 관련 보안 우려를 제기했다고 전해졌다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 Bloomberg 기사, 12-06). 하원 정보위원회도 12-10 황 CEO의 추가 출석을 요구했다 ([kr.investing.com](https://kr.investing.com/news/assorted/article-2200321), 12-05 10:49) | UBS는 그럼에도 엔비디아를 정량 기준을 충족하는 종목으로 거론했다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200599)) | 낮음 — 상승·하락 근거가 팽팽함 |
| AMD | 방향성 불분명 | 12-07~12-08 | 상승: Schwab Network의 조지 시이가 AMD·마이크론·인텔에 낙관적 평가를 내렸다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Schwab Network 기사, 12-06)<br>하락: CNBC의 폴 믹스는 AMD가 과매수 상태라고 짚었다 (같은 출처 관련 CNBC International TV 기사, 12-06) | 12-10 FOMC 결과에 따라 반도체 섹터 전반 변동성이 커질 수 있다 ([investing.com](https://www.investing.com/economic-calendar/interest-rate-decision-168)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 마이크로소프트 (MSFT) | 하락 우세 | 12-07~12-08 | 1. TipRanks는 데이터센터 소음 관련 소송 이슈로 12-05 주가가 밀렸다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks 기사, 12-05)<br>2. Invezz·Barron's는 OpenAI(최대 피투자사) 매출 정체 우려가 마이크로소프트로 전이돼 12-04 추가 하락했다고 보도했다 (같은 출처 관련 Invezz·Barron's 기사, 12-04) | Ken Fisher는 12-06 금리인상 우려에도 엔비디아·애플·마이크로소프트 등 기술주에 453억달러를 배분했다고 밝혔다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks 기사, 12-06) | 보통 — 독립적 하락 근거 2개(데이터센터 소송 이슈, OpenAI 매출 정체 전이)가 있으나 Ken Fisher의 기술주 비중 유지가 반대 요인으로 있음 |
| 테슬라 (TSLA) | 방향성 불분명 | 12-07~12-08 | 상승: 로이터는 테슬라가 中에서 주행보조 기능 업그레이드를 제공한다고 12-04 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Reuters 기사, 12-04)<br>하락: Invezz는 머스크가 주주총회에서 스페이스X 합병 언급을 피하면서 주가가 3%대 내렸다고 12-04 보도했다 (같은 출처 관련 Invezz 기사, 12-04) | TheFly의 예측시장 집계는 연말 전 테슬라-스페이스X 합병 발표 가능성을 50% 이상으로 보고 있어 결과에 따라 변동성이 커질 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TheFly 기사, 12-03~04) | 낮음 — 상승·하락 근거가 팽팽함 |
| 스페이스X (SPCX) | 방향성 불분명 | 12-07~12-08 | 상승: Invezz는 Bernstein의 긍정적 커버리지가 이어지고 있다고 12-04 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Invezz 기사, 12-04)<br>하락: 같은 기사는 합병 불확실성과 AI주 매도세 속에 주가가 당일 5% 내렸다고 전했다 (같은 출처) | 12월 8일(화) 1차 보호예수 해제가 예정돼 있어 공급 부담 변수가 남아있다 ([2026-12-06 다음 주 미리보기](2026-12-06-NewsBriefing.md)에서 이미 확인) | 낮음 — 상승·하락 근거가 팽팽함 |
| 삼성전자 | 상승 우세 | 12-07~12-08 | 1. 블룸버그에 따르면 삼성전자가 美 데이터센터 냉각업체 모덱서스 인수를 추진 중이며 약 150억달러(20조원) 규모로 보도됐다 ([kr.investing.com](https://kr.investing.com/news/pro/article-432SI-2200088), 12-05 06:10)<br>2. UBS가 12-06 보고서에서 최근 급락 이후 삼성전자를 정량 기준을 충족하는 반도체 종목으로 거론했다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200599)) | 금요일(12-04) 코스피 전체 매도 사이드카 속에 삼성전자도 −6.07% 급락했고, 美 고용쇼크발 금리인상 전망이 K-반도체 긴축 경로 우려로 이어지고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200309), 12-05) | 보통 — 독립적 상승 근거 2개(모덱서스 인수 추진, UBS 종목 거론)가 있으나 금요일 급락·긴축 경로 우려가 반대 요인으로 있음 |
| SK하이닉스 | 방향성 불분명 | 12-07~12-08 | 상승: UBS가 12-06 보고서에서 SK하이닉스를 정량 기준을 충족하는 반도체 종목으로 거론했다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2200599))<br>하락: 자회사 솔리다임이 美 수출허가 협상 교착으로 뉴욕주 60조원 규모 낸드팹 계획을 12-05 백지화했다 ([kr.investing.com](https://kr.investing.com/news/assorted/article-2200321)) | 11월 반도체 수출이 전년比 265% 급증한 사상 최대 실적이 바탕에 있어 펀더멘털은 여전히 견조하다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566)) | 낮음 — 상승·하락 근거가 팽팽함 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
