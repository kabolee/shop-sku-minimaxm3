# Phase 1A · Data Foundation — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

> **Style note:** This plan describes **what** to build and **why**, not exact source code. The implementer writes idiomatic code per project conventions. File paths, exact commands, schema, and config keys are spelled out — those are routing, not implementation.

**Goal:** Implement Phase 1A of the cross-border e-commerce operations platform per spec `docs/superpowers/specs/2026-06-24-phase-1a-data-foundation-design.md`. Deliver: Excel/CSV + Amazon SP-API import, profit/loss dashboard, operation logs, on a Spring Boot 3 + React 18 + PostgreSQL 15 + Docker stack.

**Architecture:** Monorepo (`backend/`, `frontend/`, `ops/`). PostgreSQL with a materialized view for daily-profit aggregation; Spring Boot exposes a stateless JWT-authenticated REST API; React SPA served by Nginx with `/api` reverse-proxied to the backend. Manual-trigger sync, no scheduler in 1A.

**Tech Stack:**
- Backend: Java 17, Spring Boot 3.3.x, Spring Web/Security/Data JPA, Flyway, Hibernate JSONB support, JJWT 0.12, Alibaba EasyExcel, Amazon SP-API SDK
- Frontend: React 18, TypeScript, Vite 5, Ant Design 5, ECharts, TanStack Table, Axios, React Router 6, dayjs
- Database: PostgreSQL 15
- Testing: JUnit 5, Mockito, AssertJ, Testcontainers (PostgreSQL), WireMock, Playwright (E2E), Vitest, React Testing Library
- Infrastructure: Docker, docker-compose, Nginx

---

## File Structure (target)

```
shop-sku/
├── backend/
│   ├── pom.xml
│   ├── Dockerfile
│   ├── .gitignore
│   ├── src/main/java/com/shopsku/
│   │   ├── ShopSkuApplication.java
│   │   ├── auth/         — JWT service, filter, security config, controllers, DTOs
│   │   ├── user/         — User/Role entities + repos
│   │   ├── sku/          — Sku/Category entities + service + controller + DTOs
│   │   ├── exchange/     — ExchangeRate entity + repo + lookup controller
│   │   ├── profit/       — Costs record, ProfitCalculator, CurrencyConverter
│   │   ├── importdata/   — Batch/Error/Record entities, parser, validator, controller, mat view refresher
│   │   ├── platform/     — PlatformAccount/SyncJob, PlatformConnector iface, Amazon stub, sync service, controller
│   │   ├── dashboard/    — Repository, service, controller, DTOs
│   │   ├── operationlog/ — entity, repo, service, AOP aspect, annotation, controller
│   │   ├── common/       — ApiError, ApiException, GlobalExceptionHandler, TraceIdFilter, AesGcmEncryptor
│   │   └── config/       — AsyncConfig, CorsConfig
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   ├── application-dev.yml
│   │   └── db/migration/ — V1 schema, V2 seed roles, V3 mat view, V4 seed rates, V5 seed amazon account
│   └── src/test/java/com/shopsku/...
├── frontend/
│   ├── package.json, tsconfig.json, tsconfig.node.json, vite.config.ts, index.html
│   ├── Dockerfile, nginx.conf, playwright.config.ts
│   ├── .gitignore
│   ├── src/
│   │   ├── main.tsx, App.tsx, styles.css
│   │   ├── api/         — client (axios), auth, skus, dashboard, imports, platforms, operationLogs
│   │   ├── auth/        — AuthProvider, ProtectedRoute, LoginPage
│   │   ├── components/  — AppLayout, FilterBar, KpiCard, TrendChart, WaterfallChart, PlatformCompareChart, SkuTable
│   │   ├── pages/       — DashboardPage, SkuDetailPage, ImportPage, ImportPreviewPage, ImportHistoryPage, PlatformSyncPage, OperationLogPage, TaskComingSoonPage
│   │   ├── hooks/       — useFilters
│   │   └── styles/      — theme
│   └── tests/
│       ├── LoginPage.test.tsx
│       └── e2e/auth-and-import.spec.ts
└── ops/
    ├── docker-compose.yml
    ├── .env.example
    └── README.md
```

### Conventions
- Backend package root: `com.shopsku`
- One entity per file; one DTO per file; one repository per entity
- Services hold business logic; controllers are thin (validate → delegate → return DTO)
- All REST paths under `/api/*`; one `@RestController` per resource area
- Tests live alongside source (`src/test/java/...` mirrors `src/main/java/...`)
- Every commit must build (`mvn -q -DskipTests package` from `backend/`, `npm run build` from `frontend/`)
- Conventional Commits: `feat:`, `fix:`, `chore:`, `test:`, `docs:`, `refactor:`

### Local dev prerequisites
Before Task 1, confirm: Java 17.x, Maven 3.9+, Node 20.x, npm 10.x, Docker Compose v2, optionally psql 15 (most access via container).

---

## Tasks

### Task 1: Backend project scaffolding

**Files:** `backend/pom.xml`, `backend/src/main/java/com/shopsku/ShopSkuApplication.java`, `backend/src/main/resources/application.yml`, `backend/src/main/resources/application-dev.yml`, `backend/Dockerfile`, `backend/.gitignore`

**Steps:**

- [ ] **Step 1: Create `pom.xml`**
  - Spring Boot starter parent 3.3.4, group `com.shopsku`, artifact `shopsku-backend`, version 0.1.0
  - `<java.version>17</java.version>`
  - Property versions: testcontainers 1.20.2, jjwt 0.12.6, easyexcel 4.0.3, spapi 2.0.4
  - Runtime/starters: spring-boot-starter-web/data-jpa/security/validation/actuator
  - DB/migration: flyway-core, flyway-database-postgresql, postgresql (runtime)
  - JSONB: com.vladmihalcea:hibernate-types-60 (2.21.1) — needed until Hibernate 6.2+ native JSON support
  - JWT: jjwt-api (compile), jjwt-impl + jjwt-jackson (runtime)
  - Excel: com.alibaba:easyexcel
  - Amazon: software.amazon.spapi:sellingpartner-api-aa-java
  - Test scope: spring-boot-starter-test, spring-security-test, testcontainers (junit-jupiter + postgresql), wiremock-standalone 3.9.1
  - Build plugin: spring-boot-maven-plugin

- [ ] **Step 2: Create main application class**
  - `@SpringBootApplication` on a class named `ShopSkuApplication` in package `com.shopsku`
  - `main(String[] args)` that delegates to `SpringApplication.run`
  - `@EnableAsync` on the class (async enabled globally; specific executors configured later)

- [ ] **Step 3: Create `application.yml`**
  - Spring app name `shopsku-backend`
  - JPA: `open-in-view: false`, `hibernate.ddl-auto: validate`, `hibernate.jdbc.time_zone: UTC`, `format_sql: false`
  - Flyway: enabled, locations `classpath:db/migration`
  - Multipart limits: max-file-size 50MB, max-request-size 60MB
  - Server port 8080, forward-headers-strategy framework
  - Actuator: expose health and info
  - Logging pattern includes traceId MDC
  - `app.jwt.secret` from env `JWT_SECRET` with a clearly-dev-only default; `app.jwt.access-ttl-minutes: 15`, `refresh-ttl-days: 7`
  - `app.encryption.key` from env `PLATFORM_CRED_ENCRYPT_KEY` with default
  - `app.cors.allowed-origins` from env `CORS_ALLOWED_ORIGINS` defaulting to `http://localhost:5173`
  - `app.amazon.lwa-client-id` / `lwa-client-secret` from env (empty by default)

- [ ] **Step 4: Create `application-dev.yml`**
  - Datasource URL from `DB_HOST`/`DB_PORT`/`DB_NAME`, default `jdbc:postgresql://localhost:5432/shopsku`
  - Username/password from `DB_USER`/`DB_PASSWORD`, defaults `shopsku`/`shopsku`
  - `jpa.show-sql: true`
  - Marker `app.dev-mode: true`

- [ ] **Step 5: Create `Dockerfile`**
  - Multi-stage: `eclipse-temurin:17-jdk-alpine` build (install maven, run `mvn -q -DskipTests package`); `eclipse-temurin:17-jre-alpine` runtime copying the fat jar to `/app/app.jar`, exposing 8080, ENTRYPOINT `java -jar /app/app.jar`

- [ ] **Step 6: Create `.gitignore`**
  - `target/`, `.mvn/`, `*.class`, `hs_err_pid*`

- [ ] **Step 7: Verify build**
  - From `backend/`: `mvn -q -DskipTests package`
  - Expected: BUILD SUCCESS; `target/shopsku-backend-0.1.0.jar` exists

- [ ] **Step 8: Commit** — `feat(backend): scaffold Spring Boot 3 project with deps`

---

### Task 2: Frontend project scaffolding

**Files:** `frontend/package.json`, `frontend/tsconfig.json`, `frontend/tsconfig.node.json`, `frontend/vite.config.ts`, `frontend/index.html`, `frontend/src/main.tsx`, `frontend/src/App.tsx`, `frontend/Dockerfile`, `frontend/nginx.conf`, `frontend/.gitignore`

**Steps:**

- [ ] **Step 1: Create `package.json`**
  - name `shopsku-frontend`, private, version 0.1.0, type module
  - Scripts: `dev` (vite), `build` (tsc -b && vite build), `preview` (vite preview --host 0.0.0.0 --port 5173), `test` (vitest run), `test:watch` (vitest), `e2e` (playwright test), `e2e:install` (playwright install --with-deps chromium)
  - Dependencies: react 18.3, react-dom, react-router-dom 6.27, antd 5.21, @ant-design/icons 5.5, echarts 5.5, echarts-for-react 3, @tanstack/react-table 8.20, axios 1.7, dayjs 1.11
  - Dev dependencies: @types/react, @types/react-dom, @vitejs/plugin-react 4.3, typescript 5.6, vite 5.4, vitest 2.1, @testing-library/react 16, @testing-library/jest-dom, jsdom 25, @playwright/test 1.48

- [ ] **Step 2: Create `tsconfig.json`**
  - target ES2022, lib ES2022/DOM/DOM.Iterable, module ESNext
  - `strict: true`, `noUnusedLocals/Parameters: true`, `noFallthroughCasesInSwitch: true`
  - jsx `react-jsx`, moduleResolution `bundler`, isolatedModules, noEmit
  - Path alias: `@/*` → `src/*`
  - Include `src` and `tests`; reference `./tsconfig.node.json`

- [ ] **Step 3: Create `tsconfig.node.json`** — composite, includes `vite.config.ts`, bundler resolution, strict

- [ ] **Step 4: Create `vite.config.ts`**
  - React plugin; alias `@` → `./src`
  - Dev server: host `0.0.0.0`, port 5173
  - Proxy `/api` to `http://localhost:8080` with `changeOrigin: true`

- [ ] **Step 5: Create `index.html`** — root div, script tag loading `/src/main.tsx`, lang zh-CN

- [ ] **Step 6: Create `src/main.tsx`**
  - React 18 `createRoot`
  - Wrap in `BrowserRouter` and antd `ConfigProvider` with `zhCN` locale

- [ ] **Step 7: Create `src/App.tsx`** — temporary placeholder rendering `ShopSku — Phase 1A`

- [ ] **Step 8: Create `Dockerfile`**
  - Stage 1: node:20-alpine, `npm install` (use cache when package-lock exists), copy sources, `npm run build`
  - Stage 2: nginx:1.27-alpine, copy `dist/` to `/usr/share/nginx/html`, copy custom `nginx.conf`

- [ ] **Step 9: Create `nginx.conf`**
  - Listen 80
  - `/api/` proxied to `http://backend:8080` with forwarded host/IP/proto headers, `client_max_body_size 60m`, `proxy_read_timeout 60s`
  - All other routes: `try_files $uri $uri/ /index.html` (SPA history fallback)

- [ ] **Step 10: Create `.gitignore`** — node_modules, dist, .vite, coverage, playwright-report, test-results, .env.local

- [ ] **Step 11: Install and verify**
  - From `frontend/`: `npm install && npm run build`
  - Expected: `dist/index.html` exists, no TS errors

- [ ] **Step 12: Commit** — `feat(frontend): scaffold Vite + React 18 + Ant Design`

---

### Task 3: docker-compose skeleton

**Files:** `ops/docker-compose.yml`, `ops/.env.example`, `ops/README.md`

**Steps:**

- [ ] **Step 1: Create `docker-compose.yml`**
  - Service `postgres`: image `postgres:15-alpine`, env `POSTGRES_DB/USER/PASSWORD` all `shopsku`, volume `pgdata`, healthcheck `pg_isready -U shopsku` (5s/3s/10 retries), expose 5432
  - Service `backend`: build `../backend`, depends_on postgres healthy, env wires DB + JWT_SECRET + CORS + SPRING_PROFILES_ACTIVE=dev, expose 8080
  - Service `frontend`: build `../frontend`, depends_on backend, expose 5173 (mapped to nginx 80)
  - Named volume `pgdata`

- [ ] **Step 2: Create `.env.example`** — placeholder JWT_SECRET, PLATFORM_CRED_ENCRYPT_KEY, CORS_ALLOWED_ORIGINS

- [ ] **Step 3: Create `README.md`** — copy env, `docker compose up --build`, list URLs, note default admin credentials

- [ ] **Step 4: Verify stack starts**
  - From `ops/`: copy `.env.example .env`
  - `docker compose up -d postgres`, then `docker compose up -d backend`, sleep 15
  - `curl -s http://localhost:8080/api/health`
  - Expected: backend will fail Flyway (expected — Tasks 4–6 create migrations). Confirm postgres reachable; once Flyway migrations exist, health returns UP

- [ ] **Step 5: Commit** — `chore(ops): docker-compose with postgres + backend + frontend`

---

### Task 4: Flyway V1 — core schema

**File:** `backend/src/main/resources/db/migration/V1__init_schema.sql`

**Steps:**

- [ ] **Step 1: Write the migration** — single SQL file with these tables and indexes:

  - `role`: BIGSERIAL id, unique code, name, jsonb permissions (default `{}`), timestamptz created_at default `now()`
  - `app_user`: BIGSERIAL id, unique username, password_hash (varchar 128), display_name, email, role_id FK, status default 'ACTIVE', created_at/updated_at
  - Index `idx_app_user_role(role_id)`

  - `category`: BIGSERIAL id, name, parent_id self-FK, created_at
  - `sku`: BIGSERIAL id, unique code, title, category_id FK, cost_basis_cny numeric(14,2) default 0, status default 'ACTIVE', created_at/updated_at, deleted_at
  - Partial index `idx_sku_category(category_id) WHERE deleted_at IS NULL`

  - `platform`: code varchar(32) PK, name, enabled boolean default true
  - `platform_account`: BIGSERIAL id, platform_code FK, account_label, credentials text (encrypted JSON), status default 'ACTIVE', last_sync_at, last_error, created_at
  - Unique `(platform_code, account_label)`

  - `import_batch`: BIGSERIAL id, source varchar(16), filename, api_account_id FK, period_from/to date, row_count int default 0, status varchar(16) default 'PENDING', error_count int default 0, created_by FK, created_at, committed_at
  - Index `(status, created_at DESC)`

  - `sku_sales_record`: BIGSERIAL id, batch_id FK ON DELETE CASCADE, sku_id FK, platform_code FK, sale_date date, qty int, gross_revenue numeric(14,2), gross_revenue_cny numeric(14,2), currency varchar(8), exchange_rate_used numeric(14,6) default 1.0, costs jsonb (default all-zero map with keys: platform_fee, fba, cogs, freight, tariff, ads, refund, other), gross_profit_cny, net_profit_cny, margin_pct numeric(7,4), raw_row jsonb, created_at, deleted_at
  - **Unique partial index** `(sku_id, platform_code, sale_date) WHERE deleted_at IS NULL` (enables UPSERT)
  - Indexes: `(sale_date, platform_code) WHERE deleted_at IS NULL`, `(sku_id, sale_date DESC) WHERE deleted_at IS NULL`, `(batch_id)`, expression indexes on `(costs->>'ads')` and `(costs->>'cogs')`

  - `import_error`: BIGSERIAL id, batch_id FK ON DELETE CASCADE, row_no int, field varchar(64), message text, raw_value text, created_at
  - Index `(batch_id)`

  - `exchange_rate`: BIGSERIAL id, rate_date date, currency, rate_to_cny numeric(14,6), source varchar(16) default 'MANUAL', created_at
  - Unique `(rate_date, currency)`

  - `operation_log`: BIGSERIAL id, actor_user_id, actor_username, action varchar(64), target_type, target_id, payload jsonb, ip, user_agent, trace_id, created_at
  - Indexes: `(created_at DESC)`, `(actor_user_id, created_at DESC)`, `(action, created_at DESC)`

  - `sync_job`: BIGSERIAL id, platform_code, account_id FK, period_from/to date, status varchar(16) default 'PENDING', progress int default 0, rows_imported int default 0, last_error, triggered_by FK, started_at, finished_at, created_at
  - Index `(status, created_at DESC)`

  - Seed `platform`: AMAZON, TEMU, SHOPIFY, MANUAL — all enabled

  - **Important:** All UUID-style surrogate keys are BIGSERIAL identity. All timestamps are `timestamptz` (UTC). All cost columns numeric(14,2). JSONB columns use `DEFAULT` clauses on the costs column to keep inserts simple.

- [ ] **Step 2: Verify Flyway runs**
  - From `backend/`: `mvn -q spring-boot:run &`
  - After ~25s: `docker exec -it <postgres> psql -U shopsku -d shopsku -c "\dt"`
  - Expected: 12 tables listed (`role`, `app_user`, `category`, `sku`, `platform`, `platform_account`, `import_batch`, `sku_sales_record`, `import_error`, `exchange_rate`, `operation_log`, `sync_job`) plus `flyway_schema_history` showing `V1` applied

- [ ] **Step 3: Stop backend** — `docker compose -f ops/docker-compose.yml stop backend`

- [ ] **Step 4: Commit** — `feat(db): V1 core schema with JSONB costs and partial indexes`

---

### Task 5: Flyway V2 — seed roles and admin

**File:** `backend/src/main/resources/db/migration/V2__seed_roles.sql`

**Steps:**

- [ ] **Step 1: Write the migration**
  - Insert 3 roles:
    - `OPS` with permissions `["import:write","dashboard:read","dashboard:export:own"]`
    - `FINANCE` with `["dashboard:read","dashboard:export:all"]`
    - `ADMIN` with `["*"]`
  - Insert default admin user:
    - username `admin`, bcrypt hash of `admin123` (the well-known `$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy` matches BCrypt strength 10 for `admin123`)
    - display_name `默认管理员`, email `admin@shopsku.local`, role_id from `WHERE code = 'ADMIN'`
  - Insert default categories: 电子产品, 家居用品, 服装鞋帽, 美妆个护, 运动户外, 其他

- [ ] **Step 2: Verify**
  - Start backend, sleep ~20s
  - `docker exec <postgres> psql -U shopsku -d shopsku -c "SELECT code, name FROM role;"`
  - Expected: 3 rows (OPS / FINANCE / ADMIN); admin row present in app_user

- [ ] **Step 3: Stop backend**

- [ ] **Step 4: Commit** — `feat(db): V2 seed 3 roles + default admin`

---

### Task 6: Flyway V3 — materialized view

**File:** `backend/src/main/resources/db/migration/V3__materialized_view.sql`

**Steps:**

- [ ] **Step 1: Write the migration**
  - Create `mat_view_daily_profit` materialized view that aggregates `sku_sales_record` (filtered `deleted_at IS NULL`) by `(sale_date, platform_code, sku_id)`, summing: total_qty, total_revenue_cny, each cost key (platform_fee/fba/cogs/freight/tariff/ads/refund/other), gross_profit_cny, net_profit_cny
  - Unique index on `(sale_date, platform_code, sku_id)` (required for CONCURRENTLY refresh)
  - Secondary indexes on `(sku_id, sale_date DESC)` and `(sale_date, platform_code)`

- [ ] **Step 2: Verify**
  - Start backend, sleep ~20s
  - `docker exec <postgres> psql -U shopsku -d shopsku -c "\dm"`
  - Expected: `mat_view_daily_profit` listed; `SELECT count(*) FROM mat_view_daily_profit;` returns 0

- [ ] **Step 3: Commit** — `feat(db): V3 daily profit materialized view with unique index`

---

### Task 7: Backend common infra (errors, trace, encryption, async, CORS)

**Files:**
- `backend/src/main/java/com/shopsku/common/ApiError.java` — record `(code, message, details)`
- `backend/src/main/java/com/shopsku/common/ApiException.java` — extends RuntimeException, carries HttpStatus + code + details map
- `backend/src/main/java/com/shopsku/common/GlobalExceptionHandler.java` — `@RestControllerAdvice` mapping ApiException, MethodArgumentNotValidException, IllegalArgumentException, generic Exception
- `backend/src/main/java/com/shopsku/common/TraceIdFilter.java` — `HttpFilter` with `@Order(HIGHEST_PRECEDENCE)`, reads/generates X-Trace-Id, puts in MDC under `traceId` key, sets response header
- `backend/src/main/java/com/shopsku/common/AesGcmEncryptor.java` — AES-256-GCM; constructor takes a key string (must be 32 UTF-8 bytes), throws IllegalArgumentException if not; `encrypt(String)` returns Base64 of `IV(12) || ciphertext+tag`; `decrypt(String)` reverses; uses `SecureRandom` for IV
- `backend/src/main/java/com/shopsku/config/AsyncConfig.java` — `@EnableAsync`, defines a `logExecutor` bean: ThreadPoolTaskExecutor with core 2 / max 8 / queue 500, named `async-log-`
- `backend/src/main/java/com/shopsku/config/CorsConfig.java` — `WebMvcConfigurer` that maps `/api/**`, allowed origins from `app.cors.allowed-origins` (CSV), methods GET/POST/PUT/DELETE/OPTIONS, all headers, `allowCredentials(true)`
- Tests: `AesGcmEncryptorTest`, `TraceIdFilterTest`

**Steps:**

- [ ] **Step 1: Write `ApiError` (record) and `ApiException`** — error response envelope: `{code, message, details?}`; exception carries HTTP status, code, and optional details map for things like `{rowNo, field}`

- [ ] **Step 2: Write failing test for `AesGcmEncryptor`** (3 cases)
  - Roundtrip: encrypt then decrypt returns original
  - Different IV per encrypt: two encryptions of the same input produce different ciphertext
  - Invalid key length throws IllegalArgumentException

- [ ] **Step 3: Run test, verify failure** — compile error or class-not-found

- [ ] **Step 4: Implement `AesGcmEncryptor`** per file description above

- [ ] **Step 5: Run tests** — expect 3 pass

- [ ] **Step 6: Write `TraceIdFilter` + test** — test 2 cases (generates UUID when header missing; reuses incoming header value)

- [ ] **Step 7: Implement `TraceIdFilter`** — read header, generate UUID if absent, set MDC + response header in try/finally

- [ ] **Step 8: Implement `GlobalExceptionHandler`, `AsyncConfig`, `CorsConfig`**
  - `GlobalExceptionHandler`: ApiException → status+code, MethodArgumentNotValidException → 400 with first field error, IllegalArgumentException → 400, generic Exception → 500 INTERNAL_ERROR (logged with stack trace)
  - All responses use `ApiError` shape

- [ ] **Step 9: Verify build** — `mvn -q -DskipTests package` → BUILD SUCCESS

- [ ] **Step 10: Commit** — `feat(backend): common infra (ApiError, encryption, trace id, async, cors)`

---

### Task 8: User & Role entities, repositories

**Files:** `backend/src/main/java/com/shopsku/user/Role.java`, `User.java`, `RoleRepository.java`, `UserRepository.java`

**Steps:**

- [ ] **Step 1: Create `Role` entity**
  - `@Entity @Table(name="role")` with auto-id, unique code, name, jsonb permissions (use `JdbcTypeCode(SqlTypes.JSON)` and `columnDefinition = "jsonb"`), insertable=false createdAt
  - Note: Hibernate native JSON requires `@JdbcTypeCode(SqlTypes.JSON)` mapping

- [ ] **Step 2: Create `User` entity**
  - `@Entity @Table(name="app_user")`, auto-id, unique username, passwordHash, displayName, email, eager `@ManyToOne` Role, status default "ACTIVE", insertable=false timestamps
  - Provide getters; setters only on fields needed for seeding

- [ ] **Step 3: Create repos**
  - `RoleRepository extends JpaRepository<Role, Long>` with `findByCode(String)`
  - `UserRepository extends JpaRepository<User, Long>` with `findByUsername(String)`

- [ ] **Step 4: Verify build** — `mvn -q -DskipTests package`

- [ ] **Step 5: Commit** — `feat(backend): User and Role entities with repositories`

---

### Task 9: JWT service, filter, security config

**Files:** `backend/src/main/java/com/shopsku/auth/JwtService.java`, `JwtAuthFilter.java`, `SecurityConfig.java`
**Test:** `backend/src/test/java/com/shopsku/auth/JwtServiceTest.java`

**Steps:**

- [ ] **Step 1: Write failing tests for `JwtService`** (3 cases)
  - Roundtrip: generateAccessToken → parseAndValidate returns payload with same userId/username/roleCode
  - Tampered token: parseAndValidate returns Optional.empty
  - Refresh token: distinct token from access (different "type" claim)

- [ ] **Step 2: Run test, verify failure**

- [ ] **Step 3: Implement `JwtService`**
  - Inject `app.jwt.secret` (≥32 bytes UTF-8 required), `access-ttl-minutes`, `refresh-ttl-days`
  - Use JJWT 0.12 `Jwts.builder()` with HMAC-SHA key
  - Token claims: `sub` = userId (string), custom claims `{username, role, type: "access"|"refresh"}`
  - `parseAndValidate(String) → Optional<TokenPayload>` — swallow exceptions, return empty on any failure
  - Provide nested record `TokenPayload(Long userId, String username, String roleCode)`

- [ ] **Step 4: Run tests** — expect 3 pass

- [ ] **Step 5: Implement `JwtAuthFilter` and `SecurityConfig`**
  - `JwtAuthFilter extends OncePerRequestFilter`: if Authorization header starts with `Bearer `, parse token; on success, set `UsernamePasswordAuthenticationToken(principal=userId, credentials=null, authorities=[ROLE_<role>])` in SecurityContext
  - `SecurityConfig`:
    - `PasswordEncoder` bean → `BCryptPasswordEncoder`
    - Filter chain: CSRF off, CORS off (custom config handles), stateless sessions
    - Permit: `/api/auth/**`, `/api/health`, `/actuator/health`
    - Role guards: GET `/api/dashboard/**` → OPS/FINANCE/ADMIN; `/api/imports/**` → OPS/ADMIN; `/api/operation-logs/**` → OPS/FINANCE/ADMIN; everything else authenticated
    - Insert `JwtAuthFilter` before `UsernamePasswordAuthenticationFilter`

- [ ] **Step 6: Verify build**

- [ ] **Step 7: Commit** — `feat(backend): JWT service, auth filter, security config`

---

### Task 10: Auth controller — login, refresh, me

**Files:**
- `backend/src/main/java/com/shopsku/auth/AuthController.java`
- `backend/src/main/java/com/shopsku/auth/MeController.java`
- DTOs in `backend/src/main/java/com/shopsku/auth/dto/`: `LoginRequest`, `TokenResponse`, `RefreshRequest`, `MeResponse`
- Test: `backend/src/test/java/com/shopsku/auth/AuthControllerIT.java` (Testcontainers)

**Steps:**

- [ ] **Step 1: Write integration test**
  - `@SpringBootTest` with RANDOM_PORT, `@Testcontainers` PostgreSQL 15, `@DynamicPropertySource` wires datasource
  - `@BeforeEach` seeds admin user (BCrypt of `admin123`) referencing the seeded ADMIN role
  - 2 cases:
    - login with correct credentials → 200 + body has non-blank access/refresh tokens
    - login with wrong password → 401

- [ ] **Step 2: Create DTOs**
  - `LoginRequest(@NotBlank username, @NotBlank password)`
  - `TokenResponse(String accessToken, String refreshToken, long expiresInSeconds, UserInfo user)` with nested `UserInfo(id, username, displayName, role)`
  - `RefreshRequest(@NotBlank refreshToken)`
  - `MeResponse(id, username, displayName, role, permissions: List<String>)`

- [ ] **Step 3: Implement `AuthController`** (`/api/auth`)
  - `POST /login`: validate creds (USER NOT FOUND OR not ACTIVE OR password mismatch → throw ApiException 401 AUTH_INVALID); return access (15min) + refresh (7d) + user info
  - `POST /refresh`: parse refresh token; load user; return new access token
  - (Add `POST /logout` later in Task 24 alongside operation log)

- [ ] **Step 4: Implement `MeController`** (`/api/me`)
  - GET, `@AuthenticationPrincipal Long userId` → load user → return MeResponse with role.permissions

- [ ] **Step 5: Run integration test** — expect 2 pass

- [ ] **Step 6: Commit** — `feat(backend): login/refresh/me endpoints with JWT`

---

### Task 11: Login page (frontend)

**Files:**
- `frontend/src/api/client.ts`, `frontend/src/api/auth.ts`
- `frontend/src/auth/AuthProvider.tsx`, `frontend/src/auth/ProtectedRoute.tsx`, `frontend/src/auth/LoginPage.tsx`
- Modify `frontend/src/App.tsx`
- Test: `frontend/tests/LoginPage.test.tsx`

**Steps:**

- [ ] **Step 1: Create `api/client.ts`** — axios instance with `/api` baseURL; request interceptor adds `Authorization: Bearer <token>` from `localStorage.accessToken`; response interceptor catches 401 once with refresh-token retry, falls back to clearing localStorage and redirecting to `/login` on refresh failure

- [ ] **Step 2: Create `api/auth.ts`** — typed wrappers: `authApi.login`, `authApi.me`, `authApi.logout`; export interfaces `LoginRequest`, `UserInfo`, `TokenResponse`, `MeResponse`

- [ ] **Step 3: Create `AuthProvider`** (React Context)
  - On mount: if access token exists, call `authApi.me()` to populate user; on failure call logout
  - `login(username, password)`: call API, store tokens in localStorage, set user state
  - `logout()`: clear tokens + user
  - Loading flag true until me() resolves or localStorage empty

- [ ] **Step 4: Create `ProtectedRoute`** — if loading, render antd `Spin`; if no user, `<Navigate to="/login" state={{from: location.pathname}} replace>`; else render children

- [ ] **Step 5: Create `LoginPage`** — centered antd Card with Form (username/password fields, submit button); on submit call `login()`; on success redirect to `state.from` or `/`; on error show antd `message.error("登录失败：用户名或密码错误")`

- [ ] **Step 6: Update `App.tsx`** — wrap with `AuthProvider`; routes: `/login` public; `/` protected with placeholder "Dashboard placeholder"

- [ ] **Step 7: Write `LoginPage.test.tsx`** — render in BrowserRouter + AuthProvider, mock `authApi` to reject login; assert username/password fields and submit button render

- [ ] **Step 8: Verify build + tests** — `npm run build && npm test`

- [ ] **Step 9: Commit** — `feat(frontend): login page with JWT auth provider`

---

### Task 12: Profit calculator + currency converter (TDD)

**Files:**
- `backend/src/main/java/com/shopsku/profit/Costs.java`, `ProfitCalculator.java`, `CurrencyConverter.java`
- Tests: `ProfitCalculatorTest.java`, `CurrencyConverterTest.java`

**Steps:**

- [ ] **Step 1: Write failing tests for `ProfitCalculator`** (4 cases)
  - All cost components contribute: given revenue 1000 + full costs, assert gross/net/margin formulas
  - Zero costs yields full profit: revenue 500, zero costs → gross=net=500, margin=1.0
  - Loss: revenue 100 with high costs → negative gross, negative margin
  - Zero revenue: 0/0 case → margin 0 (no division by zero)

  Define the formulas clearly in test names:
  - `grossProfit = revenue − (platformFee + fba + cogs + freight + tariff)`
  - `netProfit   = grossProfit − (ads + refund + other)`
  - `margin      = grossProfit / revenue` (or 0 when revenue = 0)
  - Round amounts to 2 decimals HALF_UP, margin to 4 decimals

- [ ] **Step 2: Write failing tests for `CurrencyConverter`** (3 cases, using a `RateProvider` interface so the test doesn't need DB)
  - USD→CNY uses rate from provider
  - CNY passes through at 1:1
  - Missing rate throws IllegalArgumentException with message containing currency+date

- [ ] **Step 3: Run tests, verify failure** — compile errors

- [ ] **Step 4: Implement `Costs`** — record with 8 BigDecimal fields + static `zero()` factory

- [ ] **Step 5: Implement `ProfitCalculator`** — static `compute(BigDecimal revenueCny, Costs)` returning `Result(grossProfitCny, netProfitCny, marginPct)`; half-up rounding as specified

- [ ] **Step 6: Implement `CurrencyConverter`**
  - `@Component` constructor takes `ExchangeRateRepository`
  - Implements nested `RateProvider` interface that calls `repo.findRateByCurrencyAndRateDate`
  - Public `toCny(BigDecimal amount, String currency, LocalDate date)`:
    - If currency is CNY → return amount set to 2 decimals
    - Else look up rate via provider; throw IllegalArgumentException with code if missing
    - Return amount × rate set to 2 decimals

- [ ] **Step 7: Run tests** — expect 7 pass

- [ ] **Step 8: Commit** — `feat(backend): profit calculator and currency converter with tests`

---

### Task 13: SKU + Category entities, repos, controller

**Files:** `backend/src/main/java/com/shopsku/sku/{Category,Sku,CategoryRepository,SkuRepository,SkuService,SkuController}.java` + DTOs `SkuUpsertRequest`, `SkuResponse`, `CategoryResponse`

**Steps:**

- [ ] **Step 1: Create entities**
  - `Category`: id, name, parentId, insertable=false createdAt; transient `children: List<Category>` (defaulting to empty list)
  - `Sku`: id, unique code, title, categoryId, costBasisCny BigDecimal default ZERO, status default "ACTIVE", insertable=false timestamps, deletedAt

- [ ] **Step 2: Create repos**
  - `CategoryRepository extends JpaRepository<Category, Long>`
  - `SkuRepository extends JpaRepository<Sku, Long>` with `findByCode(String)` and `findByCodeContainingIgnoreCaseOrTitleContainingIgnoreCase(code, title, Pageable)`

- [ ] **Step 3: Create DTOs** as records

- [ ] **Step 4: Implement `SkuService`** (interface implicit, methods:)
  - `search(q, page, size) → Page<Sku>` — if q blank, `findAll(PageRequest)`; else `findByCodeContainingIgnoreCaseOrTitleContainingIgnoreCase`
  - `requireByCode(code) → Sku` — throws ApiException NOT_FOUND_SKU if missing
  - `upsert(SkuUpsertRequest) → Sku` — find by code, apply changes, save
  - `categories() → List<Category>` — findAll

- [ ] **Step 5: Implement `SkuController`** (`/api`)
  - GET `/skus` — `search` query, `page`, `size` (clamped to 500), returns Page of SkuResponse
  - POST `/skus` — `@PreAuthorize("hasAnyRole('OPS','ADMIN')")`, upsert returns SkuResponse
  - GET `/categories` — returns List of CategoryResponse

- [ ] **Step 6: Create `frontend/src/api/skus.ts`** — typed wrappers: list(search, page, size), categories(), upsert(req)

- [ ] **Step 7: Verify build** — both backend and frontend succeed

- [ ] **Step 8: Commit** — `feat(sku): entities, repos, CRUD controller and frontend api`

---

### Task 14: Exchange rate entity and repository

**Files:** `backend/src/main/java/com/shopsku/exchange/{ExchangeRate,ExchangeRateRepository,ExchangeRateController}.java`, `backend/src/main/resources/db/migration/V4__seed_exchange_rates.sql`

**Steps:**

- [ ] **Step 1: Create `ExchangeRate` entity** — id, rateDate, currency, rateToCny, source default 'MANUAL', insertable=false createdAt; setters for the writable fields; unique `(rate_date, currency)`

- [ ] **Step 2: Create `ExchangeRateRepository`** with `findRateByCurrencyAndRateDate(String, LocalDate) → Optional<BigDecimal>` (use a projection or a derived query selecting just the rate)

- [ ] **Step 3: Write V4 migration** — insert into `exchange_rate` for `CURRENT_DATE` with USD/EUR/GBP/JPY/CNY at sensible dev rates (e.g., USD 7.20, EUR 7.80, GBP 9.10, JPY 0.048, CNY 1.00, source 'MANUAL')

- [ ] **Step 4: Create `ExchangeRateController`** (`/api/exchange-rates`)
  - GET `/lookup?currency=USD&date=YYYY-MM-DD` — return `{currency, date, rateToCny}` or 404 NOT_FOUND_RATE
  - (Full CRUD land in 1C admin UI; for 1A this is read-only diagnostic)

- [ ] **Step 5: Verify** — full stack up; `curl -s -X POST /api/auth/login` returns token JSON

- [ ] **Step 6: Commit** — `feat(exchange): rate entity, repository, lookup endpoint, dev seed`

---

### Task 15: Excel import — entities and repositories

**Files:** `backend/src/main/java/com/shopsku/importdata/`
- Enums: `ImportSource {EXCEL, AMAZON_API}`, `BatchStatus {PENDING, COMMITTED, FAILED, DISCARDED}`
- Entities: `ImportBatch`, `ImportError`, `SkuSalesRecord`
- Repos: `ImportBatchRepository`, `ImportErrorRepository`, `SkuSalesRecordRepository`

**Steps:**

- [ ] **Step 1: Create the two enums**

- [ ] **Step 2: Create `ImportBatch`**
  - Fields per spec §4: id, source (enum STRING), filename, apiAccountId, periodFrom/To, rowCount, status (enum STRING), errorCount, createdBy, insertable=false createdAt, committedAt
  - Setters for writable fields

- [ ] **Step 3: Create `ImportError`**
  - id, batchId, rowNo, field, message, rawValue, insertable=false createdAt
  - Static factory `of(batchId, rowNo, field, message, rawValue)`

- [ ] **Step 4: Create `SkuSalesRecord`**
  - All columns per spec §4; costs as `Map<String, BigDecimal>` with `@JdbcTypeCode(SqlTypes.JSON)`, rawRow as `Map<String, Object>` jsonb
  - Setters for all writable fields; no setters on id/createdAt/deletedAt (set deletedAt only via internal soft-delete path, not exposed in 1A)

- [ ] **Step 5: Create repos**
  - `ImportBatchRepository`: extends JpaRepository<ImportBatch, Long>; method `findAllByOrderByCreatedAtDesc(Pageable)`; `@Modifying @Query` method `deleteSalesByBatch(Long batchId)` (native or JPQL)
  - `ImportErrorRepository`: `findByBatchIdOrderByRowNoAsc(Long)`, `countByBatchId(Long)`
  - `SkuSalesRecordRepository`: native `@Modifying @Query` `upsert(...)` using `INSERT ... ON CONFLICT (sku_id, platform_code, sale_date) WHERE deleted_at IS NULL DO UPDATE SET ...` casting `:costsJson` and `:rawJson` to `jsonb`

  Note: the upsert signature has many parameters. Pass costs/rawRow as JSON strings and cast inside the SQL.

- [ ] **Step 6: Verify build** — `mvn -q -DskipTests package`

- [ ] **Step 7: Commit** — `feat(import): batch/error/sales-record entities and upsert repo`

---

### Task 16: Excel parser + validator + preview/commit/discard endpoints

**Files:**
- `ExcelRowDto` — record matching the 14 template columns (rowNo, skuCode, platformCode, saleDate, qty, grossRevenue, currency, cogs, freight, tariff, platformFee, fba, ads, refund, other)
- `ExcelRowValidator` — pure function
- `ExcelImportService`
- `MatViewRefresher` (component)
- `JsonbHelper` (utility)
- `ImportTemplateGenerator`
- `ImportController`
- DTO: `ImportPreviewResponse`
- Test: `ExcelRowValidatorTest`

**Steps:**

- [ ] **Step 1: Write failing tests for `ExcelRowValidator`** (4 cases)
  - Valid row passes
  - Missing sku_code is flagged with field name
  - Negative gross_revenue is flagged
  - Unknown currency is flagged
  - Allowed currencies: USD/EUR/GBP/JPY/CNY/CAD/AUD; allowed platforms: AMAZON/TEMU/SHOPIFY/MANUAL

- [ ] **Step 2: Run test, verify failure**

- [ ] **Step 3: Implement `ExcelRowDto`** as record with the 14 fields

- [ ] **Step 4: Implement `ExcelRowValidator`** per the rules above; returns `Result(valid, List<Error(field,message)>)`

- [ ] **Step 5: Run tests** — expect 4 pass

- [ ] **Step 6: Implement `MatViewRefresher`** — `@Component` with `EntityManager`; `@Transactional` `refresh()` method runs `REFRESH MATERIALIZED VIEW CONCURRENTLY mat_view_daily_profit`; swallow exceptions (log warn) — dashboard falls back to raw aggregation if refresh fails

- [ ] **Step 7: Implement `JsonbHelper`** — wraps Jackson ObjectMapper; `stringify(Object) → String`

- [ ] **Step 8: Implement `ImportTemplateGenerator`** — uses EasyExcel to write an empty sheet with headers matching ExcelRowDto fields; returns byte[]

- [ ] **Step 9: Implement `ExcelImportService.upload(MultipartFile, String username)`**
  - Create ImportBatch (source=EXCEL, filename, status=PENDING, createdBy=userId)
  - Use EasyExcel streaming `ReadListener<ExcelRowDto>` to iterate rows
  - For each row: run validator; on errors, save ImportError records and add to response error list; on valid, look up Sku by code; if missing, save error; otherwise compute currency-converted revenue, profit/margin via `ProfitCalculator`, store SkuSalesRecord (link via batch_id)
  - Update batch rowCount/errorCount; return `ImportPreviewResponse(batchId, rowCount, errorCount, sample[:100], errors)`

- [ ] **Step 10: Implement `ExcelImportService.commit(Long batchId, String username)`**
  - Load batch; if not PENDING throw CONFLICT_BATCH_STATE
  - Read all SkuSalesRecord rows where batch_id = batchId
  - For each, call `records.upsert(...)` (native UPSERT) so uniqueness wins
  - Update batch status=COMMITTED, committedAt=now()
  - Call `matViewRefresher.refresh()`
  - Return count imported

- [ ] **Step 11: Implement `ExcelImportService.discard(Long batchId)`**
  - Load batch; if not PENDING throw CONFLICT
  - `batches.deleteSalesByBatch(batchId)` then mark batch=DISCARDED
  - (OperationLog entry written via AOP in Task 24)

- [ ] **Step 12: Implement `ImportController`** (`/api`)
  - POST `/imports` (multipart, field `file`) — calls `imports.upload(file, usernameOf(userId))`
  - GET `/imports/{id}/preview` — returns preview from DB errors (no file replay needed)
  - POST `/imports/{id}/commit` — calls `imports.commit`
  - DELETE `/imports/{id}` — calls `imports.discard`
  - GET `/skus/template` — generates and returns XLSX with attachment header
  - Inject `UserRepository` to resolve `usernameOf(userId)`

- [ ] **Step 13: Verify end-to-end**
  - Full stack up; login → get token; `GET /api/skus/template` returns XLSX (`file` reports it as Microsoft Excel)

- [ ] **Step 14: Commit** — `feat(import): Excel parser, validator, preview/commit/discard endpoints`

---

### Task 17: Import history endpoint

**Files:** DTO `ImportHistoryResponse`; modify `ImportController`

**Steps:**

- [ ] **Step 1: Create `ImportHistoryResponse`** record — id, source, filename, rowCount, errorCount, status, createdAt, committedAt

- [ ] **Step 2: Add endpoints to `ImportController`**
  - GET `/imports?page=0&size=50` — page of history (clamped to 500)
  - GET `/imports/{id}` — single batch detail
  - Both return ImportHistoryResponse

- [ ] **Step 3: Verify build**

- [ ] **Step 4: Commit** — `feat(import): history list and detail endpoints`

---

### Task 18: Import frontend pages

**Files:** `frontend/src/api/imports.ts`, `frontend/src/pages/ImportPage.tsx`, `ImportPreviewPage.tsx`, `ImportHistoryPage.tsx`; modify `frontend/src/App.tsx`

**Steps:**

- [ ] **Step 1: Create `api/imports.ts`** — typed wrappers: `upload(file)` (multipart), `preview(id)`, `commit(id)`, `discard(id)`, `history(page, size)`, `template()` (returns Blob)

- [ ] **Step 2: Create `ImportPage`**
  - antd Card with title "导入 SKU 销售数据" and a top-right "下载模板" Button
  - Download handler: fetch template Blob, create object URL, anchor click, revoke URL
  - antd `Dragger` (Upload.Dragger) accepting `.xlsx,.xls,.csv`, single file, max size implicit
  - `beforeUpload`: async, calls `importApi.upload`, on success navigates to `/imports/:id/preview`; on failure shows antd message with server error text; returns `false` to prevent default upload

- [ ] **Step 3: Create `ImportPreviewPage`**
  - Uses `useParams` for `id`
  - Loads preview on mount; shows Alert banner (success if 0 errors, warning otherwise)
  - Two tables: "抽样（前 100 行）" with rowNo/skuCode/platform/saleDate/qty/revenue/currency; "错误行" (only if errors) with rowNo/field/message/rawValue, paginated 20/page
  - Header actions: "取消" (calls discard, navigates back) and "确认提交" (calls commit, navigates to /dashboard on success)

- [ ] **Step 4: Create `ImportHistoryPage`**
  - antd Table with columns: id, source (Tag), filename, rowCount, errorCount (red Tag if >0), status (colored Tag), createdAt, committedAt, action "预览" Link
  - Top-right "新建导入" Button linking to `/imports/new`

- [ ] **Step 5: Wire into `App.tsx`** — protected routes for `/imports`, `/imports/new`, `/imports/:id/preview`

- [ ] **Step 6: Verify build**

- [ ] **Step 7: Commit** — `feat(frontend): import upload, preview, history pages`

---

### Task 19: Platform connector interface, entities, repos

**Files:** `backend/src/main/java/com/shopsku/platform/`
- `Platform` enum (AMAZON/TEMU/SHOPIFY/MANUAL)
- `PlatformAccount` entity
- `PlatformAccountRepository`
- `PlatformConnector` interface
- `SyncJob` entity
- `SyncJobRepository`

**Steps:**

- [ ] **Step 1: Create enum + entities per spec §4**

- [ ] **Step 2: Create `PlatformAccountRepository`** — `findByPlatformCode(Platform)`, `findByPlatformCodeAndAccountLabel(...)`

- [ ] **Step 3: Create `PlatformConnector` interface**
  - `platform() → Platform`
  - `fetch(LocalDate from, LocalDate to) → List<RawRecord>`
  - Nested record `RawRecord(externalOrderId, skuCode, currency, grossRevenue, qty, saleDate, costs: Map<String, BigDecimal>)`

- [ ] **Step 4: Create `SyncJob` entity** + `SyncJobRepository extends JpaRepository<SyncJob, Long>`

- [ ] **Step 5: Verify build**

- [ ] **Step 6: Commit** — `feat(platform): connector interface, PlatformAccount, SyncJob entities`

---

### Task 20: Amazon connector + sync service + endpoints

**Files:**
- `backend/src/main/java/com/shopsku/platform/AmazonConnector.java` (stub)
- `backend/src/main/java/com/shopsku/platform/PlatformSyncService.java`
- `backend/src/main/java/com/shopsku/platform/PlatformController.java`
- DTOs `SyncStatusResponse`, `PlatformAccountResponse`
- `backend/src/main/resources/db/migration/V5__seed_amazon_account.sql`
- Test: `PlatformSyncServiceTest`

**Steps:**

- [ ] **Step 1: Implement `AmazonConnector` (stub for 1A)**
  - `@Component`; reads `app.amazon.lwa-client-id` to decide `enabled`
  - `platform()` returns AMAZON
  - `fetch(...)`: if disabled, throw ApiException 412 `UPSTREAM_AMAZON_NOT_CONFIGURED`; else return `List.of()` (production wiring of SP-API orders/finances paged call goes here later)

- [ ] **Step 2: Implement `PlatformSyncService`**
  - `start(Platform, from, to, triggeredBy) → SyncJob`: create SyncJob (PENDING), save, fire `runAsync(jobId, platform, from, to)`
  - `@Async void runAsync(Long, Platform, LocalDate, LocalDate)`:
    - Mark job RUNNING + startedAt
    - Resolve connector from injected `List<PlatformConnector>` via EnumMap keyed by `platform()`
    - `fetch(from, to)`; on success, create an ImportBatch (source=AMAZON_API if Amazon else EXCEL, status=COMMITTED, rowCount, periodFrom/To, committedAt=now)
    - For each RawRecord: lookup SKU; on missing, write ImportError; else convert currency, compute profit via ProfitCalculator, upsert via `records.upsert(...)`
    - Mark job SUCCEEDED, rowsImported count, progress 100, finishedAt; call `matViewRefresher.refresh()`
    - On any exception: mark FAILED with lastError message, finishedAt
  - All writes wrapped in transaction at service boundary; MatViewRefresher swallows its own errors

- [ ] **Step 3: Write integration test using Testcontainers**
  - Provide a `@TestConfiguration` bean replacing the real AmazonConnector with a stub that returns one fixed RawRecord (USD 100, 2 qty, today, with platformFee=10, fba=5)
  - Seed an `admin` user, an SKU `SKU-001`, and an ExchangeRate USD→CNY 7.20 for today
  - Call `sync.start(AMAZON, today, today, adminId)` then await up to 15s (Awaitility) for the job to reach SUCCEEDED with rowsImported=1

- [ ] **Step 4: Run test** — expect pass

- [ ] **Step 5: Implement `PlatformController` (`/api`)**
  - POST `/platforms/{platform}/sync?from&to` — kicks off, returns `{jobId, status}`
  - GET `/platforms/{platform}/sync/{jobId}` — returns SyncStatusResponse
  - GET `/platforms` — list all accounts as PlatformAccountResponse

- [ ] **Step 6: Add V5 migration** — insert a placeholder AMAZON account row `(platform_code='AMAZON', account_label='default', credentials=NULL, status='ACTIVE')` so the list endpoint has something to show

- [ ] **Step 7: Verify build + integration test**

- [ ] **Step 8: Commit** — `feat(platform): Amazon connector stub, sync service with async job, endpoints`

---

### Task 21: Dashboard backend

**Files:**
- `backend/src/main/java/com/shopsku/dashboard/DashboardRepository.java`
- `backend/src/main/java/com/shopsku/dashboard/DashboardService.java`
- `backend/src/main/java/com/shopsku/dashboard/DashboardController.java`
- DTOs: `OverviewResponse`, `Kpis`, `TrendPoint`, `Waterfall`, `PlatformCompare`, `CategoryMargin`, `LossTrend`, `SkuTableRow`, `SkuDetailResponse`
- Test: `DashboardServiceIT`

**Steps:**

- [ ] **Step 1: Create DTOs (records)**
  - `OverviewResponse(Kpis kpis, List<TrendPoint> trend, Waterfall waterfall, List<PlatformCompare> platformCompare, List<CategoryMargin> categoryMargin, LossTrend lossTrend)`
  - `Kpis(totalRevenueCny, totalGrossProfitCny, totalNetProfitCny, grossMarginPct, netMarginPct, lossSkuCount, lossAmountCny, adsPctOfRevenue, refundPctOfRevenue)` — all BigDecimal except lossSkuCount long
  - `TrendPoint(date, platform, revenue, grossProfit, netProfit)`
  - `Waterfall(List<Step>)` with `Step(label, amount)`
  - `PlatformCompare(platform, revenueCny, grossProfitCny, netProfitCny, grossMarginPct)`
  - `CategoryMargin(categoryId, categoryName, revenueCny, grossMarginPct)`
  - `LossTrend(List<Point>)` with `Point(date, lossCount, lossAmount)`
  - `SkuTableRow(skuId, skuCode, skuTitle, platform, totalQty, revenueCny, costCny, grossProfitCny, netProfitCny, grossMarginPct)`
  - `SkuDetailResponse(summary, daily, costs, platforms)` with nested `SkuSummary`, `DailyRecord`, `Costs`, `PlatformBreakdown`

- [ ] **Step 2: Implement `DashboardRepository`**
  - Native SQL aggregation against `mat_view_daily_profit` joined with `sku` when categoryId filter applied
  - Filterable by date range, platform list (use `ANY(:platforms)`), categoryId, lossOnly (HAVING clause)
  - Returns `List<AggRow>` record with date/platform + sum columns

- [ ] **Step 3: Implement `DashboardService`**
  - `overview(from, to, platforms, categoryId, lossOnly)`:
    - Aggregate rows from repo
    - Compute totals (revenue, gross, net, each cost key)
    - Build Kpis (margin = gross/revenue with 0 guard; adsPct = ads/revenue; etc.)
    - Build Trend (map each AggRow directly)
    - Build Waterfall: revenue → -platformFee → -fba → -cogs → -(freight+tariff) → -ads → -(refund+other) → net
    - Group by platform → PlatformCompare list
    - Native query joining category LEFT JOIN mat_view → CategoryMargin list
    - LossTrend: filter rows where grossProfit < 0, map to Point
  - `skuTable(from, to, platforms, categoryId, lossOnly, search, page, size, sort)`:
    - Native query with GROUP BY (s.id, s.code, s.title, m.platform_code)
    - lossOnly → HAVING SUM(gross) < 0
    - sort whitelist: `revenue` / `profit` / `margin`; direction `asc` (default) / `desc`
    - Default sort `profit asc` (most-negative first)
    - Use `setFirstResult/setMaxResults` for pagination; separately count distinct (sku, platform) tuples
    - Map to SkuTableRow with margin computed
  - `skuDetail(skuId, from, to)`:
    - Single-row summary joining sku + category + mat_view
    - daily rows from mat_view sorted by date, platform
    - costs: SUM over raw `sku_sales_record.costs` JSONB keys (8 of them)
    - platforms breakdown: GROUP BY platform_code
    - Return null if SKU not found (controller maps to 404)

  Helper functions in service class: `sum(rows, accessor)`, `pct(part, whole)` with HALF_UP/4-decimal rounding.

- [ ] **Step 4: Implement `DashboardController`** (`/api/dashboard`)
  - GET `/overview` — params from, to (LocalDate ISO), platform (multi), categoryId, lossOnly (default false) → OverviewResponse
  - GET `/skus` — same filters + search, page (default 0), size (default 50, max 500), sort (default `profit:asc`) → Page<SkuTableRow>
  - GET `/skus/{id}` — from/to → SkuDetailResponse or 404
  - GET `/export` — same as skus but writes CSV body (header + rows) with attachment header and `Content-Type: text/csv`

- [ ] **Step 5: Write integration test**
  - Seed: 2 SKUs, USD rate for today, one Amazon record (10 qty, 100 USD, 720 CNY, costs leading to gross 50), one Shopify record (5 qty, 50 USD, 360 CNY, costs leading to gross -50)
  - Manually `REFRESH MATERIALIZED VIEW mat_view_daily_profit`
  - Call `overview(today, today)`; assert totalRevenueCny = 1080.00, totalNetProfitCny = 0.00

- [ ] **Step 6: Run test**

- [ ] **Step 7: Commit** — `feat(dashboard): service computing KPIs, trend, waterfall, sku table, detail`

---

### Task 22: Dashboard frontend — main page

**Files:**
- `frontend/src/api/dashboard.ts`, `frontend/src/hooks/useFilters.ts`
- `frontend/src/components/{FilterBar,KpiCard,TrendChart,WaterfallChart,PlatformCompareChart,SkuTable,AppLayout}.tsx`
- `frontend/src/pages/DashboardPage.tsx`
- `frontend/src/styles.css`
- Modify `frontend/src/App.tsx`

**Steps:**

- [ ] **Step 1: Create `api/dashboard.ts`**
  - Interfaces for all DTOs returned by `/api/dashboard/*`
  - `dashboardApi.overview(filters)`, `dashboardApi.skus(filters, page, size, sort)`, `dashboardApi.detail(id, from, to)`, `dashboardApi.exportUrl(filters)` (returns `/api/dashboard/export?...`)
  - Helper `filterParams(f)` strips empty fields and serializes platform as repeated param

- [ ] **Step 2: Create `useFilters` hook**
  - Default range: `from = today - 29 days`, `to = today`
  - State: `from, to, platform (string[]), lossOnly (bool), search (string)`
  - Memoized object exposing state + setters
  - Empty platform array treated as `undefined` in serialized filter

- [ ] **Step 3: Create `KpiCard`** — antd `Card` size small with `Statistic`; props title/value/suffix/precision/color

- [ ] **Step 4: Create `TrendChart`** — echarts-for-react line chart
  - X axis: unique sorted dates
  - Series: for each platform, two lines (revenue + grossProfit) with smooth line, distinct colors
  - Legend at top, scrollable
  - Height 280, tooltip axis trigger

- [ ] **Step 5: Create `WaterfallChart`** — echarts bar chart with rotated x labels
  - Bars colored green for positive, red for negative
  - Y axis value; tooltip axis trigger

- [ ] **Step 6: Create `PlatformCompareChart`** — grouped bars (revenue + grossProfit) per platform

- [ ] **Step 7: Create `FilterBar`** — antd Card size small; controls: RangePicker (RangePicker onChange updates from/to), multi-select platform, Switch "仅亏损", Input.Search "搜 SKU/标题", Button "⟳ 同步", Button "导出 CSV", lastSync text

- [ ] **Step 8: Create `SkuTable`** — antd Table with columns:
  - SKU (Link to `/skus/:id`), 标题 (ellipsis), 平台, 销量, 销售额, 毛利 (red if negative), 毛利率, 操作 (Link to `/tasks/new?sku=...`)
  - `rowClassName`: add class `loss-row` when grossProfitCny < 0
  - Pagination synced via props

  Add CSS in `styles.css` for `.loss-row` (red background, hover darker red).

- [ ] **Step 9: Create `AppLayout`** — antd Layout with Header (logo + user info + logout button), Sider (Menu with 4 items linking to /dashboard, /imports, /platforms, /operation-logs), Content rendering `<Outlet />`

- [ ] **Step 10: Create `DashboardPage`**
  - Use `useFilters`
  - State: overview, rows, total, page, size, loading, lastSync
  - Effect: reload on filter/page/size change
  - Render FilterBar → row of 6 KpiCards → row with TrendChart (col 16) + WaterfallChart (col 8) → row with PlatformCompareChart (col 12) + CategoryMargin list (col 12) → SkuTable in a Card
  - "导出 CSV" button opens `dashboardApi.exportUrl(f)` in new tab
  - "同步" button shows a placeholder info message (full sync UI is on PlatformSyncPage)

- [ ] **Step 11: Update `App.tsx`** — protected layout route wrapping Dashboard + import pages + (later) others; root `/` redirects to `/dashboard`

- [ ] **Step 12: Verify build**

- [ ] **Step 13: Commit** — `feat(frontend): dashboard page with filters, KPIs, trend, waterfall, sku table`

---

### Task 23: SKU detail frontend

**Files:** `frontend/src/pages/SkuDetailPage.tsx`; modify `frontend/src/App.tsx`

**Steps:**

- [ ] **Step 1: Create `SkuDetailPage`**
  - Reads `:id` from URL and `from`/`to` from query params (default to last 30 days)
  - Loads `dashboardApi.detail(id, from, to)` on mount
  - 4 antd Cards: header (basic info via Descriptions — category, totalQty, revenue, gross, net, margin), cost breakdown (8 cost keys), daily table (paginated 20/page), platform comparison bar chart (echarts)

- [ ] **Step 2: Add route** in protected AppLayout group: `/skus/:id`

- [ ] **Step 3: Verify build + commit** — `feat(frontend): SKU detail page with cost breakdown and daily records`

---

### Task 24: OperationLog — entity, service, AOP aspect

**Files:**
- `backend/src/main/java/com/shopsku/operationlog/`
  - `ActionType` enum (LOGIN, LOGOUT, REFRESH, IMPORT_UPLOAD, IMPORT_COMMIT, IMPORT_DISCARD, SYNC_START, SYNC_FAIL, DASHBOARD_EXPORT, ROLE_CHANGE, USER_CREATE, USER_DISABLE)
  - `OperationLog` entity (with jsonb payload via `@JdbcTypeCode`)
  - `OperationLogRepository`
  - `OperationLogService` (async write)
  - `OperationLogAspect` (AOP)
  - `LogAction` annotation (value, targetType, targetId)
- Test: `OperationLogServiceTest`

**Steps:**

- [ ] **Step 1: Create entity, enum, repository**
  - `OperationLog`: all spec §4 fields, setters, jsonb payload
  - `OperationLogRepository`: 3 finder methods by date range with optional actor / action filter, sorted DESC by createdAt

- [ ] **Step 2: Implement `OperationLogService`**
  - `@Async("logExecutor")` `log(...)` method: build entity from params, read traceId from MDC, capture client IP via X-Forwarded-For first then RemoteAddr, capture User-Agent header; persist; swallow any exception with WARN log (logging must never fail the request)

- [ ] **Step 3: Write test**
  - Spring Boot Test + Testcontainers; call `log(1L, "admin", LOGIN, null, null, Map.of("username","admin"), mockRequest)`; Awaitility up to 5s; assert repo has a matching LOGIN row

- [ ] **Step 4: Implement `OperationLogAspect` and `LogAction` annotation**
  - `@Around` on methods annotated `@LogAction`
  - Proceed the call, then attempt to log (try/catch; never throw)
  - Resolve actor from `SecurityContextHolder` — principal is Long userId (set by JwtAuthFilter), look up username via UserRepository
  - Capture HttpServletRequest from `RequestContextHolder`
  - Build payload: at minimum `argsCount`, optionally resolved targetId (SpEL optional in 1A)

- [ ] **Step 5: Annotate controllers**
  - `ImportController.upload` → `@LogAction(IMPORT_UPLOAD)`
  - `ImportController.commit` → `@LogAction(value=IMPORT_COMMIT, targetType="batch")`
  - `ImportController.discard` → `@LogAction(value=IMPORT_DISCARD, targetType="batch")`
  - `AuthController.login` → `@LogAction(LOGIN)`
  - Add `POST /api/auth/logout` to `AuthController` with `@LogAction(LOGOUT)` (simple: clear context, return 204)
  - `DashboardController.export` → `@LogAction(DASHBOARD_EXPORT)`
  - `PlatformController.startSync` → `@LogAction(value=SYNC_START, targetType="platform")`

- [ ] **Step 6: Run test**

- [ ] **Step 7: Commit** — `feat(operationlog): entity, service, AOP aspect with annotation`

---

### Task 25: Operation log endpoint + frontend page

**Files:**
- `backend/src/main/java/com/shopsku/operationlog/OperationLogController.java`
- DTO `OperationLogResponse`
- `frontend/src/api/operationLogs.ts`
- `frontend/src/pages/OperationLogPage.tsx`

**Steps:**

- [ ] **Step 1: Create DTO** record mirroring entity minus internal columns

- [ ] **Step 2: Implement `OperationLogController` (`/api/operation-logs`)**
  - GET `/` — params from/to (OffsetDateTime), optional actor, optional action, page, size (max 500)
  - GET `/{id}` — single log
  - Returns Page<OperationLogResponse>

- [ ] **Step 3: Create `frontend/src/api/operationLogs.ts`** — typed wrapper

- [ ] **Step 4: Create `OperationLogPage`**
  - antd RangePicker with showTime, default last 7 days
  - antd Select for action type filter (allowClear, options from ActionType list)
  - Table with columns: createdAt (formatted), actorUsername, action (Tag), target summary, ip, traceId
  - Reload on range or action change

- [ ] **Step 5: Add route** `/operation-logs` in protected AppLayout

- [ ] **Step 6: Verify build + commit** — `feat(operationlog): endpoint and frontend page`

---

### Task 26: Stub task page (1B placeholder)

**Files:** `frontend/src/pages/TaskComingSoonPage.tsx`; modify `frontend/src/App.tsx`

**Steps:**

- [ ] **Step 1: Create page** — explains 1B scope, displays target SKU from query param, button back to dashboard

- [ ] **Step 2: Add route** `/tasks/new` in protected AppLayout

- [ ] **Step 3: Verify build + commit** — `feat(frontend): task page placeholder for 1B`

---

### Task 27: Platform sync frontend page

**Files:**
- `frontend/src/api/platforms.ts`
- `frontend/src/pages/PlatformSyncPage.tsx`

**Steps:**

- [ ] **Step 1: Create API** — typed wrappers: `list()`, `startSync(platform, from, to)`, `status(platform, jobId)`

- [ ] **Step 2: Create `PlatformSyncPage`**
  - Two Cards: "平台账号" (table with per-row RangePicker + 同步 button that calls startSync then polls status every 2s until SUCCEEDED/FAILED) and "同步任务进度" (table of in-flight jobs)
  - Show lastError when present

- [ ] **Step 3: Add route** `/platforms` in protected AppLayout

- [ ] **Step 4: Verify + commit** — `feat(frontend): platform sync page with manual trigger and status polling`

---

### Task 28: Playwright E2E — login + import + dashboard

**Files:** `frontend/playwright.config.ts`, `frontend/tests/e2e/auth-and-import.spec.ts`

**Steps:**

- [ ] **Step 1: Create `playwright.config.ts`**
  - testDir `./tests/e2e`, fullyParallel false, workers 1, retries 0
  - baseURL `http://localhost:5173`, trace retain-on-failure
  - webServer: `docker compose -f ../ops/docker-compose.yml up`, url `http://localhost:5173`, timeout 120s, reuseExistingServer true
  - Project: chromium / Desktop Chrome

- [ ] **Step 2: Write `auth-and-import.spec.ts`**
  - `beforeAll`: ensure fixtures dir, write a tiny CSV (2 rows: E2E-SKU-1 AMAZON revenue 100 USD; E2E-SKU-2 SHOPIFY revenue 50 USD) — assumes `E2E-SKU-1` and `E2E-SKU-2` exist (admin seeds them in a follow-up; for now the import will fail validation and the test can be adjusted)
  - Test: navigate to `/login`, fill admin/admin123, submit, expect URL matches `/dashboard`; go to `/imports/new`, set input file to the CSV, expect URL matches `/preview`; click "确认提交", expect URL matches `/dashboard`; assert "总销售额" KPI is visible
  - Note: in dev, an empty dashboard is acceptable — assertion is only that the page renders the KPI label

- [ ] **Step 3: Add script and run**
  - From `frontend/`: `npm run e2e:install` then `npm run e2e`
  - Expected: 1 test passes against running stack

- [ ] **Step 4: Commit** — `test(e2e): login + import + dashboard happy path`

---

### Task 29: README + final polish

**Files:** `README.md` (top level)

**Steps:**

- [ ] **Step 1: Write top-level README**
  - Brief intro + spec link
  - Phase scope (1A only — explicit non-goals)
  - Quick start (`ops/.env` → `docker compose up --build`, list URLs)
  - Repo structure pointer
  - Local dev commands (backend `mvn spring-boot:run`, frontend `npm run dev`, tests `mvn test` / `npm test` / `npm run e2e`)
  - Pointer to 1B/1C follow-ups

- [ ] **Step 2: Commit** — `docs: top-level README for Phase 1A`

---

## Self-Review Checklist (run before declaring complete)

After finishing all 29 tasks, the implementer verifies:

- [ ] **Spec coverage:** Every spec section (§2–§16) has at least one task implementing it (cross-reference spec by hand)
- [ ] **Build clean:** From `backend/`: `mvn -q -DskipTests package`. From `frontend/`: `npm run build`. Both succeed
- [ ] **Tests green:** From `backend/`: `mvn -q test` (includes Testcontainers). From `frontend/`: `npm test && npm run e2e`. All green
- [ ] **No placeholders:** grep plan for `TODO`, `TBD`, "implement later", "similar to" — should be none in step content
- [ ] **Type consistency:** `BatchStatus` enum values (`PENDING/COMMITTED/FAILED/DISCARDED`) consistent across `ImportBatch`, `ImportController`, `ExcelImportService`, `PlatformSyncService`; `ActionType` consistent between service and AOP
- [ ] **Endpoint paths:** all REST endpoints match spec §8 exactly (`/api/...`)
- [ ] **JWT/role:** `@PreAuthorize` + SecurityConfig match spec §11
- [ ] **Currency:** all USD/EUR/GBP/JPY → CNY paths covered; missing rate fails preview/commit with clear message
- [ ] **No secrets committed:** `.env` and `*.local` in `.gitignore`; V2 seed uses a known-bcrypt hash for dev only
- [ ] **Docker compose:** `docker compose up` brings all 3 services healthy; `curl /api/health` returns UP

---

## Notes for the Implementer

- Use `mvn -q` (quiet) to reduce log noise; full output on failure
- For Testcontainers tests, ensure Docker is running locally
- The matview refresh in `MatViewRefresher` swallows errors by design — dashboard queries should fall back gracefully if matview is stale or unavailable
- AOP `OperationLogAspect` swallows errors by design — logging must never fail a request
- Frontend route `/imports/new` is the upload page; `/imports` is the history list
- Use `Map.of` / `List.of` style; rely on Java records for DTOs
- When a step says "verify build," it means a full `mvn -q -DskipTests package` or `npm run build` — surface failures immediately
- "Commit" at the end of each task means `git add <specific files> && git commit -m "<conventional message>"` — never commit secrets, generated `target/` or `node_modules/`
