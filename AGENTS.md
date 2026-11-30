# AGENTS.md

Guidance for AI agents working in this repository. `README.md` is the source of truth for product scope, architecture, and conventions; keep changes consistent with it.

## Project overview

- Direct-booking platform for homestays and short-term rentals, covering the full stay lifecycle: listing → search → booking → payment → check-in/check-out → housekeeping → review.
- Target stack:
  - **Backend:** Java 17, Spring Boot 3.x, Spring Web MVC, Spring Security, Spring Data JPA, PostgreSQL + Flyway, Redis, AWS S3, JWT/RBAC, Springdoc OpenAPI.
  - **Frontend:** React, Vite, TypeScript, Tailwind CSS, React Router, TanStack Query.
  - **Infra:** Docker Compose, GitHub Actions, Nginx, AWS EC2, Vercel or S3 + CloudFront.
- Monorepo layout: `backend/`, `frontend/`, `deploy/`, `docs/`, plus root `docker-compose.yml` and `.env.example`.
- Backend is a modular monolith, packaged by feature: `common`, `user`, `listing`, `availability`, `booking`, `payment`, `review`, `housekeeping`, `maintenance`, `notification`, `storage`, `admin`. Within each feature follow Controller → Service → Repository.
- Module rules (see `docs/architecture.md`): `common` must not import feature packages; cross-module access goes through `api`/`service` interfaces and `dto` only, never another module's `repository`/`entity`.
- Core roles: Guest, Host, Housekeeper, Technician, Support, Admin.

## Build and test commands

Prerequisites: Java 17, Maven 3.9+ (use `./mvnw`) or Gradle 8+, Node 20+, Docker.

```bash
# Local setup
cp .env.example .env
docker compose up -d postgres redis

# Backend (http://localhost:8080)
cd backend && ./mvnw spring-boot:run -Dspring-boot.run.profiles=dev

# Frontend (http://localhost:5173)
cd frontend && npm install && npm run dev

# Everything via Docker
docker compose up --build
```

```bash
# Build
cd backend && ./mvnw clean package
cd frontend && npm run build

# Test
cd backend && ./mvnw test
cd frontend && npm run test && npm run lint
npx playwright test
```

- API base URL: `/api/v1`. Swagger UI: `http://localhost:8080/swagger-ui/index.html`.
- Flyway migrations live in `backend/src/main/resources/db/migration`. Never edit an applied migration; add a new versioned file.
- Config comes from environment variables via `.env` / `application-{dev,prod}.yml`; do not hardcode secrets or environment URLs.

## Code style

**Backend**
- Java 17. Use constructor injection, never field injection.
- Keep controllers thin: validation + mapping only; business logic belongs in services. Annotate write service methods with `@Transactional`.
- Expose DTOs, never JPA entities, from controllers. Validate requests with `jakarta.validation`; handle errors centrally with `@RestControllerAdvice` and a consistent error response shape.
- Use `BigDecimal` for money (never `double`), `Instant`/UTC for timestamps, and enums for states such as the booking lifecycle (`PENDING_PAYMENT`, `CONFIRMED`, `CHECKED_IN`, `COMPLETED`, `CANCELLED`, `EXPIRED`).
- Use Spring Data JPA repositories and parameterized queries; no string-concatenated SQL.
- Reuse shared helpers in `common/` (config, exception, security, util) instead of duplicating them per feature.

**Frontend**
- TypeScript strict mode; function components and hooks only.
- Organize by feature under `src/features/` (auth, search, listing, booking, host, admin); shared UI and utilities under `src/shared/`.
- Server state belongs to TanStack Query; avoid duplicating it in local component state.
- Use Tailwind utility classes; centralize the API client and keep its types in sync with the backend contract.

**General**
- Code, identifiers, and comments in English; user-facing copy in Vietnamese (the product is Vietnamese-facing). Keep text consistent with existing screens.
- Java: 4-space indentation. TypeScript: 2 spaces. Format/lint before committing.

## Testing instructions

- Backend: JUnit 5 + Mockito for unit tests; Testcontainers for PostgreSQL/Redis integration tests.
- Frontend: component tests plus Playwright E2E for critical journeys.
- Prioritize coverage of: booking pricing and cancellation policy, availability and double-booking concurrency, payment webhook idempotency, RBAC (guest/host/admin), and automatic housekeeping task creation after checkout.
- New behavior should include at least a unit test or a documented manual test case. Update `docs/api-spec.md` and `docs/erd.md` when the API or schema changes.
- Definition of Done: acceptance criteria met, tests pass, code reviewed, docs updated, no serious defects.

## Security considerations

- Never commit `.env`, credentials, tokens, or private keys. Keep `.env.example` in sync with required variables.
- Auth: short-lived JWT access tokens (15 min) plus refresh tokens (7 days); enforce RBAC server-side, not only in the UI.
- Hash passwords with a strong adaptive algorithm (BCrypt/Argon2); store OTPs hashed in Redis with TTL and rate limiting.
- Payment webhooks: verify provider signatures and process idempotently; never trust client-supplied amounts or statuses.
- S3: bucket private, uploads via short-lived presigned URLs, no AWS keys in the client or repo. On EC2, use an IAM role; serve media via CloudFront or presigned GET URLs.
- Prevent double-booking at the database level with a unique constraint on `(listing_id, stay_date)` and transactional writes; expire booking holds after 15 minutes.
- Validate and authorize every request; restrict CORS to known origins; rate-limit auth and OTP endpoints; do not log PII, tokens, or card data.
- Use `ddl-auto=validate`/`none` in production and manage schema only through Flyway.

## Commits and pull requests

- Branch from `develop`; target pull requests at `develop` (`main` is the release branch).
- Follow Conventional Commits: `<type>(<scope>): <summary>` with types `feat`, `fix`, `refactor`, `chore`, `docs`, `test` (e.g. `feat(booking): expire unpaid holds after 15 minutes`). One logical change per commit.
- Do not commit `node_modules/`, `target/`, `dist/`, `.env`, coverage output, or IDE files.
- PR description: what changed, why, how it was verified, and a link to the spec/issue. CI (build, lint, test) must pass before merge.
- Spec-driven work uses the `/speckit-*` skills and `.specify/`; keep feature specs, plans, and tasks under `specs/`.

## Deployment

- **Backend (EC2):** `./mvnw clean package -DskipTests` → upload the JAR → systemd service `homestay-api` → Nginx reverse proxy with HTTPS (certbot). Health check: `GET /actuator/health`. Attach an IAM role for S3 instead of storing access keys.
- **Frontend:** Vercel, or S3 + CloudFront with SPA fallback (`403/404` → `index.html`). Set `VITE_API_BASE_URL` per environment.
- **Database:** PostgreSQL 15+ (local Docker or Amazon RDS); Redis 7+ (local Docker or ElastiCache). Do not expose PostgreSQL/Redis ports publicly.
- Run Flyway migrations during deploy/startup and take a backup before schema changes. Verify `/actuator/health` after every deploy.
- Details and scripts: `deploy/nginx/`, `deploy/systemd/`, `deploy/scripts/deploy.sh`, and the deployment sections of `README.md`.
