# 📈 2026-12-02 (수) 아침 브리핑

> 생성 07:48 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(12-01) 국내 증시는 외국인 7,303억원 순매수(4거래일 연속)·증시안정펀드 추가 확충 기대·11월 반도체 수출 265% 급증(수출 전체 전년比 +100.2%, 사상 최대)에 코스피 +1.21%(5,284.58)로 올랐으나, 코스닥은 오후 하락 전환해 −0.66%(731.72)로 마감했다. 美 증시는 산업재·기술·에너지 업종 강세와 VIX 급락(19.25, −12.34%)에 S&P500 +0.81%(7,404.20)·나스닥(종합) +1.31%(24,800.05) 올랐다.
- 관심 종목 중 AMD(+8.40%, Waymo 자율주행 컴퓨팅 칩 다년 공급계약)·엔비디아(+2.70%)·테슬라(+2.59%)·알파벳(+1.63%)·SK하이닉스(+1.86%)·삼성전자(+0.78%)는 올랐고, 마이크로소프트(−2.41%, Xbox Halo Studios 폐쇄 보도·Anthropic과의 갈등)·애플(−0.79%, OpenAI 상대 소송 확대)·스페이스X(−0.30%)는 내렸다.
- 美 10월 JOLTS(구인 773.9만 건)·11월 ISM 제조업 PMI(55.4, 예상 55.0)는 자정 경계(현지 12-01 10:00 ET)에 발표됐고, 12-04(금) 22:30 KST 美 11월 고용보고서가 다음 지표다. 관심 종목 실적 발표나 국내·美 증시 휴장은 오늘로 확인되지 않았다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,284.58 | +1.21% | 12-01 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 731.72 | −0.66% | 12-01 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 7,404.20 | +0.81% | 12-01 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 24,800.05 | +1.31% | 12-01 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(12-02)·전 거래일(12-01)은 정상 개장이다(국내·美 모두 12-01·12-02 휴장 없음, [investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-02 조회). 등락률은 모두 11-30 종가(KOSPI 5,221.17·KOSDAQ 736.55, [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) 등; S&P500 7,344.73·NASDAQ 24,479.21, [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/))와 위 12-01 종가를 `python3 -c`로 직접 계산해 각 출처 히스토리 표의 표시 등락률과 일치함을 확인. NASDAQ은 [investing.com](https://www.investing.com/indices/nasdaq-composite-historical-data) 교차 확인 결과 24,800.05(+1.31%)로 완전히 일치. S&P500은 [investing.com](https://www.investing.com/indices/us-spx-500-historical-data) 교차 확인 결과 7,404.74(+0.82%)로 Yahoo Finance(7,404.20·+0.81%)와 소수점 수준 불일치가 있음(등락률은 Yahoo Finance 기준 계산). 코스피·코스닥 모두 ["코스피, 외국인 7300억 '사자'에 4거래일 연속 상승…5280대 마감"](https://kr.investing.com/news/stock-market-news/article-2194118)(EBN, 12-01 16:39) 기사의 종가·등락률과 일치함을 확인.</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 104.71 | +0.31% | 12-01 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/) |
| USD/JPY | 159.87 | +0.14% | 12-01 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-01?from=USD&to=JPY,KRW) |
| USD/KRW | 1,327.45 | −0.26% | 12-01 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-01?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 830.33 | −0.40% | 12-01 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-01?from=JPY&to=KRW) |

<sub>등락은 11-30 값(DXY 104.39, [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/); USD/JPY 159.64·USD/KRW 1,330.89, [Frankfurter 11-30](https://api.frankfurter.dev/v1/2026-11-30?from=USD&to=JPY,KRW); JPY/KRW 833.69, [JPY 기준](https://api.frankfurter.dev/v1/2026-11-30?from=JPY&to=KRW))과 비교해 `python3 -c`로 계산. DXY는 교차 확인한 [investing.com](https://www.investing.com/indices/usdollar-historical-data)에서 12-01 104.74(+0.34%)로 집계돼 Yahoo Finance(104.71·+0.31%)와 소수점 수준 불일치가 있음(등락률은 Yahoo Finance 기준 계산).</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플($5.10T) · 2. 엔비디아($3.78T) · 3. 알파벳($3.69T) ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/)) — 순위는 11-30 브리핑과 동일하게 유지.

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $351.19 | −0.79% | 12-01 종가 | 애플이 OpenAI를 상대로 영업비밀 481건 침해를 주장하며 소송을 확대했다는 보도, 마이클 버리가 밸류에이션 우려로 애플 숏 베팅에 나섰다는 보도가 겹쳤다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 엔비디아 (NVDA) | $156.67 | +2.70% | 12-01 종가 | 콜레트 크레스 CFO가 내년 75% 성장 계획이 그대로 유효하다고 재확인했고, Cerebras와 AI 추론 파트너십을 발표하며 AI주 매수세 복귀에 동참했다 | [stockanalysis.com](https://stockanalysis.com/stocks/nvda/history/) |
| 알파벳 (GOOGL) | $299.98 | +1.63% | 12-01 종가 | 자회사 Waymo가 AMD 칩을 자율주행 컴퓨팅에 채택했다는 소식이 있었으나(직접적 인과관계는 불명), 동시에 AI 검색 확대에 대한 반발 보도(WSJ)도 있었다 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| AMD | $463.70 | +8.40% | 12-01 종가 | Waymo(Alphabet 자회사)가 AMD의 임베디드 컴퓨팅 기술을 자율주행 로보택시 확장에 채택하는 다년 전략적 파트너십을 발표했다 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 마이크로소프트 (MSFT) | $475.46 | −2.41% | 12-01 종가 | Xbox가 Halo Studios를 폐쇄할 것이라는 보도와 Anthropic의 Claude 보호 계획에 맞서는 갈등 보도가 겹치며 하락했다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| 테슬라 (TSLA) | $424.46 | +2.59% | 12-01 종가 | 연말 홀리데이 업데이트 기대감이 커졌다는 보도가 있었고, 11월 이탈리아 신차 판매가 전년比 43% 늘었다는 로이터 집계도 나왔다 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $137.50 | −0.30% | 12-01 종가 | 엔비디아와 함께 2027년 발사할 우주용 GPU 시스템(Kyber Galaxy)을 공개했으나 주가는 소폭 내렸다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 193,200원 | +0.78% | 12-01 종가 | 증안펀드 확충 기대·외국인 순매수 지속, 11월 반도체 수출 265% 급증 속에 상승했다 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,260,000원 | +1.86% | 12-01 종가 | 같은 배경 속 상승했으나 장중 7%대 상승분을 상당 부분 반납했다 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>개별 종목 등락률은 11-30 종가(애플 $354.00·엔비디아 $152.55·알파벳 $295.16·AMD $427.78·마이크로소프트 $487.20·테슬라 $413.73·스페이스X $137.92, 모두 [stockanalysis.com history](https://stockanalysis.com/stocks/aapl/history/) 등 각 종목 히스토리 페이지; 삼성전자 191,700원·SK하이닉스 1,237,000원, [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data))와 위 12-01 종가를 `python3 -c`로 직접 계산해 각 출처 페이지의 표시 등락률과 일치함을 확인. 나스닥 Top3 순위는 조회 시각 기준이며 종가 기준일 표기는 페이지에 없음. 알파벳은 watchlist 3번과 중복돼 별도 행을 추가하지 않고 Top3 자리에서 한 번만 표기.</sub>

## 4. 주요 뉴스 (최대 5건)
1. **코스피·코스닥, 외국인 순매수·증안펀드 확충 기대에 엇갈린 마감** — 외국인이 7,303억원을 순매수(4거래일 연속)하며 코스피는 63.41p(+1.21%) 오른 5,284.58에 마감했으나, 장중 5,393.06(+3%대)까지 올랐다가 상승분을 반납했다. 코스닥은 장 초반 2%대 상승 후 하락 전환해 0.66% 내린 731.72로 마쳤다. 11월 수출은 전년比 100.2% 늘어 사상 최대였고 반도체 수출은 265% 급증했다. ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2194118), 12-01 16:39)
2. **美 3대 지수 상승 마감 — 산업재·기술·에너지 강세, VIX 급락** — 다우존스 +0.22%(50,937.35)·S&P500 +0.82%(7,404.74)·나스닥 +1.31%로 올랐고, 변동성지수(VIX)는 19.25로 12.34% 내렸다. 시스코·캐터필러·엔비디아 등이 강세였고, 나이키·마이크로소프트·맥도날드는 약세였다. ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-higher-at-close-of-trade-dow-jones-industrial-average-up-022-5059714), 12-01 16:30 ET)
3. **AMD, Waymo와 자율주행 컴퓨팅 다년 계약에 8.4% 급등** — Waymo(Alphabet 자회사)가 자율주행 라이드헤일링 차량군에 AMD의 임베디드 컴퓨팅 기술을 적용하는 다년 전략적 파트너십을 발표했다. ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 WSJ·TipRanks·TheFly 기사, 12-01)
4. **마이크로소프트, Xbox Halo Studios 폐쇄 보도·Anthropic 갈등에 2.41% 하락** — Xbox가 Halo Studios를 폐쇄할 것이라는 보도가 나왔고, 같은 날 Anthropic의 Claude 보호 계획에 맞서는 갈등 보도도 있었다. ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks 기사, 12-01)
5. **애플, OpenAI 상대 소송 확대 — 영업비밀 481건 침해 주장** — 애플이 OpenAI를 상대로 한 소송에서 영업비밀 481건이 도용됐다고 주장을 확대했다고 보도됐다. 같은 날 마이클 버리가 밸류에이션 우려로 애플 등을 숏 베팅했다는 보도도 있었다. ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 TipRanks·Invezz 기사, 12-01)

## 5. 오늘 일정
- 美 10월 JOLTS(구인·이직보고서, 구인 773.9만 건)와 11월 ISM 제조업 PMI(55.4, 예상 55.0)가 현지 12-01 10:00 ET(KST 기준 12-02 00:00 경계)에 발표됐다 ([investing.com 경제캘린더](https://www.investing.com/economic-calendar/), 12-02 조회)
- 美 11월 ADP 민간고용보고서는 통상 매월 첫째 수요일(오늘)에 발표되는 패턴이나, 공식 발표 일정이 명확히 확정되지 않아 "확인 필요"다 ([financecalendar.com](https://www.financecalendar.com/event/us-adp-employment-report-december-2026/), 12-02 조회)
- 다음 美 고용보고서(11월분, 비농업고용)는 12-04(금) 22:30 KST(8:30 ET) 발표다 ([bls.gov](https://www.bls.gov/schedule/), 12-02 조회)
- 애플·엔비디아·알파벳·AMD·마이크로소프트·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-02)
- 국내·美 증시 휴장 없음(오늘) ([investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-02 조회)

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-12-01](2026-12-01-NewsBriefing.md))의 전망(기간 12-01~12-02, 13건)을 11-30→12-01 종가로 점검한 결과(값은 위 2·2-1·3번 참고) 적중 7건(KOSPI +1.21%는 "상승 우세"와 일치, 마이크로소프트 −2.41%는 "하락 우세"와 일치, 알파벳 +1.63%·테슬라 +2.59%·삼성전자 +0.78%·SK하이닉스 +1.86%는 모두 "상승 우세"와 일치, 스페이스X −0.30%는 "방향성 불분명"의 ±0.5% 밴드 안에 들어 적중), 빗나감 5건(코스닥 −0.66%는 "상승 우세" 예측과 반대 방향, S&P500 +0.81%·나스닥 +1.31%·AMD +8.40%는 "방향성 불분명"의 ±0.5% 밴드를 벗어났고, 엔비디아 +2.70%는 "하락 우세" 예측과 반대 방향으로 나타났다), 판단 보류 1건(애플, 집계 제외). 12-01 아침 전망 시점에는 엔비디아의 거버넌스·中 규제 불확실성이 이어질 것으로 봤으나, Waymo-AMD 계약·크레스 CFO의 성장 재확인 등 예상하지 못한 호재가 겹치며 반도체·AI 관련주 다수에서 전망과 다른 방향 또는 큰 폭의 벗어남이 나타났다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 방향성 불분명 | 12-02~12-03 | 상승: 외국인이 12-01 7,303억원을 순매수하며 4거래일 연속 매수세를 이어갔고, 금융당국이 증안펀드를 기존 10조7,600억원에서 추가 확대하기로 했다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2194118))<br>하락: 같은 기사는 "4거래일 연속 상승에 따른 차익실현 압력도 커진 것"으로 풀이했고, 12-01 개인(1조2,636억원)·기관(3,362억원)은 지수 상승에도 순매도했다 (같은 출처) | 반도체 수출이 11월 전년比 265% 급증(사상 최대)해 펀더멘털 측면의 지지 요인은 남아있다 (같은 출처) | 낮음 — 상승·하락 근거가 팽팽함 |
| KOSDAQ | 방향성 불분명 | 12-02~12-03 | 상승: 美 반도체·AI 관련주가 재차 강세(필라델피아 반도체지수·나스닥 AI주 반등)를 보여 코스닥에도 수급 개선 여지가 있다 ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-higher-at-close-of-trade-dow-jones-industrial-average-up-022-5059714))<br>하락: 코스닥은 12-01 장 초반 2%대 상승을 반납하고 하락 전환해 마감했다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2194118)) | 증안펀드 확충 결정은 코스닥에도 수급 개선 요인으로 작용할 수 있다 (같은 출처) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 상승 우세 | 12-02~12-03 | 1. 11월 ISM 제조업 PMI가 55.4로 예상(55.0)을 웃돌며 확장세를 보였다 ([investing.com 경제캘린더](https://www.investing.com/economic-calendar/))<br>2. 변동성지수(VIX)가 12-01 12.34% 급락한 19.25를 기록해 투자자들의 경계심이 완화됐다 ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-higher-at-close-of-trade-dow-jones-industrial-average-up-022-5059714)) | WTI 원유가 12-01 4.59% 급등(배럴당 86.18달러)해 인플레이션 우려를 되살릴 수 있고, 엔비디아 관련 中 규제·거버넌스 불확실성(NYT 보도)도 남아있다 (같은 출처; [stockanalysis.com/nvda](https://stockanalysis.com/stocks/nvda/) 관련 NYT 기사) | 보통 — 독립적 상승 근거 2개(ISM 제조업 PMI 서프라이즈, VIX 급락)가 있으나 유가 급등·中 규제 불확실성이 반대 요인으로 있음 |
| NASDAQ | 상승 우세 | 12-02~12-03 | 1. 투자자들이 변동성이 컸던 11월 이후 AI 관련주로 복귀했고, 엔비디아가 이 흐름을 주도했다 ([stockanalysis.com/nvda](https://stockanalysis.com/stocks/nvda/) 관련 Invezz 기사)<br>2. 엔비디아-Cerebras AI 추론 파트너십 발표로 AI 밸류체인 투자심리가 개선됐다 ([stockanalysis.com/nvda](https://stockanalysis.com/stocks/nvda/) 관련 CNBC 기사) | 마이크로소프트가 Xbox 스튜디오 폐쇄·Anthropic 갈등 보도로 2.41% 내렸고, 엔비디아 칩이 中 블랙리스트 기업 서버에서 발견됐다는 NYT 보도로 대형 기술주 전반의 규제 불확실성이 남아있다 ([stockanalysis.com/msft](https://stockanalysis.com/stocks/msft/) 관련 TipRanks 기사; [stockanalysis.com/nvda](https://stockanalysis.com/stocks/nvda/) 관련 NYT 기사) | 보통 — 독립적 상승 근거 2개(AI주 매수 복귀, Cerebras 파트너십)가 있으나 MSFT 개별 악재·中 규제 불확실성이 반대 요인으로 있음 |
| 애플 (AAPL) | 하락 우세 | 12-02~12-03 | 1. 애플이 OpenAI를 상대로 영업비밀 481건 침해를 주장하며 소송을 확대했다고 보도됐다 ([stockanalysis.com/aapl](https://stockanalysis.com/stocks/aapl/) 관련 TipRanks 기사)<br>2. 마이클 버리가 밸류에이션 우려로 애플 등을 숏 베팅했다고 보도됐다 ([stockanalysis.com/aapl](https://stockanalysis.com/stocks/aapl/) 관련 Invezz·Business Insider 기사) | Barron's는 최근 애플이 단순 "AI 회피처"를 넘어 전방위적 강세 종목이라고 평가한 바 있다 (11-27, [stockanalysis.com/aapl](https://stockanalysis.com/stocks/aapl/) 관련 Barron's 기사) | 보통 — 독립적 하락 근거 2개(OpenAI 소송 확대, 버리의 숏 베팅)가 있으나 최근 강세 평가가 반대 요인으로 있음 |
| 엔비디아 (NVDA) | 상승 우세 | 12-02~12-03 | 1. 콜레트 크레스 CFO가 황 CEO 복귀 후에도 성장 계획이 완전히 유효하며 내년 75% 성장을 재확인했다고 밝혔다 ([stockanalysis.com/nvda](https://stockanalysis.com/stocks/nvda/) 관련 Fox Business 기사)<br>2. 엔비디아가 Cerebras와 AI 추론 파트너십을 발표했다 (같은 출처 관련 CNBC 기사) | 엔비디아의 고성능 AI 칩이 탑재된 서버 약 400대가 中 기업 여러 곳에서 발견됐다는 NYT 보도와 트럼프 행정부의 지분 인수 검토 보도로 규제 불확실성이 남아있다 ([NYTimes](https://www.nytimes.com/2026/12/01/business/nvidia-china-ai-chips.html); [stockanalysis.com/nvda](https://stockanalysis.com/stocks/nvda/) 관련 TheFly 기사) | 보통 — 독립적 상승 근거 2개(CFO의 성장 재확인, Cerebras 파트너십)가 있으나 中 규제·지분 인수 불확실성이 반대 요인으로 있음 |
| AMD | 상승 우세 | 12-02~12-03 | 1. Waymo(Alphabet 자회사)가 AMD의 임베디드 컴퓨팅 기술을 자율주행 로보택시 확장에 채택하는 다년 전략적 파트너십을 12-01 발표했다 ([stockanalysis.com/amd](https://stockanalysis.com/stocks/amd/) 관련 WSJ·TipRanks 기사)<br>2. TipRanks는 AMD의 AI 관련 성장이 월가 전망을 웃돌 수 있다고 분석했다 (같은 출처) | Erste Group은 11-27 밸류에이션 부담을 이유로 AMD 투자의견을 매수에서 보유로 하향했다 ([stockanalysis.com/amd](https://stockanalysis.com/stocks/amd/) 관련 TheFly 기사) | 보통 — 독립적 상승 근거 2개(Waymo 계약, AI 성장 전망)가 있으나 밸류에이션 부담에 따른 투자의견 하향이 반대 요인으로 있음 |
| 알파벳 (GOOGL) | 방향성 불분명 | 12-02~12-03 | 상승: 자회사 Waymo가 AMD 칩을 자율주행 컴퓨팅에 채택하는 다년 계약을 발표해 자율주행 사업 확장이 구체화되고 있다 ([stockanalysis.com/googl](https://stockanalysis.com/stocks/googl/) 관련 WSJ 기사)<br>하락: WSJ는 구글의 AI 검색·교육 확대가 집단소송·학교·정책 당국의 반발에 부딪히고 있다고 보도했다 (같은 출처) | 알파벳은 12-01 +1.63%로 완만한 상승을 유지했다 ([stockanalysis.com/googl](https://stockanalysis.com/stocks/googl/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 마이크로소프트 (MSFT) | 하락 우세 | 12-02~12-03 | 1. Xbox가 Halo Studios를 폐쇄할 것이라는 보도가 12-01 나왔다 ([stockanalysis.com/msft](https://stockanalysis.com/stocks/msft/) 관련 TipRanks 기사)<br>2. Anthropic의 Claude 보호 계획에 맞서는 갈등 보도가 같은 날 나왔다 (같은 출처) | 나스닥이 12-01 +1.31% 오르며 기술주 전반에 긍정적 흐름이 있어 업종 전반 강세가 고유 악재를 상쇄할 수 있다 ([Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/)) | 보통 — 독립적 하락 근거 2개(Halo Studios 폐쇄, Anthropic 갈등)가 있으나 업종 전반 강세가 반대 요인으로 있음 |
| 테슬라 (TSLA) | 상승 우세 | 12-02~12-03 | 1. 11월 이탈리아 신차 판매가 전년比 43% 증가했다고 로이터가 집계했다 ([stockanalysis.com/tsla](https://stockanalysis.com/stocks/tsla/) 관련 Reuters 기사)<br>2. 11월 프랑스 판매가 전년比 약 6배 급증했다고 보도됐다 (같은 출처 관련 Invezz 기사) | WSJ는 테슬라-스페이스X 합병이 성사되면 EU·中 규제 심사를 받을 가능성이 있다고 보도했고, 11월 노르웨이 판매는 감소했다 ([stockanalysis.com/tsla](https://stockanalysis.com/stocks/tsla/) 관련 WSJ·Reuters 기사) | 보통 — 독립적 상승 근거 2개(이탈리아·프랑스 판매 급증)가 있으나 합병 규제 심사 가능성·노르웨이 판매 감소가 반대 요인으로 있음 |
| 스페이스X (SPCX) | 상승 우세 | 12-02~12-03 | 1. 엔비디아와 함께 2027년 발사할 우주용 GPU 시스템(Kyber Galaxy)을 12-01 공개했다 ([stockanalysis.com/spcx](https://stockanalysis.com/stocks/spcx/) 관련 CNBC 기사)<br>2. CoreWeave와 함께 AI 인프라 자금 조달에 구조화 금융을 활용하고 있다고 보도됐다 (같은 출처 관련 CNBC 기사) | 12월 8일 약 1,110억 달러 규모의 보호예수(락업) 해제가 예정돼 있어 공급 부담 우려가 있다 ([stockanalysis.com/spcx](https://stockanalysis.com/stocks/spcx/) 관련 TipRanks 기사) | 보통 — 독립적 상승 근거 2개(Kyber Galaxy 공개, 구조화 금융 조달)가 있으나 대규모 락업 해제 예정이 반대 요인으로 있음 |
| 삼성전자 | 상승 우세 | 12-02~12-03 | 1. 금융당국의 증안펀드 확충 결정과 외국인 순매수가 12-01까지 이어졌다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2194118))<br>2. 11월 반도체 수출이 전년比 265% 급증해 사상 최대를 기록했다 (같은 출처) | 12-01 개인·기관이 지수 상승에도 순매도(개인 1조2,636억원·기관 3,362억원)해 수급상 되돌림 가능성이 있다 (같은 출처) | 보통 — 독립적 상승 근거 2개(증안펀드 확충, 반도체 수출 호조)가 있으나 개인·기관 순매도 지속이 반대 요인으로 있음 |
| SK하이닉스 | 상승 우세 | 12-02~12-03 | 1. 자사주매입 규모를 70만주로 2배 확대한 결정이 12-01까지 주가를 지지했다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566) 11-30 보도, 12-01까지 유효)<br>2. 11월 반도체 수출이 전년比 265% 급증해 사상 최대를 기록했다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2194118)) | SK하이닉스는 12-01 장중 7%대 상승분을 상당 부분 반납해 단기 과열에 따른 되돌림 가능성이 있다 (같은 출처) | 보통 — 독립적 상승 근거 2개(자사주매입 확대, 반도체 수출 호조)가 있으나 장중 상승분 반납(과열 신호)이 반대 요인으로 있음 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
