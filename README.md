# trapezion

## 최신 설계 문서 (v1.3 단순화 확정)

2026-12-29 확정된 v1.3 단순화 개정 기준의 최신 설계 문서입니다.

| 문서 | 내용 |
| --- | --- |
| [trapezion 마스터 제작 가이드 v1.3 (PDF)](docs/trapezion-master-guide-v1.3.pdf) | 확정 사양 · 적층 구조 · 제작 순서 · 통합 검수표 전체 14쪽 |
| [단순화 도면 1장 요약 (PNG)](docs/trapezion-guide-simplified-v1.png) | 1차 전용 마스터 3면도 · 하프 하단 외곽 · 수납 도킹 개념 요약 |
| [1단계 검수 — 좌·우 하프 60키 배열 (PNG)](docs/trapezion-step1-halves-60key-v2.png) | 좌 30키 + 우 30키 배열과 손스케치 외곽 검수용 |

- 형상: 중앙 마스터(삼각 쐐기) 1 + 좌·우 하프 2 = 60키, ZMK(USB + BLE) 기반
- v1.3 확정 요점
  1. 1차 전용 마스터 — 차기작(trapezion2) 호환 제약 해제
  2. 자성 포고핀 2핀 — 5V/GND 충전 전용
  3. 순수 삼각 쐐기 마스터 — 2단 끼임(홈) 폐기, 끝단 3~5mm 라운딩
  4. 하프 하단 1선 — 엄지→Ctrl 직선 사선 1개(언제나 플러시)
  5. USB-C 위치 확정 — 마스터는 상단, 하프는 포고핀 옆 보드 직결
- 펌웨어: `config/boards/shields/trapezion_test` (board `nice_nano_v2`). `main`에 푸시하면 GitHub Actions **Build ZMK firmware**가 실행되어 `trapezion_test-nice_nano_v2-zmk.uf2`를 만듭니다.
