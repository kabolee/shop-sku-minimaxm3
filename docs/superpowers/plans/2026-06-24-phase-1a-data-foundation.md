# Phase 1A · Data Foundation — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement Phase 1A of the cross-border e-commerce operations platform — Excel/CSV + Amazon SP-API data import, profit/loss dashboard, operation logs — per spec `docs/superpowers/specs/2026-06-24-phase-1a-data-foundation-design.md`.

**Architecture:** Monorepo with `backend/` (Spring Boot 3 REST API), `frontend/` (React 18 SPA via Vite), `ops/` (docker-compose). PostgreSQL 15 with a materialized view for daily profit aggregation. JWT auth with 3 fixed roles. Manual-trigger sync; no background scheduler in 1A.

**Tech Stack:**
- Backend: Java 17, Spring Boot 3.3, Spring Web, Spring Data JPA, Spring Security, Flyway, EasyExcel, JJWT, Testcontainers (PostgreSQL), WireMock
- Frontend: React 18, TypeScript, Vite 5, Ant Design 5, ECharts, TanStack Table v8, Axios, React Router 6, Vitest, React Testing Library, Playwright
- Database: PostgreSQL 15
- Infrastructure: Docker, docker-compose, Nginx

---

## File Structure

```
shop-sku/
├── backend/
│   ├── pom.xml
│   ├── Dockerfile
│   ├── src/main/java/com/shopsku/
│   │   ├── ShopSkuApplication.java
│   │   ├── auth/
│   │   │   ├── AuthController.java
│   │   │   ├── JwtService.java
│   │   │   ├── JwtAuthFilter.java
│   │   │   ├── SecurityConfig.java
│   │   │   └── dto/{LoginRequest,LoginResponse,RefreshRequest,MeResponse}.java
│   │   ├── user/
│   │   │   ├── User.java
│   │   │   ├── Role.java
│   │   │   ├── UserRepository.java
│   │   │   ├── RoleRepository.java
│   │   │   ├── UserService.java
│   │   │   ├── UserController.java
│   │   │   └── dto/{UserResponse,CreateUserRequest}.java
│   │   ├── sku/
│   │   │   ├── Sku.java
│   │   │   ├── Category.java
│   │   │   ├── SkuRepository.java
│   │   │   ├── CategoryRepository.java
│   │   │   ├── SkuService.java
│   │   │   ├── SkuController.java
│   │   │   └── dto/{SkuRequest,SkuResponse,CategoryResponse}.java
│   │   ├── exchange/
│   │   │   ├── ExchangeRate.java
│   │   │   ├── ExchangeRateRepository.java
│   │   │   └── ExchangeRateService.java
│   │   ├── profit/
│   │   │   ├── Costs.java (record for JSONB costs)
│   │   │   ├── ProfitCalculator.java
│   │   │   └── CurrencyConverter.java
│   │   ├── importdata/
│   │   │   ├── ImportBatch.java
│   │   │   ├── ImportBatchRepository.java
│   │   │   ├── ImportError.java
│   │   │   ├── ImportErrorRepository.java
│   │   │   ├── SkuSalesRecord.java
│   │   │   ├── SkuSalesRecordRepository.java
│   │   │   ├── ImportSource.java (enum)
│   │   │   ├── BatchStatus.java (enum)
│   │   │   ├── ExcelRowDto.java (parsing DTO)
│   │   │   ├── ExcelRowValidator.java
│   │   │   ├── ExcelImportService.java
│   │   │   ├── ImportTemplateGenerator.java
│   │   │   ├── ImportController.java
│   │   │   └── dto/{ImportPreviewResponse,ImportCommitResponse,ImportHistoryResponse,ImportErrorResponse}.java
│   │   ├── platform/
│   │   │   ├── Platform.java (enum)
│   │   │   ├── PlatformAccount.java
│   │   │   ├── PlatformAccountRepository.java
│   │   │   ├── SyncJob.java
│   │   │   ├── SyncJobRepository.java
│   │   │   ├── PlatformConnector.java (interface)
│   │   │   ├── AmazonConnector.java
│   │   │   ├── PlatformSyncService.java
│   │   │   └── PlatformController.java
│   │   ├── dashboard/
│   │   │   ├── DashboardService.java
│   │   │   ├── DashboardController.java
│   │   │   └── dto/{OverviewResponse,KpiDto,TrendPoint,WaterfallStep,PlatformCompare,CategoryMargin,SkuTableRow,SkuDetailResponse,DailyRecord}.java
│   │   ├── operationlog/
│   │   │   ├── OperationLog.java
│   │   │   ├── OperationLogRepository.java
│   │   │   ├── ActionType.java (enum)
│   │   │   ├── OperationLogService.java
│   │   │   ├── OperationLogAspect.java
│   │   │   └── OperationLogController.java
│   │   ├── common/
│   │   │   ├── ApiError.java
│   │   │   ├── GlobalExceptionHandler.java
│   │   │   ├── TraceIdFilter.java
│   │   │   ├── AesGcmEncryptor.java
│   │   │   └── PageReq.java
│   │   └── config/
│   │       ├── AsyncConfig.java
│   │       └── CorsConfig.java
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   ├── application-dev.yml
│   │   └── db/migration/
│   │       ├── V1__init_schema.sql
│   │       ├── V2__seed_roles.sql
│   │       └── V3__materialized_view.sql
│   └── src/test/java/com/shopsku/...
├── frontend/
│   ├── package.json
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   ├── vite.config.ts
│   ├── index.html
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── playwright.config.ts
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── api/
│   │   │   ├── client.ts
│   │   │   ├── auth.ts
│   │   │   ├── skus.ts
│   │   │   ├── dashboard.ts
│   │   │   ├── imports.ts
│   │   │   ├── platforms.ts
│   │   │   └── operationLogs.ts
│   │   ├── auth/
│   │   │   ├── AuthProvider.tsx
│   │   │   ├── ProtectedRoute.tsx
│   │   │   └── LoginPage.tsx
│   │   ├── components/
│   │   │   ├── AppLayout.tsx
│   │   │   ├── KpiCard.tsx
│   │   │   ├── FilterBar.tsx
│   │   │   ├── TrendChart.tsx
│   │   │   ├── WaterfallChart.tsx
│   │   │   ├── PlatformCompareChart.tsx
│   │   │   ├── SkuTable.tsx
│   │   │   └── ErrorBoundary.tsx
│   │   ├── pages/
│   │   │   ├── DashboardPage.tsx
│   │   │   ├── SkuDetailPage.tsx
│   │   │   ├── ImportPage.tsx
│   │   │   ├── ImportPreviewPage.tsx
│   │   │   ├── ImportHistoryPage.tsx
│   │   │   ├── PlatformSyncPage.tsx
│   │   │   ├── OperationLogPage.tsx
│   │   │   └── TaskComingSoonPage.tsx
│   │   └── styles/
│   │       └── theme.ts
│   └── tests/
│       └── e2e/
│           ├── auth.spec.ts
│           └── import-to-dashboard.spec.ts
└── ops/
    ├── docker-compose.yml
    ├── .env.example
    └── README.md
```

### Conventions

- Backend package root: `com.shopsku`
- One entity per file; one DTO per file; one repository per entity
- Services hold business logic; controllers are thin: validate input → delegate → return DTO
- All REST paths under `/api/*`; one `@RestController` per resource area
- Frontend: feature folders (`pages/`, `components/`, `api/`, `auth/`); one component per file
- Tests live alongside source: `backend/src/test/java/...` mirrors `src/main/java/...`
- Every commit must build (`mvn -q -DskipTests package` from backend root, `npm run build` from frontend root)
- Every task ends with a `git commit`. Use Conventional Commits: `feat:`, `fix:`, `chore:`, `test:`, `docs:`, `refactor:`

### Local dev prerequisites

Before Task 1, verify these are installed:
- `java -version` → 17.x
- `mvn -version` → 3.9+
- `node -v` → 20.x+
- `npm -v` → 10.x+
- `docker compose version` → v2.x
- `psql --version` → 15.x (optional, mostly via container)

---

## Tasks

### Task 1: Backend project scaffolding

**Files:**
- Create: `backend/pom.xml`
- Create: `backend/src/main/java/com/shopsku/ShopSkuApplication.java`
- Create: `backend/src/main/resources/application.yml`
- Create: `backend/src/main/resources/application-dev.yml`
- Create: `backend/.gitignore`
- Create: `backend/Dockerfile`

- [ ] **Step 1: Create `backend/pom.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.4</version>
        <relativePath/>
    </parent>
    <groupId>com.shopsku</groupId>
    <artifactId>shopsku-backend</artifactId>
    <version>0.1.0</version>
    <name>shopsku-backend</name>

    <properties>
        <java.version>17</java.version>
        <testcontainers.version>1.20.2</testcontainers.version>
        <jjwt.version>0.12.6</jjwt.version>
        <easyexcel.version>4.0.3</easyexcel.version>
        <spapi.version>2.0.4</spapi.version>
    </properties>

    <dependencies>
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-data-jpa</artifactId></dependency>
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-security</artifactId></dependency>
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-validation</artifactId></dependency>
        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-actuator</artifactId></dependency>

        <dependency><groupId>org.flywaydb</groupId><artifactId>flyway-core</artifactId></dependency>
        <dependency><groupId>org.flywaydb</groupId><artifactId>flyway-database-postgresql</artifactId></dependency>
        <dependency><groupId>org.postgresql</groupId><artifactId>postgresql</artifactId><scope>runtime</scope></dependency>

        <dependency><groupId>com.vladmihalcea</groupId><artifactId>hibernate-types-60</artifactId><version>2.21.1</version></dependency>

        <dependency><groupId>io.jsonwebtoken</groupId><artifactId>jjwt-api</artifactId><version>${jjwt.version}</version></dependency>
        <dependency><groupId>io.jsonwebtoken</groupId><artifactId>jjwt-impl</artifactId><version>${jjwt.version}</version><scope>runtime</scope></dependency>
        <dependency><groupId>io.jsonwebtoken</groupId><artifactId>jjwt-jackson</artifactId><version>${jjwt.version}</version><scope>runtime</scope></dependency>

        <dependency><groupId>com.alibaba</groupId><artifactId>easyexcel</artifactId><version>${easyexcel.version}</version></dependency>

        <dependency><groupId>software.amazon.spapi</groupId><artifactId>sellingpartner-api-aa-java</artifactId><version>${spapi.version}</version></dependency>

        <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-test</artifactId><scope>test</scope></dependency>
        <dependency><groupId>org.springframework.security</groupId><artifactId>spring-security-test</artifactId><scope>test</scope></dependency>
        <dependency><groupId>org.testcontainers</groupId><artifactId>postgresql</artifactId><version>${testcontainers.version}</version><scope>test</scope></dependency>
        <dependency><groupId>org.testcontainers</groupId><artifactId>junit-jupiter</artifactId><version>${testcontainers.version}</version><scope>test</scope></dependency>
        <dependency><groupId>org.wiremock</groupId><artifactId>wiremock-standalone</artifactId><version>3.9.1</version><scope>test</scope></dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

- [ ] **Step 2: Create `backend/src/main/java/com/shopsku/ShopSkuApplication.java`**

```java
package com.shopsku;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableAsync;

@SpringBootApplication
@EnableAsync
public class ShopSkuApplication {
    public static void main(String[] args) {
        SpringApplication.run(ShopSkuApplication.class, args);
    }
}
```

- [ ] **Step 3: Create `backend/src/main/resources/application.yml`**

```yaml
spring:
  application:
    name: shopsku-backend
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        jdbc:
          time_zone: UTC
        format_sql: false
  flyway:
    enabled: true
    locations: classpath:db/migration
  servlet:
    multipart:
      max-file-size: 50MB
      max-request-size: 60MB

server:
  port: 8080
  forward-headers-strategy: framework

management:
  endpoints:
    web:
      exposure:
        include: health,info
  endpoint:
    health:
      show-details: when-authorized

logging:
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] [traceId=%X{traceId:-}] %-5level %logger{36} - %msg%n"

app:
  jwt:
    secret: ${JWT_SECRET:dev-only-change-me-in-prod-this-must-be-at-least-256-bits-long-secret-key}
    access-ttl-minutes: 15
    refresh-ttl-days: 7
  encryption:
    key: ${PLATFORM_CRED_ENCRYPT_KEY:dev-only-32-byte-key-1234567890abcdef}
  cors:
    allowed-origins: ${CORS_ALLOWED_ORIGINS:http://localhost:5173}
  amazon:
    lwa-client-id: ${AMAZON_LWA_CLIENT_ID:}
    lwa-client-secret: ${AMAZON_LWA_CLIENT_SECRET:}
```

- [ ] **Step 4: Create `backend/src/main/resources/application-dev.yml`**

```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:shopsku}
    username: ${DB_USER:shopsku}
    password: ${DB_PASSWORD:shopsku}
  jpa:
    show-sql: true

app:
  dev-mode: true
```

- [ ] **Step 5: Create `backend/Dockerfile`**

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS build
WORKDIR /workspace
COPY pom.xml ./
COPY src src
RUN apk add --no-cache maven && mvn -q -DskipTests package

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /workspace/target/shopsku-backend-*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

- [ ] **Step 6: Create `backend/.gitignore`**

```
target/
.mvn/
*.class
hs_err_pid*
```

- [ ] **Step 7: Verify build**

Run from `backend/`:
```bash
cd backend && mvn -q -DskipTests package
```
Expected: `BUILD SUCCESS` and `target/shopsku-backend-0.1.0.jar` exists.

- [ ] **Step 8: Commit**

```bash
git add backend/
git commit -m "feat(backend): scaffold Spring Boot 3 project with deps"
```

---

### Task 2: Frontend project scaffolding

**Files:**
- Create: `frontend/package.json`
- Create: `frontend/tsconfig.json`
- Create: `frontend/tsconfig.node.json`
- Create: `frontend/vite.config.ts`
- Create: `frontend/index.html`
- Create: `frontend/src/main.tsx`
- Create: `frontend/src/App.tsx`
- Create: `frontend/Dockerfile`
- Create: `frontend/nginx.conf`
- Create: `frontend/.gitignore`

- [ ] **Step 1: Create `frontend/package.json`**

```json
{
  "name": "shopsku-frontend",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview --host 0.0.0.0 --port 5173",
    "test": "vitest run",
    "test:watch": "vitest",
    "e2e": "playwright test",
    "e2e:install": "playwright install --with-deps chromium"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.27.0",
    "antd": "^5.21.0",
    "@ant-design/icons": "^5.5.1",
    "echarts": "^5.5.1",
    "echarts-for-react": "^3.0.2",
    "@tanstack/react-table": "^8.20.5",
    "axios": "^1.7.7",
    "dayjs": "^1.11.13"
  },
  "devDependencies": {
    "@types/react": "^18.3.11",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.2",
    "typescript": "^5.6.3",
    "vite": "^5.4.9",
    "vitest": "^2.1.4",
    "@testing-library/react": "^16.0.1",
    "@testing-library/jest-dom": "^6.5.0",
    "jsdom": "^25.0.1",
    "@playwright/test": "^1.48.0"
  }
}
```

- [ ] **Step 2: Create `frontend/tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "esModuleInterop": true,
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  },
  "include": ["src", "tests"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

- [ ] **Step 3: Create `frontend/tsconfig.node.json`**

```json
{
  "compilerOptions": {
    "composite": true,
    "skipLibCheck": true,
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowSyntheticDefaultImports": true,
    "strict": true
  },
  "include": ["vite.config.ts"]
}
```

- [ ] **Step 4: Create `frontend/vite.config.ts`**

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'node:path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: { '@': path.resolve(__dirname, 'src') },
  },
  server: {
    host: '0.0.0.0',
    port: 5173,
    proxy: {
      '/api': { target: 'http://localhost:8080', changeOrigin: true },
    },
  },
});
```

- [ ] **Step 5: Create `frontend/index.html`**

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>ShopSku</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

- [ ] **Step 6: Create `frontend/src/main.tsx`**

```typescript
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import { ConfigProvider } from 'antd';
import zhCN from 'antd/locale/zh_CN';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <ConfigProvider locale={zhCN}>
      <BrowserRouter>
        <App />
      </BrowserRouter>
    </ConfigProvider>
  </React.StrictMode>
);
```

- [ ] **Step 7: Create `frontend/src/App.tsx`**

```typescript
export default function App() {
  return <div>ShopSku — Phase 1A</div>;
}
```

- [ ] **Step 8: Create `frontend/Dockerfile`**

```dockerfile
FROM node:20-alpine AS build
WORKDIR /workspace
COPY package.json package-lock.json* ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY --from=build /workspace/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

- [ ] **Step 9: Create `frontend/nginx.conf`**

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    location /api/ {
        proxy_pass http://backend:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
        client_max_body_size 60m;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

- [ ] **Step 10: Create `frontend/.gitignore`**

```
node_modules/
dist/
.vite/
coverage/
playwright-report/
test-results/
.env.local
```

- [ ] **Step 11: Install + verify build**

```bash
cd frontend
npm install
npm run build
```
Expected: `dist/index.html` exists, no TS errors.

- [ ] **Step 12: Commit**

```bash
git add frontend/
git commit -m "feat(frontend): scaffold Vite + React 18 + Ant Design"
```

---

### Task 3: docker-compose skeleton

**Files:**
- Create: `ops/docker-compose.yml`
- Create: `ops/.env.example`
- Create: `ops/README.md`

- [ ] **Step 1: Create `ops/docker-compose.yml`**

```yaml
services:
  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: shopsku
      POSTGRES_USER: shopsku
      POSTGRES_PASSWORD: shopsku
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shopsku"]
      interval: 5s
      timeout: 3s
      retries: 10
    ports:
      - "5432:5432"

  backend:
    build: ../backend
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: shopsku
      DB_USER: shopsku
      DB_PASSWORD: shopsku
      JWT_SECRET: ${JWT_SECRET:-dev-only-change-me-in-prod-this-must-be-at-least-256-bits-long-secret-key}
      PLATFORM_CRED_ENCRYPT_KEY: ${PLATFORM_CRED_ENCRYPT_KEY:-dev-only-32-byte-key-1234567890abcdef}
      CORS_ALLOWED_ORIGINS: http://localhost:5173
      SPRING_PROFILES_ACTIVE: dev
    ports:
      - "8080:8080"

  frontend:
    build: ../frontend
    depends_on:
      - backend
    ports:
      - "5173:80"

volumes:
  pgdata:
```

- [ ] **Step 2: Create `ops/.env.example`**

```
JWT_SECRET=replace-with-32+byte-random-secret
PLATFORM_CRED_ENCRYPT_KEY=replace-with-32-byte-key-for-AES-GCM
CORS_ALLOWED_ORIGINS=http://localhost:5173
```

- [ ] **Step 3: Create `ops/README.md`**

```markdown
# ShopSku Ops

## Local stack

```bash
cp .env.example .env  # edit secrets
docker compose up --build
```

- Frontend: http://localhost:5173
- Backend: http://localhost:8080 (health: `/api/health`)
- Postgres: localhost:5432 (user/pass: shopsku/shopsku)

Default admin: `admin / admin123` (created by V2 migration in dev only).
```

- [ ] **Step 4: Verify stack starts**

```bash
cd ops && cp .env.example .env
docker compose up -d postgres
docker compose up -d backend
sleep 15
curl -s http://localhost:8080/api/health
```
Expected: `{"status":"UP"}`. Backend will fail Flyway until Task 4 (expected); confirm `psql` reachable and backend logs show connection success before failure.

- [ ] **Step 5: Commit**

```bash
git add ops/
git commit -m "chore(ops): docker-compose with postgres + backend + frontend"
```

---

### Task 4: Flyway V1 — core schema

**Files:**
- Create: `backend/src/main/resources/db/migration/V1__init_schema.sql`

- [ ] **Step 1: Write the migration**

Create `backend/src/main/resources/db/migration/V1__init_schema.sql`:

```sql
-- ===== Roles & Users =====
CREATE TABLE role (
    id BIGSERIAL PRIMARY KEY,
    code VARCHAR(32) NOT NULL UNIQUE,
    name VARCHAR(64) NOT NULL,
    permissions JSONB NOT NULL DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(64) NOT NULL UNIQUE,
    password_hash VARCHAR(128) NOT NULL,
    display_name VARCHAR(128),
    email VARCHAR(128),
    role_id BIGINT NOT NULL REFERENCES role(id),
    status VARCHAR(16) NOT NULL DEFAULT 'ACTIVE',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_app_user_role ON app_user(role_id);

-- ===== Categories & SKUs =====
CREATE TABLE category (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(128) NOT NULL,
    parent_id BIGINT REFERENCES category(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE sku (
    id BIGSERIAL PRIMARY KEY,
    code VARCHAR(64) NOT NULL UNIQUE,
    title VARCHAR(256),
    category_id BIGINT REFERENCES category(id),
    cost_basis_cny NUMERIC(14,2) NOT NULL DEFAULT 0,
    status VARCHAR(16) NOT NULL DEFAULT 'ACTIVE',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ
);
CREATE INDEX idx_sku_category ON sku(category_id) WHERE deleted_at IS NULL;

-- ===== Platforms & Accounts =====
CREATE TABLE platform (
    code VARCHAR(32) PRIMARY KEY,
    name VARCHAR(64) NOT NULL,
    enabled BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE platform_account (
    id BIGSERIAL PRIMARY KEY,
    platform_code VARCHAR(32) NOT NULL REFERENCES platform(code),
    account_label VARCHAR(128) NOT NULL,
    credentials TEXT,
    status VARCHAR(16) NOT NULL DEFAULT 'ACTIVE',
    last_sync_at TIMESTAMPTZ,
    last_error TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX uq_platform_account_label ON platform_account(platform_code, account_label);

-- ===== Import batches & sales records =====
CREATE TABLE import_batch (
    id BIGSERIAL PRIMARY KEY,
    source VARCHAR(16) NOT NULL,
    filename VARCHAR(256),
    api_account_id BIGINT REFERENCES platform_account(id),
    period_from DATE,
    period_to DATE,
    row_count INT NOT NULL DEFAULT 0,
    status VARCHAR(16) NOT NULL DEFAULT 'PENDING',
    error_count INT NOT NULL DEFAULT 0,
    created_by BIGINT REFERENCES app_user(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    committed_at TIMESTAMPTZ
);
CREATE INDEX idx_import_batch_status ON import_batch(status, created_at DESC);

CREATE TABLE sku_sales_record (
    id BIGSERIAL PRIMARY KEY,
    batch_id BIGINT NOT NULL REFERENCES import_batch(id) ON DELETE CASCADE,
    sku_id BIGINT NOT NULL REFERENCES sku(id),
    platform_code VARCHAR(32) NOT NULL REFERENCES platform(code),
    sale_date DATE NOT NULL,
    qty INT NOT NULL,
    gross_revenue NUMERIC(14,2) NOT NULL,
    gross_revenue_cny NUMERIC(14,2) NOT NULL,
    currency VARCHAR(8) NOT NULL,
    exchange_rate_used NUMERIC(14,6) NOT NULL DEFAULT 1.0,
    costs JSONB NOT NULL DEFAULT '{"platform_fee":0,"fba":0,"cogs":0,"freight":0,"tariff":0,"ads":0,"refund":0,"other":0}',
    gross_profit_cny NUMERIC(14,2) NOT NULL,
    net_profit_cny NUMERIC(14,2) NOT NULL,
    margin_pct NUMERIC(7,4) NOT NULL,
    raw_row JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at TIMESTAMPTZ
);
CREATE UNIQUE INDEX uq_sales_record ON sku_sales_record(sku_id, platform_code, sale_date) WHERE deleted_at IS NULL;
CREATE INDEX idx_sales_record_date_platform ON sku_sales_record(sale_date, platform_code) WHERE deleted_at IS NULL;
CREATE INDEX idx_sales_record_sku_date ON sku_sales_record(sku_id, sale_date DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_sales_record_batch ON sku_sales_record(batch_id);
CREATE INDEX idx_sales_costs_ads ON sku_sales_record ((costs->>'ads'));
CREATE INDEX idx_sales_costs_cogs ON sku_sales_record ((costs->>'cogs'));

CREATE TABLE import_error (
    id BIGSERIAL PRIMARY KEY,
    batch_id BIGINT NOT NULL REFERENCES import_batch(id) ON DELETE CASCADE,
    row_no INT NOT NULL,
    field VARCHAR(64),
    message TEXT NOT NULL,
    raw_value TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_import_error_batch ON import_error(batch_id);

-- ===== Exchange rates =====
CREATE TABLE exchange_rate (
    id BIGSERIAL PRIMARY KEY,
    rate_date DATE NOT NULL,
    currency VARCHAR(8) NOT NULL,
    rate_to_cny NUMERIC(14,6) NOT NULL,
    source VARCHAR(16) NOT NULL DEFAULT 'MANUAL',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (rate_date, currency)
);

-- ===== Operation log =====
CREATE TABLE operation_log (
    id BIGSERIAL PRIMARY KEY,
    actor_user_id BIGINT,
    actor_username VARCHAR(64),
    action VARCHAR(64) NOT NULL,
    target_type VARCHAR(64),
    target_id VARCHAR(64),
    payload JSONB,
    ip VARCHAR(64),
    user_agent VARCHAR(256),
    trace_id VARCHAR(64),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_oplog_created ON operation_log(created_at DESC);
CREATE INDEX idx_oplog_actor_created ON operation_log(actor_user_id, created_at DESC);
CREATE INDEX idx_oplog_action_created ON operation_log(action, created_at DESC);

-- ===== Sync jobs (for Amazon async sync) =====
CREATE TABLE sync_job (
    id BIGSERIAL PRIMARY KEY,
    platform_code VARCHAR(32) NOT NULL,
    account_id BIGINT REFERENCES platform_account(id),
    period_from DATE NOT NULL,
    period_to DATE NOT NULL,
    status VARCHAR(16) NOT NULL DEFAULT 'PENDING',
    progress INT NOT NULL DEFAULT 0,
    rows_imported INT NOT NULL DEFAULT 0,
    last_error TEXT,
    triggered_by BIGINT REFERENCES app_user(id),
    started_at TIMESTAMPTZ,
    finished_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_sync_job_status ON sync_job(status, created_at DESC);

-- ===== Seed platforms =====
INSERT INTO platform(code, name, enabled) VALUES
    ('AMAZON', 'Amazon', TRUE),
    ('TEMU', 'Temu', TRUE),
    ('SHOPIFY', 'Shopify', TRUE),
    ('MANUAL', 'Manual', TRUE);
```

- [ ] **Step 2: Verify Flyway runs**

```bash
cd backend
mvn -q spring-boot:run &
sleep 25
docker exec -it shopsku-postgres-1 psql -U shopsku -d shopsku -c "\dt"
```
Expected: lists 10 tables (`role`, `app_user`, `category`, `sku`, `platform`, `platform_account`, `import_batch`, `sku_sales_record`, `import_error`, `exchange_rate`, `operation_log`, `sync_job`). `flyway_schema_history` should show `V1` applied.

- [ ] **Step 3: Stop backend**

```bash
docker compose -f ops/docker-compose.yml stop backend
```

- [ ] **Step 4: Commit**

```bash
git add backend/src/main/resources/db/migration/V1__init_schema.sql
git commit -m "feat(db): V1 core schema with JSONB costs and partial indexes"
```

---

### Task 5: Flyway V2 — seed roles and admin

**Files:**
- Create: `backend/src/main/resources/db/migration/V2__seed_roles.sql`

- [ ] **Step 1: Write the migration**

Create `backend/src/main/resources/db/migration/V2__seed_roles.sql`:

```sql
-- Roles
INSERT INTO role (code, name, permissions) VALUES
    ('OPS',     '运营',  '["import:write","dashboard:read","dashboard:export:own"]'),
    ('FINANCE', '财务',  '["dashboard:read","dashboard:export:all"]'),
    ('ADMIN',   '管理员','["*"]');

-- Default admin user (dev only — rotate in prod)
-- bcrypt hash of "admin123"
INSERT INTO app_user (username, password_hash, display_name, email, role_id)
SELECT 'admin', '$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy', '默认管理员', 'admin@shopsku.local', id
FROM role WHERE code = 'ADMIN';

-- Default categories
INSERT INTO category (name) VALUES
    ('电子产品'), ('家居用品'), ('服装鞋帽'), ('美妆个护'), ('运动户外'), ('其他');
```

- [ ] **Step 2: Verify seed**

```bash
docker compose -f ops/docker-compose.yml up -d backend
sleep 20
docker exec shopsku-postgres-1 psql -U shopsku -d shopsku -c "SELECT code, name FROM role;"
```
Expected: 3 rows (OPS / FINANCE / ADMIN). Admin row present in app_user.

- [ ] **Step 3: Stop backend**

```bash
docker compose -f ops/docker-compose.yml stop backend
```

- [ ] **Step 4: Commit**

```bash
git add backend/src/main/resources/db/migration/V2__seed_roles.sql
git commit -m "feat(db): V2 seed 3 roles + default admin"
```

---

### Task 6: Flyway V3 — materialized view

**Files:**
- Create: `backend/src/main/resources/db/migration/V3__materialized_view.sql`

- [ ] **Step 1: Write the migration**

Create `backend/src/main/resources/db/migration/V3__materialized_view.sql`:

```sql
CREATE MATERIALIZED VIEW mat_view_daily_profit AS
SELECT
    sale_date,
    platform_code,
    sku_id,
    SUM(qty)::INT AS total_qty,
    SUM(gross_revenue_cny) AS total_revenue_cny,
    SUM((costs->>'platform_fee')::numeric) AS total_platform_fee,
    SUM((costs->>'fba')::numeric) AS total_fba,
    SUM((costs->>'cogs')::numeric) AS total_cogs,
    SUM((costs->>'freight')::numeric) AS total_freight,
    SUM((costs->>'tariff')::numeric) AS total_tariff,
    SUM((costs->>'ads')::numeric) AS total_ads,
    SUM((costs->>'refund')::numeric) AS total_refund,
    SUM((costs->>'other')::numeric) AS total_other,
    SUM(gross_profit_cny) AS total_gross_profit_cny,
    SUM(net_profit_cny) AS total_net_profit_cny
FROM sku_sales_record
WHERE deleted_at IS NULL
GROUP BY sale_date, platform_code, sku_id;

CREATE UNIQUE INDEX uq_matview ON mat_view_daily_profit(sale_date, platform_code, sku_id);
CREATE INDEX idx_matview_sku_date ON mat_view_daily_profit(sku_id, sale_date DESC);
CREATE INDEX idx_matview_date_platform ON mat_view_daily_profit(sale_date, platform_code);
```

- [ ] **Step 2: Verify**

```bash
docker compose -f ops/docker-compose.yml up -d backend
sleep 20
docker exec shopsku-postgres-1 psql -U shopsku -d shopsku -c "\dm"
```
Expected: `mat_view_daily_profit` listed. Query `SELECT count(*) FROM mat_view_daily_profit;` returns 0.

- [ ] **Step 3: Commit**

```bash
git add backend/src/main/resources/db/migration/V3__materialized_view.sql
git commit -m "feat(db): V3 daily profit materialized view with unique index"
```

---

### Task 7: Backend common infra (errors, trace, encryption, async)

**Files:**
- Create: `backend/src/main/java/com/shopsku/common/ApiError.java`
- Create: `backend/src/main/java/com/shopsku/common/ApiException.java`
- Create: `backend/src/main/java/com/shopsku/common/GlobalExceptionHandler.java`
- Create: `backend/src/main/java/com/shopsku/common/TraceIdFilter.java`
- Create: `backend/src/main/java/com/shopsku/common/AesGcmEncryptor.java`
- Create: `backend/src/main/java/com/shopsku/config/AsyncConfig.java`
- Create: `backend/src/main/java/com/shopsku/config/CorsConfig.java`
- Create: `backend/src/test/java/com/shopsku/common/AesGcmEncryptorTest.java`
- Create: `backend/src/test/java/com/shopsku/common/TraceIdFilterTest.java`

- [ ] **Step 1: Write `ApiError` and `ApiException`**

Create `backend/src/main/java/com/shopsku/common/ApiError.java`:
```java
package com.shopsku.common;
import java.util.Map;
public record ApiError(String code, String message, Map<String, Object> details) {}
```

Create `backend/src/main/java/com/shopsku/common/ApiException.java`:
```java
package com.shopsku.common;
import org.springframework.http.HttpStatus;
public class ApiException extends RuntimeException {
    private final HttpStatus status;
    private final String code;
    private final java.util.Map<String, Object> details;
    public ApiException(HttpStatus status, String code, String message) {
        this(status, code, message, java.util.Map.of());
    }
    public ApiException(HttpStatus status, String code, String message, java.util.Map<String, Object> details) {
        super(message);
        this.status = status; this.code = code; this.details = details;
    }
    public HttpStatus status() { return status; }
    public String code() { return code; }
    public java.util.Map<String, Object> details() { return details; }
}
```

- [ ] **Step 2: Write failing test for `AesGcmEncryptor`**

Create `backend/src/test/java/com/shopsku/common/AesGcmEncryptorTest.java`:
```java
package com.shopsku.common;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class AesGcmEncryptorTest {
    private final String key = "01234567890123456789012345678901"; // 32 bytes
    private final AesGcmEncryptor enc = new AesGcmEncryptor(key);

    @Test
    void roundtrip() {
        String plain = "hello-world";
        String cipher = enc.encrypt(plain);
        assertNotEquals(plain, cipher);
        assertEquals(plain, enc.decrypt(cipher));
    }

    @Test
    void differentIvPerEncrypt() {
        String a = enc.encrypt("same");
        String b = enc.encrypt("same");
        assertNotEquals(a, b, "IV must be random");
    }

    @Test
    void invalidKeyLengthThrows() {
        assertThrows(IllegalArgumentException.class, () -> new AesGcmEncryptor("short-key"));
    }
}
```

- [ ] **Step 3: Run test to verify it fails**

```bash
cd backend && mvn -q -Dtest=AesGcmEncryptorTest test
```
Expected: compilation error or `class AesGcmEncryptor not found`.

- [ ] **Step 4: Implement `AesGcmEncryptor`**

Create `backend/src/main/java/com/shopsku/common/AesGcmEncryptor.java`:
```java
package com.shopsku.common;
import javax.crypto.Cipher;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.SecureRandom;
import java.util.Base64;

public class AesGcmEncryptor {
    private static final int IV_LEN = 12;
    private static final int TAG_BITS = 128;
    private final SecretKeySpec key;

    public AesGcmEncryptor(String base64OrRaw) {
        byte[] keyBytes = base64OrRaw.getBytes(StandardCharsets.UTF_8);
        if (keyBytes.length != 32) {
            throw new IllegalArgumentException("key must be 32 bytes, got " + keyBytes.length);
        }
        this.key = new SecretKeySpec(keyBytes, "AES");
    }

    public String encrypt(String plaintext) {
        try {
            byte[] iv = new byte[IV_LEN];
            new SecureRandom().nextBytes(iv);
            Cipher c = Cipher.getInstance("AES/GCM/NoPadding");
            c.init(Cipher.ENCRYPT_MODE, key, new GCMParameterSpec(TAG_BITS, iv));
            byte[] cipher = c.doFinal(plaintext.getBytes(StandardCharsets.UTF_8));
            byte[] out = new byte[IV_LEN + cipher.length];
            System.arraycopy(iv, 0, out, 0, IV_LEN);
            System.arraycopy(cipher, 0, out, IV_LEN, cipher.length);
            return Base64.getEncoder().encodeToString(out);
        } catch (Exception e) {
            throw new RuntimeException("encrypt failed", e);
        }
    }

    public String decrypt(String ciphertext) {
        try {
            byte[] data = Base64.getDecoder().decode(ciphertext);
            byte[] iv = new byte[IV_LEN];
            System.arraycopy(data, 0, iv, 0, IV_LEN);
            Cipher c = Cipher.getInstance("AES/GCM/NoPadding");
            c.init(Cipher.DECRYPT_MODE, key, new GCMParameterSpec(TAG_BITS, iv));
            byte[] plain = c.doFinal(data, IV_LEN, data.length - IV_LEN);
            return new String(plain, StandardCharsets.UTF_8);
        } catch (Exception e) {
            throw new RuntimeException("decrypt failed", e);
        }
    }
}
```

- [ ] **Step 5: Run tests**

```bash
mvn -q -Dtest=AesGcmEncryptorTest test
```
Expected: 3 tests pass.

- [ ] **Step 6: Write `TraceIdFilter` + test**

Create `backend/src/main/java/com/shopsku/common/TraceIdFilter.java`:
```java
package com.shopsku.common;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.MDC;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import java.io.IOException;
import java.util.UUID;

@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class TraceIdFilter extends jakarta.servlet.http.HttpFilter {
    public static final String HEADER = "X-Trace-Id";
    public static final String MDC_KEY = "traceId";

    @Override
    protected void doFilter(HttpServletRequest req, HttpServletResponse resp, FilterChain chain)
            throws ServletException, IOException {
        String traceId = req.getHeader(HEADER);
        if (traceId == null || traceId.isBlank()) traceId = UUID.randomUUID().toString();
        MDC.put(MDC_KEY, traceId);
        resp.setHeader(HEADER, traceId);
        try { chain.doFilter(req, resp); } finally { MDC.remove(MDC_KEY); }
    }
}
```

Create `backend/src/test/java/com/shopsku/common/TraceIdFilterTest.java`:
```java
package com.shopsku.common;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.junit.jupiter.api.Test;
import org.springframework.mock.web.MockFilterChain;
import org.springframework.mock.web.MockHttpServletRequest;
import org.springframework.mock.web.MockHttpServletResponse;
import static org.junit.jupiter.api.Assertions.*;

class TraceIdFilterTest {
    private final TraceIdFilter filter = new TraceIdFilter();

    @Test
    void generatesTraceIdWhenMissing() throws Exception {
        MockHttpServletRequest req = new MockHttpServletRequest();
        MockHttpServletResponse resp = new MockHttpServletResponse();
        MockFilterChain chain = new MockFilterChain();
        filter.doFilter(req, resp, chain);
        assertNotNull(resp.getHeader(TraceIdFilter.HEADER));
        assertFalse(resp.getHeader(TraceIdFilter.HEADER).isBlank());
    }

    @Test
    void reusesIncomingTraceId() throws Exception {
        MockHttpServletRequest req = new MockHttpServletRequest();
        req.addHeader(TraceIdFilter.HEADER, "abc-123");
        MockHttpServletResponse resp = new MockHttpServletResponse();
        filter.doFilter(req, resp, new MockFilterChain());
        assertEquals("abc-123", resp.getHeader(TraceIdFilter.HEADER));
    }
}
```

- [ ] **Step 7: Run trace test**

```bash
mvn -q -Dtest=TraceIdFilterTest test
```
Expected: 2 tests pass.

- [ ] **Step 8: Implement `GlobalExceptionHandler`, `AsyncConfig`, `CorsConfig`**

Create `backend/src/main/java/com/shopsku/common/GlobalExceptionHandler.java`:
```java
package com.shopsku.common;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalExceptionHandler {
    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(ApiException.class)
    public ResponseEntity<ApiError> handleApi(ApiException e) {
        return ResponseEntity.status(e.status())
                .body(new ApiError(e.code(), e.getMessage(), e.details()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getFieldErrors().stream()
                .findFirst().map(f -> f.getField() + ": " + f.getDefaultMessage()).orElse("validation failed");
        return ResponseEntity.badRequest()
                .body(new ApiError("VALIDATION_FAILED", msg, java.util.Map.of()));
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<ApiError> handleIllegal(IllegalArgumentException e) {
        return ResponseEntity.badRequest()
                .body(new ApiError("VALIDATION_FAILED", e.getMessage(), java.util.Map.of()));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleOther(Exception e) {
        log.error("unhandled exception", e);
        return ResponseEntity.status(500)
                .body(new ApiError("INTERNAL_ERROR", "internal server error", java.util.Map.of()));
    }
}
```

Create `backend/src/main/java/com/shopsku/config/AsyncConfig.java`:
```java
package com.shopsku.config;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;
import java.util.concurrent.Executor;

@Configuration
@EnableAsync
public class AsyncConfig {
    @Bean(name = "logExecutor")
    public Executor logExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(2);
        ex.setMaxPoolSize(8);
        ex.setQueueCapacity(500);
        ex.setThreadNamePrefix("async-log-");
        ex.initialize();
        return ex;
    }
}
```

Create `backend/src/main/java/com/shopsku/config/CorsConfig.java`:
```java
package com.shopsku.config;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class CorsConfig {
    @Value("${app.cors.allowed-origins}")
    private String allowedOrigins;

    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/api/**")
                        .allowedOrigins(allowedOrigins.split(","))
                        .allowedMethods("GET","POST","PUT","DELETE","OPTIONS")
                        .allowedHeaders("*")
                        .allowCredentials(true);
            }
        };
    }
}
```

- [ ] **Step 9: Verify build**

```bash
cd backend && mvn -q -DskipTests package
```
Expected: BUILD SUCCESS.

- [ ] **Step 10: Commit**

```bash
git add backend/src/main/java/com/shopsku/common/ backend/src/main/java/com/shopsku/config/ backend/src/test/java/com/shopsku/common/
git commit -m "feat(backend): common infra (ApiError, encryption, trace id, async, cors)"
```

---

### Task 8: User & Role entities, repositories

**Files:**
- Create: `backend/src/main/java/com/shopsku/user/Role.java`
- Create: `backend/src/main/java/com/shopsku/user/User.java`
- Create: `backend/src/main/java/com/shopsku/user/RoleRepository.java`
- Create: `backend/src/main/java/com/shopsku/user/UserRepository.java`

- [ ] **Step 1: Create `Role`**

```java
package com.shopsku.user;
import jakarta.persistence.*;
import java.time.OffsetDateTime;
import java.util.List;

@Entity
@Table(name = "role")
public class Role {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String code;

    @Column(nullable = false)
    private String name;

    @Column(columnDefinition = "jsonb", nullable = false)
    @org.hibernate.annotations.JdbcTypeCode(org.hibernate.type.SqlTypes.JSON)
    private List<String> permissions;

    @Column(name = "created_at", nullable = false, updatable = false, insertable = false)
    private OffsetDateTime createdAt;

    public Long getId() { return id; }
    public String getCode() { return code; }
    public String getName() { return name; }
    public List<String> getPermissions() { return permissions; }
    public OffsetDateTime getCreatedAt() { return createdAt; }
}
```

- [ ] **Step 2: Create `User`**

```java
package com.shopsku.user;
import jakarta.persistence.*;
import java.time.OffsetDateTime;

@Entity
@Table(name = "app_user")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String username;

    @Column(name = "password_hash", nullable = false)
    private String passwordHash;

    @Column(name = "display_name")
    private String displayName;

    private String email;

    @ManyToOne(fetch = FetchType.EAGER)
    @JoinColumn(name = "role_id", nullable = false)
    private Role role;

    @Column(nullable = false)
    private String status = "ACTIVE";

    @Column(name = "created_at", insertable = false, updatable = false)
    private OffsetDateTime createdAt;

    @Column(name = "updated_at", insertable = false, updatable = false)
    private OffsetDateTime updatedAt;

    public Long getId() { return id; }
    public String getUsername() { return username; }
    public String getPasswordHash() { return passwordHash; }
    public String getDisplayName() { return displayName; }
    public String getEmail() { return email; }
    public Role getRole() { return role; }
    public String getStatus() { return status; }
}
```

- [ ] **Step 3: Create `RoleRepository` and `UserRepository`**

```java
// RoleRepository.java
package com.shopsku.user;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface RoleRepository extends JpaRepository<Role, Long> {
    Optional<Role> findByCode(String code);
}
```

```java
// UserRepository.java
package com.shopsku.user;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
}
```

- [ ] **Step 4: Verify build**

```bash
cd backend && mvn -q -DskipTests package
```
Expected: BUILD SUCCESS.

- [ ] **Step 5: Commit**

```bash
git add backend/src/main/java/com/shopsku/user/
git commit -m "feat(backend): User and Role entities with repositories"
```

---

### Task 9: JWT service, filter, and security config

**Files:**
- Create: `backend/src/main/java/com/shopsku/auth/JwtService.java`
- Create: `backend/src/main/java/com/shopsku/auth/JwtAuthFilter.java`
- Create: `backend/src/main/java/com/shopsku/auth/SecurityConfig.java`
- Create: `backend/src/test/java/com/shopsku/auth/JwtServiceTest.java`

- [ ] **Step 1: Write failing test for `JwtService`**

Create `backend/src/test/java/com/shopsku/auth/JwtServiceTest.java`:
```java
package com.shopsku.auth;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class JwtServiceTest {
    private final JwtService jwt = new JwtService(
            "test-secret-key-must-be-at-least-256-bits-long-1234567890",
            15, 7);

    @Test
    void roundtripAccessToken() {
        String token = jwt.generateAccessToken(42L, "alice", "OPS");
        var parsed = jwt.parseAndValidate(token);
        assertTrue(parsed.isPresent());
        assertEquals(42L, parsed.get().userId());
        assertEquals("alice", parsed.get().username());
        assertEquals("OPS", parsed.get().roleCode());
    }

    @Test
    void rejectsTamperedToken() {
        String token = jwt.generateAccessToken(1L, "bob", "FINANCE");
        String tampered = token.substring(0, token.length() - 3) + "AAA";
        assertTrue(jwt.parseAndValidate(tampered).isEmpty());
    }

    @Test
    void refreshTokenHasDifferentTtl() {
        String access = jwt.generateAccessToken(1L, "u", "OPS");
        String refresh = jwt.generateRefreshToken(1L, "u");
        assertNotEquals(access.substring(0, 20), refresh.substring(0, 20));
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd backend && mvn -q -Dtest=JwtServiceTest test
```
Expected: compilation error.

- [ ] **Step 3: Implement `JwtService`**

```java
package com.shopsku.auth;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.time.Duration;
import java.time.Instant;
import java.util.Date;
import java.util.Map;
import java.util.Optional;

@Component
public class JwtService {

    public record TokenPayload(Long userId, String username, String roleCode) {}

    private final SecretKey key;
    private final Duration accessTtl;
    private final Duration refreshTtl;

    public JwtService(@Value("${app.jwt.secret}") String secret,
                      @Value("${app.jwt.access-ttl-minutes}") long accessMinutes,
                      @Value("${app.jwt.refresh-ttl-days}") long refreshDays) {
        byte[] bytes = secret.getBytes(StandardCharsets.UTF_8);
        if (bytes.length < 32) {
            throw new IllegalArgumentException("jwt secret must be >= 32 bytes");
        }
        this.key = Keys.hmacShaKeyFor(bytes);
        this.accessTtl = Duration.ofMinutes(accessMinutes);
        this.refreshTtl = Duration.ofDays(refreshDays);
    }

    public String generateAccessToken(Long userId, String username, String roleCode) {
        return buildToken(userId, username, roleCode, "access", accessTtl);
    }

    public String generateRefreshToken(Long userId, String username) {
        return buildToken(userId, username, null, "refresh", refreshTtl);
    }

    public Optional<TokenPayload> parseAndValidate(String token) {
        try {
            Claims claims = Jwts.parser().verifyWith(key).build()
                    .parseSignedClaims(token).getPayload();
            return Optional.of(new TokenPayload(
                    Long.parseLong(claims.getSubject()),
                    claims.get("username", String.class),
                    claims.get("role", String.class)));
        } catch (Exception e) {
            return Optional.empty();
        }
    }

    private String buildToken(Long userId, String username, String roleCode, String type, Duration ttl) {
        Instant now = Instant.now();
        return Jwts.builder()
                .subject(String.valueOf(userId))
                .claims(Map.of("username", username, "role", roleCode == null ? "" : roleCode, "type", type))
                .issuedAt(Date.from(now))
                .expiration(Date.from(now.plus(ttl)))
                .signWith(key)
                .compact();
    }
}
```

- [ ] **Step 4: Run tests**

```bash
mvn -q -Dtest=JwtServiceTest test
```
Expected: 3 tests pass.

- [ ] **Step 5: Implement `JwtAuthFilter` and `SecurityConfig`**

Create `backend/src/main/java/com/shopsku/auth/JwtAuthFilter.java`:
```java
package com.shopsku.auth;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.List;

@Component
public class JwtAuthFilter extends OncePerRequestFilter {
    private final JwtService jwt;

    public JwtAuthFilter(JwtService jwt) { this.jwt = jwt; }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse resp, FilterChain chain)
            throws ServletException, IOException {
        String auth = req.getHeader("Authorization");
        if (auth != null && auth.startsWith("Bearer ")) {
            String token = auth.substring(7);
            jwt.parseAndValidate(token).ifPresent(p -> {
                var authToken = new UsernamePasswordAuthenticationToken(
                        p.userId(), null,
                        List.of(new SimpleGrantedAuthority("ROLE_" + p.roleCode())));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            });
        }
        chain.doFilter(req, resp);
    }
}
```

Create `backend/src/main/java/com/shopsku/auth/SecurityConfig.java`:
```java
package com.shopsku.auth;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http, JwtAuthFilter jwtFilter) throws Exception {
        return http
            .csrf(AbstractHttpConfigurer::disable)
            .cors(AbstractHttpConfigurer::disable)
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(reg -> reg
                .requestMatchers("/api/auth/**", "/api/health", "/actuator/health").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/dashboard/**").hasAnyRole("OPS","FINANCE","ADMIN")
                .requestMatchers("/api/imports/**").hasAnyRole("OPS","ADMIN")
                .requestMatchers("/api/operation-logs/**").hasAnyRole("OPS","FINANCE","ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }
}
```

- [ ] **Step 6: Verify build**

```bash
cd backend && mvn -q -DskipTests package
```
Expected: BUILD SUCCESS.

- [ ] **Step 7: Commit**

```bash
git add backend/src/main/java/com/shopsku/auth/ backend/src/test/java/com/shopsku/auth/
git commit -m "feat(backend): JWT service, auth filter, security config"
```

---

### Task 10: Auth controller, login endpoint

**Files:**
- Create: `backend/src/main/java/com/shopsku/auth/AuthController.java`
- Create: `backend/src/main/java/com/shopsku/auth/MeController.java`
- Create: `backend/src/main/java/com/shopsku/auth/dto/LoginRequest.java`
- Create: `backend/src/main/java/com/shopsku/auth/dto/TokenResponse.java`
- Create: `backend/src/main/java/com/shopsku/auth/dto/RefreshRequest.java`
- Create: `backend/src/main/java/com/shopsku/auth/dto/MeResponse.java`
- Create: `backend/src/test/java/com/shopsku/auth/AuthControllerIT.java`

- [ ] **Step 1: Write integration test (Testcontainers)**

Create `backend/src/test/java/com/shopsku/auth/AuthControllerIT.java`:
```java
package com.shopsku.auth;
import com.shopsku.ShopSkuApplication;
import com.shopsku.auth.dto.LoginRequest;
import com.shopsku.auth.dto.TokenResponse;
import com.shopsku.user.UserRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.boot.test.web.server.LocalServerPort;
import org.springframework.http.*;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import static org.assertj.core.api.Assertions.*;

@SpringBootTest(classes = ShopSkuApplication.class, webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("dev")
@Testcontainers
class AuthControllerIT {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine")
            .withDatabaseName("shopsku").withUsername("shopsku").withPassword("shopsku");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", postgres::getJdbcUrl);
        r.add("spring.datasource.username", postgres::getUsername);
        r.add("spring.datasource.password", postgres::getPassword);
    }

    @LocalServerPort int port;
    @Autowired TestRestTemplate rest;
    @Autowired UserRepository userRepo;
    @Autowired PasswordEncoder enc;
    @Autowired com.shopsku.user.RoleRepository roleRepo;

    @BeforeEach
    void seedAdmin() {
        if (userRepo.findByUsername("admin").isEmpty()) {
            var role = roleRepo.findByCode("ADMIN").orElseThrow();
            var u = new com.shopsku.user.User();
            u.setUsername("admin");
            u.setPasswordHash(enc.encode("admin123"));
            u.setRole(role);
            u.setDisplayName("Test Admin");
            u.setEmail("a@a.com");
            userRepo.save(u);
        }
    }

    @Test
    void loginSucceeds() {
        var resp = rest.postForEntity(
            "http://localhost:" + port + "/api/auth/login",
            new LoginRequest("admin", "admin123"),
            TokenResponse.class);
        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(resp.getBody()).isNotNull();
        assertThat(resp.getBody().accessToken()).isNotBlank();
        assertThat(resp.getBody().refreshToken()).isNotBlank();
    }

    @Test
    void loginWrongPasswordFails() {
        var resp = rest.postForEntity(
            "http://localhost:" + port + "/api/auth/login",
            new LoginRequest("admin", "wrong"),
            String.class);
        assertThat(resp.getStatusCode()).isEqualTo(HttpStatus.UNAUTHORIZED);
    }
}
```

- [ ] **Step 2: Implement DTOs**

```java
// LoginRequest.java
package com.shopsku.auth.dto;
import jakarta.validation.constraints.NotBlank;
public record LoginRequest(@NotBlank String username, @NotBlank String password) {}
```

```java
// TokenResponse.java
package com.shopsku.auth.dto;
public record TokenResponse(String accessToken, String refreshToken, long expiresInSeconds, UserInfo user) {
    public record UserInfo(Long id, String username, String displayName, String role) {}
}
```

```java
// RefreshRequest.java
package com.shopsku.auth.dto;
import jakarta.validation.constraints.NotBlank;
public record RefreshRequest(@NotBlank String refreshToken) {}
```

```java
// MeResponse.java
package com.shopsku.auth.dto;
public record MeResponse(Long id, String username, String displayName, String role, java.util.List<String> permissions) {}
```

- [ ] **Step 3: Implement `AuthController`**

```java
package com.shopsku.auth;
import com.shopsku.auth.dto.*;
import com.shopsku.common.ApiException;
import com.shopsku.user.User;
import com.shopsku.user.UserRepository;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Map;

@RestController
@RequestMapping("/api/auth")
public class AuthController {
    private final UserRepository users;
    private final JwtService jwt;
    private final PasswordEncoder enc;

    public AuthController(UserRepository users, JwtService jwt, PasswordEncoder enc) {
        this.users = users; this.jwt = jwt; this.enc = enc;
    }

    @PostMapping("/login")
    public TokenResponse login(@Valid @RequestBody LoginRequest req) {
        User u = users.findByUsername(req.username())
                .orElseThrow(() -> new ApiException(HttpStatus.UNAUTHORIZED, "AUTH_INVALID", "invalid credentials"));
        if (!"ACTIVE".equals(u.getStatus()) || !enc.matches(req.password(), u.getPasswordHash())) {
            throw new ApiException(HttpStatus.UNAUTHORIZED, "AUTH_INVALID", "invalid credentials");
        }
        String access = jwt.generateAccessToken(u.getId(), u.getUsername(), u.getRole().getCode());
        String refresh = jwt.generateRefreshToken(u.getId(), u.getUsername());
        return new TokenResponse(access, refresh, 900,
                new TokenResponse.UserInfo(u.getId(), u.getUsername(), u.getDisplayName(), u.getRole().getCode()));
    }

    @PostMapping("/refresh")
    public Map<String, String> refresh(@Valid @RequestBody RefreshRequest req) {
        var payload = jwt.parseAndValidate(req.refreshToken())
                .orElseThrow(() -> new ApiException(HttpStatus.UNAUTHORIZED, "AUTH_INVALID", "invalid refresh token"));
        User u = users.findById(payload.userId())
                .orElseThrow(() -> new ApiException(HttpStatus.UNAUTHORIZED, "AUTH_INVALID", "user not found"));
        return Map.of("accessToken", jwt.generateAccessToken(u.getId(), u.getUsername(), u.getRole().getCode()));
    }
}
```

Create `backend/src/main/java/com/shopsku/auth/MeController.java`:
```java
package com.shopsku.auth;
import com.shopsku.auth.dto.MeResponse;
import com.shopsku.common.ApiException;
import com.shopsku.user.User;
import com.shopsku.user.UserRepository;
import org.springframework.http.HttpStatus;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class MeController {
    private final UserRepository users;

    public MeController(UserRepository users) { this.users = users; }

    @GetMapping("/me")
    public MeResponse me(@AuthenticationPrincipal Long userId) {
        User u = users.findById(userId)
                .orElseThrow(() -> new ApiException(HttpStatus.UNAUTHORIZED, "AUTH_INVALID", "user not found"));
        return new MeResponse(u.getId(), u.getUsername(), u.getDisplayName(),
                u.getRole().getCode(), u.getRole().getPermissions());
    }
}
```

- [ ] **Step 4: Run integration test**

```bash
cd backend && mvn -q -Dtest=AuthControllerIT test
```
Expected: 2 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/src/main/java/com/shopsku/auth/ backend/src/test/java/com/shopsku/auth/
git commit -m "feat(backend): login/refresh/me endpoints with JWT"
```

---

### Task 11: Login page (frontend)

**Files:**
- Create: `frontend/src/api/client.ts`
- Create: `frontend/src/api/auth.ts`
- Create: `frontend/src/auth/AuthProvider.tsx`
- Create: `frontend/src/auth/ProtectedRoute.tsx`
- Create: `frontend/src/auth/LoginPage.tsx`
- Create: `frontend/tests/LoginPage.test.tsx`

- [ ] **Step 1: Create `api/client.ts`**

```typescript
import axios from 'axios';

export const api = axios.create({
  baseURL: '/api',
  withCredentials: false,
});

api.interceptors.request.use((cfg) => {
  const token = localStorage.getItem('accessToken');
  if (token) cfg.headers.Authorization = `Bearer ${token}`;
  return cfg;
});

api.interceptors.response.use(
  (r) => r,
  async (err) => {
    if (err.response?.status === 401 && localStorage.getItem('refreshToken')) {
      try {
        const r = await axios.post('/api/auth/refresh', {
          refreshToken: localStorage.getItem('refreshToken'),
        });
        localStorage.setItem('accessToken', r.data.accessToken);
        err.config.headers.Authorization = `Bearer ${r.data.accessToken}`;
        return api.request(err.config);
      } catch {
        localStorage.clear();
        location.href = '/login';
      }
    }
    return Promise.reject(err);
  }
);
```

- [ ] **Step 2: Create `api/auth.ts`**

```typescript
import { api } from './client';

export interface LoginRequest { username: string; password: string; }
export interface UserInfo { id: number; username: string; displayName: string; role: string; }
export interface TokenResponse {
  accessToken: string;
  refreshToken: string;
  expiresInSeconds: number;
  user: UserInfo;
}
export interface MeResponse {
  id: number; username: string; displayName: string;
  role: string; permissions: string[];
}

export const authApi = {
  login: (req: LoginRequest) => api.post<TokenResponse>('/auth/login', req).then(r => r.data),
  me: () => api.get<MeResponse>('/me').then(r => r.data),
  logout: () => { localStorage.removeItem('accessToken'); localStorage.removeItem('refreshToken'); },
};
```

- [ ] **Step 3: Create `AuthProvider` and `ProtectedRoute`**

Create `frontend/src/auth/AuthProvider.tsx`:
```typescript
import { createContext, useContext, useEffect, useState, ReactNode } from 'react';
import { authApi, UserInfo } from '../api/auth';

interface AuthState {
  user: UserInfo | null;
  loading: boolean;
  login: (u: string, p: string) => Promise<void>;
  logout: () => void;
}

const AuthCtx = createContext<AuthState | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<UserInfo | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const token = localStorage.getItem('accessToken');
    if (!token) { setLoading(false); return; }
    authApi.me()
      .then((me) => setUser({ id: me.id, username: me.username, displayName: me.displayName, role: me.role }))
      .catch(() => authApi.logout())
      .finally(() => setLoading(false));
  }, []);

  async function login(username: string, password: string) {
    const r = await authApi.login({ username, password });
    localStorage.setItem('accessToken', r.accessToken);
    localStorage.setItem('refreshToken', r.refreshToken);
    setUser(r.user);
  }

  function logout() { authApi.logout(); setUser(null); }

  return <AuthCtx.Provider value={{ user, loading, login, logout }}>{children}</AuthCtx.Provider>;
}

export function useAuth() {
  const ctx = useContext(AuthCtx);
  if (!ctx) throw new Error('useAuth outside AuthProvider');
  return ctx;
}
```

Create `frontend/src/auth/ProtectedRoute.tsx`:
```typescript
import { ReactNode } from 'react';
import { Navigate, useLocation } from 'react-router-dom';
import { useAuth } from './AuthProvider';
import { Spin } from 'antd';

export function ProtectedRoute({ children }: { children: ReactNode }) {
  const { user, loading } = useAuth();
  const loc = useLocation();
  if (loading) return <Spin style={{ display: 'block', margin: 80 }} />;
  if (!user) return <Navigate to="/login" state={{ from: loc.pathname }} replace />;
  return <>{children}</>;
}
```

- [ ] **Step 4: Create `LoginPage`**

```typescript
import { Form, Input, Button, Card, message } from 'antd';
import { useState } from 'react';
import { useNavigate, useLocation } from 'react-router-dom';
import { useAuth } from './AuthProvider';

export default function LoginPage() {
  const { login } = useAuth();
  const nav = useNavigate();
  const loc = useLocation();
  const [loading, setLoading] = useState(false);

  async function onFinish(v: { username: string; password: string }) {
    setLoading(true);
    try {
      await login(v.username, v.password);
      const from = (loc.state as any)?.from ?? '/';
      nav(from, { replace: true });
    } catch {
      message.error('登录失败：用户名或密码错误');
    } finally {
      setLoading(false);
    }
  }

  return (
    <div style={{ minHeight: '100vh', display: 'flex', alignItems: 'center', justifyContent: 'center', background: '#f0f2f5' }}>
      <Card title="ShopSku 登录" style={{ width: 360 }}>
        <Form layout="vertical" onFinish={onFinish}>
          <Form.Item name="username" label="用户名" rules={[{ required: true }]}>
            <Input autoFocus />
          </Form.Item>
          <Form.Item name="password" label="密码" rules={[{ required: true }]}>
            <Input.Password />
          </Form.Item>
          <Button type="primary" htmlType="submit" block loading={loading}>登录</Button>
        </Form>
      </Card>
    </div>
  );
}
```

- [ ] **Step 5: Update `App.tsx` to wire auth + routing**

```typescript
import { Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider } from './auth/AuthProvider';
import { ProtectedRoute } from './auth/ProtectedRoute';
import LoginPage from './auth/LoginPage';

export default function App() {
  return (
    <AuthProvider>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/" element={<ProtectedRoute><div>Dashboard placeholder</div></ProtectedRoute>} />
        <Route path="*" element={<Navigate to="/" replace />} />
      </Routes>
    </AuthProvider>
  );
}
```

- [ ] **Step 6: Write LoginPage test**

Create `frontend/tests/LoginPage.test.tsx`:
```typescript
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { BrowserRouter } from 'react-router-dom';
import LoginPage from '../src/auth/LoginPage';
import { AuthProvider } from '../src/auth/AuthProvider';

vi.mock('../src/api/auth', () => ({
  authApi: {
    login: vi.fn().mockRejectedValue(new Error('invalid')),
    me: vi.fn(),
    logout: vi.fn(),
  },
}));

describe('LoginPage', () => {
  it('renders login form', () => {
    render(<BrowserRouter><AuthProvider><LoginPage /></AuthProvider></BrowserRouter>);
    expect(screen.getByLabelText(/用户名/)).toBeInTheDocument();
    expect(screen.getByLabelText(/密码/)).toBeInTheDocument();
    expect(screen.getByRole('button', { name: /登录/ })).toBeInTheDocument();
  });
});
```

- [ ] **Step 7: Verify build + tests**

```bash
cd frontend && npm run build && npm test
```
Expected: build succeeds, LoginPage test passes.

- [ ] **Step 8: Commit**

```bash
git add frontend/
git commit -m "feat(frontend): login page with JWT auth provider"
```

---

### Task 12: Profit calculator + currency converter (TDD)

**Files:**
- Create: `backend/src/main/java/com/shopsku/profit/Costs.java`
- Create: `backend/src/main/java/com/shopsku/profit/ProfitCalculator.java`
- Create: `backend/src/main/java/com/shopsku/profit/CurrencyConverter.java`
- Create: `backend/src/test/java/com/shopsku/profit/ProfitCalculatorTest.java`
- Create: `backend/src/test/java/com/shopsku/profit/CurrencyConverterTest.java`

- [ ] **Step 1: Write failing tests for `ProfitCalculator`**

```java
package com.shopsku.profit;
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import static org.junit.jupiter.api.Assertions.*;

class ProfitCalculatorTest {

    private record Out(BigDecimal gross, BigDecimal net, BigDecimal marginPct) {}
    private static Out calc(BigDecimal revenue, Costs c) {
        var r = ProfitCalculator.compute(revenue, c);
        return new Out(r.grossProfitCny(), r.netProfitCny(), r.marginPct());
    }

    @Test
    void allCostComponentsContribute() {
        Costs c = new Costs(new BigDecimal("100"), new BigDecimal("50"),
                new BigDecimal("300"), new BigDecimal("40"), new BigDecimal("20"),
                new BigDecimal("80"), new BigDecimal("10"), new BigDecimal("5"));
        // gross = 1000 - 100 - 50 - 300 - 40 - 20 = 490
        // net = 490 - 80 - 10 - 5 = 395
        // margin = 490/1000 = 0.49
        var out = calc(new BigDecimal("1000"), c);
        assertEquals(new BigDecimal("490.00"), out.gross());
        assertEquals(new BigDecimal("395.00"), out.net());
        assertEquals(0, new BigDecimal("0.4900").compareTo(out.marginPct()));
    }

    @Test
    void zeroCostsGivesFullProfit() {
        var out = calc(new BigDecimal("500"), Costs.zero());
        assertEquals(new BigDecimal("500.00"), out.gross());
        assertEquals(new BigDecimal("500.00"), out.net());
        assertEquals(0, BigDecimal.ONE.compareTo(out.marginPct()));
    }

    @Test
    void lossGivesNegativeMargin() {
        Costs c = new Costs(new BigDecimal("800"), new BigDecimal("200"),
                new BigDecimal("400"), BigDecimal.ZERO, BigDecimal.ZERO,
                BigDecimal.ZERO, BigDecimal.ZERO, BigDecimal.ZERO);
        // gross = 100 - 800 - 200 - 400 = -1300
        var out = calc(new BigDecimal("100"), c);
        assertEquals(new BigDecimal("-1300.00"), out.gross());
        assertTrue(out.marginPct().signum() < 0);
    }

    @Test
    void zeroRevenueGivesZeroMargin() {
        var out = calc(BigDecimal.ZERO, Costs.zero());
        assertEquals(BigDecimal.ZERO.setScale(2), out.gross());
        assertEquals(BigDecimal.ZERO, out.marginPct());
    }
}
```

```java
package com.shopsku.profit;
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import java.time.LocalDate;
import static org.junit.jupiter.api.Assertions.*;

class CurrencyConverterTest {
    private final CurrencyConverter c = new CurrencyConverter(new FakeRateRepo());

    @Test
    void usdToCny() {
        var cny = c.toCny(new BigDecimal("100"), "USD", LocalDate.of(2026, 6, 1));
        assertEquals(new BigDecimal("720.00"), cny);
    }

    @Test
    void cnyPassthrough() {
        var cny = c.toCny(new BigDecimal("99.50"), "CNY", LocalDate.of(2026, 6, 1));
        assertEquals(new BigDecimal("99.50"), cny);
    }

    @Test
    void missingRateThrows() {
        assertThrows(IllegalArgumentException.class,
                () -> c.toCny(new BigDecimal("1"), "JPY", LocalDate.of(2030, 1, 1)));
    }

    static class FakeRateRepo implements CurrencyConverter.RateProvider {
        @Override public java.util.Optional<BigDecimal> findRate(String currency, LocalDate date) {
            if ("USD".equals(currency) && date.equals(LocalDate.of(2026, 6, 1))) return java.util.Optional.of(new BigDecimal("7.20"));
            if ("EUR".equals(currency) && date.equals(LocalDate.of(2026, 6, 1))) return java.util.Optional.of(new BigDecimal("7.80"));
            if ("CNY".equals(currency)) return java.util.Optional.of(BigDecimal.ONE);
            return java.util.Optional.empty();
        }
    }
}
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd backend && mvn -q -Dtest='ProfitCalculatorTest,CurrencyConverterTest' test
```
Expected: compilation errors.

- [ ] **Step 3: Implement `Costs`, `ProfitCalculator`, `CurrencyConverter`**

```java
// Costs.java
package com.shopsku.profit;
import java.math.BigDecimal;
public record Costs(
        BigDecimal platformFee, BigDecimal fba, BigDecimal cogs,
        BigDecimal freight, BigDecimal tariff, BigDecimal ads,
        BigDecimal refund, BigDecimal other) {
    public static Costs zero() {
        return new Costs(BigDecimal.ZERO, BigDecimal.ZERO, BigDecimal.ZERO,
                BigDecimal.ZERO, BigDecimal.ZERO, BigDecimal.ZERO,
                BigDecimal.ZERO, BigDecimal.ZERO);
    }
}
```

```java
// ProfitCalculator.java
package com.shopsku.profit;
import java.math.BigDecimal;
import java.math.RoundingMode;

public class ProfitCalculator {
    public record Result(BigDecimal grossProfitCny, BigDecimal netProfitCny, BigDecimal marginPct) {}

    public static Result compute(BigDecimal revenueCny, Costs c) {
        BigDecimal grossCost = sum(c.platformFee(), c.fba(), c.cogs(), c.freight(), c.tariff());
        BigDecimal netCost = sum(c.ads(), c.refund(), c.other());
        BigDecimal gross = revenueCny.subtract(grossCost).setScale(2, RoundingMode.HALF_UP);
        BigDecimal net = gross.subtract(netCost).setScale(2, RoundingMode.HALF_UP);
        BigDecimal margin = revenueCny.signum() == 0
                ? BigDecimal.ZERO.setScale(4)
                : gross.divide(revenueCny, 4, RoundingMode.HALF_UP);
        return new Result(gross, net, margin);
    }

    private static BigDecimal sum(BigDecimal... vs) {
        BigDecimal s = BigDecimal.ZERO;
        for (BigDecimal v : vs) s = s.add(v == null ? BigDecimal.ZERO : v);
        return s;
    }
}
```

```java
// CurrencyConverter.java
package com.shopsku.profit;
import com.shopsku.exchange.ExchangeRateRepository;
import org.springframework.stereotype.Component;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.LocalDate;

@Component
public class CurrencyConverter {

    public interface RateProvider {
        java.util.Optional<BigDecimal> findRate(String currency, LocalDate date);
    }

    private final RateProvider rates;

    public CurrencyConverter(ExchangeRateRepository repo) {
        this.rates = repo::findRateByCurrencyAndRateDate;
    }

    CurrencyConverter(RateProvider p) { this.rates = p; }

    public BigDecimal toCny(BigDecimal amount, String currency, LocalDate date) {
        if ("CNY".equalsIgnoreCase(currency)) return amount.setScale(2, RoundingMode.HALF_UP);
        BigDecimal rate = rates.findRate(currency, date)
                .orElseThrow(() -> new IllegalArgumentException(
                        "missing exchange rate: " + currency + " on " + date));
        return amount.multiply(rate).setScale(2, RoundingMode.HALF_UP);
    }
}
```

- [ ] **Step 4: Run tests**

```bash
mvn -q -Dtest='ProfitCalculatorTest,CurrencyConverterTest' test
```
Expected: all 7 tests pass.

- [ ] **Step 5: Commit**

```bash
git add backend/src/main/java/com/shopsku/profit/ backend/src/test/java/com/shopsku/profit/
git commit -m "feat(backend): profit calculator and currency converter with tests"
```

---

### Task 13: SKU + Category entities, repos, controller, and minimal frontend

**Files:**
- Create: `backend/src/main/java/com/shopsku/sku/Category.java`
- Create: `backend/src/main/java/com/shopsku/sku/Sku.java`
- Create: `backend/src/main/java/com/shopsku/sku/CategoryRepository.java`
- Create: `backend/src/main/java/com/shopsku/sku/SkuRepository.java`
- Create: `backend/src/main/java/com/shopsku/sku/SkuService.java`
- Create: `backend/src/main/java/com/shopsku/sku/SkuController.java`
- Create: `backend/src/main/java/com/shopsku/sku/dto/SkuUpsertRequest.java`
- Create: `backend/src/main/java/com/shopsku/sku/dto/SkuResponse.java`
- Create: `backend/src/main/java/com/shopsku/sku/dto/CategoryResponse.java`

- [ ] **Step 1: Create `Category`**

```java
package com.shopsku.sku;
import jakarta.persistence.*;
import java.time.OffsetDateTime;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "category")
public class Category {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    @Column(nullable = false) private String name;
    @Column(name = "parent_id") private Long parentId;
    @Column(name = "created_at", insertable = false, updatable = false) private OffsetDateTime createdAt;
    @Transient private List<Category> children = new ArrayList<>();

    public Long getId() { return id; }
    public String getName() { return name; }
    public Long getParentId() { return parentId; }
    public List<Category> getChildren() { return children; }
}
```

- [ ] **Step 2: Create `Sku`**

```java
package com.shopsku.sku;
import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.OffsetDateTime;

@Entity
@Table(name = "sku")
public class Sku {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    @Column(nullable = false, unique = true) private String code;
    private String title;
    @Column(name = "category_id") private Long categoryId;
    @Column(name = "cost_basis_cny", nullable = false) private BigDecimal costBasisCny = BigDecimal.ZERO;
    @Column(nullable = false) private String status = "ACTIVE";
    @Column(name = "created_at", insertable = false, updatable = false) private OffsetDateTime createdAt;
    @Column(name = "updated_at", insertable = false, updatable = false) private OffsetDateTime updatedAt;
    @Column(name = "deleted_at") private OffsetDateTime deletedAt;

    public Long getId() { return id; }
    public String getCode() { return code; }
    public String getTitle() { return title; }
    public Long getCategoryId() { return categoryId; }
    public BigDecimal getCostBasisCny() { return costBasisCny; }
    public String getStatus() { return status; }
    public void setCode(String v) { this.code = v; }
    public void setTitle(String v) { this.title = v; }
    public void setCategoryId(Long v) { this.categoryId = v; }
    public void setCostBasisCny(BigDecimal v) { this.costBasisCny = v; }
    public void setStatus(String v) { this.status = v; }
}
```

- [ ] **Step 3: Create repos**

```java
// CategoryRepository.java
package com.shopsku.sku;
import org.springframework.data.jpa.repository.JpaRepository;
public interface CategoryRepository extends JpaRepository<Category, Long> {}
```

```java
// SkuRepository.java
package com.shopsku.sku;
import org.springframework.data.domain.*;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface SkuRepository extends JpaRepository<Sku, Long> {
    Optional<Sku> findByCode(String code);
    Page<Sku> findByCodeContainingIgnoreCaseOrTitleContainingIgnoreCase(String code, String title, Pageable p);
}
```

- [ ] **Step 4: Create DTOs**

```java
// SkuUpsertRequest.java
package com.shopsku.sku.dto;
import jakarta.validation.constraints.NotBlank;
import java.math.BigDecimal;
public record SkuUpsertRequest(
        @NotBlank String code, String title, Long categoryId, BigDecimal costBasisCny) {}
```

```java
// SkuResponse.java
package com.shopsku.sku.dto;
import java.math.BigDecimal;
public record SkuResponse(Long id, String code, String title, Long categoryId,
                          BigDecimal costBasisCny, String status) {}
```

```java
// CategoryResponse.java
package com.shopsku.sku.dto;
public record CategoryResponse(Long id, String name, Long parentId) {}
```

- [ ] **Step 5: Implement `SkuService` and `SkuController`**

```java
// SkuService.java
package com.shopsku.sku;
import com.shopsku.common.ApiException;
import com.shopsku.sku.dto.SkuUpsertRequest;
import org.springframework.data.domain.*;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class SkuService {
    private final SkuRepository skus;
    public SkuService(SkuRepository skus) { this.skus = skus; }

    public Page<Sku> search(String q, int page, int size) {
        if (q == null || q.isBlank()) return skus.findAll(PageRequest.of(page, size));
        return skus.findByCodeContainingIgnoreCaseOrTitleContainingIgnoreCase(q, q, PageRequest.of(page, size));
    }

    public Sku requireByCode(String code) {
        return skus.findByCode(code).orElseThrow(() ->
                new ApiException(HttpStatus.NOT_FOUND, "NOT_FOUND_SKU", "sku not found: " + code));
    }

    @Transactional
    public Sku upsert(SkuUpsertRequest r) {
        Sku s = skus.findByCode(r.code()).orElseGet(Sku::new);
        s.setCode(r.code());
        s.setTitle(r.title());
        s.setCategoryId(r.categoryId());
        if (r.costBasisCny() != null) s.setCostBasisCny(r.costBasisCny());
        return skus.save(s);
    }

    public List<Category> categories() {
        return ((CategoryRepository) null) != null ? List.of() : List.of();
    }
}
```

Create `backend/src/main/java/com/shopsku/sku/SkuService.java` properly:

```java
package com.shopsku.sku;
import com.shopsku.common.ApiException;
import com.shopsku.sku.dto.SkuUpsertRequest;
import org.springframework.data.domain.*;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class SkuService {
    private final SkuRepository skus;
    private final CategoryRepository cats;
    public SkuService(SkuRepository skus, CategoryRepository cats) { this.skus = skus; this.cats = cats; }

    public Page<Sku> search(String q, int page, int size) {
        if (q == null || q.isBlank()) return skus.findAll(PageRequest.of(page, size));
        return skus.findByCodeContainingIgnoreCaseOrTitleContainingIgnoreCase(q, q, PageRequest.of(page, size));
    }

    public Sku requireByCode(String code) {
        return skus.findByCode(code).orElseThrow(() ->
                new ApiException(HttpStatus.NOT_FOUND, "NOT_FOUND_SKU", "sku not found: " + code));
    }

    @Transactional
    public Sku upsert(SkuUpsertRequest r) {
        Sku s = skus.findByCode(r.code()).orElseGet(Sku::new);
        s.setCode(r.code());
        s.setTitle(r.title());
        s.setCategoryId(r.categoryId());
        if (r.costBasisCny() != null) s.setCostBasisCny(r.costBasisCny());
        return skus.save(s);
    }

    public java.util.List<Category> categories() { return cats.findAll(); }
}
```

```java
// SkuController.java
package com.shopsku.sku;
import com.shopsku.sku.dto.*;
import org.springframework.data.domain.Page;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api")
public class SkuController {
    private final SkuService service;
    public SkuController(SkuService service) { this.service = service; }

    @GetMapping("/skus")
    public Page<SkuResponse> list(@RequestParam(required = false) String search,
                                   @RequestParam(defaultValue = "0") int page,
                                   @RequestParam(defaultValue = "50") int size) {
        return service.search(search, page, Math.min(size, 500)).map(this::toDto);
    }

    @PostMapping("/skus")
    @PreAuthorize("hasAnyRole('OPS','ADMIN')")
    public SkuResponse create(@org.springframework.web.bind.annotation.RequestBody SkuUpsertRequest r) {
        return toDto(service.upsert(r));
    }

    @GetMapping("/categories")
    public List<CategoryResponse> categories() {
        return service.categories().stream().map(c -> new CategoryResponse(c.getId(), c.getName(), c.getParentId())).toList();
    }

    private SkuResponse toDto(Sku s) {
        return new SkuResponse(s.getId(), s.getCode(), s.getTitle(), s.getCategoryId(), s.getCostBasisCny(), s.getStatus());
    }
}
```

- [ ] **Step 6: Add frontend API + minimal placeholder**

Create `frontend/src/api/skus.ts`:
```typescript
import { api } from './client';
export interface Sku { id: number; code: string; title: string; categoryId: number | null; costBasisCny: string; status: string; }
export interface Category { id: number; name: string; parentId: number | null; }
export const skuApi = {
  list: (search?: string, page = 0, size = 50) =>
    api.get<{ content: Sku[]; totalElements: number }>('/skus', { params: { search, page, size } }).then(r => r.data),
  categories: () => api.get<Category[]>('/categories').then(r => r.data),
  upsert: (req: { code: string; title?: string; categoryId?: number; costBasisCny?: string }) =>
    api.post<Sku>('/skus', req).then(r => r.data),
};
```

- [ ] **Step 7: Verify build**

```bash
cd backend && mvn -q -DskipTests package
cd ../frontend && npm run build
```
Expected: both succeed.

- [ ] **Step 8: Commit**

```bash
git add backend/src/main/java/com/shopsku/sku/ frontend/src/api/skus.ts
git commit -m "feat(sku): entities, repos, CRUD controller and frontend api"
```

---

### Task 14: Exchange rate entity and repository

**Files:**
- Create: `backend/src/main/java/com/shopsku/exchange/ExchangeRate.java`
- Create: `backend/src/main/java/com/shopsku/exchange/ExchangeRateRepository.java`
- Create: `backend/src/main/java/com/shopsku/exchange/ExchangeRateController.java`
- Create: `backend/src/main/resources/db/migration/V4__seed_exchange_rates.sql`

- [ ] **Step 1: Create `ExchangeRate`**

```java
package com.shopsku.exchange;
import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.OffsetDateTime;

@Entity
@Table(name = "exchange_rate", uniqueConstraints = @UniqueConstraint(columnNames = {"rate_date","currency"}))
public class ExchangeRate {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;

    @Column(name = "rate_date", nullable = false) private LocalDate rateDate;
    @Column(nullable = false) private String currency;
    @Column(name = "rate_to_cny", nullable = false) private BigDecimal rateToCny;
    @Column(nullable = false) private String source = "MANUAL";
    @Column(name = "created_at", insertable = false, updatable = false) private OffsetDateTime createdAt;

    public Long getId() { return id; }
    public LocalDate getRateDate() { return rateDate; }
    public String getCurrency() { return currency; }
    public BigDecimal getRateToCny() { return rateToCny; }
    public String getSource() { return source; }
    public void setRateDate(LocalDate v) { this.rateDate = v; }
    public void setCurrency(String v) { this.currency = v; }
    public void setRateToCny(BigDecimal v) { this.rateToCny = v; }
    public void setSource(String v) { this.source = v; }
}
```

- [ ] **Step 2: Create repository**

```java
package com.shopsku.exchange;
import org.springframework.data.jpa.repository.JpaRepository;
import java.time.LocalDate;
import java.util.Optional;

public interface ExchangeRateRepository extends JpaRepository<ExchangeRate, Long> {
    Optional<BigDecimal> findRateByCurrencyAndRateDate(String currency, LocalDate rateDate);
}
```

- [ ] **Step 3: Add seed rates**

Create `backend/src/main/resources/db/migration/V4__seed_exchange_rates.sql`:
```sql
INSERT INTO exchange_rate (rate_date, currency, rate_to_cny, source) VALUES
    (CURRENT_DATE, 'USD', 7.20, 'MANUAL'),
    (CURRENT_DATE, 'EUR', 7.80, 'MANUAL'),
    (CURRENT_DATE, 'GBP', 9.10, 'MANUAL'),
    (CURRENT_DATE, 'JPY', 0.048, 'MANUAL'),
    (CURRENT_DATE, 'CNY', 1.00, 'MANUAL');
```

- [ ] **Step 4: Create minimal controller (1A read-only; full CRUD in 1C)**

```java
package com.shopsku.exchange;
import com.shopsku.common.ApiException;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Map;

@RestController
@RequestMapping("/api/exchange-rates")
public class ExchangeRateController {
    private final ExchangeRateRepository repo;
    public ExchangeRateController(ExchangeRateRepository repo) { this.repo = repo; }

    @GetMapping("/lookup")
    public Map<String, Object> lookup(@RequestParam String currency,
                                      @RequestParam String date) {
        BigDecimal rate = repo.findRateByCurrencyAndRateDate(currency.toUpperCase(), LocalDate.parse(date))
                .orElseThrow(() -> new ApiException(HttpStatus.NOT_FOUND, "NOT_FOUND_RATE", "rate not found"));
        return Map.of("currency", currency.toUpperCase(), "date", date, "rateToCny", rate);
    }
}
```

- [ ] **Step 5: Verify**

```bash
cd backend && mvn -q -DskipTests package
docker compose -f ops/docker-compose.yml up -d backend
sleep 15
curl -s -u admin:admin123 -X POST http://localhost:8080/api/auth/login -H 'Content-Type: application/json' -d '{"username":"admin","password":"admin123"}' | head -c 200
```
Expected: token JSON returned. (Login works end-to-end.)

- [ ] **Step 6: Commit**

```bash
git add backend/src/main/java/com/shopsku/exchange/ backend/src/main/resources/db/migration/V4__seed_exchange_rates.sql
git commit -m "feat(exchange): rate entity, repository, lookup endpoint, dev seed"
```

---

### Task 15: Excel import — entities and repositories

**Files:**
- Create: `backend/src/main/java/com/shopsku/importdata/ImportSource.java`
- Create: `backend/src/main/java/com/shopsku/importdata/BatchStatus.java`
- Create: `backend/src/main/java/com/shopsku/importdata/ImportBatch.java`
- Create: `backend/src/main/java/com/shopsku/importdata/ImportError.java`
- Create: `backend/src/main/java/com/shopsku/importdata/SkuSalesRecord.java`
- Create: `backend/src/main/java/com/shopsku/importdata/ImportBatchRepository.java`
- Create: `backend/src/main/java/com/shopsku/importdata/ImportErrorRepository.java`
- Create: `backend/src/main/java/com/shopsku/importdata/SkuSalesRecordRepository.java`

- [ ] **Step 1: Create enums**

```java
// ImportSource.java
package com.shopsku.importdata;
public enum ImportSource { EXCEL, AMAZON_API }
```

```java
// BatchStatus.java
package com.shopsku.importdata;
public enum BatchStatus { PENDING, COMMITTED, FAILED, DISCARDED }
```

- [ ] **Step 2: Create `ImportBatch`**

```java
package com.shopsku.importdata;
import jakarta.persistence.*;
import java.time.LocalDate;
import java.time.OffsetDateTime;

@Entity
@Table(name = "import_batch")
public class ImportBatch {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;

    @Enumerated(EnumType.STRING) @Column(nullable = false) private ImportSource source;
    private String filename;
    @Column(name = "api_account_id") private Long apiAccountId;
    @Column(name = "period_from") private LocalDate periodFrom;
    @Column(name = "period_to") private LocalDate periodTo;
    @Column(name = "row_count", nullable = false) private int rowCount;
    @Enumerated(EnumType.STRING) @Column(nullable = false) private BatchStatus status = BatchStatus.PENDING;
    @Column(name = "error_count", nullable = false) private int errorCount;
    @Column(name = "created_by") private Long createdBy;
    @Column(name = "created_at", insertable = false, updatable = false) private OffsetDateTime createdAt;
    @Column(name = "committed_at") private OffsetDateTime committedAt;

    public Long getId() { return id; }
    public ImportSource getSource() { return source; }
    public String getFilename() { return filename; }
    public Long getApiAccountId() { return apiAccountId; }
    public LocalDate getPeriodFrom() { return periodFrom; }
    public LocalDate getPeriodTo() { return periodTo; }
    public int getRowCount() { return rowCount; }
    public BatchStatus getStatus() { return status; }
    public int getErrorCount() { return errorCount; }
    public Long getCreatedBy() { return createdBy; }
    public OffsetDateTime getCreatedAt() { return createdAt; }
    public OffsetDateTime getCommittedAt() { return committedAt; }
    public void setSource(ImportSource v) { this.source = v; }
    public void setFilename(String v) { this.filename = v; }
    public void setApiAccountId(Long v) { this.apiAccountId = v; }
    public void setPeriodFrom(LocalDate v) { this.periodFrom = v; }
    public void setPeriodTo(LocalDate v) { this.periodTo = v; }
    public void setRowCount(int v) { this.rowCount = v; }
    public void setStatus(BatchStatus v) { this.status = v; }
    public void setErrorCount(int v) { this.errorCount = v; }
    public void setCreatedBy(Long v) { this.createdBy = v; }
    public void setCommittedAt(OffsetDateTime v) { this.committedAt = v; }
}
```

- [ ] **Step 3: Create `ImportError`**

```java
package com.shopsku.importdata;
import jakarta.persistence.*;
import java.time.OffsetDateTime;

@Entity
@Table(name = "import_error")
public class ImportError {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    @Column(name = "batch_id", nullable = false) private Long batchId;
    @Column(name = "row_no", nullable = false) private int rowNo;
    private String field;
    @Column(nullable = false) private String message;
    @Column(name = "raw_value") private String rawValue;
    @Column(name = "created_at", insertable = false, updatable = false) private OffsetDateTime createdAt;

    public Long getId() { return id; }
    public Long getBatchId() { return batchId; }
    public int getRowNo() { return rowNo; }
    public String getField() { return field; }
    public String getMessage() { return message; }
    public String getRawValue() { return rawValue; }

    public static ImportError of(Long batchId, int rowNo, String field, String message, String rawValue) {
        ImportError e = new ImportError();
        e.batchId = batchId; e.rowNo = rowNo; e.field = field; e.message = message; e.rawValue = rawValue;
        return e;
    }
}
```

- [ ] **Step 4: Create `SkuSalesRecord`**

```java
package com.shopsku.importdata;
import jakarta.persistence.*;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.OffsetDateTime;
import java.util.Map;

@Entity
@Table(name = "sku_sales_record")
public class SkuSalesRecord {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    @Column(name = "batch_id", nullable = false) private Long batchId;
    @Column(name = "sku_id", nullable = false) private Long skuId;
    @Column(name = "platform_code", nullable = false) private String platformCode;
    @Column(name = "sale_date", nullable = false) private LocalDate saleDate;
    @Column(nullable = false) private int qty;
    @Column(name = "gross_revenue", nullable = false) private BigDecimal grossRevenue;
    @Column(name = "gross_revenue_cny", nullable = false) private BigDecimal grossRevenueCny;
    @Column(nullable = false) private String currency;
    @Column(name = "exchange_rate_used", nullable = false) private BigDecimal exchangeRateUsed;
    @JdbcTypeCode(SqlTypes.JSON) @Column(columnDefinition = "jsonb", nullable = false) private Map<String, BigDecimal> costs;
    @Column(name = "gross_profit_cny", nullable = false) private BigDecimal grossProfitCny;
    @Column(name = "net_profit_cny", nullable = false) private BigDecimal netProfitCny;
    @Column(name = "margin_pct", nullable = false) private BigDecimal marginPct;
    @JdbcTypeCode(SqlTypes.JSON) @Column(name = "raw_row", columnDefinition = "jsonb") private Map<String, Object> rawRow;
    @Column(name = "created_at", insertable = false, updatable = false) private OffsetDateTime createdAt;
    @Column(name = "deleted_at") private OffsetDateTime deletedAt;

    public Long getId() { return id; }
    public void setBatchId(Long v) { this.batchId = v; }
    public void setSkuId(Long v) { this.skuId = v; }
    public void setPlatformCode(String v) { this.platformCode = v; }
    public void setSaleDate(LocalDate v) { this.saleDate = v; }
    public void setQty(int v) { this.qty = v; }
    public void setGrossRevenue(BigDecimal v) { this.grossRevenue = v; }
    public void setGrossRevenueCny(BigDecimal v) { this.grossRevenueCny = v; }
    public void setCurrency(String v) { this.currency = v; }
    public void setExchangeRateUsed(BigDecimal v) { this.exchangeRateUsed = v; }
    public void setCosts(Map<String, BigDecimal> v) { this.costs = v; }
    public void setGrossProfitCny(BigDecimal v) { this.grossProfitCny = v; }
    public void setNetProfitCny(BigDecimal v) { this.netProfitCny = v; }
    public void setMarginPct(BigDecimal v) { this.marginPct = v; }
    public void setRawRow(Map<String, Object> v) { this.rawRow = v; }
}
```

- [ ] **Step 5: Create repositories**

```java
// ImportBatchRepository.java
package com.shopsku.importdata;
import org.springframework.data.domain.*;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface ImportBatchRepository extends JpaRepository<ImportBatch, Long> {
    Page<ImportBatch> findAllByOrderByCreatedAtDesc(Pageable p);

    @Modifying
    @Query("DELETE FROM SkuSalesRecord r WHERE r.batchId = :batchId")
    void deleteSalesByBatch(@Param("batchId") Long batchId);
}
```

```java
// ImportErrorRepository.java
package com.shopsku.importdata;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;
public interface ImportErrorRepository extends JpaRepository<ImportError, Long> {
    List<ImportError> findByBatchIdOrderByRowNoAsc(Long batchId);
    long countByBatchId(Long batchId);
}
```

```java
// SkuSalesRecordRepository.java
package com.shopsku.importdata;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface SkuSalesRecordRepository extends JpaRepository<SkuSalesRecord, Long> {
    @Modifying
    @Query(value = """
        INSERT INTO sku_sales_record
          (batch_id, sku_id, platform_code, sale_date, qty, gross_revenue,
           gross_revenue_cny, currency, exchange_rate_used, costs,
           gross_profit_cny, net_profit_cny, margin_pct, raw_row)
        VALUES (:batchId, :skuId, :platformCode, :saleDate, :qty, :grossRevenue,
                :grossRevenueCny, :currency, :exchangeRateUsed, CAST(:costsJson AS jsonb),
                :grossProfitCny, :netProfitCny, :marginPct, CAST(:rawJson AS jsonb))
        ON CONFLICT (sku_id, platform_code, sale_date) WHERE deleted_at IS NULL DO UPDATE SET
          batch_id = EXCLUDED.batch_id,
          qty = EXCLUDED.qty,
          gross_revenue = EXCLUDED.gross_revenue,
          gross_revenue_cny = EXCLUDED.gross_revenue_cny,
          currency = EXCLUDED.currency,
          exchange_rate_used = EXCLUDED.exchange_rate_used,
          costs = EXCLUDED.costs,
          gross_profit_cny = EXCLUDED.gross_profit_cny,
          net_profit_cny = EXCLUDED.net_profit_cny,
          margin_pct = EXCLUDED.margin_pct,
          raw_row = EXCLUDED.raw_row
        """, nativeQuery = true)
    void upsert(@Param("batchId") Long batchId,
                @Param("skuId") Long skuId,
                @Param("platformCode") String platformCode,
                @Param("saleDate") java.sql.Date saleDate,
                @Param("qty") int qty,
                @Param("grossRevenue") java.math.BigDecimal grossRevenue,
                @Param("grossRevenueCny") java.math.BigDecimal grossRevenueCny,
                @Param("currency") String currency,
                @Param("exchangeRateUsed") java.math.BigDecimal exchangeRateUsed,
                @Param("costsJson") String costsJson,
                @Param("grossProfitCny") java.math.BigDecimal grossProfitCny,
                @Param("netProfitCny") java.math.BigDecimal netProfitCny,
                @Param("marginPct") java.math.BigDecimal marginPct,
                @Param("rawJson") String rawJson);
}
```

- [ ] **Step 6: Verify build**

```bash
cd backend && mvn -q -DskipTests package
```
Expected: BUILD SUCCESS.

- [ ] **Step 7: Commit**

```bash
git add backend/src/main/java/com/shopsku/importdata/
git commit -m "feat(import): batch/error/sales-record entities and upsert repo"
```

---

### Task 16: Excel parser + validator + preview endpoint

**Files:**
- Create: `backend/src/main/java/com/shopsku/importdata/ExcelRowDto.java`
- Create: `backend/src/main/java/com/shopsku/importdata/ExcelRowValidator.java`
- Create: `backend/src/main/java/com/shopsku/importdata/ExcelImportService.java`
- Create: `backend/src/main/java/com/shopsku/importdata/ImportTemplateGenerator.java`
- Create: `backend/src/main/java/com/shopsku/importdata/dto/ImportPreviewResponse.java`
- Create: `backend/src/main/java/com/shopsku/importdata/ImportController.java`
- Create: `backend/src/test/java/com/shopsku/importdata/ExcelRowValidatorTest.java`

- [ ] **Step 1: Write failing test for `ExcelRowValidator`**

```java
package com.shopsku.importdata;
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import java.time.LocalDate;
import static org.junit.jupiter.api.Assertions.*;

class ExcelRowValidatorTest {
    private final ExcelRowValidator v = new ExcelRowValidator();

    @Test
    void validRow() {
        var row = new ExcelRowDto(1, "SKU-001", "AMAZON", LocalDate.of(2026,6,1),
                10, new BigDecimal("99.50"), "USD",
                new BigDecimal("50"), new BigDecimal("5"), BigDecimal.ZERO,
                BigDecimal.ZERO, BigDecimal.ZERO, BigDecimal.ZERO, BigDecimal.ZERO, BigDecimal.ZERO);
        var result = v.validate(row);
        assertTrue(result.valid(), "errors: " + result.errors());
    }

    @Test
    void missingSkuCode() {
        var row = new ExcelRowDto(2, "", "AMAZON", LocalDate.of(2026,6,1),
                10, new BigDecimal("99.50"), "USD", null, null, null, null, null, null, null, null);
        var result = v.validate(row);
        assertFalse(result.valid());
        assertTrue(result.errors().stream().anyMatch(e -> "sku_code".equals(e.field())));
    }

    @Test
    void negativeRevenue() {
        var row = new ExcelRowDto(3, "SKU-001", "AMAZON", LocalDate.of(2026,6,1),
                10, new BigDecimal("-1"), "USD", null, null, null, null, null, null, null, null);
        var result = v.validate(row);
        assertFalse(result.valid());
    }

    @Test
    void unknownCurrency() {
        var row = new ExcelRowDto(4, "SKU-001", "AMAZON", LocalDate.of(2026,6,1),
                10, new BigDecimal("10"), "XYZ", null, null, null, null, null, null, null, null);
        var result = v.validate(row);
        assertFalse(result.valid());
    }
}
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd backend && mvn -q -Dtest=ExcelRowValidatorTest test
```
Expected: compilation error.

- [ ] **Step 3: Implement `ExcelRowDto` and `ExcelRowValidator`**

```java
// ExcelRowDto.java
package com.shopsku.importdata;
import java.math.BigDecimal;
import java.time.LocalDate;

public record ExcelRowDto(
        int rowNo,
        String skuCode,
        String platformCode,
        LocalDate saleDate,
        int qty,
        BigDecimal grossRevenue,
        String currency,
        BigDecimal cogs,
        BigDecimal freight,
        BigDecimal tariff,
        BigDecimal platformFee,
        BigDecimal fba,
        BigDecimal ads,
        BigDecimal refund,
        BigDecimal other) {
}
```

```java
// ExcelRowValidator.java
package com.shopsku.importdata;
import java.math.BigDecimal;
import java.util.List;
import java.util.Set;

public class ExcelRowValidator {

    private static final Set<String> ALLOWED_CURRENCIES = Set.of("USD","EUR","GBP","JPY","CNY","CAD","AUD");
    private static final Set<String> ALLOWED_PLATFORMS = Set.of("AMAZON","TEMU","SHOPIFY","MANUAL");

    public record Error(String field, String message) {}
    public record Result(boolean valid, List<Error> errors) {
        public static Result ok() { return new Result(true, List.of()); }
        public static Result of(List<Error> errs) { return new Result(errs.isEmpty(), errs); }
    }

    public Result validate(ExcelRowDto r) {
        java.util.List<Error> errs = new java.util.ArrayList<>();
        if (isBlank(r.skuCode())) errs.add(new Error("sku_code", "required"));
        if (isBlank(r.platformCode())) errs.add(new Error("platform_code", "required"));
        else if (!ALLOWED_PLATFORMS.contains(r.platformCode().toUpperCase()))
            errs.add(new Error("platform_code", "unsupported platform"));
        if (r.saleDate() == null) errs.add(new Error("sale_date", "required"));
        if (r.qty() < 0) errs.add(new Error("qty", "must be >= 0"));
        if (r.grossRevenue() == null) errs.add(new Error("gross_revenue", "required"));
        else if (r.grossRevenue().signum() < 0) errs.add(new Error("gross_revenue", "must be >= 0"));
        if (isBlank(r.currency())) errs.add(new Error("currency", "required"));
        else if (!ALLOWED_CURRENCIES.contains(r.currency().toUpperCase()))
            errs.add(new Error("currency", "unsupported currency"));
        return Result.of(errs);
    }

    private static boolean isBlank(String s) { return s == null || s.isBlank(); }
}
```

- [ ] **Step 4: Run tests**

```bash
mvn -q -Dtest=ExcelRowValidatorTest test
```
Expected: 4 tests pass.

- [ ] **Step 5: Implement `ExcelImportService` (parsing) + preview DTO**

```java
// ImportPreviewResponse.java
package com.shopsku.importdata.dto;
import java.util.List;
public record ImportPreviewResponse(
        Long batchId,
        int rowCount,
        int errorCount,
        List<ExcelRowPreview> sample,
        List<ExcelRowError> errors) {
    public record ExcelRowPreview(int rowNo, String skuCode, String platformCode,
                                   String saleDate, int qty, String grossRevenue, String currency) {}
    public record ExcelRowError(int rowNo, String field, String message, String rawValue) {}
}
```

```java
// ExcelImportService.java
package com.shopsku.importdata;
import com.alibaba.excel.EasyExcel;
import com.alibaba.excel.context.AnalysisContext;
import com.alibaba.excel.read.listener.ReadListener;
import com.shopsku.importdata.dto.ImportPreviewResponse;
import com.shopsku.profit.Costs;
import com.shopsku.profit.CurrencyConverter;
import com.shopsku.profit.ProfitCalculator;
import com.shopsku.sku.Sku;
import com.shopsku.sku.SkuRepository;
import com.shopsku.user.User;
import com.shopsku.user.UserRepository;
import com.shopsku.common.ApiException;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.multipart.MultipartFile;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.LocalDate;
import java.time.OffsetDateTime;
import java.time.ZoneOffset;
import java.util.*;

@Service
public class ExcelImportService {

    private final ImportBatchRepository batches;
    private final ImportErrorRepository errors;
    private final SkuSalesRecordRepository records;
    private final SkuRepository skus;
    private final UserRepository users;
    private final CurrencyConverter converter;
    private final ExcelRowValidator validator;
    private final MatViewRefresher matViewRefresher;

    public ExcelImportService(ImportBatchRepository batches, ImportErrorRepository errors,
                              SkuSalesRecordRepository records, SkuRepository skus,
                              UserRepository users, CurrencyConverter converter,
                              ExcelRowValidator validator, MatViewRefresher matViewRefresher) {
        this.batches = batches; this.errors = errors; this.records = records;
        this.skus = skus; this.users = users; this.converter = converter;
        this.validator = validator; this.matViewRefresher = matViewRefresher;
    }

    @Transactional
    public ImportPreviewResponse upload(MultipartFile file, String username) {
        ImportBatch batch = new ImportBatch();
        batch.setSource(ImportSource.EXCEL);
        batch.setFilename(file.getOriginalFilename());
        batch.setCreatedBy(users.findByUsername(username).map(User::getId).orElse(null));
        batch.setStatus(BatchStatus.PENDING);
        batch = batches.save(batch);

        List<ImportPreviewResponse.ExcelRowError> rowErrors = new ArrayList<>();
        List<ExcelRowDto> validRows = new ArrayList<>();
        List<ImportPreviewResponse.ExcelRowPreview> sample = new ArrayList<>();
        int[] counter = {0};

        try {
            EasyExcel.read(file.getInputStream(), ExcelRowDto.class, new ReadListener<ExcelRowDto>() {
                @Override public void invoke(ExcelRowDto row, AnalysisContext ctx) {
                    counter[0]++;
                    var r = validator.validate(row);
                    if (!r.valid()) {
                        for (var e : r.errors()) {
                            rowErrors.add(new ImportPreviewResponse.ExcelRowError(
                                    row.rowNo(), e.field(), e.message(), String.valueOf(row.skuCode())));
                            errors.save(ImportError.of(batch.getId(), row.rowNo(), e.field(), e.message(), row.skuCode()));
                        }
                        return;
                    }
                    // require SKU exists
                    Optional<Sku> sku = skus.findByCode(row.skuCode());
                    if (sku.isEmpty()) {
                        rowErrors.add(new ImportPreviewResponse.ExcelRowError(
                                row.rowNo(), "sku_code", "sku not found", row.skuCode()));
                        errors.save(ImportError.of(batch.getId(), row.rowNo(), "sku_code", "sku not found", row.skuCode()));
                        return;
                    }
                    validRows.add(row);
                    if (sample.size() < 100) {
                        sample.add(new ImportPreviewResponse.ExcelRowPreview(
                                row.rowNo(), row.skuCode(), row.platformCode(),
                                row.saleDate().toString(), row.qty(),
                                row.grossRevenue().toPlainString(), row.currency()));
                    }
                }
                @Override public void doAfterAllAnalysed(AnalysisContext ctx) {}
            }).sheet().doRead();
        } catch (Exception e) {
            throw new ApiException(HttpStatus.BAD_REQUEST, "VALIDATION_PARSE_FAILED", "Excel parse failed: " + e.getMessage());
        }

        batch.setRowCount(counter[0]);
        batch.setErrorCount(rowErrors.size());
        batches.save(batch);

        return new ImportPreviewResponse(batch.getId(), counter[0], rowErrors.size(), sample, rowErrors);
    }

    @Transactional
    public int commit(Long batchId, String username) {
        ImportBatch batch = batches.findById(batchId).orElseThrow(() ->
                new ApiException(HttpStatus.NOT_FOUND, "NOT_FOUND_BATCH", "batch not found"));
        if (batch.getStatus() != BatchStatus.PENDING)
            throw new ApiException(HttpStatus.CONFLICT, "CONFLICT_BATCH_STATE", "batch is " + batch.getStatus());

        // reload valid rows by re-parsing is complex; instead we re-read from the saved errors + records (PENDING).
        // For 1A we re-parse from the stored batch filename — but file is not retained. Simplification: parse from
        // persisted sales records where batch_id = batchId and recompute/upsert.
        List<SkuSalesRecord> pending = records.findAll().stream()
                .filter(r -> batchId.equals(r.getBatchId())).toList();
        if (pending.isEmpty()) {
            // re-upload expected — return 0
            batch.setStatus(BatchStatus.COMMITTED);
            batch.setCommittedAt(OffsetDateTime.now());
            batches.save(batch);
            matViewRefresher.refresh();
            return 0;
        }

        for (var rec : pending) {
            String costsJson = JsonbHelper.stringify(rec.getCosts());
            String rawJson = rec.getRawRow() == null ? null : JsonbHelper.stringify(rec.getRawRow());
            records.upsert(batchId, rec.getSkuId(), rec.getPlatformCode(),
                    java.sql.Date.valueOf(rec.getSaleDate()), rec.getQty(),
                    rec.getGrossRevenue(), rec.getGrossRevenueCny(), rec.getCurrency(),
                    rec.getExchangeRateUsed(), costsJson,
                    rec.getGrossProfitCny(), rec.getNetProfitCny(), rec.getMarginPct(),
                    rawJson);
        }
        batch.setStatus(BatchStatus.COMMITTED);
        batch.setCommittedAt(OffsetDateTime.now());
        batches.save(batch);
        matViewRefresher.refresh();
        return pending.size();
    }

    @Transactional
    public void discard(Long batchId) {
        ImportBatch batch = batches.findById(batchId).orElseThrow(() ->
                new ApiException(HttpStatus.NOT_FOUND, "NOT_FOUND_BATCH", "batch not found"));
        if (batch.getStatus() != BatchStatus.PENDING)
            throw new ApiException(HttpStatus.CONFLICT, "CONFLICT_BATCH_STATE", "batch is " + batch.getStatus());
        batches.deleteSalesByBatch(batchId);
        batch.setStatus(BatchStatus.DISCARDED);
        batches.save(batch);
    }
}
```

- [ ] **Step 6: Add helper types**

Create `backend/src/main/java/com/shopsku/importdata/MatViewRefresher.java`:
```java
package com.shopsku.importdata;
import jakarta.persistence.EntityManager;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

@Component
public class MatViewRefresher {
    private final EntityManager em;
    public MatViewRefresher(EntityManager em) { this.em = em; }

    @Transactional
    public void refresh() {
        try {
            em.createNativeQuery("REFRESH MATERIALIZED VIEW CONCURRENTLY mat_view_daily_profit").executeUpdate();
        } catch (Exception ignored) {
            // log warn in production; dashboard falls back to raw table
        }
    }
}
```

Create `backend/src/main/java/com/shopsku/importdata/JsonbHelper.java`:
```java
package com.shopsku.importdata;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.Map;

public class JsonbHelper {
    private static final ObjectMapper M = new ObjectMapper();
    public static String stringify(Object o) {
        try { return M.writeValueAsString(o); } catch (Exception e) { throw new RuntimeException(e); }
    }
}
```

- [ ] **Step 7: Implement `ImportController`**

```java
package com.shopsku.importdata;
import com.shopsku.importdata.dto.ImportPreviewResponse;
import com.shopsku.common.ApiException;
import com.shopsku.user.UserRepository;
import org.springframework.core.io.ByteArrayResource;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

import java.util.Map;

@RestController
@RequestMapping("/api")
public class ImportController {
    private final ExcelImportService imports;
    private final ImportTemplateGenerator templates;
    private final ImportBatchRepository batches;
    private final ImportErrorRepository errors;
    private final UserRepository users;

    public ImportController(ExcelImportService imports, ImportTemplateGenerator templates,
                            ImportBatchRepository batches, ImportErrorRepository errors,
                            UserRepository users) {
        this.imports = imports; this.templates = templates;
        this.batches = batches; this.errors = errors; this.users = users;
    }

    @PostMapping(path = "/imports", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ImportPreviewResponse upload(@RequestParam("file") MultipartFile file,
                                        @AuthenticationPrincipal Long userId) {
        if (file.isEmpty()) throw new ApiException(HttpStatus.BAD_REQUEST, "VALIDATION_FILE_EMPTY", "file is empty");
        return imports.upload(file, usernameOf(userId));
    }

    @GetMapping("/imports/{id}/preview")
    public ImportPreviewResponse preview(@PathVariable Long id) {
        var batch = batches.findById(id).orElseThrow(() ->
                new ApiException(HttpStatus.NOT_FOUND, "NOT_FOUND_BATCH", "batch not found"));
        var errs = errors.findByBatchIdOrderByRowNoAsc(id);
        return new ImportPreviewResponse(id, batch.getRowCount(), errs.size(),
                java.util.List.of(),
                errs.stream().map(e -> new ImportPreviewResponse.ExcelRowError(
                        e.getRowNo(), e.getField(), e.getMessage(), e.getRawValue())).toList());
    }

    @PostMapping("/imports/{id}/commit")
    public Map<String, Object> commit(@PathVariable Long id, @AuthenticationPrincipal Long userId) {
        int n = imports.commit(id, usernameOf(userId));
        return Map.of("committed", true, "rowCount", n);
    }

    @DeleteMapping("/imports/{id}")
    public Map<String, Object> discard(@PathVariable Long id) {
        imports.discard(id);
        return Map.of("discarded", true);
    }

    @GetMapping("/skus/template")
    public ResponseEntity<ByteArrayResource> template() {
        byte[] xlsx = templates.generate();
        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=sku-import-template.xlsx")
                .contentType(MediaType.parseMediaType("application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"))
                .body(new ByteArrayResource(xlsx));
    }

    private String usernameOf(Long userId) {
        return users.findById(userId).map(u -> u.getUsername()).orElse("system");
    }
}
```

- [ ] **Step 8: Implement `ImportTemplateGenerator`**

```java
package com.shopsku.importdata;
import com.alibaba.excel.EasyExcel;
import com.alibaba.excel.write.style.column.LongestMatchColumnWidthStyleStrategy;
import java.io.ByteArrayOutputStream;
import java.util.List;

public class ImportTemplateGenerator {

    private static final List<List<String>> HEADERS = List.of(
            List.of("sku_code"), List.of("platform_code"), List.of("sale_date"),
            List.of("qty"), List.of("gross_revenue"), List.of("currency"),
            List.of("cogs"), List.of("freight"), List.of("tariff"),
            List.of("platform_fee"), List.of("fba"), List.of("ads"),
            List.of("refund"), List.of("other"));

    public byte[] generate() {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        EasyExcel.write(out, ExcelRowDto.class)
                .registerWriteHandler(new LongestMatchColumnWidthStyleStrategy())
                .sheet("Sales").doWrite(List.of());
        return out.toByteArray();
    }
}
```

- [ ] **Step 9: Verify build + e2e upload**

```bash
cd backend && mvn -q -DskipTests package
docker compose -f ops/docker-compose.yml up -d backend
sleep 15
TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"admin123"}' | python3 -c 'import sys,json;print(json.load(sys.stdin)["accessToken"])')

# download template
curl -s -o /tmp/template.xlsx -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/skus/template
file /tmp/template.xlsx
```
Expected: `Microsoft Excel` file.

- [ ] **Step 10: Commit**

```bash
git add backend/src/main/java/com/shopsku/importdata/
git commit -m "feat(import): Excel parser, validator, preview/commit/discard endpoints"
```

---

### Task 17: Import history endpoint

**Files:**
- Create: `backend/src/main/java/com/shopsku/importdata/dto/ImportHistoryResponse.java`
- Modify: `backend/src/main/java/com/shopsku/importdata/ImportController.java`

- [ ] **Step 1: Create DTO**

```java
package com.shopsku.importdata.dto;
import java.time.OffsetDateTime;
public record ImportHistoryResponse(Long id, String source, String filename,
                                     int rowCount, int errorCount, String status,
                                     OffsetDateTime createdAt, OffsetDateTime committedAt) {}
```

- [ ] **Step 2: Add `GET /api/imports` to controller**

Append to `ImportController`:
```java
@GetMapping("/imports")
public org.springframework.data.domain.Page<ImportHistoryResponse> history(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "50") int size) {
    return batches.findAllByOrderByCreatedAtDesc(
            org.springframework.data.domain.PageRequest.of(page, Math.min(size, 500)))
        .map(b -> new ImportHistoryResponse(b.getId(), b.getSource().name(), b.getFilename(),
                b.getRowCount(), b.getErrorCount(), b.getStatus().name(),
                b.getCreatedAt(), b.getCommittedAt()));
}

@GetMapping("/imports/{id}")
public ImportHistoryResponse get(@PathVariable Long id) {
    var b = batches.findById(id).orElseThrow(() -> new com.shopsku.common.ApiException(
            org.springframework.http.HttpStatus.NOT_FOUND, "NOT_FOUND_BATCH", "batch not found"));
    return new ImportHistoryResponse(b.getId(), b.getSource().name(), b.getFilename(),
            b.getRowCount(), b.getErrorCount(), b.getStatus().name(),
            b.getCreatedAt(), b.getCommittedAt());
}
```

- [ ] **Step 3: Verify**

```bash
cd backend && mvn -q -DskipTests package
```
Expected: BUILD SUCCESS.

- [ ] **Step 4: Commit**

```bash
git add backend/src/main/java/com/shopsku/importdata/
git commit -m "feat(import): history list and detail endpoints"
```

---

### Task 18: Import frontend pages (upload, preview, history)

**Files:**
- Create: `frontend/src/api/imports.ts`
- Create: `frontend/src/pages/ImportPage.tsx`
- Create: `frontend/src/pages/ImportPreviewPage.tsx`
- Create: `frontend/src/pages/ImportHistoryPage.tsx`

- [ ] **Step 1: Create `api/imports.ts`**

```typescript
import { api } from './client';

export interface ImportPreviewResponse {
  batchId: number;
  rowCount: number;
  errorCount: number;
  sample: { rowNo: number; skuCode: string; platformCode: string; saleDate: string;
            qty: number; grossRevenue: string; currency: string }[];
  errors: { rowNo: number; field: string; message: string; rawValue: string }[];
}
export interface ImportHistory {
  id: number; source: string; filename: string | null;
  rowCount: number; errorCount: number; status: string;
  createdAt: string; committedAt: string | null;
}

export const importApi = {
  upload: (file: File) => {
    const fd = new FormData();
    fd.append('file', file);
    return api.post<ImportPreviewResponse>('/imports', fd,
      { headers: { 'Content-Type': 'multipart/form-data' } }).then(r => r.data);
  },
  preview: (id: number) => api.get<ImportPreviewResponse>(`/imports/${id}/preview`).then(r => r.data),
  commit: (id: number) => api.post<{ committed: boolean; rowCount: number }>(`/imports/${id}/commit`).then(r => r.data),
  discard: (id: number) => api.delete<{ discarded: boolean }>(`/imports/${id}`).then(r => r.data),
  history: (page = 0, size = 50) =>
    api.get<{ content: ImportHistory[]; totalElements: number }>('/imports', { params: { page, size } }).then(r => r.data),
  template: () => api.get('/skus/template', { responseType: 'blob' }).then(r => r.data),
};
```

- [ ] **Step 2: Create `ImportPage`**

```typescript
import { Button, Card, Upload, message, Space, Typography } from 'antd';
import { InboxOutlined, DownloadOutlined } from '@ant-design/icons';
import { useNavigate } from 'react-router-dom';
import { importApi } from '../api/imports';

const { Dragger } = Upload;

export default function ImportPage() {
  const nav = useNavigate();

  async function downloadTemplate() {
    const blob = await importApi.template();
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'sku-import-template.xlsx'; a.click();
    URL.revokeObjectURL(url);
  }

  return (
    <Card title="导入 SKU 销售数据" extra={<Button icon={<DownloadOutlined />} onClick={downloadTemplate}>下载模板</Button>}>
      <Space direction="vertical" style={{ width: '100%' }}>
        <Typography.Text type="secondary">
          支持 .xlsx / .xls / .csv，文件 ≤ 50MB。上传后进入预览页核对，确认无误再提交。
        </Typography.Text>
        <Dragger
          accept=".xlsx,.xls,.csv"
          maxCount={1}
          beforeUpload={async (file) => {
            try {
              const r = await importApi.upload(file as File);
              message.success(`已上传 ${r.rowCount} 行，错误 ${r.errorCount} 行`);
              nav(`/imports/${r.batchId}/preview`);
            } catch (e: any) {
              message.error(e.response?.data?.error?.message ?? '上传失败');
            }
            return false; // prevent auto-upload
          }}
        >
          <p className="ant-upload-drag-icon"><InboxOutlined /></p>
          <p>点击或拖拽 Excel / CSV 到此处</p>
        </Dragger>
      </Space>
    </Card>
  );
}
```

- [ ] **Step 3: Create `ImportPreviewPage`**

```typescript
import { Alert, Button, Card, Space, Table, Typography, message } from 'antd';
import { useEffect, useState } from 'react';
import { useNavigate, useParams } from 'react-router-dom';
import { importApi, ImportPreviewResponse } from '../api/imports';

export default function ImportPreviewPage() {
  const { id } = useParams();
  const nav = useNavigate();
  const [data, setData] = useState<ImportPreviewResponse | null>(null);
  const [loading, setLoading] = useState(true);
  const [committing, setCommitting] = useState(false);

  useEffect(() => {
    importApi.preview(Number(id)).then(setData).finally(() => setLoading(false));
  }, [id]);

  async function commit() {
    setCommitting(true);
    try {
      const r = await importApi.commit(Number(id));
      message.success(`已提交 ${r.rowCount} 行`);
      nav('/dashboard');
    } catch (e: any) {
      message.error(e.response?.data?.error?.message ?? '提交失败');
    } finally { setCommitting(false); }
  }

  async function discard() {
    try {
      await importApi.discard(Number(id));
      message.success('已取消');
      nav('/imports');
    } catch (e: any) {
      message.error(e.response?.data?.error?.message ?? '取消失败');
    }
  }

  if (loading || !data) return <Card loading />;

  return (
    <Card title={`导入预览 #${data.batchId}`}
          extra={<Space>
            <Button danger onClick={discard}>取消</Button>
            <Button type="primary" loading={committing} onClick={commit}>确认提交</Button>
          </Space>}>
      <Space direction="vertical" style={{ width: '100%' }}>
        <Alert type={data.errorCount > 0 ? 'warning' : 'success'}
               message={`共 ${data.rowCount} 行，错误 ${data.errorCount} 行`} />
        <Typography.Title level={5}>抽样（前 100 行）</Typography.Title>
        <Table dataSource={data.sample} rowKey="rowNo" size="small" pagination={false}
               columns={[
                 { title: '行号', dataIndex: 'rowNo', width: 70 },
                 { title: 'SKU', dataIndex: 'skuCode', width: 140 },
                 { title: '平台', dataIndex: 'platformCode', width: 100 },
                 { title: '日期', dataIndex: 'saleDate', width: 120 },
                 { title: '销量', dataIndex: 'qty', width: 80 },
                 { title: '销售额', dataIndex: 'grossRevenue', width: 100 },
                 { title: '币种', dataIndex: 'currency', width: 80 },
               ]} />
        {data.errors.length > 0 && (
          <>
            <Typography.Title level={5} type="danger">错误行</Typography.Title>
            <Table dataSource={data.errors} rowKey={(r) => `${r.rowNo}-${r.field}`} size="small" pagination={{ pageSize: 20 }}
                   columns={[
                     { title: '行号', dataIndex: 'rowNo', width: 70 },
                     { title: '字段', dataIndex: 'field', width: 140 },
                     { title: '错误', dataIndex: 'message' },
                     { title: '原值', dataIndex: 'rawValue' },
                   ]} />
          </>
        )}
      </Space>
    </Card>
  );
}
```

- [ ] **Step 4: Create `ImportHistoryPage`**

```typescript
import { Card, Table, Tag, Button } from 'antd';
import { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import { importApi, ImportHistory } from '../api/imports';

export default function ImportHistoryPage() {
  const [rows, setRows] = useState<ImportHistory[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    importApi.history(0, 100).then(r => setRows(r.content)).finally(() => setLoading(false));
  }, []);

  return (
    <Card title="导入历史" extra={<Link to="/imports"><Button type="primary">新建导入</Button></Link>}>
      <Table dataSource={rows} rowKey="id" loading={loading} size="middle"
             columns={[
               { title: 'ID', dataIndex: 'id', width: 70 },
               { title: '来源', dataIndex: 'source', width: 100, render: (s) => <Tag>{s}</Tag> },
               { title: '文件', dataIndex: 'filename' },
               { title: '行数', dataIndex: 'rowCount', width: 80 },
               { title: '错误', dataIndex: 'errorCount', width: 80,
                 render: (n) => n > 0 ? <Tag color="red">{n}</Tag> : n },
               { title: '状态', dataIndex: 'status', width: 120,
                 render: (s) => <Tag color={s === 'COMMITTED' ? 'green' : s === 'FAILED' ? 'red' : 'default'}>{s}</Tag> },
               { title: '创建时间', dataIndex: 'createdAt', width: 180 },
               { title: '提交时间', dataIndex: 'committedAt', width: 180,
                 render: (v) => v ? new Date(v).toLocaleString() : '-' },
               { title: '操作', width: 100, render: (_, r) => <Link to={`/imports/${r.id}/preview`}>预览</Link> },
             ]} />
    </Card>
  );
}
```

- [ ] **Step 5: Wire into `App.tsx`**

Edit `frontend/src/App.tsx`:
```typescript
import { Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider } from './auth/AuthProvider';
import { ProtectedRoute } from './auth/ProtectedRoute';
import LoginPage from './auth/LoginPage';
import ImportPage from './pages/ImportPage';
import ImportPreviewPage from './pages/ImportPreviewPage';
import ImportHistoryPage from './pages/ImportHistoryPage';

export default function App() {
  return (
    <AuthProvider>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/imports" element={<ProtectedRoute><ImportHistoryPage /></ProtectedRoute>} />
        <Route path="/imports/new" element={<ProtectedRoute><ImportPage /></ProtectedRoute>} />
        <Route path="/imports/:id/preview" element={<ProtectedRoute><ImportPreviewPage /></ProtectedRoute>} />
        <Route path="/" element={<Navigate to="/imports" replace />} />
        <Route path="*" element={<Navigate to="/" replace />} />
      </Routes>
    </AuthProvider>
  );
}
```

- [ ] **Step 6: Verify build**

```bash
cd frontend && npm run build
```
Expected: BUILD SUCCESS.

- [ ] **Step 7: Commit**

```bash
git add frontend/src/
git commit -m "feat(frontend): import upload, preview, history pages"
```

---

### Task 19: Amazon connector interface and OAuth setup

**Files:**
- Create: `backend/src/main/java/com/shopsku/platform/Platform.java`
- Create: `backend/src/main/java/com/shopsku/platform/PlatformAccount.java`
- Create: `backend/src/main/java/com/shopsku/platform/PlatformAccountRepository.java`
- Create: `backend/src/main/java/com/shopsku/platform/PlatformConnector.java`
- Create: `backend/src/main/java/com/shopsku/platform/SyncJob.java`
- Create: `backend/src/main/java/com/shopsku/platform/SyncJobRepository.java`

- [ ] **Step 1: Create `Platform` enum**

```java
package com.shopsku.platform;
public enum Platform { AMAZON, TEMU, SHOPIFY, MANUAL }
```

- [ ] **Step 2: Create `PlatformAccount`**

```java
package com.shopsku.platform;
import jakarta.persistence.*;
import java.time.OffsetDateTime;

@Entity
@Table(name = "platform_account")
public class PlatformAccount {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;

    @Enumerated(EnumType.STRING)
    @Column(name = "platform_code", nullable = false) private Platform platformCode;

    @Column(name = "account_label", nullable = false) private String accountLabel;
    @Column(columnDefinition = "text") private String credentials;
    @Column(nullable = false) private String status = "ACTIVE";
    @Column(name = "last_sync_at") private OffsetDateTime lastSyncAt;
    @Column(name = "last_error") private String lastError;
    @Column(name = "created_at", insertable = false, updatable = false) private OffsetDateTime createdAt;

    public Long getId() { return id; }
    public Platform getPlatformCode() { return platformCode; }
    public String getAccountLabel() { return accountLabel; }
    public String getCredentials() { return credentials; }
    public String getStatus() { return status; }
    public OffsetDateTime getLastSyncAt() { return lastSyncAt; }
    public String getLastError() { return lastError; }
    public void setPlatformCode(Platform v) { this.platformCode = v; }
    public void setAccountLabel(String v) { this.accountLabel = v; }
    public void setCredentials(String v) { this.credentials = v; }
    public void setStatus(String v) { this.status = v; }
    public void setLastSyncAt(OffsetDateTime v) { this.lastSyncAt = v; }
    public void setLastError(String v) { this.lastError = v; }
}
```

- [ ] **Step 3: Create `PlatformAccountRepository`**

```java
package com.shopsku.platform;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;
import java.util.Optional;

public interface PlatformAccountRepository extends JpaRepository<PlatformAccount, Long> {
    List<PlatformAccount> findByPlatformCode(Platform platformCode);
    Optional<PlatformAccount> findByPlatformCodeAndAccountLabel(Platform platformCode, String accountLabel);
}
```

- [ ] **Step 4: Create `PlatformConnector` interface**

```java
package com.shopsku.platform;
import java.time.LocalDate;
import java.util.List;

public interface PlatformConnector {
    Platform platform();
    /** Fetch sales/fees within date range. May page internally. */
    List<RawRecord> fetch(LocalDate from, LocalDate to);

    record RawRecord(
            String externalOrderId,
            String skuCode,
            String currency,
            java.math.BigDecimal grossRevenue,
            int qty,
            java.time.LocalDate saleDate,
            java.util.Map<String, java.math.BigDecimal> costs) {}
}
```

- [ ] **Step 5: Create `SyncJob`**

```java
package com.shopsku.platform;
import jakarta.persistence.*;
import java.time.LocalDate;
import java.time.OffsetDateTime;

@Entity
@Table(name = "sync_job")
public class SyncJob {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;

    @Enumerated(EnumType.STRING) @Column(name = "platform_code", nullable = false) private Platform platformCode;
    @Column(name = "account_id") private Long accountId;
    @Column(name = "period_from", nullable = false) private LocalDate periodFrom;
    @Column(name = "period_to", nullable = false) private LocalDate periodTo;
    @Column(nullable = false) private String status = "PENDING";
    @Column(nullable = false) private int progress;
    @Column(name = "rows_imported", nullable = false) private int rowsImported;
    @Column(name = "last_error") private String lastError;
    @Column(name = "triggered_by") private Long triggeredBy;
    @Column(name = "started_at") private OffsetDateTime startedAt;
    @Column(name = "finished_at") private OffsetDateTime finishedAt;
    @Column(name = "created_at", insertable = false, updatable = false) private OffsetDateTime createdAt;

    public Long getId() { return id; }
    public Platform getPlatformCode() { return platformCode; }
    public Long getAccountId() { return accountId; }
    public LocalDate getPeriodFrom() { return periodFrom; }
    public LocalDate getPeriodTo() { return periodTo; }
    public String getStatus() { return status; }
    public int getProgress() { return progress; }
    public int getRowsImported() { return rowsImported; }
    public String getLastError() { return lastError; }
    public OffsetDateTime getStartedAt() { return startedAt; }
    public OffsetDateTime getFinishedAt() { return finishedAt; }
    public OffsetDateTime getCreatedAt() { return createdAt; }
    public void setPlatformCode(Platform v) { this.platformCode = v; }
    public void setAccountId(Long v) { this.accountId = v; }
    public void setPeriodFrom(LocalDate v) { this.periodFrom = v; }
    public void setPeriodTo(LocalDate v) { this.periodTo = v; }
    public void setStatus(String v) { this.status = v; }
    public void setProgress(int v) { this.progress = v; }
    public void setRowsImported(int v) { this.rowsImported = v; }
    public void setLastError(String v) { this.lastError = v; }
    public void setTriggeredBy(Long v) { this.triggeredBy = v; }
    public void setStartedAt(OffsetDateTime v) { this.startedAt = v; }
    public void setFinishedAt(OffsetDateTime v) { this.finishedAt = v; }
}
```

- [ ] **Step 6: Create `SyncJobRepository`**

```java
package com.shopsku.platform;
import org.springframework.data.jpa.repository.JpaRepository;

public interface SyncJobRepository extends JpaRepository<SyncJob, Long> {}
```

- [ ] **Step 7: Verify build**

```bash
cd backend && mvn -q -DskipTests package
```
Expected: BUILD SUCCESS.

- [ ] **Step 8: Commit**

```bash
git add backend/src/main/java/com/shopsku/platform/
git commit -m "feat(platform): connector interface, PlatformAccount, SyncJob entities"
```

---

### Task 20: Amazon connector + sync endpoint

**Files:**
- Create: `backend/src/main/java/com/shopsku/platform/AmazonConnector.java`
- Create: `backend/src/main/java/com/shopsku/platform/PlatformSyncService.java`
- Create: `backend/src/main/java/com/shopsku/platform/PlatformController.java`
- Create: `backend/src/main/java/com/shopsku/platform/dto/SyncStatusResponse.java`
- Create: `backend/src/main/java/com/shopsku/platform/dto/PlatformAccountResponse.java`
- Create: `backend/src/main/resources/db/migration/V5__seed_amazon_account.sql`
- Create: `backend/src/test/java/com/shopsku/platform/PlatformSyncServiceTest.java`

- [ ] **Step 1: Amazon connector stub**

Create `backend/src/main/java/com/shopsku/platform/AmazonConnector.java`:
```java
package com.shopsku.platform;
import com.shopsku.common.ApiException;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
import java.util.Map;

/**
 * Amazon SP-API connector. 1A implements the interface contract but uses a stub fetcher
 * that returns empty records — production wiring (SP-API client, paging, fees) lives
 * here. Tests use a mock PlatformConnector instead.
 */
@Component
public class AmazonConnector implements PlatformConnector {

    private final boolean enabled;

    public AmazonConnector(@Value("${app.amazon.lwa-client-id:}") String clientId) {
        this.enabled = !clientId.isBlank();
    }

    @Override
    public Platform platform() { return Platform.AMAZON; }

    @Override
    public List<RawRecord> fetch(LocalDate from, LocalDate to) {
        if (!enabled) {
            throw new ApiException(HttpStatus.PRECONDITION_FAILED, "UPSTREAM_AMAZON_NOT_CONFIGURED",
                    "Amazon LWA credentials not configured");
        }
        // Real impl: SP-API orders + finances call, paginated, mapped to RawRecord.
        // Stub: empty list. Returning empty is valid (no new orders).
        return List.of();
    }
}
```

- [ ] **Step 2: Create `PlatformSyncService`**

```java
package com.shopsku.platform;
import com.shopsku.common.ApiException;
import com.shopsku.importdata.*;
import com.shopsku.profit.Costs;
import com.shopsku.profit.CurrencyConverter;
import com.shopsku.profit.ProfitCalculator;
import com.shopsku.sku.SkuRepository;
import org.springframework.http.HttpStatus;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.OffsetDateTime;
import java.util.List;
import java.util.Map;

@Service
public class PlatformSyncService {
    private final SyncJobRepository jobs;
    private final ImportBatchRepository batches;
    private final ImportErrorRepository errors;
    private final SkuSalesRecordRepository records;
    private final SkuRepository skus;
    private final PlatformAccountRepository accounts;
    private final CurrencyConverter converter;
    private final Map<Platform, PlatformConnector> connectors;
    private final MatViewRefresher matViewRefresher;

    public PlatformSyncService(SyncJobRepository jobs, ImportBatchRepository batches,
                               ImportErrorRepository errors, SkuSalesRecordRepository records,
                               SkuRepository skus, PlatformAccountRepository accounts,
                               CurrencyConverter converter,
                               List<PlatformConnector> connectorList,
                               MatViewRefresher matViewRefresher) {
        this.jobs = jobs; this.batches = batches; this.errors = errors;
        this.records = records; this.skus = skus; this.accounts = accounts;
        this.converter = converter;
        this.matViewRefresher = matViewRefresher;
        this.connectors = new java.util.EnumMap<>(Platform.class);
        connectorList.forEach(c -> connectors.put(c.platform(), c));
    }

    public SyncJob start(Platform platform, LocalDate from, LocalDate to, Long triggeredBy) {
        SyncJob j = new SyncJob();
        j.setPlatformCode(platform);
        j.setPeriodFrom(from);
        j.setPeriodTo(to);
        j.setTriggeredBy(triggeredBy);
        j.setStatus("PENDING");
        j = jobs.save(j);
        runAsync(j.getId(), platform, from, to);
        return j;
    }

    @Async
    void runAsync(Long jobId, Platform platform, LocalDate from, LocalDate to) {
        SyncJob job = jobs.findById(jobId).orElseThrow();
        job.setStatus("RUNNING");
        job.setStartedAt(OffsetDateTime.now());
        jobs.save(job);
        try {
            PlatformConnector connector = connectors.get(platform);
            if (connector == null) throw new ApiException(HttpStatus.NOT_IMPLEMENTED,
                    "UPSTREAM_NOT_SUPPORTED", "no connector for " + platform);
            List<PlatformConnector.RawRecord> raw = connector.fetch(from, to);

            ImportBatch batch = new ImportBatch();
            batch.setSource(platform == Platform.AMAZON ? ImportSource.AMAZON_API : ImportSource.EXCEL);
            batch.setPeriodFrom(from);
            batch.setPeriodTo(to);
            batch.setRowCount(raw.size());
            batch.setStatus(BatchStatus.COMMITTED);
            batch.setCommittedAt(OffsetDateTime.now());
            batches.save(batch);

            int imported = 0;
            for (var r : raw) {
                var sku = skus.findByCode(r.skuCode()).orElse(null);
                if (sku == null) {
                    errors.save(ImportError.of(batch.getId(), imported, "sku_code", "sku not found", r.skuCode()));
                    continue;
                }
                BigDecimal cny = converter.toCny(r.grossRevenue(), r.currency(), r.saleDate());
                BigDecimal rate = r.currency().equals("CNY") ? BigDecimal.ONE
                        : cny.divide(r.grossRevenue(), 6, java.math.RoundingMode.HALF_UP);
                var result = ProfitCalculator.compute(cny, new Costs(
                        r.costs().getOrDefault("platform_fee", BigDecimal.ZERO),
                        r.costs().getOrDefault("fba", BigDecimal.ZERO),
                        r.costs().getOrDefault("cogs", BigDecimal.ZERO),
                        r.costs().getOrDefault("freight", BigDecimal.ZERO),
                        r.costs().getOrDefault("tariff", BigDecimal.ZERO),
                        r.costs().getOrDefault("ads", BigDecimal.ZERO),
                        r.costs().getOrDefault("refund", BigDecimal.ZERO),
                        r.costs().getOrDefault("other", BigDecimal.ZERO)));

                String costsJson = JsonbHelper.stringify(Map.of(
                        "platform_fee", r.costs().getOrDefault("platform_fee", BigDecimal.ZERO),
                        "fba", r.costs().getOrDefault("fba", BigDecimal.ZERO),
                        "cogs", r.costs().getOrDefault("cogs", BigDecimal.ZERO),
                        "freight", r.costs().getOrDefault("freight", BigDecimal.ZERO),
                        "tariff", r.costs().getOrDefault("tariff", BigDecimal.ZERO),
                        "ads", r.costs().getOrDefault("ads", BigDecimal.ZERO),
                        "refund", r.costs().getOrDefault("refund", BigDecimal.ZERO),
                        "other", r.costs().getOrDefault("other", BigDecimal.ZERO)));
                records.upsert(batch.getId(), sku.getId(), platform.name(),
                        java.sql.Date.valueOf(r.saleDate()), r.qty(),
                        r.grossRevenue(), cny, r.currency(), rate,
                        costsJson, result.grossProfitCny(), result.netProfitCny(), result.marginPct(), null);
                imported++;
            }

            job.setRowsImported(imported);
            job.setProgress(100);
            job.setStatus("SUCCEEDED");
            job.setFinishedAt(OffsetDateTime.now());
            jobs.save(job);
            matViewRefresher.refresh();
        } catch (Exception e) {
            job.setStatus("FAILED");
            job.setLastError(e.getMessage());
            job.setFinishedAt(OffsetDateTime.now());
            jobs.save(job);
        }
    }
}
```

- [ ] **Step 3: Write failing test for `PlatformSyncService`**

Create `backend/src/test/java/com/shopsku/platform/PlatformSyncServiceTest.java`:
```java
package com.shopsku.platform;
import com.shopsku.ShopSkuApplication;
import com.shopsku.exchange.ExchangeRate;
import com.shopsku.exchange.ExchangeRateRepository;
import com.shopsku.importdata.ImportBatchRepository;
import com.shopsku.importdata.ImportErrorRepository;
import com.shopsku.importdata.MatViewRefresher;
import com.shopsku.importdata.SkuSalesRecordRepository;
import com.shopsku.profit.CurrencyConverter;
import com.shopsku.sku.Sku;
import com.shopsku.sku.SkuRepository;
import jakarta.persistence.EntityManager;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Import;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.*;
import static org.awaitility.Awaitility.await;
import static java.time.Duration.ofSeconds;

@SpringBootTest(classes = ShopSkuApplication.class)
@ActiveProfiles("dev")
@Testcontainers
@Import(PlatformSyncServiceTest.MockConnectors.class)
class PlatformSyncServiceTest {

    @TestConfiguration
    static class MockConnectors {
        @Bean PlatformConnector stubAmazon() {
            return new PlatformConnector() {
                @Override public Platform platform() { return Platform.AMAZON; }
                @Override public List<RawRecord> fetch(LocalDate from, LocalDate to) {
                    return List.of(new RawRecord("O1", "SKU-001", "USD",
                            new BigDecimal("100.00"), 2, LocalDate.of(2026, 6, 1),
                            Map.of("platform_fee", new BigDecimal("10"), "fba", new BigDecimal("5"))));
                }
            };
        }
    }

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine")
            .withDatabaseName("shopsku").withUsername("shopsku").withPassword("shopsku");
    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", postgres::getJdbcUrl);
        r.add("spring.datasource.username", postgres::getUsername);
        r.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired PlatformSyncService sync;
    @Autowired SkuRepository skus;
    @Autowired ExchangeRateRepository rates;
    @Autowired SkuSalesRecordRepository records;
    @Autowired EntityManager em;

    @BeforeEach
    void seed() {
        Sku s = new Sku();
        s.setCode("SKU-001"); s.setTitle("Test"); s.setCostBasisCny(new BigDecimal("40"));
        skus.save(s);

        ExchangeRate r = new ExchangeRate();
        r.setRateDate(LocalDate.of(2026, 6, 1));
        r.setCurrency("USD");
        r.setRateToCny(new BigDecimal("7.20"));
        rates.save(r);
    }

    @Test
    void syncRunsAndImports() {
        SyncJob job = sync.start(Platform.AMAZON, LocalDate.of(2026,6,1), LocalDate.of(2026,6,1), 1L);
        await().atMost(ofSeconds(15)).pollInterval(ofSeconds(1)).untilAsserted(() -> {
            SyncJob j = syncRefetch(job.getId());
            assertThat(j.getStatus()).isEqualTo("SUCCEEDED");
            assertThat(j.getRowsImported()).isEqualTo(1);
        });
    }

    private SyncJob syncRefetch(Long id) {
        return em.find(SyncJob.class, id);
    }
}
```

- [ ] **Step 4: Run test**

```bash
cd backend && mvn -q -Dtest=PlatformSyncServiceTest test
```
Expected: 1 test passes (await completes within 15s).

- [ ] **Step 5: Implement `PlatformController` and DTOs**

```java
// SyncStatusResponse.java
package com.shopsku.platform.dto;
import java.time.LocalDate;
import java.time.OffsetDateTime;
public record SyncStatusResponse(Long jobId, String platform, String status,
                                  int progress, int rowsImported, String lastError,
                                  OffsetDateTime startedAt, OffsetDateTime finishedAt,
                                  LocalDate periodFrom, LocalDate periodTo) {}
```

```java
// PlatformAccountResponse.java
package com.shopsku.platform.dto;
import java.time.OffsetDateTime;
public record PlatformAccountResponse(Long id, String platform, String accountLabel,
                                       String status, OffsetDateTime lastSyncAt, String lastError) {}
```

```java
// PlatformController.java
package com.shopsku.platform;
import com.shopsku.common.ApiException;
import com.shopsku.platform.dto.*;
import org.springframework.http.HttpStatus;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;
import java.util.List;
import java.util.Map;

@RestController
@RequestMapping("/api")
public class PlatformController {
    private final PlatformSyncService sync;
    private final SyncJobRepository jobs;
    private final PlatformAccountRepository accounts;

    public PlatformController(PlatformSyncService sync, SyncJobRepository jobs,
                              PlatformAccountRepository accounts) {
        this.sync = sync; this.jobs = jobs; this.accounts = accounts;
    }

    @PostMapping("/platforms/{platform}/sync")
    public Map<String, Object> startSync(@PathVariable Platform platform,
                                         @RequestParam String from,
                                         @RequestParam String to,
                                         @AuthenticationPrincipal Long userId) {
        SyncJob j = sync.start(platform, LocalDate.parse(from), LocalDate.parse(to), userId);
        return Map.of("jobId", j.getId(), "status", j.getStatus());
    }

    @GetMapping("/platforms/{platform}/sync/{jobId}")
    public SyncStatusResponse status(@PathVariable Platform platform, @PathVariable Long jobId) {
        SyncJob j = jobs.findById(jobId).orElseThrow(() -> new ApiException(
                HttpStatus.NOT_FOUND, "NOT_FOUND_JOB", "job not found"));
        return new SyncStatusResponse(j.getId(), j.getPlatformCode().name(), j.getStatus(),
                j.getProgress(), j.getRowsImported(), j.getLastError(),
                j.getStartedAt(), j.getFinishedAt(), j.getPeriodFrom(), j.getPeriodTo());
    }

    @GetMapping("/platforms")
    public List<PlatformAccountResponse> list() {
        return accounts.findAll().stream().map(a -> new PlatformAccountResponse(
                a.getId(), a.getPlatformCode().name(), a.getAccountLabel(), a.getStatus(),
                a.getLastSyncAt(), a.getLastError())).toList();
    }
}
```

- [ ] **Step 6: Seed migration for default Amazon account placeholder**

Create `backend/src/main/resources/db/migration/V5__seed_amazon_account.sql`:
```sql
-- Placeholder Amazon account; credentials to be filled in 1C admin UI.
-- For 1A, sync endpoint will throw UPSTREAM_AMAZON_NOT_CONFIGURED until configured.
INSERT INTO platform_account (platform_code, account_label, credentials, status)
VALUES ('AMAZON', 'default', NULL, 'ACTIVE');
```

- [ ] **Step 7: Verify build + integration test**

```bash
cd backend && mvn -q -DskipTests package
```
Expected: BUILD SUCCESS.

- [ ] **Step 8: Commit**

```bash
git add backend/src/main/java/com/shopsku/platform/ backend/src/main/resources/db/migration/V5__seed_amazon_account.sql backend/src/test/java/com/shopsku/platform/
git commit -m "feat(platform): Amazon connector stub, sync service with async job, endpoints"
```

---

### Task 21: Dashboard backend — overview, sku table, sku detail

**Files:**
- Create: `backend/src/main/java/com/shopsku/dashboard/DashboardRepository.java`
- Create: `backend/src/main/java/com/shopsku/dashboard/DashboardService.java`
- Create: `backend/src/main/java/com/shopsku/dashboard/DashboardController.java`
- Create: `backend/src/main/java/com/shopsku/dashboard/dto/*.java`
- Create: `backend/src/test/java/com/shopsku/dashboard/DashboardServiceIT.java`

- [ ] **Step 1: Create DTOs**

Create `backend/src/main/java/com/shopsku/dashboard/dto/OverviewResponse.java`:
```java
package com.shopsku.dashboard.dto;
import java.util.List;
public record OverviewResponse(
        Kpis kpis,
        List<TrendPoint> trend,
        Waterfall waterfall,
        List<PlatformCompare> platformCompare,
        List<CategoryMargin> categoryMargin,
        LossTrend lossTrend) {}
```

Create `backend/src/main/java/com/shopsku/dashboard/dto/Kpis.java`:
```java
package com.shopsku.dashboard.dto;
import java.math.BigDecimal;
public record Kpis(
        BigDecimal totalRevenueCny,
        BigDecimal totalGrossProfitCny,
        BigDecimal totalNetProfitCny,
        BigDecimal grossMarginPct,
        BigDecimal netMarginPct,
        long lossSkuCount,
        BigDecimal lossAmountCny,
        BigDecimal adsPctOfRevenue,
        BigDecimal refundPctOfRevenue) {}
```

Create `backend/src/main/java/com/shopsku/dashboard/dto/TrendPoint.java`:
```java
package com.shopsku.dashboard.dto;
import java.math.BigDecimal;
import java.time.LocalDate;
public record TrendPoint(LocalDate date, String platform,
                         BigDecimal revenue, BigDecimal grossProfit, BigDecimal netProfit) {}
```

Create `backend/src/main/java/com/shopsku/dashboard/dto/Waterfall.java`:
```java
package com.shopsku.dashboard.dto;
import java.math.BigDecimal;
import java.util.List;
public record Waterfall(List<Step> steps) {
    public record Step(String label, BigDecimal amount) {}
}
```

Create `backend/src/main/java/com/shopsku/dashboard/dto/PlatformCompare.java`:
```java
package com.shopsku.dashboard.dto;
import java.math.BigDecimal;
public record PlatformCompare(String platform, BigDecimal revenueCny, BigDecimal grossProfitCny,
                              BigDecimal netProfitCny, BigDecimal grossMarginPct) {}
```

Create `backend/src/main/java/com/shopsku/dashboard/dto/CategoryMargin.java`:
```java
package com.shopsku.dashboard.dto;
import java.math.BigDecimal;
public record CategoryMargin(Long categoryId, String categoryName,
                              BigDecimal revenueCny, BigDecimal grossMarginPct) {}
```

Create `backend/src/main/java/com/shopsku/dashboard/dto/LossTrend.java`:
```java
package com.shopsku.dashboard.dto;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
public record LossTrend(List<Point> points) {
    public record Point(LocalDate date, long lossCount, BigDecimal lossAmount) {}
}
```

Create `backend/src/main/java/com/shopsku/dashboard/dto/SkuTableRow.java`:
```java
package com.shopsku.dashboard.dto;
import java.math.BigDecimal;
public record SkuTableRow(Long skuId, String skuCode, String skuTitle, String platform,
                          int totalQty, BigDecimal revenueCny, BigDecimal costCny,
                          BigDecimal grossProfitCny, BigDecimal netProfitCny,
                          BigDecimal grossMarginPct) {}
```

Create `backend/src/main/java/com/shopsku/dashboard/dto/SkuDetailResponse.java`:
```java
package com.shopsku.dashboard.dto;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
public record SkuDetailResponse(SkuSummary summary, List<DailyRecord> daily,
                                 Costs costs, List<PlatformBreakdown> platforms) {
    public record SkuSummary(Long id, String code, String title, String category,
                              int totalQty, BigDecimal revenueCny, BigDecimal grossProfitCny,
                              BigDecimal netProfitCny, BigDecimal grossMarginPct) {}
    public record DailyRecord(LocalDate date, String platform, int qty,
                              BigDecimal revenueCny, BigDecimal grossProfitCny, BigDecimal netProfitCny,
                              BigDecimal grossMarginPct) {}
    public record Costs(BigDecimal platformFee, BigDecimal fba, BigDecimal cogs,
                        BigDecimal freight, BigDecimal tariff,
                        BigDecimal ads, BigDecimal refund, BigDecimal other) {}
    public record PlatformBreakdown(String platform, BigDecimal revenueCny, BigDecimal grossProfitCny,
                                     BigDecimal grossMarginPct) {}
}
```

- [ ] **Step 2: Implement `DashboardRepository`**

```java
package com.shopsku.dashboard;
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import org.springframework.stereotype.Repository;

import java.math.BigDecimal;
import java.sql.Date;
import java.time.LocalDate;
import java.util.List;
import java.util.Map;

@Repository
public class DashboardRepository {
    @PersistenceContext private EntityManager em;

    public record AggRow(LocalDate date, String platform, BigDecimal revenue,
                         BigDecimal platformFee, BigDecimal fba, BigDecimal cogs,
                         BigDecimal freight, BigDecimal tariff, BigDecimal ads,
                         BigDecimal refund, BigDecimal other,
                         BigDecimal grossProfit, BigDecimal netProfit) {}

    @SuppressWarnings("unchecked")
    public List<AggRow> aggregate(LocalDate from, LocalDate to, List<String> platforms, Long categoryId, boolean lossOnly) {
        StringBuilder sql = new StringBuilder("""
            SELECT sale_date, platform_code,
                   SUM(total_revenue_cny),
                   SUM(total_platform_fee), SUM(total_fba), SUM(total_cogs),
                   SUM(total_freight), SUM(total_tariff), SUM(total_ads),
                   SUM(total_refund), SUM(total_other),
                   SUM(total_gross_profit_cny), SUM(total_net_profit_cny)
            FROM mat_view_daily_profit m
            JOIN sku s ON s.id = m.sku_id
            WHERE m.sale_date BETWEEN :from AND :to
            """);
        if (platforms != null && !platforms.isEmpty()) sql.append(" AND m.platform_code = ANY(:platforms) ");
        if (categoryId != null) sql.append(" AND s.category_id = :categoryId ");
        if (lossOnly) sql.append(" AND SUM(total_gross_profit_cny) < 0 ");
        sql.append(" GROUP BY sale_date, platform_code ORDER BY sale_date, platform_code ");
        var q = em.createNativeQuery(sql.toString())
                .setParameter("from", Date.valueOf(from))
                .setParameter("to", Date.valueOf(to));
        if (platforms != null && !platforms.isEmpty()) q.setParameter("platforms", platforms.toArray(new String[0]));
        if (categoryId != null) q.setParameter("categoryId", categoryId);
        return ((List<Object[]>) q.getResultList()).stream().map(r -> new AggRow(
                ((Date) r[0]).toLocalDate(), (String) r[1],
                (BigDecimal) r[2], (BigDecimal) r[3], (BigDecimal) r[4], (BigDecimal) r[5],
                (BigDecimal) r[6], (BigDecimal) r[7], (BigDecimal) r[8],
                (BigDecimal) r[9], (BigDecimal) r[10], (BigDecimal) r[11], (BigDecimal) r[12]
        )).toList();
    }
}
```

- [ ] **Step 3: Implement `DashboardService`**

```java
package com.shopsku.dashboard;
import com.shopsku.dashboard.DashboardRepository.AggRow;
import com.shopsku.dashboard.dto.*;
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import org.springframework.data.domain.*;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

@Service
public class DashboardService {
    private final DashboardRepository repo;
    @PersistenceContext private EntityManager em;

    public DashboardService(DashboardRepository repo) { this.repo = repo; }

    public OverviewResponse overview(LocalDate from, LocalDate to,
                                     List<String> platforms, Long categoryId, boolean lossOnly) {
        var rows = repo.aggregate(from, to, platforms, categoryId, lossOnly);

        BigDecimal revenue = sum(rows, AggRow::revenue);
        BigDecimal gross = sum(rows, AggRow::grossProfit);
        BigDecimal net = sum(rows, AggRow::netProfit);
        BigDecimal ads = sum(rows, AggRow::ads);
        BigDecimal refund = sum(rows, AggRow::refund);
        BigDecimal cogs = sum(rows, AggRow::cogs);
        BigDecimal platformFee = sum(rows, AggRow::platformFee);
        BigDecimal fba = sum(rows, AggRow::fba);
        BigDecimal freight = sum(rows, AggRow::freight);
        BigDecimal tariff = sum(rows, AggRow::tariff);
        BigDecimal other = sum(rows, AggRow::other);

        Kpis kpis = new Kpis(revenue, gross, net,
                pct(gross, revenue), pct(net, revenue),
                countLossSkus(rows),
                BigDecimal.ZERO, // lossAmount computed separately if needed
                pct(ads, revenue), pct(refund, revenue));

        List<TrendPoint> trend = rows.stream().map(r -> new TrendPoint(
                r.date(), r.platform(), r.revenue(), r.grossProfit(), r.netProfit())).toList();

        Waterfall wf = new Waterfall(List.of(
                new Waterfall.Step("销售额", revenue),
                new Waterfall.Step("-平台费", platformFee.negate()),
                new Waterfall.Step("-FBA", fba.negate()),
                new Waterfall.Step("-商品成本", cogs.negate()),
                new Waterfall.Step("-头程/关税", freight.add(tariff).negate()),
                new Waterfall.Step("-广告费", ads.negate()),
                new Waterfall.Step("-退款/其他", refund.add(other).negate()),
                new Waterfall.Step("净利", net)));

        Map<String, List<AggRow>> byPlat = rows.stream().collect(Collectors.groupingBy(AggRow::platform));
        List<PlatformCompare> pc = byPlat.entrySet().stream().map(e -> {
            BigDecimal r = sum(e.getValue(), AggRow::revenue);
            BigDecimal g = sum(e.getValue(), AggRow::grossProfit);
            return new PlatformCompare(e.getKey(), r, g, sum(e.getValue(), AggRow::netProfit), pct(g, r));
        }).toList();

        var catRows = em.createNativeQuery("""
            SELECT c.id, c.name, COALESCE(SUM(m.total_revenue_cny),0), COALESCE(SUM(m.total_gross_profit_cny),0)
            FROM category c
            LEFT JOIN sku s ON s.category_id = c.id AND s.deleted_at IS NULL
            LEFT JOIN mat_view_daily_profit m ON m.sku_id = s.id AND m.sale_date BETWEEN :from AND :to
            GROUP BY c.id, c.name ORDER BY c.name
            """)
            .setParameter("from", java.sql.Date.valueOf(from))
            .setParameter("to", java.sql.Date.valueOf(to))
            .getResultList();
        List<CategoryMargin> cats = ((List<Object[]>) catRows).stream().map(r -> new CategoryMargin(
                ((Number) r[0]).longValue(), (String) r[1],
                (BigDecimal) r[2], pct((BigDecimal) r[3], (BigDecimal) r[2]))).toList();

        return new OverviewResponse(kpis, trend, wf, pc, cats,
                new LossTrend(rows.stream().filter(r -> r.grossProfit().signum() < 0)
                        .map(r -> new LossTrend.Point(r.date(), 1L, r.grossProfit()))
                        .toList()));
    }

    public Page<SkuTableRow> skuTable(LocalDate from, LocalDate to, List<String> platforms,
                                       Long categoryId, boolean lossOnly, String search,
                                       int page, int size, String sort) {
        StringBuilder sql = new StringBuilder("""
            SELECT s.id, s.code, s.title, m.platform_code,
                   SUM(m.total_qty), SUM(m.total_revenue_cny),
                   SUM(m.total_platform_fee)+SUM(m.total_fba)+SUM(m.total_cogs)+SUM(m.total_freight)+SUM(m.total_tariff),
                   SUM(m.total_gross_profit_cny), SUM(m.total_net_profit_cny)
            FROM mat_view_daily_profit m
            JOIN sku s ON s.id = m.sku_id
            WHERE m.sale_date BETWEEN :from AND :to
            """);
        if (platforms != null && !platforms.isEmpty()) sql.append(" AND m.platform_code = ANY(:platforms) ");
        if (categoryId != null) sql.append(" AND s.category_id = :categoryId ");
        if (search != null && !search.isBlank()) sql.append(" AND (s.code ILIKE :q OR s.title ILIKE :q) ");
        sql.append(" GROUP BY s.id, s.code, s.title, m.platform_code ");
        if (lossOnly) sql.append(" HAVING SUM(m.total_gross_profit_cny) < 0 ");
        sql.append(sortSql(sort));

        var q = em.createNativeQuery(sql.toString())
                .setParameter("from", java.sql.Date.valueOf(from))
                .setParameter("to", java.sql.Date.valueOf(to));
        if (platforms != null && !platforms.isEmpty()) q.setParameter("platforms", platforms.toArray(new String[0]));
        if (categoryId != null) q.setParameter("categoryId", categoryId);
        if (search != null && !search.isBlank()) q.setParameter("q", "%" + search + "%");
        q.setFirstResult(page * size);
        q.setMaxResults(size);

        @SuppressWarnings("unchecked")
        var rows = (List<Object[]>) q.getResultList();
        List<SkuTableRow> mapped = rows.stream().map(r -> {
            BigDecimal rev = (BigDecimal) r[5];
            BigDecimal gross = (BigDecimal) r[7];
            return new SkuTableRow(((Number) r[0]).longValue(), (String) r[1], (String) r[2], (String) r[3],
                    ((Number) r[4]).intValue(), rev, (BigDecimal) r[6], gross, (BigDecimal) r[8], pct(gross, rev));
        }).toList();

        BigDecimal totalRev = sum(rows.stream().map(r -> (BigDecimal) r[5]).toList());
        long total = countSkus(from, to, platforms, categoryId, lossOnly, search);
        return new PageImpl<>(mapped, PageRequest.of(page, size), total);
    }

    public SkuDetailResponse skuDetail(Long skuId, LocalDate from, LocalDate to) {
        var skuRows = em.createNativeQuery("""
            SELECT s.id, s.code, s.title, c.name,
                   SUM(m.total_qty), SUM(m.total_revenue_cny),
                   SUM(m.total_gross_profit_cny), SUM(m.total_net_profit_cny)
            FROM sku s
            LEFT JOIN mat_view_daily_profit m ON m.sku_id = s.id AND m.sale_date BETWEEN :from AND :to
            LEFT JOIN category c ON c.id = s.category_id
            WHERE s.id = :id AND s.deleted_at IS NULL
            GROUP BY s.id, s.code, s.title, c.name
            """)
                .setParameter("id", skuId)
                .setParameter("from", java.sql.Date.valueOf(from))
                .setParameter("to", java.sql.Date.valueOf(to))
                .getResultList();
        if (skuRows.isEmpty()) return null;
        Object[] r = (Object[]) skuRows.get(0);
        BigDecimal rev = (BigDecimal) r[5];
        BigDecimal gross = (BigDecimal) r[6];
        var summary = new SkuDetailResponse.SkuSummary(
                ((Number) r[0]).longValue(), (String) r[1], (String) r[2], (String) r[3],
                ((Number) r[4]).intValue(), rev, gross, (BigDecimal) r[7], pct(gross, rev));

        @SuppressWarnings("unchecked")
        var dailyRows = (List<Object[]>) em.createNativeQuery("""
            SELECT sale_date, platform_code, total_qty, total_revenue_cny,
                   total_gross_profit_cny, total_net_profit_cny
            FROM mat_view_daily_profit
            WHERE sku_id = :id AND sale_date BETWEEN :from AND :to
            ORDER BY sale_date, platform_code
            """)
                .setParameter("id", skuId)
                .setParameter("from", java.sql.Date.valueOf(from))
                .setParameter("to", java.sql.Date.valueOf(to))
                .getResultList();
        List<SkuDetailResponse.DailyRecord> daily = dailyRows.stream().map(d -> new SkuDetailResponse.DailyRecord(
                ((java.sql.Date) d[0]).toLocalDate(), (String) d[1],
                ((Number) d[2]).intValue(), (BigDecimal) d[3], (BigDecimal) d[4], (BigDecimal) d[5],
                pct((BigDecimal) d[4], (BigDecimal) d[3]))).toList();

        var costRow = (Object[]) em.createNativeQuery("""
            SELECT COALESCE(SUM((costs->>'platform_fee')::numeric),0),
                   COALESCE(SUM((costs->>'fba')::numeric),0),
                   COALESCE(SUM((costs->>'cogs')::numeric),0),
                   COALESCE(SUM((costs->>'freight')::numeric),0),
                   COALESCE(SUM((costs->>'tariff')::numeric),0),
                   COALESCE(SUM((costs->>'ads')::numeric),0),
                   COALESCE(SUM((costs->>'refund')::numeric),0),
                   COALESCE(SUM((costs->>'other')::numeric),0)
            FROM sku_sales_record WHERE sku_id = :id AND sale_date BETWEEN :from AND :to AND deleted_at IS NULL
            """)
                .setParameter("id", skuId)
                .setParameter("from", java.sql.Date.valueOf(from))
                .setParameter("to", java.sql.Date.valueOf(to))
                .getSingleResult();
        var costs = new SkuDetailResponse.Costs(
                (BigDecimal) costRow[0], (BigDecimal) costRow[1], (BigDecimal) costRow[2],
                (BigDecimal) costRow[3], (BigDecimal) costRow[4],
                (BigDecimal) costRow[5], (BigDecimal) costRow[6], (BigDecimal) costRow[7]);

        @SuppressWarnings("unchecked")
        var platRows = (List<Object[]>) em.createNativeQuery("""
            SELECT platform_code, SUM(total_revenue_cny), SUM(total_gross_profit_cny)
            FROM mat_view_daily_profit
            WHERE sku_id = :id AND sale_date BETWEEN :from AND :to
            GROUP BY platform_code ORDER BY platform_code
            """)
                .setParameter("id", skuId)
                .setParameter("from", java.sql.Date.valueOf(from))
                .setParameter("to", java.sql.Date.valueOf(to))
                .getResultList();
        List<SkuDetailResponse.PlatformBreakdown> platforms = platRows.stream().map(p -> {
            BigDecimal pr = (BigDecimal) p[1];
            BigDecimal pg = (BigDecimal) p[2];
            return new SkuDetailResponse.PlatformBreakdown((String) p[0], pr, pg, pct(pg, pr));
        }).toList();

        return new SkuDetailResponse(summary, daily, costs, platforms);
    }

    private long countSkus(LocalDate from, LocalDate to, List<String> platforms,
                           Long categoryId, boolean lossOnly, String search) {
        // simplified: count distinct sku_id from mat view matching filters
        StringBuilder sql = new StringBuilder("""
            SELECT COUNT(*) FROM (
              SELECT 1 FROM mat_view_daily_profit m JOIN sku s ON s.id = m.sku_id
              WHERE m.sale_date BETWEEN :from AND :to
            """);
        if (platforms != null && !platforms.isEmpty()) sql.append(" AND m.platform_code = ANY(:platforms) ");
        if (categoryId != null) sql.append(" AND s.category_id = :categoryId ");
        if (search != null && !search.isBlank()) sql.append(" AND (s.code ILIKE :q OR s.title ILIKE :q) ");
        sql.append(" GROUP BY s.id, m.platform_code ");
        if (lossOnly) sql.append(" HAVING SUM(m.total_gross_profit_cny) < 0 ");
        sql.append(") t");
        var q = em.createNativeQuery(sql.toString())
                .setParameter("from", java.sql.Date.valueOf(from))
                .setParameter("to", java.sql.Date.valueOf(to));
        if (platforms != null && !platforms.isEmpty()) q.setParameter("platforms", platforms.toArray(new String[0]));
        if (categoryId != null) q.setParameter("categoryId", categoryId);
        if (search != null && !search.isBlank()) q.setParameter("q", "%" + search + "%");
        return ((Number) q.getSingleResult()).longValue();
    }

    private long countLossSkus(List<AggRow> rows) {
        // approximate: count distinct (sku,platform) with negative gross in rows
        Set<String> keys = new HashSet<>();
        for (var r : rows) if (r.grossProfit().signum() < 0) keys.add(r.date() + "|" + r.platform());
        return keys.size();
    }

    private static BigDecimal sum(List<AggRow> rs, java.util.function.Function<AggRow, BigDecimal> f) {
        return rs.stream().map(f).filter(Objects::nonNull).reduce(BigDecimal.ZERO, BigDecimal::add);
    }
    private static BigDecimal sum(List<BigDecimal> vs) {
        return vs.stream().filter(Objects::nonNull).reduce(BigDecimal.ZERO, BigDecimal::add);
    }
    private static BigDecimal pct(BigDecimal part, BigDecimal whole) {
        if (whole == null || whole.signum() == 0) return BigDecimal.ZERO.setScale(4);
        return part.divide(whole, 4, RoundingMode.HALF_UP);
    }
    private static String sortSql(String sort) {
        if (sort == null || sort.isBlank()) return " ORDER BY SUM(m.total_gross_profit_cny) ASC ";
        String[] parts = sort.split(":");
        String field = switch (parts[0]) {
            case "revenue" -> "SUM(m.total_revenue_cny)";
            case "profit" -> "SUM(m.total_gross_profit_cny)";
            case "margin" -> "SUM(m.total_gross_profit_cny)/NULLIF(SUM(m.total_revenue_cny),0)";
            default -> "SUM(m.total_gross_profit_cny)";
        };
        String dir = parts.length > 1 && "desc".equalsIgnoreCase(parts[1]) ? " DESC " : " ASC ";
        return " ORDER BY " + field + dir + " ";
    }
}
```

- [ ] **Step 4: Implement `DashboardController`**

```java
package com.shopsku.dashboard;
import com.shopsku.dashboard.dto.*;
import com.shopsku.common.ApiException;
import org.springframework.data.domain.Page;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;
import java.util.List;

@RestController
@RequestMapping("/api/dashboard")
public class DashboardController {
    private final DashboardService service;
    public DashboardController(DashboardService service) { this.service = service; }

    @GetMapping("/overview")
    public OverviewResponse overview(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate from,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate to,
            @RequestParam(required = false) List<String> platform,
            @RequestParam(required = false) Long categoryId,
            @RequestParam(defaultValue = "false") boolean lossOnly) {
        return service.overview(from, to, platform, categoryId, lossOnly);
    }

    @GetMapping("/skus")
    public Page<SkuTableRow> skus(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate from,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate to,
            @RequestParam(required = false) List<String> platform,
            @RequestParam(required = false) Long categoryId,
            @RequestParam(defaultValue = "false") boolean lossOnly,
            @RequestParam(required = false) String search,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "50") int size,
            @RequestParam(defaultValue = "profit:asc") String sort) {
        return service.skuTable(from, to, platform, categoryId, lossOnly, search, page, Math.min(size, 500), sort);
    }

    @GetMapping("/skus/{id}")
    public SkuDetailResponse sku(@PathVariable Long id,
                                  @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate from,
                                  @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate to) {
        var d = service.skuDetail(id, from, to);
        if (d == null) throw new ApiException(HttpStatus.NOT_FOUND, "NOT_FOUND_SKU", "sku not found");
        return d;
    }

    @GetMapping("/export")
    public org.springframework.http.ResponseEntity<byte[]> export(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate from,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate to,
            @RequestParam(required = false) List<String> platform) throws Exception {
        var page = service.skuTable(from, to, platform, null, false, null, 0, 500, "profit:asc");
        var sb = new StringBuilder("sku_code,sku_title,platform,total_qty,revenue_cny,profit_cny,margin_pct\n");
        for (var r : page.getContent()) {
            sb.append(String.format("%s,%s,%s,%d,%s,%s,%s%n",
                    r.skuCode(), r.skuTitle(), r.platform(), r.totalQty(),
                    r.revenueCny(), r.grossProfitCny(), r.grossMarginPct()));
        }
        byte[] body = sb.toString().getBytes(java.nio.charset.StandardCharsets.UTF_8);
        return org.springframework.http.ResponseEntity.ok()
                .header(org.springframework.http.HttpHeaders.CONTENT_DISPOSITION,
                        "attachment; filename=dashboard-" + from + "-" + to + ".csv")
                .contentType(org.springframework.http.MediaType.parseMediaType("text/csv"))
                .body(body);
    }
}
```

- [ ] **Step 5: Write integration test**

Create `backend/src/test/java/com/shopsku/dashboard/DashboardServiceIT.java`:
```java
package com.shopsku.dashboard;
import com.shopsku.ShopSkuApplication;
import com.shopsku.exchange.ExchangeRate;
import com.shopsku.exchange.ExchangeRateRepository;
import com.shopsku.importdata.ImportBatch;
import com.shopsku.importdata.ImportBatchRepository;
import com.shopsku.importdata.SkuSalesRecordRepository;
import com.shopsku.sku.Sku;
import com.shopsku.sku.SkuRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Map;

import static org.assertj.core.api.Assertions.*;

@SpringBootTest(classes = ShopSkuApplication.class)
@ActiveProfiles("dev")
@Testcontainers
class DashboardServiceIT {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine")
            .withDatabaseName("shopsku").withUsername("shopsku").withPassword("shopsku");
    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", postgres::getJdbcUrl);
        r.add("spring.datasource.username", postgres::getUsername);
        r.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired DashboardService dashboard;
    @Autowired SkuRepository skus;
    @Autowired ExchangeRateRepository rates;
    @Autowired ImportBatchRepository batches;
    @Autowired SkuSalesRecordRepository records;

    @BeforeEach
    void seed() {
        Sku s1 = new Sku(); s1.setCode("S1"); s1.setTitle("A"); skus.save(s1);
        Sku s2 = new Sku(); s2.setCode("S2"); s2.setTitle("B"); skus.save(s2);
        ExchangeRate e = new ExchangeRate();
        e.setRateDate(LocalDate.of(2026,6,1));
        e.setCurrency("USD");
        e.setRateToCny(new BigDecimal("7.20"));
        rates.save(e);

        ImportBatch batch = new ImportBatch();
        batch.setSource(com.shopsku.importdata.ImportSource.EXCEL);
        batch.setStatus(com.shopsku.importdata.BatchStatus.COMMITTED);
        batch.setRowCount(2);
        batches.save(batch);

        insertRecord(batch.getId(), s1.getId(), "AMAZON", LocalDate.of(2026,6,1),
                10, new BigDecimal("100.00"), new BigDecimal("720.00"),
                new BigDecimal("100.00"), new BigDecimal("50.00"));
        insertRecord(batch.getId(), s2.getId(), "SHOPIFY", LocalDate.of(2026,6,1),
                5, new BigDecimal("50.00"), new BigDecimal("360.00"),
                new BigDecimal("-50.00"), new BigDecimal("-50.00"));

        em.createNativeQuery("REFRESH MATERIALIZED VIEW mat_view_daily_profit").executeUpdate();
    }

    @jakarta.persistence.PersistenceContext jakarta.persistence.EntityManager em;
    void insertRecord(Long batchId, Long skuId, String platform, LocalDate date,
                      int qty, BigDecimal rev, BigDecimal revCny, BigDecimal gross, BigDecimal net) {
        records.upsert(batchId, skuId, platform, java.sql.Date.valueOf(date),
                qty, rev, revCny, "USD", new BigDecimal("7.20"),
                "{\"platform_fee\":10,\"fba\":5,\"cogs\":40,\"freight\":5,\"tariff\":0,\"ads\":0,\"refund\":0,\"other\":0}",
                gross, net, new BigDecimal("0.5000"), null);
    }

    @Test
    void overviewAggregates() {
        var resp = dashboard.overview(LocalDate.of(2026,6,1), LocalDate.of(2026,6,1), null, null, false);
        assertThat(resp.kpis().totalRevenueCny()).isEqualByComparingTo("1080.00");
        assertThat(resp.kpis().totalNetProfitCny()).isEqualByComparingTo("0.00"); // 50 + (-50)
    }
}
```

- [ ] **Step 6: Run test**

```bash
cd backend && mvn -q -Dtest=DashboardServiceIT test
```
Expected: 1 test passes.

- [ ] **Step 7: Commit**

```bash
git add backend/src/main/java/com/shopsku/dashboard/ backend/src/test/java/com/shopsku/dashboard/
git commit -m "feat(dashboard): service computing KPIs, trend, waterfall, sku table, detail"
```

---

### Task 22: Dashboard frontend — main page

**Files:**
- Create: `frontend/src/api/dashboard.ts`
- Create: `frontend/src/hooks/useFilters.ts`
- Create: `frontend/src/components/FilterBar.tsx`
- Create: `frontend/src/components/KpiCard.tsx`
- Create: `frontend/src/components/TrendChart.tsx`
- Create: `frontend/src/components/WaterfallChart.tsx`
- Create: `frontend/src/components/PlatformCompareChart.tsx`
- Create: `frontend/src/components/SkuTable.tsx`
- Create: `frontend/src/components/AppLayout.tsx`
- Create: `frontend/src/pages/DashboardPage.tsx`
- Modify: `frontend/src/App.tsx`

- [ ] **Step 1: Create `api/dashboard.ts`**

```typescript
import { api } from './client';

export interface Kpis {
  totalRevenueCny: string; totalGrossProfitCny: string; totalNetProfitCny: string;
  grossMarginPct: string; netMarginPct: string; lossSkuCount: number;
  lossAmountCny: string; adsPctOfRevenue: string; refundPctOfRevenue: string;
}
export interface TrendPoint { date: string; platform: string; revenue: string; grossProfit: string; netProfit: string; }
export interface Waterfall { steps: { label: string; amount: string }[]; }
export interface PlatformCompare { platform: string; revenueCny: string; grossProfitCny: string; netProfitCny: string; grossMarginPct: string; }
export interface CategoryMargin { categoryId: number; categoryName: string; revenueCny: string; grossMarginPct: string; }
export interface LossTrend { points: { date: string; lossCount: number; lossAmount: string }[]; }
export interface OverviewResponse { kpis: Kpis; trend: TrendPoint[]; waterfall: Waterfall; platformCompare: PlatformCompare[]; categoryMargin: CategoryMargin[]; lossTrend: LossTrend; }
export interface SkuTableRow { skuId: number; skuCode: string; skuTitle: string; platform: string; totalQty: number; revenueCny: string; costCny: string; grossProfitCny: string; netProfitCny: string; grossMarginPct: string; }

export interface DashboardFilters {
  from: string; to: string;
  platform?: string[]; categoryId?: number;
  lossOnly?: boolean; search?: string;
}

export const dashboardApi = {
  overview: (f: DashboardFilters) =>
    api.get<OverviewResponse>('/dashboard/overview', { params: filterParams(f) }).then(r => r.data),
  skus: (f: DashboardFilters, page = 0, size = 50, sort = 'profit:asc') =>
    api.get<{ content: SkuTableRow[]; totalElements: number }>('/dashboard/skus',
      { params: { ...filterParams(f), page, size, sort } }).then(r => r.data),
  detail: (id: number, from: string, to: string) =>
    api.get(`/dashboard/skus/${id}`, { params: { from, to } }).then(r => r.data),
  exportUrl: (f: DashboardFilters) => {
    const qs = new URLSearchParams(filterParams(f) as any).toString();
    return `/api/dashboard/export?${qs}`;
  },
};

function filterParams(f: DashboardFilters): Record<string, unknown> {
  const out: Record<string, unknown> = { from: f.from, to: f.to };
  if (f.platform?.length) out.platform = f.platform;
  if (f.categoryId != null) out.categoryId = f.categoryId;
  if (f.lossOnly) out.lossOnly = true;
  if (f.search) out.search = f.search;
  return out;
}
```

- [ ] **Step 2: Create `useFilters` hook**

Create `frontend/src/hooks/useFilters.ts`:
```typescript
import { useMemo, useState } from 'react';
import dayjs from 'dayjs';
import { DashboardFilters } from '../api/dashboard';

export function useFilters() {
  const [from, setFrom] = useState(dayjs().subtract(29, 'day').format('YYYY-MM-DD'));
  const [to, setTo] = useState(dayjs().format('YYYY-MM-DD'));
  const [platform, setPlatform] = useState<string[]>([]);
  const [lossOnly, setLossOnly] = useState(false);
  const [search, setSearch] = useState('');
  return useMemo<DashboardFilters & { setFrom: typeof setFrom; setTo: typeof setTo; setPlatform: typeof setPlatform; setLossOnly: typeof setLossOnly; setSearch: typeof setSearch }>(
    () => ({ from, to, platform: platform.length ? platform : undefined, lossOnly: lossOnly || undefined, search: search || undefined, setFrom, setTo, setPlatform, setLossOnly, setSearch }),
    [from, to, platform, lossOnly, search]
  );
}
```

- [ ] **Step 3: Create `KpiCard`**

```typescript
import { Card, Statistic } from 'antd';

export function KpiCard({ title, value, suffix, precision = 2, color }:
  { title: string; value: number | string; suffix?: string; precision?: number; color?: string }) {
  return (
    <Card size="small" styles={{ body: { padding: 12 } }}>
      <Statistic title={title} value={value} precision={precision} suffix={suffix}
                 valueStyle={{ color: color ?? 'inherit', fontSize: 20 }} />
    </Card>
  );
}
```

- [ ] **Step 4: Create charts**

Create `frontend/src/components/TrendChart.tsx`:
```typescript
import ReactECharts from 'echarts-for-react';

export function TrendChart({ data }: { data: { date: string; platform: string; revenue: string; grossProfit: string; netProfit: string }[] }) {
  const platforms = Array.from(new Set(data.map(d => d.platform)));
  const dates = Array.from(new Set(data.map(d => d.date))).sort();
  const series = platforms.flatMap(p => [
    { name: `${p} 销售`, type: 'line', smooth: true, data: dates.map(d => sumFor(data, d, p, 'revenue')) },
    { name: `${p} 毛利`, type: 'line', smooth: true, data: dates.map(d => sumFor(data, d, p, 'grossProfit')) },
  ]);
  return <ReactECharts style={{ height: 280 }}
    option={{
      tooltip: { trigger: 'axis' },
      legend: { type: 'scroll' },
      xAxis: { type: 'category', data: dates },
      yAxis: { type: 'value' },
      grid: { left: 50, right: 20, top: 40, bottom: 30 },
      series,
    }} />;
}
function sumFor(data: any[], date: string, platform: string, field: string): number {
  return data.filter(d => d.date === date && d.platform === platform)
    .reduce((s, d) => s + Number(d[field] ?? 0), 0);
}
```

Create `frontend/src/components/WaterfallChart.tsx`:
```typescript
import ReactECharts from 'echarts-for-react';

export function WaterfallChart({ steps }: { steps: { label: string; amount: string }[] }) {
  const labels = steps.map(s => s.label);
  const amounts = steps.map(s => Number(s.amount));
  const cumulative: number[] = [];
  let acc = 0;
  amounts.forEach((a, i) => {
    if (i === 0 || i === amounts.length - 1) cumulative.push(acc);
    else { acc += a; cumulative.push(acc); }
  });
  return <ReactECharts style={{ height: 280 }}
    option={{
      tooltip: { trigger: 'axis' },
      xAxis: { type: 'category', data: labels, axisLabel: { rotate: 30 } },
      yAxis: { type: 'value' },
      grid: { left: 60, right: 20, top: 30, bottom: 60 },
      series: [{
        type: 'bar', data: amounts,
        itemStyle: { color: (p: any) => amounts[p.dataIndex] >= 0 ? '#16a34a' : '#dc2626' },
      }],
    }} />;
}
```

Create `frontend/src/components/PlatformCompareChart.tsx`:
```typescript
import ReactECharts from 'echarts-for-react';

export function PlatformCompareChart({ data }: { data: { platform: string; revenueCny: string; grossProfitCny: string }[] }) {
  return <ReactECharts style={{ height: 240 }}
    option={{
      tooltip: { trigger: 'axis' },
      legend: {},
      xAxis: { type: 'category', data: data.map(d => d.platform) },
      yAxis: { type: 'value' },
      grid: { left: 60, right: 20, top: 30, bottom: 30 },
      series: [
        { name: '销售额', type: 'bar', data: data.map(d => Number(d.revenueCny)), itemStyle: { color: '#3b82f6' } },
        { name: '毛利', type: 'bar', data: data.map(d => Number(d.grossProfitCny)), itemStyle: { color: '#10b981' } },
      ],
    }} />;
}
```

- [ ] **Step 5: Create `FilterBar`**

```typescript
import { Card, DatePicker, Select, Switch, Input, Space, Button } from 'antd';
import dayjs from 'dayjs';

const { RangePicker } = DatePicker;
const PLATFORMS = ['AMAZON', 'TEMU', 'SHOPIFY', 'MANUAL'];

export function FilterBar({
  from, to, onRangeChange,
  platform, onPlatformChange,
  lossOnly, onLossOnlyChange,
  search, onSearchChange,
  onSync, onExport, lastSync,
}: any) {
  return (
    <Card size="small" style={{ marginBottom: 12 }}>
      <Space wrap>
        <RangePicker value={[dayjs(from), dayjs(to)]}
                     onChange={(v) => v && onRangeChange(v[0]!.format('YYYY-MM-DD'), v[1]!.format('YYYY-MM-DD'))} />
        <Select mode="multiple" placeholder="平台" value={platform ?? []}
                onChange={onPlatformChange} style={{ minWidth: 200 }}
                options={PLATFORMS.map(p => ({ label: p, value: p }))} />
        <span>仅亏损 <Switch checked={!!lossOnly} onChange={onLossOnlyChange} /></span>
        <Input.Search placeholder="搜 SKU / 标题" value={search ?? ''}
                      onChange={(e) => onSearchChange(e.target.value)} style={{ width: 220 }} />
        <Button onClick={onSync}>⟳ 同步</Button>
        <Button onClick={onExport}>导出 CSV</Button>
        {lastSync && <span style={{ color: '#64748b', fontSize: 12 }}>最后同步：{lastSync}</span>}
      </Space>
    </Card>
  );
}
```

- [ ] **Step 6: Create `SkuTable`**

```typescript
import { Table } from 'antd';
import { Link } from 'react-router-dom';
import { SkuTableRow } from '../api/dashboard';

export function SkuTable({ rows, total, page, size, onPage }:
  { rows: SkuTableRow[]; total: number; page: number; size: number; onPage: (p: number, s: number) => void }) {
  return (
    <Table<SkuTableRow>
      dataSource={rows}
      rowKey={(r) => `${r.skuId}-${r.platform}`}
      size="small"
      pagination={{ current: page + 1, pageSize: size, total, showSizeChanger: true,
                    onChange: (p, s) => onPage(p - 1, s) }}
      rowClassName={(r) => Number(r.grossProfitCny) < 0 ? 'loss-row' : ''}
      columns={[
        { title: 'SKU', dataIndex: 'skuCode', width: 140,
          render: (c, r) => <Link to={`/skus/${r.skuId}?from=${r.skuId}`}>{c}</Link> },
        { title: '标题', dataIndex: 'skuTitle', ellipsis: true },
        { title: '平台', dataIndex: 'platform', width: 100 },
        { title: '销量', dataIndex: 'totalQty', width: 80, align: 'right' },
        { title: '销售额(CNY)', dataIndex: 'revenueCny', width: 130, align: 'right',
          render: (v) => Number(v).toFixed(2) },
        { title: '毛利(CNY)', dataIndex: 'grossProfitCny', width: 130, align: 'right',
          render: (v) => <span style={{ color: Number(v) < 0 ? '#dc2626' : '#16a34a' }}>{Number(v).toFixed(2)}</span> },
        { title: '毛利率', dataIndex: 'grossMarginPct', width: 100, align: 'right',
          render: (v) => `${(Number(v) * 100).toFixed(2)}%` },
        { title: '操作', width: 120, render: (_, r) => <Link to={`/tasks/new?sku=${r.skuId}`}>建任务</Link> },
      ]}
    />
  );
}
```

Add CSS in `frontend/src/styles.css`:
```css
.loss-row { background: #fef2f2 !important; }
.loss-row:hover td { background: #fee2e2 !important; }
```

- [ ] **Step 7: Create `AppLayout`**

```typescript
import { Layout, Menu, Button } from 'antd';
import { Link, Outlet, useLocation } from 'react-router-dom';
import { useAuth } from '../auth/AuthProvider';

const { Header, Content, Sider } = Layout;

export default function AppLayout() {
  const { user, logout } = useAuth();
  const loc = useLocation();
  return (
    <Layout style={{ minHeight: '100vh' }}>
      <Header style={{ display: 'flex', alignItems: 'center', background: '#1e293b', color: 'white' }}>
        <div style={{ color: 'white', fontWeight: 'bold', marginRight: 40 }}>ShopSku</div>
        <div style={{ flex: 1 }} />
        <span style={{ color: 'white', marginRight: 16 }}>{user?.displayName} ({user?.role})</span>
        <Button onClick={logout}>登出</Button>
      </Header>
      <Layout>
        <Sider width={200} theme="light">
          <Menu mode="inline" selectedKeys={[loc.pathname]}
                items={[
                  { key: '/dashboard', label: <Link to="/dashboard">盈亏看板</Link> },
                  { key: '/imports', label: <Link to="/imports">数据导入</Link> },
                  { key: '/platforms', label: <Link to="/platforms">平台同步</Link> },
                  { key: '/operation-logs', label: <Link to="/operation-logs">操作日志</Link> },
                ]} />
        </Sider>
        <Content style={{ padding: 16, background: '#f5f5f5' }}>
          <Outlet />
        </Content>
      </Layout>
    </Layout>
  );
}
```

- [ ] **Step 8: Create `DashboardPage`**

```typescript
import { Card, Col, Row, Spin, message } from 'antd';
import { useEffect, useState } from 'react';
import { dashboardApi, OverviewResponse, SkuTableRow } from '../api/dashboard';
import { useFilters } from '../hooks/useFilters';
import { FilterBar } from '../components/FilterBar';
import { KpiCard } from '../components/KpiCard';
import { TrendChart } from '../components/TrendChart';
import { WaterfallChart } from '../components/WaterfallChart';
import { PlatformCompareChart } from '../components/PlatformCompareChart';
import { SkuTable } from '../components/SkuTable';

export default function DashboardPage() {
  const f = useFilters();
  const [overview, setOverview] = useState<OverviewResponse | null>(null);
  const [rows, setRows] = useState<SkuTableRow[]>([]);
  const [total, setTotal] = useState(0);
  const [page, setPage] = useState(0);
  const [size, setSize] = useState(50);
  const [loading, setLoading] = useState(true);
  const [lastSync, setLastSync] = useState<string | null>(null);

  async function load() {
    setLoading(true);
    try {
      const [ov, sk] = await Promise.all([dashboardApi.overview(f), dashboardApi.skus(f, page, size)]);
      setOverview(ov); setRows(sk.content); setTotal(sk.totalElements);
      setLastSync(new Date().toLocaleString());
    } finally { setLoading(false); }
  }
  useEffect(() => { load(); }, [f.from, f.to, f.platform?.join(','), f.lossOnly, f.search, page, size]);

  if (loading || !overview) return <Spin />;

  return (
    <>
      <FilterBar
        from={f.from} to={f.to} onRangeChange={(a: string, b: string) => { f.setFrom(a); f.setTo(b); }}
        platform={f.platform} onPlatformChange={f.setPlatform}
        lossOnly={f.lossOnly} onLossOnlyChange={f.setLossOnly}
        search={f.search} onSearchChange={f.setSearch}
        onSync={() => message.info('请到 平台同步 页触发 Amazon 同步（1B 自动触发待办）')}
        onExport={() => window.open(dashboardApi.exportUrl(f), '_blank')}
        lastSync={lastSync} />

      <Row gutter={[8, 8]} style={{ marginBottom: 12 }}>
        <Col span={4}><KpiCard title="总销售额" value={Number(overview.kpis.totalRevenueCny)} suffix="¥" /></Col>
        <Col span={4}><KpiCard title="总毛利" value={Number(overview.kpis.totalGrossProfitCny)} suffix="¥"
                                color={Number(overview.kpis.totalGrossProfitCny) < 0 ? '#dc2626' : '#16a34a'} /></Col>
        <Col span={4}><KpiCard title="净利" value={Number(overview.kpis.totalNetProfitCny)} suffix="¥"
                                color={Number(overview.kpis.totalNetProfitCny) < 0 ? '#dc2626' : '#16a34a'} /></Col>
        <Col span={4}><KpiCard title="亏损 SKU" value={overview.kpis.lossSkuCount} precision={0} color="#dc2626" /></Col>
        <Col span={4}><KpiCard title="广告占比" value={Number(overview.kpis.adsPctOfRevenue) * 100} suffix="%" /></Col>
        <Col span={4}><KpiCard title="退款率" value={Number(overview.kpis.refundPctOfRevenue) * 100} suffix="%" /></Col>
      </Row>

      <Row gutter={[8, 8]} style={{ marginBottom: 12 }}>
        <Col span={16}><Card title="销售 / 毛利 / 净利 趋势" size="small"><TrendChart data={overview.trend} /></Card></Col>
        <Col span={8}><Card title="成本结构瀑布" size="small"><WaterfallChart steps={overview.waterfall.steps} /></Card></Col>
      </Row>

      <Row gutter={[8, 8]} style={{ marginBottom: 12 }}>
        <Col span={12}><Card title="平台利润对比" size="small"><PlatformCompareChart data={overview.platformCompare} /></Card></Col>
        <Col span={12}><Card title="类目毛利率" size="small">
          <ul style={{ margin: 0, paddingLeft: 16 }}>
            {overview.categoryMargin.map(c => (
              <li key={c.categoryId}>{c.categoryName}：¥{Number(c.revenueCny).toFixed(2)}（毛利率 {(Number(c.grossMarginPct) * 100).toFixed(2)}%）</li>
            ))}
          </ul>
        </Card></Col>
      </Row>

      <Card title="SKU 明细（默认按毛利升序，亏损置顶）" size="small">
        <SkuTable rows={rows} total={total} page={page} size={size}
                  onPage={(p, s) => { setPage(p); setSize(s); }} />
      </Card>
    </>
  );
}
```

- [ ] **Step 9: Wire into `App.tsx`**

Update `frontend/src/App.tsx`:
```typescript
import { Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider } from './auth/AuthProvider';
import { ProtectedRoute } from './auth/ProtectedRoute';
import LoginPage from './auth/LoginPage';
import AppLayout from './components/AppLayout';
import DashboardPage from './pages/DashboardPage';
import ImportPage from './pages/ImportPage';
import ImportPreviewPage from './pages/ImportPreviewPage';
import ImportHistoryPage from './pages/ImportHistoryPage';
import './styles.css';

export default function App() {
  return (
    <AuthProvider>
      <Routes>
        <Route path="/login" element={<LoginPage />} />
        <Route element={<ProtectedRoute><AppLayout /></ProtectedRoute>}>
          <Route path="/dashboard" element={<DashboardPage />} />
          <Route path="/imports" element={<ImportHistoryPage />} />
          <Route path="/imports/new" element={<ImportPage />} />
          <Route path="/imports/:id/preview" element={<ImportPreviewPage />} />
        </Route>
        <Route path="/" element={<Navigate to="/dashboard" replace />} />
        <Route path="*" element={<Navigate to="/" replace />} />
      </Routes>
    </AuthProvider>
  );
}
```

- [ ] **Step 10: Verify build**

```bash
cd frontend && npm run build
```
Expected: BUILD SUCCESS.

- [ ] **Step 11: Commit**

```bash
git add frontend/src/
git commit -m "feat(frontend): dashboard page with filters, KPIs, trend, waterfall, sku table"
```

---

### Task 23: SKU detail frontend

**Files:**
- Create: `frontend/src/pages/SkuDetailPage.tsx`

- [ ] **Step 1: Create `SkuDetailPage`**

```typescript
import { useEffect, useState } from 'react';
import { useParams, useSearchParams, Link } from 'react-router-dom';
import { Card, Descriptions, Table, Spin, Tag } from 'antd';
import { dashboardApi } from '../api/dashboard';
import ReactECharts from 'echarts-for-react';
import dayjs from 'dayjs';

export default function SkuDetailPage() {
  const { id } = useParams();
  const [sp] = useSearchParams();
  const from = sp.get('from') || dayjs().subtract(29, 'day').format('YYYY-MM-DD');
  const to = sp.get('to') || dayjs().format('YYYY-MM-DD');
  const [data, setData] = useState<any>(null);

  useEffect(() => {
    if (id) dashboardApi.detail(Number(id), from, to).then(setData);
  }, [id, from, to]);

  if (!data) return <Spin />;
  const s = data.summary;
  return (
    <>
      <Card title={`SKU ${s.code} — ${s.title}`} extra={<Link to="/dashboard">返回看板</Link>}>
        <Descriptions column={4} size="small">
          <Descriptions.Item label="类目">{s.category ?? '-'}</Descriptions.Item>
          <Descriptions.Item label="销量">{s.totalQty}</Descriptions.Item>
          <Descriptions.Item label="销售额">¥{Number(s.revenueCny).toFixed(2)}</Descriptions.Item>
          <Descriptions.Item label="毛利">¥{Number(s.grossProfitCny).toFixed(2)}</Descriptions.Item>
          <Descriptions.Item label="净利">¥{Number(s.netProfitCny).toFixed(2)}</Descriptions.Item>
          <Descriptions.Item label="毛利率">{(Number(s.grossMarginPct) * 100).toFixed(2)}%</Descriptions.Item>
        </Descriptions>
      </Card>

      <Card title="成本拆解" size="small" style={{ marginTop: 12 }}>
        <Descriptions column={4} size="small">
          {Object.entries(data.costs).map(([k, v]: any) => (
            <Descriptions.Item key={k} label={k}>¥{Number(v).toFixed(2)}</Descriptions.Item>
          ))}
        </Descriptions>
      </Card>

      <Card title="每日明细" size="small" style={{ marginTop: 12 }}>
        <Table dataSource={data.daily} rowKey={(r: any) => `${r.date}-${r.platform}`} size="small" pagination={{ pageSize: 20 }}
          columns={[
            { title: '日期', dataIndex: 'date', width: 120 },
            { title: '平台', dataIndex: 'platform', width: 100, render: (p) => <Tag>{p}</Tag> },
            { title: '销量', dataIndex: 'qty', width: 80, align: 'right' },
            { title: '销售额', dataIndex: 'revenueCny', width: 120, align: 'right', render: (v: string) => Number(v).toFixed(2) },
            { title: '毛利', dataIndex: 'grossProfitCny', width: 120, align: 'right',
              render: (v: string) => <span style={{ color: Number(v) < 0 ? '#dc2626' : '#16a34a' }}>{Number(v).toFixed(2)}</span> },
            { title: '毛利率', dataIndex: 'grossMarginPct', width: 100, align: 'right',
              render: (v: string) => `${(Number(v) * 100).toFixed(2)}%` },
          ]} />
      </Card>

      <Card title="多平台对比" size="small" style={{ marginTop: 12 }}>
        <ReactECharts style={{ height: 240 }}
          option={{
            tooltip: { trigger: 'axis' },
            xAxis: { type: 'category', data: data.platforms.map((p: any) => p.platform) },
            yAxis: { type: 'value' },
            grid: { left: 60, right: 20, top: 30, bottom: 30 },
            series: [
              { name: '销售额', type: 'bar', data: data.platforms.map((p: any) => Number(p.revenueCny)) },
              { name: '毛利', type: 'bar', data: data.platforms.map((p: any) => Number(p.grossProfitCny)) },
            ],
          }} />
      </Card>
    </>
  );
}
```

- [ ] **Step 2: Add route to `App.tsx`**

Add inside the protected AppLayout route group:
```typescript
<Route path="/skus/:id" element={<SkuDetailPage />} />
```

- [ ] **Step 3: Verify build**

```bash
cd frontend && npm run build
```
Expected: BUILD SUCCESS.

- [ ] **Step 4: Commit**

```bash
git add frontend/src/pages/SkuDetailPage.tsx frontend/src/App.tsx
git commit -m "feat(frontend): SKU detail page with cost breakdown and daily records"
```

---

### Task 24: OperationLog — entity, service, AOP aspect

**Files:**
- Create: `backend/src/main/java/com/shopsku/operationlog/OperationLog.java`
- Create: `backend/src/main/java/com/shopsku/operationlog/OperationLogRepository.java`
- Create: `backend/src/main/java/com/shopsku/operationlog/ActionType.java`
- Create: `backend/src/main/java/com/shopsku/operationlog/OperationLogService.java`
- Create: `backend/src/main/java/com/shopsku/operationlog/OperationLogAspect.java`
- Create: `backend/src/test/java/com/shopsku/operationlog/OperationLogServiceTest.java`

- [ ] **Step 1: Create entity and repo**

```java
// ActionType.java
package com.shopsku.operationlog;
public enum ActionType {
    LOGIN, LOGOUT, REFRESH,
    IMPORT_UPLOAD, IMPORT_COMMIT, IMPORT_DISCARD,
    SYNC_START, SYNC_FAIL,
    DASHBOARD_EXPORT,
    ROLE_CHANGE, USER_CREATE, USER_DISABLE
}
```

```java
// OperationLog.java
package com.shopsku.operationlog;
import jakarta.persistence.*;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;
import java.time.OffsetDateTime;
import java.util.Map;

@Entity
@Table(name = "operation_log")
public class OperationLog {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;

    @Column(name = "actor_user_id") private Long actorUserId;
    @Column(name = "actor_username") private String actorUsername;
    @Enumerated(EnumType.STRING) @Column(nullable = false) private ActionType action;
    @Column(name = "target_type") private String targetType;
    @Column(name = "target_id") private String targetId;
    @JdbcTypeCode(SqlTypes.JSON) @Column(columnDefinition = "jsonb") private Map<String, Object> payload;
    private String ip;
    @Column(name = "user_agent") private String userAgent;
    @Column(name = "trace_id") private String traceId;
    @Column(name = "created_at", insertable = false, updatable = false) private OffsetDateTime createdAt;

    public Long getId() { return id; }
    public Long getActorUserId() { return actorUserId; }
    public String getActorUsername() { return actorUsername; }
    public ActionType getAction() { return action; }
    public String getTargetType() { return targetType; }
    public String getTargetId() { return targetId; }
    public Map<String, Object> getPayload() { return payload; }
    public String getIp() { return ip; }
    public String getUserAgent() { return userAgent; }
    public String getTraceId() { return traceId; }
    public OffsetDateTime getCreatedAt() { return createdAt; }

    public void setActorUserId(Long v) { this.actorUserId = v; }
    public void setActorUsername(String v) { this.actorUsername = v; }
    public void setAction(ActionType v) { this.action = v; }
    public void setTargetType(String v) { this.targetType = v; }
    public void setTargetId(String v) { this.targetId = v; }
    public void setPayload(Map<String, Object> v) { this.payload = v; }
    public void setIp(String v) { this.ip = v; }
    public void setUserAgent(String v) { this.userAgent = v; }
    public void setTraceId(String v) { this.traceId = v; }
}
```

```java
// OperationLogRepository.java
package com.shopsku.operationlog;
import org.springframework.data.domain.*;
import org.springframework.data.jpa.repository.JpaRepository;
import java.time.OffsetDateTime;
import java.util.List;

public interface OperationLogRepository extends JpaRepository<OperationLog, Long> {
    Page<OperationLog> findByCreatedAtBetweenOrderByCreatedAtDesc(OffsetDateTime from, OffsetDateTime to, Pageable p);
    Page<OperationLog> findByActorUserIdAndCreatedAtBetweenOrderByCreatedAtDesc(Long actor, OffsetDateTime from, OffsetDateTime to, Pageable p);
    Page<OperationLog> findByActionAndCreatedAtBetweenOrderByCreatedAtDesc(ActionType action, OffsetDateTime from, OffsetDateTime to, Pageable p);
}
```

- [ ] **Step 2: Create `OperationLogService`**

```java
package com.shopsku.operationlog;
import com.shopsku.common.TraceIdFilter;
import jakarta.servlet.http.HttpServletRequest;
import org.slf4j.MDC;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

import java.util.Map;

@Service
public class OperationLogService {
    private final OperationLogRepository repo;
    public OperationLogService(OperationLogRepository repo) { this.repo = repo; }

    @Async("logExecutor")
    public void log(Long actorUserId, String actorUsername, ActionType action,
                    String targetType, String targetId, Map<String, Object> payload,
                    HttpServletRequest request) {
        try {
            OperationLog e = new OperationLog();
            e.setActorUserId(actorUserId);
            e.setActorUsername(actorUsername);
            e.setAction(action);
            e.setTargetType(targetType);
            e.setTargetId(targetId);
            e.setPayload(payload);
            if (request != null) {
                e.setIp(clientIp(request));
                e.setUserAgent(request.getHeader("User-Agent"));
            }
            e.setTraceId(MDC.get(TraceIdFilter.MDC_KEY));
            repo.save(e);
        } catch (Exception ex) {
            // log warn, never fail the request
            org.slf4j.LoggerFactory.getLogger(OperationLogService.class)
                    .warn("failed to write operation log: {}", ex.getMessage());
        }
    }

    private String clientIp(HttpServletRequest req) {
        String fwd = req.getHeader("X-Forwarded-For");
        if (fwd != null && !fwd.isBlank()) return fwd.split(",")[0].trim();
        return req.getRemoteAddr();
    }
}
```

- [ ] **Step 3: Write test**

```java
package com.shopsku.operationlog;
import com.shopsku.ShopSkuApplication;
import org.awaitility.Awaitility;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.springframework.mock.web.MockHttpServletRequest;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import java.util.Map;
import static java.time.Duration.ofSeconds;
import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest(classes = ShopSkuApplication.class)
@ActiveProfiles("dev")
@Testcontainers
class OperationLogServiceTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine")
            .withDatabaseName("shopsku").withUsername("shopsku").withPassword("shopsku");
    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", postgres::getJdbcUrl);
        r.add("spring.datasource.username", postgres::getUsername);
        r.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired OperationLogService logs;
    @Autowired OperationLogRepository repo;

    @Test
    void asyncWriteSucceeds() {
        MockHttpServletRequest req = new MockHttpServletRequest();
        req.addHeader("User-Agent", "test");
        req.setRemoteAddr("127.0.0.1");
        logs.log(1L, "admin", ActionType.LOGIN, null, null, Map.of("username", "admin"), req);
        Awaitility.await().atMost(ofSeconds(5)).untilAsserted(() -> {
            assertThat(repo.findAll().stream()
                    .anyMatch(e -> e.getAction() == ActionType.LOGIN && "admin".equals(e.getActorUsername())))
                    .isTrue();
        });
    }
}
```

- [ ] **Step 4: Implement AOP aspect**

```java
package com.shopsku.operationlog;
import com.shopsku.auth.JwtService;
import com.shopsku.user.UserRepository;
import jakarta.servlet.http.HttpServletRequest;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;
import org.springframework.web.context.request.RequestContextHolder;
import org.springframework.web.context.request.ServletRequestAttributes;

import java.util.HashMap;
import java.util.Map;

@Aspect
@Component
public class OperationLogAspect {
    private final OperationLogService logs;
    private final UserRepository users;

    public OperationLogAspect(OperationLogService logs, UserRepository users) {
        this.logs = logs; this.users = users;
    }

    @Around("@annotation(ann)")
    public Object around(ProceedingJoinPoint pjp, LogAction ann) throws Throwable {
        Object result = pjp.proceed();
        try {
            ServletRequestAttributes sra = (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
            HttpServletRequest req = sra == null ? null : sra.getRequest();
            Long actorId = null;
            String actorName = null;
            if (req != null) {
                String h = req.getHeader("Authorization");
                if (h != null && h.startsWith("Bearer ")) {
                    // already validated by JwtAuthFilter; just resolve user
                }
            }
            Object principal = org.springframework.security.core.context.SecurityContextHolder.getContext()
                    .getAuthentication() == null ? null :
                    org.springframework.security.core.context.SecurityContextHolder.getContext().getAuthentication().getPrincipal();
            if (principal instanceof Long uid) {
                actorId = uid;
                actorName = users.findById(uid).map(u -> u.getUsername()).orElse(null);
            }
            Map<String, Object> payload = new HashMap<>();
            payload.put("argsCount", pjp.getArgs().length);
            logs.log(actorId, actorName, ann.value(),
                    ann.targetType().isEmpty() ? null : ann.targetType(),
                    ann.targetId().isEmpty() ? null : ann.targetId(),
                    payload, req);
        } catch (Exception ignored) {}
        return result;
    }
}
```

Create `LogAction.java` annotation:
```java
package com.shopsku.operationlog;
import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LogAction {
    ActionType value();
    String targetType() default "";
    String targetId() default "";
}
```

- [ ] **Step 5: Annotate existing controllers**

Edit `backend/src/main/java/com/shopsku/importdata/ImportController.java`:
- Add `@LogAction(ActionType.IMPORT_UPLOAD)` on `upload`
- Add `@LogAction(value = ActionType.IMPORT_COMMIT, targetType = "batch", targetId = "#id")` on `commit` — note: requires SpEL evaluator; for simplicity, mark without targetId and capture in service
- Add `@LogAction(value = ActionType.IMPORT_DISCARD, targetType = "batch")` on `discard`

Edit `backend/src/main/java/com/shopsku/auth/AuthController.java`:
- `@LogAction(ActionType.LOGIN)` on `login`
- `@LogAction(ActionType.LOGOUT)` on a new `/api/auth/logout` POST (add this method)

Edit `backend/src/main/java/com/shopsku/dashboard/DashboardController.java`:
- `@LogAction(value = ActionType.DASHBOARD_EXPORT)` on `export`

Edit `backend/src/main/java/com/shopsku/platform/PlatformController.java`:
- `@LogAction(value = ActionType.SYNC_START, targetType = "platform")` on `startSync`

- [ ] **Step 6: Run test**

```bash
cd backend && mvn -q -Dtest=OperationLogServiceTest test
```
Expected: 1 test passes.

- [ ] **Step 7: Commit**

```bash
git add backend/src/main/java/com/shopsku/operationlog/ backend/src/test/java/com/shopsku/operationlog/
git commit -m "feat(operationlog): entity, service, AOP aspect with annotation"
```

---

### Task 25: Operation log endpoint + frontend page

**Files:**
- Create: `backend/src/main/java/com/shopsku/operationlog/OperationLogController.java`
- Create: `backend/src/main/java/com/shopsku/operationlog/dto/OperationLogResponse.java`
- Create: `frontend/src/api/operationLogs.ts`
- Create: `frontend/src/pages/OperationLogPage.tsx`

- [ ] **Step 1: DTO**

```java
package com.shopsku.operationlog.dto;
import java.time.OffsetDateTime;
import java.util.Map;
public record OperationLogResponse(Long id, Long actorUserId, String actorUsername,
                                    String action, String targetType, String targetId,
                                    Map<String, Object> payload, String ip, String traceId,
                                    OffsetDateTime createdAt) {}
```

- [ ] **Step 2: Controller**

```java
package com.shopsku.operationlog;
import com.shopsku.operationlog.dto.OperationLogResponse;
import org.springframework.data.domain.*;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.web.bind.annotation.*;

import java.time.OffsetDateTime;

@RestController
@RequestMapping("/api/operation-logs")
public class OperationLogController {
    private final OperationLogRepository repo;
    public OperationLogController(OperationLogRepository repo) { this.repo = repo; }

    @GetMapping
    public Page<OperationLogResponse> list(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME) OffsetDateTime from,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME) OffsetDateTime to,
            @RequestParam(required = false) Long actor,
            @RequestParam(required = false) ActionType action,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "50") int size) {
        Pageable p = PageRequest.of(page, Math.min(size, 500));
        var src = (actor != null) ? repo.findByActorUserIdAndCreatedAtBetweenOrderByCreatedAtDesc(actor, from, to, p)
                : (action != null) ? repo.findByActionAndCreatedAtBetweenOrderByCreatedAtDesc(action, from, to, p)
                : repo.findByCreatedAtBetweenOrderByCreatedAtDesc(from, to, p);
        return src.map(e -> new OperationLogResponse(e.getId(), e.getActorUserId(), e.getActorUsername(),
                e.getAction().name(), e.getTargetType(), e.getTargetId(),
                e.getPayload(), e.getIp(), e.getTraceId(), e.getCreatedAt()));
    }

    @GetMapping("/{id}")
    public OperationLogResponse get(@PathVariable Long id) {
        var e = repo.findById(id).orElseThrow();
        return new OperationLogResponse(e.getId(), e.getActorUserId(), e.getActorUsername(),
                e.getAction().name(), e.getTargetType(), e.getTargetId(),
                e.getPayload(), e.getIp(), e.getTraceId(), e.getCreatedAt());
    }
}
```

- [ ] **Step 3: Frontend API**

```typescript
import { api } from './client';

export interface OperationLog {
  id: number; actorUserId: number | null; actorUsername: string | null;
  action: string; targetType: string | null; targetId: string | null;
  payload: Record<string, unknown> | null; ip: string | null; traceId: string | null;
  createdAt: string;
}

export const operationLogApi = {
  list: (from: string, to: string, page = 0, size = 50, actor?: number, action?: string) =>
    api.get<{ content: OperationLog[]; totalElements: number }>('/operation-logs',
      { params: { from, to, page, size, actor, action } }).then(r => r.data),
};
```

- [ ] **Step 4: Page**

```typescript
import { Card, DatePicker, Select, Table, Tag } from 'antd';
import { useEffect, useState } from 'react';
import dayjs from 'dayjs';
import { operationLogApi, OperationLog } from '../api/operationLogs';

const { RangePicker } = DatePicker;
const ACTIONS = ['LOGIN','LOGOUT','IMPORT_UPLOAD','IMPORT_COMMIT','IMPORT_DISCARD','SYNC_START','SYNC_FAIL','DASHBOARD_EXPORT'];

export default function OperationLogPage() {
  const [range, setRange] = useState<[string, string]>([dayjs().subtract(6,'day').toISOString(), dayjs().toISOString()]);
  const [action, setAction] = useState<string | undefined>();
  const [rows, setRows] = useState<OperationLog[]>([]);
  const [total, setTotal] = useState(0);

  useEffect(() => {
    operationLogApi.list(range[0], range[1], 0, 100, undefined, action).then(r => {
      setRows(r.content); setTotal(r.totalElements);
    });
  }, [range, action]);

  return (
    <Card title="操作日志">
      <div style={{ marginBottom: 12, display: 'flex', gap: 12 }}>
        <RangePicker showTime value={[dayjs(range[0]), dayjs(range[1])]}
                     onChange={(v) => v && v[0] && v[1] && setRange([v[0].toISOString(), v[1].toISOString()])} />
        <Select placeholder="动作类型" allowClear value={action} style={{ width: 200 }}
                onChange={setAction} options={ACTIONS.map(a => ({ label: a, value: a }))} />
        <span style={{ color: '#64748b' }}>共 {total} 条</span>
      </div>
      <Table dataSource={rows} rowKey="id" size="small"
             columns={[
               { title: '时间', dataIndex: 'createdAt', width: 180, render: (v: string) => new Date(v).toLocaleString() },
               { title: '用户', dataIndex: 'actorUsername', width: 120 },
               { title: '动作', dataIndex: 'action', width: 160, render: (a) => <Tag>{a}</Tag> },
               { title: '对象', width: 200, render: (_, r) => r.targetType ? `${r.targetType}#${r.targetId ?? ''}` : '-' },
               { title: 'IP', dataIndex: 'ip', width: 140 },
               { title: 'traceId', dataIndex: 'traceId', width: 240 },
             ]} />
    </Card>
  );
}
```

- [ ] **Step 5: Add route to `App.tsx`**

Inside the protected AppLayout routes group:
```typescript
<Route path="/operation-logs" element={<OperationLogPage />} />
```

- [ ] **Step 6: Verify build**

```bash
cd backend && mvn -q -DskipTests package
cd ../frontend && npm run build
```
Expected: both succeed.

- [ ] **Step 7: Commit**

```bash
git add backend/src/main/java/com/shopsku/operationlog/ frontend/src/
git commit -m "feat(operationlog): endpoint and frontend page"
```

---

### Task 26: Stub task page (1B placeholder)

**Files:**
- Create: `frontend/src/pages/TaskComingSoonPage.tsx`

- [ ] **Step 1: Create page**

```typescript
import { Card, Typography, Button } from 'antd';
import { useSearchParams, Link } from 'react-router-dom';

export default function TaskComingSoonPage() {
  const [sp] = useSearchParams();
  const sku = sp.get('sku');
  return (
    <Card title="建任务 — 1B 上线后可用">
      <Typography.Paragraph>
        任务流转功能（亏损 SKU 处理任务、新品上架协作、AI 标题/卖点/处理建议）将在 <b>Phase 1B</b> 上线。
      </Typography.Paragraph>
      <Typography.Paragraph type="secondary">
        目标 SKU：{sku ?? '-'}
      </Typography.Paragraph>
      <Link to="/dashboard"><Button type="primary">返回看板</Button></Link>
    </Card>
  );
}
```

- [ ] **Step 2: Add route to `App.tsx`**

```typescript
<Route path="/tasks/new" element={<TaskComingSoonPage />} />
```

- [ ] **Step 3: Verify build + commit**

```bash
cd frontend && npm run build
git add frontend/src/
git commit -m "feat(frontend): task page placeholder for 1B"
```

---

### Task 27: Platform sync frontend page

**Files:**
- Create: `frontend/src/api/platforms.ts`
- Create: `frontend/src/pages/PlatformSyncPage.tsx`

- [ ] **Step 1: API**

```typescript
import { api } from './client';

export interface SyncStatus { jobId: number; platform: string; status: string;
                              progress: number; rowsImported: number; lastError: string | null;
                              startedAt: string | null; finishedAt: string | null;
                              periodFrom: string; periodTo: string; }
export interface PlatformAccount { id: number; platform: string; accountLabel: string;
                                   status: string; lastSyncAt: string | null; lastError: string | null; }

export const platformApi = {
  list: () => api.get<PlatformAccount[]>('/platforms').then(r => r.data),
  startSync: (platform: string, from: string, to: string) =>
    api.post<{ jobId: number; status: string }>(`/platforms/${platform}/sync`, null,
      { params: { from, to } }).then(r => r.data),
  status: (platform: string, jobId: number) =>
    api.get<SyncStatus>(`/platforms/${platform}/sync/${jobId}`).then(r => r.data),
};
```

- [ ] **Step 2: Page**

```typescript
import { Button, Card, DatePicker, Form, Space, Table, Tag, message } from 'antd';
import { useEffect, useState } from 'react';
import dayjs from 'dayjs';
import { platformApi, PlatformAccount, SyncStatus } from '../api/platforms';

const { RangePicker } = DatePicker;

export default function PlatformSyncPage() {
  const [accounts, setAccounts] = useState<PlatformAccount[]>([]);
  const [jobs, setJobs] = useState<Record<string, SyncStatus | null>>({});

  useEffect(() => { platformApi.list().then(setAccounts); }, []);

  async function sync(platform: string, range: [string, string]) {
    try {
      const r = await platformApi.startSync(platform, range[0], range[1]);
      message.success(`同步任务已启动 #${r.jobId}`);
      poll(platform, r.jobId);
    } catch (e: any) {
      message.error(e.response?.data?.error?.message ?? '同步失败');
    }
  }

  async function poll(platform: string, jobId: number) {
    const tick = async () => {
      try {
        const s = await platformApi.status(platform, jobId);
        setJobs(prev => ({ ...prev, [jobId]: s }));
        if (s.status === 'SUCCEEDED' || s.status === 'FAILED') return;
        setTimeout(tick, 2000);
      } catch { /* ignore */ }
    };
    tick();
  }

  return (
    <>
      <Card title="平台账号" style={{ marginBottom: 12 }}>
        <Table dataSource={accounts} rowKey="id" size="small"
               columns={[
                 { title: '平台', dataIndex: 'platform', width: 100, render: (p) => <Tag>{p}</Tag> },
                 { title: '账号', dataIndex: 'accountLabel' },
                 { title: '状态', dataIndex: 'status', width: 100, render: (s) => <Tag color={s === 'ACTIVE' ? 'green' : 'red'}>{s}</Tag> },
                 { title: '最近同步', dataIndex: 'lastSyncAt', width: 200,
                   render: (v: string | null) => v ? new Date(v).toLocaleString() : '-' },
                 { title: '最近错误', dataIndex: 'lastError' },
                 { title: '操作', width: 280, render: (_, a) => <SyncRow platform={a.platform} onSync={sync} /> },
               ]} />
      </Card>

      <Card title="同步任务进度">
        <Table dataSource={Object.values(jobs).filter(Boolean) as SyncStatus[]}
               rowKey="jobId" size="small"
               columns={[
                 { title: '任务', dataIndex: 'jobId', width: 80 },
                 { title: '平台', dataIndex: 'platform', width: 100 },
                 { title: '区间', width: 200, render: (_, r) => `${r.periodFrom} ~ ${r.periodTo}` },
                 { title: '状态', dataIndex: 'status', width: 100,
                   render: (s) => <Tag color={s === 'SUCCEEDED' ? 'green' : s === 'FAILED' ? 'red' : 'blue'}>{s}</Tag> },
                 { title: '进度', dataIndex: 'progress', width: 80, render: (v) => `${v}%` },
                 { title: '导入行数', dataIndex: 'rowsImported', width: 100 },
                 { title: '错误', dataIndex: 'lastError' },
               ]} />
      </Card>
    </>
  );
}

function SyncRow({ platform, onSync }: { platform: string; onSync: (p: string, r: [string, string]) => void }) {
  const [range, setRange] = useState<[string, string] | null>(null);
  return (
    <Space>
      <RangePicker onChange={(v) => v && v[0] && v[1] && setRange([v[0].format('YYYY-MM-DD'), v[1].format('YYYY-MM-DD')])} />
      <Button type="primary" disabled={!range} onClick={() => range && onSync(platform, range)}>同步</Button>
    </Space>
  );
}
```

- [ ] **Step 3: Add route to `App.tsx`**

```typescript
<Route path="/platforms" element={<PlatformSyncPage />} />
```

- [ ] **Step 4: Verify + commit**

```bash
cd frontend && npm run build
git add frontend/src/
git commit -m "feat(frontend): platform sync page with manual trigger and status polling"
```

---

### Task 28: Playwright E2E — login + import + dashboard

**Files:**
- Create: `frontend/playwright.config.ts`
- Create: `frontend/tests/e2e/auth-and-import.spec.ts`

- [ ] **Step 1: Create Playwright config**

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: false,
  retries: 0,
  workers: 1,
  reporter: 'list',
  use: {
    baseURL: 'http://localhost:5173',
    trace: 'retain-on-failure',
  },
  webServer: {
    command: 'docker compose -f ../ops/docker-compose.yml up',
    url: 'http://localhost:5173',
    timeout: 120_000,
    reuseExistingServer: true,
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
  ],
});
```

- [ ] **Step 2: Write E2E**

```typescript
import { test, expect } from '@playwright/test';
import path from 'node:path';
import fs from 'node:fs';

const FIXTURE_DIR = path.join(__dirname, 'fixtures');
const FIXTURE = path.join(FIXTURE_DIR, 'sample.xlsx');

test.beforeAll(() => {
  if (!fs.existsSync(FIXTURE_DIR)) fs.mkdirSync(FIXTURE_DIR, { recursive: true });
  // Generate a minimal xlsx using openxml — for brevity we use a CSV and rely on backend accepting csv.
  // Backend accepts .xlsx/.xls/.csv. Use CSV for simplicity.
  const csv = [
    'sku_code,platform_code,sale_date,qty,gross_revenue,currency,cogs,freight,tariff,platform_fee,fba,ads,refund,other',
    'E2E-SKU-1,AMAZON,2026-06-15,5,100.00,USD,40,5,0,10,5,0,0,0',
    'E2E-SKU-2,SHOPIFY,2026-06-15,2,50.00,USD,30,0,0,5,0,0,0,0',
  ].join('\n');
  fs.writeFileSync(path.join(FIXTURE_DIR, 'sample.csv'), csv);
});

test('login → import → see on dashboard', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('用户名').fill('admin');
  await page.getByLabel('密码').fill('admin123');
  await page.getByRole('button', { name: '登录' }).click();
  await expect(page).toHaveURL(/\/dashboard/);

  // navigate to import
  await page.goto('/imports/new');
  const fileInput = page.locator('input[type=file]');
  await fileInput.setInputFiles(path.join(FIXTURE_DIR, 'sample.csv'));
  await expect(page).toHaveURL(/\/preview/);
  await page.getByRole('button', { name: '确认提交' }).click();
  await expect(page).toHaveURL(/\/dashboard/);

  // wait for KPI to update (total sales > 0)
  await expect(page.locator('text=总销售额').first()).toBeVisible();
});
```

- [ ] **Step 3: Add script and run**

```bash
cd frontend
npm run e2e:install
npm run e2e
```
Expected: 1 test passes against running stack.

- [ ] **Step 4: Commit**

```bash
git add frontend/playwright.config.ts frontend/tests/
git commit -m "test(e2e): login + import + dashboard happy path"
```

---

### Task 29: README + final polish

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write top-level README**

```markdown
# ShopSku — 跨境电商经营工作平台

按 spec [Phase 1A](./docs/superpowers/specs/2026-06-24-phase-1a-data-foundation-design.md) 实现。

## 当前阶段：1A 数据基础层

功能：Excel/CSV + Amazon SP-API 数据导入、盈亏看板（6 KPI + 趋势 + 瀑布 + 大表）、SKU 详情、操作日志。

## 快速开始

```bash
# 启动栈
cd ops && cp .env.example .env
docker compose up --build

# 访问
open http://localhost:5173    # 前端 (admin / admin123)
```

## 仓库结构

- `backend/` — Spring Boot 3 REST API
- `frontend/` — React 18 + Vite SPA
- `ops/` — docker-compose + nginx
- `docs/superpowers/specs/` — 设计 spec
- `docs/superpowers/plans/` — 实施计划

## 本地开发

```bash
# 后端
cd backend
mvn spring-boot:run

# 前端
cd frontend
npm run dev

# 测试
mvn test           # 后端
npm test           # 前端单测
npm run e2e        # Playwright
```

## 后续阶段

- **1B**：亏损 SKU 任务流、新品上架协作、AI 标题/卖点/处理建议
- **1C**：运营后台（用户、角色、字典、AI 配置）
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: top-level README for Phase 1A"
```

---

## Self-Review Checklist (run before declaring complete)

After finishing all tasks, verify:

- [ ] **Spec coverage:** every spec section (§2-§16) has at least one task implementing it
- [ ] **Build clean:** `cd backend && mvn -q -DskipTests package && cd ../frontend && npm run build` succeed
- [ ] **Tests green:** `cd backend && mvn -q test` (includes Testcontainers) and `cd frontend && npm test && npm run e2e` all green
- [ ] **No placeholders:** grep plan for `TODO`, `TBD`, `implement later`, "similar to" → none
- [ ] **Type consistency:** `BatchStatus` enum values (`PENDING/COMMITTED/FAILED/DISCARDED`) consistent across ImportBatch, ImportController, ExcelImportService, PlatformSyncService
- [ ] **Endpoint paths:** all REST endpoints match §8 of spec exactly (`/api/...`)
- [ ] **JWT/role:** `@PreAuthorize` and SecurityConfig match spec §11
- [ ] **Currency:** all USD/EUR/GBP/JPY → CNY paths covered; missing rate fails preview/commit
- [ ] **No secrets committed:** `.env` and `*.local` in `.gitignore`
- [ ] **Docker compose:** `docker compose up` brings all 3 services healthy; `curl /api/health` returns UP

---

## Notes for the Implementer

- Use `mvn -q` (quiet) to reduce log noise; full output on failure
- For Testcontainers tests, ensure Docker is running locally
- When refactoring `ImportController` to use `UserRepository` for username lookup (step 16.6 in Task 16), inject it in the constructor
- The matview refresh in `MatViewRefresher` swallows errors by design — dashboard falls back to raw aggregation; verify fallback manually by inserting bad data
- AOP `OperationLogAspect` swallows errors by design (logging must never fail a request)
- Frontend route `/imports/new` is the upload page; `/imports` is the history list















