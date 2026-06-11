# 오즈키즈 판매 베스트 대시보드

매장 샵 매니저 공유용 판매 베스트 대시보드. 내부용 통합 대시보드에서 판매 베스트 섹션만 분리한 페이지로, 매출 총액·주간 리포트는 포함되지 않는다.

**공유 주소 (기본, 전체 매장 열람 가능):**

> https://ozkiz-fc.github.io/ozkiz-best-dashboard/

- 전체 매장 탭: 전체 판매 베스트 TOP 20
- 매장별 탭: 매장 선택 → 해당 매장 TOP 10
- 기간: 어제(기본) / 금주(화~어제) / 전주 / 이번달 / 전월 / 누적 / 직접 선택
- 데이터는 이지어드민 기준이며 **당일 데이터는 조회 불가** (어제까지만)

## 매장 전용 URL (보관용)

`?store=매장명`을 붙이면 전체 탭 + 해당 매장만 보이는 잠금 모드로 열린다.
현재는 전체 버전 기본 주소로 공유 중이며, 아래 URL은 필요 시 사용.
(주의: 잠금은 화면 편의 기능일 뿐 보안이 아님 — URL의 매장명을 바꾸면 다른 매장도 열람 가능)

| 매장 | URL |
|---|---|
| 남악 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EB%82%A8%EC%95%85 |
| 부천 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EB%B6%80%EC%B2%9C |
| 의정부 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%9D%98%EC%A0%95%EB%B6%80 |
| 인천 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%9D%B8%EC%B2%9C |
| 유성 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%9C%A0%EC%84%B1 |
| 여수 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%97%AC%EC%88%98 |
| 율하 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%9C%A8%ED%95%98 |
| 충장 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%B6%A9%EC%9E%A5 |
| 동수원 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EB%8F%99%EC%88%98%EC%9B%90 |
| 송파 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%86%A1%ED%8C%8C |
| 제주 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%A0%9C%EC%A3%BC |
| 괴정 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EA%B4%B4%EC%A0%95 |
| 강서 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EA%B0%95%EC%84%9C |
| 순천 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%88%9C%EC%B2%9C |
| 평택 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%ED%8F%89%ED%83%9D |
| 고척 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EA%B3%A0%EC%B2%99 |
| 원주 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%9B%90%EC%A3%BC |
| 마리오 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EB%A7%88%EB%A6%AC%EC%98%A4 |
| 창원 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EC%B0%BD%EC%9B%90 |
| STCO현풍 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=STCO%ED%98%84%ED%92%8D |
| STCO용인 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=STCO%EC%9A%A9%EC%9D%B8 |
| 면세점 | https://ozkiz-fc.github.io/ozkiz-best-dashboard/?store=%EB%A9%B4%EC%84%B8%EC%A0%90 |

## 구조

- 정적 페이지 1장 (`index.html`), GitHub Pages 배포 (main 브랜치 루트)
- 백엔드: 판매 베스트 Apps Script 공용 (소스는 `ozkiz-fc/sales-best` 저장소의 Code.gs)
- 내부용 통합 대시보드: https://ozkiz-fc.github.io/ozkiz_FC_dashboard/
