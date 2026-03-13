# Skill: Deploy Setup

**Name**: `deploy-setup`
**Description**: Configure Docker deployment environment for fullstack application
**Category**: Figma-to-App Workflow
**User-invocable**: Yes

---

## Purpose

Sets up a complete Docker Compose deployment environment for the fullstack application, including Dockerfiles for frontend and backend, docker-compose.yml for orchestration, environment variable configuration, and deployment documentation.

---

## Usage

```
/deploy-setup
```

**Prerequisites**: Must have completed `/qa-verify` first.

---

## Pre-conditions (Entry Gate)

Before starting:
- [x] GATE 5 passed: QA approved
- [x] Frontend and backend code complete and tested
- [x] All tests passing
- [x] No critical bugs

---

## Execution Flow

### Step 1: Initialize

Display welcome message:

```
🐳 Deployment Setup Starting
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This skill will configure Docker deployment:
1. Create Dockerfile for frontend (Next.js)
2. Create Dockerfile for backend (FastAPI)
3. Create docker-compose.yml (full stack)
4. Configure environment variables
5. Generate deployment documentation
6. Test deployment locally

Estimated time: 15-20 minutes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 2: Create Frontend Dockerfile

Create `frontend/Dockerfile`:

```dockerfile
# frontend/Dockerfile
# Multi-stage build for Next.js

# Stage 1: Dependencies
FROM node:18-alpine AS deps
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

# Stage 2: Builder
FROM node:18-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Build Next.js app
RUN npm run build

# Stage 3: Runner
FROM node:18-alpine AS runner
WORKDIR /app

ENV NODE_ENV production

# Create non-root user
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copy built app
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

Update `frontend/next.config.js`:
```javascript
module.exports = {
  output: 'standalone', // Enable standalone output for Docker
}
```

Display:
```
✅ Frontend Dockerfile created
   - Multi-stage build for optimal size
   - Non-root user for security
   - Standalone Next.js output
```

### Step 3: Create Backend Dockerfile

Create `backend/Dockerfile`:

```dockerfile
# backend/Dockerfile

FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Expose port
EXPOSE 8000

# Run migrations and start server
CMD alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Display:
```
✅ Backend Dockerfile created
   - Python 3.11 slim base
   - PostgreSQL client included
   - Non-root user for security
   - Auto-runs migrations on start
```

### Step 4: Create docker-compose.yml

Create `docker-compose.yml` at project root:

```yaml
version: '3.8'

services:
  # PostgreSQL Database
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

  # Redis Cache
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

  # FastAPI Backend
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

  # Next.js Frontend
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

Display:
```
✅ docker-compose.yml created
   - 4 services: PostgreSQL, Redis, Backend, Frontend
   - Health checks configured
   - Networks and volumes set up
   - Auto-restart enabled
```

### Step 5: Create Environment Variable Files

Create `.env.example` at project root:

```bash
# .env.example - Template for environment variables
# Copy to .env and fill in actual values

# Database
DB_USER=appuser
DB_PASSWORD=changeme_in_production
DB_NAME=appdb

# Backend
SECRET_KEY=generate_a_secure_random_key_here
ALLOWED_ORIGINS=http://localhost:3000,https://yourdomain.com

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:8000

# Production settings (uncomment for production)
# NODE_ENV=production
# DATABASE_URL=postgresql://user:password@host:5432/db
# REDIS_URL=redis://host:6379
```

Create `.env` from template:
```bash
cp .env.example .env
```

Add `.env` to `.gitignore`:
```bash
echo ".env" >> .gitignore
```

Display:
```
✅ Environment configuration created
   - .env.example template
   - .env file created (local development)
   - .env added to .gitignore (security)

⚠️ Remember to set production values in .env before deployment!
```

### Step 6: Update .dockerignore Files

Create `frontend/.dockerignore`:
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

Create `backend/.dockerignore`:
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

Display:
```
✅ .dockerignore files created
   - Excludes unnecessary files from Docker build
   - Reduces image size
```

### Step 7: Create Deployment Documentation

Create `docs/qa/DEPLOYMENT.md`:

```markdown
# Deployment Guide

## Local Development

### Prerequisites
- Docker and Docker Compose installed
- Git repository cloned

### Setup

1. **Configure Environment Variables**
   ```bash
   cp .env.example .env
   # Edit .env with your local settings
   ```

2. **Build and Start Services**
   ```bash
   docker compose up --build
   ```

   This will start:
   - PostgreSQL on port 5432
   - Redis on port 6379
   - Backend API on port 8000
   - Frontend on port 3000

3. **Access Application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8000
   - API Docs: http://localhost:8000/docs

### Useful Commands

**Start services**:
```bash
docker compose up
```

**Start in background**:
```bash
docker compose up -d
```

**Stop services**:
```bash
docker compose down
```

**View logs**:
```bash
docker compose logs -f
docker compose logs -f backend  # Backend only
docker compose logs -f frontend # Frontend only
```

**Rebuild after code changes**:
```bash
docker compose up --build
```

**Reset database**:
```bash
docker compose down -v  # Removes volumes
docker compose up --build
```

**Run backend migrations manually**:
```bash
docker compose exec backend alembic upgrade head
```

**Access database**:
```bash
docker compose exec postgres psql -U appuser -d appdb
```

## Production Deployment

### Prerequisites
- Docker and Docker Compose on production server
- Domain name configured
- SSL/TLS certificates (Let's Encrypt recommended)

### Setup

1. **Clone Repository**
   ```bash
   git clone <repository-url>
   cd <repository>
   ```

2. **Configure Production Environment**
   ```bash
   cp .env.example .env
   nano .env
   ```

   Update the following:
   - `DB_PASSWORD`: Strong random password
   - `SECRET_KEY`: Generate with `openssl rand -hex 32`
   - `ALLOWED_ORIGINS`: Your production domain
   - `NEXT_PUBLIC_API_URL`: Your production API URL

3. **Build and Start**
   ```bash
   docker compose -f docker-compose.yml up -d --build
   ```

4. **Verify Services**
   ```bash
   docker compose ps
   docker compose logs
   ```

   All services should show "healthy" status.

5. **Test Application**
   - Visit your domain
   - Test login flow
   - Verify API connectivity

### SSL/TLS Setup (Recommended)

Use a reverse proxy (nginx or Traefik) with Let's Encrypt:

```yaml
# docker-compose.prod.yml (example with nginx)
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

### Health Checks

**Backend health endpoint**:
```bash
curl http://localhost:8000/health
```

Expected: `{"status": "healthy"}`

**Frontend health check**:
```bash
curl -I http://localhost:3000
```

Expected: HTTP 200

### Monitoring

**Check service status**:
```bash
docker compose ps
```

**Resource usage**:
```bash
docker stats
```

**Logs**:
```bash
docker compose logs -f --tail=100
```

### Backup

**Database backup**:
```bash
docker compose exec postgres pg_dump -U appuser appdb > backup.sql
```

**Restore database**:
```bash
cat backup.sql | docker compose exec -T postgres psql -U appuser appdb
```

### Updates

1. Pull latest code:
   ```bash
   git pull origin main
   ```

2. Rebuild and restart:
   ```bash
   docker compose up -d --build
   ```

3. Run migrations:
   ```bash
   docker compose exec backend alembic upgrade head
   ```

### Troubleshooting

**Services won't start**:
- Check logs: `docker compose logs`
- Check environment variables in `.env`
- Ensure ports 3000, 8000, 5432, 6379 are not in use

**Database connection errors**:
- Verify PostgreSQL is healthy: `docker compose ps`
- Check DATABASE_URL in backend environment
- Ensure migrations ran: `docker compose exec backend alembic current`

**Frontend can't reach backend**:
- Verify NEXT_PUBLIC_API_URL in frontend environment
- Check ALLOWED_ORIGINS in backend includes frontend URL
- Test backend directly: `curl http://localhost:8000/health`

**Build failures**:
- Clear Docker cache: `docker system prune -a`
- Check .dockerignore files
- Verify Dockerfile syntax

## Security Checklist

Before production deployment:
- [ ] Change all default passwords
- [ ] Generate secure SECRET_KEY
- [ ] Enable HTTPS (SSL/TLS)
- [ ] Set ALLOWED_ORIGINS to production domain only
- [ ] Review and restrict exposed ports
- [ ] Enable Docker container logging
- [ ] Set up automated backups
- [ ] Configure firewall rules
- [ ] Use secrets management (not .env) for production

## Performance Optimization

- Use Docker multi-stage builds (already configured)
- Enable Redis caching for API responses
- Configure PostgreSQL connection pooling
- Use CDN for static assets
- Enable gzip compression in nginx
- Monitor with Prometheus + Grafana (optional)

---

**For issues or questions, refer to the main documentation or contact the development team.**
```

Display:
```
✅ DEPLOYMENT.md created
   - Local development guide
   - Production deployment guide
   - Troubleshooting section
   - Security checklist
```

### Step 8: Test Local Deployment

Test the deployment setup locally:

```
🧪 Testing local deployment...
```

**Steps**:
1. Build containers:
   ```bash
   docker compose build
   ```

2. Start services:
   ```bash
   docker compose up -d
   ```

3. Wait for health checks:
   ```bash
   docker compose ps
   ```

4. Verify services:
   ```bash
   # Backend health
   curl http://localhost:8000/health

   # Frontend loads
   curl -I http://localhost:3000

   # Database accessible
   docker compose exec postgres pg_isready -U appuser
   ```

5. Run smoke test:
   - Open browser to http://localhost:3000
   - Verify homepage loads
   - Test login flow
   - Verify API calls work

Display results:
```
📊 Deployment Test Results
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Build:
   - Frontend image built successfully
   - Backend image built successfully

✅ Services:
   - PostgreSQL: Running (healthy)
   - Redis: Running (healthy)
   - Backend: Running (healthy)
   - Frontend: Running

✅ Connectivity:
   - Backend health: OK (200)
   - Frontend: OK (200)
   - Database: OK (accepting connections)
   - Frontend → Backend API: OK

✅ Smoke Test:
   - Homepage loads
   - Login flow works
   - API calls succeed

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Deployment setup is working correctly!
```

If issues found:
```
❌ Deployment Test Failed

Issue: Backend cannot connect to database
Error: psycopg2.OperationalError: could not connect to server

Diagnosis: DATABASE_URL incorrect in docker-compose.yml

Fix: Updating environment variable...

Re-testing...

✅ Fixed. All services now healthy.
```

### Step 9: Validation (GATE 6)

Run final deployment readiness checklist:

```markdown
## GATE 6: Deployment Ready Checklist

### Docker Configuration
- [x] frontend/Dockerfile created
- [x] backend/Dockerfile created
- [x] docker-compose.yml created
- [x] Multi-stage builds used (optimized images)
- [x] Health checks configured
- [x] Non-root users in containers (security)

### Environment Configuration
- [x] .env.example created
- [x] .env created (local development)
- [x] .env in .gitignore (security)
- [x] All required variables documented

### Docker Ignore Files
- [x] frontend/.dockerignore created
- [x] backend/.dockerignore created

### Documentation
- [x] docs/qa/DEPLOYMENT.md created
- [x] Local development guide included
- [x] Production deployment guide included
- [x] Troubleshooting section included
- [x] Security checklist included

### Testing
- [x] docker compose up --build succeeds
- [x] All containers running:
  - [x] postgres (healthy)
  - [x] redis (healthy)
  - [x] backend (healthy)
  - [x] frontend (running)
- [x] Frontend accessible (port 3000)
- [x] Backend accessible (port 8000)
- [x] Backend → Database connection works
- [x] Frontend → Backend API calls work
- [x] Smoke test passes (login flow)

### Production Readiness
- [x] Environment variable template provided
- [x] Security warnings documented
- [x] Backup instructions provided
- [x] Update procedure documented
```

### Step 10: Cleanup Test Environment

Stop the test containers:
```bash
docker compose down
```

Display:
```
🧹 Cleaning up test environment...
   - Containers stopped
   - Network removed
   - Volumes preserved (for next run)

✅ Test environment cleaned
```

### Step 11: Final Summary

Present completion summary:

```
🎉 Deployment Setup Complete!
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📦 Generated Files:
   ✓ frontend/Dockerfile
   ✓ backend/Dockerfile
   ✓ docker-compose.yml
   ✓ .env.example
   ✓ .env (local)
   ✓ frontend/.dockerignore
   ✓ backend/.dockerignore
   ✓ docs/qa/DEPLOYMENT.md

✅ Deployment Tested Locally:
   - All services start successfully
   - Health checks passing
   - Frontend ↔ Backend integration working
   - Smoke test passed

📋 Next Steps:

   For local development:
   1. docker compose up
   2. Visit http://localhost:3000

   For production deployment:
   1. Review docs/qa/DEPLOYMENT.md
   2. Configure production .env file
   3. Set up SSL/TLS (nginx + Let's Encrypt)
   4. Deploy with: docker compose up -d --build
   5. Monitor logs: docker compose logs -f

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🏁 FIGMA-TO-APP WORKFLOW COMPLETE!

You now have a fully functional fullstack application:
✓ Figma design analyzed
✓ PRD documented
✓ DDD architecture designed
✓ Frontend + Backend implemented
✓ All tests passing
✓ QA verified
✓ Deployment configured

Your application is ready for deployment! 🚀

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Exit Criteria (GATE 6: Deployment Ready)

This skill is complete when:
- [x] `frontend/Dockerfile` created
- [x] `backend/Dockerfile` created
- [x] `docker-compose.yml` created
- [x] `.env.example` created
- [x] `.dockerignore` files created
- [x] `docs/qa/DEPLOYMENT.md` created
- [x] `docker compose up --build` succeeds
- [x] All containers running and healthy:
  - [x] PostgreSQL container
  - [x] Redis container
  - [x] Backend container
  - [x] Frontend container
- [x] Frontend accessible (http://localhost:3000)
- [x] Backend accessible (http://localhost:8000)
- [x] Frontend → Backend API communication working
- [x] Smoke test passed (login flow works)
- [x] Environment variables documented
- [x] Production deployment guide provided

---

## Agents Used

- **backend-implementer** (custom): Docker configuration expertise
- **Writer** (standard): Documentation writing

---

## Error Handling

### Docker Build Failure
```
❌ Error: Frontend Docker build failed

Error: Cannot find module 'next'

Diagnosis: Dependencies not copied correctly

Fix: Updating Dockerfile COPY instruction...

Re-building...

✅ Build successful
```

### Container Health Check Failure
```
❌ Error: PostgreSQL container unhealthy

Health check failing: pg_isready returns error

Diagnosis: Database initialization still in progress

Action: Waiting for initialization...

✅ PostgreSQL now healthy
```

### Network Issues
```
❌ Error: Frontend cannot reach backend

Error: fetch failed - Network error

Diagnosis: NEXT_PUBLIC_API_URL not set correctly

Fix: Updating docker-compose.yml environment...

✅ Communication working
```

---

## Tips for Users

1. **Test Locally First**: Always test deployment locally before production
2. **Security**: Change all default passwords before production deployment
3. **Backups**: Set up automated database backups for production
4. **Monitoring**: Use Docker logs to monitor application health
5. **Updates**: Follow the update procedure in DEPLOYMENT.md for zero-downtime updates

---

## Related Skills

- **Previous**: `/qa-verify` - QA verification (must complete first)
- **Next**: None (final step in workflow)
- **Series**: Part 6 of 6 in Figma-to-App workflow

---

## Notes

- Docker Compose is ideal for development and small-scale production
- For large-scale production, consider Kubernetes orchestration
- SSL/TLS setup is recommended but not included (many variations)
- Database migrations run automatically on backend container start
- Volumes persist data between container restarts
- Health checks ensure services are ready before dependent services start
