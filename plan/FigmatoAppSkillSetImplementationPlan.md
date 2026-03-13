                                                                                                                         │
│ Figma-to-App: Custom Agents + Skills Implementation Plan                                                                │
│                                                                                                                         │
│ 개요                                                                                                                    │
│                                                                                                                         │
│ Figma 디자인에서 시작하여 완전한 풀스택 애플리케이션(Next.js + FastAPI)을 구현하는 도메인 전문가 Agent와 워크플로우     │
│ Skill 세트를 개발합니다.                                                                                                │
│                                                                                                                         │
│ 핵심 원칙: Gated Waterfall - 각 단계마다 검증 게이트를 두어 조기에 문제를 발견하고 품질을 보장합니다.                   │
│                                                                                                                         │
│ 아키텍처:                                                                                                               │
│ - 6개 커스텀 Agent: 도메인 전문 지식 내장 (Figma 분석, DDD 아키텍처 등)                                                 │
│ - 6개 Skill: 워크플로우 orchestration (Agent 호출 + 검증)                                                               │
│ - 역할 분리: Agent = 전문성, Skill = 워크플로우                                                                         │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 기술 스택                                                                                                               │
│                                                                                                                         │
│ 고정 스택                                                                                                               │
│                                                                                                                         │
│ - 프론트엔드: Next.js 14+ (App Router), shadcn/ui, Tailwind CSS                                                         │
│ - 백엔드: FastAPI                                                                                                       │
│ - 언어: TypeScript (strict mode) for frontend, Python for backend                                                       │
│ - 배포: Docker Compose                                                                                                  │
│                                                                                                                         │
│ 자율 설계 스택 (Architect가 선택, 사용자 명시 우선)                                                                     │
│                                                                                                                         │
│ - 데이터베이스: PostgreSQL, MongoDB, MySQL 등                                                                           │
│ - 캐싱: Redis, Memcached 등                                                                                             │
│ - 메시지 큐: RabbitMQ, Kafka 등 (필요 시)                                                                               │
│ - ORM: Prisma (frontend), SQLAlchemy (backend) 등                                                                       │
│                                                                                                                         │
│ 도구                                                                                                                    │
│                                                                                                                         │
│ - 도메인 지식: 대화형 질의응답                                                                                         │
│ - 태스크 관리: Shrimp Task Manager MCP                                                                                  │
│ - QA: Agent Browser MCP                                                                                                 │
│                                                                                                                         │
│ 참고: 사용자가 skill 실행 시 특정 기술을 명시하면 (예: "use PostgreSQL and Redis") 해당 기술을 우선 사용합니다.         │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 프로젝트 구조 (모노레포)                                                                                                │
│                                                                                                                         │
│ project/                                                                                                                │
│ ├── docs/                          # 통합 문서                                                                          │
│ │   ├── requirements/                                                                                                   │
│ │   │   ├── PRD.md                                                                                                      │
│ │   │   └── USER_SCENARIOS.md                                                                                           │
│ │   ├── design/                                                                                                         │
│ │   │   ├── ARCHITECTURE.md                                                                                             │
│ │   │   ├── COMPONENT_MAPPING.md                                                                                        │
│ │   │   └── DESIGN_SYSTEM.md                                                                                            │
│ │   ├── implementation/                                                                                                 │
│ │   │   ├── PLAN.md                                                                                                     │
│ │   │   └── CHECKLIST.md                                                                                                │
│ │   └── qa/                                                                                                             │
│ │       ├── TEST_SCENARIOS.md                                                                                           │
│ │       └── DEPLOYMENT.md                                                                                               │
│ │                                                                                                                       │
│ ├── frontend/                      # Next.js + Tailwind + shadcn/ui                                                     │
│ │   ├── src/                                                                                                            │
│ │   │   ├── app/                  # Next.js App Router                                                                  │
│ │   │   ├── components/           # shadcn/ui 컴포넌트                                                                  │
│ │   │   └── lib/                  # 유틸리티                                                                            │
│ │   ├── public/                                                                                                         │
│ │   ├── package.json                                                                                                    │
│ │   ├── tsconfig.json                                                                                                   │
│ │   └── Dockerfile                                                                                                      │
│ │                                                                                                                       │
│ ├── backend/                       # FastAPI                                                                            │
│ │   ├── app/                                                                                                            │
│ │   │   ├── api/                  # API 엔드포인트                                                                      │
│ │   │   ├── core/                 # 설정, 보안                                                                          │
│ │   │   ├── domain/               # DDD - 도메인 모델                                                                   │
│ │   │   ├── infrastructure/       # DB, 외부 서비스                                                                     │
│ │   │   └── main.py                                                                                                     │
│ │   ├── tests/                                                                                                          │
│ │   ├── requirements.txt                                                                                                │
│ │   └── Dockerfile                                                                                                      │
│ │                                                                                                                       │
│ ├── shared/                        # 공유 리소스                                                                        │
│ │   ├── types/                    # API 스키마 (TypeScript)                                                             │
│ │   └── contracts/                # API 계약 정의                                                                       │
│ │                                                                                                                       │
│ ├── docker-compose.yml             # 통합 배포                                                                          │
│ ├── .gitignore                                                                                                          │
│ └── README.md                                                                                                           │
│                                                                                                                         │
│ 모노레포 선택 이유:                                                                                                     │
│ - Figma → App 워크플로우와 자연스럽게 일치 (하나의 PRD, 통합 아키텍처)                                                  │
│ - 타입 공유로 API 안전성 극대화 (shared/types)                                                                          │
│ - Shrimp 하나로 전체 프로젝트 추적                                                                                      │
│ - Docker Compose 단순화                                                                                                 │
│ - 문서 일관성 (docs/ 하나에 모든 문서)                                                                                  │
│ - 병렬 구현 효율성 (frontend/, backend/ 명확히 분리)                                                                    │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 문서 구조 (상세)                                                                                                        │
│                                                                                                                         │
│ docs/ 디렉토리는 프로젝트 루트에 위치하며 다음 구조를 따릅니다:                                                         │
│                                                                                                                         │
│ - requirements/ - 제품 요구사항                                                                                         │
│   - PRD.md - 제품 요구사항 정의 (프론트엔드 + 백엔드)                                                                   │
│   - USER_SCENARIOS.md - 유저 시나리오 및 분기 처리                                                                      │
│ - design/ - 설계                                                                                                        │
│   - ARCHITECTURE.md - DDD 기반 통합 아키텍처 (프론트엔드 + 백엔드)                                                      │
│   - COMPONENT_MAPPING.md - Figma → shadcn/ui 매핑                                                                       │
│   - DESIGN_SYSTEM.md - 색상, 레이아웃, 타이포그래피                                                                     │
│ - implementation/ - 구현 계획                                                                                           │
│   - PLAN.md - 구현 계획 (순서, 의존관계, 프론트/백 모두)                                                                │
│   - CHECKLIST.md - 검증 체크리스트                                                                                      │
│ - qa/ - 품질 보증                                                                                                       │
│   - TEST_SCENARIOS.md - 테스트 시나리오                                                                                 │
│   - DEPLOYMENT.md - Docker 및 배포 가이드                                                                               │
│                                                                                                                         │
│ ---                                                                                                                     │
│ Shrimp Task Manager MCP 통합                                                                                            │
│                                                                                                                         │
│ Shrimp Task Manager MCP를 사용하여 전체 워크플로우를 체계적으로 관리합니다.                                             │
│                                                                                                                         │
│ 프로젝트 구조                                                                                                           │
│                                                                                                                         │
│ Shrimp Project: Figma-to-App                                                                                            │
│ ├── Stage 1: Figma Import                                                                                               │
│ │   ├── Task: Analyze Figma components                                                                                  │
│ │   ├── Task: Map to shadcn/ui                                                                                          │
│ │   └── Task: Extract design tokens                                                                                     │
│ ├── Stage 2: PRD Generation                                                                                             │
│ │   ├── Task: Extract requirements from Figma                                                                           │
│ │   ├── Task: Domain knowledge Q&A                                                                                      │
│ │   ├── Task: Write user scenarios                                                                                      │
│ │   └── Task: PRD validation by Architect                                                                               │
│ ├── Stage 3: Architecture Design                                                                                        │
│ │   ├── Task: DDD domain modeling                                                                                       │
│ │   ├── Task: Define bounded contexts                                                                                   │
│ │   ├── Task: Create implementation plan                                                                                │
│ │   └── Task: Design review                                                                                             │
│ ├── Stage 4: Implementation                                                                                             │
│ │   ├── Task: Setup Next.js project                                                                                     │
│ │   ├── Task: Configure Tailwind + shadcn/ui                                                                            │
│ │   ├── Module A: Header (병렬 가능)                                                                                    │
│ │   ├── Module B: Auth Flow (병렬 가능)                                                                                 │
│ │   ├── Module C: Dashboard (의존: A, B)                                                                                │
│ │   └── ... (PLAN.md에서 자동 생성)                                                                                     │
│ ├── Stage 5: QA                                                                                                         │
│ │   ├── Task: Write E2E tests                                                                                           │
│ │   ├── Task: Browser testing (Agent Browser MCP)                                                                       │
│ │   ├── Task: PRD checklist validation                                                                                  │
│ │   └── Task: Code review                                                                                               │
│ └── Stage 6: Deployment                                                                                                 │
│     ├── Task: Write Dockerfile                                                                                          │
│     ├── Task: Write docker-compose.yml                                                                                  │
│     └── Task: Deployment verification                                                                                   │
│                                                                                                                         │
│ 통합 방식                                                                                                               │
│                                                                                                                         │
│ 1. 전체 워크플로우 추적                                                                                                 │
│   - 각 Skill 시작 시 해당 Stage를 Shrimp에 생성                                                                         │
│   - 진행 상황 실시간 업데이트                                                                                           │
│ 2. 구현 태스크 분해                                                                                                     │
│   - IMPLEMENTATION_PLAN.md 파싱                                                                                         │
│   - 각 모듈을 Shrimp 태스크로 자동 등록                                                                                 │
│   - 의존관계 명시 (blockedBy, blocks)                                                                                   │
│ 3. 병렬 구현 조율                                                                                                       │
│   - 의존관계 없는 모듈은 병렬 실행 가능으로 표시                                                                        │
│   - 여러 agent가 동시에 작업할 수 있도록 태스크 분배                                                                    │
│   - 완료된 태스크는 자동으로 상태 업데이트                                                                              │
│ 4. 체크리스트 연동                                                                                                      │
│   - CHECKLIST.md의 각 항목을 Shrimp 태스크로 변환                                                                       │
│   - 검증 완료 시 자동 체크                                                                                              │
│   - 미완료 항목 추적                                                                                                    │
│                                                                                                                         │
│ Shrimp 사용 시점                                                                                                        │
│ ┌──────────────────────┬───────────────────────────────────────────────────────────┐                                    │
│ │        Skill         │                        Shrimp 활용                        │                                    │
│ ├──────────────────────┼───────────────────────────────────────────────────────────┤                                    │
│ │ /figma-import        │ Stage 생성, 분석 태스크 추적                              │                                    │
│ ├──────────────────────┼───────────────────────────────────────────────────────────┤                                    │
│ │ /prd-generate        │ 질의응답 진행 상황, PRD 섹션별 완성도 추적                │                                    │
│ ├──────────────────────┼───────────────────────────────────────────────────────────┤                                    │
│ │ /architecture-design │ DDD 모델링 단계, 설계 리뷰 체크리스트                     │                                    │
│ ├──────────────────────┼───────────────────────────────────────────────────────────┤                                    │
│ │ /implement           │ 핵심 활용 - 모듈별 태스크 분해, 병렬 실행, 진행 상황 추적 │                                    │
│ ├──────────────────────┼───────────────────────────────────────────────────────────┤                                    │
│ │ /qa-verify           │ 테스트 시나리오별 검증 상태, PRD 요구사항 체크            │                                    │
│ ├──────────────────────┼───────────────────────────────────────────────────────────┤                                    │
│ │ /deploy-setup        │ 배포 준비 체크리스트                                      │                                    │
│ └──────────────────────┴───────────────────────────────────────────────────────────┘                                    │
│ ---                                                                                                                     │
│ Agents 구조 (도메인 전문가)                                                                                             │
│                                                                                                                         │
│ 파일 위치                                                                                                               │
│                                                                                                                         │
│ ~/.claude/agents/figma-to-app/                                                                                          │
│ ├── figma-analyzer.md              # Figma→shadcn/ui 변환 전문가                                                        │
│ ├── prd-specialist.md              # PRD 작성 전문가                                                                    │
│ ├── fullstack-ddd-architect.md     # Fullstack DDD 아키텍트                                                             │
│ ├── frontend-implementer.md        # Next.js + shadcn/ui 구현 전문가                                                    │
│ ├── backend-implementer.md         # FastAPI + DDD 구현 전문가                                                          │
│ └── qa-specialist.md               # QA 및 브라우저 테스팅 전문가                                                       │
│                                                                                                                         │
│ Agent 역할 및 전문성                                                                                                    │
│                                                                                                                         │
│ 1. figma-analyzer - Figma 분석 전문가                                                                                   │
│                                                                                                                         │
│ 역할: Figma 디자인을 분석하고 shadcn/ui 컴포넌트로 매핑                                                                 │
│                                                                                                                         │
│ 전문성:                                                                                                                 │
│ - Figma API 구조 및 컴포넌트 계층 이해                                                                                  │
│ - Figma Auto Layout → Tailwind Flexbox/Grid 변환                                                                        │
│ - shadcn/ui 컴포넌트 라이브러리 매핑 규칙                                                                               │
│ - 디자인 토큰 추출 (색상, 타이포그래피, 간격, 보더)                                                                     │
│ - 레이아웃 계층 구조 → React 컴포넌트 트리 변환                                                                         │
│                                                                                                                         │
│ 출력: COMPONENT_MAPPING.md, DESIGN_SYSTEM.md                                                                            │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 2. prd-specialist - PRD 작성 전문가                                                                                     │
│                                                                                                                         │
│ 역할: Figma 디자인에서 요구사항을 역공학하고 도메인 질의응답                                                            │
│                                                                                                                         │
│ 전문성:                                                                                                                 │
│ - UI 디자인 → 기능 요구사항 추론                                                                                        │
│ - 유저 시나리오 및 분기 처리 작성                                                                                       │
│ - 도메인 전문 지식 질문 기법                                                                                            │
│ - 비기능 요구사항 도출 (성능, 보안, 확장성)                                                                             │
│ - 요구사항 완전성 및 일관성 검증                                                                                        │
│                                                                                                                         │
│ 출력: PRD.md, USER_SCENARIOS.md                                                                                         │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 3. fullstack-ddd-architect - Fullstack DDD 아키텍트                                                                     │
│                                                                                                                         │
│ 역할: DDD 기반 통합 아키텍처 설계 및 기술 스택 결정                                                                     │
│                                                                                                                         │
│ 전문성:                                                                                                                 │
│ - Domain-Driven Design (Bounded Context, Aggregate, Entity, Value Object)                                               │
│ - Next.js App Router 아키텍처 패턴                                                                                      │
│ - FastAPI 레이어 구조 (API → Domain → Infrastructure)                                                                   │
│ - API 계약 설계 (shared/types/)                                                                                         │
│ - 기술 스택 선택 (DB, 캐싱, 메시지 큐 등)                                                                               │
│ - 의존관계 및 구현 순서 계획                                                                                            │
│                                                                                                                         │
│ 출력: ARCHITECTURE.md, PLAN.md, CHECKLIST.md, shared/types/                                                             │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 4. frontend-implementer - 프론트엔드 구현 전문가                                                                        │
│                                                                                                                         │
│ 역할: Next.js + shadcn/ui 컴포넌트 구현                                                                                 │
│                                                                                                                         │
│ 전문성:                                                                                                                 │
│ - React Server Components vs Client Components 선택                                                                     │
│ - Next.js App Router 라우팅 및 레이아웃                                                                                 │
│ - shadcn/ui 컴포넌트 사용법 및 커스터마이징                                                                             │
│ - Tailwind CSS 유틸리티 클래스                                                                                          │
│ - Figma 디자인 충실도 유지 (레이아웃, 색상, 간격)                                                                       │
│ - 프론트엔드 단위 테스트 (Jest, Testing Library)                                                                        │
│                                                                                                                         │
│ 출력: frontend/ 코드, 단위 테스트                                                                                       │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 5. backend-implementer - 백엔드 구현 전문가                                                                             │
│                                                                                                                         │
│ 역할: FastAPI + DDD 패턴 구현                                                                                           │
│                                                                                                                         │
│ 전문성:                                                                                                                 │
│ - FastAPI 라우터 및 의존성 주입                                                                                         │
│ - DDD 패턴 구현 (Aggregate, Repository, Domain Service)                                                                 │
│ - ORM (SQLAlchemy, Prisma 등)                                                                                           │
│ - API 엔드포인트 설계 및 검증                                                                                           │
│ - 백엔드 단위 테스트 (pytest)                                                                                           │
│ - Docker 설정                                                                                                           │
│                                                                                                                         │
│ 출력: backend/ 코드, 단위 테스트, Dockerfile                                                                            │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 6. qa-specialist - QA 전문가                                                                                            │
│                                                                                                                         │
│ 역할: E2E 테스트 및 Agent Browser MCP를 통한 실제 플로우 검증                                                           │
│                                                                                                                         │
│ 전문성:                                                                                                                 │
│ - E2E 테스트 시나리오 작성 (Playwright, Cypress)                                                                        │
│ - Agent Browser MCP 사용한 브라우저 자동화                                                                              │
│ - PRD 요구사항 체크리스트 검증                                                                                          │
│ - 회귀 테스트 및 버그 리포팅                                                                                            │
│ - 코드 리뷰 (테스트, 에러 처리, 로깅, 패턴)                                                                             │
│                                                                                                                         │
│ 출력: TEST_SCENARIOS.md, E2E 테스트 코드, QA 리포트                                                                     │
│                                                                                                                         │
│ ---                                                                                                                     │
│ Skills 구조 (워크플로우 Orchestration)                                                                                  │
│                                                                                                                         │
│ 1. /figma-import - Figma 분석 및 임포트                                                                                 │
│                                                                                                                         │
│ 목적: Figma 디자인을 분석하고 컴포넌트 매핑 정보를 추출합니다.                                                          │
│                                                                                                                         │
│ 입력: Figma URL                                                                                                         │
│                                                                                                                         │
│ 출력:                                                                                                                   │
│ - docs/design/COMPONENT_MAPPING.md                                                                                      │
│ - docs/design/DESIGN_SYSTEM.md                                                                                          │
│                                                                                                                         │
│ 실행 단계:                                                                                                              │
│ 1. Figma MCP로 디자인 구성 요소 읽기                                                                                    │
│ 2. 모든 컴포넌트, 레이아웃, 색상, 텍스트 분석                                                                           │
│ 3. shadcn/ui 컴포넌트로 매핑 계획 수립                                                                                  │
│ 4. 디자인 시스템 추출 (색상 팔레트, 타이포그래피, 간격)                                                                 │
│                                                                                                                         │
│ Agents 사용:                                                                                                            │
│ - figma-analyzer (커스텀) - Figma 분석 및 shadcn/ui 매핑 전문가                                                         │
│                                                                                                                         │
│ 검증 게이트 (GATE 1: Figma Analysis):                                                                                   │
│ - 모든 Figma 컴포넌트가 매핑됨                                                                                          │
│ - shadcn/ui 컴포넌트 매핑이 1:1 또는 명확히 정의됨                                                                      │
│ - 디자인 토큰이 추출됨 (색상, 폰트 등)                                                                                  │
│ - 사용자 승인                                                                                                           │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 2. /prd-generate - PRD 생성                                                                                             │
│                                                                                                                         │
│ 목적: Figma 디자인과 도메인 지식을 바탕으로 PRD를 생성합니다.                                                           │
│                                                                                                                         │
│ 입력:                                                                                                                   │
│ - docs/design/COMPONENT_MAPPING.md                                                                                      │
│ - 사용자와의 도메인 질의응답                                                                                            │
│                                                                                                                         │
│ 출력:                                                                                                                   │
│ - docs/requirements/PRD.md                                                                                              │
│ - docs/requirements/USER_SCENARIOS.md                                                                                   │
│                                                                                                                         │
│ 실행 단계:                                                                                                              │
│ 1. Figma 디자인에서 기능 요구사항 추출                                                                                  │
│ 2. PRD 초안 작성                                                                                                        │
│ 3. 도메인 전문가 모드로 사용자와 질의응답                                                                               │
│   - 비즈니스 로직 명확화                                                                                                │
│   - 에지 케이스 확인                                                                                                    │
│   - 비기능 요구사항 (성능, 보안 등)                                                                                     │
│ 4. 유저 시나리오 작성                                                                                                   │
│   - Figma에서 추출 가능한 모든 케이스                                                                                   │
│   - 예상되는 모든 분기 처리                                                                                             │
│ 5. PRD 완성                                                                                                             │
│                                                                                                                         │
│ Agents 사용:                                                                                                            │
│ - prd-specialist (커스텀) - PRD 작성 및 도메인 질의응답 전문가                                                          │
│ - Architect (표준) - 기술적 타당성 검증                                                                                 │
│                                                                                                                         │
│ 검증 게이트 (GATE 2: PRD Validation):                                                                                   │
│ - Architect agent가 기술적 타당성 검증                                                                                  │
│ - 요구사항 완전성 체크 (누락된 요구사항 없음)                                                                           │
│ - 요구사항 일관성 체크 (충돌하는 요구사항 없음)                                                                         │
│ - 모든 유저 시나리오가 커버됨                                                                                           │
│ - 사용자 승인                                                                                                           │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 3. /architecture-design - 아키텍처 설계                                                                                 │
│                                                                                                                         │
│ 목적: DDD 기반 통합 아키텍처(프론트엔드 + 백엔드)와 구현 계획을 수립합니다.                                             │
│                                                                                                                         │
│ 입력:                                                                                                                   │
│ - docs/requirements/PRD.md                                                                                              │
│ - docs/requirements/USER_SCENARIOS.md                                                                                   │
│ - 사용자 명시 기술 스택 (선택 사항)                                                                                     │
│                                                                                                                         │
│ 출력:                                                                                                                   │
│ - docs/design/ARCHITECTURE.md                                                                                           │
│ - docs/implementation/PLAN.md                                                                                           │
│ - docs/implementation/CHECKLIST.md                                                                                      │
│ - shared/types/ (API 스키마 타입 정의)                                                                                  │
│                                                                                                                         │
│ 실행 단계:                                                                                                              │
│ 1. 기술 스택 결정                                                                                                       │
│   - 사용자 명시 확인 (예: "use PostgreSQL and Redis")                                                                   │
│   - 명시 없으면 Architect가 PRD 기반으로 선택                                                                           │
│   - 선택 이유와 함께 사용자에게 제안                                                                                    │
│ 2. DDD 통합 아키텍처 설계                                                                                               │
│   - Bounded Context 정의                                                                                                │
│   - Aggregate, Entity, Value Object 식별                                                                                │
│   - Domain Service 설계                                                                                                 │
│   - 프론트엔드 컴포넌트 ↔ 백엔드 API 매핑                                                                               │
│ 3. 레이어 구조 설계                                                                                                     │
│   - 백엔드: API → Domain → Infrastructure                                                                               │
│   - 프론트엔드: UI → Services → State Management                                                                        │
│   - 공유: shared/types에 API 스키마                                                                                     │
│ 4. 코드 작성 계획 수립                                                                                                  │
│   - 작업 순서 정의 (의존관계 고려)                                                                                      │
│   - 프론트엔드/백엔드 모듈별 분리                                                                                       │
│   - 병렬 실행 가능 여부 표시                                                                                            │
│   - 테스트 전략 포함                                                                                                    │
│ 5. 구현 체크리스트 작성                                                                                                 │
│   - 각 요구사항별 체크 항목                                                                                             │
│   - 검증 방법 명시                                                                                                      │
│                                                                                                                         │
│ 사용자 승인 필요:                                                                                                       │
│ - 아키텍처 방향성                                                                                                       │
│ - 인터페이스 설계                                                                                                       │
│ - 구현 순서                                                                                                             │
│ - 일관성                                                                                                                │
│ - PRD 적합성                                                                                                            │
│                                                                                                                         │
│ Agents 사용:                                                                                                            │
│ - fullstack-ddd-architect (커스텀) - DDD 통합 아키텍처 및 구현 계획 전문가                                              │
│                                                                                                                         │
│ 검증 게이트 (GATE 3: Design Review):                                                                                    │
│ - DDD 원칙 준수                                                                                                         │
│ - 의존관계 해결됨                                                                                                       │
│ - 확장성 고려됨                                                                                                         │
│ - 테스트 전략 포함됨                                                                                                    │
│ - 사용자 승인                                                                                                           │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 4. /implement - 구현                                                                                                    │
│                                                                                                                         │
│ 목적: PRD와 설계에 따라 프론트엔드와 백엔드 코드를 구현합니다.                                                          │
│                                                                                                                         │
│ 입력:                                                                                                                   │
│ - docs/requirements/PRD.md                                                                                              │
│ - docs/design/ARCHITECTURE.md                                                                                           │
│ - docs/design/COMPONENT_MAPPING.md                                                                                      │
│ - docs/implementation/PLAN.md                                                                                           │
│                                                                                                                         │
│ 출력:                                                                                                                   │
│ - frontend/ - Next.js 프로젝트 코드                                                                                     │
│ - backend/ - FastAPI 프로젝트 코드                                                                                      │
│ - shared/types/ - 공유 타입 정의                                                                                        │
│ - 단위 테스트 (프론트엔드 + 백엔드)                                                                                     │
│                                                                                                                         │
│ 실행 단계:                                                                                                              │
│ 1. 프로젝트 초기화                                                                                                      │
│   - frontend/ - Next.js 프로젝트 생성, shadcn/ui 설정                                                                   │
│   - backend/ - FastAPI 프로젝트 생성, 기술 스택 설정                                                                    │
│   - shared/types/ - API 스키마 타입 정의                                                                                │
│ 2. Shrimp Task Manager 설정                                                                                             │
│   - IMPLEMENTATION_PLAN.md 파싱                                                                                         │
│   - 각 모듈을 Shrimp 태스크로 등록                                                                                      │
│   - 프론트엔드/백엔드 태스크 구분                                                                                       │
│   - 의존관계 설정 (blockedBy, blocks)                                                                                   │
│   - 병렬 실행 가능한 태스크 식별                                                                                        │
│ 3. 모듈별 구현 (Shrimp 태스크 기반)                                                                                     │
│   - Shrimp에서 다음 실행 가능한 태스크 선택                                                                             │
│   - 각 모듈마다:                                                                                                        │
│       - a. 태스크 상태를 "in_progress"로 업데이트                                                                       │
│     - b. 프론트엔드 태스크:                                                                                             │
│           - shadcn/ui 컴포넌트 구현                                                                                     │
│       - Figma 디자인 충실도 유지                                                                                        │
│       - 단위 테스트 작성                                                                                                │
│     - c. 백엔드 태스크:                                                                                                 │
│           - FastAPI 엔드포인트 구현 (DDD 패턴)                                                                          │
│       - 비즈니스 로직 구현                                                                                              │
│       - 단위 테스트 작성                                                                                                │
│     - d. 공유 타입 업데이트 (API 변경 시)                                                                               │
│     - e. MINI-GATE: 테스트 통과 확인                                                                                    │
│     - f. 태스크 상태를 "completed"로 업데이트                                                                           │
│     - g. Shrimp에서 다음 태스크로                                                                                       │
│ 4. 병렬 실행 지원                                                                                                       │
│   - 의존관계 없는 프론트엔드/백엔드 태스크 병렬 실행                                                                    │
│   - 여러 executor agent 동시 작업 가능                                                                                  │
│   - Shrimp로 충돌 방지 및 진행 상황 추적                                                                                │
│ 5. Figma 디자인 충실도 유지 (프론트엔드)                                                                                │
│   - 레이아웃 정확히 재현                                                                                                │
│   - 색상/폰트/간격 디자인 토큰 사용                                                                                     │
│   - 텍스트 내용 동일                                                                                                    │
│   - shadcn/ui 컴포넌트로만 구성                                                                                         │
│                                                                                                                         │
│ Agents 사용:                                                                                                            │
│ - frontend-implementer (커스텀, 여러 개 병렬) - Next.js + shadcn/ui 구현                                                │
│ - backend-implementer (커스텀, 여러 개 병렬) - FastAPI + DDD 구현                                                       │
│ - Architect (표준) - 통합 검증                                                                                          │
│                                                                                                                         │
│ 트레이드오프 질문 시점:                                                                                                 │
│ - 성능 vs 코드 복잡도                                                                                                   │
│ - 완전한 타입 안전성 vs 개발 속도                                                                                       │
│ - 컴포넌트 재사용 vs 특화                                                                                               │
│                                                                                                                         │
│ 검증 게이트 (GATE 4: Integration):                                                                                      │
│ - Shrimp: 모든 구현 태스크 "completed" 상태                                                                             │
│ - 프론트엔드:                                                                                                           │
│   - 모든 단위 테스트 통과                                                                                               │
│   - TypeScript 컴파일 성공 (tsc)                                                                                        │
│   - ESLint 에러 없음                                                                                                    │
│   - Figma 디자인과 시각적으로 일치                                                                                      │
│ - 백엔드:                                                                                                               │
│   - 모든 단위 테스트 통과 (pytest)                                                                                      │
│   - Type checking 성공 (mypy)                                                                                           │
│   - Linting 통과 (ruff/flake8)                                                                                          │
│ - 통합:                                                                                                                 │
│   - 프론트엔드 ↔ 백엔드 API 통신 정상                                                                                   │
│   - 공유 타입 일치                                                                                                      │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 5. /qa-verify - QA 및 검증                                                                                              │
│                                                                                                                         │
│ 목적: 실제 환경에서 애플리케이션을 검증합니다.                                                                          │
│                                                                                                                         │
│ 입력:                                                                                                                   │
│ - 구현된 코드                                                                                                           │
│ - docs/requirements/PRD.md                                                                                              │
│ - docs/requirements/USER_SCENARIOS.md                                                                                   │
│ - docs/implementation/CHECKLIST.md                                                                                      │
│                                                                                                                         │
│ 출력:                                                                                                                   │
│ - docs/qa/TEST_SCENARIOS.md                                                                                             │
│ - QA 리포트                                                                                                             │
│                                                                                                                         │
│ 실행 단계:                                                                                                              │
│ 1. E2E 테스트 작성 및 실행                                                                                              │
│ 2. Agent Browser MCP로 실제 브라우저 테스트                                                                             │
│   - 모든 유저 시나리오 플로우 검증                                                                                      │
│   - 렌더링 확인                                                                                                         │
│   - 인터랙션 테스트                                                                                                     │
│ 3. PRD 요구사항 체크리스트 검증                                                                                         │
│   - 모든 요구사항이 구현되었는지 확인                                                                                   │
│ 4. 문제 발견 시:                                                                                                        │
│   - PRD 읽고 원인 파악                                                                                                  │
│   - 디버깅 진행                                                                                                         │
│   - 수정 후 재검증                                                                                                      │
│                                                                                                                         │
│ Agents 사용:                                                                                                            │
│ - qa-specialist (커스텀) - E2E 테스트, Agent Browser MCP QA, PRD 검증                                                   │
│ - Architect (표준) - 코드 품질 리뷰                                                                                     │
│                                                                                                                         │
│ 코드 리뷰 체크:                                                                                                         │
│ - 테스트 통과                                                                                                           │
│ - 에러 처리 적절                                                                                                        │
│ - 로깅 적절                                                                                                             │
│ - 의존성 관리                                                                                                           │
│ - 패턴 준수 (DDD, React 패턴)                                                                                           │
│                                                                                                                         │
│ 검증 게이트 (GATE 5: QA Approval):                                                                                      │
│ - 모든 E2E 테스트 통과                                                                                                  │
│ - 모든 유저 시나리오 동작 확인                                                                                          │
│ - PRD 모든 요구사항 구현됨                                                                                              │
│ - Critical 버그 없음                                                                                                    │
│ - 사용자 승인                                                                                                           │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 6. /deploy-setup - 배포 환경 구성                                                                                       │
│                                                                                                                         │
│ 목적: Docker Compose로 전체 스택을 실행 가능한 환경으로 구성합니다.                                                     │
│                                                                                                                         │
│ 입력: 구현 및 검증 완료된 코드 (frontend/ + backend/)                                                                   │
│                                                                                                                         │
│ 출력:                                                                                                                   │
│ - docker-compose.yml (프론트엔드 + 백엔드 + DB)                                                                         │
│ - frontend/Dockerfile                                                                                                   │
│ - backend/Dockerfile                                                                                                    │
│ - .env.example                                                                                                          │
│ - docs/qa/DEPLOYMENT.md                                                                                                 │
│                                                                                                                         │
│ 실행 단계:                                                                                                              │
│ 1. Dockerfile 작성                                                                                                      │
│   - frontend/Dockerfile - Next.js 빌드 및 실행                                                                          │
│   - backend/Dockerfile - FastAPI 실행                                                                                   │
│ 2. docker-compose.yml 작성                                                                                              │
│   - frontend 서비스 (포트 3000)                                                                                         │
│   - backend 서비스 (포트 8000)                                                                                          │
│   - db 서비스 (선택된 데이터베이스)                                                                                     │
│   - cache 서비스 (Redis 등, 필요 시)                                                                                    │
│   - 네트워크 및 볼륨 설정                                                                                               │
│ 3. 환경 변수 설정                                                                                                       │
│   - .env.example 작성                                                                                                   │
│   - 프론트엔드 환경 변수 (NEXT_PUBLIC_API_URL 등)                                                                       │
│   - 백엔드 환경 변수 (DATABASE_URL, SECRET_KEY 등)                                                                      │
│ 4. 배포 가이드 문서 작성                                                                                                │
│   - docs/qa/DEPLOYMENT.md                                                                                               │
│   - 로컬 실행 방법                                                                                                      │
│   - 프로덕션 배포 가이드                                                                                                │
│                                                                                                                         │
│ Agents 사용:                                                                                                            │
│ - backend-implementer (커스텀) - Docker 설정 전문성 활용                                                                │
│ - Writer (표준) - 배포 가이드 문서 작성                                                                                 │
│ - Architect (표준) - 배포 환경 검증                                                                                     │
│                                                                                                                         │
│ 검증 게이트 (GATE 6: Deployment Ready):                                                                                 │
│ - docker compose up --build 성공                                                                                        │
│ - 모든 컨테이너 정상 실행:                                                                                              │
│   - frontend 컨테이너 (포트 3000)                                                                                       │
│   - backend 컨테이너 (포트 8000)                                                                                        │
│   - db 컨테이너                                                                                                         │
│   - cache 컨테이너 (필요 시)                                                                                            │
│ - 프론트엔드 → 백엔드 API 호출 정상                                                                                     │
│ - 백엔드 → DB 연결 정상                                                                                                 │
│ - 환경 변수 설정 문서화됨                                                                                               │
│ - Production smoke test 통과                                                                                            │
│                                                                                                                         │
│ ---                                                                                                                     │
│ Skills 파일 위치                                                                                                        │
│                                                                                                                         │
│ ~/.claude/skills/figma-to-app/                                                                                          │
│ ├── figma-import.md                                                                                                     │
│ ├── prd-generate.md                                                                                                     │
│ ├── architecture-design.md                                                                                              │
│ ├── implement.md                                                                                                        │
│ ├── qa-verify.md                                                                                                        │
│ └── deploy-setup.md                                                                                                     │
│                                                                                                                         │
│ 참고: 이 skill 세트는 독립적으로 동작하며 oh-my-claudecode와는 무관합니다.                                              │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 전체 워크플로우                                                                                                         │
│                                                                                                                         │
│ 사용자: Figma URL 제공                                                                                                  │
│   ↓                                                                                                                     │
│ [Shrimp: Project 생성]                                                                                                  │
│   ↓                                                                                                                     │
│ /figma-import                                                                                                           │
│   → Shrimp: Stage 1 태스크 생성                                                                                         │
│   → COMPONENT_MAPPING.md, DESIGN_SYSTEM.md 생성                                                                         │
│   → Shrimp: 태스크 완료 표시                                                                                            │
│   → [GATE 1: Figma Analysis]                                                                                            │
│   ↓                                                                                                                     │
│ /prd-generate                                                                                                           │
│   → Shrimp: Stage 2 태스크 생성                                                                                         │
│   → 도메인 질의응답                                                                                                     │
│   → PRD.md, USER_SCENARIOS.md 생성                                                                                      │
│   → Shrimp: 태스크 완료 표시                                                                                            │
│   → [GATE 2: PRD Validation by Architect]                                                                               │
│   ↓                                                                                                                     │
│ /architecture-design                                                                                                    │
│   → Shrimp: Stage 3 태스크 생성                                                                                         │
│   → ARCHITECTURE.md, PLAN.md, CHECKLIST.md 생성                                                                         │
│   → 사용자 승인 (방향성, 인터페이스, 순서, 일관성, 기획 적합성)                                                         │
│   → 트레이드오프 질문                                                                                                   │
│   → Shrimp: 태스크 완료 표시                                                                                            │
│   → [GATE 3: Design Review]                                                                                             │
│   ↓                                                                                                                     │
│ /implement                                                                                                              │
│   → Shrimp: PLAN.md 파싱 → 모듈별 태스크 자동 생성                                                                      │
│   → Shrimp: 의존관계 설정                                                                                               │
│   → 병렬 실행 가능 태스크 식별                                                                                          │
│   → 모듈별 구현 (Shrimp 태스크 기반)                                                                                    │
│     - 태스크 선택 → in_progress                                                                                         │
│     - 구현 + 단위 테스트                                                                                                │
│     - 테스트 통과 → completed                                                                                           │
│     - 다음 태스크로                                                                                                     │
│   → [MINI-GATE: 각 모듈 테스트 통과]                                                                                    │
│   → Shrimp: 모든 구현 태스크 completed 확인                                                                             │
│   → [GATE 4: Integration]                                                                                               │
│   ↓                                                                                                                     │
│ /qa-verify                                                                                                              │
│   → Shrimp: CHECKLIST.md → QA 태스크 생성                                                                               │
│   → E2E 테스트                                                                                                          │
│   → Agent Browser MCP 검증                                                                                              │
│   → PRD 체크리스트 검증 (Shrimp 연동)                                                                                   │
│   → 코드 리뷰                                                                                                           │
│   → Shrimp: QA 태스크 완료 표시                                                                                         │
│   → [GATE 5: QA Approval]                                                                                               │
│   ↓                                                                                                                     │
│ /deploy-setup                                                                                                           │
│   → Shrimp: Stage 6 태스크 생성                                                                                         │
│   → Docker 환경 구성                                                                                                    │
│   → Shrimp: 태스크 완료 표시                                                                                            │
│   → [GATE 6: Deployment Ready]                                                                                          │
│   ↓                                                                                                                     │
│ [Shrimp: Project 완료]                                                                                                  │
│   ↓                                                                                                                     │
│ ✅ DONE                                                                                                                 │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 각 Skill의 공통 구조                                                                                                    │
│                                                                                                                         │
│ 모든 skill은 다음 구조를 따릅니다:                                                                                      │
│                                                                                                                         │
│ # Skill: {skill-name}                                                                                                   │
│                                                                                                                         │
│ ## Pre-conditions (입구 조건)                                                                                           │
│ - 이전 GATE 통과                                                                                                        │
│ - 필요한 파일 존재                                                                                                      │
│ - Shrimp: 이전 Stage 완료 확인                                                                                          │
│                                                                                                                         │
│ ## Shrimp Setup (태스크 관리 준비)                                                                                      │
│ - Shrimp Project 확인/생성                                                                                              │
│ - 현재 Stage 태스크 생성                                                                                                │
│ - 의존관계 설정 (해당되는 경우)                                                                                         │
│                                                                                                                         │
│ ## Execution (실행)                                                                                                     │
│ - Shrimp: 태스크 상태 → "in_progress"                                                                                   │
│ - 상세 실행 단계                                                                                                        │
│ - Shrimp: 진행 상황 업데이트                                                                                            │
│                                                                                                                         │
│ ## Verification (자동 검증)                                                                                             │
│ - 자동 체크리스트                                                                                                       │
│ - Shrimp: 체크리스트 항목 검증                                                                                          │
│                                                                                                                         │
│ ## Manual Approval (수동 승인)                                                                                          │
│ - 사용자 확인 필요 항목                                                                                                 │
│ - Shrimp: 승인 대기 상태                                                                                                │
│                                                                                                                         │
│ ## Exit Criteria (출구 조건)                                                                                            │
│ - GATE 통과 조건                                                                                                        │
│ - Shrimp: 모든 태스크 "completed"                                                                                       │
│ - Shrimp: 태스크 상태 → "completed"                                                                                     │
│                                                                                                                         │
│ ## Agents Used                                                                                                          │
│ - 사용할 agent 목록                                                                                                     │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 핵심 원칙                                                                                                               │
│                                                                                                                         │
│ 1. 조기 검증: 모든 단계에서 검증 게이트 통과 필수                                                                       │
│ 2. 사용자 승인: 방향성, 인터페이스, 트레이드오프는 사용자 확인                                                          │
│ 3. 증분 테스트: 모듈 구현 직후 단위 테스트 작성                                                                         │
│ 4. PRD 중심: 모든 결정은 PRD 기반                                                                                       │
│ 5. Figma 충실도: 디자인 왜곡 없이 컴포넌트만 변환                                                                       │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 검증 방법                                                                                                               │
│                                                                                                                         │
│ End-to-End 검증                                                                                                         │
│                                                                                                                         │
│ 최종적으로 다음을 모두 확인합니다:                                                                                      │
│                                                                                                                         │
│ 1. Shrimp 프로젝트 상태                                                                                                 │
│   - 모든 Stage (1~6) 완료됨                                                                                             │
│   - 모든 태스크 "completed" 상태                                                                                        │
│   - 블로킹된 태스크 없음                                                                                                │
│ 2. 기능성                                                                                                               │
│   - 모든 PRD 요구사항 구현됨 (Shrimp 체크리스트 연동)                                                                   │
│   - 모든 유저 시나리오 동작함                                                                                           │
│ 3. 품질                                                                                                                 │
│   - 프론트엔드:                                                                                                         │
│       - 단위 테스트 100% 통과                                                                                           │
│     - TypeScript strict mode 에러 없음                                                                                  │
│     - ESLint 에러 없음                                                                                                  │
│   - 백엔드:                                                                                                             │
│       - 단위 테스트 100% 통과                                                                                           │
│     - Type checking (mypy) 통과                                                                                         │
│     - Linting 통과                                                                                                      │
│   - 통합:                                                                                                               │
│       - E2E 테스트 100% 통과                                                                                            │
│     - API 통신 정상                                                                                                     │
│ 4. 디자인 충실도                                                                                                        │
│   - Figma와 시각적으로 동일                                                                                             │
│   - 레이아웃 정확                                                                                                       │
│   - 색상/폰트/간격 일치                                                                                                 │
│ 5. 코드 품질                                                                                                            │
│   - DDD 원칙 준수                                                                                                       │
│   - 에러 처리 적절                                                                                                      │
│   - 로깅 적절                                                                                                           │
│   - 의존성 명확                                                                                                         │
│ 6. 배포 가능성                                                                                                          │
│   - docker compose up --build 실행 가능                                                                                 │
│   - 프로덕션 환경에서 동작                                                                                              │
│                                                                                                                         │
│ ---                                                                                                                     │
│ 다음 단계                                                                                                               │
│                                                                                                                         │
│ 이 계획이 승인되면 다음을 수행합니다:                                                                                   │
│                                                                                                                         │
│ 1. Shrimp Task Manager MCP 설정 확인                                                                                    │
│   - Shrimp MCP 서버 연결 확인                                                                                           │
│   - 프로젝트 템플릿 준비                                                                                                │
│ 2. 6개 커스텀 Agent 파일 작성 (~/.claude/agents/figma-to-app/)                                                          │
│   - 각 Agent에 도메인 전문 지식 내장                                                                                    │
│   - Figma 매핑 규칙, DDD 패턴, shadcn/ui 사용법 등                                                                      │
│   - 검증 체크리스트 포함                                                                                                │
│ 3. 6개 Skill 파일 작성 (~/.claude/skills/figma-to-app/)                                                                 │
│   - 각 Skill은 커스텀 Agent 호출                                                                                        │
│   - Shrimp 통합 로직 포함                                                                                               │
│   - 태스크 생성/업데이트 자동화                                                                                         │
│   - GATE 검증 로직                                                                                                      │
│ 4. Agent-Skill 통합                                                                                                     │
│   - Skill에서 커스텀 Agent 호출 패턴                                                                                    │
│   - 병렬 실행 시 agent 분배 전략                                                                                        │
│   - Agent 간 데이터 전달 메커니즘                                                                                       │
│ 5. 파일럿 실행                                                                                                          │
│   - 테스트용 Figma URL로 전체 워크플로우 검증                                                                           │
│   - Agent 전문성 검증                                                                                                   │
│   - Shrimp 통합 동작 확인 1