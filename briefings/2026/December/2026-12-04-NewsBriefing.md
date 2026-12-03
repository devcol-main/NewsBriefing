# 📈 2026-12-04 (금) 아침 브리핑

> 생성 07:45 KST · 정보 요약용이며 투자 권유가 아닙니다.

## 1. 한눈에 (3줄)
- 전 거래일(12-03) 국내 증시는 외국인(7,467억원)·기관(7,321억원) 쌍끌이 순매수에도 개인이 2조4,043억원을 순매도(이번 주 나흘간 누적 약 7조5,156억원)했지만 코스피가 +3.17%(5,518.27, 6거래일 연속 상승)로 한 달여 만에 5,500선을 회복했고, 코스닥도 +3.27%(756.13)로 동반 급등했다. 美 증시는 엔비디아 젠슨 황 CEO의 상원 청문회·빅테크 암호화 전환 촉구 속에서도 S&P500 +0.06%(7,405.98)·나스닥(종합) +0.34%(24,773.02)로 혼조 속 소폭 올랐다.
- 관심 종목 중 AMD(+7.14%, 반도체 업체 성장 전망·수요 신호 주목)·SK하이닉스(+3.56%, 美 마이크론·SK하이닉스 ADR 동반 급등)·삼성전자(+2.81%)·테슬라(+0.04%)·알파벳(+0.03%, Waymo 1,400억달러 텐더오퍼 논의)은 올랐고, 마이크로소프트(−1.98%, NSA 양자컴퓨팅 경고에 빅테크 포스트퀀텀 암호화 전환 촉구)·애플(−1.17%, 사이버보안 우려·아이폰 듀오 초기 판매 둔화 보도)·스페이스X(−0.81%)·엔비디아(−0.76%, 황 CEO 선서 증언서 AI칩 中 유출 인정)는 내렸다.
- 오늘(12-04) 美 11월 비농업고용보고서가 22:30 KST(08:30 ET)에 발표된다. 관심 종목 실적 발표나 국내·美 증시 휴장은 오늘로 확인되지 않았다.

## 2. 지수
| 지수 | 종가 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| KOSPI | 5,518.27 | +3.17% | 12-03 종가 | [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) |
| KOSDAQ | 756.13 | +3.27% | 12-03 종가 | [kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data) |
| S&P 500 | 7,405.98 | +0.06% | 12-03 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/) |
| NASDAQ | 24,773.02 | +0.34% | 12-03 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/%5EIXIC/history/) |

<sub>국내·美 모두 오늘(12-04)·전 거래일(12-03)은 정상 개장이다(국내·美 모두 12-03~12-04 휴장 없음, [investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-04 조회). 등락률은 모두 12-02 종가(KOSPI 5,348.86·KOSDAQ 732.20, [kr.investing.com](https://kr.investing.com/indices/kospi-historical-data) 등; S&P500 7,401.26·NASDAQ 24,689.01, [Yahoo Finance](https://finance.yahoo.com/quote/%5EGSPC/history/))와 위 12-03 종가를 `python3 -c`로 직접 계산해 각 출처 히스토리 표의 표시 등락률과 일치함을 확인. S&P500은 [investing.com](https://www.investing.com/indices/us-spx-500-historical-data) 교차 확인 결과 7,405.87(+0.06%)로 Yahoo Finance(7,405.98·+0.06%)와 소수점 수준 불일치가 있을 뿐 등락률은 동일. NASDAQ은 [investing.com](https://www.investing.com/indices/nasdaq-composite-historical-data) 교차 확인 결과 24,773.02(+0.34%)로 완전히 일치. 코스피·코스닥은 [알파경제 기사](https://kr.investing.com/news/stock-market-news/article-2197711)(12-03 17:17, 코스피 169.41p·+3.17%·5,518.27, 코스닥 756.13·+3.27%)와 [EBN 기사](https://kr.investing.com/news/stock-market-news/article-2197663)(12-03 16:17, 개인 2.4043조원 순매도, 5,500선 안착) 보도 내용과 일치함을 확인.</sub>

## 2-1. 현금·환율
| 항목 | 값 | 등락 | 기준 | 출처 |
|---|---|---|---|---|
| 달러 인덱스 (DXY) | 105.06 | +0.21% | 12-03 종가 (ET) | [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/) |
| USD/JPY | 160.35 | −0.63% | 12-03 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-03?from=USD&to=JPY,KRW) |
| USD/KRW | 1,321.50 | −0.44% | 12-03 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-03?from=USD&to=JPY,KRW) |
| JPY/KRW (100엔) | 824.14 | +0.18% | 12-03 ECB 기준환율 | [Frankfurter/ECB](https://api.frankfurter.dev/v1/2026-12-03?from=JPY&to=KRW) |

<sub>등락은 12-02 값(DXY 104.84, [Yahoo Finance](https://finance.yahoo.com/quote/DX-Y.NYB/history/); USD/JPY 161.36·USD/KRW 1,327.39, [Frankfurter 12-02](https://api.frankfurter.dev/v1/2026-12-02?from=USD&to=JPY,KRW); JPY/KRW 822.64, [JPY 기준](https://api.frankfurter.dev/v1/2026-12-02?from=JPY&to=KRW))과 비교해 `python3 -c`로 계산. DXY는 교차 확인한 [investing.com](https://www.investing.com/indices/usdollar-historical-data)에서도 105.06(+0.21%)로 완전히 일치.</sub>

## 3. 관심 종목
**나스닥 시총 Top 3** (조회 시각 기준, 기준일 표기 없음): 1. 애플($5.04T) · 2. 엔비디아($3.64T) · 3. 알파벳($3.59T) ([stockanalysis.com](https://stockanalysis.com/list/nasdaq-stocks/)) — 엔비디아가 12-03 반등하며 알파벳과 다시 순위가 바뀜(12-03 브리핑까지는 애플·알파벳·엔비디아 순).

| 종목 | 종가 | 등락 | 기준 | 한 줄 메모 | 출처 |
|---|---|---|---|---|---|
| 애플 (AAPL) | $346.85 | −1.17% | 12-03 종가 | NSA의 양자컴퓨팅 경고에 따른 사이버보안 우려 확산과 아이폰 듀오 초기 판매량이 삼성 Z Fold8에 추격당한다는 보도(Counterpoint 집계)가 겹치며 내렸다 | [stockanalysis.com](https://stockanalysis.com/stocks/aapl/history/) |
| 엔비디아 (NVDA) | $150.57 | −0.76% | 12-03 종가 | 젠슨 황 CEO가 상원 은행위원회 청문회(약 3시간) 선서 증언에서 AI칩의 中 유출을 인정했고, 상원의원들이 추가 조사·소환장을 요구했다 | [stockanalysis.com](https://stockanalysis.com/stocks/nvda/history/) |
| AMD | $490.43 | +7.14% | 12-03 종가 | Invezz는 AMD·인텔 주가가 반도체 업체들의 새 성장 전망·수요 신호에 투자자들이 주목하며 올랐다고 보도했다(개장 전엔 하락 예상이었으나 반전) | [stockanalysis.com](https://stockanalysis.com/stocks/amd/history/) |
| 알파벳 (GOOGL) | $291.71 | +0.03% | 12-03 종가 | 자회사 Waymo가 1,400억달러 밸류에이션의 지분 공개매수(텐더오퍼)를 논의 중이라는 블룸버그 보도가 있었으나, 빅테크 전반의 사이버보안 경고 이슈에 상승분을 대부분 반납했다 | [stockanalysis.com](https://stockanalysis.com/stocks/googl/history/) |
| 마이크로소프트 (MSFT) | $467.11 | −1.98% | 12-03 종가 | NSA의 양자컴퓨팅 경고에 Anthropic·애플 등과 함께 포스트퀀텀 암호화 전환을 촉구했고, 빅테크 전반 약세 속에 내렸다 | [stockanalysis.com](https://stockanalysis.com/stocks/msft/history/) |
| 테슬라 (TSLA) | $424.76 | +0.04% | 12-03 종가 | 이사회 의장 로빈 데놈이 주주총회에서 스페이스X와의 합병이 "아직 보장할 수 없다"고 밝혔으나, 크리스마스 전 타결을 목표로 논의가 진전되고 있다고 전해졌다 | [stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/) |
| 스페이스X (SPCX) | $138.74 | −0.81% | 12-03 종가 | 테슬라와의 합병 논의 진전 소식이 있었으나, 아마존이 블루오리진과 뉴글렌 로켓 120회 발사 계약을 체결했다는 보도에 경쟁 우려가 겹쳤다 | [stockanalysis.com](https://stockanalysis.com/stocks/spcx/history/) |
| 삼성전자 | 201,000원 | +2.81% | 12-03 종가 | 외국인·기관 쌍끌이 매수 속 코스피 랠리에 동참했고, 삼성파운드리 8나노 공정으로 생산한 네덜란드 스타트업 유클리드(Euclyd)의 AI칩이 10주 만에 거대언어모델(LLM) 구동에 성공했다는 보도(더구루, 삼성 벤처펀드가 이 회사 시리즈A에 공동 투자)도 있었다 | [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data) |
| SK하이닉스 | 1,337,000원 | +3.56% | 12-03 종가 | 같은 배경 속에 美 증시에서 마이크론(+5.78%)·SK하이닉스 ADR(+6.88%)이 동반 급등한 메모리 반도체 강세도 더해졌다 | [kr.investing.com](https://kr.investing.com/equities/sk-hynix-inc-historical-data) |

<sub>개별 종목 등락률은 12-02 종가(애플 $350.95·엔비디아 $151.72·AMD $457.75·알파벳 $291.63·마이크로소프트 $476.54·테슬라 $424.59·스페이스X $139.87, 모두 [stockanalysis.com history](https://stockanalysis.com/stocks/aapl/history/) 등 각 종목 히스토리 페이지; 삼성전자 195,500원·SK하이닉스 1,291,000원, [kr.investing.com](https://kr.investing.com/equities/samsung-electronics-co-ltd-historical-data))와 위 12-03 종가를 `python3 -c`로 직접 계산해 각 출처 페이지의 표시 등락률과 일치함을 확인. 나스닥 Top3 순위는 조회 시각 기준이며 종가 기준일 표기는 페이지에 없음. 알파벳은 watchlist 3번과 중복돼 별도 행을 추가하지 않고 Top3 자리에서 한 번만 표기.</sub>

## 4. 주요 뉴스 (최대 5건)
1. **코스피·코스닥, 외국인·기관 쌍끌이 매수에 6거래일 연속 상승 — 한 달여 만에 5500선 회복** — 외국인(7,467억원)·기관(7,321억원)이 동반 순매수한 반면 개인은 2조4,043억원을 순매도(이번 주 나흘간 누적 약 7조5,156억원)했는데도 코스피는 169.41포인트(+3.17%) 오른 5,518.27로 마감해 6거래일 연속 상승(11-25 저점 대비 17.47% 반등)했고, 코스닥도 +3.27%(756.13) 올랐다. 대형 반도체주 반등과 美 하원의 전력망 등 에너지 인프라 승인 가속 법안 통과에 전력설비주(HD현대일렉트릭 +20.08%)도 급등했다. ([알파경제(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2197711), 12-03 17:17; [EBN(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2197663), 12-03 16:17)
2. **엔비디아 황 CEO, 상원 청문회서 AI칩 中 유출 인정 — 추가 조사·소환장 요구** — 젠슨 황 CEO가 상원 은행위원회 약 3시간 청문회에서 선서 증언으로 엔비디아 AI칩의 中 유출을 인정했고, NYT는 의원들이 거듭 질문에 답변을 더듬었다고 전했다. 여러 상원의원이 추가 질의·소환장을 요구했고, 황 CEO는 밀수 방지를 위한 4단계 계획을 공개했다. ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 NYT·CNBC 기사, 12-03)
3. **빅테크, NSA 양자컴퓨팅 경고에 포스트퀀텀 암호화 전환 촉구 — 기술주 동반 약세** — 마이크로소프트·애플·Anthropic·아마존·구글 등이 AI發 보안 위험에 대응해 포스트퀀텀 암호화로의 전환을 서둘러야 한다는 美 국가안보국(NSA) 경고에 동참을 촉구했고, 이 영향으로 메타·마이크로소프트·알파벳·아마존 주가가 12-03 동반 하락했다. 반대로 사이버보안 관련주는 상승했다. ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 CNBC·MarketWatch 기사, 12-03)
4. **테슬라·스페이스X 합병, "크리스마스 전 타결" 목표로 논의 속도 — 아직 미확정** — 테슬라 이사회 의장 로빈 데놈은 주주총회에서 스페이스X와의 합병을 "아직 보장할 수 없다"고 밝혔으나, CNBC·TheFly는 양사가 크리스마스 전 합의를 목표로 논의에 속도를 내고 있다고 전했다. ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 CNBC·TheFly 기사, 12-03)
5. **美 메모리 반도체주 동반 급등 — 마이크론 +5.78%·SK하이닉스 ADR +6.88%, 엔비디아는 청문회 속 하락** — 12-03(현지) 美 증시에서 마이크론이 골드만삭스의 투자의견 상향(중립→매수)에 5.78% 올라 $761.10로, SK하이닉스 ADR은 6.88% 올라 $140.42로 마감했다. 필라델피아 반도체지수(SOX)는 3.90% 올라 1만선을 회복했다. 반면 엔비디아는 상원 청문회 여파로 장중 $146.10까지 밀렸다가 일부 회복해 −0.76%로 마감했다. ([시티타임스(kr.investing.com 게재)](https://kr.investing.com/news/assorted/article-2198943), 12-04 07:28)

## 5. 오늘 일정
- 美 11월 비농업고용보고서(고용지표)는 12-04(금) 22:30 KST(08:30 ET) 발표된다 ([bls.gov](https://www.bls.gov/schedule/), 12-04 조회)
- 한국 쪽 오늘로 확인된 주요 경제지표 발표 일정은 찾지 못해 "확인 필요"다 (investing.com·kr.investing.com 경제캘린더가 날짜 선택 UI 기반이라 12-04 항목이 정적 조회로 확인되지 않음, 12-04 조회)
- 애플·엔비디아·알파벳·AMD·마이크로소프트·테슬라·스페이스X·삼성전자·SK하이닉스의 실적 발표·주주총회 등 오늘로 확인된 일정은 없다 (각 종목 stockanalysis.com·kr.investing.com 페이지 확인, 12-04; 삼성전자 차기 실적 발표는 2027-02-04로 명시됨)
- 국내·美 증시 휴장 없음(오늘) ([investing.com 휴장일 캘린더](https://www.investing.com/holiday-calendar/), [kr.investing.com 휴장일 캘린더](https://kr.investing.com/holiday-calendar/), 12-04 조회)

## 6. 전망 (자체 판단)
**직전 전망 점검:** 직전 일일 브리핑([2026-12-03](2026-12-03-NewsBriefing.md))의 전망(기간 12-03~12-04, 13건)을 12-02→12-03 종가로 점검한 결과(값은 위 2·2-1·3번 참고) 적중 5건(S&P500 +0.06%는 "방향성 불분명"의 ±0.5% 밴드 안에 들어 적중, 엔비디아 −0.76%는 "하락 우세"와 일치, 테슬라 +0.04%는 "방향성 불분명"의 ±0.5% 밴드 안에 들어 적중, 삼성전자 +2.81%·SK하이닉스 +3.56%는 모두 "상승 우세"와 일치), 빗나감 8건(KOSPI +3.17%·KOSDAQ +3.27%·AMD +7.14%는 모두 "방향성 불분명"의 ±0.5% 밴드를 벗어났고, 나스닥 +0.34%는 "하락 우세" 예측과 반대 방향으로, 애플 −1.17%는 "방향성 불분명"의 ±0.5% 밴드를 벗어났으며, 알파벳 +0.03%는 "하락 우세" 예측과 반대 방향으로, 마이크로소프트 −1.98%는 "상승 우세" 예측과 반대 방향으로, 스페이스X −0.81%는 "상승 우세" 예측과 반대 방향으로 나타났다), 판단 보류 0건. 12-03 아침 전망 시점에는 엔비디아를 둘러싼 中 유출 의혹이 반도체 밸류체인 전반에 부담을 줄 것으로 봤으나, 외국인·기관의 쌍끌이 매수가 예상보다 강하게 이어지며 국내 지수가 큰 폭으로 올랐고, AMD·메모리주 강세·NSA 암호화 이슈 등 예상 밖의 개별 변수가 겹치며 다수 대상에서 전망과 다른 방향 또는 큰 폭의 벗어남이 나타났다.

| 대상 | 방향 | 기간 | 판단 근거 (출처) | 반대 요인 | 확신도 |
|---|---|---|---|---|---|
| KOSPI | 상승 우세 | 12-04~12-05 | 1. 외국인(7,467억원)·기관(7,321억원)이 12-03에도 쌍끌이 순매수를 이어가며 코스피가 6거래일 연속 상승했다 ([EBN(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2197663))<br>2. 美 증시에서 마이크론(+5.78%)·SK하이닉스 ADR(+6.88%) 등 메모리 반도체주가 12-03(현지) 동반 급등(필라델피아 반도체지수 +3.90%)해 반도체 밸류체인 투자심리가 개선됐다 ([시티타임스(kr.investing.com 게재)](https://kr.investing.com/news/assorted/article-2198943)) | 개인은 12-03 2조4,043억원(이번 주 나흘간 누적 약 7조5,156억원)을 순매도해 단기 급등에 따른 차익실현 압력이 쌓이고 있다 ([EBN(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2197663)) | 보통 — 독립적 상승 근거 2개(쌍끌이 매수 지속, 美 메모리주 강세)가 있으나 개인 대규모 차익매도가 반대 요인으로 있음 |
| KOSDAQ | 상승 우세 | 12-04~12-05 | 1. 코스닥도 12-03 같은 쌍끌이 매수 속에 +3.27% 올랐다 ([kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data))<br>2. 美 메모리 반도체주 동반 강세(마이크론 +5.78%·SK하이닉스 ADR +6.88%)가 코스닥 반도체 밸류체인에도 긍정적으로 작용할 수 있다 ([시티타임스(kr.investing.com 게재)](https://kr.investing.com/news/assorted/article-2198943)) | 코스닥은 이미 12-03 +3.27% 오른 뒤라 단기 과열에 따른 되돌림 가능성이 있다 ([kr.investing.com](https://kr.investing.com/indices/kosdaq-historical-data)) | 보통 — 독립적 상승 근거 2개(쌍끌이 매수 지속, 美 메모리주 강세)가 있으나 단기 과열 우려가 반대 요인으로 있음 |
| S&P 500 | 방향성 불분명 | 12-04~12-05 | 상승: 11월 ISM 비제조업(서비스업) PMI가 55.8로 예상(54.6)을 웃돌며 확장세를 보였다 ([investing.com 경제캘린더](https://www.investing.com/economic-calendar/))<br>하락: 마이크로소프트·알파벳·아마존·메타 등 대형 기술주가 12-03 NSA의 양자컴퓨팅 경고에 따른 사이버보안 우려로 동반 하락했다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 CNBC·MarketWatch 기사) | ISM 서비스업 PMI 서프라이즈와 대형 기술주 약세가 동시에 나타나 어느 한쪽으로 해석이 쏠리기 어렵다 (같은 출처) | 낮음 — 상승·하락 근거가 팽팽함 |
| NASDAQ | 방향성 불분명 | 12-04~12-05 | 상승: AMD가 반도체 업체들의 성장 전망·수요 신호에 12-03 +7.14% 급등했고, 美 메모리 반도체주(마이크론·SK하이닉스 ADR)도 동반 강세를 보였다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사)<br>하락: 엔비디아는 상원 청문회에서 中 유출을 인정했고 상원의원들의 추가 조사·소환장 요구가 나왔으며, 마이크로소프트·알파벳 등도 NSA 암호화 경고에 동반 하락했다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 NYT·CNBC 기사) | 오늘 발표될 美 11월 비농업고용보고서 결과에 따라 변동성이 커질 수 있어 현재 근거만으로 방향을 예단하기 어렵다 ([bls.gov](https://www.bls.gov/schedule/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 애플 (AAPL) | 하락 우세 | 12-04~12-05 | 1. NSA의 양자컴퓨팅 경고에 따른 사이버보안 우려 확산으로 12-03 빅테크 전반이 약세를 보였고 애플도 동참해 하락했다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 Invezz·CNBC 기사)<br>2. Counterpoint Research 집계에 따르면 아이폰 듀오의 초기 판매량이 삼성 갤럭시 Z Fold8에 추격당하고 있다는 보도가 있었다 (같은 출처, 12-01 집계 보도) | 애플은 英 대법원에서 Optis와의 특허분쟁(5억200만달러 배상 명령)을 뒤집는 승소를 거둬 법적 리스크가 일부 해소됐다 ([stockanalysis.com](https://stockanalysis.com/stocks/aapl/) 관련 Reuters 기사, 12-02~03) | 보통 — 독립적 하락 근거 2개(사이버보안 우려 확산, 아이폰 듀오 판매 둔화 보도)가 있으나 Optis 소송 승소가 반대 요인으로 있음 |
| 엔비디아 (NVDA) | 하락 우세 | 12-04~12-05 | 1. 젠슨 황 CEO가 상원 청문회 선서 증언에서 AI칩의 中 유출을 인정했다 ([stockanalysis.com](https://stockanalysis.com/stocks/nvda/) 관련 NYT·WSJ 기사, 12-03)<br>2. 상원의원들이 추가 조사·소환장을 요구했고, 법률 전문가들은 황 CEO가 보안 허가를 잃을 수 있다고 분석했다 (같은 출처 관련 CNBC·Fox Business 기사, 12-03) | 황 CEO는 청문회에서 AI칩 밀수를 막기 위한 4단계 계획을 공개했고, 엔비디아는 일부 직원에게 2년 벤딩의 일회성 주식을 지급했다(인재 유지 신호) (같은 출처 관련 TipRanks·Bloomberg 기사, 12-03) | 보통 — 독립적 하락 근거 2개(中 유출 인정, 소환장·보안허가 리스크)가 있으나 밀수 방지 계획 발표·주식 지급이 반대 요인으로 있음 |
| AMD | 상승 우세 | 12-04~12-05 | 1. Invezz는 AMD·인텔 주가가 반도체 업체들의 새 성장 전망·수요 신호에 투자자들이 주목하며 12-03 올랐다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 Invezz 기사)<br>2. HPE와 AI 인프라 배포 협력을 확대한다고 12-02 발표한 효과가 아직 남아있다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TheFly 기사) | TipRanks는 AMD가 12-03 개장 전(프리마켓)에는 오히려 하락 흐름이었다고 보도해, 장중 반전된 강세가 다음 거래일까지 이어질지는 불확실하다 ([stockanalysis.com](https://stockanalysis.com/stocks/amd/) 관련 TipRanks 기사) | 보통 — 독립적 상승 근거 2개(성장 전망·수요 신호 주목, HPE 협력 확대)가 있으나 프리마켓 약세 반전이 반대 요인으로 있음 |
| 알파벳 (GOOGL) | 방향성 불분명 | 12-04~12-05 | 상승: 자회사 Waymo가 1,400억달러 밸류에이션의 지분 공개매수(텐더오퍼)를 논의 중이라고 블룸버그가 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/) 관련 Bloomberg(TheFly 재인용) 기사, 12-03)<br>하락: NSA의 양자컴퓨팅 경고에 따른 사이버보안 우려로 12-03 메타·마이크로소프트·아마존과 함께 알파벳도 장중 약세를 보였다 (같은 출처 관련 Invezz 기사) | 알파벳은 두 상충되는 소식에도 12-03 +0.03%로 거의 보합을 유지했다 ([stockanalysis.com](https://stockanalysis.com/stocks/googl/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 마이크로소프트 (MSFT) | 하락 우세 | 12-04~12-05 | 1. NSA의 양자컴퓨팅 경고에 따라 마이크로소프트가 Anthropic·애플 등과 함께 포스트퀀텀 암호화 전환을 촉구하는 쪽에 섰고, 이 이슈로 12-03 주가가 내렸다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 TipRanks 기사)<br>2. CNBC는 이를 두고 빅테크 전반에 "무시하지 말라"는 경고가 나왔다고 전했다 (같은 출처 관련 CNBC 기사) | 마이크로소프트의 6만 명 대상 희망퇴직 프로그램(12-09 마감)에 대한 수용률이 5% 미만으로 예상돼, 구조조정 비용 부담이 제한적일 수 있다는 분석도 있다 ([stockanalysis.com](https://stockanalysis.com/stocks/msft/) 관련 CNBC 기사, 12-03) | 보통 — 독립적 하락 근거 2개(포스트퀀텀 전환 촉구 이슈, 빅테크 전반 경고)가 있으나 희망퇴직 수용률 전망이 반대 요인으로 있음 |
| 테슬라 (TSLA) | 방향성 불분명 | 12-04~12-05 | 상승: CNBC·TheFly는 테슬라와 스페이스X가 크리스마스 전 합병 타결을 목표로 논의에 속도를 내고 있다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/) 관련 CNBC·TheFly 기사, 12-03)<br>하락: 이사회 의장 로빈 데놈은 주주총회에서 합병을 "아직 보장할 수 없다"고 밝혔고, 로이터는 테슬라가 메모리 대역폭 문제로 AI4.5 칩 개발을 포기했다고 보도했다 (같은 출처 관련 TechCrunch·Reuters 기사, 12-02~03) | 테슬라는 두 상충되는 소식에도 12-03 +0.04%로 거의 보합을 유지했다 ([stockanalysis.com](https://stockanalysis.com/stocks/tsla/history/)) | 낮음 — 상승·하락 근거가 팽팽함 |
| 스페이스X (SPCX) | 방향성 불분명 | 12-04~12-05 | 상승: 테슬라와의 합병 논의가 크리스마스 전 타결을 목표로 속도를 내고 있고, Invezz는 OpenAI가 SpaceX와의 AI 모델 공급 계약(Grok Build용)을 재개했다고 보도했다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 StockAnalysis·Invezz 기사, 12-02~03)<br>하락: 아마존이 블루오리진과 뉴글렌 로켓 120회 발사 계약을 체결해 경쟁 우위를 다졌다는 보도가 있었다 (같은 출처 관련 TipRanks·StockAnalysis 기사, 12-02~03) | 스페이스X는 12-03 개장 전(프리마켓)에도 하락 흐름이었다는 보도가 있었다 ([stockanalysis.com](https://stockanalysis.com/stocks/spcx/) 관련 TipRanks 기사, 12-03) | 낮음 — 상승·하락 근거가 팽팽함 |
| 삼성전자 | 상승 우세 | 12-04~12-05 | 1. 외국인·기관이 12-03에도 쌍끌이 순매수를 이어갔다 ([EBN(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2197663))<br>2. 삼성파운드리가 생산한 네덜란드 스타트업 유클리드(Euclyd, 삼성 벤처펀드가 시리즈A 투자)의 AI칩이 10주 만에 LLM 구동에 성공했다는 보도(더구루)가 있었다 ([더구루(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2197535)) | 개인이 12-03 2조4,043억원 순매도를 이어가 단기 급등에 따른 차익실현 압력이 쌓이고 있다 ([EBN(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2197663)) | 보통 — 독립적 상승 근거 2개(쌍끌이 매수 지속, 삼성파운드리 고객사 AI칩 성과)가 있으나 개인 대규모 차익매도가 반대 요인으로 있음 |
| SK하이닉스 | 상승 우세 | 12-04~12-05 | 1. 외국인·기관이 12-03에도 쌍끌이 순매수를 이어갔다 ([EBN(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2197663))<br>2. 美 증시에서 마이크론(+5.78%)·SK하이닉스 ADR(+6.88%)이 동반 급등한 메모리 반도체 강세가 더해졌다 ([시티타임스(kr.investing.com 게재)](https://kr.investing.com/news/assorted/article-2198943)) | 개인의 대규모 차익매도가 이어지고 있어 단기 과열에 따른 되돌림 가능성이 있다 ([EBN(kr.investing.com 게재)](https://kr.investing.com/news/stock-market-news/article-2197663)) | 보통 — 독립적 상승 근거 2개(쌍끌이 매수 지속, 美 메모리주 강세)가 있으나 개인 차익매도 지속이 반대 요인으로 있음 |

<sub>전망은 위 출처의 공개된 사실에 근거한 자체 판단이며 틀릴 수 있습니다. 가격 목표·확률·매매 의견이 아니며 투자 권유가 아닙니다.</sub>

---
<sub>수치는 각 출처의 기준 시각 값이며 실시간이 아닙니다. 확인되지 않은 항목은 "확인 필요"로 표시합니다. 매수·매도 의견과 목표가는 제공하지 않습니다.</sub>
