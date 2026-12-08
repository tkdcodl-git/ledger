# 작업 메모 (같은 실수 반복 방지)
- 변경할 때마다 index.html의 APP_VERSION을 0.1 올린다 (x.9 다음은 (x+1).0).
- 브라우저 테스트(Playwright): 이 환경은 cdn.jsdelivr.net이 막혀 있어 supabase-js/xlsx가 로드되지 않는다.
  → page.route로 두 스크립트를 스텁(window.supabase.createClient 체인 목)으로 대체하고 거래 데이터를 주입해 검증한다.
- 결과 html 파일은 따로 실행/열지 않는다.
- 잔액(ledger.balance)은 DB에 저장된 값이다. 카드내역(transactions) 저장/삭제 시 해당 월의 '다음 달' 잔액을 recalcCardMonths로 다시 계산해 저장해야 한다 (balManual=true인 달에서 멈춤). 화면만 다시 그리면 반영되지 않는다.
- 운영 배포는 main 푸시(= Vercel production). 사용자가 '수정할 때마다 바로 운영 배포'를 상시 허용했다 → 수정·테스트 후 매번 main에 반영하고 Vercel 배포가 READY인지 확인한다.
