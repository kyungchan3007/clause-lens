# SDD — README 트러블슈팅 보강 · 피그마 링크명 변경

- **관련 PRD**: 0088-readme-troubleshooting/prd.md
- **상태**: done

## 1. 접근 방식 (Approach)
- 상단 피그마 링크 텍스트만 변경 (URL 그대로)
- 트러블슈팅의 `폴더 구조` details 제거
- 기존 3건 뒤에 같은 형식(details · 문제/원인/해결)으로 3건 추가
  - Vision: OCR 결과 영속 → 재시도 시 재호출 없음, 오류 일시/영구 분류 (spec 0021)
  - Prisma: generator output 고정경로 + 패키지 단일 import (JOURNAL #14)
  - Railway · 스토리지: Bucket 전환 비용, MinIO 익명 pull 차단 → 네이티브 실행, StoragePort 격리 (JOURNAL #29)

## 2. 고려한 대안 (Alternatives)
| 대안 | 장점 | 단점 | 채택? |
| --- | --- | --- | --- |
| A. 3건 추가 · 폴더 구조 제거 | 트러블슈팅 성격 일관 | 섹션 길어짐(접힘으로 완화) | ✅ |
| B. 폴더 구조를 별도 섹션으로 유지 | 구조 정보 보존 | 사용자 요청과 다름 | ❌ |

## 3. 영향받는 코드 (Touched Surface)
- 파일: `README.md`
- 코드 · 의존성 변경 없음

## 4. 데이터 / 계약 (Contracts)
변경 없음(문서).

## 5. 위험과 완화 (Risks)
- R1. 과장 → 완화: 기록에 있는 사실 · 수치만, 미배포 범위 명시
- R2. 중복(비용 수치가 기술 선택 표에도 있음) → 완화: 트러블슈팅에선 원인 · 해결 중심

## 6. 롤아웃 / 되돌리기 (Rollout & Rollback)
단일 PR. 문제 시 revert.

## 7. 검증 (Verification)
- README에 `폴더 구조` 없음 · 트러블슈팅 details 6개 grep 확인
- 추가 문구를 근거 기록(spec 0021 · JOURNAL #14 · #29)과 대조
- `bash agents/harness/evals/checks.sh` ALL PASS
