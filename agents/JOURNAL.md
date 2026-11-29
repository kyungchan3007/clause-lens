# 공유 저널 (Shared Journal) — append-only

> 두 AI(Claude, Codex)의 작업 로그. **최신 항목을 맨 위에 추가**합니다.
> 남의 항목은 수정·삭제하지 않습니다. 형식은 [observability.md](harness/observability.md) 참고.
>
> ```md
> ## YYYY-MM-DD HH:MM · <Claude|Codex> · #TASK-xxx
> - **무엇**: …
> - **왜**: …
> - **파일**: …
> - **게이트**: PASS/FAIL
> - **다음/주의**: …
> ```

---

## 2026-11-29 · Claude · README 트러블슈팅 보강 · 피그마 링크명 변경 (#216, 0088)
- **무엇**: 트러블슈팅에서 폴더 구조 제거, Vision · Railway 2건 추가(총 5건, Prisma는 사용자 지시로 제외). 피그마 링크명 "디자인" → "서비스 흐름 · 화면 설계"
- **왜**: 사용자 요청. 폴더 구조는 트러블슈팅이 아니고, 외부 서비스 연동 문제가 빠져 있었음
- **근거**: Vision = spec 0021(OCR 영속 · 재호출 없음 · 오류 분류) · Prisma = JOURNAL #14 · Railway = JOURNAL #29 + 로컬 MinIO 기록
- **게이트**: ✅ `checks.sh` ALL PASS (코드 변경 없음)
- **다음/주의**:
  - 사용자는 TypeORM이라 했지만 실제는 Prisma → Prisma로 서술
  - Railway는 미배포라 운영 이슈 없음 → 설계 · 로컬 범위로만

---

## 2026-11-29 · Claude · README 시연 GIF를 두 흐름으로 교체 (#214, 0087)
- **무엇**: `demo.gif` 1개 → `demo-analyze.gif`(21초) · `demo-recent.gif`(16초) 2개로 교체, README 주요 기능에 2열 표로 배치
- **왜**: 사용자 요청. 홈에서 시작하는 분석 흐름과 보관된 결과 다시 보기를 나눠 보여주기
- **방법**: 로컬 백엔드 + 실분석(Vision · Claude) → 시뮬레이터 녹화 → ffmpeg 구간 trim · 배속 → GIF
- **게이트**: ✅ `checks.sh` ALL PASS (코드 변경 없음)
- **다음/주의**:
  - 처음엔 이슈 없는 브랜치에서 진행 → 가드가 README 수정 차단 → #214 생성 후 cherry-pick
  - 시뮬레이터 녹화는 VFR이라 바로 trim하면 구간이 어긋남 → 12fps 고정 변환 후 자를 것
  - 실분석 전 `.env`의 ANTHROPIC_API_KEY · 크레딧부터 확인(오늘 무효 키 · 잔액 부족으로 두 번 막힘)

---

## 2026-11-29 · Claude · 공부반장 포맷으로 ClauseLens 피그마 작성 (#211, 0086)
- **무엇**: 새 피그마 `wYeK57FwSW8DGgNWV3QGog`(박경찬's team)를 공부반장 피그마와 같은 포맷으로 작성. 지금 앱 화면을 옮겨 그림.
  - 페이지 17개: 표지 · 📱 8 · 라우트 맵 · 가이드 2 · 컴포넌트 · 토큰 · 플로우차트 · 구현 기록 · 수정
  - 변수 89개(Light · Dark) · 텍스트 스타일 28개
  - 컴포넌트 17종 + lucide 아이콘 25개
  - 화면 16 + 상태 23 = 39장, 각각 마커 + 설명 패널
- **왜**: ClauseLens에는 화면 · 상태 · 문구를 한곳에서 보는 디자인 파일이 없었음
- **결정**: 사용자 답 세 가지(2026-11-29)
  - 화면 = 앱 화면 옮기기
  - 범위 = 공부반장 구성 전체
  - 참고 = 공부반장만
- **토큰 이름**: figma-designer 스킬의 고정 토큰 체계 대신 앱 토큰 이름(Tailwind 클래스 경로)을 그대로 씀. 코드와 이름이 1:1로 맞음
- **📖 서비스 소개 추가(같은 날, 개발자 요청)**: 출시 전이라 리뷰어가 설치해 볼 수 없어 표지 뒤에 상세 소개 페이지를 둠. 개요 · 흐름 · 기능 7개(동작 원리 포함) · 구조 · 지금 상태를 담음 (페이지 19개)
- **표지 수정(같은 날, 개발자 요청)**: 표지를 서비스 소개용으로 바꿈. 화면 목록은 새 📋 페이지로 옮김(페이지 18개). 피그마 안 변경 기록 표는 삭제하고 `figma-map.md`에만 기록
- **파일**: `docs/design/figma-map.md`(노드 ID 지도), spec `0086-figma-design-file`, TASKS `TASK-D1`
- **게이트**: ✅ `checks.sh` ALL PASS (코드 변경 없음)
- **다음/주의**:
  - 실기기(시뮬레이터) 스크린샷 대조를 아직 안 함 → 📸 구현 기록에 붙일 것
  - ✏️ ❓ 5건이 개발자 결정 대기: semibold 글꼴 · 다크 시안 · /subscription 보호 라우트 · 마이페이지 길이 · 저장 버튼
  - spec 번호 0085는 이미 #207이 써서 0086으로 바꿈

---

## 2026-11-10 · Claude · README 포트폴리오용 재구성 (#207, 0085)
- **무엇**: README를 사용자 초안 구조로 교체. 상단 `📌 해결한 문제` 3줄 + `🎯 핵심 기술` 3항목을 같은 순서(동시성 → 좌표 정합 → 비동기)로 1:1 대응. 아키텍처 mermaid → `docs/images/architecture.png`(원본 `architecture.source.html`).
- **왜**: 채용 리뷰어가 첫 화면에서 해결한 문제를 바로 파악하도록. mermaid 렌더 품질 불균일(사용자 금지).
- **파일**: `README.md`, `docs/images/architecture.{png,source.html}`, spec `0085-readme-portfolio`.
- **게이트**: ✅ `checks.sh` ALL PASS · 링크 경로 9개 존재 확인.
- **다음/주의**: 초안의 화면 스크린샷 3장(`docs/images/00-hero.png`·`01-analyze.png`·`02-result.png`)은 저장소에 없어 주석 처리 → 추가 시 해제.

---

## 2026-10-17 · Claude · 앱 구매/복원 UI + 수명주기·폴링 (#165 Slice 4B, 0084)
- **무엇**: 앱 구독 흐름(Fake 기반). 구독 포트+Fake+실 어댑터 스텁, 계정 coordinator(세대 격리·single-flight), 구매↔권한 분리 확인 상태기계, SubscriptionScreen(placeholder 교체).
- **설계**: Codex 적대적 리뷰(세션 b01zi1wtq) 선행 — 블로커 2·중대 5. (A) /me/access·identify.synced로 "이번 거래 완료" 판정 불가 → **분리 상태**(스토어 성공/서버 확인중/권한)·완료 단정 금지. (C) 세션 폐기만으론 SDK 계정 레이스 미방지 → **coordinator 직렬화+generation 폐기**. 실 SDK 설치 보류(Fake 흐름 한정)·서버 거래 확정 계약 부재는 후속. 설계 노션 기록.
- **구현**: `features/subscription`(purchasePort·FakePurchases·RevenueCatPurchases 스텁·selectPurchasePort·subscriptionStore·useSubscriptionAccount·billingApi·SubscriptionScreen) + 라우트 app/subscription.tsx + SubscriptionPromoCard onPress 콜백화(recent 라우트 주입) + _layout 배선. 기존 accountScopedStore 재사용.
- **파일**: `apps/mobile/src/features/subscription/**`(신규), `apps/mobile/app/subscription.tsx`, `app/recent.tsx`, `app/_layout.tsx`, documents/ui/SubscriptionPromoCard(+test)·RecentListScreen(+test), `.maestro/subscription.yaml`+SCENARIOS.md, spec `0084`.
- **게이트**: ✅ `checks.sh` ALL PASS · 모바일 단위 +20(store 13·화면 5·promo 2) · maestro S23(Fake 빌드 디바이스 후속).
- **다음/주의**: **출시 전** = 실 RevenueCat SDK 설치·prebuild·네이티브 빌드 검증 + 구매 소유권 증명(영수증/secure logIn) + 서버 "이번 거래 반영 확정" 계약. **Slice 5** = 샌드박스 양 플랫폼 출시 검증. 배포 미설정이면 결제 사용 불가(Fake 자동선택 금지).

---

## 2026-10-17 · Claude · identify 매핑 + 재동기화 (#165 Slice 4A, 0083)
- **무엇**: 서버 결제 계정 연결 — `POST /me/billing/identify`(인증·멱등)로 BillingCustomer 매핑 생성 + 최초 연결 직후 재동기화(매핑 전 도착 구독 흡수). Slice 2/3가 미뤄둔 매핑 생성 주체.
- **설계**: Codex 적대적 리뷰(세션 baa9hothz) 선행 — 블로커 2·중대 다수. identify≠구매 소유권 증명(블로커 A)이라 "내부 매핑만 안전"으로 재서술, 소유권 증명은 출시 전 과제. restore 이전 정책=기존 소유자 유지(블로커 D·사용자 확정). 사용자 결정으로 **4A(서버)/4B(앱) 분리** — 이번은 4A.
- **구현**: contracts billing.ts + `BillingIdentifyService`(create-only·P2002 무해·타 소유자 Conflict·reconcileCustomer) + `BillingController`(JwtAuthGuard) + 신규 `BillingModule`(Auth+Subscriptions, 잡 CLI에 Auth 안 끌어옴). e2e 플래키(병렬 공유 DB) → jest-e2e maxWorkers:1.
- **파일**: `apps/api/src/modules/billing/*`(신규 3+2 spec), `apps/api/src/app.module.ts`, `packages/contracts/src/{billing.ts,index.ts}`, `apps/api/test/billing-identify.e2e-spec.ts`, `apps/api/jest-e2e.json`, spec `0083`.
- **게이트**: ✅ `checks.sh` ALL PASS · api 단위 +8(billing) · e2e 19(identify 3+기존 16, db-e2e.sh).
- **다음/주의**: **4B(앱)** = RevenueCat SDK 설치·구매/복원 UI·계정 수명주기·구매 후 /me/access 폴링. **출시 전 과제** = 구매 소유권 증명(영수증 검증/secure logIn). Slice 5 = 샌드박스 출시 검증. 브랜치 `feat/165-purchase-identify`(develop 기준, 비스택).

---

## 2026-10-15 · Claude · 대사·재시도·운영 알림 (#165 Slice 3, 0081)
- **무엇**: 수신함 재시도 실행 + 정기 대사 + 최소 운영 리포팅. 실패 이벤트 재처리(백오프→dead-letter), 고객 재조회 보정. standalone CLI 2개(크론/수동).
- **설계**: Codex 적대적 리뷰(세션 bal47jjra) 선행 — 블로커 4. (A) processed 검사만으론 동시실행 못 막음(성공이 failed로 역행) → **원자 claim+lease 토큰 조건부 완료**. (B) 대사 "사라진 구독 expired"는 완전스냅샷·스키마 식별자 필요 → **보류**(사용자 Q1=A). (C) dead-letter MAX 종속 → **저장 enum `dead`**. 사용자 Q2=claim 수정은 Slice 3. 설계 노션(백엔드 설계 DB) 기록.
- **구현**: 스키마 enum `dead`+`leaseExpiresAt`+마이그레이션. `subscription-sync.service` 원자 claim/lease·조건부 완료·백오프·applySnapshots·reconcileCustomer. `subscription-retry.service`+`subscription-reconcile.service`+CLI 2개+`subscription-jobs-cli.module`(AppModule 비포함, retention-sweep 패턴: dry-run 기본·--execute·kill-switch·cap). processEvent가 attempts/상태/스케줄 단일 작성.
- **파일**: `packages/db/prisma/{schema.prisma,migrations/20261015010000_*}`, `apps/api/src/modules/subscriptions/{subscription-sync.service,subscription-retry.service,subscription-reconcile.service,subscription-jobs-cli.module}.ts`(+3 spec), `apps/api/src/scripts/subscription-{retry,reconcile}.ts`, `apps/api/test/subscription-jobs.e2e-spec.ts`, `.env.example`, spec `0081`.
- **게이트**: ✅ `checks.sh` ALL PASS · api 단위 47 · e2e 16(잡 5+기존 11, `db-e2e.sh`, 마이그레이션 실적용).
- **다음/주의**: 브랜치 `feat/165-subscription-reconcile`는 Slice 2(`feat/165-revenuecat-webhook`) **위 스택** — PR base=Slice 2 브랜치, Slice 2 머지 후 develop 재타겟. 보류: 드리프트 만료(스키마+완전스냅샷)·identify 매핑(Slice 4)·샌드박스 검증(Slice 5)·능동 알림.

## 2026-10-15 · Claude · RevenueCat 실연결 — 웹훅·REST (#165 Slice 2, 0080)
- **무엇**: Slice 1의 포트 뒤 모킹을 실연결. RevenueCat REST 어댑터(v1 subscribers 재조회) + 인증 웹훅 라우트(공개) + 설정 바인딩. 운영 경로 활성(env 주입 시).
- **설계**: Codex 적대적 리뷰(세션 01a13e7c) 선행 — 블로커 4 반영. (A) 재진입: processed만 duplicate·failed/received 재처리(5xx 재전송이 실패를 올바르게 재처리). (B) externalId=customerId:productId(RC v1 실제 단위, 이전/병합 Slice 5). (C) 환경 격리=서버 단일환경 바인딩(sandbox skip, 스키마 불변). (E) lazy 매핑 제거(인증≠소유권, 생성은 Slice 4). 설계 노션(백엔드 설계 DB) 기록.
- **구현**: `revenuecat-billing-provider.ts`(store→platform·레지스트리 period·active→grace→expired·404/네트워크 ok:false)·`revenuecat-webhook.guard.ts`(정적 Authorization 상수시간+선택 HMAC raw Buffer·5분)·`subscriptions.controller.ts`(POST /billing/revenuecat/webhook, provider_error→503)·`subscription-sync.service.ts`(재진입+환경 게이트)·`subscriptions.module.ts`(useFactory 바인딩+필수설정 검증)·`main.ts`(rawBody). db 순수함수 2개·`.env.example` RC 섹션.
- **파일**: `apps/api/src/modules/subscriptions/*`(신규 4+수정 2), `apps/api/src/main.ts`, `packages/db/src/subscription-ops.ts`, `apps/api/test/revenuecat-webhook.e2e-spec.ts`(+기존 e2e ConfigModule 수정), `.env.example`, spec `0080-revenuecat-webhook-sync/*`.
- **게이트**: ✅ `checks.sh` ALL PASS · api 단위 51 · e2e 11(웹훅 7+기존 4, `db-e2e.sh`).
- **다음/주의**: 재시도 실행 루프·대사·누락탐지·알림 = **Slice 3**. 앱 구매/복원·identify(매핑 생성) = **Slice 4**. 샌드박스 양 플랫폼 출시검증 = **Slice 5**. 실 RC 계정·키는 배포 env(코드는 미설정 시 Unconfigured+웹훅 전부 거부). product id(DEFAULT_PRODUCT_PERIODS)는 스토어 설정 시 확정.

## 2026-10-09 · Claude · PR 머지 시 이슈 체크박스 자동 동기화 (#183, 0072)
- **무엇**: 머지 후 사람 개입 0으로 이슈 완료 조건을 spec Acceptance 상태로 미러(A) + PR 시점 spec 준비성 검사(B'). #153 2단계.
- **설계**: 적대적 토론 → A+B' 확정(사용자). Action은 거울(상태만)·머지 후 검증 항목은 REASON_MARK 사유 있는 미체크로 역설 해소·이슈는 head 브랜치+closingIssuesReferences로·B'는 사유 없는 미체크만 실패·#116은 TASKS 비의존.
- **구현**: issue-sync 순수 코어 `syncIssueFromSpec`(--issue N) 분리 · records `inspectSpecReadiness` · `.github/scripts/{lib/github.mjs,issue-sync-merged.mjs,pr-check-spec.mjs}` · `pr-issue-sync.yml`(pull_request_target·merge_commit_sha만 체크아웃) · pr-ai-review.yml B' 스텝. 테스트 30건.
- **게이트**: `checks.sh` ALL PASS.
- **#169 정정**(사용자 확인): `--issue 169`로 0063 기준 8/8 미러(이슈 0/8이었음) — 새 경로 첫 동작 확인.
- **이번에 드러난 공백**: 기존 done 게이트는 doneSpecIds(TASKS 행) 기반이라 0040류 미방문 → PR별 inspectSpecReadiness로 닫음. Action live는 로컬 미검증(실제 머지 시 확인).
- **파일**: `.github/{scripts/*,workflows/*}`·`agents/harness/{evals/issue-sync.mjs,lib/records.mjs,loop.md,branch-and-issue.md}` · spec 0072.
- **다음/주의**: PR(머지 직접). 보안: pull_request_target는 base/merge-sha만 체크아웃·fork 코드 실행 금지. 재측정은 별도.

---

## 2026-10-09 · Claude · 애매한 요청 대책: 질문 먼저 + "애매한 곳·가정" 칸 (#182, 0071)
- **무엇**: 요청 애매하면 구현 전 질문 규칙(loop.md·AGENTS.md) + prd 7번 칸 "애매한 곳·가정" 필수화 + `checkFolderPrd` 검사(도입 0071 이후).
- **구현**: 템플릿 7번 칸 이름·안내 줄(`(`로 시작→빈 칸 취급). records.mjs `ASSUMPTION_REQUIRED_FROM`·`assumptionSection`·`checkAssumptions`(안내 줄 무시·줄 끝 괄호 표시 요구·"없음" 단독). 테스트 11케이스.
- **게이트**: `checks.sh` ALL PASS(folder 19건, 자기 0071 prd 통과·기존 면제).
- **이번에 드러난 공백(막힘)**: 정규식 `\b`가 JS에서 ASCII 기준 → **한국어 뒤 경계 매칭 실패**(`애매한 곳·가정\b`·`^없음\b`). 자기 적용이라 가드가 버그 검사를 즉시 적용→records.mjs 수정 교착. 탈출: prd 제목 일시 변경으로 가드 통과→정규식 `(?![가-힣])` 교정→복원. → **한국어 경계는 `\b` 금지, `(?![가-힣])`**.
- **파일**: `agents/harness/{loop.md,lib/records.mjs,lib/records.folder.test.mjs}`·`AGENTS.md`·`agents/intent/templates/prd.md` · spec 0071.
- **다음/주의**: PR(머지 직접). #183은 0072. 질문 먼저 규칙 상시 적용.

---

## 2026-10-09 · Claude · 측정 도구 "체크 수동 지시" 교정 (#184, 0070)
- **무엇**: `pnpm metrics`의 "체크 수동 지시" 과대계상 교정 + `[보완]` 반영률 기간 적용. harness-lab 0031(PR #44·#45) 로직 이식.
- **구현**: lib.mjs `CHECK_REQUEST` 요청형 좁힘·`typedText`(태그/붙여넣기 제거)·`inPeriod`·`toEvents`(대화요약 제외·uuid 중복제거). metrics.mjs `followupSection` 기간 적용·`recallSection` 파일 합쳐 toEvents 1회(#45). 고유부(REASON_MARK 경로·도구키 `id ?? name+input`·BASELINE·TASK-) 유지.
- **게이트**: `checks.sh` ALL PASS(metrics lib 11건).
- **이번에 드러난 공백**: 넓은 regex가 "체크박스" 언급·셸 출력·붙여넣기·uuid 중복까지 세서 2026-10-02 "2일 5회" 오판. → 직접 친 요청만.
- **검증**: 연구 세션(af7a29b6) 제외 재측정 체크 수동 지시 **3·0·1회**(이슈 손 확인 값 일치).
- **파일**: `agents/harness/metrics/{lib.mjs,metrics.mjs,lib.test.mjs}` · spec 0070.
- **다음/주의**: PR(머지 직접). 재측정은 추후 별도. #182·#183도 0070 다음 번호를 노렸으니 착수 시 번호 재확인.

---

## 2026-10-09 · Claude · 보관 만료 실삭제 잡 (#164 · TASK-006 ③)
- **무엇**: 보관 만료 **무료(TEMPORARY)** 문서 물리 삭제(DB+S3). DELETING 상태·DeletionAudit·후보 판정 순수함수·dry-run 기본 standalone 스크립트.
- **설계**: 적대적 리뷰(2026-10-09, 코드 대조) 반영(0069). **범위 축소(사용자 확정): SAVED 삭제는 #165로** — SAVED 문서 부재(미검증)·lapsedAt 없음·구독 스냅샷→CAS 재구독 TOCTOU 데이터손실. 안전지연 LAG 3일·S3 전키 성공 후에만 행삭제(NotFound만 성공)·목록 `retentionState<>'DELETING'`·중단상한·DeletionAudit(삭제 전)·kill-switch·setInterval 금지.
- **구현**: `packages/db` enum DELETING·DeletionAudit·마이그레이션 + retention-ops(순수+raw SQL make_interval CAS). `apps/api` retention 모듈(documentDeletionKeys·RetentionSweepService dryRun/execute)·scripts/retention-sweep.ts(standalone, dry-run 기본). 목록 쿼리 DELETING 제외.
- **게이트**: `checks.sh` **ALL PASS**(api +retention-ops 9·keys 4·sweep 5).
- **이번에 드러난 공백**: DELETING은 #163 documentVisible default-deny로 상세/저장 자동 안전하나 **목록 쿼리는 미경유** → 명시 제외 추가(리뷰 C4). S3 end-to-end는 실 Postgres+MinIO 필요(Docker off) → 백엔드 기동 시 migrate deploy + 통합/ dry-run.
- **파일**: `packages/db/{prisma/schema.prisma,prisma/migrations/20261009010000_add_retention_delete,src/retention-ops.ts,src/documents-ops.ts,test/recall.integration.mjs}` · `apps/api/src/{modules/retention/*,scripts/retention-sweep.ts,app.module.ts}` · spec 0069.
- **다음/주의**: PR(머지·CI 직접, feat/163 위 스택 — #163 먼저 머지). 운영은 **dry-run 먼저** 확인 후 --execute. 후속 TODO: multi-revision(TASK-007) 구키 누수·중단 draft/failed tmp 누수·SAVED 삭제(#165)·크론 등록.
- **e2e(2026-10-09, 실 Postgres+MinIO)**: #163 저장 엔드포인트(403→200→멱등→목록 SAVED→만료 게이트 통과) + #164 스윕(dry-run→execute, 후보 행·S3 3키 삭제·대조군 유지·DeletionAudit). **실버그 포착·수정**: Prisma가 number를 bigint 바인딩 → `make_interval(days => bigint)` 42883 에러 → `::int` 캐스트(3곳). 단위는 모킹이라 미포착 → e2e 가치 입증. 수정 후 checks.sh ALL PASS.

---

## 2026-10-09 · Claude · 분석 결과 장기 보관 전환(저장하기) (#163 · TASK-006 ②)
- **무엇**: 결과를 계정에 장기 보관하는 **저장하기**. `Document.retentionState`(TEMPORARY|SAVED)+`savedAt` 추가, 상세(410)·목록·저장이 공유하는 보관 판정 순수 함수, 멱등 저장 API, 앱 저장 버튼(기능 플래그 OFF).
- **설계**: 적대적 리뷰(2026-10-09, 코드 대조) 반영(0068). **DELETING은 #163에서 제외**(순수함수 default-deny, #164가 추가)·**0행 응답 결정표**(owner 404 먼저·bare rowcount 금지)·**write-time capture·durable grant**(게이트 구독 재확인 안 함)·**#163은 #164+#165 전까지 비활성**(플래그 OFF).
- **구현**: `packages/db` enum·2필드·마이그레이션 + `documentVisible`/`canTransitionToSaved`(documents-ops) + 목록 쿼리 SAVED 포함. `apps/api` `POST /me/documents/:id/save`(레포 `saveDocumentCas` $executeRaw CAS·`userCanSave`, 서비스 결정표) + 상세 게이트 `isRetentionActive`→`documentVisible`. `apps/mobile` `saveDocument` API·`useSaveDocument` 훅·ResultScreen `onSave` 버튼·`SAVE_DOCUMENT_ENABLED=false`.
- **게이트**: `checks.sh` **ALL PASS**(api 15스위트/+retention-visibility 15·save 8, mobile +useSaveDocument 7·documentsApi save 3).
- **이번에 드러난 공백**: terminal 불변식(done|partial⟺completedAt·retainUntil 원자 세팅)은 기존 reaggregateAndBump로 충족 — parity 테스트로 교차 확인. DB 통합(recall.integration SAVED parity)은 Docker 데몬 off로 미실행 → 백엔드 기동 시 migrate deploy와 함께.
- **파일**: `packages/db/{prisma/schema.prisma,prisma/migrations/20261009000000_add_document_retention_state,src/documents-ops.ts,test/recall.integration.mjs}` · `packages/contracts/src/documents.ts` · `apps/api/src/modules/documents/*` · `apps/mobile/src/features/documents/*`·`features/result/*`·`shared/config/featureFlags.ts`·`app/result.tsx` · spec 0068.
- **다음/주의**: PR(머지·CI 직접). 저장 버튼은 플래그 OFF→비노출·maestro 미대상(#164/#165 랜딩 시 승격). **#164(실삭제)는 이 브랜치 위 스택**(retentionState 의존·DELETING enum은 #164). #164에 넘길 제약: DELETING 비가역·유예 완전경과 후 진입·Page.finalKey 열거 후 행 삭제.

---

## 2026-10-08 · Claude · 결과 화면 Skia 하이라이트 전환 + 구역 탭 (#176)
- **무엇**: 결과 이미지 블록을 RN `<Image>`+react-native-svg → **Skia `<Canvas>`**로 교체. #175가 내려준 서버 정규화 이미지를 그리고 위험 구역을 색칠(채움+테두리), **사진 구역 탭 → 조항 선택**. 설명 구간(DragSheet/ClauseList)은 불변.
- **설계**: Codex 적대적 검토(2026-10-08) 결론 반영(0067). `current.normalizedImage` 이미 존재(threading 불필요), 좌표 기준=normalizedImage.{width,height}(boxes 동일 공간). 하위호환: 정규화 없는 구버전은 기존 Image+SVG.
- **구현**: `lib/hitTest.ts`(순수: 역변환·겹침 작은박스 우선·44pt) + `ui/SkiaHighlightCanvas.tsx`(useImage+Canvas+RoundedRect+Gesture.Tap→runOnJS(hitTest)) + ResultScreen 3분기. skImage 로드 게이트로 stale 혼합 방지, revision identity는 current에서 구조적 보장.
- **게이트**: `checks.sh` **ALL PASS**(mobile 292, +hitTest 5). 
- **이번에 드러난 공백**: useImage가 세대 검증 없음 → skImage!=null 게이트로 이미지+박스 동시 렌더. 재열람 경로(imageByPageId 빈값)도 normalizedImage.url로 이제 이미지 복원.
- **파일**: `apps/mobile/src/features/result/{lib/hitTest.ts,lib/hitTest.test.ts,ui/SkiaHighlightCanvas.tsx,ui/ResultScreen.tsx}` · spec 0067.
- **다음/주의**: PR(머지·CI 직접). **구역 탭·색칠·메모리 시뮬 육안은 백엔드+로그인+분석 후**(maestro는 캔버스 제스처 자동화 어려움). web은 CanvasKit 프리로드 경로 확인 후속.

## 2026-10-08 · Claude · 결과 정규화(upright) 이미지 영속·제공 (#175)
- **무엇**: worker가 OCR 입력으로만 쓰고 버리던 upright(EXIF 정규화) 이미지를 결과용 asset으로 S3에 영속하고, 분석 결과에 `normalizedImage{url,width,height,revision}`(presigned GET)로 제공. 결과 Skia 전환(#176)의 좌표 정합 기반.
- **설계**: Codex 적대적 검토(2026-10-08) 반영. A안(서버 정규화본) 확정. **결정적 키**(`documents/{doc}/pages/{page}/r{rev}/normalized.jpg`)로 worker 쓰기·api presign이 동일 키 재구성 → **DB 마이그레이션 없음**(SDD §4 Q1 확정, 리스크↓).
- **구현**: contracts `normalizedImageSchema`+`normalizedImageKey`+필드(08 계약) · worker `StoragePort.putObject`+S3 PutObjectCommand, processor가 validateImage 직후 uprightBytes를 best-effort put(재디코드 없음) · api `StoragePort.presignGet`+MinioAdapter, AnalysisService `attachNormalizedImages`(완료 페이지에 TTL 3600s presigned GET). 보관 만료(410)는 getAnalysis 선차단 → 만료 문서 URL 미발급.
- **게이트**: `checks.sh` **ALL PASS**. 신규 테스트 — contracts(스키마·키), worker(putObject 호출·키), api(부착/미부착·presign 키).
- **이번에 드러난 공백**: worker uprightBytes가 OCR 뒤 버려짐(핵심 공백) · isSizeConsistent(크기)만으론 EXIF/다른페이지 못 거름 → revision으로 묶음 · S3 물리 cleanup 잡 부재(#164).
- **파일**: `packages/contracts/src/{analysis.ts,analysis.spec.ts}` · `apps/worker/src/{ports/storage.port.ts,adapters/s3-storage.adapter.ts,analysis.processor.ts,analysis.processor.spec.ts}` · `apps/api/src/{ports/storage.port.ts,adapters/minio-storage.adapter.ts,modules/analysis/{analysis.service.ts,analysis.module.ts,analysis.service.spec.ts}}` · spec 0066.
- **다음/주의**: PR(머지·CI 직접). 물리 삭제는 #164(결정적 키 참조). EXIF 1~8 실측 fixture 후속. 머지 후 #176(앱 Skia)이 `normalizedImage.url` 소비. 실 백엔드 스모크(put→presign→앱 로드)는 로컬 기동 후.

## 2026-10-07 · Claude · 마이페이지·최근목록 시뮬 육안 검증 (#171·#173)
- **무엇**: 두 리디자인의 마지막 Acceptance(시뮬 육안)를 실제 시뮬레이터에서 검증·기록. 화면 리디자인 세트 전 화면 시안 일치 입증 완료.
- **방법**: 로컬 백엔드(postgres 5433·redis 6380·네이티브 MinIO·API·worker·Metro) 기동 + 카카오 로그인(사용자 직접). 기존 분석 3건(10/4, 7일 보관 내) 조회.
- **결과**: 마이페이지 — ScreenHeader(뒤로+"마이페이지")·중앙 프로필 블록(아바타+"박경찬" extrabold+카카오 로그인)·남은 무료 분석 0회(primary·tabular-nums)·FAQ 아코디언·1:1 문의·로그아웃(red+LogOut) 시안 일치, 뒤로→홈 복귀. 최근목록 — 헤더 부제 고정·카드 3건(썸네일·"계약서·1장"·"10/4 · ● 위험 N건"·"3일 후 삭제" pill)·red 위험도 점·구독 예고 카드 시안 일치.
- **게이트**: N/A(문서·검증). 코드 변경 없음.
- **파일**: spec 0064·0065 prd/trace(Acceptance 시뮬 육안 [x]+검증 로그). 이슈 #171·#173 Acceptance 동기화.
- **다음/주의**: 무료 분석 0회여도 조회는 쿼터 소모 없이 정상(화면 표현만). PR #174 머지·CI 직접. 머지 후 백엔드 teardown.

## 2026-10-07 · Claude · 최근목록 리디자인 (#173)
- **무엇**: 최근목록(RecentListScreen)을 시안에 맞춰 — 자체 상단바 → #171 공용 `ScreenHeader`(부제 헤더 고정), empty → 공용 `EmptyState`. TASK-U5(U4~5 분리 ②, 화면 리디자인 세트 완료).
- **설계**: #171 착수 시 Claude 서브에이전트 토론에서 두 화면 함께 확정. 공용 신설 없음(ScreenHeader 소비). DocumentRow 썸네일 이미 48×60이라 미변경·구독 카드 유지(전제 교정).
- **게이트**: PASS (checks.sh ALL PASS — mobile 287·ui 68). RecentListScreen render 3 신규.
- **이번에 드러난 공백**: "7일 보관" 안내가 ListHeaderComponent라 스크롤 시 사라짐 → 헤더 subtitle로 고정. empty 인라인 → 공용 EmptyState(py-16 wrapper로 위치 보존).
- **파일**: `apps/mobile/src/features/documents/ui/{RecentListScreen.tsx,RecentListScreen.test.tsx}` · spec 0065. (DocumentRow·구독 카드 불변)
- **다음/주의**: PR #174(머지·CI 직접). 시뮬 육안은 마이페이지(#171)와 함께 백엔드+로그인 후. 화면 리디자인 세트(홈·분석진행·결과·전체보기·마이페이지·최근목록) 완료.

## 2026-10-07 · Claude · 마이페이지 리디자인 (#171)
- **무엇**: 마이페이지를 확정 시안에 맞춰 — 네이티브 Stack 헤더 → 공용 커스텀 `ScreenHeader`, 로그아웃 raw Pressable → `ListRow tone="danger"`, 프로필 블록 폴리시, FreeQuotaRow 값 accent+tabular-nums. TASK-U4(U4~5 분리 ①).
- **설계**: Codex 대신 **Claude 서브에이전트로 적대적 설계 토론**(사용자 지정 "다른 세션 불러 토론"). 결론: 공용 신설 ScreenHeader 1개로 제한, MenuRow 승격 폐기→ListRow tone 흡수. 전제 교정(썸네일 이미 48×60·DocumentRow 홈과 공용 아님·profile SafeAreaView 필수).
- **게이트**: PASS (checks.sh ALL PASS — ui 68·mobile 284). screen-header 4·list-row tone 2·ProfileScreen render 3 신규.
- **이번에 드러난 공백/부수**: profile만 네이티브 헤더라 앱 내 혼자 튐 → 커스텀 전환=일관 회복. 커스텀 전환 시 SafeAreaView 누락하면 노치 겹침(필수). expo-doctor가 expo-constants 패치 기대 드리프트(57.0.20 vs 57.0.21)로 실패 → `expo.install.exclude` 추가(기존 minimumReleaseAge 홀드 패턴, bump은 expo 번들과 중복).
- **파일**: `packages/ui/src/{screen-header.tsx,screen-header.test.tsx,list-row.tsx,list-row.test.tsx,index.ts}` · `apps/mobile/{app/_layout.tsx,app/profile.tsx,package.json}` · `apps/mobile/src/features/{profile/ui/ProfileScreen.tsx,profile/ui/ProfileScreen.test.tsx,entitlement/ui/FreeQuotaRow.tsx}` · `.maestro/profile-back.yaml` · spec 0064.
- **다음/주의**: PR #172(머지·CI 직접). 시뮬 육안(아바타 72px·이름 19px·스와이프백)은 백엔드+로그인 후. 이어서 최근목록 리디자인(TASK-U5, 새 이슈 — ScreenHeader 소비).

## 2026-10-04 · Claude · 분석 결과 "전체 보기" 드래그 바텀시트 (#169)
- **무엇**: 결과 화면 조항 목록을 2단계(collapsed↔full) 드래그 바텀시트로 — 전체화면 스크롤 + 접기. 공용 `DragSheet`(packages/ui) 승격 + ResultScreen 통합.
- **설계**: Codex 토론(spec 0063 §2 대안). 2스냅(3단계 과설계), 시트=이미지 독립 절대배치(좌표 0022 불변), full에서 이미지 불투명 가림(unmount 금지), 트리거=SectionHeader 버튼+핸들 탭·드래그(드래그 전용 금지 WCAG), full 조항 탭→접힘+강조, snapIndex=ResultScreen 로컬. 구현은 gorhom 대신 reanimated+gesture-handler 직접(Reanimated4/SDK57 호환 미확정 회피).
- **게이트**: PASS (checks.sh ALL PASS — ui 56·mobile 281). drag-sheet.lib·result/sheet 순수 단위 신규, maestro S20 전체 보기 열기→접기.
- **이번에 드러난 공백/버그**: (1) `@clause-lens/ui` 배럴이 DragSheet→reanimated eager import → 배럴 소비 모바일 테스트 전부 worklets 네이티브 init(loadUnpackers) 실패 → jest.after-env에 worklets 비의존 reanimated mock + gesture-handler jestSetup. (2) 시뮬 실측서 Pan .onEnd 워클릿이 JS 함수 resolveSnapIndex 동기 호출 → Worklets 에러 → runOnJS로 수정.
- **파일**: `packages/ui/src/{drag-sheet.tsx,drag-sheet.lib.ts,drag-sheet.test.ts,index.ts}`·`packages/ui/package.json` · `apps/mobile/src/features/result/{ui/ResultScreen.tsx,lib/sheet.ts,lib/sheet.test.ts}` · `apps/mobile/{jest.config.js,jest.after-env.js,.maestro/result.yaml}` · spec 0063.
- **접근성(구현 완료)**: reduce-motion 게이트·핸들 a11y(role/label/expanded)·hitSlop·44pt·전환 버튼 병행(드래그 대체, WCAG 2.2). **미구현 아님** — 온디바이스 VoiceOver/TalkBack·reduce-motion **실측**만 후속(#167 시뮬 육안 후속과 동일 기준).
- **다음/주의**: 시뮬 실측 collapsed·full·드래그 OK(실 Vision+Claude 조항 4건). PR #170(머지 대기, CI·머지 직접). 조항 탭→접힘 육안·a11y 온디바이스 실측·목록 최상단 당겨 접기는 후속.

## 2026-10-03 · Claude · 분석 결과 화면 리디자인 (#167)
- **무엇**: 확정 시안대로 결과·하이라이트 화면 비주얼 리디자인 — 헤더(닫기+페이지 네비 알약)·섹션 헤더("확인이 필요한 조항 N"+힌트)·이미지 카드·조항 배지 점·0건 안심 EmptyState·항상 참고 고지 푸터. 로직(좌표·상태·스냅샷) 불변.
- **설계**: Codex 토론 반영(sdd §2 대안). Pager 공용 승격(1-based·total===1만 정적·0 숨김), riskTone(low) success→neutral(초록=안심 보존)+토큰 neutralBg/neutralText 역할 추가, SectionHeader hint·EmptyState tone 최소 확장, 이미지 바깥카드/안쪽 측정뷰 분리(좌표 정합).
- **게이트**: PASS (checks.sh ALL PASS — mobile 272·ui·harness 등). pager 단위 6건 신규.
- **이번에 드러난 공백**: 낮음 위험 표현이 success(초록)였음 → 안심/0건과 의미 충돌 → neutral로 통일. color() light 고정이라 다크 미보장(후속). 시안 색(slate100/600)이 기존 neutral(50/500)과 불일치 → 역할 추가.
- **파일**: `packages/tokens/{semantic.js,tailwind-preset.js,index.d.ts}` · `packages/ui/src/{pager,section-header,empty-state,icon-badge,tone}.*` · `apps/mobile/src/entities/clause/lib/risk.*` · `apps/mobile/src/features/result/ui/{ResultScreen,ResultHeader,ClauseCard,HighlightOverlay}.tsx` · `.maestro/result.yaml` · spec 0045.
- **다음/주의**: 시뮬 육안 검증(포트폴리오 스크린샷) 남음. PR(머지 대기). 노션 15·16 내용칸 정리는 Query 한도 풀리면.

## 2026-10-02 · Claude · 구독 상태·권한 모델 (TASK-006 ①, #162)
- **무엇**: `Subscription` 엔티티 + `EntitlementCharge.source`(FREE|SUBSCRIPTION) + 순수 권한/월쿼터 로직(`subscription-ops`) + `reserveAnalysis`/`settleAnalysis`(근거 선택·정산) + `GET /me/access`. 결제·보관전환·실삭제는 ②#163·③#164·④#165.
- **설계**: ADR-12(Codex 2026-10-02) — 혜택=보관 무제한+분석 월 50, 결제=IAP+RevenueCat(SubscriptionProvider 포트). 구독 쿼터=charge 행 수(캘린더월 UTC), 접수 근거 고정.
- **게이트**: PASS (api 28건 + checks.sh ALL PASS). 마이그레이션 SQL은 `migrate diff`로 생성 후, 사용자 승인하에 `migrate reset`으로 dev DB 전체 재적용·검증(드리프트 해소, status "up to date").
- **이번에 드러난 공백**: 구독 쿼터 reserve가 소프트 한도(count-then-insert, R1) — 엄격 원자화(카운터/락)는 후속. dev DB 마이그레이션 드리프트는 reset으로 정리(Prisma가 AI의 reset을 차단 → 사용자 명시 동의 필요).
- **파일**: `packages/db/{prisma/schema.prisma,src/subscription-ops.ts,src/entitlement-ops.ts,src/analysis-ops.ts}` · `apps/api/.../documents.repository.ts`·`entitlement.{controller,service}.ts` · `packages/contracts/src/access.ts` · spec 0062.
- **다음/주의**: PR(머지 대기). 구독 행은 ④가 생성 — 지금은 시드 단위 테스트로 검증. 이어서 ②#163 보관 전환.

## 2026-10-02 · Claude · 결과 격리 세션 하드닝 (#76)
- **무엇**: 결과 화면 교차 사용자 격리를 2축으로 분리 — 가시성=분석 소유자(`canUseAnalysisSnapshot`), 이미지 오버레이=업로드 소유자(`canUseUploadImages`). `analysisStore.ownerUserId` 추가·`useAnalysis.start`에서 인증 userId로 스탬프. 로그아웃·계정 변경 시 `useResultSessionReset`(신규, `_layout` 마운트)가 analysis·upload reset. 업로드 스냅샷 불일치/부재 시 `imageByPageId={}`로 목록-only 저하.
- **왜**: 격리의 유일 방어가 업로드 소유자 하나였고(load-bearing), analysisStore엔 소유자 없음·로그아웃 시 미리셋. PR #75 리뷰 P1 후속(#76).
- **설계**: 착수 전 Codex 토론 — 2축 분리 + 2중 방어(스탬프=가시성 경계·매 판정, 리셋=메모리 위생). 리셋은 전용 훅(useAccountResourceSync는 account-scoped 전용이라 변형). 근거 spec 0061 sdd/trace.
- **게이트**: PASS (mobile 36 + checks.sh ALL PASS).
- **이번에 드러난 공백**: 완료 RECORD 단계(issue-sync·JOURNAL·노션)를 "게이트+PR"에서 끝났다고 반복 누락 → loop.md 자기점검을 매 태스크 강제(메모리 반영). gh issue develop가 기존 브랜치 재연결 불가라 issue-link 실패(실제 종료는 PR Closes).
- **파일**: `features/analysis/model/{analysisStore,useAnalysis}.ts` · `widgets/result-source/{lib,model}` · `shared/model/useResultSessionReset.ts`(신규) · `app/_layout.tsx` · spec 0061.
- **다음/주의**: PR #160(머지 대기). 재진입 영속=TASK-006, 같은 사용자 재로그인 세션 generation=후속. 남은 이슈 #63.

## 2026-10-02 · Claude · 앱 access 토큰 자동 갱신 (#126)
- **무엇**: 공통 HTTP 계층(`shared/api/client.ts`)에서 401 → refresh → 원 요청 1회 재시도. 세션 매니저(`features/auth/model/authSession.ts`, 신규)가 single-flight·세대 비교·무효화 소유. `authApi.refresh` + `AuthRefreshRejectedError`(401/403=확정 거부, 그 외=일시 장애). authStore가 게이트웨이·onAuthLost 배선(서버 logout 부르는 signOut과 분리).
- **왜**: 서버 `/auth/refresh`는 있으나 앱 미호출 → access 15분 TTL 후 업로드 중 401·강제 로그아웃(#123 Maestro 재현). 이슈 첫 완료조건이 구현 없이 체크된 거짓 완료였음.
- **설계**: 착수 전 Codex 토론 — client 전송+재시도/세션 매니저 동시성/refresh는 base fetch(루프 차단)/확정 인증 실패만 세션 정리(일시 장애는 유지). spec 0060.
- **게이트**: PASS (단위 15 신규 + checks.sh ALL PASS). PR #159 머지. 리뷰 P1 4건 반영(스코프·기본값·순서).
- **파일**: `shared/api/client.ts` · `features/auth/{api/authApi,model/authSession,model/authStore}.ts` · spec 0060.
- **다음/주의**: Maestro 15분 실측=e2e 일괄, 토큰 인자 제거 전면 리팩터=후속. Notion(01·03·13 ADR-10·주차) 기록 완료.

## 2026-10-02 · Claude · 원문 고정(request.md) + PR 리뷰 원문 대조 (#155)
- **무엇**: `pnpm request <이슈>`로 이슈 본문을 `specs/<폴더>/request.md`에 1회 복사(불변). 가드(`decideEdit`)가 기존 request.md 수정 차단 + 게이트(`inspectTaskFolder`)가 0059부터 존재 필수. PR AI 리뷰(`pr-ai-review.mjs`)가 연결 이슈 본문+request.md를 입력으로 받아 요구별 대조(순수 모듈 `lib/review-prompt.mjs` 분리·테스트).
- **왜**: 요약 전달 시 결함 누락(harness-lab 46%/결함34 → 원문 고정 100%/0). PR 리뷰가 원문을 안 보던 구조.
- **설계**: Codex 토론 — 전체 복사/불변+존재 강제/리뷰는 이슈+request.md 둘 다/AGENTS+branch-and-issue 문서화. spec 0059.
- **게이트**: PASS (단위 17 신규 + checks.sh ALL PASS). PR #158 머지. 리뷰 P1(스코프) 오탐 대응.
- **파일**: `agents/harness/evals/request.mjs`(신규) · `records.mjs` · `.github/scripts/{pr-ai-review.mjs,lib/review-prompt.mjs}` · AGENTS.md · branch-and-issue.md · spec 0059.
- **다음/주의**: ② 실동작은 이 PR 리뷰로 확인됨. Notion(10 하네스 DB·주차) 기록 완료.

## 2026-10-02 · Claude · 잔재 폴더 게이트 오탐 해소 (#154)
- **무엇**: 자동 기록(trace.auto)을 spec 폴더 밖 `.harness/trace/`로 이동(원인 제거) + 게이트가 미추적 trace.auto류만 있는 잔재 폴더를 스킵(fail-open — 비-git·git 오류면 잔재로 안 봄). `check-task-records`가 스킵 시 stderr 로그.
- **왜**: 브랜치 전환 시 미추적 trace.auto.jsonl만 남은 폴더를 게이트가 "prd/sdd 없는 spec"으로 오탐 FAIL(반복 재발).
- **게이트**: PASS. PR #157 머지. 리뷰 P1(git throw·trim·스킵 은닉) 대응(git() 내장 방어 + fail-open 보강).
- **파일**: `hooks/trace.mjs` · `lib/records.mjs` · `evals/check-task-records.mjs` · `.gitignore` · spec 0058.
- **다음/주의**: Notion(10 하네스 DB·주차) 기록 완료.

## 2026-10-02 · Claude · 체크박스 동기화·폴더형 spec 검사 (#153)
- **무엇**: `pnpm issue-sync`·done 게이트가 폴더형 spec(prd.md의 `### Acceptance`)을 인식하도록 수정(`acceptanceSourceForIssue`). `replaceIssueAcceptance`가 뒤따르는 `###` 섹션을 삼키지 않게 경계 수정.
- **왜**: issue-sync가 단일 파일 spec만 가정해 폴더형(0025~)에서 동작 안 함.
- **게이트**: PASS. PR #156 머지. 리뷰 반영.
- **파일**: `lib/records.mjs` · `evals/issue-sync.mjs` · spec 0057.
- **다음/주의**: Notion(10 하네스 DB·주차) 기록 완료.

## 2026-10-02 · Claude · 프로필 화면 로직 커스텀 훅 분리 (#120)
- **무엇**: `features/profile/ui/ProfileScreen.tsx`의 로직(포커스 시 잔량 재조회·로그아웃 확인 Alert·1:1 문의 안내·로그인 수단 라벨)을 `features/profile/model/useProfile()` + 순수 함수 `lib/providerLabelOf()`로 추출. ProfileScreen은 렌더 전용. **동작 불변**.
- **위치 판단**: #118·#119와 달리 widgets 불가 — ProfileScreen이 features 레이어라 widgets 훅 import는 역방향. 같은 슬라이스 model로(기존 ui의 auth·entitlement 교차 import는 model로 이동, 신규 아님).
- **검증**: 단위 9 추가 · 타입체크 PASS · e2e profile·logout-cancel PASS(로그인 상태 시뮬, 홈 대기 문구만 바꾼 임시 사본). 게이트는 처음에 Task records만 FAIL(브랜치 전환 잔재 0042 폴더, git 미추적) → 사용자 정리 후 **ALL PASS**.
- **이번에 드러난 공백**: 브랜치 전환 시 git 미추적 `trace.auto.jsonl`이 남아 다음 브랜치 게이트를 깨뜨림(0039에 이어 재발) — 하네스에서 미추적 자동 기록만 있는 폴더 처리 규칙 필요. jest가 타입 검사를 안 해 `null` 타입 불일치는 tsc에서만 잡힘.
- **파일**: `features/profile/{lib/providerLabel*,model/useProfile*,ui/ProfileScreen.tsx}` · spec 0043 · TASKS(R3).
- **다음/주의**: 리팩토링 시리즈(R1~R3) 완료 후 frontend-architecture에 widgets 사용 사례·"features 화면 훅은 같은 슬라이스 model" 규칙 반영. ProfileScreen 상위 레이어 이동은 후속 판단. Notion 미기록(사용자 직접 정리).

## 2026-10-02 · Claude · 결과 route 판정 로직 커스텀 훅 분리 (#119)
- **무엇**: `app/result.tsx`의 경로 판정(스토어 6개 구독·`isLive`·`imageByPageId`)을 `src/widgets/result-source/`로 추출. `useResultSource(documentId)` → 판별 유니온 `{ kind: "live" | "review" | "none" }` · 순수 함수 `isLiveResult`·`toImageByPageId`. route는 `kind` 분기 렌더 + 네비게이션만. **동작 불변**.
- **왜**: #118과 같은 "마크업·로직 분리" 시리즈(사용자 지시). 결과 격리(소유자 일치) 판정이 테스트 불가였음.
- **검증**: 단위 14 + 게이트 **ALL PASS**. 시뮬 실측: 최근 목록 → 결과(review 경로) → 닫기 정상. live 경로는 무료 0회라 단위로 커버.
- **이번에 드러난 공백**: 기존 Maestro 홈·결과 시나리오(capture-empty·recent·result 등)가 홈 리디자인 전 문구라 깨져 있음 — 리디자인 태스크에서 시나리오 트리거(문구 변경→yaml 동기화)가 누락됨.
- **파일**: `apps/mobile/src/widgets/result-source/**`(신규) · `apps/mobile/app/result.tsx` · spec 0042 · TASKS(R2).
- **다음/주의**: #120 ProfileScreen. Maestro 시나리오 문구 동기화 별도 이슈 필요. Notion 미기록(사용자 직접 정리).

## 2026-10-02 · Claude · Maestro 시나리오 문구 홈 리디자인 이후 UI로 동기화 (TASK-E1, #123)
- **무엇**: `.maestro` yaml 17개 중 16개가 의존하던 옛 홈 앵커 `계약서를 담아주세요`를 Hero `계약서, 찍기만 하세요`로 교체 + 바뀐 문구 동기화(`촬영하기`→`계약서 촬영`, `1페이지`→`담은 페이지 1장`/`1페이지 삭제`, `업로드 완료`·`분석 완료`→ProcessingScreen 문구, 홈 최근 섹션→`최근 분석 N건` 버튼). recent.yaml은 기록 유무 `runFlow.when` 분기. SCENARIOS.md 동기화. 앱 코드 불변.
- **왜**: 홈 리디자인(#106·#107·#112) 때 시나리오 트리거 누락으로 로그인 이후 시나리오 전부 깨져 있었음(#119 중 발견).
- **검증**: 시뮬 11개 PASS(session-restore·capture-empty·recent·profile·faq-multi·logout-cancel·profile-back·capture-add-page·capture-remove-page(피커 탭 수동)·capture-gate·upload(재로그인 후, 무료 소진 화면 도달)). 게이트 **ALL PASS**.
- **이번에 드러난 공백**: upload 실측 중 access 만료(TTL 15분) → "로그인이 필요해요." — 앱에 토큰 자동 refresh가 없어 실행 15분 뒤 인증 요청 401·재실행 시 로그아웃. yaml 무관, 별도 이슈 필요. 문구 기반 앵커는 문구 변경 시 다시 깨짐(testID 도입 검토). `pnpm issue-sync`가 폴더 spec 미지원이라 이슈 체크박스는 수동 동기화.
- **파일**: `apps/mobile/.maestro/*.yaml`·`SCENARIOS.md` · spec 0044 · TASKS(E1).
- **다음/주의**: analysis·result는 무료 횟수 있는 계정으로 수동 실측 필요. login·login-failure·logout·permission-denied 수동. Notion 미기록(사용자 지시).

## 2026-10-02 · Claude · 홈 분석 세션 로직 커스텀 훅 분리 (#118)
- **무엇**: `app/index.tsx`(249줄→약 75줄)의 업로드→분석 세션 로직을 `src/widgets/home-session/`로 추출. `useAnalysisSession()`(구독·effect 3개·액션 analyze/cancel/retry/reset/confirmHome) · `useHomeOnboarding()` · 순수 함수 `mergeSessionPhase()`. route는 렌더·네비게이션만. **동작 불변**.
- **왜**: 사용자 지적 "tsx에 마크업과 비즈니스 로직 혼재 → 웹처럼 커스텀 훅 모듈화". 세션 로직·상태 병합이 테스트 불가 상태였음. 도메인별 이슈 분리: #118(홈)·#119(결과)·#120(프로필).
- **위치 판단**: capture·upload·analysis·auth·documents 교차 조합이라 feature에 못 둠 → FSD 상위 레이어 **widgets 첫 도입**. 네비게이션은 route 유지.
- **검증**: 단위 25(merge 14·훅 11) + 게이트 **ALL PASS**. e2e capture-gate PASS, 로그인 이후 시나리오는 시뮬 로그아웃 상태라 미실행(수동 로그인 후 확인 필요).
- **이번에 드러난 공백**: 브랜치 전환 전 읽은 index.tsx로 덮어써 #114 무료 소진 분기 누락 → 게이트 통과(분기 테스트 부재) → 자체 발견·복구 + 회귀 테스트. route 렌더 분기 테스트 공백.
- **파일**: `apps/mobile/src/widgets/home-session/**`(신규) · `apps/mobile/app/index.tsx` · spec 0041 · TASKS(R1).
- **다음/주의**: #119(result.tsx)·#120(ProfileScreen) 같은 패턴. Notion 미기록(사용자가 이슈·커밋으로 직접 정리 예정). frontend-architecture에 widgets 사용 사례 반영은 #119·#120 후 일괄.

## 2026-10-01 · Claude · 구독 예고 UI — 무료 소진(403) + 최근 목록 구독 카드 (TASK-U4a, #114)
- **무엇**: 시안에 있으나 미구현이던 구독 예고 UI 2곳(실구독=TASK-006). ⑥ **무료 소진(403) 전용 화면**(티켓·"무료 분석 횟수가 없어요"·안내·구독 Notice(별)·확인·남은 분석 상태 보기). ⑨ **최근 목록 하단 구독 카드**("분석 결과를 계속 보관하세요"·"구독 알아보기 (곧 제공)").
- **설계=사용자 요청+주어진 시안**(Codex 생략, "일단 구현"). 403 식별: analysisStore `errorKind="quota"` → app/index merged에 포함 → `hasPages && error && errorKind==="quota"`면 QuotaExceededScreen(기존 ProcessingScreen error 앞 분기). 확인=기존 onCancel(idle 복귀·담은 페이지 유지)·남은 상태=/recent·구독 버튼=Alert('곧 제공').
- **구현**: QuotaExceededScreen(entitlement/ui)·SubscriptionPromoCard(documents/ui)·RecentListScreen 하단 고정·analysisStore errorKind·useAnalysis 403 분기·Star 아이콘 추가.
- **검증**: 단위(QuotaExceededScreen 2·SubscriptionPromoCard 2)·게이트 **ALL PASS**. **시뮬레이터 실측**: 무료 0회에서 분석하기 → 403 → 무료 소진 화면(시안 일치) → 확인=담은 페이지 복귀. /recent 하단 구독 카드 시안 일치.
- **파일**: `entitlement`(QuotaExceededScreen+test·index) · `documents`(SubscriptionPromoCard+test·RecentListScreen) · `analysis`(analysisStore·useAnalysis) · `app/index.tsx`(quota 분기) · `packages/ui/icon`(Star) · spec 0039 · TASKS(U4a).
- **다음/주의**: 실제 구독 결제·플랜 화면=TASK-006. 마이페이지(⑤)·결과(순서3). 무료 소진 "확인"/"남은 상태 보기" 동작은 합리적 기본(사용자 피드백 시 조정).

## 2026-10-01 · Claude · 홈으로 돌아가기 버튼 (#116)
- **무엇**: 홈 route 내부 상태(담은 페이지·진행·무료 소진)에서 빈 홈으로 나갈 버튼이 없던 문제. BrandHeader에 옵셔널 **onHome**(좌측 ChevronLeft "홈으로") — hasPages면 노출, 누르면 onReset(담은 페이지·업로드·분석 초기화)→빈 홈. 빈 홈/루트에선 로고(버튼 없음).
- **왜**: routes(profile 네이티브·recent ChevronLeft·result 닫기)는 back이 있으나 캡처 플로우 안쪽은 홈 탈출구가 없어 페이지 전부 삭제 전엔 못 돌아감(사용자 지적).
- **검증**: BrandHeader 단위 2(onHome 유무·호출) + 게이트 ALL PASS. 라이브 육안은 재실행 시 세션 만료(카카오 로그인 벽)로 후속.
- **파일**: `home/ui/BrandHeader.tsx`·`app/index.tsx`·home.test · spec 0040. 0039 유령 폴더(브랜치 전환 잔재) 제거.
- **다음/주의**: routes back 스타일 통일은 후속. TASKS는 develop 머지 후 정리.

## 2026-10-01 · Claude · 홈 리디자인 보정 (TASK-U1b, #112)
- **무엇**: 순서1(홈) 시안 보정. ① 온보딩 Hero 아이콘 ScanLine→**ShieldCheck**(네이비 `color("text")`). ② 홈 '최근있음' 인라인 카드 → **「최근 분석 N건 >」 진입 버튼**(RecentEntryButton)→기존 /recent 전체 화면. ③ DocumentRow 날짜 "오늘 HH:MM"→**상대일(오늘/어제/M·D)**·좌측 문서 아이콘→**라인 플레이스홀더**(썸네일 느낌). ④ **홈 중앙 Hero 복원**(사용자 지적 — Hero가 온보딩에서만 렌더돼 최근있음 홈이 "푸터만" 보이고 중앙 빔) → Hero를 최근있음에도 표시·ScrollView flexGrow:1 + Hero flex-1 justify-center로 **센터 배치**(시안 구조). 시뮬레이터 실측.
- **설계=사용자 Q&A 확정**(Codex 생략): "최근은 원할 때 인터랙션으로"→진입 버튼→/recent · 날짜 상대일 · 라인 플레이스홀더 · Hero는 사용자가 보낸 Main 시안(ShieldCheck).
- **구현**: `RecentAnalysisSection` 제거(홈 인라인) → `RecentEntryButton`(loading/error/0=null/N건·onSeeAll). `completedAtLabel` today→"오늘"(시간·pad 제거). DocumentRow leading 라인 플레이스홀더. Hero ShieldCheck. app/index 배선.
- **검증**: retentionBadge·documentsStore·RecentEntryButton(4) 단위·게이트 **ALL PASS**. **시뮬레이터 실측**: 홈 진입 버튼("최근 분석 6건 >")→/recent 이동, /recent 카드 라인 플레이스홀더·"오늘/어제/9/29"(시간 없음) 확인. 온보딩 Hero(ShieldCheck)는 0건 상태 필요 → 코드 반영·육안 후속. (파일 삭제 후 fast refresh 흰 화면 → 앱 재실행으로 복구.)
- **파일**: `documents`(lib/retentionBadge·ui/DocumentRow·ui/RecentEntryButton 신규·RecentAnalysisSection 삭제·index·RecentEntryButton.test·retentionBadge.test) · `home/ui/Hero` · `app/index.tsx` · spec 0038 · TASKS(U1b).
- **다음/주의**: 순서3~5(결과·마이페이지·최근목록). 온보딩 Hero 육안(0건)·실제 이미지 썸네일(현재 라인 플레이스홀더)·갤러리 버튼 최근있음 노출(시안엔 없으나 유지)은 후속 판단.

## 2026-10-01 · Claude · 담은 페이지 2열 썸네일 그리드 (TASK-U2b, #110)
- **무엇**: 순서1에서 보류한 담은 페이지(②) 2열 썸네일 그리드. 드래그 엔진 `react-native-draggable-flatlist`(단일 열) → **`react-native-sortables@1.10.1` Sortable.Grid**(2열) 교체. 카드=썸네일(contain·3:4)+페이지번호+X(이미지=드래그 핸들), "+추가"=`fixed-order` 셀, 탭→전체화면 미리보기 모달(교체·삭제).
- **착수 전 Codex 적대 토론**(grid): sortables 버전 고정(1.10.1)·게이트는 필요조건·실기기 별도 / "+추가"는 fixed-order+표시용 `(PageCell|AddCell)` 배열(DraftPage[] 오염 금지)·드롭 시 id만 / customHandle=이미지·X 핸들 밖 / 드래그만은 a11y 누락→앞·뒤 이동 액션 / aspectRatio≠메모리 최적화→썸네일 생성 / **치명: setPages 전체 교체가 stale 드롭에 삭제·교체 되돌림→reorderByIds(집합 검증), locked만으론 부족→dragging 가드**. **사용자 결정**: 탭=미리보기 모달·썸네일 지금 생성.
- **구현**: draftStore `reorderByIds`(id 집합 일치만·불일치 no-op)·`dragging` 가드(add/remove/replace 거부)·clear 리셋 / DraftPage `thumbUri`(normalizeToJpeg가 makeThumbnail resize≤540 생성, 실패 시 localUri 폴백) / PageCard·AddCell·PagePreviewModal 신규·PageItem 삭제·draggable-flatlist 제거·X·Trash2 아이콘 추가. Modal safe-area는 모달 안 SafeAreaProvider 재감쌈.
- **검증**: draftStore 8·PageList 스모크 1·게이트 **ALL PASS**(단일 네이티브 버전·expo-doctor 포함). **시뮬레이터 실측**: 1장·2장 그리드·+추가 wrap·탭→미리보기 모달(교체·삭제) 시안대로. **손가락 드래그 재정렬은 실기기 후속**(합성 터치로 gesture-handler 300ms 활성화 안 됨 — reorderByIds 단위+a11y로 커버).
- **파일**: `apps/mobile/src/features/capture`(model/draftStore·types, lib/normalizeImage, ui/PageList 재작성·PageCard·AddCell·PagePreviewModal 신규·PageItem 삭제·draftStore.test·PageList.test) · `packages/ui/src/icon.tsx`(X·Trash2) · `apps/mobile/package.json`(sortables 추가·draggable-flatlist 제거) · spec 0037 · TASKS(U2b).
- **다음/주의**: 순서3~5(결과·마이페이지·최근목록). 담은 페이지 ② 완료로 순서1(홈)도 완전. **실기기 손가락 드래그·Android 실측 후속**. 페이지 번호 배지가 문서 제목과 약간 겹침(미세).

## 2026-10-01 · Claude · UI/UX 순서2 — 분석 진행 전용 ProcessingScreen (TASK-U2, #108)
- **무엇**: 업로드~분석 진행을 PageList 하단 인라인 → **전용 ProcessingScreen**(home). 모드별(업로드/분석/done/partial/error) 히어로·진행 블록·액션. determinate(uploading·analyzing+count)만 진행바+`progressbar`(now/max)+"M/N페이지 분석 완료" 주정보, 준비·요청은 스피너+단계텍스트(가짜 % 금지). `DocScanGraphic`(스캔 라인 Animated·reduced-motion 정적). `Notice` success tone(초록)+`ShieldCheck`. `PageList` idle 전용 축소(`AnalyzeControls`→`{onAnalyze}`). `app/index` 라우팅(idle→CaptureScreen / 그 외→ProcessingScreen)+done/partial 탈출구 `onReset`(draft clear+reset).
- **착수 전 Codex 적대 토론 + 서버 계약 코드 확인**(order2): 핵심 — ① active만 전용 화면 쓰면 터미널 순간 UI 소실 모순 → idle 외 전부 전용 화면 ② 서버 계약: **분석=서버 job 독립 실행·클라 관찰만(취소 엔드포인트 없음)**, 업로드=FOREGROUND(닫으면 중단) → 시안 3곳이 "서버가 진실"과 충돌 ③ 큰 68%는 시간 아닌 페이지 비율 ④ indeterminate는 스피너+단계텍스트 ⑤ 늦은 응답·계정전환은 기존 runId/stateVersion 가드로 충분. **사용자 결정(AskUserQuestion): 정직 우선 — 시안 3곳 수정**(분석 버튼 "나가기"·큰 % 제거·초록 "앱 닫아도 계속"은 분석 구간만·업로드는 "앱 열어 두세요").
- **검증**: mobile 유닛 **133**(ProcessingScreen 8)·ui 유닛 **28**(Notice success)·전체 게이트 **ALL PASS**. **시뮬레이터 라이브 실측은 후속**(로그인 세션 만료+Kakao OAuth 구동 불가 → 순서1과 동일; 모드 로직 단위 커버). 정직 버전 5상태 HTML 목업으로 디자인 확인.
- **파일**: `apps/mobile/src/features/home/ui`(ProcessingScreen·DocScanGraphic·ProcessingScreen.test 신규)·home/index · `apps/mobile/src/features/capture/ui/PageList`(축소) · `app/index.tsx`(라우팅·onReset) · `packages/ui`(notice success·icon ShieldCheck·index·notice.test) · spec 0036 · TASKS(U1 done·U2 in-progress).
- **다음/주의**: 순서3~5(결과·마이페이지·최근목록). **후속**: 읽기전용 페이지 목록 펼침 / "백그라운드로"(documentId 보존 재관찰) / 서버 분석-취소 엔드포인트 / 경과시간 "평소보다 오래" 문구 / 로그인 후 진행 화면 육안(reduced-motion 포함).

## 2026-10-01 · Claude · UI/UX 순서1 — 홈 화면 리디자인 (TASK-U1, #106)
- **무엇**: 확정 홈 시안대로 홈 리디자인(4커밋). ① BrandHeader(로고칩+타이틀+48터치 안 38 프로필)·`FreeQuotaChip`(entitlement, 상태 분기)·공용 `Notice`·Badge `dot`. ② **홈 4상태 분기**(페이지 담음 / 최근0건 온보딩 Hero+HowItWorks+Notice / 최근있음 CTA+최근+Notice / 최근 로딩·실패)·`CaptureCTA` 추출. ③ 최근 섹션 `SectionHeader(title+action)` + **card shadow**(tokens 값+ui 어댑터, DocumentRow 공통→홈·/recent). ④ 페이지 담음 chrome(헤더·하단 바 잔량 슬롯, 그리드 보류).
- **착수 전 Codex 설계 토론**(order1): 핵심 반영 — Chip 신설 반대(Badge dot+FreeQuotaChip 도메인) · BrandHeader/Hero/HowItWorks 홈 전용(단일 사용처)·Notice만 공용 · **38 시각≠48 터치** · **PageList는 세로 드래그 리스트(그리드 아님)** → 그리드 보류 · shadow ListRow 자동 금지→DocumentRow 명시 공통 · **홈 4상태 계약**(로딩·실패를 0건 온보딩으로 오인 금지) · busy를 취소 버튼에 연결 금지 · 세로 드래그를 세로 ScrollView로 안 감쌈. 사용자 결정: 그리드 보류·shadow 공통.
- **검증**: ui 유닛 **27** · mobile 유닛 **125**(FreeQuotaChip 상태 5·home 3) · 전체 게이트 **ALL PASS**. **로그인 이후 홈 4상태·shadow(iOS/Android)·큰 글자 육안 실측은 후속**(세션 만료·단위/게이트 커버).
- **파일**: `packages/tokens`(shadow.card)·`packages/ui`(notice·shadow 어댑터·Badge dot·ListRow elevated·icon 레지스트리 Camera 등) · `apps/mobile/src/features/home`(BrandHeader·Hero·HowItWorks 신규) · entitlement(FreeQuotaChip) · capture(CaptureCTA·PageList chrome·CaptureScreen quota) · documents(DocumentRow elevated·RecentAnalysisSection SectionHeader) · `app/index.tsx`(4상태) · spec 0035 · TASKS(U1).
- **다음/주의**: 순서2~5(분석진행·결과·마이페이지·최근목록 리디자인). shadow 공통이라 **/recent(순서5)도 raised** — 그 화면 실측 시 확인. 썸네일 그리드는 별도 이슈(드래그 엔진). 로그인 후 홈 육안 실측.

## 2026-10-01 · Claude · UI/UX 순서0b-2 — Button·IconButton·SectionHeader·EmptyState + semantic.light 정리 (TASK-U0b2, #101)
- **무엇**: 공통 컴포넌트 2단계. `packages/ui`에 **Button 재작성**(스타일 표면 차단=className·style·무제한 spread 제거·허용 native props만, `size` min-h(md48/lg52)·`fullWidth`·`busy`/`disabled`·상태색 1회 매핑→Text class/Icon·spinner color()·스피너=선행 슬롯+label 유지) · **IconButton**(minW/H 48·accessibilityLabel 필수·아이콘 레지스트리) · **SectionHeader** variant(label/title)+action(형제 button·여백 소유권) · **EmptyState**(표시 전용 w-full) · **ICON_REGISTRY/IconName**. 이관: 마이페이지·뒤로→IconButton, capture EmptyState→공용(두 경로 보존). 잔여 `semantic.light` 직접 참조 0건(PageList·PageItem·FaqSection·FreeQuotaRow 아이콘·app/index). nativewind peer `^4.2.6`.
- **착수 전 Codex 설계 토론**(order0b2): ① className뿐 아니라 **style·spread도 차단** ② **busy를 화면 active에 일괄 연결 금지**(PageList "취소" 회귀 방지) ③ IconButton **minW/H 48**(padding 추정 금지)·레지스트리(빈 활성 버튼 금지) ④ SectionHeader `px-4 pt-6` 여백 이중 방지 ⑤ EmptyState hero Fragment→View 너비 축소 주의·홈 0건도 extra 경로 ⑥ FreeQuotaRow 상태 분기 보존(아이콘 색만) ⑦ 정정(ResultScreen disabled·마이페이지=app/index·FaqSection·#101 develop 브랜치) ⑧ 커밋=컴포넌트+caller 이관 묶어 3단계.
- **검증**: ui 유닛 **24**(Button disabled/busy·스피너·a11y / IconButton 48·레지스트리 / SectionHeader action / EmptyState) · mobile 유닛 117 · 타입체크(ui+mobile) · 전체 게이트 **ALL PASS**. 번들 클린 로드(3844 모듈·에러 0). **로그인 이후 EmptyState·IconButton 육안은 세션 만료로 후속**(단위+게이트+클린 번들 커버).
- **파일**: `packages/ui/src`(button 재작성·icon-button·empty-state 신규·section-header variant·icon 레지스트리·index·tests) · package.json(peer ^4.2.6) · `apps/mobile`(app/index·RecentListScreen IconButton, capture EmptyState·PageList·PageItem·profile FaqSection·entitlement FreeQuotaRow 색 정리) · spec 0034 · TASKS(U0b2).
- **다음/주의**: **순서1(홈 리디자인)**부터 — BrandHeader·Notice·card shadow를 그때 실제 소비 확인 후 도입. 홈 SectionHeader(title+action) 적용. 로그인 후 0b-2 육안 실측. cn/tailwind-merge 미도입(필요 시).

## 2026-10-01 · Claude · UI/UX 순서0b-1 — ListRow·Badge(tone)·StatusDot + DocumentRow/MenuRow 승격 + UI 테스트 게이트 (TASK-U0b1, #100)
- **무엇**: 화면 리디자인(순서1~5) 선행 공통 컴포넌트. `packages/ui`에 **ListRow**(슬롯·onPress 유무·disabled·표면 variant card/flat·제목 타이포 variant, **trailing 포함 행 전체 press**)·**Badge tone**(neutral/danger/warning/success/info, color/bg prop 제거)·**StatusDot(tone)** 신설 + `tone.ts`(toneClasses/toneForeground/toneAccent). DocumentRow·profile MenuRow·ClauseCard를 이 위로 승격. **UI 테스트를 게이트에 배선**(mobile jest-expo 재사용).
- **착수 전 Codex 설계 토론**(order0b): 핵심 반영 — ① **ListRow trailing press 제외 철회**(배지·chevron 탭도 문서 열림=회귀 방지) ② Badge color/bg **같은 변경에서 제거**(소비자 ClauseCard뿐)·tone→역할 정적 매핑·**대비 휘도비 ≥4.5:1 단위검사**·ui는 entities import 금지 ③ **DocumentRow a11y 버그**(partial·분석 페이지 수 누락 → 보완) ④ **FreeQuotaRow→Badge 반대**(상태 분기 보존) ⑤ 범위 분할(0b-1/0b-2)·BrandHeader·Notice·그림자는 순서1 ⑥ UI 테스트=ui 소유+mobile jest-expo 재사용(복제 금지).
- **검증**: ui 유닛 **13**(tone 매핑·WCAG 대비 5 tone·ListRow 모드/a11y·Badge) · mobile 유닛 **117** · **Typecheck (ui)**·**Unit tests (ui)** 게이트 신규 배선 · 전체 `checks.sh` **ALL PASS**. **시뮬레이터 실측**: 홈 최근 분석 카드 행(StatusDot 빨강·보관 Badge amber·chevron)·프로필 1:1 문의 평면 행·FreeQuotaRow "3회" 보존 — 회귀 없음.
- **파일**: `packages/ui/src/`(tone·list-row·status-dot 신규·badge tone 재작성·index·tests·tsconfig·package typescript devDep) · `apps/mobile/jest.ui.config.js`·lucide 목 · `checks.sh`(ui 2항목) · documents(DocumentRow·RecentAnalysisSection·RecentListScreen inline 정리) · profile(MenuRow→ListRow·로그아웃 inline) · result(ClauseCard tone·clausePresentation tone) · spec 0032 · TASKS(U0b1).
- **다음/주의**: **0b-2(#101)** — Button(병합 도구·min-h·busy/disabled)·IconButton(실제 크기·아이콘 레지스트리)·SectionHeader variant·표시용 EmptyState + capture/entitlement 잔여 inline + nativewind peer 범위. BrandHeader·Notice·card shadow = 순서1(홈)에서 실제 소비 확인 후. react-test-renderer Pressable 함정·Metro 캐시 staleness(--clear) 교훈.

## 2026-10-01 · Claude · 분석 기록 재열람 — 문서목록 API + 7일 보관(접근 차단) (TASK-008, #96)
- **무엇**: 무료 사용자도 분석 완료 결과를 **7일간 재열람**. ① 보관 모델 `Document.completedAt·retainUntil`(terminal 확정 tx에서 1회, 중복 무연장, 기존 done|partial 백필) ② 목록 API `GET /me/documents`(소유자·done|partial·retainUntil>now·완료순 커서·일괄 risk 집계·N+1 없음) ③ 재열람 게이트 — 결과 상세를 세션 TTL(24h) 아닌 `retainUntil`+소유권으로 판정(지나면 410) ④ 앱 홈 '최근 분석' 섹션 + 전체 목록 화면 + 조항 재열람(ResultScreen 재사용) + "N일 후 삭제" 배지.
- **착수 전 Codex 설계 토론**(사용자 워크플로우): "목록 추가"가 아니라 **"24h 세션을 7일 재열람 문서로 전환"**이 핵심. 반영 — 세션 TTL/재열람 권한 분리(코드 확인: findOwnedSession은 expiresAt 미필터라 이미 분리됨, 보관 게이트만 부재), completedAt/retainUntil 영속·1회 설정·무연장·백필, 목록·상세·집계가 **같은 공개 결과(최신 terminal)** 기준, partial 구분(analyzed/total), 안정 커서(completedAt+id), 일괄 집계. 사용자 범위: **조항 재열람만**(이미지 하이라이트=바로 다음), **접근 차단만**(실삭제=#74 바로 다음).
- **아키텍처**: 집계는 raw SQL 조인(`PageAnalysis ⋈ Clause` on pageId+revision)으로 revision 정확 매칭. 재열람 UI 합성은 app 레이어(`app/result.tsx`)가 `useDocumentReview`(데이터) + ResultScreen(조항만, `imageByPageId={}`). 홈 섹션은 capture `extra` 슬롯으로 주입(capture는 documents 모름). 동기화는 `useDocumentsSync`(루트 _layout).
- **검증**: api 유닛 **68 PASS**(신규 mapper 커서·service 게이트/목록) · mobile 유닛 **103 PASS**(신규 store 격리·loadMore·removeDocument·배지·api zod) · **db 실 Postgres 통합** `recall.integration.mjs`(보관 7일 1회·중복 무연장·집계 revision 정확·partial·완료순·커서 중복없음·소유자 격리·만료 제외) · 전체 게이트 `checks.sh` **ALL PASS**. 마이그레이션 백필 SQL 로컬 적용 확인. e2e `recent.yaml`(S22) 섹션 자동.
- **파일**: `packages/db`(schema+migration `..010000_add_document_retention`, analysis-ops 보관 훅·RETENTION_DAYS, documents-ops `listRecentDocuments`/`isRetentionActive`, test), `packages/contracts/src/documents.ts`, `apps/api/.../documents`(list controller·mapper·service 게이트·repo), `apps/mobile/src/features/documents/*`(신규 api·model·ui·lib), capture `EmptyState`/`CaptureScreen` extra, `app/{index,recent,result,_layout}.tsx`, `.maestro/recent.yaml`(S22), spec `0030-recall-documents-list/`, TASKS(TASK-008).
- **다음/주의**: **이미지 하이라이트 재열람**(이미지 수명·서명 URL 재발급·스냅샷 없이 복원) = 바로 다음 이슈. **실삭제 정리 잡 #74**(접근 종료↔삭제 지연·연쇄 삭제) = 바로 다음, **사용자 "7일 뒤 삭제" 공개 전 필수**. 시뮬레이터 실측·백엔드 seeding e2e(목록 내용·410·계정 전환) 후속. 재분석(TASK-007) 도입 시 공개 결과 선택 규칙(publishedAnalysisId) 재검토. 구독 저장=TASK-006.

## 2026-10-01 · Claude · 무료 분석 잔량 표시 + 403 흐름 (앱, TASK-005, #94)
- **무엇**: 서버 집행(#90)의 **앱 표시**. `features/entitlement/`(api·store·ui) — ProfileScreen "내 이용 · 남은 무료 분석 N회"(서버 값 표시만) + 분석 접수 **403**→"현재 사용할 수 있는 무료 분석 횟수가 없어요"(404·409·네트워크 구분) + `GET /me/entitlement` 조회.
- **착수 전 Codex 설계 토론**(사용자 워크플로우): 핵심 반영 — ① **잔량은 접수(예약) 시점에도 변함** → 갱신 트리거에 접수·terminal·403·포커스 ② 403 문구 완화(예약 때문일 수 있어 "모두 사용" 금지) ③ **계정·세션 격리**(generation guard로 늦은 응답 폐기, 토큰 갱신과 계정 변경 구분) ④ 겹친 refresh 직렬화(pending) ⑤ 로딩/실패 표시(0 대체 금지) ⑥ 단위+e2e 수용조건.
- **아키텍처**: 기능 간 결합을 상위 동기화 훅 `useEntitlementSync`(루트 _layout)에 모음 — analysis가 entitlement를 import하지 않음. HttpError를 `shared/http`로 승격(analysis·entitlement 공유).
- **검증**: 모바일 유닛 **81 PASS**(신규 17 — 응답 격리·겹친 refresh·로딩/실패·403 분기·zod) · 전체 게이트 **16/16 ALL PASS**. e2e: 표시 자동(profile.yaml S21), 403·계정전환 실측은 백엔드 seeding 후속.
- **파일**: `apps/mobile/src/features/entitlement/*`, `shared/http.ts`, `analysis/api·model`(403·HttpError), `profile/ui/ProfileScreen`, `app/_layout`, `.maestro`(S21), spec 폴더 `0029-app-entitlement-display/`, TASKS·Notion(03 설계서).
- **다음/주의**: 구독 상태 표시·CTA·결제 = TASK-006. 서버 403 구조화 코드(계약 보강)·e2e 403/계정전환 실측은 후속. 잔량 stale 가능성(서버가 terminal 전 확정 안 하면) → 포커스·terminal refresh로 보정.

## 2026-10-01 · Claude · entitlement 설계 토론(Codex) + 실 Postgres 실측 보완 (#90)
- **무엇**: 착수 전 못 한 설계 토론을 사후에 Codex와(`codex exec`) 진행. 로컬 Postgres 기동 → 통합 테스트 13/13 PASS로 증거를 대고, Codex 적대 리뷰 + PR #91 AI 봇(P1 3건) 교차 검토해 **보완 4건 적용**.
- **보완**: ① settle 멱등 계약 깨짐(실측 consumed=2) → **원자적 조건부 전이**(`UPDATE … WHERE status='reserved' RETURNING`)로 1회만. ② terminal 후 재분석 경쟁(2차 job→2차 차감, Codex 발견) → `createAnalysisJob`에 **문서 FOR UPDATE 잠금+기존 job 재확인**. ③ 무결성 CHECK(음수·초과 거부). ④ 과장 주석 교정.
- **검증**: `packages/db/test/entitlement.integration.mjs` — T6(동시 settle→consumed 1), T7(동시 접수→job 1·charge 1) 포함 13/13. api 유닛 57 PASS. CHECK 위반 거부 실측.
- **합의 현행 유지**: job.create→reserve 순서, 조건부 예약 READ COMMITTED 정확성, 원장+카운터 같은 tx.
- **다음/주의**: 통합 테스트는 로컬 Postgres 필요(오프라인 게이트 밖). 하네스 결함 — `trace.auto.jsonl`이 spec 폴더라 브랜치 전환 시 폴더 게이트 오탐(별도 이슈). job 삭제 시 카운터 보정은 삭제 경로 생기면.

## 2026-10-01 · Claude · 무료 분석 횟수 서버 집행 — 예약·확정·해제 (TASK-005 백엔드, #90)
- **무엇**: 확정된 정책(#79 — done만 1회 차감·partial/failed/invalid 무차감·멱등키 `AnalysisJob.id`·3회)을 서버가 집행. **예약→확정|해제 2단계 원장**: 분석 접수(새 job 생성 tx) 시 `reserveFreeAnalysis`로 원자 예약(조건부 단일 UPDATE, 가용 없으면 `ForbiddenException` 403), terminal 전이와 같은 tx에서 `settleFreeAnalysis`로 done=확정 차감·그 외=해제. `GET /me/entitlement`로 서버 잔량 조회.
- **왜**: done만 terminal에서 차감하면 1회 남은 사용자의 동시 접수 2건이 모두 done→음수. 접수 시 원자 예약으로 선점해 한도 초과를 막고, terminal에서 확정/해제. 멱등은 `EntitlementCharge`(jobId PK)로 — 재연결·중복 완료 이벤트에 job당 최대 1회.
- **검증**: api 유닛 57개 PASS(신규 `entitlement-ops.spec` 13케이스 — 예약/한도 거부/멱등/동시성(가용1→1건)/done 확정/비-done 해제/중복 no-op/잔량 계산). contracts·db 빌드·mobile·api·worker 타입체크·prisma validate·기록 게이트 PASS. **Expo Doctor만 FAIL(기존 expo-constants 57.0.19 드리프트 — 백엔드와 무관, 별도 작업으로 분리)**.
- **파일**: `packages/db/prisma/schema.prisma`(Entitlement·EntitlementCharge·enum)+마이그레이션, `packages/db/src/entitlement-ops.ts`·analysis-ops(settle 훅)·index, `apps/api/.../documents.repository`(예약·QuotaExceededError)·documents.service(403 매핑)·`modules/entitlement/*`(service·controller·module·spec)·app.module, `packages/contracts/src/entitlement.ts`, spec 폴더 `0027-entitlement-enforcement/`, 피처·TASKS.
- **다음/주의**: **앱 잔량 표시 UI·403(quota) 흐름은 별도 이슈**(이 백엔드에 의존). 구독 우회는 TASK-006. 실 Postgres 동시성·terminal→settle 통합 실측은 인프라 기동 후 후속. expo-constants 드리프트는 별도 작업 칩.

## 2026-10-01 · Claude · expo-constants 57.0.20 정렬 — Expo Doctor 게이트 통과 (chore, #92)
- **무엇**: `apps/mobile`의 `expo-constants`를 Expo SDK 57 요구치 `~57.0.20`로 정렬(`expo install`). 완료 게이트 Expo Doctor FAIL(드리프트 `57.0.19`) 해소 → 전체 `checks.sh` ALL PASS.
- **왜/분리**: TASK-005(#90) 백엔드 작업 중 발견했으나 성격(모바일 의존성)이 달라 `1이슈=1브랜치=1성격`대로 별도 이슈·브랜치. 엔타이틀먼트 PR #91은 불변.
- **막힘**: `expo install`의 lockfile peer 재해석(jest에 `@types/node` 추가)으로 node_modules 어긋나 ts-jest 미발견→테스트 실패 → 루트 `pnpm install` 동기화로 해결. 브랜치 90의 `0027/trace.auto.jsonl`(gitignore) 잔존이 폴더 게이트 오탐 → 비추적 잔존물 삭제.
- **검증**: `expo-doctor` 21/21 · 전체 게이트 16항목 ALL PASS.
- **파일**: `apps/mobile/package.json`, `pnpm-lock.yaml`, spec 폴더 `0028-expo-constants-align/`.
- **다음/주의**: 하네스 [보완] 2건 — ① `trace.auto.jsonl`을 spec 폴더 밖으로(브랜치 전환 오탐 방지) ② `expo install` 후 게이트에 `pnpm install` 동기화 단계. issue-link/issue-sync 폴더 spec 미지원도 여전(별건).

## 2026-09-30 · Claude · 복기 자동 주입 + 측정 — 하네스 이식 4/4 (TASK-H4, #85, 마지막)
- **무엇**: 대화 시작·날짜/브랜치 변경 첫 요청에 **미처리 커밋 `[보완]`**(이후 언급 제외)·최근 JOURNAL·작업 상태를 AI 컨텍스트로 **자동 주입**(session-context·recall-hook, stdout·비차단·반복 억제·1500자). `metrics.mjs`로 복기 참조율·체크박스 방치율 측정(`pnpm metrics`, 기준선 33%).
- **적응**: ClauseLens JOURNAL은 표가 아닌 `## 날짜 · Claude · 제목` 섹션 → `recentJournal` 파서 재작성. 커밋 `[보완]`(#83부터)·`agents/JOURNAL.md`만(Notion은 hook이 못 읽음). base=develop.
- **검증**: node:test 10개 + **recall-hook에 UserPromptSubmit JSON 주입**(실데이터)으로 미처리 `[보완]`·JOURNAL·상태 주입 + 재요청 억제 실측. `pnpm metrics` = 참조율 35%(기준선 33% 대비 +2%) 출력. 전체 checks.sh는 Expo Doctor만 FAIL(#22).
- **후속(측정)**: 주입=전달이지 반영 아님 → **효과(참조율 변화)는 1~2주 데이터 축적 후 `pnpm metrics`로 비교**(Acceptance에 후속으로 남김).
- **파일**: `agents/harness/metrics/{lib,metrics}.mjs`(+lib.test), `agents/harness/hooks/{session-context,recall-hook}.mjs`·`lib/recall.mjs`(+test), `.claude/settings.json`(recall·session-context 배선), `.gitignore`(.recall-state.json), package.json(metrics), spec 폴더 `0026-.../`, loop.md, TASKS(H4·H3 done).
- **다음/주의**: **하네스 이식 1~4/4 완료**(#82·#83·#84·#85). Notion 10. Harness Engineering 갱신 기록에 4개 항목 정리(머지 후). `pnpm metrics`로 주기적 효과 추적.

## 2026-09-30 · Claude · 작업 과정 기록·강제 — 하네스 이식 3/4 (TASK-H3, #84)
- **무엇**: **폴더형 spec**(0025부터 prd·sdd·trace, 기존 0001~0024 면제) + Claude Code hook 3종 — `trace`(도구 사용 자동 기록·비밀값 가림) · `guard`(이슈 브랜치·prd·sdd 없이 코드 수정 차단, PreToolUse exit 2) · `stop-check`(코드 바꾸고 trace 없이 종료 돌려보냄). `records.mjs`에 폴더 함수·`decideEdit`·`checkBeforeStop` 추가, `check-task-records` 게이트, `.claude/settings.json` 배선.
- **적응**: 브랜치 이슈번호→spec(파일/폴더) 매핑([0023] 재사용), 역할 분리 미이식(Claude/Codex 분리 이미 있음), base=develop. Codex는 hook 미적용→checks.sh로만.
- **검증**: node:test 12개 + **임시 git 복사본에 hook JSON 주입**으로 guard 차단(exit 2)·자동기록(redact)·stop-check 돌려보냄 실측(라이브 오염 방지). 전체 checks.sh는 Expo Doctor만 FAIL(#22).
- **허점/결정**: `.claude/settings.json` 훅이 **라이브 세션에 hot-reload**돼 부트스트랩 활동이 `trace.auto.jsonl`에 섞임 → **trace.auto.jsonl gitignore**(커밋 기록은 사람이 쓰는 trace.md). #82 파일 spec만 보던 issue-sync/link는 폴더 spec 미지원(후속).
- **파일**: `agents/harness/lib/records.mjs`, `agents/harness/hooks/{trace,guard,stop-check}.mjs`·`lib/io.mjs`(+trace.test·records.folder.test), `agents/harness/evals/check-task-records.mjs`·checks.sh, `.claude/settings.json`, `.gitignore`, spec 폴더 `0025-.../`, `templates/trace.md`, loop.md, TASKS(H3·H2 done).
- **다음/주의**: 이식 4/4(#85 복기 자동 주입+효과 측정). 훅은 새 세션/`pnpm`설치 저장소에서 활성 · 시험은 반드시 복사본.

## 2026-09-30 · Claude · 커밋 기록 규칙 — 하네스 이식 2/4 (TASK-H2, #83)
- **무엇**: 커밋 세 섹션(`[허점]`·`[보완]`·`[컨텍스트·토큰]`) 강제 + 토큰 실측 자동 기입. git hook(**셸 심→`.mjs`**, 루트 `type:module` 회피) + `usage.mjs`(Claude transcript 브랜치 누적·message.id 중복 제거) + `prepare`(core.hooksPath) + 이슈/PR 템플릿 + 지침서·AGENTS.md.
- **왜**: 코드 diff만으론 허점·보완·비용이 안 남음. git hook이라 Claude·Codex 커밋 모두 적용(Codex는 토큰 "집계 불가"·검사는 적용).
- **적응**: [0023] `records.mjs`의 `isWorkBranch` 재사용, trace/folder 의존부 제외(→ #84), base=develop.
- **파일**: `agents/harness/commit/{message,commit-msg,prepare-commit-msg}.mjs(+message.test)`, `agents/harness/usage/usage.mjs(+test)`, `.githooks/{commit-msg,prepare-commit-msg}`, `records.mjs`(isWorkBranch), `package.json`(prepare·usage), `.github/ISSUE_TEMPLATE/*.yml`·`pull_request_template.md`, `commit-and-issue.md`, `AGENTS.md`, spec 0024, TASKS(H2·H1 done), checks.sh.
- **게이트**: node:test 14개(+기존)·check-issue-records ✅ · **실측**: 섹션 누락 커밋 거부(exit 1) + 이 태스크 커밋에서 `[컨텍스트·토큰]` 자동 기입 확인 · 전체 checks.sh는 Expo Doctor만 FAIL(기존 #22, 무관).
- **다음/주의**: 이식 3/4(#84 과정 기록+수정 전 차단), 4/4(#85 복기 주입). 훅은 `pnpm run prepare`/`pnpm install`로 켜짐(이미 받은 폴더는 prepare 한 번). `--no-verify`로 우회 가능(로컬 한계).

## 2026-09-30 · Claude · 이슈·체크박스 강제 장치 — 하네스 이식 1/4 (TASK-H1, #82)
- **무엇**: 이슈·브랜치 규칙(#77)을 **장치로 강제**. harness-lab에서 발췌·적응(폴더형·역할·trace 제외, 단일 파일 spec·base=develop). `records.mjs`(파서) + `check-issue-records`(게이트: 0023+ 이슈번호 필수·done spec 사유 없는 미체크 차단) + `issue-link`/`issue-sync`(+`--check`/`--close`) + `branch-and-issue.md`·loop.md 연결.
- **왜**: 규칙 문서만으론 안 지켜짐(#77 자신도 완료조건 0/2로 닫힘). 완료 조건 단일 원본=spec `### Acceptance`, 이슈는 복사본.
- **정리**: 기존 done spec 0001·0021·0022 체크박스를 실제 상태로 갱신(구현·실측분 체크, EXIF fixture·Android·정책구현은 사유 #74).
- **파일**: `agents/harness/lib/records.mjs(+test)`, `evals/{check-issue-records,issue-link,issue-sync(+test)}.mjs`, `evals/checks.sh`, `package.json`, `loop.md`, `branch-and-issue.md`, spec 0023(신규)·0001·0021·0022, TASKS.md(TASK-H1).
- **게이트**: node:test 15개 ✅ · check-issue-records ✅ · issue-link/issue-sync/--check를 #82로 실측(6/6) ✅ · 전체 checks.sh는 Expo Doctor만 FAIL(기존 드리프트 #22, 무관).
- **다음/주의**: 하네스 이식 2·3·4는 후속 이슈. `--close`는 이 PR 머지 후 실행. TASK-004 done 반영은 #81(별도).

## 2026-09-30 · Claude · 무료 횟수 차감 정책 확정 (TASK-005 선결·[0020] 미결 해소, #79)
- **무엇**: [0020] Acceptance에 유일하게 미체크였던 **무료 차감 정책** 확정. **`done`만 1회 차감 · `partial`·`failed`·`invalid_image` 무차감 · 차감 시점=완료(terminal) 확정 · 멱등키=`AnalysisJob.id`(최대 1회)**. 실차감·원자적 예약·한도 집행은 TASK-005 구현.
- **왜**: "서버 결과와 동기화" 원칙 미확정으로 남아 있던 정책. 사용자 결정: partial은 온전한 결과가 아니므로 **무차감**(방어적·사용자 친화).
- **주의(정정)**: 기존 Notion 02 무료 분석 **권장 초안**은 partial을 사실상 1회 차감(예약 유지)으로 뒀는데, 이번 확정이 이를 **뒤집음**(partial 무차감). Notion 02 권장초안→확정 승격·오류/재시도 표·확정 체크리스트 정정.
- **파일**: `agents/intent/specs/0020-analysis-request-polling.md`(핵심결정·Acceptance[x]·리스크표), `agents/intent/features/login-entitlement.md`(차감 정책 섹션·Acceptance 사유), `agents/intent/features/analyze-document.md`(Acceptance 사유), Notion 02.
- **게이트**: 문서(마크다운)·정책만 — 코드/의존성 미변경, typecheck/expo-doctor 영향 없음.
- **다음/주의**: 실제 차감·원자적 예약·잔량 집행은 **TASK-005**에서 구현·검증(login-entitlement Acceptance는 그때 체크).

## 2026-09-30 · Claude · #73 결과 화면 e2e 실측 (TASK-004 4b · 5단계)
- **무엇**: 결과 화면 시나리오 **S20** + Maestro 플로우(`result.yaml`) 추가. 시뮬레이터에서 **실제 Vision+Claude로 end-to-end 완주**.
- **실측(iPhone 17 Pro · 실 Vision+Claude)**: 계약서 이미지 → 분석 완료 → 결과 보기 → **원본 위 하이라이트**(제2·3조·제4조·"불리" 문구 좌표 정확 정합) + **조항 목록**(높음/보통 배지·설명·근거 원문) + **조항 탭 선택 강조**(위험도 색과 별도 테두리·해당 조항 박스만). 좌표 변환·EXIF upright 일치 확인.
- **파일**: `apps/mobile/.maestro/{SCENARIOS.md(S20), result.yaml}`.
- **게이트**: 코드 변경 없음(시나리오만). 앞선 단위(모바일 68)·타입 유지.
- **다음/주의**: **4b 기능 완료**. 남은 심화 검증 = EXIF 방향 1~8 비대칭 fixture 실측(후속). Maestro는 사진 선택 수동(반자동). 앱 재시작 후 재열람은 TASK-006.

## 2026-09-30 · Claude · #73 결과 화면 연결 (TASK-004 4b · 4단계)
- **무엇**: 결과 화면을 앱 흐름에 연결. **업로드 시점 이미지 스냅샷**(uploadStore.image — 초안 교체와 무관, Codex P1#3) + **결과 라우트**(app/result) + **결과 격리**(요청 문서 = 분석/업로드 문서 · 현재 사용자 = 업로드 소유자) + PageList 완료/부분완료 **"결과 보기"** 버튼 + 라우트 등록.
- **흐름**: 분석 완료 → "결과 보기" → `/result?documentId` → 이미지 위 하이라이트 + 조항 목록.
- **파일**: `apps/mobile/src/features/upload/model/{uploadStore,useUpload}.ts`(image 스냅샷), `apps/mobile/src/features/capture/ui/PageList.tsx`(onViewResult), `apps/mobile/app/{index.tsx,_layout.tsx,result.tsx}`.
- **게이트**: 타입체크(전 패키지)·단위(모바일 68) ✅ / Expo Doctor는 기존 드리프트(4b 무관)로 FAIL.
- **다음/주의**: 5단계 — 시나리오 S20 + 시뮬레이터 실측 + **EXIF 1~8 오버레이 일치**(비대칭 fixture). 앱 재시작 후 결과 재열람은 TASK-006(서버 이미지 다운로드) 후속.

## 2026-09-30 · Claude · #73 결과·위험조항 하이라이트 (TASK-004 4b) — 설계 + 부분 구현
- **무엇**: 4b 설계(spec 0022) 확정 + 결과 화면 핵심 구현 착수. 좌표 변환 순수함수(contain-fit·교집합 클램프·로컬↔서버 크기 정합) + 공용 `Badge` + 위험도/조항종류 매핑 + 결과 UI(SVG 하이라이트 오버레이·조항 카드/목록·결과 화면·선택 상태 훅).
- **왜**: 4a 백엔드가 조항·좌표를 주지만 이를 보여줄 화면이 없어 제품 핵심 가치가 화면으로 안 닫혀 있었음.
- **설계(Codex 2R)**: R1(P1 8건) → 반영 → R2(결과 격리·조회 수명주기·선택키·좌표 오차 합격기준 보완) → 착수 승인. 확정: 오버레이=react-native-svg, 이미지=업로드 시점 세션 스냅샷(재조회는 TASK-006), 좌표=서버 upright 기준·불일치 시 오버레이 중단.
- **파일**: `apps/mobile/src/features/result/**`(신규: lib/coordinateTransform+test·lib/clausePresentation·model/{types,useResultData}·ui/{HighlightOverlay,ClauseCard,ClauseList,ResultScreen}·index), `packages/ui/src/badge.tsx`(+index), `agents/intent/specs/0022-app-result-highlight.md`.
- **게이트**: 타입체크(모바일·api·워커)·단위(전 패키지, 모바일 68 — 좌표변환 18 포함) ✅ / **Expo Doctor는 기존 드리프트**(expo-constants 57.0.19↔57.0.20, 4b와 무관·의존성 변경 0, #22 CI 소관)로 FAIL.
- **다음/주의**: 4단계 연결(결과 라우트 등록 + PageList 완료버튼→결과화면 + **업로드 시점 이미지 스냅샷**(uploadStore) + 사용자·문서 격리) · 5단계 시나리오 S20 e2e + **EXIF 1~8 실측**(비대칭 fixture·오차 임계). 이슈 #73.

## 2026-09-29 · Claude · #68 실제 OCR·위험조항 분석 백엔드 (TASK-004 4a)
- **무엇**: worker stub → 실제. **Vision OCR**(DOCUMENT_TEXT_DETECTION·EXIF 정규화·문단 블록·upright 좌표) + **Claude**(opus-5·구조화 JSON·근거 blockId) 위험조항 분석 + 이미지 검증(sharp) + blockId→box 매핑 + 결과 영속(`PageOcr`·`PageAnalysisResult`·`Clause`, pageId+revision 귀속).
- **무결성(Codex 2R 반영)**: `confirmAnalysisResultTx`(결과+done+stateVersion 단일 tx·terminal no-op·stale 종결)·`upsertPageOcr`(승자 반환)·OCR 영속 재사용(Vision 재호출 없음)·failed 리스너+reconciler(stuck 복구)·검증실패 0건 ≠ 정상 0건.
- **설계**: spec 0021 · Codex 2R(R1 11 P1 → v2 → R2 6 정제 → v3). ADR-05(Vision+Claude B안, Notion 13·07 기록).
- **파일**: `packages/db`(모델·마이그레이션 20260929050822·confirmAnalysisResultTx·upsertPageOcr), `packages/contracts`(clause/box·결과 스키마·오류코드), `apps/worker`(storage·image-validator·vision·claude·box-mapper·processor·main·config + 단위 35), `apps/api`(mapper/repository join).
- **게이트**: ✅ PASS(13검사 · 단위 worker 35·api 44·contracts 15·mobile 50).
- **실측(실 Vision+Claude)**: 한국어 계약(자동연장·위약금·책임제한) → OCR 9블록·1240×1754 upright 정확 → 조항 3건 정확 추출(box·근거) → done. Vision=API키(REST) 인증.
- **다음/주의**: **개인정보 전송·보존·고지·삭제 정책 확정(배포 차단)** · 4b Skia 하이라이트(spec 0022) · entitlement 실차감(TASK-005). effort 배선·실 PG 동시성/EXIF/평가셋 후속. **docker minio 유령 컨테이너(126a55…) 지속** — compose down으로도 안 지워져 standalone(cl-minio-adhoc) 우회.

## 2026-09-28 · Claude · #63 분석 요청·jobId 상태 폴링 (TASK-003)
- **무엇**: 분석 파이프라인 세로 슬라이스. contracts(analyze/status zod+stateVersion) · db(AnalysisJob·PageAnalysis + 활성 job 부분 유니크 인덱스 + 공유 `confirmPageAnalysisTx`) · api(analysis 모듈 analyze·GET·SSE + documents.startAnalysis/getAnalysis + QueuePort(BullMQ) + Redis pub/sub 알림 + enqueue 누락 reconciler) · worker(NestJS standalone + BullMQ consumer + 공통 processor + OcrPort/StubOcrAdapter) · mobile(features/analysis: react-native-sse + GET fallback + stateVersion 역순 방어 + app 자동 시작).
- **설계**: Codex 2R 토론 — B(fan-out) 제안 → **A(resumable 단일 job) 채택**(가역 전환), entitlement 예약·과설계(dispatch 포트·processPage 분리) 철회, reconciler는 enqueue 누락 재전달만. spec 0020.
- **파일**: `packages/contracts/src/analysis.ts`, `packages/db/{prisma/schema.prisma,src/analysis-ops.ts,tsconfig.json}`, `apps/api/src/{modules/analysis,ports,adapters,modules/documents}`, `apps/worker/**`, `apps/mobile/src/features/analysis/**`, `apps/mobile/app/index.tsx`, `agents/harness/evals/checks.sh`(13검사).
- **게이트**: PASS (13검사 · 단위 115: contracts 15·api 44·worker 6·mobile 50).
- **검증**: 백엔드 실측 4/4(done·partial·DB·SSE) + 앱 시뮬레이터 end-to-end 실측(분석하기→MinIO→큐→worker→done). PR #64 머지(Closes #63).
- **다음/주의**: 실제 Vision OCR·이미지 실검증(TASK-004) · entitlement 실차감(TASK-005). **이슈번호 정정**: 로드맵의 "#16"은 오표기(실제 #16=Expo chore) → #63 신규 생성 후 전 참조 정정.

## 2026-09-23 · Claude · #61 앱 업로드 연동 (TASK-002 프론트)
- **무엇**: 앱(RN) `분석하기` → presign→저장소 직접 PUT→complete 오케스트레이션. `features/upload`(uploadApi·useUpload·uploadStore) + capture JPEG 정규화·편집 잠금 + app 레이어 조합.
- **설계**: Codex 2R 리뷰 반영(spec 0019) — 후보키 계약 소비, 취소/runId 무효화, 스냅샷·편집 잠금, 오류 분기(403 재발급·409 새키 금지), 응답 집합검증, ownerUserId 바인딩, 스코프 축소(세션 내 복구).
- **네이티브**: expo-file-system(legacy createUploadTask, HTTP status 확인)·expo-image-manipulator(HEIC→JPEG). prebuild 재빌드.
- **파일**: `apps/mobile/src/features/upload/**`(신규), `capture/{types,draftStore,useImagePicker,lib/normalizeImage,ui/{CaptureScreen,PageList}}`, `app/index.tsx`(조합), `auth/{index,lib/secureSession}`(getAccessToken). `.maestro`(S18). spec 0019.
- **게이트**: ✅ ALL PASS(9검사). 단위 mobile upload 10.
- **실측(iPhone 17 Pro + 로컬 API/MinIO, 카카오 수동)**: 사진→정규화→분석하기→**MinIO 직접 PUT**→"업로드 완료". DB Document=uploaded·finalKey 후보키, **MinIO 객체 size==expectedSize·image/jpeg** 확인.
- **함정**: 네이티브 의존 추가 후 **prebuild 없이 실행하면 크래시**(모듈 부재) → `expo prebuild --clean` + 재빌드 필수(사용자가 먼저 겪음).
- **다음/주의**: 취소·동시성·앱 재시작 복구·고아 정리는 후속. 다음 실기능 = 분석 요청(TASK-003/#63). PR 대기.

## 2026-09-22 · Claude · #15 업로드 presign 백엔드 슬라이스 (TASK-002)
- **무엇**: presign 첫 세로 슬라이스 백엔드 — contracts(zod)·Document/Page 모델·documents 도메인 서비스·uploads 모듈(StoragePort+MinioAdapter). Codex 2R 설계(spec 0018) 구현.
- **설계 핵심**: 후보키 copy로 원본 불변성(확정 후 덮어쓰기 불가), 멱등키(userId+clientRequestId), 전체 uploaded만 전이(Serializable tx·후퇴 금지), 도메인 경계(uploads→documents 공개서비스), 크기 정확일치+매직바이트, 실패는 응답 error/retryable.
- **파일**: `packages/contracts/**`(신규 패키지), `packages/db`(Document·Page+마이그레이션), `apps/api/src/{ports/storage.port,adapters/minio-storage.adapter,common/zod-body.pipe,modules/documents/**,modules/uploads/**}`, app.module·auth.module. spec 0018.
- **게이트**: ✅ ALL PASS(9검사 — contracts 빌드/테스트 편입). 단위 contracts 8 + api 33(documents 6·uploads 8).
- **실측(docker MinIO+Postgres, 서버 HTTP e2e) 12/12 PASS**: presign→실 PUT→complete=uploaded, finalKey 후보키 채택, 멱등 재호출·크기불일치·잘못된 pageId·무토큰 음성까지.
- **다음/주의**: 앱(RN) 업로드 연동 + Maestro e2e는 후속. 고아 정리 잡·Railway 실환경(copy/주소방식)·동시 complete 부하는 미검증(후속). 커밋: contracts→db→uploads 3단계 + docs.

## 2026-09-22 · Claude · #57 기존 기능 e2e 시나리오 백필 (S9~S15)
- **무엇**: 트리거 규칙 첫 적용 — 기존 화면(촬영·FAQ·로그아웃·프로필)의 미커버 흐름을 시나리오로 백필. 앱 코드 무변경(시나리오/문서만).
- **범위**: 자동 4(S9 촬영 빈 상태·S10 FAQ 단일 열림·S11 로그아웃 취소·S12 프로필 back best-effort) + 반자동 2(S13 페이지 추가·S14 삭제, OS 피커 수동) + 문서만 1(S15 드래그, 브리틀).
- **파일**: `.maestro/SCENARIOS.md`(S9~S15) + yaml 6개, spec `0017`.
- **게이트**: ✅ ALL PASS(코드 무변경).
- **maestro 실측(2026-09-22, iPhone 17 Pro+로컬 API/Postgres, 카카오 로그인 수동)**: S9~S12 **maestro 4/4 PASS**(S12 iOS 엣지 스와이프 back 성공), S13~S14 **피커 수동으로 실측 PASS**(추가→"1페이지"·삭제→빈 상태), S15 문서만.
- **왜/다음**: 커버 확대. 다음 = 실기능(#15 presign) / 세션 하드닝. 서비스(docker·API·Metro·시뮬)는 켜둔 상태 — 필요시 정리.

## 2026-09-22 · Claude · #55 Acceptance 체크박스 완료 반영 규칙 (지침 갱신)
- **무엇**: Acceptance 체크박스를 만들고 방치하던 문제 → `loop.md`에 RECORD 단계 갱신 규칙 + `§Acceptance 갱신` 섹션 + self-check. 기존 spec 0013/0014/0015 완료 항목 체크, 닫힌 이슈 #49/#51 체크 정리.
- **왜**: 사용자 지적 — 완료 후에도 미체크라 done/후속 구분 불가로 혼란. "만들면 닫는다"를 지침으로 박음.
- **파일**: `agents/harness/loop.md`(8.RECORD·§Acceptance 갱신·self-check), spec `0016`, specs 0013/0014/0015 체크, JOURNAL 포맷 흠(빈 줄) 수정.
- **게이트**: ✅ ALL PASS(문서 전용).
- **다음/주의**: 다음 = S9~S15 시나리오 백필(트리거 규칙 develop 반영 완료).

## 2026-09-22 · Claude · #53 e2e 시나리오 트리거 규칙 (지침 갱신)
- **무엇**: `loop.md §테스트 필수`에 **시나리오 생명주기 = 기능 생명주기** 트리거 규칙(추가/변경/삭제/백엔드 표) + self-check 항목 + memory 갱신.
- **왜**: "매 태스크 e2e"가 뭉툭 → 기능 변화와 시나리오 동기화 기준을 명문화(placeholder/썩는 시나리오 구조적 방지).
- **결정(A/B, 사용자 "정석?")**: 규칙+백필 한 PR(A) 대신 **규칙 전용 PR 먼저(B)** — 관심사 분리·DEFINE→BUILD·독립 revert·#45 선례. spec 0015에 근거 기록.
- **파일**: `agents/harness/loop.md`(§테스트 필수 트리거 표·self-check), memory `testing-and-shared-ui-rules`, spec `0015`.
- **게이트**: ✅ ALL PASS(문서 전용).
- **다음/주의**: 이 규칙 머지 후 **그 아래에서 S9~S15 시나리오 백필**(후속 태스크).

## 2026-09-22 · Claude · #51 카메라/사진 권한 거부 안내 (S17 공백 수정)
- **무엇**: 권한 거부 시 `return null`로 조용히 무동작하던 공백 수정. `lib/permission.ts` `notifyPermissionDenied` 추가 → `useImagePicker`가 거부 시 호출(설정 이동 안내).
- **왜**: e2e 시나리오(S17)를 쓰려다 드러난 공백 — 실제 동작 먼저 구현. iOS는 권한 최초 1회만 물으므로 거부 후 설정 이동이 유일 경로인데 안내가 없었음.
- **파일**: `capture/lib/permission.ts`(신규)·`permission.test.ts`(신규 3케이스)·`useImagePicker.ts`(거부 시 호출)·`.maestro/SCENARIOS.md`(S17)·`.maestro/permission-denied.yaml`(신규, 반자동)·spec `0014`.
- **게이트**: ✅ ALL PASS — mobile 단위 5스위트/25테스트(permission 포함), api 4/19.
- **다음/주의**: S17 e2e는 OS 권한 다이얼로그가 시뮬레이터에서 브리틀 → 반자동(안내 로직은 단위가 확정). **SCENARIOS.md·JOURNAL은 #49(S16)와 같은 지점 수정 → 두 PR 순차 머지 시 충돌 예상, 둘 다 보존해 해소**. 다음 = 시나리오 백필 S9~S15.

## 2026-09-22 · Claude · #49 로그인 실패 친화 문구 매핑 (S16 공백 수정)
- **무엇**: 로그인 실패 시 `e.message` 원문 노출/취소도 에러 표시하던 UX 공백 수정. 순수 매핑 함수 `lib/loginError.ts` 추가 → `useKakaoLogin`이 위임.
- **왜**: e2e 시나리오(S16)를 쓰려다 드러난 공백 — placeholder 시나리오 대신 **실제 동작을 먼저 구현**하고 그 위에 시나리오를 얹기로(사용자 지시). 취소는 실패 아님, 네트워크/서버 원문은 사용자에게 부적절.
- **파일**: `auth/lib/loginError.ts`(신규)·`loginError.test.ts`(신규 8 assert)·`useKakaoLogin.ts`(위임)·`.maestro/SCENARIOS.md`(S16)·`.maestro/login-failure.yaml`(신규, 반자동)·spec `0013`.
- **게이트**: ✅ ALL PASS — mobile 단위 5스위트/26테스트(loginError 포함), api 4/19.
- **다음/주의**: S16 e2e는 백엔드 다운+카카오 수동이라 반자동(매핑은 단위가 완전 커버). 다음 = #50 권한 거부 안내(S17), 그 후 시나리오 백필 S9~S15. 취소 code 문자열은 SDK 실값과 다를 수 있어 code+message 이중 판별.

## 2026-09-19 · Claude · #47 Maestro e2e 플로우 하드닝 (실행 검증)
- **무엇**: `maestro` CLI 설치 후 e2e 플로우 5개를 **실제 실행**해 검증(그동안 "작성만" 됨). 브리틀 2건 수정.
- **발견(실행으로)**: ① Maestro 텍스트 매칭 = 요소 **전체 텍스트 정규식** → 긴 문장의 **부분 문자열 assert 실패**(화면엔 보이는데). ② `clearState` 재실행 직후 번들 로딩/복원 스플래시로 고정 `assertVisible` 성급 실패.
- **변경**: `profile.yaml`(FAQ 답변 `.*불리할 수 있는 조항을 찾아.*` + `waitForAnimationToEnd`), `login.yaml`·`capture-gate.yaml`(첫 화면 `extendedWaitUntil`).
- **게이트/검증**: maestro test **5/5 PASS**(capture-gate·login[카카오 수동]·session-restore·profile·logout). checks.sh 무관(문서/테스트 플로우).
- **다음/주의**: login/카카오는 자격증명 수동(자동화 불가) → #22 CI에선 테스트 계정 딥링크나 백엔드 목 경로 필요. Maestro 부분매칭은 `.*` 규칙으로.

## 2026-09-19 · Claude · #45 지침서 갱신 (세션 함정·리뷰 규칙·게이트·FSD 기준)
- **무엇**: 이번 세션에서 드러난 반복 함정·규칙을 지침서에 반영(docs). REFLECT의 일부.
- **변경**: ① `environment.md` — iOS/Metro 함정 섹션(디자인 깨지면 `expo start --clear`·iOS 빌드 `LANG=UTF-8`·시뮬 탭=포인트·CNG·PIPESTATUS) + RN 0.86.3 정정 + 게이트 설명 8검사. ② `evals/README.md` — 게이트 표 2→8검사, 유닛/e2e 위치 명시(진실 소스는 checks.sh). ③ `loop.md` — §7 PR 리뷰 대응(인라인 답글+resolve·false-premise 근거 반려) + **§테스트 필수(매 코드 태스크 단위+e2e 무조건, 시나리오 필요시 추가)** + §3·self-check에 shared-first/테스트 반영. ④ `frontend-architecture.md` — 공유 UI 승격 **shared-first**(도메인 결합 UI만 feature, 나머지 왠만하면 packages/ui) + tailwind content `./src/**` 필수. ⑤ `TASKS.md` — MenuRow는 shared-first상 승격 대상으로 정정.
- **왜**: 사용자 지정 상시 규칙 2건(테스트 무조건·shared-first) + 세션 함정(디자인 깨짐 오판·리뷰 스레드 방치·낡은 게이트 문서) 반복 방지.
- **게이트**: ✅ 8/8 PASS(문서 변경).
- **다음/주의**: 문서 전용이라 pr-ai-review는 docs-only 스킵. 다음 실무는 #15 presign / 세션 하드닝 / entitlement.

## 2026-09-19 · Claude · #43 공유 UI 승격 (IconBadge·SectionHeader) + 색상 토큰화
- **무엇**: 피처 중복 UI를 `packages/ui`(shared)로 승격 + capture 하드코딩 색 토큰화. 외부 동작 불변(refactor).
- **왜**: 재사용 패턴 중복 제거 + raw hex→토큰 일관성(가드레일).
- **변경**: A) `IconBadge`(원형 tint+아이콘, EmptyState·ProfileScreen 사용) B) `SectionHeader`(muted 섹션 라벨, ProfileScreen·FaqSection 3곳) C) capture(PageItem·PageList·EmptyState) 아이콘색 hex→`semantic`(#2563EB→primary·#64748B→textMuted 정확, #B6BCC7→borderStrong 정규화).
- **판단(FSD rule of three)**: A(2피처)·B(3회) 승격 / `MenuRow`는 단일 사용 → 백로그(과설계 방지).
- **파일**: `packages/ui/src/{icon-badge,section-header}.tsx`+index, `apps/mobile/src/features/{capture/ui/EmptyState·PageItem·PageList, profile/ui/ProfileScreen·FaqSection}.tsx`, `agents/orchestration/TASKS.md`(백로그 C), spec `0012`.
- **게이트**: ✅ PASS. **시뮬레이터 스모크(실 로그인)**: Capture(IconBadge)·프로필(IconBadge·SectionHeader) 렌더 **동일** 확인(회귀 없음).
- **함정**: 브랜치 전환+pnpm 재설치 churn으로 Metro/nativewind 상태 깨져 무스타일 렌더 → **Metro `--clear` 재시작**으로 해결(코드 문제 아님, 앞선 세션과 동일 부류).
- **다음/주의**: 스택 PR(base #38). C 승격은 2번째 사용처 생길 때. 다크모드 시 Icon 색도 스킴 반응 검토.

## 2026-09-19 · Claude · #41 테스트 — 전 기능 단위 테스트 + e2e 시나리오
- **무엇**: 테스트 인프라 도입(전무했음) + 전 기능 단위 테스트 41개 + e2e 시나리오/Maestro 플로우.
- **왜**: 회귀 안전망. 게이트에 테스트 편입으로 "done" 기준 강화.
- **단위(api, Jest+ts-jest, 19)**: TokenService(서명/검증·refresh 생성·해시 결정성)·AuthService(upsert·회전·만료/폐기 401·logout)·KakaoVerifier(/v2/user/me 파싱·실패 401)·JwtAuthGuard(유효/무효/누락).
- **단위(mobile, jest-expo+@testing-library, 22)**: secureSession(JSON 원자적·손상값 삭제·best-effort)·authApi(fetch 목·에러)·authStore(restore/setSession/signOut 상태전이)·faq.
- **e2e**: `apps/mobile/.maestro/`에 SCENARIOS.md(S1~S8 Given/When/Then) + 플로우 5개(capture-gate·login·session-restore·profile·logout). 카카오 자격증명은 수동.
- **파일**: `apps/api/`(jest.config.js·tsconfig.spec.json·*.spec.ts·package.json test), `apps/mobile/`(jest.config.js·jest.setup.js·*.test.ts·.maestro/·package.json test·tsconfig 제외), `agents/harness/evals/checks.sh`(Unit tests 2줄 추가 → 8검사).
- **게이트**: ✅ 8/8 PASS (typecheck×2·prisma·expo-doctor·lockfile·native-singleton·**unit api·unit mobile**).
- **함정·해결(중요)**: ① ts-jest가 jest 전역 못 찾음 → api는 `tsconfig.spec.json`(types에 jest) 별도, 빌드 tsconfig는 `**/*.spec.ts` exclude. mobile은 `**/*.test.ts(x)` exclude. ② jest-expo가 pnpm `.pnpm` 하위 RN/Expo 미트랜스파일 → `transformIgnorePatterns`를 **`.pnpm` 인식**(스코프는 `@scope+name`) 단일 패턴으로. ③ `clearMocks`는 구현 누수 → `resetMocks:true`. ④ 증분 설치가 node_modules를 반쪽 상태로 만들어 nativewind className 타입 깨짐 → **`pnpm install` 재정합**으로 해결.
- **다음/주의**: 컴포넌트 렌더 테스트(FaqSection/ProfileScreen)는 네이티브(svg/skia) 목이 필요해 e2e(Maestro)로 커버. #22 CI에서 checks.sh 실행 시 test까지 자동.

## 2026-09-19 · Claude · #36 앱 카카오 로그인 — 화면 + 세션 + e2e
- **무엇**: 앱 쪽 카카오 로그인 구현·검증. `@react-native-kakao/{core,user}` + Expo config plugin + `initializeKakaoSDK` + `expo-secure-store`. `src/features/auth/`(lib/secureSession·api/authApi·model/authStore·useKakaoLogin·ui/LoginScreen) + `app/login.tsx` + `_layout.tsx` 게이트 3상태 + `app/index.tsx` 로그아웃. #32 백엔드 auth를 실제로 켜서 e2e 갭 닫음.
- **왜**: #32는 백엔드만 실측(부팅·401). 실 카카오 로그인 e2e 미검증 → per-user 기능의 전제.
- **설계(Codex 회의 반영)**: UI보다 **네이티브 검증 선행**(기준선→SDK추가→prebuild→회귀 스모크). 게이트 **3상태(복원 중/비인증/인증)**, SecureStore엔 백엔드 access·refresh 저장(카카오 토큰 아님), 복원 시 `/auth/me` 서버 검증(토큰 존재만으로 인증 금지). `authApi`는 FSD `api/` 세그먼트. app.json→app.config.ts(env로 네이티브 키 주입, 하드코딩 없음).
- **파일**: `apps/mobile/`: `app.config.ts`(신규)·`.env.example`·`.env`(gitignore)·`app/_layout.tsx`·`app/index.tsx`·`app/login.tsx`·`src/features/auth/**`·`tailwind.config.js`·`package.json`. spec `0009-app-kakao-login.md`.
- **게이트**: ✅ 6/6 PASS(Expo Doctor 21/21). **시뮬레이터 e2e 실측(iPhone 17 Pro, 로컬 API+docker Postgres)**: 로그인→DB에 User(provider=KAKAO, displayName=실프로필)·RefreshToken 생성 → capture 진입 / 재시작→세션 복원(capture) / 로그아웃→RefreshToken 0건·로그인 복귀.
- **함정·해결(중요)**: ① CocoaPods가 Ruby 4.0+비UTF8 로케일에서 크래시 → `LANG=en_US.UTF-8`로 빌드. ② tailwind `content`에 `./src/**` **누락**(숨은 버그) → FSD 피처 className 미생성 → 추가(capture 아이콘 배경도 정상화). ③ iOS 시뮬레이터 탭 좌표는 **포인트(402×874)** 기준(스크린샷 픽셀 아님). ④ config plugin이 Swift AppDelegate `application(_:open:)` 맨앞에 카카오 URL 체크 삽입 → expo-router 링킹과 공존 확인.
- **다음/주의**: refresh 자동 회전·동시요청 병합, entitlement(무료 3회), `분석하기` 게이트 연결, Apple 로그인(4.8)은 후속. 카카오톡 앱 전환/실기기 웹 콜백은 실기기 검증 몫. zod 계약(packages/contracts) 정식화도 후속.

## 2026-09-18 · Claude · #32 인증(Auth) 구현 — 카카오 소셜 로그인 + JWT
- **무엇**: auth 모듈(카카오 로그인 + JWT 세션). `POST /auth/{kakao,refresh,logout}` · `GET /auth/me`(보호). `User`·`RefreshToken` 모델 추가. spec 0008 기준.
- **왜**: 서버 도메인 토대(per-user). documents·presign(#15) 등의 선행.
- **설계**: (A) 앱 주도 — 앱 카카오 access token → 백엔드가 `/v2/user/me` **재검증** → User upsert → **access(JWT) + 불투명 refresh(DB sha256 해시·회전)**. 카카오 검증에 서버 키 불필요. `SocialVerifier` 포트 + `KakaoVerifier` 어댑터(Apple 재개 시 어댑터만 추가). `JwtAuthGuard`+`@CurrentUser`.
- **파일**: `packages/db/prisma/schema.prisma`(User·RefreshToken·enum), `apps/api/src/modules/auth/**`(controller·service·module·token·guards·decorators·ports·adapters), `app.module.ts`, `apps/api/package.json`(@nestjs/jwt), `.env.example`(JWT env).
- **게이트**: ✅ 6/6 PASS. **부팅 실측**(DB 없이): 5개 라우트 매핑 + `/health` 200 + `/auth/me` 무토큰 **401** + `/auth/kakao` 빈바디 **401**.
- **함정·주의**: `@nestjs/jwt` `expiresIn`이 `string`(예 "15m") 대신 `ms.StringValue` 요구 → **초 단위 number(900)** 로 해결(캐스팅·우회 없이). 마이그레이션(User·RefreshToken)은 docker Postgres에서 `migrate dev` 실측 완료. **미완(실기기 필요)**: 실 카카오 로그인 e2e(앱 SDK). 바디 검증은 지금 수동 → 프론트 연동 시 zod 계약(packages/contracts) 정식화 후속.

## 2026-09-17 · Claude · #14 NestJS API 스캐폴드 + packages/db(Prisma)
- **무엇**: `apps/api` NestJS 11 스캐폴드(모듈러 모놀리스 골조: `modules/health`·`db/{PrismaService,DbModule}`·ConfigModule 전역) + `packages/db` Prisma 6(schema=Postgres, 고정경로 client 생성). `GET /health` 동작. 게이트에 api typecheck + Prisma validate 편입.
- **왜**: #15(presign) 전에 부팅되는 백엔드 뼈대 + DB 계층 필요.
- **파일**: `apps/api/**`(package.json·tsconfig·nest-cli·src), `packages/db/**`(package.json·prisma/schema.prisma·.gitignore), `agents/harness/evals/checks.sh`(api·db 검사), `pnpm-workspace.yaml`(allowBuilds: prisma·@prisma/client·@prisma/engines·@nestjs/core), `agents/intent/specs/0007-*.md`. `apps/mobile/package.json`(expo 패치 드리프트 정렬-부수).
- **게이트**: ✅ 6/6 PASS. **부팅·`/health` 200 실측**: `node dist/main.js`(DATABASE_URL env, 실 DB 없이) → `{"status":"ok",...}`.
- **함정·해결(중요)**: ① `@prisma/client`가 pnpm의 **typescript peer 변형별 2개**로 갈려 "did not initialize" → generator `output` **고정경로**(`packages/db/generated/client`)로 해결, api는 `@clause-lens/db`에서 import. ② `PrismaClient` 생성에 `DATABASE_URL` env 필요(연결 아님) → `.env`로 주입. ③ 부팅 시 DB 연결 강제 안 함(지연 연결)이라 docker 없이 뜸.
- **다음/주의**: 실 DB 연결·첫 마이그레이션은 #15에서 docker 필요. `generated/`·`dist/`는 gitignore(install 시 재생성). expo 드리프트 반복 → #22 CI에서 근본 대응.

## 2026-09-15 · Claude · #29 스토리지 결정 정정 (프로덕션 Railway Bucket / 로컬 MinIO)
- **무엇**: 스토리지를 **프로덕션 = Railway Storage Bucket(관리형 S3 호환)**, **로컬 개발 = MinIO(docker-compose)** 로 정정. architecture.md ADR·README·backend-architecture·spec 0004·docker-compose·.env.example 갱신.
- **왜**: 초기 ADR "MinIO 자체호스팅"은 "Railway엔 Volume뿐"이라는 잘못된 전제. Railway에 관리형 Storage Bucket 존재 → 비용·운영 압도적 우위.
- **비용 근거(railway.com/pricing 실측)**: Bucket `$0.015/GB·월 + egress 무료` vs MinIO(상시 컨테이너 ~$3~5/월 + Volume `$0.15/GB·월`). MVP 10GB ≈ $0.15 vs $4.5~6.5 (약 30~40배). GB단가도 Bucket이 Volume의 1/10.
- **파일**: `agents/context/architecture.md`(인프라 ADR·경계·백엔드결정), `README.md`(인프라 표·정의노트·다이어그램), `agents/context/backend-architecture.md`, `agents/intent/specs/0004-infra-decision-railway.md`, `docker-compose.yml`·`.env.example`(로컬 전용 명시)
- **게이트**: ✅ ALL PASS.
- **다음/주의**: 둘 다 S3 호환이라 코드 동일(`S3_*` 환경변수만 교체, `StoragePort` 격리). Notion `08. 인프라·배포`는 이미 Railway Storage Bucket으로 맞음. 배포 시 path-style·region·CORS는 설정 조정 + 업로드 1회 실검증 필요. #15 presign은 이 기준으로.

## 2026-09-14 · Claude · #13 로컬 개발 환경 (docker-compose)
- **무엇**: 루트 `docker-compose.yml`(PostgreSQL 17·Redis 7·MinIO + `createbuckets` 원샷) + `.env.example` + `.gitignore`에 `.env` 추가 + `environment.md` 로컬 인프라 절차. `docker compose up -d` 한 번으로 3종 기동 + 버킷 자동 생성.
- **왜**: 백엔드(#14) 개발에 DB·큐·스토리지가 로컬에 필요. 프로덕션 MinIO와 동일 S3 API를 로컬 재현.
- **파일**: `docker-compose.yml`(신규), `.env.example`(신규), `.gitignore`(.env 추가·!.env.example), `agents/harness/environment.md`, `agents/intent/specs/0006-local-dev-environment.md`(신규 spec)
- **게이트**: ✅ ALL PASS. `docker compose config` 문법·스키마 검증 통과. `.env` gitignore·`.env.example` 추적 확인.
- **다음/주의(정직)**: 이 환경은 **docker 데몬 미실행**이라 실제 `up`·healthcheck·버킷 생성·콘솔 접속은 **로컬에서 미검증** → 사용자 머신에서 관측 필요. 포트(5432/6379/9000/9001) 충돌 시 `.env`로 변경. 자격증명은 로컬 throwaway(프로덕션은 Railway 관리형).

## 2026-09-14 · Claude · #26 백엔드 아키텍처 결정 (ADR + 지침서)
- **무엇**: NestJS 백엔드 내부 아키텍처 확정. 모듈러 모놀리스 + Controller→Service→Repository 3층 + 외부 경계만 포트(Storage/Queue/OCR) + **Prisma**(`packages/db`) + `apps/*`+`packages/*` 레이아웃. zod(API)/Prisma(DB) 계약 층 분리.
- **왜**: 프론트는 FSD로 정해졌으나 api·worker 조직 기준이 없어 두 AI 일관성 위험. 백엔드 착수(#14)의 전제.
- **파일**: `agents/context/backend-architecture.md`(신규 지침서), `agents/context/architecture.md`(백엔드 결정 섹션 + packages/db), `AGENTS.md`(Context 링크), `agents/harness/guardrails.md`(백엔드 레이어 경계), `agents/intent/specs/0005-backend-architecture.md`(ADR)
- **게이트**: ✅ ALL PASS (문서 변경).
- **다음/주의**: 결정 근거·대안(레이어링·ORM Prisma vs Drizzle·레이아웃 apps vs front/back)은 ADR 0005에. worker는 api import 금지(공유는 packages/db·contracts). 실제 구조 검증은 #14 스캐폴드에서.

## 2026-09-14 · Claude · #12 인프라 결정 문서화 (Railway 단일 벤더)
- **무엇**: 인프라를 **Railway 단일 벤더**로 확정한 결정을 README·architecture.md에 반영. 큐 `SQS→Redis·BullMQ`, 스토리지 `S3→MinIO(S3 호환)`, 배포 전부 Railway, 외부 의존은 Google Vision만. architecture.md에 인프라 ADR(근거·대안·트레이드오프) 신설. 프론트 스택 RN 0.86.3 정정.
- **왜**: 문서가 AWS(SQS·S3) 전제라 실제 배포(Railway)와 어긋남 → 두 AI가 다른 인프라를 가정할 위험.
- **파일**: `README.md`(인프라 표·서버구성·4개 mermaid), `agents/context/architecture.md`(ADR), `agents/intent/specs/0004-infra-decision-railway.md`(신규 spec)
- **게이트**: ✅ ALL PASS (문서 변경, 코드 영향 없음).
- **다음/주의**: "S3"는 문서 전반에서 S3 호환 스토리지(MinIO)를 뜻함(정의 노트 명시). 실제 인프라 구축은 #13(docker-compose)·#14(NestJS 스캐폴드)에서 이 ADR 기준으로. AWS 직접 의존 없음.

## 2026-09-14 · Claude · #23 PR 리뷰 노이즈 감소 (docs-only 스킵 + P1-only)
- **무엇**: `pr-ai-review.mjs`에 (1) **문서 전용 PR(모든 변경 .md/.mdx) 코드 리뷰 스킵**, (2) **P1만 인라인**(P2/P3는 요약 개수만) 추가. 프롬프트에 "P1 집중·메타 지적 금지" 지시.
- **왜**: 진단 결과 리뷰는 PR당 1회지만(증분 정상 작동) **findings 과다**가 문제. 특히 문서 PR에 "정책인데 CI 강제 안 됨" 류 P2 메타 지적 다수 → 개발 흐름 저해.
- **파일**: `.github/scripts/pr-ai-review.mjs`, `agents/harness/github-pr-review-workflow.md`, `agents/intent/specs/0003-quiet-pr-review.md`(신규 spec)
- **게이트**: `node --check` PASS + docs-only 판정 6케이스 단위검증 ALL PASS. (실제 스킵·P1-only 동작은 머지 후 관측.)
- **다음/주의**: docs 판정은 **확장자(.md/.mdx)** 기준 — 경로 기준은 `agents/**/*.mjs`·`checks.sh` 오탐이라 회피. P2를 완전 은폐하진 않음(요약에 개수). SDD/PRD 상시 규칙의 첫 정식 적용(spec 0003 선작성).

## 2026-09-14 · Claude · #20 SDD/PRD 상시 기록 규칙 + 오늘 작업 REFLECT
- **무엇**: (1) "태스크마다 SDD/PRD를 **무조건** 파일로 남기고 문서 없이 BUILD 금지" 규칙을 loop·guardrails·intent README에 반영. (2) 보류돼 있던 workflow 문서 보강분(loop 9단계·§4/§6/§9, guardrails 브랜치 규칙, orchestration 브랜치 전략)을 함께 커밋. (3) 오늘 #16·#18의 결정·대안·검증을 소급 SDD(`specs/0002`)로 기록. (4) 네이티브 모듈 단독 버전변경 금지 규칙 guardrails에 추가.
- **왜**: 사용자가 결과는 보지만 **과정(왜·대안·근거)** 을 볼 수 없음. JOURNAL은 사후 결과 로그라 과정을 못 담음 → SDD/PRD가 그 자리. 과정을 항상 파일로 남겨 관측 가능하게.
- **파일**: `agents/harness/loop.md`(DEFINE=PRD·PLAN=SDD·§4 파일영구화·자기점검), `agents/harness/guardrails.md`(SDD/PRD 무조건 + 네이티브 단일버전), `agents/intent/README.md`(무조건 규칙·역할분리), `agents/orchestration/README.md`, `agents/intent/specs/0002-dependency-and-ci-hardening.md`(신규)
- **게이트**: ✅ ALL PASS (Typecheck + Expo Doctor 21/21 + lockfile + native 단일버전).
- **다음/주의**: 역할 분리 준수 — **SDD/PRD=사전·과정·근거, JOURNAL=사후 결과**. 앞으로 모든 태스크는 `intent/specs/NNNN-슬러그.md`부터 시작(사소한 chore도 SDD의 대안·검증은 필수). 미완: #12 인프라 문서(stash@{0})는 아직 별도로 남아 있음.

## 2026-09-14 · Claude · #18 PR AI 리뷰 증분 + 맥락 기반 개선
- **무엇**: `pr-ai-review.mjs`를 (a) **증분 리뷰**(직전 리뷰 sha 이후 변경분만, compare API) (b) **맥락 전달**(구간 커밋 메시지 + 이전 AI 리뷰 코멘트를 프롬프트에 포함, 반복 지적 억제)로 개선.
- **왜**: 매 push마다 PR 전체를 재리뷰 + 리뷰어가 기억이 없어 이미 해결·기각한 지적(예: pnpm overrides 위치)을 무한 반복 → 개발 흐름 저해. 변경분만 + "이미 다룬 건 반복 금지"로 수렴시킴.
- **파일**: `.github/scripts/pr-ai-review.mjs`(buildReviewPrompt·main), `agents/harness/github-pr-review-workflow.md`
- **핵심 설계**: 마지막 리뷰 sha는 이전 리뷰 body의 마커(`<!-- ai-pr-review:SHA -->`)에서 추출. compare status가 `ahead`/`identical`일 때만 증분, `diverged`/`behind`/실패면 **전체 리뷰 fallback**. 인라인 코멘트 유효성은 여전히 **PR 전체 diff** 라인 기준(코멘트 정상 등록 보장). 증분 대상에 새 패치 없으면 리뷰 스킵. `synchronize` 트리거는 유지.
- **게이트**: `node --check .github/scripts/pr-ai-review.mjs` PASS. sha 추출·compare 게이팅 로직 목데이터 단위검증 PASS. (실제 리뷰 동작은 이 변경 머지 후 다음 PR push에서 관측 필요.)
- **다음/주의**: 실제 GitHub 실행 검증은 머지 후 관측으로만 가능(로컬에서 GitHub/OpenAI 호출 불가). 리뷰가 여전히 반복되면 프롬프트의 반복-금지 지시 강도나 priorFindings 전달 범위를 조정.

## 2026-09-14 · Claude · #16 Expo SDK 57 버전 정렬 · 게이트 복구
- **무엇**: 완료 게이트를 막던 Expo 패키지 버전 드리프트 정리. `apps/mobile` 6개 패키지(expo·expo-constants·expo-image-picker·expo-linking·expo-router, react-native 0.86.2→0.86.3)를 SDK 57 기대치로 정렬하고, `packages/ui`의 `react-native`도 0.86.3으로 함께 올림.
- **왜**: 베이스라인에서 Expo Doctor가 버전 드리프트로 FAIL → 모든 태스크의 완료 게이트를 막는 공용 블로커였음.
- **파일**: `apps/mobile/package.json`, `packages/ui/package.json`, `pnpm-lock.yaml`
- **PR 리뷰 반영(재발 방지 강제화)**: ① `pnpm-workspace.yaml` overrides에 `react-native`·`react-native-worklets`·`react-native-reanimated` 추가 → 워크스페이스 단일 버전 강제(기존 `react-native-svg` override와 동일 위치·패턴). ② `.gitignore`에 `package-lock.json`·`yarn.lock` 추가. ③ `checks.sh` "No npm/yarn lockfiles" 게이트를 `find`(node_modules만 제외, 전체 깊이) 기반으로 추가 → nested lockfile까지 잡음. ④ 워크스페이스 레벨 "Native modules single version" 게이트 추가(`check-native-singletons.mjs`) — apps/mobile expo-doctor에 의존하지 않고 `pnpm list -r` resolved 버전을 직접 검사.
- **overrides 위치 검증(리뷰 반박)**: pnpm **11**에서 overrides는 `pnpm-workspace.yaml`이 정식 위치(pnpm 10+에서 이동). "package.json에 있어야 무시 안 된다"는 지적은 구버전 기준이라 **틀림**. 증거: (a) `pnpm-lock.yaml` 상단에 override 4개가 실제 기록됨, (b) `packages/ui`가 `react-native: 0.86.2`를 선언해도 **resolved는 0.86.3**(override 승리, `pnpm why`상 0.86.2 참조처 없음), (c) override 제거+버전 어긋냄 시 새 게이트가 `2개 버전`으로 정확히 FAIL. *(주의: pnpm store에는 아무도 참조 안 하는 orphan 엔트리가 `store prune` 전까지 남으므로, 검증은 store 디렉터리 개수가 아니라 `pnpm list` resolved로 해야 함.)*
- **게이트**: ✅ PASS (Typecheck + Expo Doctor 21/21 + lockfile 가드 + native 단일버전, 모두 PASS)
- **다음/주의(중요)**: SDK 버전업 시 **overrides + 앱 + `packages/ui`를 함께** 올릴 것. `expo install --fix`는 앱 package.json만 건드림. 새 네이티브 모듈 추가 시 `check-native-singletons.mjs`의 `TARGETS`와 overrides 목록을 함께 갱신.

## 2026-08-19 · Codex · #OPS-PR-REVIEW-WORKFLOW
- **무엇**: GitHub Actions 기반 PR 자동 리뷰 워크플로 추가. `pull_request_target` 이벤트에서 PR diff를 읽고 OpenAI Responses API로 리뷰한 뒤, actionable finding만 inline PR review comment로 남기는 흐름 구현. 중복 방지용 `head.sha` 마커 추가.
- **왜**: PR마다 반복되는 1차 코드 리뷰를 자동화하고, 버그·회귀·가드 누락 중심의 고신호 피드백을 빠르게 남기기 위함.
- **파일**: `.github/workflows/pr-ai-review.yml`, `.github/scripts/pr-ai-review.mjs`, `agents/harness/github-pr-review-workflow.md`, `agents/harness/README.md`
- **게이트**: `node --check .github/scripts/pr-ai-review.mjs` PASS. `checks.sh`는 네트워크 차단으로 FAIL(`pnpm` 패키지 다운로드 ENOTFOUND, `expo-doctor`의 `exp.host` 조회 실패).
- **다음/주의**: 저장소 secret `OPENAI_API_KEY` 필요. 선택 variable `OPENAI_MODEL` 지원. 큰 PR은 patch 일부만 검토. changed line에 매핑되지 않는 finding은 드롭.

## 2026-08-19 · Claude · #TASK-001 캡처 화면 (이미지 촬영·선택 + Draft) 완료
- **무엇**: FSD `features/capture` 구현. model(draftStore Zustand·useImagePicker·types) + ui(CaptureScreen·EmptyState·PageList·PageItem). 촬영/갤러리→Draft 추가, 목록(썸네일)·순서 라벨·삭제·교체·드래그 재정렬(draggable-flatlist), 분석하기 버튼(동작은 TASK-003). 서버 없음, 로컬 Draft만.
- **왜**: 첫 사용자 기능(스펙 0001). 앱에 계약서 이미지 들여와 정리하는 진입.
- **의존성**: zustand, expo-image-picker(~57.0.11), react-native-draggable-flatlist(4), react-native-gesture-handler(2.32, SDK 정렬). `_layout`에 GestureHandlerRootView + SafeAreaProvider.
- **게이트**: typecheck + expo-doctor 21/21. **네이티브 리빌드 1회**(build-time 200s) 후 시뮬 실동작 검증: 빈 상태→갤러리 picker→사진 선택→2페이지 추가→썸네일 렌더까지 스크린샷 확인.
- **검증 중 발견·수정한 실버그 2개**:
  1. **크래시**: `expo-image-picker`가 사진/카메라 접근 시 Info.plist 사용목적(NSPhotoLibraryUsageDescription·NSCameraUsageDescription) 필수 → 없으면 TCC 크래시. `app.json ios.infoPlist`에 추가(소스 오브 트루스). ios/는 gitignore라 app.json이 기준.
  2. **썸네일 미표시**: NativeWind `h-14 w-11`이 `Image`에 사이즈로 안 먹음 → 명시적 `style={{width,height}}`로 수정.
- **다음/주의**: (1) 카메라는 시뮬레이터에 없어 갤러리로만 검증(촬영은 실기기). (2) draggable-flatlist가 `InteractionManager deprecated` 경고 유발(라이브러리 내부, 무해). (3) 드래그/삭제/교체는 코드·타입 검증했으나 제스처 자동화 시각검증은 생략. (4) DraftPage는 클라 임시상태(feature/model), 서버 page는 TASK-002에서 entities/page+contract 승격. 브랜치 task/001-image-capture.

## 2026-08-18 · Claude · 결정: 앱 내부 아키텍처 = FSD
- **무엇**: `apps/mobile` 코드 조직을 Feature-Sliced Design으로 확정. 신규 문서 `context/frontend-architecture.md` 작성 + architecture.md·context/README·guardrails 반영.
- **왜**: 웹 FSD 감각을 RN에 전이 + 디바이스 API 격리 + zod 계약(packages/contracts) 연결을 규칙으로 고정.
- **핵심**: 레이어(screens·widgets·features·entities·shared) × 세그먼트(ui·model·api·lib). "api"는 레이어 아닌 세그먼트. import는 상위→하위만(guardrails에 경계 규칙 추가). zod: contracts→shared/api(parse)→entities/api, entity 타입=z.infer. FSD-lite(쓰는 것만, 과설계 금지).
- **파일**: `agents/context/frontend-architecture.md`(신규), `agents/context/architecture.md`(§FSD), `agents/context/README.md`(인덱스), `agents/harness/guardrails.md`(경계 규칙)
- **게이트**: 문서만.
- **다음/주의**: TASK-001은 `features/capture`(ui·model)로 구현. DraftPage는 클라 임시상태(feature model), 서버 page는 TASK-002에서 entities/page+contract 승격. entities 정의서 = context/domain-map + 도메인 문서.

## 2026-08-18 · Claude · #TASK-F3N 아이콘 네이티브 리빌드 완료
- **무엇**: `react-native-svg` 포함 iOS 네이티브 리빌드 → lucide `<Icon>` 실제 렌더 확인. Camera/Image/Trash2/Plus 아이콘이 토큰 색(코발트/빨강/초록)으로 정상 렌더.
- **왜**: F3에서 미룬 svg 네이티브 검증(Icon 런타임).
- **파일**: `apps/mobile/ios/Podfile.lock`(RNSVG pod 추가), 문서.
- **게이트**: pod install(RNSVG 자동링크·codegen) → xcodebuild 성공(build-time 122s, 0 errors) → 시뮬 실행 → Metro 번들(3539 모듈) → 아이콘 렌더 스크린샷.
- **다음/주의**: (1) `pod install`이 Pods 프로젝트 재생성 → pod 빌드 캐시 무효화로 전체 pod 재컴파일(첫 빌드급). (2) 이 환경은 빌드 시 machine 과부하(load 48)로 wall-clock 매우 김. (3) background 감시자의 `read -t` 지연이 detached 컨텍스트에선 안 먹혀 조기 종료할 수 있음 → 완료는 로그 마커/clang 프로세스로 판정. (4) 이제 앱에서 `import { Icon, Button } from "@clause-lens/ui"` 풀 사용 가능(TASK-001 아이콘 포함 구현 가능).

## 2026-08-18 · Claude · #TASK-F3 공유 UI 패키지 + NativeWind 배선 완료
- **무엇**: `packages/ui`(Button 3 variant + lucide `<Icon>` 래퍼) + 앱에 NativeWind 배선(babel·metro·tailwind.config·global.css·nativewind-env). 앱이 tokens/ui를 workspace dep로 소비. 시뮬레이터에서 **NativeWind+토큰+Button 렌더 확인**(Cobalt #2563EB), 기존 Skia 화면도 새 babel에서 정상.
- **왜**: 도메인이 소비할 디자인 시스템 컴포넌트 계층(마지막 기반).
- **핵심 함정/해결**:
  1. Tailwind는 **v3.4 핀**(NativeWind 4.x는 v4 비호환).
  2. `react-native-svg` **중복**(15.15.4/15.15.5) → `pnpm-workspace.yaml overrides`로 15.15.4 고정(pnpm11은 package.json `pnpm` 필드 무시).
  3. `import "*.css"` tsc 에러 → `declare module "*.css"` 추가.
  4. `packages/ui`(.tsx) peer(react/react-native) 미해결 → **type 전용 devDependencies 추가**(앱과 동일 버전).
  5. **`react-native-css-interop`(nativewind 전이 의존성)가 Metro 미해결** → **앱 직접 dep로 추가**(0.2.6). pnpm hoisted가 peer 변형 2개라 hoist 안 함.
- **파일**: `packages/ui/**`, `apps/mobile/{babel.config.js,metro.config.js,tailwind.config.js,global.css,nativewind-env.d.ts,app/_layout.tsx,package.json}`, `packages/tokens/tailwind-preset.js`(semantic 색 보완: background/surface/foreground/border), `package.json`·`pnpm-workspace.yaml`(overrides)
- **게이트**: 앱 typecheck + ui typecheck(앱 경유) + expo-doctor 21/21 + NativeWind 렌더 스크린샷 PASS.
- **다음/주의**: (1) **NativeWind는 네이티브 리빌드 불필요**(JS/Metro). (2) **lucide `<Icon>`은 `react-native-svg`(네이티브) 필요 → 아직 리빌드 안 함 → 실제 아이콘 렌더는 TASK-F3N**. Button 검증 시 barrel import는 svg 로드하므로 직접 import + `import type`로 회피. (3) 다크모드 적용 전략·커스텀 폰트는 추후. 브랜치 `task/F3-ui`.

## 2026-08-18 · Claude · #TASK-F2 디자인 토큰 패키지 완료
- **무엇**: `packages/tokens` 생성. 3층 토큰(primitives→semantic→preset), Cobalt #2563EB 프라이머리, light/dark semantic, 타이포·radius, NativeWind tailwind-preset. 값=CJS(.js), 타입=index.d.ts.
- **왜**: 디자인 시스템의 단일 토큰 소스. F3(공유 UI)와 앱이 소비.
- **설계**: CJS 채택 이유 = tailwind preset이 JS require 필수 + 빌드 단계 없이 tailwind/앱/Skia 모두 소비. 컴포넌트는 primitive 직접 사용 금지(semantic만).
- **파일**: `packages/tokens/{primitives,semantic,typography,index,tailwind-preset}.js`, `index.d.ts`, `package.json`(exports: `.`, `./tailwind-preset`), `tsconfig.json`, `README.md`
- **게이트**: 토큰 값 node 검증(cobalt600=#2563EB 등) + preset 유효 + tokens tsconfig 타입 클린 + 앱 게이트 ALL PASS(무변경).
- **다음/주의**: 앱이 아직 tokens를 dep로 선언 안 함 → 앱에서 import는 F3에서(`workspace:*` dep + tailwind.config presets 배선). 다크모드 적용 전략(`dark:` variant vs CSS 변수)·커스텀 폰트 로딩도 F3.

## 2026-08-18 · Claude · #TASK-F1N 네이티브 리빌드 검증 완료 (iOS)
- **무엇**: 모노레포 이동 후 iOS 네이티브 빌드·실행 end-to-end 검증. `pod install`(UTF-8 로케일 필요) → 100 pods, xcodebuild 성공(0 errors, 2119 warnings=jsi umbrella 정상 노이즈) → 시뮬레이터(iPhone 17 Pro) 실행 → Metro 번들(1263 모듈) → **Skia 셰이더 렌더링 확인**.
- **왜**: 파일 이동이 네이티브 빌드/경로 해석을 깨지 않았는지 실증(F1의 분리 검증).
- **파일**: `apps/mobile/ios/Podfile.lock`(pod install 재생성), 문서 상태 갱신.
- **게이트**: 네이티브 빌드 SUCCEEDED + 앱 실제 실행·렌더 확인.
- **다음/주의**: (1) `pod install`은 **`LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8`** 필요(비대화형 셸 인코딩 에러 회피). (2) pod·네이티브 컴파일 모두 **호이스팅 루트 `node_modules/.pnpm`에서 정상 해석** — 모노레포 네이티브 리스크 해소. (3) 이 환경은 빌드를 ~10% CPU로 스로틀 → 첫 빌드 wall-clock 매우 김(build-time 664s). (4) **Android(Gradle)는 미검증** — 필요 시 별도. (5) Metro 개발서버 백그라운드 실행 중.

## 2026-08-18 · Claude · #TASK-F1 모노레포 재구성 완료
- **무엇**: Expo 앱을 `apps/mobile`로 이동, pnpm workspace+Turborepo 모노레포 착지. `packages/config`(공유 tsconfig base) 생성, `apps/{api,worker}`·`packages/{contracts,tokens,ui}`는 자리(.gitkeep)만. `.npmrc node-linker=hoisted`, `apps/mobile/metro.config.js`(watchFolders+nodeModulesPaths), 루트 `package.json`(turbo 스크립트)·`turbo.json` 추가. `checks.sh`를 `--filter @clause-lens/mobile` 타겟으로 갱신.
- **왜**: 백엔드+프론트 계약 공유 대비 발판(TASK-F2·F3의 선행).
- **파일**: `apps/mobile/**`(이동), `package.json`(루트 신규), `turbo.json`, `.npmrc`, `pnpm-workspace.yaml`, `packages/config/*`, `apps/mobile/{metro.config.js,tsconfig.json,package.json}`, `agents/harness/evals/checks.sh`
- **게이트**: ✅ ALL PASS — Typecheck(mobile) + expo-doctor 21/21. 추가로 Metro iOS 번들(1721 모듈, 루트 node_modules 해석) 성공.
- **다음/주의**: (1) `ios/`·`android/`는 gitignore된 생성물이라 `git mv` 아닌 `mv`로 이동, 미추적. (2) tsconfig 함정: `expo/tsconfig.base`는 `apps/mobile/node_modules`에만 있어 `packages/config`에서 상속 불가 → **app이 expo base를 직접 상속**(배열 extends), config는 범용 옵션만. (3) **네이티브 리빌드(pod/gradle)는 미검증** → TASK-F1N으로 분리(B). 커밋 안 함(사용자 승인 대기). 브랜치 `task/F1-monorepo`.

## 2026-08-18 · Claude · 결정: 모노레포 구조·오케스트레이터 확정
- **무엇**: 백엔드(NestJS)+Worker가 같은 레포에 들어옴이 확정 → 모노레포 구조·오케스트레이터 확정. `apps/{mobile,api,worker}` + `packages/{contracts,tokens,ui,config}`, 오케스트레이터 = **Turborepo+pnpm**.
- **왜**: 모노레포 근거는 **백엔드+프론트 계약 공유 하나**(다중 앱 아님 — 제품 앱은 mobile 하나). Nx는 후보였으나 배포 단위 3개+패키지 소수 규모엔 과함 → 이 규모의 현업 표준은 Turborepo. NestJS는 자체 CLI로 Turborepo에서 문제없음. 경계 강제는 contracts 순수 유지 + eslint-plugin-boundaries.
- **계약**: `packages/contracts` = zod 스키마(서버 검증 + 앱 타입 단일 소스). zod vs OpenAPI 코드젠은 서버 착수 시 확정.
- **정정**: 앞서 채팅에서 Nx를 "다중 앱" 근거로 권했으나 그건 오류(제품 앱 하나). 사용자가 균열 지적 → Turborepo로 정정(원래 자리).
- **파일**: `agents/context/architecture.md`(§디자인 시스템 & 모노레포 확장), `agents/orchestration/TASKS.md`(F1~F3 구조 반영)
- **게이트**: 문서만.
- **다음/주의**: F1은 구조·자리만 + mobile 실제 이동. api/worker/contracts는 서버 착수 시. "app"은 제품 기준 하나임을 혼동 말 것.

## 2026-08-18 · Claude · 결정: 디자인 시스템 스택 + 모노레포
- **무엇**: 프론트 디자인 시스템/모노레포 스택 확정. NativeWind + react-native-reusables + lucide-react-native, pnpm+Turborepo 모노레포, 3층 토큰(Cobalt #2563EB).
- **왜**: 사용자 기준 = "요즘 현업 최다 + 유용". NativeWind가 신규 Expo 앱 사실상 기본값(문서·커뮤니티 최다=마찰 최소), reusables가 그 위에 얹혀 컴포넌트 소유, lucide 모던 아이콘. 이 셋이 서로 붙게 설계됨.
- **검토한 대안**: Tamagui(무거움→기각), Restyle/unistyles(타입이지만 reusables 비호환, 사용자 타입 선호 있었으나 "현업 최다" 우선순위로 NativeWind 채택). Style Dictionary/Figma 자동화·유니버설=멀티플랫폼 트리거 오면.
- **파일**: `agents/context/architecture.md`(§디자인 시스템 & 모노레포), `agents/orchestration/TASKS.md`(기반 Phase 0: TASK-F1~F3, TASK-001 depends=TASK-F3)
- **게이트**: 문서만.
- **다음/주의**: TASK-001 착수 전 TASK-F1→F2→F3 선행. Metro 모노레포 설정(watchFolders·심볼릭 링크)은 Expo 모노레포 대표 함정이니 TASK-F1에서 반드시 처리. 스타일은 클래스 문자열이지만 토큰 config는 타입 + IntelliSense 자동완성으로 보완.

## 2026-08-17 22:55 · Codex · #OPS-ISSUE-STYLE-RULES
- **무엇**: GitHub 이슈 초안 정리 지침에 명사형 종결 문체 규칙과 `커밋메시지(한글)` 동반 출력 규칙을 추가.
- **왜**: 이슈 초안과 커밋 메시지 문체를 더 일관되게 유지하고, 사용자가 바로 복붙해 쓸 수 있는 형태로 맞추기 위해.
- **파일**: `agents/harness/github-issue-templates.md`
- **게이트**: ✅ PASS (`bash agents/harness/evals/checks.sh`)
- **다음/주의**: feature 요청이라도 실제 diff가 fix/refactor 성격이면 그 점을 한 줄로 명시하되, 본문 문체는 계속 명사형으로 유지.

## 2026-08-17 22:48 · Codex · #OPS-ISSUE-DRAFT-RULES
- **무엇**: 사용자가 `feat/refactor/fix/style/docs/deploy 템플릿으로 정리해줘`라고 요청했을 때, 변경된 코드 기준으로 GitHub 이슈 초안을 작성하는 운영 지침서를 추가.
- **왜**: 혼자 작업할 때 diff를 다시 읽어 이슈 문장을 수동 작성하는 비용을 줄이고, 템플릿 출력 형식을 일관되게 유지하기 위해.
- **파일**: `agents/harness/github-issue-templates.md`, `agents/harness/README.md`, `AGENTS.md`
- **게이트**: ✅ PASS (`bash agents/harness/evals/checks.sh`)
- **다음/주의**: 템플릿 요청이 실제 diff 성격과 달라도 사용자가 지정한 종류를 우선하되, 어긋남은 한 줄로 명시한다.

## 2026-08-17 22:40 · Codex · #OPS-ISSUE-TEMPLATES
- **무엇**: GitHub 저장소용 이슈 템플릿 6종(`feature`, `refactor`, `fix`, `style`, `docs`, `deploy`)과 기본 설정 파일을 추가.
- **왜**: 혼자 작업하더라도 이슈 입력 형식을 고정해 PR/작업 단위를 분류하고 기록 품질을 올리기 위해.
- **파일**: `.github/ISSUE_TEMPLATE/config.yml`, `.github/ISSUE_TEMPLATE/*.yml`
- **게이트**: ✅ PASS (`bash agents/harness/evals/checks.sh`)
- **다음/주의**: 라벨은 GitHub 저장소에 미리 만들어두면 템플릿의 `labels` 값이 바로 적용된다.

## 2026-08-17 · Claude · 결정: BFF 미채택(트리거 재검토)
- **무엇**: 앱↔NestJS 사이 별도 BFF 계층을 두지 않기로 결정. 재검토 트리거 + 3층 캐싱 정책을 architecture.md에 기록, SDD 템플릿에 체크포인트 추가.
- **왜**: 요청 수·비용 걱정은 BFF로 안 풀림(요청은 기기에서 나감, BFF는 원본 부하만 감소). 앱 복귀는 메모리 캐시(TanStack Query)로 공짜, 콜드스타트는 persist, 서버부하는 NestJS 내부 캐시로. NestJS가 이미 BFF 역할. 데이터가 사적·개인별·미리계산이라 서버 공유 캐시 효율도 낮음.
- **정책**: 기본값 "안 만듦". 새 기능/API 연동 시 트리거 3개(다른 클라이언트/다중 서비스 조합/계약 분기) 검토, YES라도 NestJS 엔드포인트 우선, 그래도 안 되면 별도 서비스.
- **파일**: `agents/context/architecture.md`(§BFF는 두지 않는다), `agents/intent/templates/sdd.md`(§4 BFF 트리거 체크)
- **게이트**: 문서만 변경.
- **다음/주의**: 클라 데이터 계층은 TanStack Query(서버 캐시·staleTime·persist) + Zustand(Draft)로 확정 방향. entitlement는 서버 최종 기준 유지.

---

## 2026-08-17 · Claude · 도메인·기능 가이드 통합
- **무엇**: 사용자 제작 가이드 16개를 아키텍처에 통합. 도메인 6 + domain-map → `context/`(flat), 기능 6 → `intent/features/`. INSTALL.md·중복 README 2개는 폐기(알맹이만 흡수).
- **왜**: 추상 아키텍처와 작업 스펙 사이의 "도메인 모델 + 기능 정의" 중간층 공백을 채움.
- **배치 결정(논쟁으로 확정)**: 계층 = 동사 하나. **feature=정의한다→Intent**(Harness는 기능-불문 기계장치라 per-feature 파일 불가), **domain=안다→Context**. Intent가 배제하는 건 엔지니어링 how이지 행동 how가 아님 → PRD 템플릿 문구 정정.
- **파일**: `AGENTS.md`, `agents/README.md`(동사 판별표+배치원칙), `agents/context/*`(도메인 6+domain-map, README·architecture 링크), `agents/intent/README.md`(features 인덱스), `agents/intent/features/*`(6), `agents/intent/templates/prd.md`, `agents/intent/specs/0001`(feature 참조), `agents/harness/loop.md`(충돌 우선순위+완료조건), `agents/harness/guardrails.md`(민감정보 로그 금지), `agents/orchestration/TASKS.md`(스펙 공백→feature 연결, TASK-007 추가)
- **게이트**: 문서만 변경, 앱 코드 무변경 → typecheck 영향 없음(직전 PASS 유지).
- **다음/주의**: context는 flat 유지(도메인 서브디렉터리 만들지 말 것, domain-map이 유일 인덱스). 기능 구현 착수 전 `intent/features/<기능>` → `context/domain-map` → 관련 도메인 문서 순서로 읽을 것.

---

## 2026-08-17 · Claude · 게이트 최초 PASS
- **무엇**: 완료 게이트(`checks.sh`)를 최초로 초록으로 만듦. Typecheck + expo-doctor 모두 PASS.
- **왜**: 게이트가 완료 판정 기준이므로 실제로 통과 가능한 상태여야 함.
- **파일**: `package.json`/lock(@types/react 추가, expo-constants·expo-router 패치 정렬), `components/iridescence.tsx`(셰이더 null 타입 버그 수정), `agents/harness/evals/checks.sh`(expo-doctor는 `pnpm dlx`로 호출)
- **게이트**: ✅ PASS (Typecheck 21/21, expo-doctor 21/21)
- **다음/주의**: `Skia.RuntimeEffect.Make`는 `SkRuntimeEffect | null` 반환 → 이 tsc(6.0.3)는 module-const narrowing이 클로저로 전파 안 됨. 명시적 타입 바인딩(`const source: SkRuntimeEffect = compiledShader`)으로 처리. 유사 셰이더 코드에서 동일 패턴 사용할 것. `pnpm-workspace.yaml`에 `minimumReleaseAgeExclude` 항목이 자동 추가됨(expo install 부작용).

---

## 2026-08-17 · Claude · 아키텍처 스캐폴드
- **무엇**: 에이전틱 엔지니어링 아키텍처(Intent/Context/Harness/Orchestration + Verification 직교축)를 `AGENTS.md` + `agents/` 트리로 구축.
- **왜**: Claude와 Codex 두 AI가 동일한 규칙·단일 진실 소스로 협업하기 위함.
- **파일**: `AGENTS.md`, `agents/**` (README·intent·context·harness·orchestration·evals/checks.sh·JOURNAL)
- **게이트**: 문서 스캐폴드라 앱 코드 변경 없음. `checks.sh`는 실행 가능 상태로 제공.
- **다음/주의**: 두 AI 모두 작업 시작 전 `AGENTS.md → agents/README.md`를 읽고, `TASKS.md`에서 태스크를 CLAIM할 것. 첫 실제 작업 후보는 TASK-001(스펙 0001 존재).
