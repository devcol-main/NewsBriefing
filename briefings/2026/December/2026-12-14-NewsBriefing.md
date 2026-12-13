# 📈 2026-12-14 (월) 아침 브리핑

> 생성 07:41 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(12-11, 금) 국내 증시는 美 AI 데이터센터 업체 엔스케일(Nscale)의 자금조달 지연 소식과 연준의 매파적 발언이 겹치며 장 초반 매도 사이드카가 발동, 코스피 -5.36%(5,064.32)·코스닥 -3.53%(707.88)로 급락 마감했다. 같은 날 美 증시는 반도체주 저가매수 복귀 속 S&P500 +0.28%(7,066.17)·나스닥 +1.09%(23,587.96)로 반등했다.
- 관심 종목은 AMD(+3.15%)·스페이스X(+3.98%, 애리조나 슈퍼컴퓨팅 캠퍼스 승인)·테슬라(+0.37%)는 올랐으나, 삼성전자(-5.89%)·SK하이닉스(-8.12%)는 코스피 급락 속 외국인 매도가 집중되며 동반 급락했고, 애플(-0.81%)·알파벳(-1.15%)·마이크로소프트(-0.38%)도 내렸다.
- 12-12·13 주말 휴장으로 지수는 12-11 종가 그대로이며, 오늘(12-14)로 확인된 주요 지표·실적·휴장 일정은 없다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,064.32 | -5.36% | 12-11 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 707.88 | -3.53% | 12-11 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 7,066.17 | +0.28% | 12-11 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 23,587.96 | +1.09% | 12-11 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(12-14)·전 거래일(12-11) 정상 개장이다(12월 중 한국·美 모두 12-25만 휴장, 美는 12-24 조기폐장 추가, [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/)·[investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), 12-14 조회). 12-12·13은 주말로 양 시장 모두 휴장돼 가격 변동이 없다. KOSPI 12-11 종가·등락률은 [tradingeconomics.com](https://tradingeconomics.com/south-korea/stock-market)으로 교차 확인했고 완전히 일치한다(5,064.32·-5.36%). 등락률은 전 거래일(12-10) 종가(KOSPI 5,351.09·KOSDAQ 733.78, 각 history 페이지; S&P500 7,046.57·NASDAQ 23,334.34, [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) 등)와 위 12-11 종가를 `python3 -c`로 직접 계산.</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 105.51 | -0.15% | 12-11 (ET) | [investing.com](https://www.investing.com/indices/usdollar-historical-data) |
| USD/JPY | 161.20 | +0.00% | 12-11 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-11?from=USD&to=JPY,KRW) |
| USD/KRW | 1,325.50 | +0.25% | 12-11 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-11?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 822.26 | +0.24% | 12-11 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-11?from=JPY&to=KRW) |

<sub>등락은 전 거래일(12-10) 값(DXY 105.67, [investing.com](https://www.investing.com/indices/usdollar-historical-data); USD/JPY 161.20·USD/KRW 1,322.24, [Frankfurter 12-10](https://api.frankfurter.dev/v1/2026-12-10?from=USD&to=JPY,KRW); JPY/KRW 820.26, [JPY 기준](https://api.frankfurter.dev/v1/2026-12-10?from=JPY&to=KRW))과 비교해 `python3 -c`로 계산. USD/JPY는 12-10·12-11 ECB 기준환율이 161.20으로 동일해 등락 0.00%다. ECB 기준환율은 주말에 갱신되지 않아 12-12·13 값도 12-11과 동일하다.</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플($4.92T) · 2. 알파벳($3.31T) · 3. 마이크로소프트($3.27T) ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/))

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $338.65 | -0.81% | 12-11 종가 | 뱅크오브아메리카(BofA)가 12-11 애플을 침체 리스크에 노출된 취약 방어주로 꼽았다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 알파벳 (GOOGL) | $268.85 | -1.15% | 12-11 종가 | AI 검색광고 수익화 우려로 하락했다 (Invezz) | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 마이크로소프트 (MSFT) | $439.91 | -0.38% | 12-11 종가 | 이번 주 두 번째 보안 결함(IIS)이 공개돼 긴급 패치가 나왔다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| AMD | $420.28 | +3.15% | 12-11 종가 | 반도체주 전반이 저가매수세로 반등하는 흐름에 동참했다 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 테슬라 (TSLA) | $349.17 | +0.37% | 12-11 종가 | 독일 작센안할트주 정부가 테슬라의 투자를 검토 중이라고 밝혔다 (Reuters) | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $144.76 | +3.98% | 12-11 종가 | 애리조나주 500억달러 규모 '콜로서스3' 슈퍼컴퓨팅 캠퍼스 부지 승인이 이어졌다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 175,900원 | -5.89% | 12-11 종가 | 코스피 급락 속 외국인 매도가 반도체 대형주에 집중됐다 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,165,000원 | -8.12% | 12-11 종가 | 같은 흐름 속 급락했고, 자사주매입 프로그램 조기 종료 전망도 나왔다 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>등락률은 전 거래일(12-10) 종가(애플 $341.43·알파벳 $271.98·마이크로소프트 $441.60·AMD $407.45·테슬라 $347.87·스페이스X $139.22, 각 stockanalysis.com history 페이지; 삼성전자 186,900원·SK하이닉스 1,268,000원, kr.investing.com historical-data 페이지)와 12-11 종가를 `python3 -c`로 직접 계산. 나스닥 Top3 순위는 조회 시각(stockanalysis.com) 기준이며 종가 기준일 표기는 페이지에 없음. 알파벳·마이크로소프트는 watchlist 3번과 Top3에 중복돼 한 번만 표기. 애플 메모의 출처는 [stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 MarketWatch 기사(12-11), 알파벳은 [stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Invezz 기사(12-11), 마이크로소프트는 [stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Reuters·VentureBeat 기사(12-10~11), AMD는 [stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사(12-11), 테슬라는 [stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Reuters 기사(12-11), 스페이스X는 [stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters·Barron's 기사(12-10~11), 삼성전자·SK하이닉스는 [mt.co.kr](https://www.mt.co.kr/article/2026121115435141074)(12-11 15:51)·[서울신문](https://www.seoul.co.kr/news/economy/securities/2026/12/11/20261211500209)(12-11 16:07).</sub>

## 4. 주요 뉴스 (최대 5건)
1. **코스피, 엔스케일(Nscale) 자금조달 지연·연준 매파 발언 겹쳐 매도사이드카 발동 후 5.36% 급락** — 美 AI 데이터센터 업체 엔스케일이 자금조달 지연으로 웨스트버지니아 공사를 일시 중단했다는 소식과 美 추가 긴축 우려가 겹치며 코스피 선물이 장 초반 5% 넘게 빠져 매도 사이드카가 발동됐고, 코스피는 286.77포인트(5.36%) 내린 5,064.32로 마감했다. 외국인이 2조6,918억원을 순매도했고, 삼성전자(-5.89%)·SK하이닉스(-8.12%)가 가장 크게 내렸다. ([mt.co.kr](https://www.mt.co.kr/article/2026121115435141074), 12-11 15:51)
2. **美 반도체주 저가매수 복귀, 나스닥 +1.09%·S&P500 +0.28% 반등 — 월러 연준이사 "1월 인상 확률 70%→75%, 매우 매파적"** — 반도체주가 전날 급락분을 되돌리며 반등을 주도했고, 월러 연준이사는 내년 1월 FOMC의 추가 금리 인상 가능성이 "약 70%에서 이제는 약 75%로" 높아졌다며 연준의 신호가 "매우 매파적"이라고 평가했다. ([Yahoo Finance](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-11-dow-sp-500-nasdaq-091820304.html), 12-11)
3. **마이크로소프트, 이번 주 두 번째 보안 결함(IIS) 공개 — 긴급 패치, 中 AI 접근 조사까지 겹쳐** — IIS(인터넷 정보 서비스)의 치명적 결함(CVE-2026-105519)이 공개돼 공격이 이미 이뤄지고 있다는 이유로 정기 일정보다 앞서 긴급 패치를 배포했으며, 이는 이번 주 두 번째로 공개된 결함이다. 美 당국이 AWS·마이크로소프트의 中 AI 접근 역할을 조사하고 있다는 보도도 나왔다. ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Reuters·VentureBeat 기사, 12-10~11)
4. **스페이스X, 애리조나서 500억달러 규모 '콜로서스3' 슈퍼컴퓨팅 캠퍼스 부지 승인** — 애리조나주 코치스 카운티 위원회가 7대2로 스페이스X의 약 500억달러 규모 데이터센터 '콜로서스3' 부지 사용을 승인했다. Barron's는 스페이스X가 AI 밸류체인 매도세 속 "안전처" 역할을 하고 있다고 평가했다. ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters·Barron's 기사, 12-10~11)
5. **알파벳, AI 검색광고 수익화 우려로 하락 — 웨이모 로보택시 확장 탄력상실 우려 겹쳐** — Invezz는 12-11 알파벳 주가가 AI가 검색 광고 사업을 어떻게 교란할지에 대한 우려 속에 하락했다고 전했다. WSJ는 자회사 웨이모의 로보택시 확장이 전국 고속도로 서비스 중단·연방 조사 등으로 탄력을 잃고 있다고 보도한 바 있다. ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Invezz·WSJ 기사, 12-11)

## 5. 오늘 일정
- 美 11월 PPI(생산자물가지수)는 12-15(화) 22:30 KST 발표 예정으로 오늘(12-14)은 아니다 ([bls.gov](https://www.bls.gov/news.release/ppi.nr0.htm))
- 애플·알파벳·마이크로소프트·AMD·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-14)
- 국내·美 증시 휴장 없음(오늘) ([kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/)·[investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), 12-14 조회)
- 특이 일정 없음

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-12-10](2026-12-10-NewsBriefing.md))의 전망(기간 12-10~12-11, 12건)을 12-10→12-11 종가로 점검한 결과(값은 위 2·2-1·3번 참고) 적중 4건(S&P500 +0.28%는 "방향성 불분명"의 ±0.5% 밴드 안에 들어 적중, 마이크로소프트 -0.38%는 "하락 우세"와 일치, AMD +3.15%·스페이스X +3.98%는 "상승 우세"와 일치), 빗나감 8건(KOSPI -5.36%·KOSDAQ -3.53%·나스닥 +1.09%·알파벳 -1.15%·삼성전자 -5.89%·SK하이닉스 -8.12%는 모두 "방향성 불분명"의 ±0.5% 밴드를 크게 벗어났고, 애플 -0.81%는 "상승 우세" 예측과 반대 방향으로, 테슬라 +0.37%는 "하락 우세" 예측과 반대 방향으로 나타났다), 판단 보류 0건. 12-10 아침 전망 시점에는 전날 FOMC 결과가 큰 충격 없이 소화됐다는 점을 근거로 지수·반도체 관련 종목 다수를 방향성 불분명으로 봤으나, 실제로는 美 AI 데이터센터 업체 엔스케일(Nscale)의 자금조달 지연 소식과 연준 월러 이사의 매파적 발언(1월 추가 인상 가능성 약 70%→75%)이 겹치며 국내 증시가 매도 사이드카 발동과 함께 5%대 급락하는 등 예상 밴드를 크게 벗어나는 충격이 발생했다. 다만 美 반도체주는 전날 급락분을 저가매수세로 되돌리며 AMD·스페이스X는 상승 예측과 일치했고, 마이크로소프트는 반복된 보안 이슈 속 하락 예측대로 움직였다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 방향성 불분명 | 12-14~12-15 | 상승: 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털이 유지되고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566))<br>하락: 12-11 외국인이 코스피에서 2조6,918억원을 순매도하며 매도 사이드카가 발동됐고, 美 AI 데이터센터 자금조달 우려·연준의 매파적 발언이 겹쳤다 ([서울신문](https://www.seoul.co.kr/news/economy/securities/2026/12/11/20261211500209)) | 12-11(현지) 美 반도체주가 저가매수세로 반등해 국내 반도체 투자심리에도 긍정적으로 작용할 수 있다 ([Yahoo Finance](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-11-dow-sp-500-nasdaq-091820304.html)) | 낮음 — 상승·하락 근거가 팽팽함 |
| KOSDAQ | 방향성 불분명 | 12-14~12-15 | 상승: 12-11(현지) 美 반도체주가 저가매수세로 반등하는 신호가 있었다 ([Yahoo Finance](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-11-dow-sp-500-nasdaq-091820304.html))<br>하락: 12-11 코스닥에서도 외국인·기관이 동반 순매도하며 3.53% 급락했다 ([kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data)) | 번스타인은 메모리 반도체 가격이 6~12개월 내 정점을 찍을 것으로 전망해 반도체 비중이 큰 코스닥에 부담이 될 수 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2202239)) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 방향성 불분명 | 12-14~12-15 | 상승: 12-11(현지) 반도체주가 저가매수세로 반등하며 S&P500도 +0.28% 올랐다 ([Yahoo Finance](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-11-dow-sp-500-nasdaq-091820304.html))<br>하락: 월러 연준이사는 12-11 내년 1월 FOMC 추가 금리 인상 가능성이 약 70%에서 75%로 올랐다며 "매우 매파적 신호"라고 평가했다 (같은 출처) | 같은 날 브렌트유가 약 6% 급락해 인플레이션·비용 부담을 낮출 수 있다는 기대가 나왔다 (같은 출처) | 낮음 — 상승·하락 근거가 팽팽함 |
| NASDAQ | 방향성 불분명 | 12-14~12-15 | 상승: 반도체주 반등에 힘입어 나스닥은 +1.09%(23,587.96) 올랐다 ([Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/))<br>하락: 마이크로소프트(-0.38%)·알파벳(-1.15%)·애플(-0.81%) 등 대형 기술주 다수가 내렸고, 연준의 매파적 발언도 고밸류에이션 성장주에 부담이다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Reuters·VentureBeat 기사, 12-10~11; [Yahoo Finance](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-11-dow-sp-500-nasdaq-091820304.html)) | 12-10 애리조나 카운티가 스페이스X의 500억달러 규모 '콜로서스3' 슈퍼컴퓨팅 캠퍼스를 승인하는 등 AI 인프라 투자가 이어지고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters 기사, 12-10) | 낮음 — 상승·하락 근거가 팽팽함 |
| 애플 (AAPL) | 방향성 불분명 | 12-14~12-15 | 상승: UBS는 11월 글로벌 App Store 매출이 전년比 약 7% 성장했다고 12-08 분석했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 TheFly 기사, 12-08)<br>하락: 뱅크오브아메리카(BofA)는 12-11 월마트·애플·코스트코 등 방어주로 분류되던 종목도 침체 리스크에 노출돼 있다며 애플을 취약 종목으로 꼽았다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 MarketWatch 기사, 12-11) | 애플은 최근 1주(12-04~11) 관심 종목 중 하락폭이 상대적으로 작아(-2.09%) 업종 전반 매도세의 영향이 제한적이었다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 알파벳 (GOOGL) | 하락 우세 | 12-14~12-15 | 1. 12-11 알파벳 주가는 AI 검색광고 수익화 우려로 하락했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Invezz 기사, 12-11)<br>2. WSJ는 자회사 웨이모의 로보택시 확장이 전국 고속도로 서비스 중단·연방 조사 등으로 탄력을 잃고 있다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 WSJ 기사, 12-06) | 구글이 12-10 유튜브 광고에서 직접 구매(UCP 체크아웃)를 지원하도록 확장해 신규 수익원을 넓혔다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 TechCrunch·TheFly 기사, 12-10) | 보통 — 독립적 하락 근거 2개(AI 검색광고 수익화 우려, 웨이모 로보택시 확장 탄력 상실)가 있으나 유튜브 신규 수익원 확보가 반대 요인으로 있음 |
| 마이크로소프트 (MSFT) | 하락 우세 | 12-14~12-15 | 1. 이번 주 두 번째 보안 결함(IIS, CVE-2026-105519)이 공개돼 12-10 긴급 패치를 냈고, Power BI 리포트 서버 제로데이 공격 의혹도 겹쳤다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Reuters·VentureBeat 기사, 12-10~11)<br>2. 美 당국이 AWS·마이크로소프트의 中 AI 접근 역할을 조사하고 있다는 보도가 12-10 나왔다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TheFly 기사, 12-10) | TipRanks는 12-11 최근 하락한 마이크로소프트 주가를 매수 기회로 평가했다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks 기사, 12-11) | 보통 — 독립적 하락 근거 2개(반복된 보안 사고, 中 AI 접근 역할 조사)가 있으나 TipRanks의 매수 기회 평가가 반대 요인으로 있음 |
| AMD | 상승 우세 | 12-14~12-15 | 1. 12-11(현지) 반도체주 전반이 반등하는 가운데 AMD도 프리마켓에서 올라 +3.15% 마감했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사, 12-11)<br>2. 캐시 우드의 ARK Invest가 12-08~09 AMD를 매수하고 엔비디아 주식을 매도하는 수급 로테이션을 보였다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사, 12-09) | 올해 약 110% 오른 AMD가 엔비디아보다 고평가됐다는 논쟁이 여전히 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사, 12-07) | 보통 — 독립적 상승 근거 2개(반도체주 반등 동참, ARK의 매수 로테이션)가 있으나 고밸류에이션 논쟁이 반대 요인으로 있음 |
| 테슬라 (TSLA) | 상승 우세 | 12-14~12-15 | 1. 로이터에 따르면 독일 작센안할트주 정부는 12-11 테슬라의 투자를 검토 중이라고 밝혔고, 독일 연방정부는 EU의 테슬라 자율주행(FSD) 기술 승인이 "가까운 날" 나올 것으로 기대한다고 12-09 밝혔다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Reuters 기사, 12-09~11)<br>2. 테슬라는 12-10 매튜스와의 건식 배터리 전극 관련 소송을 합의해 법적 리스크 하나를 해소했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TheFly 기사, 12-10) | TipRanks는 12-11 테슬라 주가에 AI·로봇 사업에 대한 낙관론이 과도하게 반영돼 있다고 평가했고, 12월 들어 이미 약 16% 내렸다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TipRanks 기사, 12-11) | 보통 — 독립적 상승 근거 2개(독일 투자 검토·FSD 승인 기대, 배터리 소송 합의)가 있으나 밸류에이션 우려·누적 하락폭이 반대 요인으로 있음 |
| 스페이스X (SPCX) | 방향성 불분명 | 12-14~12-15 | 상승: Barron's는 12-11 스페이스X가 AI 밸류체인 매도세 속 "안전처" 역할을 하고 있다고 평가했고, 애리조나주 500억달러 규모 슈퍼컴퓨팅 캠퍼스가 12-10 승인됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Barron's·Reuters 기사, 12-10~11)<br>하락: BNP파리바는 12-09 하락 전망으로 커버리지를 개시했다(목표 수치는 생략) ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Barron's·Invezz 기사, 12-09) | 12-09 마지막 180일 보호예수 해제로 최대 7억9,780만 주가 거래 가능해진 잔여 물량이 추가 매도 압력으로 남아있을 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/), 12-09) | 낮음 — 상승·하락 근거가 팽팽함 |
| 삼성전자 | 방향성 불분명 | 12-14~12-15 | 상승: 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털이 유지되고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566))<br>하락: 12-11 코스피 급락 속 외국인 매도가 반도체주에 집중됐고, 번스타인은 메모리 반도체 가격이 6~12개월 내 정점을 찍을 것으로 전망했다(수치 생략) ([mt.co.kr](https://www.mt.co.kr/article/2026121115435141074); [kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2202239)) | 12-11(현지) 美 반도체주가 저가매수세로 반등해 투자심리가 일부 개선될 수 있다 ([Yahoo Finance](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-11-dow-sp-500-nasdaq-091820304.html)) | 낮음 — 상승·하락 근거가 팽팽함 |
| SK하이닉스 | 하락 우세 | 12-14~12-15 | 1. 서울신문에 따르면 SK하이닉스의 자사주매입 프로그램이 이르면 다음 주 종료될 수 있다는 전망이 12-11 나왔다 ([서울신문](https://www.seoul.co.kr/news/economy/securities/2026/12/11/20261211500209))<br>2. 12-11 코스피 급락 속 외국인 매도가 반도체 대형주에 집중되며 SK하이닉스는 -8.12%로 동반 급락했다 (같은 출처; [mt.co.kr](https://www.mt.co.kr/article/2026121115435141074)) | 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털이 유지되고 있고, 12-11(현지) 美 반도체주도 저가매수세로 반등했다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566); [Yahoo Finance](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-11-dow-sp-500-nasdaq-091820304.html)) | 보통 — 독립적 하락 근거 2개(자사주매입 종료 가능성, 외국인 매도 집중)가 있으나 수출 펀더멘털·美 반도체주 반등이 반대 요인으로 있음 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
