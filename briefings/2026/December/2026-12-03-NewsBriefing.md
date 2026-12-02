# 📈 2026-12-03 (목) 아침 브리핑

> 생성 07:49 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(12-02) 국내 증시는 외국인이 4거래일 연속 순매수(이날 9,540억원, 누적 약 6조582억원)하며 美 반도체주 훈풍(필라델피아 반도체지수 +4.71%)에 코스피가 5거래일 연속 올라 +1.22%(5,348.86, 14거래일 만에 5300선 회복)했고, 코스닥은 +0.07%(732.20)로 보합권 마감했다. 美 증시는 혼조 마감해 다우 +0.63%(51,257.32, 작년 5월 이후 최장 상승 흐름)·S&P500 −0.04%(7,401.26)·나스닥(종합) −0.45%(24,689.01)로, 통신·헬스케어·유틸리티가 강세인 반면 기술주는 약세였다.
- 관심 종목 중 SK하이닉스(+2.46%)·삼성전자(+1.19%)·스페이스X(+1.72%)·마이크로소프트(+0.23%, 분기배당 선언·Snowflake와 Azure 파트너십 확대)·테슬라(+0.03%)는 올랐고, 엔비디아(−3.16%, 젠슨 황 CEO가 선서 증언에서 AI칩의 中 유출을 인정했다는 보도)·알파벳(−2.78%, 조지아주 170억달러 데이터센터 투자 발표)·AMD(−1.28%)·애플(−0.07%)은 내렸다.
- 美 11월 ADP 민간고용은 7.6만 명(예상 8.0만 명, 직전 6.7만 명)으로 발표됐고, 엔비디아 젠슨 황 CEO의 상원 은행위원회 청문회가 오늘(12-03, 목) 열릴 것이라는 보도가 있으나 확정 공지·정확한 시각은 확인되지 않았다. 다음 美 고용보고서(11월분)는 12-04(금) 22:30 KST 발표다. 관심 종목 실적 발표나 국내·美 증시 휴장은 오늘로 확인되지 않았다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,348.86 | +1.22% | 12-02 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 732.20 | +0.07% | 12-02 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 7,401.26 | −0.04% | 12-02 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 24,689.01 | −0.45% | 12-02 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(12-03)·전 거래일(12-02)은 정상 개장이다(국내·美 모두 12-01~12-03 휴장 없음, [investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-03 조회). 등락률은 모두 12-01 종가(KOSPI 5,284.58·KOSDAQ 731.72, [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) 등; S&P500 7,404.20·NASDAQ 24,800.05, [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/))와 위 12-02 종가를 `python3 -c`로 직접 계산해 각 출처 히스토리 표의 표시 등락률과 일치함을 확인. S&P500은 [investing.com](https://www.investing.com/indices/us-spx-500-historical-data) 교차 확인 결과 7,401.46(−0.04%)으로 Yahoo Finance(7,401.26·−0.04%)와 소수점 수준 불일치가 있음(등락률은 Yahoo Finance 기준 계산). NASDAQ은 [investing.com](https://www.investing.com/indices/nasdaq-composite-historical-data) 교차 확인 결과 24,689.01(−0.45%)로 완전히 일치. 코스피는 [인포스탁데일리 기사](https://kr.investing.com/news/stock-market-news/article-2195933)(12-02 19:07) 기준 종가·등락률과 일치함을 확인.</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 104.83 | +0.11% | 12-02 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/) |
| USD/JPY | 161.36 | +0.93% | 12-02 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-02?from=USD&to=JPY,KRW) |
| USD/KRW | 1,327.39 | −0.00% | 12-02 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-02?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 822.64 | −0.93% | 12-02 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-02?from=JPY&to=KRW) |

<sub>등락은 12-01 값(DXY 104.72, [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/); USD/JPY 159.87·USD/KRW 1,327.45, [Frankfurter 12-01](https://api.frankfurter.dev/v1/2026-12-01?from=USD&to=JPY,KRW); JPY/KRW 830.33, [JPY 기준](https://api.frankfurter.dev/v1/2026-12-01?from=JPY&to=KRW))과 비교해 `python3 -c`로 계산. USD/KRW는 1,327.45→1,327.39로 거의 보합(−0.0045%)이라 "−0.00%"로 표기. DXY는 교차 확인한 [investing.com](https://www.investing.com/indices/usdollar-historical-data)에서 12-02 104.84(+0.11%)로 집계돼 Yahoo Finance(104.83·+0.11%)와 소수점 수준 불일치가 있을 뿐 등락률은 동일.</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플($5.10T) · 2. 알파벳($3.67T) · 3. 엔비디아($3.66T) ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/)) — 엔비디아가 12-02 급락하며 알파벳과 순위가 바뀜(12-01~12-02 브리핑까지는 애플·엔비디아·알파벳 순).

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $350.95 | −0.07% | 12-02 종가 | 英 대법원이 Optis와의 특허분쟁에서 5억200만달러 배상 명령을 뒤집어 승소했으나, 동시에 신형 아이폰 듀오의 화면·부품 부족 보도(블룸버그)도 있었다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 엔비디아 (NVDA) | $151.72 | −3.16% | 12-02 종가 | 젠슨 황 CEO가 선서 증언에서 AI칩이 中으로 유출됐다고 인정했다는 보도(NYT)가 나왔고, 워런·와이든 상원의원은 이를 숨기려 회계 관행을 바꿨는지 질의했다(CNBC) | [stockanalysis.com](https://stockanalysis.com/stocks/nvda/history/) |
| AMD | $457.75 | −1.28% | 12-02 종가 | HPE와 AI 인프라 배포 협력을 확대한다고 발표했으나, 美 기술주 전반 약세 속에 전날(+8.40%) 급등분의 일부를 반납했다 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 알파벳 (GOOGL) | $291.63 | −2.78% | 12-02 종가 | 조지아주에 170억달러 규모 신규 데이터센터 캠퍼스 투자 계획을 발표한 뒤 투자 부담 우려로 주가가 내렸다 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 마이크로소프트 (MSFT) | $476.54 | +0.23% | 12-02 종가 | 분기 배당금(주당 0.98달러)을 선언했고, 스노우플레이크와 Azure 파트너십을 다년간 확대하기로 했다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| 테슬라 (TSLA) | $424.59 | +0.03% | 12-02 종가 | 킴벌 머스크가 테슬라-스페이스X 합병을 옹호하는 발언을 했으나, 합병 조건 불확실성에 장전 하락이 겹치며 거의 보합 마감했다 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $139.87 | +1.72% | 12-02 종가 | 나스닥 하락 속에서도 AI 사업 확장과 엔비디아와의 신규 파트너십 소식(Invezz)에 상승했고, 캐시 우드의 ARK Invest가 비중을 늘렸다는 보도도 있었다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 195,500원 | +1.19% | 12-02 종가 | 외국인 4거래일 연속 순매수(이날 9,540억원)와 美 반도체주 강세 속에 올랐다 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,291,000원 | +2.46% | 12-02 종가 | 같은 배경 속 상승했다 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>개별 종목 등락률은 12-01 종가(애플 $351.19·엔비디아 $156.67·AMD $463.70·알파벳 $299.98·마이크로소프트 $475.46·테슬라 $424.46·스페이스X $137.50, 모두 [stockanalysis.com history](https://stockanalysis.com/stocks/aapl/history/) 등 각 종목 히스토리 페이지; 삼성전자 193,200원·SK하이닉스 1,260,000원, [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data))와 위 12-02 종가를 `python3 -c`로 직접 계산. 알파벳·삼성전자·SK하이닉스 등락률은 각 출처 페이지·기사([stockanalysis.com/googl](https://stockanalysis.com/stocks/googl/history/), [EBN(12-02 16:14, kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2195863))의 표시 등락률과 일치함을 확인. 엔비디아는 stockanalysis.com 페이지 자체 표기(−3.00%)가 조정종가(수정종가) 기준이라 종가(Close) 기준 직접 계산값(−3.16%)과 다르며, 본 표는 종가 기준 계산값을 썼다. 나스닥 Top3 순위는 조회 시각 기준이며 종가 기준일 표기는 페이지에 없음. 알파벳은 watchlist 3번과 중복돼 별도 행을 추가하지 않고 Top3 자리에서 한 번만 표기.</sub>

## 4. 주요 뉴스 (최대 5건)
1. **코스피, 외국인 4거래일 연속 순매수에 5거래일째 상승 — 14거래일 만에 5300선 회복** — 외국인이 12-02 9,540억원을 순매수해 11-27부터 누적 약 6조582억원을 순매수했고, 코스피는 64.28포인트(+1.22%) 오른 5,348.86으로 마감했다(장중 고점 5,461.10). 개인(8,448억원)·기관(9,951억원)은 순매도했다. 美 반도체·AI 투자심리 회복과 전날 美 필라델피아 반도체지수(+4.71%) 강세가 배경으로 꼽혔고, 상승폭은 젠슨 황 엔비디아 CEO의 상원 청문회를 앞둔 경계감·유가·美 국채금리 급등으로 제한됐다. ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2195863), 12-02 16:14; [kr.investing.com(인포스탁데일리)](https://kr.investing.com/news/stock-market-news/article-2195933), 12-02 19:07)
2. **美 3대 지수 혼조 마감 — 다우 상승 흐름 지속, 기술주는 약세** — 다우존스는 0.63% 오른 51,257.32로 마감해 작년 5월 이후 최장 상승 흐름을 이어갔으나, S&P500은 0.04%·나스닥 종합은 0.45% 내렸다. 통신·헬스케어·유틸리티 업종이 강세였고 기술·기초소재·소비자서비스 업종은 약세였다. 암젠(+3.38%)·맥도날드(+2.49%)가 다우 상승을 이끌었고, 엔비디아(−3.00%, 다우 기준 표시 등락률)가 다우 하위권이었다. ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-mixed-at-close-of-trade-dow-jones-industrial-average-up-063-5062652), 12-02 16:30 ET)
3. **엔비디아, 황 CEO 선서 증언서 AI칩 中 유출 인정 — 상원 청문회 앞두고 주가 3%대 하락** — 젠슨 황 CEO가 선서 후 증언에서 엔비디아 AI칩이 中으로 유출됐다고 인정했다고 NYT가 보도했고, 워런·와이든 상원의원은 이를 숨기려 회계 관행을 바꿨는지 질의했다고 CNBC가 전했다. 상원 은행위원회(위원장 팀 스콧)는 황 CEO와 하워드 러트닉 상무장관에게 12-03 공개 청문회 출석을 요청했다. ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 NYT·CNBC 기사, 12-02; [stockanalysis.com](https://stockanalysis.com/news/huang-agrees-to-testify-senate-banking/), 11-18)
4. **알파벳, 조지아에 170억달러 데이터센터 투자 발표 후 2%대 하락** — 구글이 조지아주 콜럼비아 카운티에 170억달러 규모 신규 데이터센터 캠퍼스를 짓겠다고 발표했으나(이번 달 두 번째), Invezz는 이 발표 이후 주가가 2% 내렸다고 전했다. 같은 날 구글 인프라 책임자는 AI칩 외부 판매가 자사 AI 경쟁력을 제약하지 않았다고 주장했다. ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Reuters·Invezz 기사, 12-02)
5. **美 11월 ADP 민간고용 7.6만 명, 예상(8.0만 명) 밑돌아** — ADP 전미고용보고서에 따르면 11월 민간부문 고용은 7.6만 명 늘어 시장 예상(8.0만 명)에 못 미쳤으나 직전월(6.7만 명)보다는 개선됐다. ([investing.com 경제캘린더](https://www.investing.com/economic-calendar/), 12-03 조회)

## 5. 오늘 일정
- 엔비디아 젠슨 황 CEO와 하워드 러트닉 상무장관의 상원 은행위원회 공개 청문회가 12-03(오늘)로 요청된 상태다. 상원 은행위원회(위원장 팀 스콧)가 날짜를 요청했을 뿐 확정 공지나 정확한 시각은 확인되지 않아 "확인 필요"다 ([stockanalysis.com](https://stockanalysis.com/news/huang-agrees-to-testify-senate-banking/), 11-18)
- 美 11월 ISM 서비스업(비제조업) PMI는 통상 매월 1~3번째 영업일에 발표되나, 오늘 발표 여부·정확한 시각의 공식 확인은 되지 않아 "확인 필요"다 ([ismworld.org](https://www.ismworld.org/) 로그인 페이지로 리다이렉트돼 원문 확인 불가)
- 다음 美 고용보고서(11월분, 비농업고용)는 12-04(금) 22:30 KST(8:30 ET) 발표다 ([bls.gov](https://www.bls.gov/schedule/), 12-03 조회)
- 한국 쪽 오늘로 확인된 주요 경제지표 발표 일정은 찾지 못해 "확인 필요"다 (investing.com·kr.investing.com 경제캘린더에 12-03 항목이 조회되지 않음, 12-03 조회)
- 애플·엔비디아·알파벳·AMD·마이크로소프트·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-03)
- 국내·美 증시 휴장 없음(오늘) ([investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-03 조회)

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-12-02](2026-12-02-NewsBriefing.md))의 전망(기간 12-02~12-03, 13건)을 12-01→12-02 종가로 점검한 결과(값은 위 2·2-1·3번 참고) 적중 6건(코스닥 +0.07%는 "방향성 불분명"의 ±0.5% 밴드 안에 들어 적중, 애플 −0.07%는 "하락 우세"와 일치, 테슬라 +0.03%·스페이스X +1.72%·삼성전자 +1.19%·SK하이닉스 +2.46%는 모두 "상승 우세"와 일치), 빗나감 7건(KOSPI +1.22%는 "방향성 불분명"의 ±0.5% 밴드를 벗어났고, S&P500 −0.04%·나스닥 −0.45%·엔비디아 −3.16%·AMD −1.28%는 모두 "상승 우세" 예측과 반대 방향으로 나타났으며, 알파벳 −2.78%는 "방향성 불분명"의 ±0.5% 밴드를 벗어났고, 마이크로소프트 +0.23%는 "하락 우세" 예측과 반대 방향으로 나타났다), 판단 보류 0건. 12-02 아침 전망 시점에는 반도체·AI 밸류체인의 추가 강세를 기대했으나, 엔비디아를 둘러싼 상원 청문회·회계 관행 의혹이 부각되고 알파벳의 대규모 데이터센터 투자 발표가 오히려 매도 요인으로 작용하는 등 예상 밖의 개별 변수가 겹치며 대형 기술주 다수에서 전망과 다른 방향으로 나타났다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 방향성 불분명 | 12-03~12-04 | 상승: 외국인이 12-02 9,540억원을 순매수하며 4거래일 연속 매수세를 이어갔고(누적 약 6조582억원), 전날 美 필라델피아 반도체지수가 4.71% 급등했다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2195863))<br>하락: 코스피가 11-25 저점 이후 5거래일 만에 13%대 반등한 데 따른 차익실현 압력으로 12-02 개인(8,448억원)·기관(9,951억원)이 동반 순매도했다 (같은 출처) | 젠슨 황 엔비디아 CEO의 상원 청문회를 앞둔 경계감이 美 반도체주 변동성을 키울 수 있다 ([kr.investing.com(인포스탁데일리)](https://kr.investing.com/news/stock-market-news/article-2195933)) | 낮음 — 상승·하락 근거가 팽팽함 |
| KOSDAQ | 방향성 불분명 | 12-03~12-04 | 상승: 외국인이 코스닥에서도 12-02 1,784억원을 순매수했다 ([kr.investing.com(인포스탁데일리)](https://kr.investing.com/news/stock-market-news/article-2195933))<br>하락: 코스닥에서도 개인(341억원)·기관(1,403억원)이 동반 순매도했다 (같은 출처) | 코스닥은 12-02 이미 +0.07% 보합권으로 코스피 대비 상승 동력이 약했다 ([kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data)) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 방향성 불분명 | 12-03~12-04 | 상승: 다우존스가 12-02 +0.63% 오르며 작년 5월 이후 최장 상승 흐름을 이어갔고, 통신·헬스케어·유틸리티 업종으로 자금 로테이션이 나타났다 ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-mixed-at-close-of-trade-dow-jones-industrial-average-up-063-5062652))<br>하락: 기술 업종이 12-02 약세(엔비디아 등 대형 기술주 부진)를 보였고, 엔비디아를 둘러싼 상원 청문회·회계 관행 의혹이 오늘 더 부각될 수 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 NYT·CNBC 기사) | 美 11월 ADP 민간고용(7.6만 명)이 예상(8.0만 명)을 밑돌아 성장 둔화 신호로 해석될 여지가 있다 ([investing.com 경제캘린더](https://www.investing.com/economic-calendar/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| NASDAQ | 하락 우세 | 12-03~12-04 | 1. 젠슨 황 CEO가 선서 증언에서 AI칩의 中 유출을 인정했다고 NYT가 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 NYT 기사, 12-02)<br>2. 워런·와이든 상원의원이 엔비디아가 의심스러운 칩 판매를 숨기려 회계 관행을 바꿨는지 질의했다고 CNBC가 전했다 (같은 출처, 12-02) | 美 Dow지수는 12-02 +0.63% 오르며 통신·헬스케어 중심 로테이션이 지수 전반의 하방을 일부 상쇄할 수 있다 ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-mixed-at-close-of-trade-dow-jones-industrial-average-up-063-5062652)) | 보통 — 독립적 하락 근거 2개(황 CEO의 中 유출 인정, 회계 관행 의혹)가 있으나 Dow의 로테이션 흐름이 반대 요인으로 있음 |
| 애플 (AAPL) | 방향성 불분명 | 12-03~12-04 | 상승: 英 대법원이 Optis와의 특허분쟁에서 5억200만달러 배상 명령을 뒤집어 애플이 승소했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 Reuters 기사, 12-02)<br>하락: 신형 아이폰 듀오의 화면·부품 부족 보도(블룸버그)가 있었다 (같은 출처) | 애플은 12-02 −0.07%로 거의 보합을 유지했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 엔비디아 (NVDA) | 하락 우세 | 12-03~12-04 | 1. 젠슨 황 CEO가 선서 증언에서 AI칩의 中 유출을 인정했다고 NYT가 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 NYT 기사, 12-02)<br>2. 워런·와이든 상원의원이 회계 관행 의혹을 제기했고, 상원 은행위원회는 황 CEO·러트닉 상무장관에게 오늘(12-03) 공개 청문회 출석을 요청했다 (같은 출처; [stockanalysis.com](https://stockanalysis.com/news/huang-agrees-to-testify-senate-banking/)) | CFO는 AI 수요 둔화 징후가 없다고 밝혔고(PYMNTS), Franklin Templeton은 엔비디아 칩 수요가 여전히 강하다고 평가했다(Bloomberg) ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 기사, 12-02) | 보통 — 독립적 하락 근거 2개(中 유출 인정, 회계 관행 의혹·청문회)가 있으나 CFO·Franklin Templeton의 수요 강세 평가가 반대 요인으로 있음 |
| AMD | 방향성 불분명 | 12-03~12-04 | 상승: HPE와 AI 인프라 배포 협력을 확대한다고 12-02 발표했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TheFly 기사, 12-02)<br>하락: 12-02 美 기술 업종 전반이 약세를 보인 가운데 AMD도 전날(+8.40%) 급등분의 일부를 반납해 −1.28%로 마감했다 ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-mixed-at-close-of-trade-dow-jones-industrial-average-up-063-5062652); [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/)) | AMD는 HPE 협력 발표에도 당일 하락해 호재가 주가에 즉시 반영되지 않았다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 알파벳 (GOOGL) | 하락 우세 | 12-03~12-04 | 1. 조지아주에 170억달러 규모 신규 데이터센터 캠퍼스 투자를 12-02 발표한 뒤 투자 부담 우려로 주가가 2% 내렸다고 Invezz가 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Invezz 기사, 12-02)<br>2. WSJ는 구글의 AI 교육 확대에 대한 반발이 확산되고 있다고 보도했다 (같은 출처, 12-02) | 구글 인프라 책임자는 AI칩 외부 판매가 자사 AI 경쟁력을 제약하지 않았다고 주장했고, 메타가 구글이 지원하는 Crux AI로부터 AI칩을 임대하는 대규모 계약에 근접했다는 보도(Bloomberg)도 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Reuters·TheFly 기사, 12-02) | 보통 — 독립적 하락 근거 2개(데이터센터 투자 부담 우려, AI 교육 확대 반발 확산)가 있으나 인프라 책임자 발언·메타와의 임대 계약 근접 보도가 반대 요인으로 있음 |
| 마이크로소프트 (MSFT) | 상승 우세 | 12-03~12-04 | 1. 분기 배당금(주당 0.98달러)을 12-02 선언했다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 PR Newswire 기사, 12-02)<br>2. 스노우플레이크와 Azure 파트너십을 다년간 확대하기로 했다고 발표했다 (같은 출처 관련 Reuters·TheFly 기사, 12-02) | Outlook·Teams 장애로 매출 손실이 약 5억달러에 이를 것으로 전망돼 내부적으로 "코드레드"가 발령된 상태다 (같은 출처 관련 TipRanks·CNBC 기사, 12-01~02) | 보통 — 독립적 상승 근거 2개(배당 선언, Azure 파트너십 확대)가 있으나 Outlook·Teams 장애의 매출 손실 전망이 반대 요인으로 있음 |
| 테슬라 (TSLA) | 방향성 불분명 | 12-03~12-04 | 상승: 킴벌 머스크가 테슬라-스페이스X 합병을 옹호하는 발언을 12-02 했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Business Insider 기사, 12-02)<br>하락: 합병 조건 불확실성에 테슬라·스페이스X 주가가 12-02 장전 하락했다고 TipRanks가 보도했다 (같은 출처) | 테슬라는 12-02 +0.03%로 거의 보합을 유지했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 스페이스X (SPCX) | 상승 우세 | 12-03~12-04 | 1. 나스닥 하락 속에서도 AI 사업 확장과 엔비디아와의 신규 파트너십 소식에 12-02 상승했다고 Invezz가 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Invezz 기사, 12-02)<br>2. 캐시 우드의 ARK Invest가 스페이스X 비중을 늘렸다고 TipRanks가 보도했다 (같은 출처) | 中의 위성무기 시험 보도가 Starlink 매출 기반을 위협할 수 있고, 12월 8일 약 1,110억달러 규모 보호예수 해제를 앞두고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 TipRanks 기사, 12-02) | 보통 — 독립적 상승 근거 2개(AI 사업 확장·엔비디아 파트너십, ARK Invest 매수)가 있으나 中 위성무기 위협·대규모 락업 해제 예정이 반대 요인으로 있음 |
| 삼성전자 | 상승 우세 | 12-03~12-04 | 1. 외국인이 12-02 9,540억원을 순매수하며 4거래일 연속 매수세를 이어갔다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2195863))<br>2. 전날 美 필라델피아 반도체지수가 4.71% 급등해 반도체 밸류체인 투자심리가 개선됐다 (같은 출처) | 지수가 단기간 13%대 반등한 데 따라 개인·기관의 차익실현 매도가 12-02에도 이어졌다 (같은 출처) | 보통 — 독립적 상승 근거 2개(외국인 순매수 지속, 美 반도체주 강세)가 있으나 개인·기관 순매도 지속이 반대 요인으로 있음 |
| SK하이닉스 | 상승 우세 | 12-03~12-04 | 1. 외국인이 12-02 9,540억원을 순매수하며 4거래일 연속 매수세를 이어갔다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2195863))<br>2. 전날 美 필라델피아 반도체지수가 4.71% 급등해 반도체 밸류체인 투자심리가 개선됐다 (같은 출처) | 지수가 단기간 13%대 반등한 데 따라 개인·기관의 차익실현 매도가 12-02에도 이어졌다 (같은 출처) | 보통 — 독립적 상승 근거 2개(외국인 순매수 지속, 美 반도체주 강세)가 있으나 개인·기관 순매도 지속이 반대 요인으로 있음 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
