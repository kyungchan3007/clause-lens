# PRD — README 시연 GIF를 두 흐름으로 교체

- **상태**: done
- **작성**: Claude  ·  **날짜**: 2026-11-29
- **이슈:** #214
- **관련 태스크**: 문서(README 시연 GIF)

## 1. 문제 (Problem)
README 주요 기능의 시연 GIF(`demo.gif`)가 "분석 진행 → 결과 → 구역 탭" 한 흐름만 담고 있어, 시작 화면(홈)과 보관된 결과 다시 보기가 드러나지 않는다.

## 2. 목표 (Goals)
- G1. 계약서 분석 GIF: 홈 → 갤러리 선택 → 분석 → 분석 완료
- G2. 최근 분석 GIF: 홈 → 최근 분석 → 지난 분석 결과 확인
- G3. README 주요 기능에 두 GIF를 나란히 배치

## 3. 목표가 아닌 것 (Non-goals)
- N1. 코드·의존성 변경 아님(문서·이미지만)
- N2. 카메라 촬영 장면 아님(시뮬레이터에 카메라 없음)

## 4. 사용자 흐름 (User Flow)
리뷰어가 README 주요 기능에서 두 GIF로 "새로 분석하기"와 "보관된 결과 다시 보기"를 바로 본다.

## 5. 성공 지표 (Success Metrics)
- 두 GIF가 README에서 깨지지 않고 재생된다.
- 실제 Vision + Claude 분석 결과로 녹화한다(스텁 아님).

## 6. 제약 (Constraints)
- 출시 전이라 실기기 녹화 불가 → iOS 시뮬레이터 녹화
- 카카오 로그인은 사용자가 직접

### Acceptance
- [x] `docs/images/demo-analyze.gif` 추가 (실제 Vision + Claude 분석으로 녹화)
- [x] `docs/images/demo-recent.gif` 추가
- [x] README 주요 기능에 두 GIF 표로 배치, `demo.gif` 제거
- [x] `checks.sh` PASS

## 7. 애매한 곳·가정 (Open Questions)
- 촬영 장면은 갤러리 선택으로 대신한다 (확인됨: 시뮬레이터 녹화로 진행, 사용자 답)
- GIF는 두 흐름으로 나눈다 (확인됨: 사용자 지시 2026-11-29)
- 분석 대기 구간은 배속으로 줄인다 (가정)
