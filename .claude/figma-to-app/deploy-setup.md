# 스킬: 배포 설정

**이름**: `deploy-setup`
**설명**: 풀스택 애플리케이션을 위한 Docker 배포 환경 구성
**카테고리**: Figma-to-App 워크플로우
**사용자 실행 가능**: 예

---

## 목적

프론트엔드와 백엔드를 위한 Dockerfile, 오케스트레이션을 위한 docker-compose.yml, 환경 변수 구성, 배포 문서를 포함한 풀스택 애플리케이션을 위한 완전한 Docker Compose 배포 환경을 설정합니다.

---

## 사용법

```
/deploy-setup
```

**사전 조건**: `/qa-verify`를 먼저 완료해야 합니다.

---

## 사전 조건 (입구 게이트)

시작 전:
- [x] 게이트 5 통과: QA 승인됨
- [x] 프론트엔드 및 백엔드 코드 완성 및 테스트됨
- [x] 모든 테스트 통과
- [x] Critical 버그 없음

---

## 실행 흐름

### 단계 1: 초기화

환영 메시지 표시:

```
🐳 배포 설정 시작
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

이 스킬은 Docker 배포를 구성합니다:
1. 프론트엔드 (Next.js)용 Dockerfile 생성
2. 백엔드 (FastAPI)용 Dockerfile 생성
3. docker-compose.yml 생성 (풀 스택)
4. 환경 변수 구성
5. 배포 문서 생성
6. 로컬에서 배포 테스트

예상 시간: 15-20분

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 단계 2: 프론트엔드 Dockerfile 생성

`frontend/Dockerfile` 생성:

```dockerfile
# frontend/Dockerfile
# Next.js를 위한 멀티 스테이지 빌드

# 스테이지 1: 의존성
FROM node:18-alpine AS deps
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

# 스테이지 2: 빌더
FROM node:18-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Next.js 앱 빌드
RUN npm run build

# 스테이지 3: 실행기
FROM node:18-alpine AS runner
WORKDIR /app

ENV NODE_ENV production

# 비루트 사용자 생성
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# 빌드된 앱 복사
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

`frontend/next.config.js` 업데이트:
```javascript
module.exports = {
  output: 'standalone', // Docker를 위한 standalone 출력 활성화
}
```

표시:
```
✅ 프론트엔드 Dockerfile 생성됨
   - 최적 크기를 위한 멀티 스테이지 빌드
   - 보안을 위한 비루트 사용자
   - Standalone Next.js 출력
```

### 단계 3: 백엔드 Dockerfile 생성

`backend/Dockerfile` 생성:

```dockerfile
# backend/Dockerfile

FROM python:3.11-slim

WORKDIR /app

# 시스템 의존성 설치
RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# requirements.txt 복사 및 Python 의존성 설치
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 애플리케이션 코드 복사
COPY . .

# 비루트 사용자 생성
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# 포트 노출
EXPOSE 8000

# 마이그레이션 실행 및 서버 시작
CMD alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port 8000
```

표시:
```
✅ 백엔드 Dockerfile 생성됨
   - Python 3.11 slim 베이스
   - PostgreSQL 클라이언트 포함
   - 보안을 위한 비루트 사용자
   - 시작 시 마이그레이션 자동 실행
```

### 단계 4: docker-compose.yml 생성

프로젝트 루트에 `docker-compose.yml` 생성:

```yaml
version: '3.8'

services:
  # PostgreSQL 데이터베이스
  postgres:
    image: postgres:15-alpine
    container_name: figma-app-db
    environment:
      POSTGRES_USER: ${DB_USER:-appuser}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-changeme}
      POSTGRES_DB: ${DB_NAME:-appdb}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-appuser}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network

  # Redis 캐시
  redis:
    image: redis:7-alpine
    container_name: figma-app-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - app-network

  # FastAPI 백엔드
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: figma-app-backend
    environment:
      DATABASE_URL: postgresql://${DB_USER:-appuser}:${DB_PASSWORD:-changeme}@postgres:5432/${DB_NAME:-appdb}
      REDIS_URL: redis://redis:6379
      SECRET_KEY: ${SECRET_KEY:-your-secret-key-change-in-production}
      ALLOWED_ORIGINS: ${ALLOWED_ORIGINS:-http://localhost:3000}
    ports:
      - "8000:8000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./backend:/app
    networks:
      - app-network
    restart: unless-stopped

  # Next.js 프론트엔드
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: figma-app-frontend
    environment:
      NEXT_PUBLIC_API_URL: ${NEXT_PUBLIC_API_URL:-http://localhost:8000}
    ports:
      - "3000:3000"
    depends_on:
      - backend
    networks:
      - app-network
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

표시:
```
✅ docker-compose.yml 생성됨
   - 4개 서비스: PostgreSQL, Redis, 백엔드, 프론트엔드
   - 헬스 체크 구성됨
   - 네트워크 및 볼륨 설정됨
   - 자동 재시작 활성화됨
```

### 단계 5: 환경 변수 파일 생성

프로젝트 루트에 `.env.example` 생성:

```bash
# .env.example - 환경 변수 템플릿
# .env로 복사 후 실제 값 입력

# 데이터베이스
DB_USER=appuser
DB_PASSWORD=changeme_in_production
DB_NAME=appdb

# 백엔드
SECRET_KEY=generate_a_secure_random_key_here
ALLOWED_ORIGINS=http://localhost:3000,https://yourdomain.com

# 프론트엔드
NEXT_PUBLIC_API_URL=http://localhost:8000

# 프로덕션 설정 (프로덕션에서 주석 해제)
# NODE_ENV=production
# DATABASE_URL=postgresql://user:password@host:5432/db
# REDIS_URL=redis://host:6379
```

템플릿에서 `.env` 생성:
```bash
cp .env.example .env
```

`.gitignore`에 `.env` 추가:
```bash
echo ".env" >> .gitignore
```

표시:
```
✅ 환경 구성 생성됨
   - .env.example 템플릿
   - .env 파일 생성됨 (로컬 개발)
   - .env가 .gitignore에 추가됨 (보안)

⚠️ 배포 전 .env에 프로덕션 값을 설정하는 것을 잊지 마세요!
```

### 단계 6: .dockerignore 파일 업데이트

`frontend/.dockerignore` 생성:
```
node_modules
.next
.git
.env
.env.*
!.env.example
npm-debug.log
README.md
```

`backend/.dockerignore` 생성:
```
__pycache__
*.pyc
.git
.env
.env.*
!.env.example
venv
.pytest_cache
.mypy_cache
```

표시:
```
✅ .dockerignore 파일 생성됨
   - Docker 빌드에서 불필요한 파일 제외
   - 이미지 크기 최소화
```

### 단계 7: 배포 문서 생성

`docs/qa/DEPLOYMENT.md` 생성:

```markdown
# 배포 가이드

## 로컬 개발

### 사전 조건
- Docker 및 Docker Compose 설치됨
- Git 저장소 클론됨

### 설정

1. **환경 변수 구성**
   ```bash
   cp .env.example .env
   # 로컬 설정으로 .env 편집
   ```

2. **서비스 빌드 및 시작**
   ```bash
   docker compose up --build
   ```

   다음이 시작됩니다:
   - PostgreSQL (포트 5432)
   - Redis (포트 6379)
   - 백엔드 API (포트 8000)
   - 프론트엔드 (포트 3000)

3. **애플리케이션 접속**
   - 프론트엔드: http://localhost:3000
   - 백엔드 API: http://localhost:8000
   - API 문서: http://localhost:8000/docs

### 유용한 명령어

**서비스 시작**:
```bash
docker compose up
```

**백그라운드에서 시작**:
```bash
docker compose up -d
```

**서비스 중지**:
```bash
docker compose down
```

**로그 보기**:
```bash
docker compose logs -f
docker compose logs -f backend  # 백엔드만
docker compose logs -f frontend # 프론트엔드만
```

**코드 변경 후 재빌드**:
```bash
docker compose up --build
```

**데이터베이스 초기화**:
```bash
docker compose down -v  # 볼륨 삭제
docker compose up --build
```

**백엔드 마이그레이션 수동 실행**:
```bash
docker compose exec backend alembic upgrade head
```

**데이터베이스 접속**:
```bash
docker compose exec postgres psql -U appuser -d appdb
```

## 프로덕션 배포

### 사전 조건
- 프로덕션 서버에 Docker 및 Docker Compose
- 도메인 이름 구성됨
- SSL/TLS 인증서 (Let's Encrypt 권장)

### 설정

1. **저장소 클론**
   ```bash
   git clone <repository-url>
   cd <repository>
   ```

2. **프로덕션 환경 구성**
   ```bash
   cp .env.example .env
   nano .env
   ```

   다음을 업데이트:
   - `DB_PASSWORD`: 강력한 랜덤 비밀번호
   - `SECRET_KEY`: `openssl rand -hex 32`로 생성
   - `ALLOWED_ORIGINS`: 프로덕션 도메인
   - `NEXT_PUBLIC_API_URL`: 프로덕션 API URL

3. **빌드 및 시작**
   ```bash
   docker compose -f docker-compose.yml up -d --build
   ```

4. **서비스 확인**
   ```bash
   docker compose ps
   docker compose logs
   ```

   모든 서비스가 "healthy" 상태를 표시해야 합니다.

5. **애플리케이션 테스트**
   - 도메인 방문
   - 로그인 흐름 테스트
   - API 연결 확인

### SSL/TLS 설정 (권장)

Let's Encrypt를 사용하는 역방향 프록시 (nginx 또는 Traefik):

```yaml
# docker-compose.prod.yml (nginx 예시)
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - frontend
      - backend
```

### 헬스 체크

**백엔드 헬스 엔드포인트**:
```bash
curl http://localhost:8000/health
```

예상 응답: `{"status": "healthy"}`

**프론트엔드 헬스 체크**:
```bash
curl -I http://localhost:3000
```

예상 응답: HTTP 200

### 모니터링

**서비스 상태 확인**:
```bash
docker compose ps
```

**리소스 사용량**:
```bash
docker stats
```

**로그**:
```bash
docker compose logs -f --tail=100
```

### 백업

**데이터베이스 백업**:
```bash
docker compose exec postgres pg_dump -U appuser appdb > backup.sql
```

**데이터베이스 복원**:
```bash
cat backup.sql | docker compose exec -T postgres psql -U appuser appdb
```

### 업데이트

1. 최신 코드 가져오기:
   ```bash
   git pull origin main
   ```

2. 재빌드 및 재시작:
   ```bash
   docker compose up -d --build
   ```

3. 마이그레이션 실행:
   ```bash
   docker compose exec backend alembic upgrade head
   ```

### 문제 해결

**서비스가 시작되지 않는 경우**:
- 로그 확인: `docker compose logs`
- `.env`의 환경 변수 확인
- 포트 3000, 8000, 5432, 6379가 사용 중이지 않은지 확인

**데이터베이스 연결 오류**:
- PostgreSQL이 정상인지 확인: `docker compose ps`
- 백엔드 환경에서 DATABASE_URL 확인
- 마이그레이션 실행 확인: `docker compose exec backend alembic current`

**프론트엔드가 백엔드에 도달할 수 없는 경우**:
- 프론트엔드 환경에서 NEXT_PUBLIC_API_URL 확인
- 백엔드의 ALLOWED_ORIGINS에 프론트엔드 URL이 포함되어 있는지 확인
- 백엔드 직접 테스트: `curl http://localhost:8000/health`

**빌드 실패**:
- Docker 캐시 초기화: `docker system prune -a`
- .dockerignore 파일 확인
- Dockerfile 문법 확인

## 보안 체크리스트

프로덕션 배포 전:
- [ ] 모든 기본 비밀번호 변경
- [ ] 보안 SECRET_KEY 생성
- [ ] HTTPS (SSL/TLS) 활성화
- [ ] ALLOWED_ORIGINS를 프로덕션 도메인으로만 설정
- [ ] 노출된 포트 검토 및 제한
- [ ] Docker 컨테이너 로깅 활성화
- [ ] 자동 백업 설정
- [ ] 방화벽 규칙 구성
- [ ] 프로덕션에서 비밀 관리 사용 (.env 대신)

## 성능 최적화

- Docker 멀티 스테이지 빌드 사용 (이미 구성됨)
- API 응답에 Redis 캐싱 활성화
- PostgreSQL 연결 풀링 구성
- 정적 자산에 CDN 사용
- nginx에서 gzip 압축 활성화
- Prometheus + Grafana로 모니터링 (선택 사항)

---

**문제나 질문이 있는 경우 기본 문서를 참조하거나 개발 팀에 문의하세요.**
```

표시:
```
✅ DEPLOYMENT.md 생성됨
   - 로컬 개발 가이드
   - 프로덕션 배포 가이드
   - 문제 해결 섹션
   - 보안 체크리스트
```

### 단계 8: 로컬 배포 테스트

로컬에서 배포 설정 테스트:

```
🧪 로컬 배포 테스트 중...
```

**단계**:
1. 컨테이너 빌드:
   ```bash
   docker compose build
   ```

2. 서비스 시작:
   ```bash
   docker compose up -d
   ```

3. 헬스 체크 대기:
   ```bash
   docker compose ps
   ```

4. 서비스 확인:
   ```bash
   # 백엔드 헬스
   curl http://localhost:8000/health

   # 프론트엔드 로드
   curl -I http://localhost:3000

   # 데이터베이스 접근 가능
   docker compose exec postgres pg_isready -U appuser
   ```

5. 스모크 테스트:
   - 브라우저에서 http://localhost:3000 열기
   - 홈페이지 로드 확인
   - 로그인 흐름 테스트
   - API 호출 작동 확인

결과 표시:
```
📊 배포 테스트 결과
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ 빌드:
   - 프론트엔드 이미지 빌드 성공
   - 백엔드 이미지 빌드 성공

✅ 서비스:
   - PostgreSQL: 실행 중 (정상)
   - Redis: 실행 중 (정상)
   - 백엔드: 실행 중 (정상)
   - 프론트엔드: 실행 중

✅ 연결성:
   - 백엔드 헬스: 정상 (200)
   - 프론트엔드: 정상 (200)
   - 데이터베이스: 정상 (연결 수락)
   - 프론트엔드 → 백엔드 API: 정상

✅ 스모크 테스트:
   - 홈페이지 로드됨
   - 로그인 흐름 작동
   - API 호출 성공

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

배포 설정이 올바르게 작동합니다!
```

문제 발견 시:
```
❌ 배포 테스트 실패

문제: 백엔드가 데이터베이스에 연결할 수 없음
오류: psycopg2.OperationalError: 서버에 연결할 수 없음

진단: docker-compose.yml의 DATABASE_URL이 잘못됨

수정: 환경 변수 업데이트 중...

재테스트 중...

✅ 수정됨. 모든 서비스 이제 정상.
```

### 단계 9: 검증 (게이트 6)

최종 배포 준비 체크리스트 실행:

```markdown
## 게이트 6: 배포 준비 체크리스트

### Docker 구성
- [x] frontend/Dockerfile 생성됨
- [x] backend/Dockerfile 생성됨
- [x] docker-compose.yml 생성됨
- [x] 멀티 스테이지 빌드 사용됨 (최적화된 이미지)
- [x] 헬스 체크 구성됨
- [x] 컨테이너에 비루트 사용자 (보안)

### 환경 구성
- [x] .env.example 생성됨
- [x] .env 생성됨 (로컬 개발)
- [x] .env가 .gitignore에 있음 (보안)
- [x] 모든 필수 변수 문서화됨

### Docker Ignore 파일
- [x] frontend/.dockerignore 생성됨
- [x] backend/.dockerignore 생성됨

### 문서화
- [x] docs/qa/DEPLOYMENT.md 생성됨
- [x] 로컬 개발 가이드 포함됨
- [x] 프로덕션 배포 가이드 포함됨
- [x] 문제 해결 섹션 포함됨
- [x] 보안 체크리스트 포함됨

### 테스트
- [x] docker compose up --build 성공
- [x] 모든 컨테이너 실행 중:
  - [x] postgres (정상)
  - [x] redis (정상)
  - [x] backend (정상)
  - [x] frontend (실행 중)
- [x] 프론트엔드 접근 가능 (포트 3000)
- [x] 백엔드 접근 가능 (포트 8000)
- [x] 백엔드 → 데이터베이스 연결 작동
- [x] 프론트엔드 → 백엔드 API 호출 작동
- [x] 스모크 테스트 통과 (로그인 흐름)

### 프로덕션 준비
- [x] 환경 변수 템플릿 제공됨
- [x] 보안 경고 문서화됨
- [x] 백업 지침 제공됨
- [x] 업데이트 절차 문서화됨
```

### 단계 10: 테스트 환경 정리

테스트 컨테이너 중지:
```bash
docker compose down
```

표시:
```
🧹 테스트 환경 정리 중...
   - 컨테이너 중지됨
   - 네트워크 제거됨
   - 볼륨 보존됨 (다음 실행을 위해)

✅ 테스트 환경 정리됨
```

### 단계 11: 최종 요약

완료 요약 제시:

```
🎉 배포 설정 완료!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📦 생성된 파일:
   ✓ frontend/Dockerfile
   ✓ backend/Dockerfile
   ✓ docker-compose.yml
   ✓ .env.example
   ✓ .env (로컬)
   ✓ frontend/.dockerignore
   ✓ backend/.dockerignore
   ✓ docs/qa/DEPLOYMENT.md

✅ 로컬에서 배포 테스트됨:
   - 모든 서비스 성공적으로 시작됨
   - 헬스 체크 통과
   - 프론트엔드 ↔ 백엔드 통합 작동
   - 스모크 테스트 통과

📋 다음 단계:

   로컬 개발:
   1. docker compose up
   2. http://localhost:3000 방문

   프로덕션 배포:
   1. docs/qa/DEPLOYMENT.md 검토
   2. 프로덕션 .env 파일 구성
   3. SSL/TLS 설정 (nginx + Let's Encrypt)
   4. 다음으로 배포: docker compose up -d --build
   5. 로그 모니터링: docker compose logs -f

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🏁 FIGMA-TO-APP 워크플로우 완료!

이제 완전한 풀스택 애플리케이션이 준비되었습니다:
✓ Figma 디자인 분석됨
✓ PRD 문서화됨
✓ DDD 아키텍처 설계됨
✓ 프론트엔드 + 백엔드 구현됨
✓ 모든 테스트 통과
✓ QA 검증됨
✓ 배포 구성됨

애플리케이션이 배포 준비되었습니다! 🚀

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 종료 기준 (게이트 6: 배포 준비)

이 스킬은 다음 조건 충족 시 완료:
- [x] `frontend/Dockerfile` 생성됨
- [x] `backend/Dockerfile` 생성됨
- [x] `docker-compose.yml` 생성됨
- [x] `.env.example` 생성됨
- [x] `.dockerignore` 파일 생성됨
- [x] `docs/qa/DEPLOYMENT.md` 생성됨
- [x] `docker compose up --build` 성공
- [x] 모든 컨테이너 실행 중 및 정상:
  - [x] PostgreSQL 컨테이너
  - [x] Redis 컨테이너
  - [x] 백엔드 컨테이너
  - [x] 프론트엔드 컨테이너
- [x] 프론트엔드 접근 가능 (http://localhost:3000)
- [x] 백엔드 접근 가능 (http://localhost:8000)
- [x] 프론트엔드 → 백엔드 API 통신 작동
- [x] 스모크 테스트 통과 (로그인 흐름 작동)
- [x] 환경 변수 문서화됨
- [x] 프로덕션 배포 가이드 제공됨

---

## 사용되는 에이전트

- **backend-implementer** (커스텀): Docker 구성 전문 지식
- **Writer** (표준): 문서 작성

---

## 오류 처리

### Docker 빌드 실패
```
❌ 오류: 프론트엔드 Docker 빌드 실패

오류: 'next' 모듈을 찾을 수 없음

진단: 의존성이 올바르게 복사되지 않음

수정: Dockerfile COPY 명령 업데이트 중...

재빌드 중...

✅ 빌드 성공
```

### 컨테이너 헬스 체크 실패
```
❌ 오류: PostgreSQL 컨테이너 비정상

헬스 체크 실패: pg_isready가 오류 반환

진단: 데이터베이스 초기화가 아직 진행 중

조치: 초기화 대기 중...

✅ PostgreSQL 이제 정상
```

### 네트워크 문제
```
❌ 오류: 프론트엔드가 백엔드에 도달할 수 없음

오류: fetch 실패 - 네트워크 오류

진단: NEXT_PUBLIC_API_URL이 올바르게 설정되지 않음

수정: docker-compose.yml 환경 업데이트 중...

✅ 통신 작동
```

---

## 사용자를 위한 팁

1. **로컬에서 먼저 테스트**: 프로덕션 전에 항상 로컬에서 배포 테스트
2. **보안**: 프로덕션 배포 전 모든 기본 비밀번호 변경
3. **백업**: 프로덕션을 위한 자동 데이터베이스 백업 설정
4. **모니터링**: Docker 로그를 사용하여 애플리케이션 상태 모니터링
5. **업데이트**: 제로 다운타임 업데이트를 위해 DEPLOYMENT.md의 업데이트 절차 준수

---

## 관련 스킬

- **이전**: `/qa-verify` - QA 검증 (먼저 완료 필요)
- **다음**: 없음 (워크플로우의 마지막 단계)
- **시리즈**: Figma-to-App 워크플로우의 6/6

---

## 참고 사항

- Docker Compose는 개발 및 소규모 프로덕션에 이상적
- 대규모 프로덕션은 Kubernetes 오케스트레이션 고려
- SSL/TLS 설정은 권장되지만 포함되지 않음 (다양한 변형)
- 데이터베이스 마이그레이션은 백엔드 컨테이너 시작 시 자동 실행
- 볼륨은 컨테이너 재시작 간에 데이터 유지
- 헬스 체크는 의존하는 서비스가 시작되기 전에 서비스가 준비되었는지 확인
