# UNIGRID 시연

UNIGRID 데스크톱 앱(AC/DC 통합 조류계산)이 **미리 계산한 결과**를 앱과 같은 화면으로 보여 주는 페이지입니다.
https://hamin-chang.github.io/unigrid-demo/

이 페이지는 계산하지 않습니다 — 계통 파일 열기 · 값 고치기 · 다시 계산하기는 데스크톱 앱에서 합니다.

- 결과(스냅샷 · 다이나믹) · 점검 · 그래프와 표 · 계통 데이터 — `ACDC_case24_MatACDC_24h` (24시각)
- 시나리오 · 비교 — `ACDC_case24_MatACDC` (한 시각) · 원본 / 부하 × 1.1 / 선로 106–110 끔
- PV·QV 곡선 — `AConly_case14`
- 내보내기 — 결과 표 엑셀(.xlsx) · 지금 화면 그래프 그림(.png)

그래프: [Apache ECharts](https://echarts.apache.org) 5.5.0 · 엑셀: [SheetJS](https://sheetjs.com) 0.18.5 (둘 다 Apache License 2.0)
