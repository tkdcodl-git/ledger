# 작업 메모 (같은 실수 반복 방지)
- 변경할 때마다 index.html의 APP_VERSION을 0.1 올린다 (x.9 다음은 (x+1).0).
- 브라우저 테스트(Playwright): 이 환경은 cdn.jsdelivr.net이 막혀 있어 supabase-js/xlsx가 로드되지 않는다.
  → page.route로 두 스크립트를 스텁(window.supabase.createClient 체인 목)으로 대체하고 거래 데이터를 주입해 검증한다.
- 결과 html 파일은 따로 실행/열지 않는다.
