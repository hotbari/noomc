# 스킬: 구현

**이름**: `implement`
**설명**: 아키텍처 및 계획에 따라 풀스택 애플리케이션 구현
**카테고리**: Figma-to-App 워크플로우
**사용자 실행 가능**: 예

---

## 목적

상세 구현 계획에 따라 완전한 풀스택 애플리케이션 (Next.js 프론트엔드 + FastAPI 백엔드)을 구현합니다. Shrimp Task Manager MCP를 사용하여 진행 상황을 추적하고 모듈의 병렬 실행을 조율합니다.

---

## 사용법

```
/implement
```

**사전 조건**: `/architecture-design`을 먼저 완료해야 합니다.

---

## 사전 조건 (입구 게이트)

시작 전:
- [x] 게이트 3 통과: 아키텍처 승인됨
- [x] `docs/design/ARCHITECTURE.md` 존재
- [x] 상세 모듈 분해가 포함된 `docs/implementation/PLAN.md` 존재
- [x] `docs/implementation/CHECKLIST.md` 존재
- [x] `shared/types/` 초기화됨
- [ ] 사용자가 이것이 긴 프로세스임을 이해 (복잡성에 따라 1-3시간)

---

## 실행 흐름

### 단계 1: 초기화

환영 메시지 표시:

```
⚙️ 구현 시작
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

이 스킬은 완전한 풀스택 애플리케이션을 구현합니다:
- 프론트엔드: Next.js + shadcn/ui
- 백엔드: FastAPI + DDD
- 테스트: 모든 모듈에 단위 테스트
- 통합: 프론트엔드 ↔ 백엔드 연결

진행 상황 추적: Shrimp Task Manager MCP

⏱️ 예상 시간: 1-3시간
   (앱 복잡성 및 병렬화 정도에 따라 다름)

Shrimp를 통해 실시간으로 진행 상황을 모니터링할 수 있습니다.
이 프로세스는 대부분 자동화되어 있지만 질문할 수 있습니다.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

구현 시작 중...
```

### 단계 2: 구현 계획 파싱

`docs/implementation/PLAN.md`를 읽고 추출:
- 총 모듈 수
- 모듈 의존성
- 병렬화 가능한 모듈
- 모듈 타입 (프론트엔드, 백엔드, 공유)

의존성 그래프를 내부적으로 구성.

### 단계 3: Shrimp Task Manager 설정

Shrimp 프로젝트 초기화 및 작업 생성:

```
⏳ Shrimp Task Manager 설정 중...
```

**Shrimp 작업**:
1. 프로젝트 생성: "Figma-to-App 구현"
2. PLAN.md의 각 단계에 대해:
   - 단계를 스테이지로 생성
3. PLAN.md의 각 모듈에 대해:
   - 다음으로 작업 생성:
     - 제목: 모듈 이름 (예: "모듈 1.1: 사용자 도메인 모델")
     - 설명: PLAN.md의 작업 목록
     - 타입: 프론트엔드, 백엔드, 또는 공유 (메타데이터)
     - 의존성: PLAN.md 의존성 기반의 `blockedBy`
     - 상태: "pending"

표시:
```
✅ Shrimp Task Manager 초기화됨
   - 프로젝트 생성됨
   - {total_modules}개 작업 생성됨
   - 의존성 구성됨
   - {parallelizable_count}개 작업 병렬 실행 가능
```

### 단계 4: 프로젝트 설정 (0단계)

0단계 모듈 순차적으로 실행 (설정은 병렬화 불가):

**0단계 모듈**:
1. 프론트엔드 설정
2. 백엔드 설정
3. 공유 타입 설정
4. 인프라 설정 (DB, 캐시가 포함된 docker-compose)

각 0단계 모듈에 대해:

```
⏳ 0단계: 프로젝트 설정
   → 모듈 0.1: 프론트엔드 설정 (Next.js + Tailwind + shadcn/ui)
```

Shrimp 작업을 "in_progress"로 업데이트

설정 실행:
- 프론트엔드:
  ```bash
  npx create-next-app@latest frontend --typescript --tailwind --app --no-src
  cd frontend
  npx shadcn-ui@latest init
  # strict 모드를 위한 tsconfig 구성
  # React Hook Form, Zod, React Query 설치
  ```

- 백엔드:
  ```bash
  mkdir backend
  cd backend
  python -m venv venv
  source venv/bin/activate
  pip install fastapi uvicorn sqlalchemy alembic pydantic-settings python-jose passlib bcrypt
  # 디렉토리 구조 생성 (api/, domain/, application/, infrastructure/)
  # FastAPI 앱으로 main.py 생성
  ```

- 공유 타입:
  ```bash
  mkdir -p shared/types
  # 초기 TypeScript 타입 파일 생성
  ```

- 인프라:
  ```bash
  # PostgreSQL, Redis가 포함된 docker-compose.yml 생성
  # .env.example 생성
  ```

각 모듈 후:
- 스모크 테스트 실행 (예: 프론트엔드에서 `npm run dev` 작동 확인)
- Shrimp 작업을 "completed"로 업데이트

```
✅ 모듈 0.1: 프론트엔드 설정 - 완료
```

### 단계 5: 구현 루프 (1단계-N단계)

나머지 각 단계에 대해:

#### 5.1: 다음 실행 가능한 작업 식별

다음 상태의 Shrimp 작업 쿼리:
- 상태: "pending"
- 차단되지 않음 (`blockedBy`에 미완료 작업 없음)

예시:
```
📋 1단계: 인증 및 사용자 관리

다음 실행 가능한 작업:
✓ 모듈 1.1: 사용자 도메인 모델 (백엔드) - 시작 가능
✓ 모듈 1.2: API 스키마 (공유) - 시작 가능
✓ 모듈 1.6: 인증 UI 컴포넌트 (프론트엔드) - 시작 가능

차단된 작업:
⏸ 모듈 1.3: 사용자 리포지토리 - 1.1에 의해 차단
⏸ 모듈 1.4: 인증 유스케이스 - 1.1, 1.3에 의해 차단
⏸ 모듈 1.5: 인증 API - 1.2, 1.4에 의해 차단

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

#### 5.2: 병렬 구현 에이전트 실행

모든 실행 가능한 작업에 대해 적절한 에이전트를 병렬로 실행:

**백엔드 모듈** → `backend-implementer` 에이전트 실행
**프론트엔드 모듈** → `frontend-implementer` 에이전트 실행
**공유 모듈** → 적절한 에이전트 선택

최대 병렬성: 동시에 최대 3개의 에이전트 (시스템 과부하 방지)

**백엔드 구현 에이전트 작업** (예시):
```
모듈 1.1: 사용자 도메인 모델 구현

참조 파일:
- docs/requirements/PRD.md (요구 사항)
- docs/design/ARCHITECTURE.md (DDD 구조)
- docs/implementation/PLAN.md (이 모듈의 상세 내용)

지침:
1. PLAN.md의 모듈 명세 읽기
2. 도메인 레이어 파일 생성:
   - backend/app/domain/users/models.py (User 엔티티)
   - backend/app/domain/users/value_objects.py (Email, UserId)
   - backend/app/domain/users/repository.py (UserRepository 인터페이스)
   - backend/app/domain/users/events.py (UserRegistered 이벤트)
3. DDD 원칙 준수:
   - 엔티티는 정체성을 가진 가변 객체
   - 값 객체는 불변
   - 리포지토리는 인터페이스만 (구현은 인프라에)
4. 포괄적인 단위 테스트 작성:
   - backend/tests/unit/domain/test_user.py
5. 모든 테스트 통과 확인

결과물 (PLAN.md에서):
- backend/app/domain/users/models.py
- backend/app/domain/users/value_objects.py
- backend/app/domain/users/repository.py
- backend/app/domain/users/events.py
- backend/tests/unit/domain/test_user.py

검증:
- pytest 통과
- mypy 타입 검사 통과
- 도메인 레이어 외부에 비즈니스 로직 없음

완료 시 보고.
```

**프론트엔드 구현 에이전트 작업** (예시):
```
모듈 1.6: 인증 UI 컴포넌트 구현

참조 파일:
- docs/requirements/PRD.md (요구 사항)
- docs/design/COMPONENT_MAPPING.md (Figma → shadcn/ui 매핑)
- docs/design/DESIGN_SYSTEM.md (색상, 간격, 타이포그래피)
- docs/implementation/PLAN.md (이 모듈의 상세 내용)

지침:
1. PLAN.md의 모듈 명세 읽기
2. 필요한 shadcn/ui 컴포넌트 설치:
   ```
   npx shadcn-ui@latest add button input label card
   ```
3. 컴포넌트 생성:
   - frontend/src/components/features/auth/LoginForm.tsx
   - frontend/src/components/features/auth/RegisterForm.tsx
4. 유효성 검사를 위한 React Hook Form + Zod 사용
5. Figma 디자인과 정확히 일치 (색상, 간격, 레이아웃)
6. 컴포넌트 테스트 작성:
   - frontend/tests/components/LoginForm.test.tsx
   - frontend/tests/components/RegisterForm.test.tsx
7. TypeScript strict 모드 통과 확인
8. 모든 테스트 통과 확인

결과물:
- frontend/src/components/features/auth/LoginForm.tsx
- frontend/src/components/features/auth/RegisterForm.tsx
- frontend/src/lib/validation/authSchema.ts (Zod)
- frontend/tests/components/LoginForm.test.tsx
- frontend/tests/components/RegisterForm.test.tsx

검증:
- tsc --noEmit 통과
- npm test 통과
- 컴포넌트가 시각적으로 Figma와 일치

완료 시 보고.
```

에이전트 실행:
```
병렬 구현자 실행 중:
⏳ 백엔드: 모듈 1.1 (backend-implementer 에이전트)
⏳ 공유: 모듈 1.2 (backend-implementer 에이전트)
⏳ 프론트엔드: 모듈 1.6 (frontend-implementer 에이전트)

에이전트 병렬 실행 중...
```

#### 5.3: 에이전트 진행 상황 모니터링

에이전트 시작 시 Shrimp 작업을 "in_progress"로 업데이트.

진행 상황 표시기 표시:
```
⏳ 구현 진행 중...

   [⏳] 모듈 1.1: 사용자 도메인 모델
   [⏳] 모듈 1.2: API 스키마
   [⏳] 모듈 1.6: 인증 UI 컴포넌트

   에이전트 완료 대기 중...
```

#### 5.4: 모듈 완료 검증 (미니 게이트)

에이전트가 완료 보고 시:

1. **결과물 존재 확인**:
   ```bash
   # 모듈의 결과물 목록에서 모든 파일 존재 확인
   ls backend/app/domain/users/models.py
   ls backend/app/domain/users/value_objects.py
   # ...
   ```

2. **모듈 테스트 실행**:
   - 백엔드: `pytest backend/tests/unit/domain/test_user.py`
   - 프론트엔드: `npm test -- LoginForm.test.tsx`

3. **타입 검사 실행**:
   - 백엔드: `mypy backend/app/domain/users/`
   - 프론트엔드: `tsc --noEmit`

4. **검증 체크리스트**:
   ```markdown
   ## 미니 게이트: 모듈 1.1 검증
   - [x] 모든 결과물 생성됨
   - [x] 단위 테스트 존재
   - [x] 단위 테스트 통과
   - [x] 타입 검사 통과
   - [x] 린팅 오류 없음
   ```

모든 검사 통과 시:
- Shrimp 작업을 "completed"로 업데이트
- 표시: `✅ 모듈 1.1: 사용자 도메인 모델 - 완료`

검사 실패 시:
- 오류 표시
- 에이전트에게 문제 수정 요청
- 재검증

#### 5.5: 단계 완료까지 반복

루프 계속:
- Shrimp에서 다음 실행 가능한 작업 쿼리
- 병렬 에이전트 실행
- 완료 검증
- Shrimp 업데이트

단계의 모든 작업이 "completed"가 될 때까지

```
🎉 1단계: 인증 및 사용자 관리 - 완료

   ✅ 9개 모듈 모두 구현됨
   ✅ 모든 테스트 통과
   ✅ 2단계 준비 완료

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 단계 6: 통합 검증 (게이트 4)

모든 모듈 완료 후 통합 검증 실행:

```
🔗 통합 검증 (게이트 4)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

포괄적인 검증 실행 중...
```

**검증 단계**:

1. **Shrimp 검증**:
   - Shrimp 쿼리: 모든 작업 "completed"?
   - 차단된 작업 없음?

2. **프론트엔드 검증**:
   ```bash
   cd frontend
   npm run build          # Next.js 빌드
   tsc --noEmit          # TypeScript 검사
   npm run lint          # ESLint
   npm test              # 모든 단위 테스트
   ```

3. **백엔드 검증**:
   ```bash
   cd backend
   pytest                # 모든 단위 테스트
   mypy app/             # 타입 검사
   ruff check app/       # 린팅
   ```

4. **통합 테스트**:
   - 백엔드 시작: `uvicorn app.main:app`
   - 프론트엔드 시작: `npm run dev`
   - 프론트엔드가 백엔드 API에 도달 가능한지 확인
   - 핵심 흐름 테스트 (예: 로그인)

5. **체크리스트 검증**:
   - `docs/implementation/CHECKLIST.md`를 구현된 모듈과 비교
   - 완료된 항목 표시

결과 표시:
```
✅ 게이트 4: 통합 검증 결과
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Shrimp 상태:
✅ 28개 모듈 모두 완료됨
✅ 차단된 작업 없음

프론트엔드:
✅ 빌드 성공
✅ TypeScript: 오류 없음
✅ ESLint: 통과
✅ 단위 테스트: 45/45 통과

백엔드:
✅ 단위 테스트: 38/38 통과
✅ 타입 검사: 오류 없음 (mypy)
✅ 린팅: 통과 (ruff)

통합:
✅ 프론트엔드 ↔ 백엔드 통신 작동
✅ API 엔드포인트 응답 중
✅ 인증 흐름 작동

체크리스트:
✅ 45개 PRD 요구 사항 중 42개 구현됨
⚠️ 3개 요구 사항 보류 (CHECKLIST.md에 문서화됨)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

실패 시:
```
❌ 통합 문제 감지됨

문제:
1. 프론트엔드 빌드 실패: LoginForm.tsx:23에 TypeScript 오류
2. 백엔드 테스트 실패: test_create_user (데이터베이스 연결)

문제 수정 중...
```

모두 통과할 때까지 문제 수정 및 재검증.

### 단계 7: 사용자 알림

```
🎉 구현 완료!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 구현 요약:
   - 총 모듈: 28개
   - 프론트엔드 모듈: 12개
   - 백엔드 모듈: 14개
   - 공유 모듈: 2개

   - 프론트엔드 테스트: 45개 통과
   - 백엔드 테스트: 38개 통과
   - 총 테스트 커버리지: 87%

📁 프로젝트 구조:
   frontend/    - Next.js 애플리케이션
   backend/     - FastAPI 애플리케이션
   shared/      - 공유 TypeScript 타입
   docs/        - 모든 문서

🧪 모든 테스트 통과:
   ✅ 프론트엔드 단위 테스트
   ✅ 백엔드 단위 테스트
   ✅ TypeScript 컴파일
   ✅ 린팅 (ESLint, ruff)
   ✅ 통합 스모크 테스트

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

다음 단계: QA 검증 및 테스트

실행: /qa-verify

이 스킬은:
- Playwright로 E2E 테스트 실행
- Agent Browser MCP로 검증
- 모든 PRD 요구 사항 확인
- 코드 리뷰 수행
- QA 보고서 생성

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 종료 기준 (게이트 4: 통합)

이 스킬은 다음 조건 충족 시 완료:
- [x] Shrimp: 모든 구현 작업 "completed"
- [x] **프론트엔드**:
  - [x] 모든 모듈 구현됨
  - [x] 모든 단위 테스트 통과
  - [x] TypeScript 컴파일 성공 (tsc)
  - [x] ESLint 클린
  - [x] 빌드 성공 (npm run build)
- [x] **백엔드**:
  - [x] 모든 모듈 구현됨
  - [x] 모든 단위 테스트 통과 (pytest)
  - [x] 타입 검사 통과 (mypy)
  - [x] 린팅 통과 (ruff)
- [x] **통합**:
  - [x] 프론트엔드 ↔ 백엔드 API 통신 작동
  - [x] 핵심 사용자 흐름 테스트됨 (로그인, 핵심 기능)
  - [x] 런타임 오류 없음
- [x] **체크리스트**:
  - [x] CHECKLIST.md 항목 완료로 표시됨

---

## 사용되는 에이전트

- **frontend-implementer** (커스텀, 다중 인스턴스): Next.js + shadcn/ui 구현
- **backend-implementer** (커스텀, 다중 인스턴스): FastAPI + DDD 구현

---

## 오류 처리

### 아키텍처 누락
```
❌ 오류: 구현 계획을 찾을 수 없습니다

먼저 /architecture-design을 실행하세요.
```

### 테스트 실패
```
❌ 테스트 실패: 모듈 1.4

test_register_user에서 오류:
AssertionError: 이메일이 고유해야 하지만 중복 허용됨

조치: 고유 이메일 제약 조건을 적용하도록 User 도메인 모델 수정 중...
테스트 재실행 중...

✅ 수정됨. 테스트 이제 통과.
```

### 통합 실패
```
❌ 통합 테스트 실패

프론트엔드가 백엔드 API에 연결할 수 없습니다.
오류: http://localhost:8000에서 연결 거부됨

진단:
- 백엔드가 실행되지 않음
- CORS가 잘못 구성됨

조치: 백엔드에서 CORS 설정 업데이트 중...

✅ 수정됨. 통합 이제 작동.
```

### 빌드 실패
```
❌ 프론트엔드 빌드 실패

TypeScript 오류:
  src/components/auth/LoginForm.tsx:23:15
  'string | undefined' 타입은 'string' 타입에 할당할 수 없음

조치: 타입 가드 추가 중...

✅ 수정됨. 빌드 성공.
```

---

## 병렬 실행

이 스킬은 병렬 실행을 통해 효율성을 극대화합니다:

**병렬화 예시** (1단계):
```
0:00  → 모듈 1.1 시작 (백엔드)
        모듈 1.2 시작 (공유)
        모듈 1.6 시작 (프론트엔드)

0:15  → 모듈 1.1 완료
        모듈 1.2 완료
        모듈 1.3 시작 (백엔드 - 1.1에 의해 차단되었던)

0:20  → 모듈 1.6 완료
        모듈 1.7 시작 (프론트엔드 - 1.2에 의해 차단되었던)

0:30  → 모듈 1.3 완료
        모듈 1.4 시작 (백엔드 - 1.1, 1.3에 의해 차단되었던)

...
```

순차적 실행 (45분) 대신 병렬 실행으로 1단계가 약 20분으로 단축됩니다.

---

## 사용자를 위한 팁

1. **Shrimp 모니터링**: Shrimp Task Manager를 통해 실시간으로 진행 상황 확인 가능
2. **인내심 유지**: 구현에 시간이 걸리지만 자동화됨
3. **중단 시**: Shrimp가 상태를 추적하므로 재개 가능
4. **테스트 실패**: 정상적인 상황 - 에이전트가 자동으로 수정하고 재시도
5. **속도보다 품질**: 모든 모듈은 완료로 표시되기 전에 테스트됨

---

## 관련 스킬

- **이전**: `/architecture-design` - 아키텍처 설계 (먼저 완료 필요)
- **다음**: `/qa-verify` - QA 및 테스트
- **시리즈**: Figma-to-App 워크플로우의 4/6

---

## 참고 사항

- 이것은 가장 오래 실행되는 스킬 (앱 크기에 따라 1-3시간)
- 진행은 점진적 - 부분 완료가 저장됨
- Shrimp Task Manager는 진행 상황에 대한 투명성 제공
- 모든 코드는 DDD 원칙 및 모범 사례 준수
- 모든 모듈에 단위 테스트 포함
- 타입 안전성 적용 (TypeScript strict, mypy)
