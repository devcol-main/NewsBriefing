# 📈 2026-11-30 (월) 아침 브리핑

> 생성 07:50 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(11-27) 국내·美 증시 모두 반도체·AI 관련주 중심으로 급등했다: 코스피 +4.34%(4,915.68)·코스닥 +8.13%(708.99), S&P500 +1.60%(7,297.49, 조기 폐장 13:00 ET)·나스닥 +2.31%(24,129.50)로 전주 중반 급락분을 상당 부분 되돌렸다.
- 관심 종목 중에서는 SK하이닉스(+5.41%)·테슬라(+5.22%)·스페이스X(+4.83%)·AMD(+4.56%)·삼성전자(+4.55%)가 큰 폭으로 올랐으나, 같은 날 엔비디아 블랙웰 칩이 中 블랙리스트 데이터센터에서 발견됐다는 블룸버그 보도가 나와 반도체 밸류체인에 새로운 불확실성 변수로 남았다.
- 오늘(11-30) 국가데이터처의 10월 산업활동동향(산업생산·소매판매) 발표가 예정돼 있으며(정확한 시각 확인 필요), 그 외 관심 종목의 실적 발표나 국내·美 증시 휴장은 확인되지 않았다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 4,915.68 | +4.34% | 11-27 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 708.99 | +8.13% | 11-27 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 7,297.49 | +1.60% | 11-27 종가 (ET, 조기 폐장 13:00) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 24,129.50 | +2.31% | 11-27 종가 (ET, 조기 폐장 13:00) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(11-30)·전 거래일(11-27)은 정상 개장이다(국내는 휴장 없음, 美는 11-26 추수감사절 휴장·11-27 조기 폐장(13:00 ET)이었으나 11-30은 정상 개장, [investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 11-29~30 조회). 등락률은 국내는 11-26 종가(KOSPI 4,711.21·KOSDAQ 655.71, 모두 [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data)) 대비, 美는 11-26 휴장으로 11-25 종가(S&P500 7,182.78·NASDAQ 23,585.80, [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/)) 대비 `python3 -c`로 직접 계산해 각 출처 히스토리 표의 표시 등락률과 일치함을 확인. S&P500·NASDAQ은 [investing.com](https://www.investing.com/indices/us-spx-500-historical-data)·[investing.com](https://www.investing.com/indices/nasdaq-composite-historical-data) 교차 확인 결과([2026-11-28 브리핑](2026-11-28-NewsBriefing.md)에서 이미 일치 확인됨) 동일.</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 104.01 | +0.31% | 11-27 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/) |
| USD/JPY | 159.54 | +0.18% | 11-27 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-11-27?from=USD&to=JPY,KRW) |
| USD/KRW | 1,334.90 | −0.73% | 11-27 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-11-27?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 836.71 | −0.90% | 11-27 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-11-27?from=JPY&to=KRW) |

<sub>DXY 등락은 美 11-26 휴장으로 11-25 종가(103.69, [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/)) 대비. USD/JPY·USD/KRW·JPY/KRW(100엔)는 ECB 기준환율이 매 영업일 고시되므로 11-26 값(USD/JPY 159.26·USD/KRW 1,344.65, [Frankfurter 11-26](https://api.frankfurter.dev/v1/2026-11-26?from=USD&to=JPY,KRW); JPY/KRW 844.30, [JPY 기준](https://api.frankfurter.dev/v1/2026-11-26?from=JPY&to=KRW)) 대비. 모두 `python3 -c`로 직접 계산.</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플 · 2. 마이크로소프트 · 3. 엔비디아 ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/)) — 순위는 11-26~11-28 브리핑과 동일하게 유지.

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $358.54 | +0.83% | 11-27 종가 | Barron's는 애플이 단순 "AI 회피처"를 넘어 전방위적 강세 종목이라고 평가했으나, OpenAI가 영업비밀 침해·협력업체 압박 혐의로 애플에 반소를 제기했다는 로이터(FT 인용) 보도도 있었다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 마이크로소프트 (MSFT) | $492.85 | +0.60% | 11-27 종가 | 구글이 AI 에이전트의 Gmail·Drive·Calendar 접근에 요금을 도입했다는 보도에 마이크로소프트도 유사 수익원을 도입할 수 있다는 분석(Business Insider, 11-25)이 나왔다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| 엔비디아 (NVDA) | $150.49 | +0.80% | 11-27 종가 | 블룸버그(TipRanks 재인용)는 엔비디아 블랙웰 칩이 中 블랙리스트 상하이 데이터센터에서 발견돼 현지 대출 담보로 쓰였다고 보도했고, WSJ는 수출통제 허점에 대한 의회 조사가 필요하다는 의견을 냈다 | [stockanalysis.com](https://stockanalysis.com/stocks/nvda/history/) |
| AMD | $424.54 | +4.56% | 11-27 종가 | 반도체·AI 관련주 전반 반등에 동반 상승했으나, Erste Group은 밸류에이션 부담을 이유로 투자의견을 하향했다(TheFly, 11-27) | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 알파벳 (GOOGL) | $274.96 | +0.68% | 11-27 종가 | "엔비디아의 고통이 알파벳의 이득"이라는 시각(Schwab Network)이 이어지는 가운데 Waymo 로보택시 사업 확장 소식(Business Insider)도 있었다 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 테슬라 (TSLA) | $400.00 | +5.22% | 11-27 종가 | 독일 반독점 당국이 테슬라의 휴머노이드 로봇 부품업체 EMAG 인수 신고를 공개했고(Invezz), 스페이스X와의 합병 협상을 이끌 이사 5명이 지정됐다는 FT 보도도 이어졌다 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $133.59 | +4.83% | 11-27 종가 | 머스크가 美 모든 아동에게 매년 SpaceX 주식 1주를 추가로 증여하겠다고 밝혔고(CNBC·Business Insider), FCC의 위성 데이터센터 배치 승인(11-25)도 긍정적으로 작용했다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 179,100원 | +4.55% | 11-27 종가 | 코스피 급등 속에 삼성전자가 4%대 급등했다는 kr.investing.com 뉴스 헤드라인 보도가 있었다 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,110,000원 | +5.41% | 11-27 종가 | 코스피 급등 속에 SK하이닉스가 5%대 급등했다는 kr.investing.com 뉴스 헤드라인 보도가 있었다 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>개별 종목 등락률은 11-25 종가(美, 11-26 휴장으로)·11-26 종가(국내)와 위 11-27 종가를 `python3 -c`로 직접 계산해 각 출처 페이지의 표시 등락률과 일치함을 확인. 나스닥 Top3 순위는 조회 시각 기준(시총 애플 $5.21T·마이크로소프트 $3.66T·엔비디아 $3.63T)이며 종가 기준일 표기는 페이지에 없음. 엔비디아는 watchlist 대상은 아니나 나스닥 Top3 편입으로 표에 포함. 마이크로소프트는 watchlist 3번과 중복돼 별도 행을 추가하지 않음.</sub>

## 4. 주요 뉴스 (최대 5건)
1. **엔비디아 블랙웰 칩, 中 블랙리스트 데이터센터에서 발견됐다는 보도 — 의회 조사 요구 제기** — 블룸버그(TipRanks 재인용)는 엔비디아 블랙웰 칩이 中 블랙리스트에 오른 상하이 데이터센터에서 발견돼 현지 대출 담보로 쓰였다고 보도했고, WSJ는 수출통제 허점에 대한 의회 조사가 필요하다는 의견을, CNBC는 황 CEO의 의회 청문회 출석 예정 소식을 전했다. ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 Bloomberg·WSJ·CNBC 기사, 11-27)
2. **코스피·코스닥, 美 반도체주 반등 따라 큰 폭 재상승** — 11-27 美 반도체·AI 관련주가 재차 강세를 보이자 코스피는 +4.34%(4,915.68), 코스닥은 +8.13%(708.99)로 올랐다. 삼성전자(+4.55%)·SK하이닉스(+5.41%)도 동반 급등했다. ([kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-news) 관련 시티타임스 기사, 11-27)
3. **美 3분기 GDP 2차추정치 4.3%로 큰 폭 상향, 10월 PCE 물가는 3.8%로 가속** — BEA는 11-25(현지) 3분기 실질GDP 성장률 2차추정치를 연율 4.3%로 발표해 1차추정치(3.4%)보다 0.9%p 상향했다. 같은 날 발표된 10월 PCE 물가지수는 전년 대비 3.8%(근원 3.3%) 상승했다. ([bea.gov GDP 2차추정치](https://www.bea.gov/news/2026/gdp-second-estimate-and-corporate-profits-3rd-quarter-2026), [bea.gov PCE](https://www.bea.gov/news/2026/personal-income-and-outlays-october-2026), 11-25)
4. **한국은행, 기준금리 0.25%p 추가 인상 — 3.25%로** — 한국은행 금융통화위원회는 11-26 기준금리를 3.00%에서 3.25%로 0.25%p 올렸다(시장 컨센서스와 일치). ([investing.com 경제캘린더](https://www.investing.com/economic-calendar/south-korean-interest-rate-decision-473), 11-26)
5. **테슬라-스페이스X 합병 추진 가속, 머스크의 주식 증여 발표에 스페이스X도 강세** — 테슬라와 스페이스X는 합병 협상을 이끌 이사 5명을 지정했다는 FT 보도(11-24~25)에 이어, 11-27 독일 반독점 당국이 테슬라의 휴머노이드 로봇 부품업체 EMAG 인수 신고를 공개했고, 머스크는 美 모든 아동에게 매년 SpaceX 주식 1주를 추가로 증여하겠다고 밝혔다. ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 FT(TheFly 재인용)·CNBC·Business Insider 기사, 11-24~27)

## 5. 오늘 일정
- 국가데이터처 10월 산업활동동향(산업생산·소매판매 등) 발표 예정(정확한 시각 확인 필요 — investing.com 경제캘린더에 11월 말 기준 발표 항목으로 표시, [investing.com 경제캘린더](https://www.investing.com/economic-calendar/), 11-29 조회) — 과거 유사 통계(9월분)는 10-30(발표 달 마지막 영업일)에 나온 선례가 있다
- 美 쪽 오늘로 확인된 주요 경제지표 발표는 없다. 다음 지표는 12-04(금) 22:30 KST(8:30 ET) 美 11월 고용보고서다 ([BLS](https://www.bls.gov/schedule/), 11-29 조회)
- 애플·마이크로소프트·엔비디아·AMD·알파벳·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 11-29)
- 국내·美 증시 휴장 없음(오늘) ([investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 11-29 조회)

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-11-26](2026-11-26-NewsBriefing.md))의 전망(기간 11-26~11-27, 13건)을 11-25(美, 11-26 휴장으로 직전 종가)·11-26(국내)→11-27 종가로 점검한 결과(값은 위 2·2-1·3번 참고) 적중 0건, 빗나감 12건(KOSPI +4.64%·KOSDAQ +8.97%·S&P500 +1.60%·NASDAQ +2.31%·마이크로소프트 +0.60%·엔비디아 +0.80%·AMD +4.56%·알파벳 +0.68%·테슬라 +5.22%·스페이스X +4.83%·삼성전자 +4.92%·SK하이닉스 +7.77%는 모두 "하락 우세" 예측 또는 "방향성 불분명"의 ±0.5% 밴드와 반대·초과했다), 판단 보류 1건(애플, 집계 제외). 11-26 전망 시점에는 엔비디아 신용등급 경고·수출규제 재부각으로 반도체 밸류체인 약세가 이어질 것으로 봤으나, 11-27 美 반도체·AI 관련주가 예상 밖으로 큰 폭 반등하며 전망과 반대 방향으로 전부 뒤집혔다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 방향성 불분명 | 11-30~12-01 | 상승: 11-27 美 반도체·AI 관련주 반등에 코스피도 동반 +4.34% 올랐다 ([kr.investing.com](https://kr.investing.com/indices/kospi-historical-data))<br>하락: 한국은행이 11-26 기준금리를 0.25%p 올려 3.25%로 결정했고, 엔비디아 블랙웰 칩의 中 블랙리스트 데이터센터 유입 의혹(11-27, 블룸버그)으로 반도체 밸류체인 신뢰 우려가 재부각됐다 ([investing.com](https://www.investing.com/economic-calendar/south-korean-interest-rate-decision-473); [stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 Bloomberg 기사) | 금리 인상은 이미 시장 컨센서스와 일치해 선반영된 측면이 있다 ([investing.com](https://www.investing.com/economic-calendar/south-korean-interest-rate-decision-473)) | 낮음 — 상승·하락 근거가 팽팽함 |
| KOSDAQ | 방향성 불분명 | 11-30~12-01 | 상승: 11-27 美 반도체·AI 관련주 반등에 코스닥도 +8.13% 급등했다 ([kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data))<br>하락: 한국은행 기준금리 인상(3.25%)과 엔비디아 블랙웰 칩 블랙리스트 데이터센터 유입 의혹 재부각이 반도체 밸류체인 투자심리에 부담을 줄 수 있다 ([investing.com](https://www.investing.com/economic-calendar/south-korean-interest-rate-decision-473); [stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 Bloomberg 기사) | 코스닥은 이미 11-27 하루 +8.13% 급등해 과열에 따른 되돌림 가능성도 있다 ([kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data)) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 방향성 불분명 | 11-30~12-01 | 상승: BEA가 3분기 GDP 2차추정치를 연율 4.3%로 1차추정치보다 0.9%p 상향했고, 11-27 AI 관련주가 재차 강세를 보였다 ([bea.gov](https://www.bea.gov/news/2026/gdp-second-estimate-and-corporate-profits-3rd-quarter-2026))<br>하락: 10월 PCE 물가지수가 전년 대비 3.8%(근원 3.3%)로 가속해 연준의 추가 인플레이션 대응 필요성이 커질 수 있다 ([bea.gov](https://www.bea.gov/news/2026/personal-income-and-outlays-october-2026)) | 성장(GDP 상향)과 물가(PCE 가속)가 동시에 나타나 어느 한쪽으로 해석이 쏠리기 어렵다 (같은 출처) | 낮음 — 상승·하락 근거가 팽팽함 |
| NASDAQ | 하락 우세 | 11-30~12-01 | 1. 블룸버그는 엔비디아 블랙웰 칩이 中 블랙리스트 상하이 데이터센터에서 발견돼 현지 대출 담보로 쓰였다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 Bloomberg(TipRanks 재인용) 기사, 11-27)<br>2. WSJ는 이를 두고 수출통제 허점에 대한 의회 조사가 필요하다는 의견을 냈다 (같은 출처, 11-27) | BEA의 3분기 GDP 2차추정치 상향(4.3%)은 경기 펀더멘털에 긍정적이고, 11-27 반도체·AI 관련주가 일제히 반등했다 ([bea.gov](https://www.bea.gov/news/2026/gdp-second-estimate-and-corporate-profits-3rd-quarter-2026)) | 보통 — 독립적 하락 근거 2개(블랙웰 칩 블랙리스트 데이터센터 유입 의혹, 의회 조사 변수)가 있으나 GDP 상향·반도체주 반등이 반대 요인으로 있음 |
| 애플 (AAPL) | 상승 우세 | 11-30~12-01 | 1. Barron's는 애플 주가가 단순 "AI 회피처"를 넘어 전방위적 강세 종목이라고 평가했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 Barron's 기사, 11-27) | OpenAI가 애플을 상대로 영업비밀 침해·협력업체 압박 혐의로 반소를 제기했다고 로이터·FT가 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 Reuters(FT 인용) 기사, 11-27) | 낮음 — 근거가 1개뿐임 |
| 마이크로소프트 (MSFT) | 방향성 불분명 | 11-30~12-01 | 상승: 구글이 AI 에이전트의 Gmail·Drive·Calendar 접근에 요금을 도입했다는 보도에 마이크로소프트도 유사한 수익원을 도입할 수 있다는 분석이 나왔다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Business Insider 기사, 11-25)<br>하락: 로이터에 따르면 사상 최악 수준의 24시간 장애를 '코드레드'로 선언한 여파가 아직 남아있다 (같은 출처 관련 Reuters·TipRanks 기사, 11-24~25) | 11-27 +0.60% 완만한 상승을 보여 고유 악재의 영향력이 제한적일 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 엔비디아 (NVDA) | 하락 우세 | 11-30~12-01 | 1. 블룸버그는 엔비디아 블랙웰 칩이 中 블랙리스트 상하이 데이터센터에서 발견돼 현지 대출 담보로 쓰였다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 Bloomberg(TipRanks 재인용) 기사, 11-27)<br>2. WSJ는 이를 두고 수출통제 허점에 대한 의회 조사가 필요하다는 의견을 냈고, CNBC는 황 CEO가 의회 청문회에 출석할 예정이라고 보도했다 (같은 출처, 11-27) | Freedom Capital Markets의 Paul Meeks는 CNBC에 현 가격에서도 엔비디아에 여전히 강세 입장이라고 밝혔다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 CNBC 기사, 11-27) | 보통 — 독립적 하락 근거 2개(블랙웰 칩 블랙리스트 데이터센터 유입 의혹, 의회 조사·청문회 변수)가 있으나 애널리스트의 강세 의견이 반대 요인으로 있음 |
| AMD | 방향성 불분명 | 11-30~12-01 | 상승: 11-27 반도체·AI 관련주 반등에 AMD도 +4.56% 올랐다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) 관련 Invezz 기사, 11-27)<br>하락: Erste Group이 AMD 투자의견을 하향했다(업종 평균을 크게 웃도는 밸류에이션이 이유) (같은 출처 관련 TheFly 기사, 11-27) | 다른 애널리스트들은 여전히 긍정적인 의견을 유지하고 있다는 분석도 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사, 11-25) | 낮음 — 상승·하락 근거가 팽팽함 |
| 알파벳 (GOOGL) | 방향성 불분명 | 11-30~12-01 | 상승: "엔비디아의 고통이 알파벳의 이득"이라는 시각이 이어지고 있고, Waymo 로보택시 사업 확장 소식도 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Schwab Network·Business Insider 기사, 11-24~27)<br>하락: Gemini 챗봇 관련 주주 집단소송이 제기됐고, 알파벳 등 대형 기술주의 부채 보험료(CDS)가 사상 최고치를 기록했다는 보도가 있다 (같은 출처 관련 TipRanks·Stock Analysis 기사, 11-25~26) | 알파벳은 11-27 +0.68%로 완만한 상승을 유지했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 테슬라 (TSLA) | 상승 우세 | 11-30~12-01 | 1. 독일 반독점 당국이 테슬라의 휴머노이드 로봇 부품업체 EMAG 인수 신고를 공개하며 11-27 주가가 올랐다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Invezz 기사, 11-27)<br>2. 스페이스X와의 합병 협상을 이끌 이사 5명이 지정되며 약 3.5조달러 규모 합병 추진이 구체화되고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 FT(TheFly 재인용) 기사, 11-24~25) | 투자자 게리 블랙은 합병 조건(머스크의 의결권 70%+ 확보 가능성)에 따라 테슬라 주가가 100달러 아래로 떨어질 수 있다고 경고했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TipRanks 기사, 11-25~26) | 보통 — 독립적 상승 근거 2개(EMAG 인수 신고, 합병 이사진 지정)가 있으나 합병 조건에 따른 주가 하락 경고가 반대 요인으로 있음 |
| 스페이스X (SPCX) | 상승 우세 | 11-30~12-01 | 1. 머스크가 美 모든 아동에게 매년 SpaceX 주식 1주를 추가로 증여하겠다고 밝혀 11-27 주가가 올랐다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 CNBC·Business Insider 기사, 11-27)<br>2. FCC가 SpaceX의 우주 데이터센터용 위성 최대 100만 기 배치를 승인했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters·Fox Business 기사, 11-25) | Starlink 핵심 임원(채드 기브스)이 퇴사했고, 연방 광대역 지원금 약 7억3,800만달러를 포기한다고 밝혀 운영 관련 잡음이 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Business Insider·TipRanks 기사, 11-26) | 보통 — 독립적 상승 근거 2개(주식 증여 발표, FCC 위성 승인)가 있으나 핵심 임원 이탈·보조금 포기가 반대 요인으로 있음 |
| 삼성전자 | 방향성 불분명 | 11-30~12-01 | 상승: kr.investing.com 뉴스 헤드라인에 따르면 11-27 코스피 급등 속에 삼성전자가 4%대 급등했다 ([kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-news), 11-27)<br>하락: 한국은행의 기준금리 인상(3.25%)과 엔비디아 블랙웰 칩 블랙리스트 데이터센터 유입 의혹 재부각이 반도체 밸류체인 투자심리에 부담을 줄 수 있다 ([investing.com](https://www.investing.com/economic-calendar/south-korean-interest-rate-decision-473); [stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 Bloomberg 기사, 11-27) | 삼성전자는 11월 중순 한 자릿수대 급락(11-25 −9.87%)을 겪은 뒤 회복 중이라 되돌림 가능성도 있다 ([kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data)) | 낮음 — 상승·하락 근거가 팽팽함 |
| SK하이닉스 | 방향성 불분명 | 11-30~12-01 | 상승: kr.investing.com 뉴스 헤드라인에 따르면 11-27 코스피 급등 속에 SK하이닉스가 5%대 급등했다 ([kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-news), 11-27)<br>하락: 한국은행의 기준금리 인상(3.25%)과 엔비디아 블랙웰 칩 블랙리스트 데이터센터 유입 의혹 재부각이 반도체 밸류체인 투자심리에 부담을 줄 수 있다 ([investing.com](https://www.investing.com/economic-calendar/south-korean-interest-rate-decision-473); [stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 Bloomberg 기사, 11-27) | SK하이닉스도 11월 중순 두 자릿수대 급락(11-25 −11.05%)을 겪은 뒤 회복 중이라 되돌림 가능성도 있다 ([kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data)) | 낮음 — 상승·하락 근거가 팽팽함 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
