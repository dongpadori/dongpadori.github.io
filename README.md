# 살림노트 · Life Notes · くらしノート

생활경제 · 육아 지원 · AI 생산성에 관한 실용 정보를 한국어·영어·일본어로 정리하는 정적 사이트입니다.
`https://dongpadori.github.io/` 에 GitHub Pages로 배포됩니다.

## 구조

```
index.html                                   한국어 홈
en/index.html                                English home
ja/index.html                                日本語ホーム
articles/childcare-service-2026.html         한국어 글 — 아이돌봄서비스 2026
articles/pension-irp-tax-credit-2026.html    한국어 글 — 연금저축·IRP 세액공제 2026
articles/year-end-tax-2026-changes.html      한국어 글 — 2026년 연말정산 달라지는 점 총정리 (주말 특집)
articles/electricity-rate-freeze-2027-q1.html  한국어 글 — 2027년 1분기 전기요금 동결과 겨울 난방비·복지할인
articles/water-meter-freeze-prevention-2026.html  한국어 글 — 수도계량기 동파 예방·해동 가이드 (채우기·틀기·녹이기, 요금·교체비·누수 감면)
articles/year-end-tax-last-call-checklist-2026.html  한국어 글 — 12월 31일 마감 전 연말정산 막판 체크리스트 (주말 특집)
articles/2027-january-changes-korea.html  한국어 글 — 2027년 1월 1일부터 달라지는 것 총정리 (최저임금·연금·육아·세금·청약·생활)
articles/weekly-holiday-pay-annual-leave-2027.html  한국어 글 — 2027년 주휴수당 조건·계산법 및 연차 발생 기준 총정리 (최저임금 10,700원·주 15시간·연차 최대 25일·6월 반일 연차)
articles/2027-changes-childcare-budget-tax-6.html  한국어 글 — 2027년부터 달라지는 육아·가계·세금 제도 6가지, 1월 바로 챙길 것들 (주말 특집 · 어린이집 급·간식비·아이돌봄 2027·월세 세액공제 1,400만원·인적용역 원천징수 2.2%·생계비계좌 분리송금·기초연금 4월 차등)
en/articles/ai-daily-admin.html              English article — AI & everyday admin
en/articles/year-end-money-checklist-2026.html  English article — 2026 year-end money & tax checklist (Dec 31 deadlines)
en/articles/2027-money-reset-guide.html      English article — 2027 money reset guide (new limits from Jan 1, budget reset)
en/articles/minimum-wage-2027-state-increases.html  English article — Minimum wage 2027: 16 states raise pay on Jan 1 (new rates, tipped wages, cities, paycheck math)
en/articles/subscription-audit-2027.html      English article — Subscription audit 2027 (find recurring charges, keep-or-cancel worksheet, ROSCA/state rules, Louisiana Click-to-Cancel Act from Jan 1, disputes)
en/articles/savers-match-2027.html      English article — Saver's Match 2027 (new 50% federal retirement match from 2027: eligibility, income limits, phaseout math, qualifying contributions, withdrawals, destination account, Form 8880-A)
ja/articles/compound-interest-basics.html    日本語記事 — 複利と積立
ja/articles/nisa-year-end-2026-kodomo-nisa.html  日本語記事 — 新NISA 2026年の年末チェックリスト（受渡日の締切・こどもNISA）
ja/articles/furusato-nozei-2026-year-end.html 日本語記事 — ふるさと納税 2026年分の年末ガイド
ja/articles/winter-electricity-gas-bills-2026-2027.html  日本語記事 — 冬の電気代・ガス代 年末チェックリスト（電気・ガス料金支援と省エネ）
ja/articles/kakutei-shinkoku-2027-guide.html  日本語記事 — 令和8年分の確定申告ガイド 2027（申告期間・基礎控除104万円・給与所得控除74万円・スマホ申告・医療費控除）
ja/articles/2027-money-changes-calendar.html  日本語記事 — 2027年に変わるお金の制度カレンダー（防衛特別所得税・こどもNISA・食料品消費税1%・国民年金18,290円・高額療養費・厚生年金上限68万円・社会保険拡大36人以上）
ja/articles/jidouteate-2027-guide.html  日本語記事 — 児童手当 2027年版（2027年4月分から金額が変わる世帯・月額1万5,000円/1万円/3万円・偶数月の支給日・第3子の数え方22歳年度末・申請と現況届）
tools/savings-calculator.html                적금·복리 계산기 (한/영/일 전환)
about.html  privacy.html  disclaimer.html  contact.html   정책 페이지
404.html  robots.txt  sitemap.xml  assets/style.css
```

## 원칙

- 모든 글은 공식 출처를 확인하고 **확인일**을 본문에 적습니다.
- 제도·요금·세율은 바뀔 수 있으므로, 실제 신청 전 공식 페이지 재확인을 안내합니다.
- 계산기는 입력값을 서버로 보내지 않고 브라우저 안에서만 계산합니다.
- 광고(Google AdSense)는 별도 스크립트로 붙이며, 본문과 분리해 표시합니다.

## 로컬 확인

```
python3 -m http.server 8000
```

빌드 과정은 없습니다. 정적 파일을 그대로 올리면 됩니다.
