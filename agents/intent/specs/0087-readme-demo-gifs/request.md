<!-- 원문 고정(#155): 착수 시점의 이슈 본문 원문. 수정 금지(불변). 요구 변경은 덮어쓰지 말고 별도 기록으로 연결. -->
# 원문 — 이슈 #214

- 이슈: https://github.com/kyungchan3007/clause-lens/issues/214
- 캡처: 2026-11-29

---
## 배경
- README 주요 기능의 시연 GIF(`demo.gif`)가 흐름 하나만 담고 있음
  - 분석 진행 → 결과 → 구역 탭
- 사용자 요청(2026-11-29): 두 흐름으로 다시 찍기

## 요구
- GIF 1 · 계약서 분석
  - 홈 → 갤러리 선택 → 분석 → 분석 완료
- GIF 2 · 최근 분석 보기
  - 홈 → 최근 분석 → 지난 분석 결과 확인
- README 주요 기능에 두 GIF를 나란히 배치
- 기존 `demo.gif` 제거

## 완료 조건
- [ ] `docs/images/demo-analyze.gif` 추가 (실제 Vision + Claude 분석으로 녹화)
- [ ] `docs/images/demo-recent.gif` 추가
- [ ] README 주요 기능에 두 GIF 표로 배치, `demo.gif` 제거
- [ ] `checks.sh` PASS
