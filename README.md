<div align="center">

# 📸 ClauseLens

**계약서를 촬영하면 확인이 필요한 조항을 원본 이미지 위에 표시하는 모바일 앱**

[🧭 서비스 흐름 · 화면 설계 (Figma)](https://www.figma.com/design/wYeK57FwSW8DGgNWV3QGog)

![expo](https://img.shields.io/badge/Expo_React_Native-000020?logo=expo&logoColor=white)
![skia](https://img.shields.io/badge/RN_Skia-FF5252)
![nestjs](https://img.shields.io/badge/NestJS_BullMQ-E0234E?logo=nestjs&logoColor=white)
![postgresql](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

| 기간 | 형태 | 역할 |
| --- | --- | --- |
| 2026.09 ~ 2026.10 (MVP 개발 완료, 미배포) | 2인 팀 프로젝트 | 개발 전담 (앱, API, Worker, 인프라) |

</div>

## 1. 프로젝트 소개

사용자가 계약서를 촬영하면 서버가 OCR로 텍스트와 좌표를 추출하고 위험 조항을 분석합니다. 분석 결과는 원본 사진 위에 하이라이트로 표시되며, 구역을 탭하면 조항 설명과 근거 문장을 확인할 수 있습니다. 분석 결과는 7일간 보관됩니다.

> [!WARNING]
> 분석 결과는 참고 정보이며 법률 자문을 대체하지 않습니다.

## 2. 주요 기능

| 계약서 분석 | 최근 분석 보기 |
| --- | --- |
| <img src="docs/images/demo-analyze.gif" width="260" alt="홈에서 갤러리로 계약서를 선택해 분석 완료까지 진행하는 시연" /> | <img src="docs/images/demo-recent.gif" width="260" alt="홈에서 최근 분석을 열어 지난 분석 결과를 보는 시연" /> |
| 홈 → 갤러리 선택 → 분석 → 완료 | 홈 → 최근 분석 → 결과 확인 |

<img src="docs/images/00-hero.png" width="100%" alt="로그인, 홈, 원본 이미지 위 위험 조항 하이라이트" />

<p align="center"><sub>로그인, 홈, 원본 이미지 위 위험 조항 하이라이트</sub></p>

| 분석 진행 | 결과와 보관 |
| --- | --- |
| <img src="docs/images/01-analyze.png" alt="분석 진행 화면" /> | <img src="docs/images/02-result.png" alt="결과와 보관 화면" /> |
| 업로드 후 분석 상태 표시 | 조항 설명, 근거 문장, 결과 보관 |

## 3. 기술 스택

| 영역 | 기술 |
| --- | --- |
| 앱 | Expo SDK 57, React Native 0.86, TypeScript, React Native Skia |
| API | NestJS 11 |
| Worker | BullMQ, Google Vision OCR, Claude |
| 데이터 | PostgreSQL, Prisma, Redis |
| 이미지 저장소 | Railway Storage Bucket (프로덕션), MinIO (로컬) |
| 모노레포 | Turborepo, pnpm workspaces, zod 계약 패키지 |

<details>
<summary><b>기술 선택 이유</b></summary>

<br>

| 결정 | 비교 | 선택 | 이유 |
| --- | --- | --- | --- |
| 이미지 저장소 | MinIO 직접 운영 vs Railway Storage Bucket | 프로덕션 Railway Bucket, 로컬 MinIO | MinIO를 프로덕션에서 운영하면 상시 컨테이너와 Volume, 백업 관리가 필요했습니다. 10GB 기준 검토 비용이 월 약 $4.5~6.5에서 약 $0.15로 감소했고, S3 호환 Storage Adapter로 로컬 MinIO와 같은 코드를 유지했습니다 |
| 비동기 작업 큐 | AWS SQS vs Redis + BullMQ | Redis + BullMQ | SQS는 Railway에 없어 Railway와 AWS를 함께 관리(자격증명, 리전, 네트워크)해야 했습니다. BullMQ로 API, Worker, DB, Queue를 한 곳에 모았고, NestJS 생태계에서 널리 쓰이는 큐라는 점도 고려했습니다 |
| 모노레포 | Nx vs Turborepo | Turborepo | 앱, API, Worker가 계약(타입, 스키마)을 공유하는 것이 목적이었습니다. 배포 단위 3개와 소수 패키지 규모에는 Nx가 과하다고 판단했습니다 |
| 결과 렌더링 | Image + SVG vs Skia | Skia 중심, SVG 대체 렌더링 | 정적 박스와 탭만이라면 SVG로도 충분했지만, 화질과 향후 핀치 줌을 위해 이미지와 위험 구역을 같은 Skia Canvas에 렌더링했습니다. 24MP, 8192px를 초과하는 이미지는 디코드 메모리 위험 때문에 SVG로 대체 렌더링했습니다 |

</details>

## 4. 아키텍처

<img src="docs/images/architecture.png" width="100%" alt="ClauseLens 비동기 계약서 분석 아키텍처: Mobile App, API Server, Job Queue, Analysis Worker, Google Vision, Claude, Storage, PostgreSQL" />

- Mobile은 촬영, 업로드, 상태 표시, 결과 하이라이트를 담당합니다.
- API는 인증, 권한, 문서 상태, 작업 접수를 담당하고 작업 ID를 먼저 반환합니다.
- Worker는 큐에 등록된 작업을 가져와 OCR과 위험 조항 분석을 처리하고 결과를 저장합니다.

## 5. 트러블슈팅

<details>
<summary><b>OCR 좌표와 화면 속 이미지가 어긋날 수 있던 문제</b></summary>

<br>

- **문제:** OCR 좌표와 화면에 표시된 이미지의 방향이 어긋날 수 있었고, 페이지 전환 중 이전 이미지와 현재 좌표가 섞일 위험이 있었습니다.
- **원인:** 휴대폰 사진의 EXIF 회전 정보 때문에 OCR 기준 이미지와 화면 이미지의 방향이 달랐습니다.
- **해결:** Worker에서 방향을 보정한 이미지를 저장하고 좌표와 같은 버전으로 묶어 전달했습니다. 앱은 화면 비율과 여백을 계산해 좌표를 역변환하고, 44pt 터치 영역과 작은 영역 우선 판정을 적용했습니다. 좌표 변환과 터치 판정 단위 테스트, 실제 Vision 결과로 위치 일치를 확인했습니다.

</details>

<details>
<summary><b>네트워크 전환이나 재진입 시 분석 상태가 유실될 수 있던 문제</b></summary>

<br>

- **문제:** 큐 등록 실패, 재진입, 네트워크 전환 시 분석 상태 이벤트가 유실될 수 있었습니다.
- **원인:** 외부 OCR, AI API의 처리 시간이 일정하지 않았고, 상태 이벤트에만 의존하면 놓친 이벤트를 복원할 수 없었습니다.
- **해결:** 상태의 기준을 DB에 두고, 결과 저장과 상태 변경을 한 트랜잭션으로 처리했습니다. 상태 버전으로 늦게 도착한 응답이 최신 상태를 덮어쓰지 않도록 했습니다. 앱은 SSE와 5초 주기 조회로 상태를 보정하고 오류 시 2초 후 재연결합니다. 실패 작업은 최대 3회 지수 백오프로 재시도하고, 30초 이상 미전달 작업은 큐에 다시 등록했습니다.

</details>

<details>
<summary><b>동시 요청 시 무료 분석 횟수가 중복 차감될 수 있던 문제</b></summary>

<br>

- **문제:** 1회 남은 사용자가 동시에 두 번 요청하면 둘 다 통과해 무료 횟수가 음수가 될 수 있었습니다.
- **원인:** 횟수 확인과 차감 사이에 다른 요청이 끼어들 수 있었습니다. 이 버그는 단위 테스트에서 드러나지 않았고 PostgreSQL 통합 테스트에서 발견했습니다.
- **해결:** 접수 시 조건부 UPDATE로 횟수를 원자적으로 예약하고, 분석이 완료된 경우에만 차감했습니다. 실패와 부분 완료는 예약을 해제하고, jobId 원장과 문서 잠금으로 중복 예약과 정산을 차단했습니다. 통합 테스트에서 가용 1회 기준 동시 8건 중 예약 1건, 동일 문서 6건 중 Job과 예약 각 1건을 확인했습니다.

</details>

<details>
<summary><b>Google Vision: 재시도할 때마다 OCR이 다시 호출될 수 있던 문제</b></summary>

<br>

- **문제:** 분석 단계(Claude)가 실패해 작업을 재시도하면 Vision OCR까지 매번 다시 호출되어 비용이 반복될 수 있었습니다.
- **원인:** 재시도가 항상 OCR부터 다시 시작하는 구조였고, 설계 검토에서 일시 오류와 영구 실패를 나누지 않으면 실패 원인과 무관하게 재시도가 반복된다는 점을 확인했습니다.
- **해결:** OCR 결과를 페이지와 리비전 단위로 저장하고, 저장된 결과가 있으면 Vision을 다시 호출하지 않도록 했습니다(호출 카운터로 재호출 없음 확인). 5xx, 429, 타임아웃은 일시 오류로 재시도하고, 이미지 거부와 손상은 영구 실패로 분류해 불필요한 재시도를 막았습니다.

</details>

<details>
<summary><b>Railway · 스토리지: 잘못된 전제의 설계와 로컬 MinIO 기동 실패</b></summary>

<br>

- **문제:** 처음에는 "Railway에는 Volume만 있다"는 전제로 프로덕션에서 MinIO를 직접 운영하도록 설계했습니다. 이후 MinIO 배포 정책이 바뀌어 이미지 익명 pull이 막히면서 docker-compose로 로컬 환경을 처음부터 띄울 수 없게 됐습니다.
- **원인:** 인프라 선택지를 확인하지 않은 채 설계했고, 로컬 환경이 외부 이미지 배포 정책에 의존하고 있었습니다.
- **해결:** 프로덕션은 Railway의 관리형 Storage Bucket으로 바꿔 10GB 기준 검토 비용을 월 약 $4.5~6.5에서 약 $0.15로 줄였고, 로컬 MinIO는 Homebrew 네이티브 실행으로 우회했습니다. 두 저장소 모두 S3 호환 `StoragePort`로 격리해 두어 환경변수만 바꾸고 코드는 그대로 유지했습니다.

</details>

## 6. 폴더 구조

```
apps/mobile         Expo, React Native 앱 (Feature-Sliced Design)
apps/api            NestJS API 서버 (인증, 문서, 업로드, 분석 요청)
apps/worker         OCR Worker (BullMQ 소비자)
packages/contracts  zod 계약 (api와 mobile 공유 타입, 런타임 검증)
packages/db         Prisma 스키마, 분석과 보관 상태 전이
packages/tokens     디자인 토큰
packages/ui         공유 UI 컴포넌트
packages/config     공통 설정
agents              설계, 규칙 문서
```
