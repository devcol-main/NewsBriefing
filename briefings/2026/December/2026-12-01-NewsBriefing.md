# 📈 2026-12-01 (화) 아침 브리핑

> 생성 07:49 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(11-30) 국내 증시는 금융위원회의 증시안정펀드 확충 결정·외국인 순매수·美 반도체주 강세에 힘입어 코스피 +6.21%(5,221.17, 매수 사이드카 발동)·코스닥 +3.89%(736.55)로 급등했다. 美 증시도 기술·에너지·산업재 업종 강세로 S&P500 +0.65%(7,344.73)·나스닥(종합) +1.45%(24,479.21) 올랐다.
- 관심 종목 중 SK하이닉스(+11.44%, 자사주매입 2배 확대·배당기준일)·삼성전자(+7.04%, 증안펀드·공급과잉 우려 완화 분석)·알파벳(+7.35%, 신규 AI모델 Gemini Neon 호평)·테슬라(+3.43%)·스페이스X(+3.24%, 테슬라와의 합병 논의 구체화 보도)는 올랐고, 애플(−1.27%)·마이크로소프트(−1.15%)는 내렸다.
- 오늘(12-01) 산업통상부의 11월 수출입동향 발표가 예정돼 있으며(정확한 시각 확인 필요), 그 외 관심 종목의 실적 발표나 국내·美 증시 휴장은 확인되지 않았다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,221.17 | +6.21% | 11-30 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 736.55 | +3.89% | 11-30 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 7,344.73 | +0.65% | 11-30 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 24,479.21 | +1.45% | 11-30 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(12-01)·전 거래일(11-30)은 정상 개장이다(국내·美 모두 11-30·12-01 휴장 없음, [investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-01 조회). 등락률은 모두 11-27 종가(KOSPI 4,915.68·KOSDAQ 708.99, [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) 등; S&P500 7,297.49·NASDAQ 24,129.50, [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/))와 위 11-30 종가를 `python3 -c`로 직접 계산해 각 출처 히스토리 표의 표시 등락률과 일치함을 확인. S&P500은 [investing.com](https://www.investing.com/indices/us-spx-500-historical-data) 교차 확인 결과 7,344.45(+0.64%)로 Yahoo Finance(7,344.73·+0.65%)와 소수점 수준 불일치가 있음(등락률은 Yahoo Finance 기준 계산). NASDAQ은 [investing.com](https://www.investing.com/indices/nasdaq-composite-historical-data) 교차 확인 결과 24,479.21(+1.45%)로 완전히 일치. 코스피는 장중 매수 사이드카가 발동됐으며 올해 들어 30번째다([kr.investing.com 관련 기사](https://kr.investing.com/news/stock-market-news/article-2192697)).</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 104.42 | +0.39% | 11-30 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/) |
| USD/JPY | 159.64 | +0.06% | 11-30 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-11-30?from=USD&to=JPY,KRW) |
| USD/KRW | 1,330.89 | −0.30% | 11-30 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-11-30?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 833.69 | −0.36% | 11-30 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-11-30?from=JPY&to=KRW) |

<sub>등락은 11-27 값(DXY 104.01, [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/); USD/JPY 159.54·USD/KRW 1,334.90, [Frankfurter 11-27](https://api.frankfurter.dev/v1/2026-11-27?from=USD&to=JPY,KRW); JPY/KRW 836.71, [JPY 기준](https://api.frankfurter.dev/v1/2026-11-27?from=JPY&to=KRW))과 비교해 `python3 -c`로 계산. DXY는 교차 확인한 [investing.com](https://www.investing.com/indices/usdollar-historical-data)에서 11-30 104.43(+0.40%)으로 집계돼 Yahoo Finance(104.42·+0.39%)와 소수점 수준 불일치가 있음(등락률은 Yahoo Finance 기준 계산).</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플 · 2. 엔비디아 · 3. 알파벳 ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/)) — 알파벳이 11-30 급등(+7.35%)하며 마이크로소프트를 밀어내고 Top3에 복귀(11-25~11-30 2위였던 마이크로소프트는 순위 밖으로).

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $354.00 | −1.27% | 11-30 종가 | Siri AI 응답에 AP·CNN·BBC 뉴스를 활용하는 제휴를 체결했다는 보도가 있었으나 주가는 내렸다(인과관계는 본문에서 확인되지 않음) | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 엔비디아 (NVDA) | $152.55 | +1.37% | 11-30 종가 | 컴플라이언스 책임자가 황 CEO에게 직접 보고하는 체계가 알려지며 거버넌스 우려가 제기됐으나, 반도체주 전반 랠리에는 동참하지 못함(투자자들은 이번 주 황 CEO의 의회 출석에 주목) | [stockanalysis.com](https://stockanalysis.com/stocks/nvda/history/) |
| 알파벳 (GOOGL) | $295.16 | +7.35% | 11-30 종가 | Jefferies 애널리스트가 구글의 신규 AI모델(Gemini Neon)이 경쟁 모델보다 우위에 있다고 평가했다는 보도에 급등 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| AMD | $427.78 | +0.76% | 11-30 종가 | 아시아·美 반도체 관련주 전반 강세에 프리마켓에서 올랐으나 종가까지 이어지지는 못함 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 마이크로소프트 (MSFT) | $487.20 | −1.15% | 11-30 종가 | EU가 아마존·마이크로소프트의 클라우드 사업을 '게이트키퍼'로 지정하는 방안을 검토 중이라는 보도, 아마존의 경쟁 AI 오피스 앱 공개 소식 속 하락 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| 테슬라 (TSLA) | $413.73 | +3.43% | 11-30 종가 | WSJ는 테슬라와 스페이스X가 연내 합병 합의에 이를 수 있다고 보도 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $137.92 | +3.24% | 11-30 종가 | 테슬라와의 합병 논의 구체화 보도(WSJ)가 있었으나, 동시에 '골든돔' 소프트웨어 계약에서 배제됐다는 보도(로이터, 블룸버그 인용)도 있었음 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 191,700원 | +7.04% | 11-30 종가 | 증안펀드 확충 기대와 KB증권·하나증권의 "메모리 공급과잉 우려 과도" 분석에 급등 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,237,000원 | +11.44% | 11-30 종가 | 자사주매입 규모를 기존 35만주에서 70만주로 2배 확대, 3분기 배당 기준일과도 겹치며 급등 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>개별 종목 등락률은 11-27 종가(애플 $358.54·엔비디아 $150.49·알파벳 $274.96·AMD $424.54·마이크로소프트 $492.85·테슬라 $400.00·스페이스X $133.59, 모두 [stockanalysis.com history](https://stockanalysis.com/stocks/aapl/history/) 등 각 종목 히스토리 페이지; 삼성전자 179,100원·SK하이닉스 1,110,000원, [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data))와 위 11-30 종가를 `python3 -c`로 직접 계산해 각 출처 페이지의 표시 등락률과 일치함을 확인. 나스닥 Top3 순위는 조회 시각 기준(시총 애플 $5.14T·엔비디아 $3.68T·알파벳 $3.63T)이며 종가 기준일 표기는 페이지에 없음. 알파벳은 watchlist 3번과 중복돼 별도 행을 추가하지 않고 Top3 자리에서 한 번만 표기.</sub>

## 4. 주요 뉴스 (최대 5건)
1. **코스피·코스닥, 증시안정펀드 확충 기대에 큰 폭 상승 — 외국인 2.9조 순매수** — 금융위원회가 금융권과 긴급 점검회의를 열고 증안펀드를 추가로 키우기로 합의했고, 전날 의결된 출자기관 자금 납입이 이날부터 시작됐다. 외국인이 약 2조8,696억원을 순매수하며 이틀 연속 순매수를 이어갔고, 코스피는 305.49포인트(+6.21%) 오른 5,221.17로 마감해 올해 30번째 매수 사이드카가 발동됐다. ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2192697), 11-30 16:50)
2. **美 3대 지수 상승 마감 — 기술·에너지·산업재 강세** — 11-30(현지) 다우존스 +0.09%(50,823.73)·S&P500 +0.64~0.65%·나스닥 종합 +1.45%로 올랐다. 보잉·골드만삭스·캐터필러가 강세였고, 씨게이트 테크놀로지·웨스턴디지털 등 스토리지 관련주가 10%안팎 급등했다. 변동성지수(VIX)는 21.93으로 7.90% 내렸다. ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-higher-at-close-of-trade-dow-jones-industrial-average-up-009-5056882), 11-30 16:30)
3. **반도체 투톱 동반 급등 — 삼성전자 +7.04%·SK하이닉스 +11.44%** — 증안펀드 확충 기대에 더해, SK하이닉스는 자사주매입 규모를 2배(35만→70만주)로 늘리고 3분기 배당 기준일과 겹치며 큰 폭으로 올랐다(경영진은 연간 약 100조원 규모 주주환원 방침도 재확인). 삼성전자는 KB증권·하나증권이 메모리 공급과잉 우려가 과도하다는 분석을 내놓은 데 힘입어 올랐다. ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566), [kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192565), 11-30 14:29)
4. **알파벳, 신규 AI모델 Gemini Neon 호평에 7.35% 급등** — Jefferies 애널리스트 Brent Thill이 구글의 Gemini Neon 모델이 경쟁 AI 모델보다 우위에 있다고 평가했다는 보도에 알파벳 주가가 급등해 나스닥 시총 Top3에 복귀했다. ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 TipRanks 기사, 11-30)
5. **테슬라-스페이스X 합병 논의 구체화** — WSJ는 테슬라와 스페이스X가 연내 합병 합의에 이를 수 있다고 보도했다. 테슬라는 이 소식에 3.43% 올랐고, 스페이스X도 3.24% 올랐으나 같은 날 '골든돔' 소프트웨어 계약에서 배제됐다는 로이터(블룸버그 인용) 보도도 겹쳤다. ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 WSJ 기사, [stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters 기사, 11-30)

## 5. 오늘 일정
- 산업통상부 11월 수출입동향 발표 예정(정확한 시각 확인 필요 — 과거 선례상 매달 1일 발표, 예: 2025년 11월분은 2025-12-01에 발표됐다, [newsis](https://mobile.newsis.com/view/NISX20251201_0003422873), 2025-12-01)
- 美 10월 JOLTS(구인·이직보고서)는 현지 12-01 10:00 ET 발표 예정이며([bls.gov](https://www.bls.gov/schedule/), 12-01 조회) KST로는 12-02 00:00(자정 경계)에 해당해 사실상 내일 새벽에 가깝다. 같은 시각 11월 ISM 제조업 PMI도 발표될 예정이다([ismworld.org](https://www.ismworld.org/supply-management-news-and-reports/reports/rob-report-calendar/), 12-01 조회). 다음 美 고용보고서(11월분)는 12-04(금) 22:30 KST(8:30 ET) 발표다
- 애플·엔비디아·알파벳·AMD·마이크로소프트·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-01)
- 국내·美 증시 휴장 없음(오늘) ([investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-01 조회)

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-11-30](2026-11-30-NewsBriefing.md))의 전망(기간 11-30~12-01, 13건)을 11-27→11-30 종가로 점검한 결과(값은 위 2·2-1·3번 참고) 적중 2건(테슬라 +3.43%·스페이스X +3.24%는 "상승 우세"와 일치), 빗나감 11건(KOSPI +6.21%·KOSDAQ +3.89%·S&P500 +0.65%·마이크로소프트 −1.15%·AMD +0.76%·알파벳 +7.35%·삼성전자 +7.04%·SK하이닉스 +11.44%는 모두 "방향성 불분명"의 ±0.5% 밴드를 벗어났고, 나스닥 +1.45%·엔비디아 +1.37%는 "하락 우세" 예측과 반대 방향으로, 애플 −1.27%는 "상승 우세" 예측과 반대 방향으로 나타났다), 판단 보류 0건. 11-30 아침 전망 시점에는 엔비디아를 둘러싼 거버넌스·수출규제 불확실성이 이어질 것으로 봤으나, 금융위의 증안펀드 확충 발표·SK하이닉스 자사주매입 확대·배당기준일·알파벳 Gemini Neon 호평 등 예상하지 못한 개별 변수가 겹치며 대부분의 대상에서 예측과 다른 방향 또는 큰 폭의 벗어남이 나타났다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 상승 우세 | 12-01~12-02 | 1. 금융위가 11-30 긴급회의에서 증안펀드 확충을 결정했고, 전날 의결된 출자기관 자금 납입이 11-30부터 시작돼 추가 자금 유입 여지가 남아있다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2192697))<br>2. 외국인이 11-30 약 2조8,696억원을 순매수하며 이틀 연속 순매수를 이어갔다 (같은 출처) | 코스피가 11-30 하루 만에 +6.21% 급등한 만큼 과열에 따른 차익실현 매물이 나올 수 있다 ([kr.investing.com](https://kr.investing.com/indices/kospi-historical-data)) | 보통 — 독립적 상승 근거 2개(증안펀드 확충 지속, 외국인 이틀 연속 순매수)가 있으나 급등 후 되돌림 가능성이 반대 요인으로 있음 |
| KOSDAQ | 상승 우세 | 12-01~12-02 | 1. 증안펀드 확충 결정과 자금 납입 개시는 코스닥에도 수급 개선 요인으로 작용할 수 있다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2192697))<br>2. 美 스토리지·반도체 관련주(씨게이트·웨스턴디지털 등)가 11-30 10%안팎 강세를 보이며 반도체 밸류체인 전반 투자심리가 개선됐다 ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-higher-at-close-of-trade-dow-jones-industrial-average-up-009-5056882)) | 코스닥도 11-30 +3.89% 오른 뒤라 단기 과열 우려가 있다 ([kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data)) | 보통 — 독립적 상승 근거 2개(증안펀드 확충 지속, 반도체 밸류체인 투자심리 개선)가 있으나 단기 과열 우려가 반대 요인으로 있음 |
| S&P 500 | 방향성 불분명 | 12-01~12-02 | 상승: WSJ는 테슬라-스페이스X 합병 논의가 연내 합의에 이를 수 있다고 보도했고, Jefferies는 알파벳의 Gemini Neon이 경쟁 AI모델보다 우위에 있다고 평가해 대형 기술주 투자심리를 지지하고 있다 ([stockanalysis.com/tsla](https://stockanalysis.com/stocks/tsla/) 관련 WSJ 기사, [stockanalysis.com/googl](https://stockanalysis.com/stocks/googl/) 관련 TipRanks 기사)<br>하락: 엔비디아를 둘러싼 거버넌스 우려(컴플라이언스 책임자 보고체계)와 美 정부의 中 신규 규제 관련 경고가 대형 기술주 불확실성으로 남아있다 ([stockanalysis.com/nvda](https://stockanalysis.com/stocks/nvda/) 관련 New York Post·CNBC 기사) | 오늘 발표될 JOLTS·ISM 제조업 PMI(현지 12-01, KST 자정 경계) 결과에 따라 변동성이 커질 수 있어 현재 근거만으로 방향을 예단하기 어렵다 ([bls.gov](https://www.bls.gov/schedule/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| NASDAQ | 방향성 불분명 | 12-01~12-02 | 상승: 알파벳 Gemini Neon 호평, 테슬라-스페이스X 합병 논의 구체화, 美 스토리지·반도체 관련주 10%대 강세 등 대형 기술주 전반에 긍정적 흐름이 있다 ([stockanalysis.com/googl](https://stockanalysis.com/stocks/googl/) 관련 TipRanks 기사; [stockanalysis.com/tsla](https://stockanalysis.com/stocks/tsla/) 관련 WSJ 기사)<br>하락: 엔비디아는 거버넌스 우려·中 규제 리스크로 반도체 랠리에 동참하지 못했고, 서버업계의 GPU 서버 재고 과잉 우려(The Information 인용)도 있다 ([stockanalysis.com/nvda](https://stockanalysis.com/stocks/nvda/) 관련 Invezz·TheFly 기사) | 오늘 발표될 JOLTS·ISM 제조업 PMI 결과에 따라 변동성이 커질 수 있다 ([ismworld.org](https://www.ismworld.org/supply-management-news-and-reports/reports/rob-report-calendar/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 애플 (AAPL) | 판단 보류 | 12-01~12-02 | Siri AI 응답에 AP·CNN·BBC 뉴스를 활용하는 제휴를 체결했다는 보도(TipRanks)를 확인했으나, 이 소식과 당일 −1.27% 하락 사이의 인과관계는 본문에서 확인되지 않았고 그 외 애플 고유의 방향성 있는 사실은 찾지 못했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 TipRanks 기사) | 판단 보류 — 방향성 근거가 확인되지 않아 반대 요인도 특정하지 않음 | 해당 없음 — 판단 보류 |
| 마이크로소프트 (MSFT) | 하락 우세 | 12-01~12-02 | 1. EU가 아마존·마이크로소프트의 클라우드 사업을 '게이트키퍼'로 지정하는 방안을 검토 중이라는 보도로 추가 규제 부담 우려가 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 PYMNTS 기사)<br>2. 아마존이 마이크로소프트 오피스와 경쟁하는 AI 기반 오피스 앱을 공개했다는 보도로 핵심 사업 경쟁 우려가 제기됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Stock Analysis 자체 기사) | 11-30 나스닥이 +1.45% 오르며 기술주 전반에 긍정적 흐름이 있어 업종 전반 강세가 고유 악재를 상쇄할 수 있다 ([Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/)) | 보통 — 독립적 하락 근거 2개(EU 게이트키퍼 지정 검토, 아마존 경쟁 앱 출시)가 있으나 업종 전반 강세가 반대 요인으로 있음 |
| 엔비디아 (NVDA) | 하락 우세 | 12-01~12-02 | 1. 컴플라이언스 책임자가 황 CEO에게 직접 보고하는 체계가 알려지며 거버넌스 우려가 제기됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 New York Post 기사)<br>2. 美 정부가 中의 새 규제가 미국 기업에 '고조된 위험'이 된다고 경고했다는 보도로 中 사업 관련 불확실성이 재부각됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 CNBC 기사) | 이사회는 로이터 인용 보도에서 현재 '대대적 개편' 계획이 없다고 밝혔고, 엔비디아는 이스라엘에 20만 개 이상의 AI칩을 배치하는 신규 사업도 추진하고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 TheFly(Reuters 인용)·TipRanks 기사) | 보통 — 독립적 하락 근거 2개(거버넌스 우려, 中 규제 리스크 경고)가 있으나 이사회의 개편 계획 부인·신규 사업 확대가 반대 요인으로 있음 |
| AMD | 방향성 불분명 | 12-01~12-02 | 상승: 아시아·美 반도체 관련주 전반의 강세(씨게이트·웨스턴디지털 등 10%대 상승)에 AMD도 11-30 프리마켓에서 올랐다 ([investing.com](https://www.investing.com/news/stock-market-news/us-stocks-higher-at-close-of-trade-dow-jones-industrial-average-up-009-5056882); [stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사)<br>하락: 엔비디아가 거버넌스 우려·中 규제 리스크로 반도체 랠리에 동참하지 못했고, 서버업계의 GPU 서버 재고 과잉 우려도 있어 반도체 대형주 전반에 불확실성이 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 Invezz·TheFly 기사) | AMD는 11-30 프리마켓 강세가 종가까지 이어지지 못하고 +0.76%로 상승폭이 크게 줄었다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 알파벳 (GOOGL) | 상승 우세 | 12-01~12-02 | 1. Jefferies 애널리스트가 구글의 신규 AI모델(Gemini Neon)이 경쟁 모델보다 우위에 있다고 평가했다는 보도에 11-30 7.35% 급등했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 TipRanks 기사)<br>2. 구글이 검색 기록을 AI 학습에 활용하려던 논란이 된 정책을 철회했다는 보도로 규제·여론 리스크가 일부 완화됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 TechCrunch 기사) | 집단소송 관련 법적 절차(원고측 변호사 공고)가 진행 중이고, 일부 학군이 AI 기능을 둘러싼 갈등으로 구글 제품 사용을 재고하고 있다는 NYT 보도도 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Newsfile·NYT 기사) | 보통 — 독립적 상승 근거 2개(Gemini Neon 호평, AI학습 정책 철회)가 있으나 소송·학군 갈등이 반대 요인으로 있음 |
| 테슬라 (TSLA) | 상승 우세 | 12-01~12-02 | 1. WSJ는 테슬라와 스페이스X가 연내 합병 합의에 이를 수 있다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 WSJ 기사) | 합병 조건(가격·의결권 구조 등)은 아직 구체적으로 확정되지 않았고, 규제 승인 등 절차적 변수도 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 TechXplore 기사) | 낮음 — 근거가 1개뿐임 |
| 스페이스X (SPCX) | 방향성 불분명 | 12-01~12-02 | 상승: WSJ는 테슬라와 스페이스X가 연내 합병 합의에 이를 수 있다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 WSJ 기사)<br>하락: 로이터(블룸버그 인용)는 스페이스X 등이 '골든돔' 소프트웨어 계약에서 배제됐다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters 기사) | 스페이스X는 두 상충되는 소식에도 11-30 +3.24% 올라 합병 기대가 더 크게 반영된 것으로 보인다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 삼성전자 | 상승 우세 | 12-01~12-02 | 1. 금융위의 증안펀드 확충 결정과 자금 납입 개시로 수급 개선 기대가 있다 ([kr.investing.com(EBN 재인용)](https://kr.investing.com/news/stock-market-news/article-2192697))<br>2. KB증권·하나증권이 11-30 보고서에서 메모리 반도체 공급과잉 우려가 과도하다고 평가했다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192565)) | 삼성전자는 11-30 하루 만에 +7.04% 급등해 과열에 따른 차익실현 가능성이 있다 ([kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data)) | 보통 — 독립적 상승 근거 2개(증안펀드 확충, 공급과잉 우려 완화 분석)가 있으나 급등 후 되돌림 가능성이 반대 요인으로 있음 |
| SK하이닉스 | 상승 우세 | 12-01~12-02 | 1. 자사주매입 규모를 기존 35만주에서 70만주로 2배 확대했다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-93CH-2192566))<br>2. 경영진이 연간 약 100조원(배당 최소 30조원+자사주매입·소각 최소 60조원) 규모의 주주환원 방침을 재확인했다 (같은 출처) | SK하이닉스도 11-30 +11.44% 급등해 단기 과열에 따른 되돌림 가능성이 있다 ([kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data)) | 보통 — 독립적 상승 근거 2개(자사주매입 확대, 주주환원 방침 재확인)가 있으나 단기 과열 가능성이 반대 요인으로 있음 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
