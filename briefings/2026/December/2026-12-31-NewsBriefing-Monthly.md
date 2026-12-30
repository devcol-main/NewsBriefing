# 🗓 2026-12-31 12월 월간 브리핑 (Monthly Briefing)

> 생성 07:49 KST · 대상 기간 12월 · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한 달 총평 (3줄)
- 12월 시장은 엔비디아 CEO를 둘러싼 거버넌스 위기(中 반도체 유출 인정→상원 청문회→SEC 조사→10월 고점 대비 50.2% 폭락→루트닉 상무장관 옹호 발언發 반등)와 연준의 매파적 긴축(12월 FOMC 추가 인상으로 4.00~4.25%, 10년물 국채금리 2001년 이후 첫 연말 5%대)이 한 달 내내 겹치며 코스피 -0.83%·코스닥 +5.78%·S&P500 -0.18%·나스닥 +1.02%로 지수별로 엇갈렸다.
- 관심 종목 중에서는 AMD(+10.58%)가 반도체 수출완화 기대·마이크론 실적 호조에 힘입어 가장 많이 올랐고, SK하이닉스(-9.14%)는 외국인 매도 집중과 신규 대중 수출규제·메모리 가격전망 하향에 가장 많이 내렸다.
- 다음 달 가장 먼저 볼 일정은 1월8일(금) 美 12월 고용보고서이며, 이어 1월13일(수) 美 12월 CPI, 1월14일(목) 한국은행 금융통화위원회가 예정돼 있다.

## 2. 지수·환율 월간 등락
| 항목 | 월말 종가 | 전월말 종가 | 월간 등락 | 기준 | 출처 |
|---|---|---|---|---|---|
| KOSPI | 5,177.80 | 5,221.17 | -0.83% | 12-30 vs 11-30 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data), [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 779.11 | 736.55 | +5.78% | 12-30 vs 11-30 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data), [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 7,331.44 | 7,344.73 | -0.18% | 12-30 vs 11-30 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/), [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 24,729.82 | 24,479.21 | +1.02% | 12-30 vs 11-30 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/), [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |
| 달러 인덱스 (DXY) | 106.97 | 104.39 | +2.47% | 12-30 vs 11-30 (ET) | [investing.com](https://www.investing.com/indices/usdollar-historical-data), [investing.com](https://www.investing.com/indices/usdollar-historical-data) |
| USD/JPY | 162.53 | 159.64 | +1.81% | 12-30 vs 11-30 (ECB 기준환율) | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-30?from=USD&to=JPY,KRW), [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-11-30?from=USD&to=JPY,KRW) |
| USD/KRW | 1,333.40 | 1,330.89 | +0.19% | 12-30 vs 11-30 (ECB 기준환율) | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-30?from=USD&to=JPY,KRW), [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-11-30?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 820.41 | 833.69 | -1.59% | 12-30 vs 11-30 (ECB 기준환율) | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-30?from=JPY&to=KRW), [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-11-30?from=JPY&to=KRW) |

<sub>실행 시점(12-31 07:49 KST)에 국내는 오늘이 연말 휴장일이고 美는 오늘(12-31) 장이 아직 열리지 않아, 양쪽 모두 가장 최근 완결된 거래일인 12-30(수) 종가를 "월말 종가"로 썼다([kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/)·[investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), 12-31 조회: 국내 12-31 연말 휴장·01-01 신정, 美 01-01 신정만 해당, 12-31은 美도 정상 개장이나 아직 미개장). 전월말 종가는 11월 마지막 거래일인 11-30(월) 종가. 월간 등락률은 모두 두 종가를 `python3 -c`로 직접 계산한 값이며, 각 출처 히스토리 페이지의 일일 등락률 표시와는 별개다. DXY는 이번 조회 시 [investing.com](https://www.investing.com/indices/usdollar-historical-data) 히스토리 표에서 12-30(106.97)·11-30(104.39) 값을 함께 확인했다(근접 선물 시세 특성상 조회 시점에 따라 과거 11-30 값이 소수점 수준 다르게 표기된 적이 있음, [2026-12-01 브리핑](2026-12-01-NewsBriefing.md) 참고).</sub>

## 3. 관심 종목 월간 성적표
월간 등락률 내림차순. 나스닥 시총 Top 3(12-30~31 조회 기준: 애플·알파벳·마이크로소프트)와 `watchlist.md` 3·4번 종목.

| 종목 | 월말 종가 | 전월말 종가 | 월간 등락 | 기준 | 출처 |
|---|---|---|---|---|---|
| AMD | $473.05 | $427.78 | +10.58% | 12-30 vs 11-30 | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 스페이스X (SPCX) | $151.00 | $137.92 | +9.48% | 12-30 vs 11-30 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 애플 (AAPL) | $339.98 | $354.00 | -3.96% | 12-30 vs 11-30 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 알파벳 (GOOGL) | $282.05 | $295.16 | -4.44% | 12-30 vs 11-30 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 마이크로소프트 (MSFT) | $462.17 | $487.20 | -5.14% | 12-30 vs 11-30 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| 테슬라 (TSLA) | $387.54 | $413.73 | -6.33% | 12-30 vs 11-30 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 삼성전자 | 176,100원 | 191,700원 | -8.14% | 12-30 vs 11-30 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,124,000원 | 1,237,000원 | -9.14% | 12-30 vs 11-30 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

- 📈 상위 **AMD (+10.58%)**: 12-17 하워드 루트닉 상무장관의 상원 청문회 옹호 발언과 트럼프 대통령의 대중 반도체 수출완화 시사로 반도체주 전반이 폭등(+9.30%·+11.60%)한 데 이어, 12-15 클라우드플레어와의 86억달러 규모 AI 인프라 계약·마이크론 실적 서프라이즈(12-17)가 겹치며 한 달 내내 변동성 속에서도 관심 종목 중 가장 많이 올랐다. ([2026-12-16](2026-12-16-NewsBriefing.md)·[2026-12-17](2026-12-17-NewsBriefing.md)·[2026-12-18](2026-12-18-NewsBriefing.md) 브리핑 참고)
- 📉 하위 **SK하이닉스 (-9.14%)**: 12-11·12-14 외국인 매도의 약 76%가 삼성전자·SK하이닉스에 집중되는 등 한 달 내내 외국인 순매도가 반복됐고, 번스타인의 메모리 가격 피크 전망(12-08)에 이어 월말(12-30)에는 신규 대중 반도체 장비 수출규제·증권사의 메모리 가격 전망 추가 하향까지 겹치며 관심 종목 중 가장 많이 내렸다. ([2026-12-09](2026-12-09-NewsBriefing.md)·[2026-12-21](2026-12-21-NewsBriefing.md) 브리핑, [kr.investing.com](https://kr.investing.com/news/assorted/article-2221255) 참고)

## 4. 이달의 주요 이슈 (최대 5건)
1. **엔비디아 CEO 거버넌스 위기 — 中 반도체 유출 인정·상원 청문회·SEC 조사, 주가 50%↓ 후 루트닉 옹호 발언에 극적 반등** — 12-02 황 CEO가 선서 증언에서 AI칩의 中 유출을 인정했다는 보도 이후 12-03 상원 은행위원회 청문회 출석, 12-04 10-Q 제출 연기·내부통제상 "중대한 미비점" 공시가 겹치며 주가가 10월 고점 대비 12-15 기준 50.2%까지 폭락(시총 2조9,000억달러 증발)했으나, 12-17 하워드 루트닉 상무장관의 상원 청문회 옹호 발언과 트럼프 대통령의 대중 반도체 수출완화 시사에 이틀간 약 13% 폭등하며 반등했다. ([2026-12-02](2026-12-02-NewsBriefing.md)·[2026-12-04](2026-12-04-NewsBriefing.md)·[2026-12-16](2026-12-16-NewsBriefing.md)·[2026-12-18](2026-12-18-NewsBriefing.md) 브리핑 참고)
2. **美 연준, 12월 FOMC서 0.25%p 추가 인상(4.00~4.25%) — 끈적한 물가에 매파 기조 유지, 10년물 금리 2001년來 첫 연말 5%대** — 연준은 12-09(현지) 기준금리를 0.25%p 올리며 "인플레이션이 여전히 높다"는 매파적 성명을 냈고, 12-30 공개된 의사록에서도 참석자 거의 전원이 추가 인상을 지지했다(18명 중 17명이 2027년말 금리를 현재보다 높게 전망). 끈적한 11월 CPI(코어 YoY +2.9%)·PPI 서프라이즈가 겹치며 10년물 국채금리가 5%를 넘어섰고, 2026년을 2001년 이후 처음으로 연말 10년물 금리 5%대에서 마칠 전망이다. ([2026-12-10](2026-12-10-NewsBriefing.md) 브리핑, [stockanalysis.com](https://stockanalysis.com/news/fed-minutes-december-2026/)·[stockanalysis.com](https://stockanalysis.com/news/10-year-treasury-yield-highest-year-end/) 참고)
3. **반도체 수출통제현대화법, 상·하원 통과 후 트럼프 서명 없이 1월1일 자동 발효 — 중국 반발** — 상원(12-20)·하원(12-21)이 대중 반도체 수출통제를 강화하고 동맹국에도 美 수준의 장비 통제를 요구하는 법안들을 잇따라 통과시켰다. 트럼프 대통령은 12-27 서명도 거부권 행사도 하지 않겠다는 입장을 밝혀 법안이 1월1일 자동 발효되게 됐고, 중국은 대응 조치를 예고했다. ([2026-12-21](2026-12-21-NewsBriefing.md)·[2026-12-28](2026-12-28-NewsBriefing.md)·[2026-12-30](2026-12-30-NewsBriefing.md) 브리핑 참고)
4. **테슬라-스페이스X 합병 협상 전격 결렬 — 테슬라 시총 1,680억달러 증발** — 두 회사는 12-07 "가격과 기타 조건에 합의하지 못해" 합병 협상을 종료한다고 각각 8-K 공시로 밝혔다. 테슬라는 특별위원회를 해산했고 주가가 당일 -10.36%를 포함해 그 주 -14.97%까지 밀렸다. ([2026-12-08](2026-12-08-NewsBriefing.md)·[2026-12-12](2026-12-12-NewsBriefing.md) 브리핑 참고)
5. **국내 증시, 月초 증시안정펀드發 랠리와 외국인 연속 순매도·美발 충격 사이 롤러코스터** — 12-01 금융위원회의 증시안정펀드 확충·외국인 순매수(4거래일 연속)에 코스피가 매수 사이드카까지 발동하며 급등했으나, 12-04 OpenAI 매출 정체·美 고용쇼크가 겹친 매도 사이드카로 급락 반전했다. 12-11에도 美발 AI 데이터센터 자금조달 우려로 매도 사이드카가 재차 발동(코스피 -5.36%)됐고, 외국인은 월말까지 간헐적으로 두 자릿수 거래일 연속 순매도를 이어가며 변동성이 한 달 내내 이어졌다. ([2026-12-01](2026-12-01-NewsBriefing.md)·[2026-12-05](2026-12-05-NewsBriefing.md)·[2026-12-14](2026-12-14-NewsBriefing.md) 브리핑 참고)

## 5. 다음 달 일정·주목 포인트
| 날짜 (KST) | 일정 | 출처 |
|---|---|---|
| 01-01 (금) | 신정 — 국내·美 증시 모두 휴장 | [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), [investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/) |
| 01-01 (금) 11:00 (추정) | 한국 2026년 연간 및 12월 수출입동향(잠정) | 확인 필요 (산업통상부·관세청 원문이 네트워크 허용 목록 밖) |
| 01-07 (목) 22:30 | 美 11월 국제무역수지(상품·서비스) | [bea.gov](https://www.bea.gov/news/schedule) |
| 01-08 (금) 22:30 | 美 12월 고용보고서(비농업고용·실업률) | [bls.gov](https://www.bls.gov/schedule/2027/01_sched.htm) |
| 01-13 (수) 22:30 | 美 12월 CPI | [bls.gov](https://www.bls.gov/schedule/2027/01_sched.htm) |
| 01-14 (목) 22:30 | 美 12월 PPI | [bls.gov](https://www.bls.gov/schedule/2027/01_sched.htm) |
| 01-14 (목) (시각 확인 필요) | 한국은행 금융통화위원회 — 2027년 첫 기준금리 결정 (직전 11-26 3.25%로 인상) | [tradingeconomics.com](https://tradingeconomics.com/south-korea/interest-rate) |
| 01-18 (월) | Martin Luther King Jr. Day — 美 증시 휴장 | [investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/) |
| 01-28 (목) 04:00 (현지 01-26~27 FOMC, 결과는 01-27 14:00 ET 발표 예정) | FOMC 기준금리 결정 (시장은 약 83~85% 확률로 추가 인상 반영 중) | [federalreserve.gov](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm), 컨센서스 [stockanalysis.com](https://stockanalysis.com/news/10-year-treasury-yield-highest-year-end/) |
| 01-27 (수) | 마이크로소프트·테슬라 실적 발표(추정) | [stockanalysis.com](https://stockanalysis.com/stocks/msft/), [stockanalysis.com](https://stockanalysis.com/stocks/tsla/) |
| 01-28 (목) | 애플·SK하이닉스 실적 발표(추정) | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/), [2026-12-13 브리핑](2026-12-13-NewsBriefing.md) |
| 01-28 (목) 22:30 | 美 4분기·2026년 연간 GDP 속보치, 12월 개인소득·PCE 물가지수 | [bea.gov](https://www.bea.gov/news/schedule) |
| 01-29 (금) | 美 4분기 고용비용지수(ECI) | [bls.gov](https://www.bls.gov/schedule/2027/01_sched.htm) |

<sub>AMD(차기 실적 추정 02-02)·알파벳(02-03)·삼성전자(02-04)는 모두 1월 밖이라 표에서 제외했다([2026-12-20 브리핑](2026-12-20-NewsBriefing.md) 참고). 반도체 수출통제현대화법은 1월1일 美 현지시각 기준 트럼프 대통령의 서명 없이 발효되며([stockanalysis.com](https://stockanalysis.com/news/trump-lets-chip-export-bill-become-law/), 12-27), 삼성전자·SK하이닉스의 中공장 美산 장비 반입 연례 허가 2027년분 갱신 여부는 이번 조회에서 확인되지 않아 "확인 필요"로 남긴다([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2219999), 12-29 참고).</sub>

**시장에서 주목하는 변수 (최대 3개)**
- 시장에서는 반도체 수출통제현대화법이 1월1일 발효된 이후 실제 집행 범위와 중국의 대응 조치(희토류 수출 금지 검토 등 보도됨)에 주목하고 있다. ([stockanalysis.com](https://stockanalysis.com/news/trump-lets-chip-export-bill-become-law/), 12-27)
- 시장에서는 1월26~27일 FOMC에서 연준이 추가 금리 인상에 나설지에 주목하고 있다(시장은 약 83~85% 확률로 인상을 가격에 반영 중). ([stockanalysis.com](https://stockanalysis.com/news/10-year-treasury-yield-highest-year-end/), 12-29)
- 시장에서는 상원 은행위원회가 요구한 엔비디아 이사회 의장 등 관계자들의 1월 공개 증언에서 어떤 내용이 나올지에 주목하고 있다. ([2026-12-21 브리핑](2026-12-21-NewsBriefing.md) 참고)

<sub>5번 섹션은 확인된 일정과 출처가 있는 제3자 예상치만 담았습니다. 자체 전망은 6번 섹션에만 있습니다.</sub>

## 6. 다음 달 전망 (자체 판단)
**직전 전망 점검:** 직전 월간 브리핑([2026-11-30](../November/2026-11-30-NewsBriefing-Monthly.md))의 전망 13건(상승 우세 2건[애플·테슬라]·하락 우세 2건[나스닥·엔비디아]·방향성 불분명 9건[코스피·코스닥·S&P500·마이크로소프트·AMD·알파벳·스페이스X·삼성전자·SK하이닉스], 월간 밴드 ±2%, 기간 12월)을 11-30→12-30 종가로 점검한 결과(값은 위 2·3번 참고, 엔비디아는 $152.55→$136.67로 -10.41%, [stockanalysis.com](https://stockanalysis.com/stocks/nvda/history/)) 적중 3건(KOSPI -0.83%·S&P500 -0.18%는 모두 "방향성 불분명"의 ±2% 밴드 안에 들어 적중, 엔비디아 -10.41%는 "하락 우세"와 일치), 빗나감 10건(코스닥 +5.78%·마이크로소프트 -5.14%·알파벳 -4.44%·스페이스X +9.48%·삼성전자 -8.14%·SK하이닉스 -9.14%는 모두 "방향성 불분명"의 ±2% 밴드를 벗어났고, 나스닥 +1.02%는 "하락 우세" 예측과 반대 방향으로, 애플 -3.96%·테슬라 -6.33%는 "상승 우세" 예측과 반대 방향으로, AMD +10.58%도 "방향성 불분명"의 ±2% 밴드를 크게 벗어났다), 판단 보류 0건. 11월 말 시점에는 엔비디아 CEO 리더십 위기가 일단 진정되는 국면으로 보고 대부분 방향성 불분명·상승 우세로 전망했으나, 실제로는 12월 한 달 내내 테슬라-스페이스X 합병 결렬·연준의 매파적 긴축·엔비디아 CEO 2차 스캔들(中 반도체 유출 인정)·반도체 수출통제법 공방이 연쇄적으로 겹치며 대부분 대상에서 예상 밴드를 크게 벗어나거나 반대 방향으로 나타났다. 하락 우세로 봤던 엔비디아만 큰 폭 하락과 방향이 일치했다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 방향성 불분명 | 1월 | 상승: 애플이 모바일 D램 공급부족 속에 삼성전자에 기존보다 약 30% 높은 가격을 지급하기로 합의하는 등 메모리 업체의 가격 전가력이 확인됐다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2220848), 12-30)<br>하락: 반도체 수출통제현대화법이 1월1일 발효되고, 증권사들의 메모리 가격 전망 하향 조정이 12월 내내 반복됐다 ([kr.investing.com](https://kr.investing.com/news/assorted/article-2221255), 12-31; [2026-12-09 브리핑](2026-12-09-NewsBriefing.md) 참고) | 삼성전자·SK하이닉스의 中공장 장비 반입 연례 허가가 12-31 만료되는데 2027년분 갱신 소식이 아직 확인되지 않아, 결과에 따라 변동성이 커질 수 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2219999), 12-29) | 낮음 — 상승·하락 근거가 팽팽함 |
| KOSDAQ | 방향성 불분명 | 1월 | 상승: 반도체 비중이 큰 코스닥이 12월 한 달 +5.78%로 코스피 대비 선방했고, 모바일 D램 가격 인상 등 메모리 공급부족에 따른 가격 전가력이 반도체 밸류체인 전반에 우호적일 수 있다 (본문 2·4번 섹션)<br>하락: 반도체 장비주 비중이 큰 코스닥 특성상 수출통제법 발효·中공장 장비 허가 불확실성에 코스피보다 민감하게 반응해온 전례가 있다 ([2026-12-28 브리핑](2026-12-28-NewsBriefing.md) 참고) | 12월 한 달 외국인 매도가 반복되는 가운데서도 코스닥이 코스피보다 선방한 전례가 있어 저항력이 있을 수 있다 (본문 2번 섹션) | 낮음 — 상승·하락 근거가 팽팽함 |
| S&P 500 | 하락 우세 | 1월 | 1. 12월 FOMC 의사록에서 참석자 거의 전원이 추가 인상을 지지했고(18명 중 17명이 2027년말 금리를 현재보다 높게 전망), 1월26~27일 FOMC에서 시장은 약 83~85% 확률로 추가 인상을 반영하고 있다 ([stockanalysis.com](https://stockanalysis.com/news/fed-minutes-december-2026/), 12-30; [stockanalysis.com](https://stockanalysis.com/news/10-year-treasury-yield-highest-year-end/), 12-29)<br>2. 10년물 국채금리가 5%를 웃돌며 2026년을 2001년 이후 처음으로 연말 5%대에서 마칠 전망이라, 밸류에이션 부담이 해를 넘겨서도 이어질 수 있다 ([stockanalysis.com](https://stockanalysis.com/news/10-year-treasury-yield-highest-year-end/), 12-29) | 5대 빅테크의 2027년 설비투자가 1조2,000억달러에 이를 것이라는 분석(FT)이 나오는 등 AI 투자 확대 기대는 유지되고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 보도, 12-30) | 보통 — 독립적 하락 근거 2개(매파적 FOMC 의사록·1월 추가 인상 가능성, 국채금리 5%대 장기화)가 있으나 AI 설비투자 확대 기대가 반대 요인으로 있음 |
| NASDAQ | 하락 우세 | 1월 | 1. 반도체 수출통제현대화법이 1월1일 발효되며 반도체 비중이 큰 나스닥에 규제 불확실성이 새해까지 이어진다 ([stockanalysis.com](https://stockanalysis.com/news/trump-lets-chip-export-bill-become-law/), 12-27)<br>2. 알파벳이 Gemini 해킹을 "중대 사안"으로 공시한 데 이어 2월9일 빅테크 AI 규제 청문회가 예고돼 대형 기술주 전반에 규제 리스크가 부각되고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 CNBC·TipRanks 기사, 12-30) | 12월 한 달 AMD(+10.58%)·스페이스X(+9.48%)가 반도체 수출완화 기대·AI 인프라 투자 확대에 힘입어 관심 종목 중 가장 많이 올라, 업종 모멘텀 자체는 아직 살아있다 (본문 3번 섹션) | 보통 — 독립적 하락 근거 2개(수출통제법 발효, AI 규제 리스크 부각)가 있으나 12월 반도체주 상승 모멘텀이 반대 요인으로 있음 |
| 애플 (AAPL) | 방향성 불분명 | 1월 | 상승: 2026년 매그니피센트7 중 상승한 3개 종목 중 하나로 꼽혔고, 하드웨어 수요 회복·제품 경쟁력을 근거로 한 유망주 재평가 흐름이 이어지고 있다 ([2026-12-30 브리핑](2026-12-30-NewsBriefing.md) 참고)<br>하락: 모바일 D램 가격을 삼성전자에 기존보다 약 30% 더 주기로 합의해 부품 원가 부담이 커질 수 있고, 12월 한 달로는 -3.96% 내렸다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2220848), 12-30; 본문 3번 섹션) | 가격 합의는 공급 안정성을 확보한 결과이기도 해, 원가 부담이 공급 리스크 해소로 상쇄될 수 있다 (같은 출처) | 낮음 — 상승·하락 근거가 팽팽함 |
| 알파벳 (GOOGL) | 하락 우세 | 1월 | 1. Gemini 코드 유출 사고를 "중대 사안"으로 공시했으나 구체적 이유를 밝히지 않아 불확실성이 새해까지 이어지고 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 CNBC 기사, 12-30)<br>2. 머스크·올트먼·아모데이 등이 출석할 2월9일 빅테크 AI 규제 청문회를 앞두고 규제 리스크가 부각됐고, 12월 한 달로도 -4.44% 내렸다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 TipRanks 기사, 12-30) | 로이터는 구글이 2027년 자체 AI 칩(TPU) 생산량을 엔비디아와 맞먹는 수준으로 늘릴 수 있다고 보도해, AI 경쟁력에 대한 긍정적 평가도 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 TipRanks(Reuters 인용) 기사, 12-30) | 보통 — 독립적 하락 근거 2개(공시 불확실성 지속, 의회 청문회발 규제 리스크·12월 하락)가 있으나 TPU 생산 확대 기대가 반대 요인으로 있음 |
| 마이크로소프트 (MSFT) | 방향성 불분명 | 1월 | 상승: 5대 빅테크의 2027년 설비투자가 1조2,000억달러에 이를 것이라는 분석(FT)에 마이크로소프트도 포함돼 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 보도, 12-30)<br>하락: AI 책임자 무스타파 술레이만이 2027년이 "인류와 AI의 싸움"이 될 수 있다고 경고하는 등 신중한 메시지가 이어졌고, 12월 한 달로도 -5.14% 내렸다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 Barron's·TheFly 기사, 12-30) | 나델라 CEO에 이어 술레이만까지 신중론을 펴는 것은 과도한 기대를 낮추려는 선제적 메시지일 수 있어, 실제 주가 영향은 제한적일 수 있다 (같은 출처) | 낮음 — 상승·하락 근거가 팽팽함 |
| AMD | 하락 우세 | 1월 | 1. 10년물 국채금리 급등이 반도체·메모리주 전반을 짓눌렀다는 평가(Barron's)가 있었고, 반도체 수출통제현대화법이 1월1일 발효되며 대중 반도체 관련 불확실성이 새해까지 이어진다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Barron's 기사, 12-29~30; [stockanalysis.com](https://stockanalysis.com/news/trump-lets-chip-export-bill-become-law/), 12-27)<br>2. 12월 한 달로는 +10.58%로 관심 종목 중 가장 많이 올라, 단기 과열에 따른 되돌림 가능성도 있다 (본문 3번 섹션) | OpenAI가 'Voyager' 프로그램 승인 기업으로 AMD를 선정했고, 웰스파고는 2027년 컴퓨트·메모리 최선호 칩주로 꼽은 바 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사, 12-21·12-17) | 보통 — 독립적 하락 근거 2개(금리발 반도체 약세·수출통제법 발효, 12월 급등에 따른 되돌림 가능성)가 있으나 OpenAI Voyager 참여·웰스파고 최선호주 선정이 반대 요인으로 있음 |
| 테슬라 (TSLA) | 방향성 불분명 | 1월 | 상승: 로이터는 테슬라가 유럽 판매 증가에 힘입어 3년 만에 연간 인도량 증가를 기록할 것으로 보인다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 Reuters 기사, 12-30)<br>하락: NHTSA의 전동 도어핸들 결함 조사가 370만대로 확대됐고, 12월 한 달로도 -6.33% 내렸다(테슬라-스페이스X 합병 결렬 여파) ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 TipRanks 기사, 12-30; 본문 3·4번 섹션) | 앤스로픽이 스페이스X·테슬라의 Claude 접근을 끊었다는 보도로 AI 협력 관련 불확실성이 새로 불거졌으나, 12-30 종가 기준으로는 오히려 +0.86% 상승 반응을 보였다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/), 12-30) | 낮음 — 상승·하락 근거가 팽팽함 |
| 스페이스X (SPCX) | 하락 우세 | 1월 | 1. 뉴욕타임스는 스페이스X가 앤스로픽 Claude를 몰래 활용해 Grok을 학습시켰다고 보도했고, 앤스로픽은 이에 접근을 차단한 것으로 전해졌다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 Reuters 기사, 12-30)<br>2. 보도 당일 12-30 -2.27% 하락하며 시장이 이미 부정적으로 반응했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/), 12-30) | 머스크는 보도를 반박하며 장기 앤스로픽 계약을 체결했다고 밝혔고, 12월 한 달로는 +9.48%로 관심 종목 중 두 번째로 많이 올라 모멘텀 자체는 살아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 TheFly·TipRanks 기사, 12-30; 본문 3번 섹션) | 보통 — 독립적 하락 근거 2개(앤스로픽 계약 위반 보도, 당일 주가 하락 반응)가 있으나 머스크의 반박·12월 상승 모멘텀이 반대 요인으로 있음 |
| 삼성전자 | 방향성 불분명 | 1월 | 상승: 애플이 모바일 D램 공급부족 속에 기존보다 약 30% 높은 가격을 지급하기로 합의했고, SK하이닉스도 비슷한 수준의 인상을 협의 중인 것으로 전해져 메모리 가격 전가력이 확인됐다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2220848), 12-30)<br>하락: 신규 대중 반도체 장비 수출규제·증권사의 메모리 가격 전망 하향이 겹쳤고, 12월 한 달로도 -8.14% 내렸다 ([kr.investing.com](https://kr.investing.com/news/assorted/article-2221255), 12-31; 본문 2번 섹션) | 시안 낸드 공장의 美산 장비 반입 연례 허가가 12-31 만료되는데 2027년분 갱신 소식이 아직 확인되지 않아, 결과에 따라 변동성이 커질 수 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2219999), 12-29) | 낮음 — 모바일 D램 가격 상승(상승 근거)과 수출규제·12월 하락폭(하락 근거)이 팽팽함 |
| SK하이닉스 | 방향성 불분명 | 1월 | 상승: SK하이닉스도 모바일 D램 가격을 고객사와 협의해 인상하는 방안을 추진 중인 것으로 전해졌고, ASML에 약 65억3,000만유로 규모 DUV 스캐너를 추가 발주하며 2028년까지 장비 투자를 이어가기로 했다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2220848), 12-30; [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-news), 12-30)<br>하락: 신규 대중 반도체 장비 수출규제·증권사의 메모리 가격 전망 하향이 겹쳤고, 12월 한 달로는 -9.14%로 관심 종목 중 가장 많이 내렸다 ([kr.investing.com](https://kr.investing.com/news/assorted/article-2221255), 12-31; 본문 2·3번 섹션) | 우시 D램·다롄 낸드 공장의 美산 장비 반입 연례 허가가 12-31 만료되는데 2027년분 갱신 소식이 아직 확인되지 않아, 결과에 따라 변동성이 커질 수 있다 ([kr.investing.com](https://kr.investing.com/news/stock-market-news/article-2219999), 12-29) | 낮음 — 모바일 D램 가격 상승·장비 투자 지속(상승 근거)과 수출규제·12월 최대 낙폭(하락 근거)이 팽팽함 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
