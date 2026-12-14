# Food Supply Matching System

식품 OEM/ODM 의뢰자(Buyer)와 제조 공급자(Supplier)를 연결하고, 관리자가 업체 검수와 리뷰 모더레이션을 처리하는 B2B 매칭 플랫폼 MVP입니다.

## 프로젝트 목적과 개발 방식

실무에서 써 보지 않은 스택(Kotlin, Spring WebFlux, R2DBC, React)으로 스펙 주도 개발이 어느 수준까지 작동하는지 검증하기 위해 만들었습니다.

- 사람은 요구사항, API 명세(`.sisyphus/drafts/api-spec.md`), 아키텍처 문서(`ARCHITECTURE.ko.md`), 단계별 계획서(`.sisyphus/plans/`)를 먼저 작성하고, 구현 결과의 계약 일치 여부와 도메인 규칙, 테스트 통과를 검토해 커밋했습니다.
- AI 코딩 에이전트(Claude Code, OpenCode)는 스펙과 계획서에 따라 백엔드와 프론트엔드 코드, 테스트 초안을 구현하는 역할을 맡았습니다.
- 작업 중 드러난 반복 결함과 원칙 위반은 `docs/REFACTORING-GUIDELINES.ko.md`에 사례로 기록해 이후 단계의 기준으로 삼았습니다.

## 주요 기능

- **의뢰자**: 회원가입과 사업자 정보 등록, 공급자 탐색(카테고리, 지역, OEM/ODM 필터), 공개 및 지정 의뢰 작성과 상태 관리, 견적 비교와 선택, 거래 완료 후 공급자 리뷰 작성
- **공급자**: 공급자 프로필과 검수 서류 제출, 관리자 승인 후 공개 노출, 의뢰 피드 조회, 견적 제출과 수정 및 철회
- **실시간 메시지와 알림**: 견적 기반 1:1 메시지 스레드, 첨부파일 송수신, 양측 상호 승인 시 연락처 공개, SSE 기반 스레드 실시간 채팅과 사용자별 글로벌 알림 스트림
- **관리자**: 공급자 검수 대기열(승인, 보류, 반려와 이력 기록), 부적절 리뷰 숨김 및 복원, 공지사항 작성과 발행 및 첨부 관리, 대시보드 통계 요약
- **보안**: access와 refresh 토큰 기반 JWT 인증, 로그아웃 시 refresh 토큰을 Redis에 폐기 등록해 재사용 차단, 메모리 기반 로그인 시도 제한(초과 시 429), DB 트리거로 감사 로그의 수정과 삭제 거부, 로컬 설정 파일 분리(`.example`만 커밋)

## 기술 스택

| 영역 | 기술 |
|---|---|
| Backend | Kotlin 2.2.21, Spring Boot 4.0.2, Java 21, Spring WebFlux, Spring Security, R2DBC, Reactor(Mono, Flux), Gradle 멀티모듈 |
| Frontend | React 18, TypeScript 5, Vite 5, TanStack Query 5, Zustand 5, React Router 6, Tailwind CSS 3, i18next, Yarn 4.5 워크스페이스 |
| Database / Cache | MariaDB 11.4 (R2DBC 단일 저장소), Redis Reactive |
| Test / Docs | JUnit, StepVerifier, Vitest 3, Playwright 1.59, springdoc OpenAPI |

## 아키텍처와 주요 결정 기록

백엔드는 고객용 `api-server`(8080), 관리자용 `admin-server`(8081), 공통 `shared-core`, 도메인 모듈 7개(`command-domain-{user,supplier,request,quote,thread,notice,review}`)로 나뉜 Gradle 멀티모듈입니다. 프론트엔드는 `main-site`(5173), `admin-site`(5174) 두 앱과 공용 패키지 4개(`config`, `types`, `ui`, `utils`)로 구성된 Yarn 워크스페이스입니다.

### 결정 1. MongoDB 기반 CQRS 롤백 후 MariaDB R2DBC 단일 저장소로 전환

초기에는 쓰기를 MariaDB, 조회를 MongoDB로 나눈 CQRS로 설계했으나 실제 조회가 단순 CRUD와 소규모 조인, 집계 수준이라 읽기 뷰 갱신 누락과 시드(`listed`)와 코드 기준값(`visible`) 불일치가 반복됐습니다. 그래서 9단계(Stage 1~9)로 나눠 MongoDB와 `query-model-*`, `projection` 모듈 8개를 제거하고 MariaDB R2DBC 단일 저장소로 전환했습니다. 단계마다 기존 응답 형태를 유지해 프론트엔드는 고치지 않았고, 전환 중에 시드와 코드의 기준값 불일치도 바로잡았습니다. 상세는 [CQRS 롤백 계획서](.sisyphus/plans/phase3-subplans/phase3-task-A-cqrs-rollback.md)와 [리팩토링 지침서 8절 사례 10](docs/REFACTORING-GUIDELINES.ko.md)에 있습니다.

### 결정 2. 실시간 채팅과 알림에 WebSocket 대신 SSE 채택

스레드 화면의 주기적 폴링을 없애기 위해 WebSocket, STOMP, RSocket, SSE를 비교했습니다. 텍스트 채팅은 전송(POST)과 수신(단방향 스트림)으로 나뉘고 WebFlux가 `Flux<ServerSentEvent>`를 기본 지원해 SSE를 택했습니다. 단일 인스턴스 기준 인메모리 `Sinks.Many` 구현을 인터페이스로 추상화해 다중 인스턴스 시 Redis Pub/Sub으로 바꿀 여지를 두었고, 다른 화면에서도 새 메시지를 받도록 사용자별 글로벌 알림 SSE(`/api/notifications/stream`)를 추가했습니다.

### 결정 3. API 명세 우선과 계약 검증 순서 고정

리뷰 기능 추가 때 도메인 코드를 먼저 작성했다가 외부 필드명과 페이지네이션 규약이 명세와 어긋난 일을 겪었습니다. 이후부터는 API 명세(`.sisyphus/drafts/api-spec.md`) 작성과 검토를 마친 뒤 백엔드와 프론트엔드를 구현하는 순서로 고정했습니다.

## 검증과 테스트

- **백엔드**: JUnit과 StepVerifier로 도메인 규칙, 보안 필터, 애플리케이션 서비스를 검증합니다.
- **프론트엔드**: Yarn 워크스페이스 단위로 Vitest 단위 테스트와 TypeScript 타입 체크(`tsc --noEmit`)를 실행합니다.
- **브라우저 E2E**: `frontend/apps/main-site/e2e/`의 Playwright 테스트로 인증, 공개 화면, 로그인 탐색, SSE 실시간 채팅, 알림 스트림, 관리자 스모크를 검증합니다.
- **CI**: `.github/workflows/`에 백엔드와 프론트엔드 워크플로가 분리 구성되어 있습니다.

```bash
# 백엔드 테스트
cd backend && ./gradlew test

# 프론트엔드 타입 체크, 단위 테스트, 빌드, E2E
cd frontend
yarn type-check
yarn test
yarn build
yarn e2e
```

## 로컬 실행 요약

자세한 실행 절차와 자주 막히는 지점은 [LOCAL-RUN-GUIDE.ko.md](LOCAL-RUN-GUIDE.ko.md)에 있습니다.

```bash
# 1. 로컬 설정 파일 생성
cp backend/api-server/src/main/resources/application-local.yml.example backend/api-server/src/main/resources/application-local.yml
cp backend/admin-server/src/main/resources/application-local.yml.example backend/admin-server/src/main/resources/application-local.yml
cp frontend/.env.example frontend/.env.local

# 2. MariaDB와 Redis 컨테이너 기동 및 스키마/시드 적용
cd backend
docker volume create backend_mariadb-data >/dev/null
docker compose -f compose.local.mariadb.yml up -d
./scripts/local/init-mariadb.sh
./scripts/local/seed-mariadb.sh

# 3. 백엔드 서버 기동 (각각 별도 터미널)
./gradlew :api-server:bootRun --args='--spring.profiles.active=local'   # :8080
./gradlew :admin-server:bootRun --args='--spring.profiles.active=local' # :8081

# 4. 프론트엔드 기동 (각각 별도 터미널)
cd ../frontend
corepack enable && yarn install
yarn dev:main-site   # :5173
yarn dev:admin-site  # :5174
```

- Swagger UI: `http://localhost:8080/swagger-ui.html` (API), `http://localhost:8081/swagger-ui.html` (Admin)

## 한계

- SSE 스트림과 로그인 시도 제한이 인메모리 구현이라 서버 한 대를 전제로 합니다.
- 운영 배포 환경은 없고 로컬 실행 기준입니다.
- 일부 하위 문서(`backend/README.md`, `docs/TEST-GUIDE.md`, `ARCHITECTURE.ko.md`의 인증 항목과 실행 절)에는 CQRS 롤백과 보안 보강 이전 내용이 남아 있습니다.

## 주요 문서

| 문서 | 내용 |
|---|---|
| [ARCHITECTURE.ko.md](ARCHITECTURE.ko.md) | 모듈 구조, 런타임 흐름, DB 스키마, API 목록, 유저 저니, ADR 요약 |
| [LOCAL-RUN-GUIDE.ko.md](LOCAL-RUN-GUIDE.ko.md) | 로컬 DB, 백엔드, 프론트엔드 실행과 트러블슈팅 |
| [docs/REFACTORING-GUIDELINES.ko.md](docs/REFACTORING-GUIDELINES.ko.md) | 코드 품질 기준과 실제 리팩토링 사례 10건 (CQRS 롤백 포함) |
| [.sisyphus/plans/phase3-subplans/phase3-task-A-cqrs-rollback.md](.sisyphus/plans/phase3-subplans/phase3-task-A-cqrs-rollback.md) | CQRS 롤백 9단계 계획서와 진행 기록 |
| [.sisyphus/plans/phase3-subplans/phase3-task-B-sse-chat.md](.sisyphus/plans/phase3-subplans/phase3-task-B-sse-chat.md) | SSE 실시간 채팅 설계와 대안 비교 |
| [.sisyphus/plans/phase1-execution-plan.md](.sisyphus/plans/phase1-execution-plan.md), [.sisyphus/plans/phase2-execution-plan.ko.md](.sisyphus/plans/phase2-execution-plan.ko.md) | Phase 1, Phase 2 실행 계획과 검증 규칙 |
