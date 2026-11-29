# SDD — README 시연 GIF를 두 흐름으로 교체

- **관련 PRD**: 0087-readme-demo-gifs/prd.md
- **상태**: done

## 1. 접근 방식 (Approach)
- 로컬 백엔드(Postgres · Redis · MinIO · API · Worker 실분석)와 Metro를 띄우고 iOS 시뮬레이터에서 `simctl io recordVideo`로 녹화
- ffmpeg로 12fps 고정 프레임 변환 → 구간 trim · 배속 → 팔레트 GIF(360px)
- GIF 1: 홈 · 선택 · 담은 페이지는 2배속, 분석 대기는 4배속, 완료 화면 3.5초
- GIF 2: 홈 → 최근 분석 목록 → 결과 → 조항 스크롤
- README 주요 기능 상단에 2열 표로 배치

## 2. 고려한 대안 (Alternatives)
| 대안 | 장점 | 단점 | 채택? |
| --- | --- | --- | --- |
| A. GIF 2개(분석 · 최근) | 흐름별로 짧고 명확 | 파일 2개 | ✅ |
| B. 긴 GIF 1개 | 파일 1개 | 30초 이상, 흐름 구분 어려움 | ❌ |
| C. MP4 영상 | 용량 작음 | README 인라인 자동재생 제약 | ❌ |

## 3. 영향받는 코드 (Touched Surface)
- 파일: `README.md`, `docs/images/demo-analyze.gif`, `docs/images/demo-recent.gif`, `docs/images/demo.gif`(삭제)
- 코드·의존성 변경 없음

## 4. 데이터 / 계약 (Contracts)
변경 없음(문서).

## 5. 위험과 완화 (Risks)
- R1. 깨진 이미지 → 완화: README가 새 파일명만 가리키는지 확인
- R2. GIF 용량 → 완화: 360px · 128색 팔레트 (0.8MB · 3.3MB)

## 6. 롤아웃 / 되돌리기 (Rollout & Rollback)
단일 PR. 문제 시 revert.

## 7. 검증 (Verification)
- GIF를 1초 간격 썸네일 시트로 뽑아 장면 순서 육안 확인 (홈 → 선택 → 분석 → 완료 / 홈 → 최근 분석 → 결과)
- README가 `demo-analyze.gif` · `demo-recent.gif`만 가리키고 `demo.gif` 참조가 없는지 grep 확인
- `bash agents/harness/evals/checks.sh` ALL PASS
