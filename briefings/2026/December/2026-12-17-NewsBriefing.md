# 📈 2026-12-17 (목) 아침 브리핑

> 생성 07:55 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(12-16, 수) 국내 증시는 美 금리인상 우려로 장 초반 코스피가 2%대 급락했으나 저가매수세·기관 순매수(2,156억원)로 반전해 +0.59%(5,039.69)로 5,000선을 지킨 반면, 코스닥은 외국인·기관 동반 순매도 속 -1.08%(732.52)로 밀렸다. 같은 날 美 증시는 AMD(+9.30%) 등 반도체주 전반의 랠리에 힘입어 S&P500 +1.17%(6,974.08)·나스닥 +1.48%(23,448.50)로 상승 마감했다.
- 관심 종목은 AMD(+9.30%, 반도체주 전반 랠리)·알파벳(+1.31%, FTC와 아동 AI 관련 혐의 10억달러 합의)·삼성전자(+1.34%)·SK하이닉스(+1.82%, 반등장 주도주)는 올랐으나, 스페이스X(-1.37%)·테슬라(-0.72%, 밸류에이션 우려로 장 초반 상승분 반납)·애플(-0.34%)은 내렸고 마이크로소프트는 보합(+0.00%)이었다.
- 오늘(12-17)은 美 11월 수출입물가지수 발표가 22:30 KST 예정이며, 그 외 확인된 주요 실적·휴장 일정은 없다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,039.69 | +0.59% | 12-16 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 732.52 | -1.08% | 12-16 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 6,974.08 | +1.17% | 12-16 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 23,448.50 | +1.48% | 12-16 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(12-17)·전 거래일(12-16) 정상 개장이다(12월 중 한국·美 모두 12-25만 휴장, 美는 12-24 조기폐장 추가, [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/)·[investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), 12-17 조회). KOSPI 12-16 종가·등락률은 [tradingeconomics.com](https://tradingeconomics.com/south-korea/stock-market)으로 교차 확인했고 완전히 일치한다(5,039.69·+0.59%). 등락률은 전 거래일(12-15) 종가(KOSPI 5,010.04·KOSDAQ 740.52·S&P500 6,893.46·NASDAQ 23,106.43, 모두 [2026-12-16 일일 브리핑](2026-12-16-NewsBriefing.md)에서 이미 원문 출처와 함께 확인된 값)와 위 12-16 종가를 `python3 -c`로 직접 계산.</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 106.59 | +0.82% | 12-16 (ET) | [investing.com](https://www.investing.com/indices/usdollar-historical-data) |
| USD/JPY | 162.01 | -0.02% | 12-16 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-16?from=USD&to=JPY,KRW) |
| USD/KRW | 1,351.50 | +0.74% | 12-16 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-16?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 834.19 | +0.76% | 12-16 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-16?from=JPY&to=KRW) |

<sub>등락은 전 거래일(12-15) 값(USD/JPY 162.04·USD/KRW 1,341.55, [Frankfurter 12-15](https://api.frankfurter.dev/v1/2026-12-15?from=USD&to=JPY,KRW); JPY/KRW 827.90, [JPY 기준](https://api.frankfurter.dev/v1/2026-12-15?from=JPY&to=KRW))과 비교해 `python3 -c`로 계산. DXY 12-15 값은 오늘 [investing.com](https://www.investing.com/indices/usdollar-historical-data) 재조회 시 105.72(페이지 자체 등락 표기 -0.19%)로 나와, [2026-12-16 브리핑](2026-12-16-NewsBriefing.md)에 기록된 105.81과 소폭 차이가 있다(같은 페이지의 근접 24시간 시세 특성상 조회 시점에 따라 값이 바뀔 수 있음, 페이지 자체도 실시간성·정확성을 보장하지 않는다고 명시). 등락률은 오늘 재조회한 12-15·12-16 값(105.72→106.59)으로 일관되게 계산했다.</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플($4.75T) · 2. 알파벳($3.27T) · 3. 마이크로소프트($3.14T) ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/))

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $326.57 | -0.34% | 12-16 종가 | iOS 27.3부터 고급 Siri·Apple Intelligence 기능에 일일 사용량 제한이 도입된다는 보도가 나온 가운데 소폭 하락했다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 알파벳 (GOOGL) | $266.00 | +1.31% | 12-16 종가 | 구글이 美 FTC와 아동 대상 AI 관련 혐의를 10억달러에 합의했고, 엄선된 파트너 대상 사이버보안 전용 모델 'Gemini Titanium'도 공개했다 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 마이크로소프트 (MSFT) | $422.29 | +0.00% | 12-16 종가 | AI 비서 Copilot의 주간 활성 사용자가 8,000만명을 넘어섰다는 보도 속에 보합 마감했다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| AMD | $454.45 | +9.30% | 12-16 종가 | 인텔·엔비디아·마이크론 등과 함께 반도체주 전반이 랠리를 펼쳤고, 애플·마이크론이 관련된 대형 메모리 칩 거래 보도도 뒷받침했다 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 테슬라 (TSLA) | $363.56 | -0.72% | 12-16 종가 | 캘리포니아에서 운전자 없는 자율주행 시험 허가를 신청했다는 소식에도 밸류에이션 우려가 더 크게 작용해 장 초반 상승분을 반납했다 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $147.21 | -1.37% | 12-16 종가 | 브로드컴과 자체 AI 칩을 공동 개발 중이라는 보도가 있었으나, 민주당 의원들의 정부계약 제약 법안 발의 움직임이 부담으로 작용했다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 174,000원 | +1.34% | 12-16 종가 | 코스피 반등 속 전기·전자 업종이 1%대 이상 오르며 동반 상승했다 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,176,000원 | +1.82% | 12-16 종가 | 삼성전기·SK스퀘어 등과 함께 코스피 반등을 이끈 상승 주도주로 꼽혔다 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>등락률은 전 거래일(12-15) 종가(애플 $327.68·알파벳 $262.57·마이크로소프트 $422.28·AMD $415.79·테슬라 $366.18·스페이스X $149.25·삼성전자 171,700원·SK하이닉스 1,155,000원, 모두 [2026-12-16 일일 브리핑](2026-12-16-NewsBriefing.md)에서 이미 원문 출처와 함께 확인된 값)와 위 12-16 종가를 `python3 -c`로 직접 계산. 나스닥 Top3 순위는 조회 시각(stockanalysis.com) 기준이며 종가 기준일 표기는 페이지에 없음. 알파벳·마이크로소프트는 watchlist 3번과 Top3에 중복돼 한 번만 표기. 애플 메모의 출처는 [stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 기사(12-16), 알파벳은 [stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 기사(12-16), 마이크로소프트는 [stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks(Bloomberg) 기사(12-16), AMD는 [stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사(12-16), 테슬라는 [stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Invezz·TechCrunch·TipRanks 기사(12-16), 스페이스X는 [stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters·CNBC 기사(12-16), 삼성전자·SK하이닉스는 [mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121615445458227)(12-16 15:44)·[mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121613282167107)(12-16).</sub>

## 4. 주요 뉴스 (최대 5건)
1. **코스피, 장중 2%대 급락 후 저가매수에 5,000선 지켜 +0.59%(5,039.69) — 코스닥은 -1.08%(732.52)로 엇갈려** — 美 금리인상 우려로 코스피는 장 초반 2.53% 내린 4,883.31까지 밀렸으나, 전날 급락 업종을 중심으로 저가매수세가 유입되며 낙폭을 줄이고 5,000선을 회복했다. 기관(2,156억원)·기타법인(9,423억원)이 순매수하며 지수를 떠받쳤고 외국인은 9,418억원을 순매도했다. 코스닥은 외국인·기관이 동반 순매도하며 1.08% 하락했다. ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121615445458227), 12-16; [mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121613282167107), 12-16)
2. **美 반도체주 전반 랠리, AMD +9.30% — 전날 매도세 되돌림 속 인텔·엔비디아·마이크론 동반 상승** — 전날 급락한 미국 주가지수 선물이 반등하면서 엔비디아·AMD·마이크론·샌디스크 등 칩 관련주가 일제히 올랐고, 인텔·AMD는 애플·마이크론이 관련된 대형 메모리 칩 거래 보도에도 힘입어 상승했다. ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사, 12-16)
3. **美 11월 근원 생산자물가지수(PPI), 예상치 웃돌아 금리인상 우려 재부각** — 美 11월 근원 PPI가 시장 예상치를 상회하면서 기준금리 추가 인상 우려가 커졌고, 이는 12-16 코스피 장 초반 급락의 배경 중 하나로 꼽혔다. ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121613282167107), 12-16)
4. **알파벳, 美 FTC와 아동 대상 AI 혐의 10억달러 합의 — 사이버보안 전용 모델도 공개** — 구글이 아동을 대상으로 한 AI 기능 관련 FTC 청구를 해결하기 위해 10억달러를 지불하기로 했고, 학부모·학교는 AI 기능을 끈 검색을 이용할 수 있게 된다. 같은 날 사이버보안 전용 프런티어 모델 'Gemini Titanium'을 엄선된 파트너에게 공개했다. ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 기사, 12-16)
5. **스페이스X, 브로드컴과 자체 AI 칩 공동개발 보도 — 의회에서는 정부계약 제약 법안 발의 움직임** — 로이터에 따르면 스페이스X가 브로드컴과 함께 자체 AI 칩을 개발 중이며 2028년까지 설계를 마치는 것을 목표로 하고 있다. 한편 민주당 하원의원들은 스페이스X의 정부 계약 확보 능력에 제약을 두는 법안을 추진하는 것으로 전해졌다. ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters·CNBC 기사, 12-16)

## 5. 오늘 일정
- 22:30 美 11월 수출입물가지수 발표 예정(현지 12-17 08:30 ET, 수입물가 컨센서스 -0.4% MoM·직전치 +1.1%(10월)) ([bls.gov](https://www.bls.gov/schedule/) · 컨센서스·직전치 [investing.com](https://www.investing.com/economic-calendar/import-price-index-153))
- 애플·알파벳·마이크로소프트·AMD·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-17)
- 국내·美 증시 휴장 없음(오늘) ([kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/)·[investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), 12-17 조회)
- 참고: 마이크론 2027 회계연도 1분기 실적은 한국시간 18일 새벽 발표 예정으로(관전포인트로 거론됨), 오늘(12-17)은 아니다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121615445458227), 12-16)

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-12-16](2026-12-16-NewsBriefing.md))의 전망(기간 12-16~12-17, 12건)은 기간 종료일(12-17, 오늘)의 종가가 아직 확정되지 않아(오늘 장 시작 전 작성) 점검할 수 없다. 그 이전 전망([2026-12-15](2026-12-15-NewsBriefing.md), 기간 12-15~12-16)을 12-15→12-16 종가로 점검한 결과(값은 위 2·2-1·3번 및 [2026-12-16 브리핑](2026-12-16-NewsBriefing.md) 참고), 적중 4건(애플 -0.34%·마이크로소프트 +0.00%는 "방향성 불분명"의 ±0.5% 밴드 안에 들어 적중, 알파벳 +1.31%는 "상승 우세"와 일치, AMD +9.30%는 "상승 우세"와 일치), 빗나감 8건(KOSPI +0.59%·KOSDAQ -1.08%·S&P500 +1.17%·나스닥 +1.48%는 모두 "방향성 불분명"의 ±0.5% 밴드를 벗어났고, 테슬라 -0.72%·스페이스X -1.37%는 "상승 우세" 예측과 반대 방향, 삼성전자 +1.34%·SK하이닉스 +1.82%는 "하락 우세" 예측과 반대 방향으로 나타났다), 판단 보류 0건이었다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 방향성 불분명 | 12-17~12-18 | 상승: 12-16(현지) 美 반도체주가 AMD +9.30% 등 전반적 랠리를 펼치며 나스닥·S&P500이 1%대 이상 올라, 국내 반도체 투자심리에도 긍정적으로 작용할 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사)<br>하락: 외국인은 12-16에도 코스피에서 9,418억원을 순매도하며 매도세를 이어갔다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121615445458227)) | 美 11월 근원 PPI가 예상치를 웃돌며 추가 긴축 우려가 재부각돼 투자심리에 부담이 될 수 있다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121613282167107)) | 낮음 — 상승·하락 근거가 팽팽함 |
| KOSDAQ | 방향성 불분명 | 12-17~12-18 | 상승: 12-16(현지) 美 반도체주 랠리가 반도체 비중이 큰 코스닥에도 긍정적인 투자심리로 이어질 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사)<br>하락: 12-16 코스닥은 외국인·기관이 동반 순매도하며 1.08% 하락했다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121613282167107)) | 11월 반도체 수출이 전년比 265% 급증(사상 최대)한 펀더멘털은 유지되고 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566)) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 방향성 불분명 | 12-17~12-18 | 상승: 12-16 반도체주 전반의 랠리(AMD +9.30%)에 힘입어 S&P500이 +1.17% 올랐다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사)<br>하락: 美 11월 근원 PPI가 예상치를 웃돌며 추가 긴축 우려가 재부각됐다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121613282167107)) | 월러 연준이사의 매파적 발언(1월 추가 인상 가능성 약 75%, 12-11)에도 추가 인상 여부가 향후 지표에 달려있다는 시카고 연은 굴스비 총재의 발언(12-11)이 있어 긴축 경로가 확정적이지는 않다 ([2026-12-13 브리핑](2026-12-13-NewsBriefing.md) 참고) | 낮음 — 상승·하락 근거가 팽팽함 |
| NASDAQ | 상승 우세 | 12-17~12-18 | 1. 12-16 반도체주 전반이 랠리를 펼치며 나스닥이 +1.48%(23,448.50) 상승했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사)<br>2. 마이크로소프트 Copilot의 주간 활성 사용자가 8,000만명을 넘어서는 등 대형 기술주의 AI 서비스 성장세가 이어지고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks(Bloomberg) 기사) | 美 11월 근원 PPI가 예상치를 웃돌며 추가 긴축 우려가 재부각돼 고밸류에이션 성장주에 부담이 될 수 있다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121613282167107)) | 보통 — 독립적 상승 근거 2개(반도체주 랠리, Copilot 성장)가 있으나 긴축 우려가 반대 요인으로 있음 |
| 애플 (AAPL) | 방향성 불분명 | 12-17~12-18 | 상승: 애플이 마이크론 등과 관련된 대형 메모리 칩 거래에 나섰다는 보도가 있어, 공급망 다변화·원가 부담 완화로 이어질 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사, 12-16)<br>하락: Bloomberg는 美 매장 269곳 중 온라인 주문 후 픽업이 가능한 곳이 3곳뿐이라고 보도해 비전 프로 수요 둔화 신호로 해석됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 Bloomberg 기사, 12-16) | iOS 27.3부터 고급 Siri·Apple Intelligence 기능에 일일 사용량 제한이 도입된다는 보도가 있어, 서비스 경험 제약이 우려로 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 기사, 12-16) | 낮음 — 상승·하락 근거가 팽팽함 |
| 알파벳 (GOOGL) | 상승 우세 | 12-17~12-18 | 1. 구글이 12-16 美 FTC와 아동 대상 AI 혐의를 10억달러에 합의하며 규제 불확실성 하나를 해소했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 기사, 12-16)<br>2. 같은 날 사이버보안 전용 프런티어 모델 'Gemini Titanium'을 공개하며 AI 경쟁력을 보였다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 기사, 12-16) | 뉴멕시코주 등 4개 주가 구글을 포함한 AI 기업들을 상대로 안전 문제 관련 소송을 제기했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 NYT 기사, 12-16) | 보통 — 독립적 상승 근거 2개(FTC 합의로 불확실성 해소, 신규 AI 모델 공개)가 있으나 주정부 소송이 반대 요인으로 있음 |
| 마이크로소프트 (MSFT) | 상승 우세 | 12-17~12-18 | 1. AI 비서 Copilot의 주간 활성 사용자가 8,000만명을 넘어섰다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks(Bloomberg) 기사, 12-16)<br>2. 쉐브론이 텍사스 데이터센터에 전력을 공급할 천연가스 발전소 건설 허가를 받아 MS 데이터센터 인프라가 진전됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Reuters 기사, 12-16) | Schwab Network는 AI 데이터센터 투자 흐름에서 MSFT 등의 움직임이 업계 전반의 시험대가 될 것이라고 짚어, 투자 지속 가능성에 대한 경계감이 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Schwab Network 기사, 12-16) | 보통 — 독립적 상승 근거 2개(Copilot 성장, 데이터센터 전력 인프라 진전)가 있으나 AI 투자 지속 가능성 경계감이 반대 요인으로 있음 |
| AMD | 방향성 불분명 | 12-17~12-18 | 상승: 12-16 인텔·엔비디아·마이크론 등과 함께 반도체주 전반이 랠리를 펼쳐 +9.30% 급등했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사)<br>하락: 올해 약 110% 오른 AMD가 엔비디아보다 고평가됐다는 논쟁이 여전히 남아있어, 하루 만의 급등 이후 되돌림 가능성을 배제할 수 없다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사, 12-07) | 애플·마이크론이 관련된 대형 메모리 칩 거래 보도가 반도체주 전반의 수요 기대를 뒷받침하고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사, 12-16) | 낮음 — 상승·하락 근거가 팽팽함 |
| 테슬라 (TSLA) | 방향성 불분명 | 12-17~12-18 | 상승: 12-16 캘리포니아에서 운전자 없는 공공도로 자율주행 시험 허가를 신청하며 로보택시 사업이 한 단계 진전됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TechCrunch·Reuters 기사)<br>하락: 로보택시 진전 소식에도 밸류에이션 우려가 더 크게 작용하며 12-16 장 초반 상승분을 반납하고 -0.72%로 마감했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Invezz 기사) | 찰리 멍거 전 버크셔 해서웨이 부회장이 테슬라의 잠재적 취약 요인을 지적했다는 보도도 12-16 나왔다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TipRanks 기사) | 낮음 — 상승·하락 근거가 팽팽함 |
| 스페이스X (SPCX) | 방향성 불분명 | 12-17~12-18 | 상승: 로이터에 따르면 스페이스X가 브로드컴과 함께 자체 AI 칩을 개발 중이며 2028년까지 설계를 마치는 것을 목표로 하고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters 기사, 12-16)<br>하락: 민주당 하원의원들이 스페이스X의 정부 계약 확보 능력을 제약하는 법안과, 우크라이나 스타링크 조사 완료 전까지 정부 자금·발사 허가를 동결하는 법안을 추진하는 것으로 전해졌다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 CNBC 기사, 12-16) | 텍사스 스타베이스 시험장에서 소규모 화재가 발생했으나 부상자는 없었고 스타십 기체·진행 중인 시험과는 무관하다고 밝혀, 16차 시험비행(12-20 목표) 일정에 미치는 영향은 제한적일 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters 기사, 12-16) | 낮음 — 상승·하락 근거가 팽팽함 |
| 삼성전자 | 상승 우세 | 12-17~12-18 | 1. 12-16 코스피 반등 속 전기·전자 업종이 1%대 이상 오르며 삼성전자도 +1.34%(174,000원)로 동반 상승했다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121613282167107))<br>2. 12-16(현지) 美 반도체주가 AMD +9.30% 등 전반적 랠리를 펼치며 글로벌 반도체 투자심리가 개선됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사) | 외국인은 12-16에도 코스피에서 9,418억원을 순매도하며 매도세를 이어갔고, 18일(한국시간) 발표되는 마이크론 실적 결과에 따라 반등 지속 여부의 변동성이 커질 수 있다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121615445458227)) | 보통 — 독립적 상승 근거 2개(업종 동반 상승, 美 반도체주 랠리)가 있으나 외국인 매도 지속·마이크론 실적 대기가 반대 요인으로 있음 |
| SK하이닉스 | 상승 우세 | 12-17~12-18 | 1. 12-16 삼성전기·SK스퀘어 등과 함께 코스피 반등을 이끈 상승 주도주로 꼽히며 +1.82%(1,176,000원)로 마감했다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121613282167107))<br>2. 12-16(현지) 美 반도체주가 전반적 랠리를 펼치며 글로벌 반도체 투자심리가 개선됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz·TipRanks 기사) | 자사주매입 프로그램이 마무리 단계에 접어들어 추가 수급 지지력이 약해질 수 있고, 18일(한국시간) 발표되는 마이크론 실적 결과에 따라 변동성이 커질 수 있다 ([mt.co.kr](https://www.mt.co.kr/stock/2026/12/16/2026121615445458227)) | 보통 — 독립적 상승 근거 2개(코스피 반등 주도, 美 반도체주 랠리)가 있으나 자사주매입 마무리·마이크론 실적 대기가 반대 요인으로 있음 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
