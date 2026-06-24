# 阶段 1A · 数据基础 — 实施计划

> **面向 agentic 执行者：** 必选子技能：使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans` 按本计划逐任务实施。任务步骤采用 `- [ ]` 复选框语法追踪进度。

> **风格说明：** 本计划描述**要构建什么**以及**为什么**，不写具体源代码。实现者按项目惯例编写符合语境的代码。文件路径、确切命令、数据库 schema、配置 key 这些"路由"信息必须完整列出 — 它们属于"路径"而非"实现"。

**目标：** 按设计文档 `docs/superpowers/specs/2026-06-24-phase-1a-data-foundation-design.md` 实施跨境电商经营平台 1A 阶段。交付：Excel/CSV + Amazon SP-API 数据导入、盈亏看板、操作日志，技术栈为 Spring Boot 3 + React 18 + PostgreSQL 15 + Docker。

**架构：** Monorepo 结构（`backend/`、`frontend/`、`ops/`）。PostgreSQL 用物化视图做日级利润聚合；Spring Boot 提供无状态 JWT 鉴权 REST API；React SPA 由 Nginx 服务，`/api` 反向代理到后端。1A 阶段采用手动触发同步，不引入调度器。

**技术栈：**
- 后端：Java 17、Spring Boot 3.3.x、Spring Web/Security/Data JPA、Flyway、Hibernate JSONB 支持、JJWT 0.12、Alibaba EasyExcel、Amazon SP-API SDK
- 前端：React 18、TypeScript、Vite 5、Ant Design 5、ECharts、TanStack Table、Axios、React Router 6、dayjs
- 数据库：PostgreSQL 15
- 测试：JUnit 5、Mockito、AssertJ、Testcontainers（PostgreSQL）、WireMock、Playwright（E2E）、Vitest、React Testing Library
- 基础设施：Docker、docker-compose、Nginx

---

## 目标文件结构

```
shop-sku/
├── backend/
│   ├── pom.xml
│   ├── Dockerfile
│   ├── .gitignore
│   ├── src/main/java/com/shopsku/
│   │   ├── ShopSkuApplication.java
│   │   ├── auth/         — JWT 服务、过滤器、安全配置、控制器、DTO
│   │   ├── user/         — User/Role 实体与仓储
│   │   ├── sku/          — Sku/Category 实体、服务、控制器、DTO
│   │   ├── exchange/     — ExchangeRate 实体、仓储、查询控制器
│   │   ├── profit/       — 成本记录、ProfitCalculator、CurrencyConverter
│   │   ├── importdata/   — Batch/Error/Record 实体、解析器、校验器、控制器、MatView 刷新器
│   │   ├── platform/     — PlatformAccount/SyncJob、PlatformConnector 接口、Amazon 桩、同步服务、控制器
│   │   ├── dashboard/    — 仓储、服务、控制器、DTO
│   │   ├── operationlog/ — 实体、仓储、服务、AOP 切面、注解、控制器
│   │   ├── common/       — ApiError、ApiException、GlobalExceptionHandler、TraceIdFilter、AesGcmEncryptor
│   │   └── config/       — AsyncConfig、CorsConfig
│   ├── src/main/resources/
│   │   ├── application.yml
│   │   ├── application-dev.yml
│   │   └── db/migration/ — V1 核心 schema、V2 种子角色、V3 物化视图、V4 种子汇率、V5 种子 Amazon 账号
│   └── src/test/java/com/shopsku/...
├── frontend/
│   ├── package.json, tsconfig.json, tsconfig.node.json, vite.config.ts, index.html
│   ├── Dockerfile, nginx.conf, playwright.config.ts
│   ├── .gitignore
│   ├── src/
│   │   ├── main.tsx, App.tsx, styles.css
│   │   ├── api/         — client（axios）、auth、skus、dashboard、imports、platforms、operationLogs
│   │   ├── auth/        — AuthProvider、ProtectedRoute、LoginPage
│   │   ├── components/  — AppLayout、FilterBar、KpiCard、TrendChart、WaterfallChart、PlatformCompareChart、SkuTable
│   │   ├── pages/       — DashboardPage、SkuDetailPage、ImportPage、ImportPreviewPage、ImportHistoryPage、PlatformSyncPage、OperationLogPage、TaskComingSoonPage
│   │   ├── hooks/       — useFilters
│   │   └── styles/      — 主题
│   └── tests/
│       ├── LoginPage.test.tsx
│       └── e2e/auth-and-import.spec.ts
└── ops/
    ├── docker-compose.yml
    ├── .env.example
    └── README.md
```

### 代码约定
- 后端根包名：`com.shopsku`
- 每个实体一个文件；每个 DTO 一个文件；每个实体对应一个仓储
- Service 持有业务逻辑；Controller 只做参数校验、转发、返回 DTO
- 所有 REST 路径位于 `/api/*` 下；一个资源域一个 `@RestController`
- 测试与源码同包（`src/test/java/...` 镜像 `src/main/java/...`）
- 每次提交前都要保证构建通过（`backend/` 下 `mvn -q -DskipTests package`、`frontend/` 下 `npm run build`）
- 提交信息遵循 Conventional Commits：`feat:`、`fix:`、`chore:`、`test:`、`docs:`、`refactor:`

### 本地开发前置
执行 Task 1 之前需确认本地已安装：Java 17.x、Maven 3.9+、Node 20.x、npm 10.x、Docker Compose v2；可选 psql 15（多数场景通过容器访问数据库）。

---

## 任务清单

### 任务 1：后端项目脚手架

**涉及文件：** `backend/pom.xml`、`backend/src/main/java/com/shopsku/ShopSkuApplication.java`、`backend/src/main/resources/application.yml`、`backend/src/main/resources/application-dev.yml`、`backend/Dockerfile`、`backend/.gitignore`

**步骤：**

- [ ] **第 1 步：创建 `pom.xml`**
  - Spring Boot starter parent 3.3.4，group `com.shopsku`，artifact `shopsku-backend`，version 0.1.0
  - `<java.version>17</java.version>`
  - 属性版本：testcontainers 1.20.2、jjwt 0.12.6、easyexcel 4.0.3、spapi 2.0.4
  - 运行时/启动器：spring-boot-starter-web/data-jpa/security/validation/actuator
  - 数据库/迁移：flyway-core、flyway-database-postgresql、postgresql（runtime）
  - JSONB：com.vladmihalcea:hibernate-types-60（2.21.1）— 在 Hibernate 6.2+ 原生 JSON 支持稳定前暂时保留
  - JWT：jjwt-api（compile）、jjwt-impl + jjwt-jackson（runtime）
  - Excel：com.alibaba:easyexcel
  - Amazon：software.amazon.spapi:sellingpartner-api-aa-java
  - 测试依赖：spring-boot-starter-test、spring-security-test、testcontainers（junit-jupiter + postgresql）、wiremock-standalone 3.9.1
  - 构建插件：spring-boot-maven-plugin

- [ ] **第 2 步：创建主应用类**
  - 类 `ShopSkuApplication` 位于包 `com.shopsku`，标注 `@SpringBootApplication`
  - `main(String[] args)` 委托给 `SpringApplication.run`
  - 类级别标注 `@EnableAsync`（全局启用异步，具体执行器在后续任务配置）

- [ ] **第 3 步：创建 `application.yml`**
  - Spring 应用名 `shopsku-backend`
  - JPA：`open-in-view: false`、`hibernate.ddl-auto: validate`、`hibernate.jdbc.time_zone: UTC`、`format_sql: false`
  - Flyway：启用，路径 `classpath:db/migration`
  - 上传文件限制：max-file-size 50MB、max-request-size 60MB
  - 服务端口 8080，forward-headers-strategy framework
  - Actuator：暴露 health 和 info
  - 日志格式包含 traceId MDC
  - `app.jwt.secret` 取自环境变量 `JWT_SECRET`，提供仅用于本地开发的默认值；`app.jwt.access-ttl-minutes: 15`，`refresh-ttl-days: 7`
  - `app.encryption.key` 取自环境变量 `PLATFORM_CRED_ENCRYPT_KEY`，提供默认值
  - `app.cors.allowed-origins` 取自环境变量 `CORS_ALLOWED_ORIGINS`，默认 `http://localhost:5173`
  - `app.amazon.lwa-client-id` / `lwa-client-secret` 从环境变量读取（默认空）

- [ ] **第 4 步：创建 `application-dev.yml`**
  - 数据源 URL 由 `DB_HOST`/`DB_PORT`/`DB_NAME` 拼出，默认 `jdbc:postgresql://localhost:5432/shopsku`
  - 用户名/密码取自 `DB_USER`/`DB_PASSWORD`，默认 `shopsku`/`shopsku`
  - `jpa.show-sql: true`
  - 标记 `app.dev-mode: true`

- [ ] **第 5 步：创建 `Dockerfile`**
  - 多阶段构建：构建阶段 `eclipse-temurin:17-jdk-alpine`（安装 maven，运行 `mvn -q -DskipTests package`）；运行阶段 `eclipse-temurin:17-jre-alpine`，将 fat jar 拷贝到 `/app/app.jar`，暴露 8080，ENTRYPOINT `java -jar /app/app.jar`

- [ ] **第 6 步：创建 `.gitignore`**
  - `target/`、`.mvn/`、`*.class`、`hs_err_pid*`

- [ ] **第 7 步：验证构建**
  - 在 `backend/` 下执行：`mvn -q -DskipTests package`
  - 预期：BUILD SUCCESS；`target/shopsku-backend-0.1.0.jar` 存在

- [ ] **第 8 步：提交** — `feat(backend): scaffold Spring Boot 3 project with deps`

---

### 任务 2：前端项目脚手架

**涉及文件：** `frontend/package.json`、`frontend/tsconfig.json`、`frontend/tsconfig.node.json`、`frontend/vite.config.ts`、`frontend/index.html`、`frontend/src/main.tsx`、`frontend/src/App.tsx`、`frontend/Dockerfile`、`frontend/nginx.conf`、`frontend/.gitignore`

**步骤：**

- [ ] **第 1 步：创建 `package.json`**
  - name `shopsku-frontend`，private，version 0.1.0，type module
  - 脚本：`dev`（vite）、`build`（tsc -b && vite build）、`preview`（vite preview --host 0.0.0.0 --port 5173）、`test`（vitest run）、`test:watch`（vitest）、`e2e`（playwright test）、`e2e:install`（playwright install --with-deps chromium）
  - 依赖：react 18.3、react-dom、react-router-dom 6.27、antd 5.21、@ant-design/icons 5.5、echarts 5.5、echarts-for-react 3、@tanstack/react-table 8.20、axios 1.7、dayjs 1.11
  - 开发依赖：@types/react、@types/react-dom、@vitejs/plugin-react 4.3、typescript 5.6、vite 5.4、vitest 2.1、@testing-library/react 16、@testing-library/jest-dom、jsdom 25、@playwright/test 1.48

- [ ] **第 2 步：创建 `tsconfig.json`**
  - target ES2022、lib ES2022/DOM/DOM.Iterable、module ESNext
  - `strict: true`、`noUnusedLocals/Parameters: true`、`noFallthroughCasesInSwitch: true`
  - jsx `react-jsx`、moduleResolution `bundler`、isolatedModules、noEmit
  - 路径别名：`@/*` → `src/*`
  - 包含 `src` 和 `tests`；引用 `./tsconfig.node.json`

- [ ] **第 3 步：创建 `tsconfig.node.json`** — 复合工程，包含 `vite.config.ts`，bundler 解析，strict

- [ ] **第 4 步：创建 `vite.config.ts`**
  - React 插件；别名 `@` → `./src`
  - 开发服务器：host `0.0.0.0`，port 5173
  - 代理 `/api` 到 `http://localhost:8080`，`changeOrigin: true`

- [ ] **第 5 步：创建 `index.html`** — 根 div、加载 `/src/main.tsx` 的 script 标签，lang `zh-CN`

- [ ] **第 6 步：创建 `src/main.tsx`**
  - React 18 `createRoot`
  - 外层包裹 `BrowserRouter` 和 antd `ConfigProvider`（locale 设置为 `zhCN`）

- [ ] **第 7 步：创建 `src/App.tsx`** — 临时占位页，渲染 `ShopSku — Phase 1A`

- [ ] **第 8 步：创建 `Dockerfile`**
  - 阶段 1：node:20-alpine，执行 `npm install`（有 package-lock 时启用缓存），拷贝源码，运行 `npm run build`
  - 阶段 2：nginx:1.27-alpine，拷贝 `dist/` 到 `/usr/share/nginx/html`，拷贝自定义 `nginx.conf`

- [ ] **第 9 步：创建 `nginx.conf`**
  - listen 80
  - `/api/` 代理到 `http://backend:8080`，转发 host/IP/proto 请求头，`client_max_body_size 60m`，`proxy_read_timeout 60s`
  - 其余路径走 SPA history fallback：`try_files $uri $uri/ /index.html`

- [ ] **第 10 步：创建 `.gitignore`** — node_modules、dist、.vite、coverage、playwright-report、test-results、.env.local

- [ ] **第 11 步：安装依赖并验证**
  - 在 `frontend/` 下执行：`npm install && npm run build`
  - 预期：`dist/index.html` 存在，无 TS 错误

- [ ] **第 12 步：提交** — `feat(frontend): scaffold Vite + React 18 + Ant Design`

---

### 任务 3：docker-compose 骨架

**涉及文件：** `ops/docker-compose.yml`、`ops/.env.example`、`ops/README.md`

**步骤：**

- [ ] **第 1 步：创建 `docker-compose.yml`**
  - 服务 `postgres`：镜像 `postgres:15-alpine`，环境变量 `POSTGRES_DB/USER/PASSWORD` 均设为 `shopsku`，挂载卷 `pgdata`，健康检查 `pg_isready -U shopsku`（5s/3s/10 次重试），暴露 5432
  - 服务 `backend`：构建路径 `../backend`，depends_on postgres healthy，环境变量注入 DB + JWT_SECRET + CORS + `SPRING_PROFILES_ACTIVE=dev`，暴露 8080
  - 服务 `frontend`：构建路径 `../frontend`，depends_on backend，暴露 5173（映射到 nginx 80）
  - 命名卷 `pgdata`

- [ ] **第 2 步：创建 `.env.example`** — 占位 JWT_SECRET、PLATFORM_CRED_ENCRYPT_KEY、CORS_ALLOWED_ORIGINS

- [ ] **第 3 步：创建 `README.md`** — 复制环境文件、`docker compose up --build`、列出访问 URL、注明默认管理员账号

- [ ] **第 4 步：验证栈能启动**
  - 在 `ops/` 下：复制 `.env.example .env`
  - 依次启动：`docker compose up -d postgres`，再 `docker compose up -d backend`，等待 15s
  - 调用：`curl -s http://localhost:8080/api/health`
  - 预期：后端会因 Flyway 迁移缺失报错（属于预期，Task 4–6 才会创建迁移）。先确认 postgres 可达；迁移就绪后健康检查应返回 UP

- [ ] **第 5 步：提交** — `chore(ops): docker-compose with postgres + backend + frontend`

---

### 任务 4：Flyway V1 — 核心 schema

**文件：** `backend/src/main/resources/db/migration/V1__init_schema.sql`

**步骤：**

- [ ] **第 1 步：编写迁移脚本** — 单个 SQL 文件，涵盖以下表与索引：

  - `role`：BIGSERIAL id、unique code、name、jsonb permissions（默认 `{}`）、timestamptz created_at 默认 `now()`
  - `app_user`：BIGSERIAL id、unique username、password_hash（varchar 128）、display_name、email、role_id 外键、status 默认 'ACTIVE'、created_at/updated_at
  - 索引 `idx_app_user_role(role_id)`

  - `category`：BIGSERIAL id、name、parent_id 自引用外键、created_at
  - `sku`：BIGSERIAL id、unique code、title、category_id 外键、cost_basis_cny numeric(14,2) 默认 0、status 默认 'ACTIVE'、created_at/updated_at、deleted_at
  - 部分索引 `idx_sku_category(category_id) WHERE deleted_at IS NULL`

  - `platform`：code varchar(32) PK、name、enabled boolean 默认 true
  - `platform_account`：BIGSERIAL id、platform_code 外键、account_label、credentials text（加密 JSON）、status 默认 'ACTIVE'、last_sync_at、last_error、created_at
  - 唯一约束 `(platform_code, account_label)`

  - `import_batch`：BIGSERIAL id、source varchar(16)、filename、api_account_id 外键、period_from/to date、row_count int 默认 0、status varchar(16) 默认 'PENDING'、error_count int 默认 0、created_by 外键、created_at、committed_at
  - 索引 `(status, created_at DESC)`

  - `sku_sales_record`：BIGSERIAL id、batch_id 外键 ON DELETE CASCADE、sku_id 外键、platform_code 外键、sale_date date、qty int、gross_revenue numeric(14,2)、gross_revenue_cny numeric(14,2)、currency varchar(8)、exchange_rate_used numeric(14,6) 默认 1.0、costs jsonb（默认全零 map，键：platform_fee、fba、cogs、freight、tariff、ads、refund、other）、gross_profit_cny、net_profit_cny、margin_pct numeric(7,4)、raw_row jsonb、created_at、deleted_at
  - **唯一部分索引** `(sku_id, platform_code, sale_date) WHERE deleted_at IS NULL`（启用 UPSERT）
  - 索引：`(sale_date, platform_code) WHERE deleted_at IS NULL`、`(sku_id, sale_date DESC) WHERE deleted_at IS NULL`、`(batch_id)`、`(costs->>'ads')` 和 `(costs->>'cogs')` 的表达式索引

  - `import_error`：BIGSERIAL id、batch_id 外键 ON DELETE CASCADE、row_no int、field varchar(64)、message text、raw_value text、created_at
  - 索引 `(batch_id)`

  - `exchange_rate`：BIGSERIAL id、rate_date date、currency、rate_to_cny numeric(14,6)、source varchar(16) 默认 'MANUAL'、created_at
  - 唯一约束 `(rate_date, currency)`

  - `operation_log`：BIGSERIAL id、actor_user_id、actor_username、action varchar(64)、target_type、target_id、payload jsonb、ip、user_agent、trace_id、created_at
  - 索引：`(created_at DESC)`、`(actor_user_id, created_at DESC)`、`(action, created_at DESC)`

  - `sync_job`：BIGSERIAL id、platform_code、account_id 外键、period_from/to date、status varchar(16) 默认 'PENDING'、progress int 默认 0、rows_imported int 默认 0、last_error、triggered_by 外键、started_at、finished_at、created_at
  - 索引 `(status, created_at DESC)`

  - 种子 `platform`：AMAZON、TEMU、SHOPIFY、MANUAL — 均 enabled

  - **要点：** 所有 UUID 风格代理键使用 BIGSERIAL identity；所有时间戳均为 `timestamptz`（UTC）；所有金额列为 numeric(14,2)；JSONB 列在 costs 上提供 `DEFAULT` 子句以简化 insert 写法

- [ ] **第 2 步：验证 Flyway 已应用**
  - 在 `backend/` 下：`mvn -q spring-boot:run &`
  - 等待约 25s 后：`docker exec -it <postgres> psql -U shopsku -d shopsku -c "\dt"`
  - 预期：列出 12 张表（`role`、`app_user`、`category`、`sku`、`platform`、`platform_account`、`import_batch`、`sku_sales_record`、`import_error`、`exchange_rate`、`operation_log`、`sync_job`），加上 `flyway_schema_history` 中 `V1` 已 applied

- [ ] **第 3 步：停止后端** — `docker compose -f ops/docker-compose.yml stop backend`

- [ ] **第 4 步：提交** — `feat(db): V1 core schema with JSONB costs and partial indexes`

---

### 任务 5：Flyway V2 — 角色与管理员种子数据

**文件：** `backend/src/main/resources/db/migration/V2__seed_roles.sql`

**步骤：**

- [ ] **第 1 步：编写迁移脚本**
  - 插入 3 个角色：
    - `OPS`，permissions `["import:write","dashboard:read","dashboard:export:own"]`
    - `FINANCE`，permissions `["dashboard:read","dashboard:export:all"]`
    - `ADMIN`，permissions `["*"]`
  - 插入默认管理员用户：
    - username `admin`，bcrypt 哈希对应明文 `admin123`（已知 BCrypt strength 10 哈希 `$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy`）
    - display_name `默认管理员`，email `admin@shopsku.local`，role_id 取自 `WHERE code = 'ADMIN'`
  - 插入默认类目：电子产品、家居用品、服装鞋帽、美妆个护、运动户外、其他

- [ ] **第 2 步：验证**
  - 启动后端，等待约 20s
  - `docker exec <postgres> psql -U shopsku -d shopsku -c "SELECT code, name FROM role;"`
  - 预期：返回 3 行（OPS / FINANCE / ADMIN）；app_user 中存在 admin 行

- [ ] **第 3 步：停止后端**

- [ ] **第 4 步：提交** — `feat(db): V2 seed 3 roles + default admin`

---

### 任务 6：Flyway V3 — 物化视图

**文件：** `backend/src/main/resources/db/migration/V3__materialized_view.sql`

**步骤：**

- [ ] **第 1 步：编写迁移脚本**
  - 创建 `mat_view_daily_profit` 物化视图，按 `(sale_date, platform_code, sku_id)` 聚合 `sku_sales_record`（过滤 `deleted_at IS NULL`），聚合列：total_qty、total_revenue_cny、各成本键（platform_fee/fba/cogs/freight/tariff/ads/refund/other）、gross_profit_cny、net_profit_cny
  - 在 `(sale_date, platform_code, sku_id)` 上建唯一索引（CONCURRENTLY 刷新的前提）
  - 在 `(sku_id, sale_date DESC)` 与 `(sale_date, platform_code)` 上建辅助索引

- [ ] **第 2 步：验证**
  - 启动后端，等待约 20s
  - `docker exec <postgres> psql -U shopsku -d shopsku -c "\dm"`
  - 预期：列出 `mat_view_daily_profit`；`SELECT count(*) FROM mat_view_daily_profit;` 返回 0

- [ ] **第 3 步：提交** — `feat(db): V3 daily profit materialized view with unique index`

---

### 任务 7：后端公共基础组件（错误、链路追踪、加密、异步、CORS）

**涉及文件：**
- `backend/src/main/java/com/shopsku/common/ApiError.java` — record `(code, message, details)`
- `backend/src/main/java/com/shopsku/common/ApiException.java` — 继承 RuntimeException，携带 HttpStatus + code + details map
- `backend/src/main/java/com/shopsku/common/GlobalExceptionHandler.java` — `@RestControllerAdvice`，映射 ApiException、MethodArgumentNotValidException、IllegalArgumentException、通用 Exception
- `backend/src/main/java/com/shopsku/common/TraceIdFilter.java` — `HttpFilter`，`@Order(HIGHEST_PRECEDENCE)`，读取/生成 X-Trace-Id，写入 MDC（key=`traceId`），设置响应头
- `backend/src/main/java/com/shopsku/common/AesGcmEncryptor.java` — AES-256-GCM；构造器接受字符串密钥（必须是 32 字节 UTF-8），长度不符抛 IllegalArgumentException；`encrypt(String)` 返回 `IV(12) || 密文+tag` 的 Base64；`decrypt(String)` 反向；IV 由 `SecureRandom` 生成
- `backend/src/main/java/com/shopsku/config/AsyncConfig.java` — `@EnableAsync`，定义 `logExecutor` bean：ThreadPoolTaskExecutor，core 2 / max 8 / queue 500，线程名前缀 `async-log-`
- `backend/src/main/java/com/shopsku/config/CorsConfig.java` — `WebMvcConfigurer`，映射 `/api/**`，allowed origins 取自 `app.cors.allowed-origins`（CSV），方法 GET/POST/PUT/DELETE/OPTIONS，所有请求头，`allowCredentials(true)`
- 测试：`AesGcmEncryptorTest`、`TraceIdFilterTest`

**步骤：**

- [ ] **第 1 步：编写 `ApiError`（record）与 `ApiException`** — 错误响应信封：`{code, message, details?}`；异常携带 HTTP 状态码、错误 code、可选 details map（例如 `{rowNo, field}`）

- [ ] **第 2 步：先写 `AesGcmEncryptor` 失败用例（3 个）**
  - 往返一致性：encrypt 后 decrypt 应返回原文
  - IV 每次不同：对同一输入加密两次，密文应不同
  - 非法密钥长度抛 IllegalArgumentException

- [ ] **第 3 步：运行测试，确认失败** — 编译错误或类找不到

- [ ] **第 4 步：实现 `AesGcmEncryptor`**，按文件描述中的契约实现

- [ ] **第 5 步：运行测试** — 预期 3 个用例全部通过

- [ ] **第 6 步：编写 `TraceIdFilter` 及测试** — 测试覆盖 2 个场景（缺失 header 时生成 UUID；存在 header 时复用其值）

- [ ] **第 7 步：实现 `TraceIdFilter`** — 读取请求头、缺失时生成 UUID、写入 MDC 和响应头（try/finally 保证清理）

- [ ] **第 8 步：实现 `GlobalExceptionHandler`、`AsyncConfig`、`CorsConfig`**
  - `GlobalExceptionHandler`：ApiException → 对应状态码+code；MethodArgumentNotValidException → 400，附带首个字段错误；IllegalArgumentException → 400；通用 Exception → 500 INTERNAL_ERROR（记日志与堆栈）
  - 所有响应使用 `ApiError` 形状

- [ ] **第 9 步：验证构建** — `mvn -q -DskipTests package` → BUILD SUCCESS

- [ ] **第 10 步：提交** — `feat(backend): common infra (ApiError, encryption, trace id, async, cors)`

---

### 任务 8：User 与 Role 实体、仓储

**涉及文件：** `backend/src/main/java/com/shopsku/user/Role.java`、`User.java`、`RoleRepository.java`、`UserRepository.java`

**步骤：**

- [ ] **第 1 步：创建 `Role` 实体**
  - `@Entity @Table(name="role")`，自增 id、unique code、name、jsonb permissions（使用 `JdbcTypeCode(SqlTypes.JSON)` 与 `columnDefinition = "jsonb"`），insertable=false createdAt
  - 注：Hibernate 原生 JSON 映射需配合 `@JdbcTypeCode(SqlTypes.JSON)`

- [ ] **第 2 步：创建 `User` 实体**
  - `@Entity @Table(name="app_user")`，自增 id、unique username、passwordHash、displayName、email、急加载 `@ManyToOne` Role、status 默认 "ACTIVE"、insertable=false 时间戳
  - 提供 getter；仅在种子场景所需的字段上提供 setter

- [ ] **第 3 步：创建仓储**
  - `RoleRepository extends JpaRepository<Role, Long>`，方法 `findByCode(String)`
  - `UserRepository extends JpaRepository<User, Long>`，方法 `findByUsername(String)`

- [ ] **第 4 步：验证构建** — `mvn -q -DskipTests package`

- [ ] **第 5 步：提交** — `feat(backend): User and Role entities with repositories`

---

### 任务 9：JWT 服务、过滤器、安全配置

**涉及文件：** `backend/src/main/java/com/shopsku/auth/JwtService.java`、`JwtAuthFilter.java`、`SecurityConfig.java`
**测试：** `backend/src/test/java/com/shopsku/auth/JwtServiceTest.java`

**步骤：**

- [ ] **第 1 步：先写 `JwtService` 失败用例（3 个）**
  - 往返一致性：generateAccessToken → parseAndValidate 返回的 payload 中 userId/username/roleCode 与生成时一致
  - 篡改令牌：parseAndValidate 返回 Optional.empty
  - 刷新令牌：与访问令牌是不同 token（"type" 声明不同）

- [ ] **第 2 步：运行测试，确认失败**

- [ ] **第 3 步：实现 `JwtService`**
  - 注入 `app.jwt.secret`（要求 ≥32 字节 UTF-8）、`access-ttl-minutes`、`refresh-ttl-days`
  - 使用 JJWT 0.12 的 `Jwts.builder()`，HMAC-SHA 密钥
  - Token 声明：`sub` = userId（字符串），自定义声明 `{username, role, type: "access"|"refresh"}`
  - `parseAndValidate(String) → Optional<TokenPayload>` — 吞掉所有异常，失败返回 empty
  - 提供嵌套 record `TokenPayload(Long userId, String username, String roleCode)`

- [ ] **第 4 步：运行测试** — 预期 3 个用例全部通过

- [ ] **第 5 步：实现 `JwtAuthFilter` 与 `SecurityConfig`**
  - `JwtAuthFilter extends OncePerRequestFilter`：当 Authorization 头以 `Bearer ` 开头时解析 token；成功后在 SecurityContext 设置 `UsernamePasswordAuthenticationToken(principal=userId, credentials=null, authorities=[ROLE_<role>])`
  - `SecurityConfig`：
    - `PasswordEncoder` bean → `BCryptPasswordEncoder`
    - 过滤器链：关闭 CSRF、不在 SecurityConfig 内处理 CORS（由 CorsConfig 接管）、会话无状态
    - 放行：`/api/auth/**`、`/api/health`、`/actuator/health`
    - 角色守卫：GET `/api/dashboard/**` → OPS/FINANCE/ADMIN；`/api/imports/**` → OPS/ADMIN；`/api/operation-logs/**` → OPS/FINANCE/ADMIN；其余路径要求登录
    - 将 `JwtAuthFilter` 插入到 `UsernamePasswordAuthenticationFilter` 之前

- [ ] **第 6 步：验证构建**

- [ ] **第 7 步：提交** — `feat(backend): JWT service, auth filter, security config`

---

### 任务 10：Auth 控制器 — 登录、刷新、me

**涉及文件：**
- `backend/src/main/java/com/shopsku/auth/AuthController.java`
- `backend/src/main/java/com/shopsku/auth/MeController.java`
- DTO 位于 `backend/src/main/java/com/shopsku/auth/dto/`：`LoginRequest`、`TokenResponse`、`RefreshRequest`、`MeResponse`
- 测试：`backend/src/test/java/com/shopsku/auth/AuthControllerIT.java`（Testcontainers）

**步骤：**

- [ ] **第 1 步：编写集成测试**
  - `@SpringBootTest` 使用 RANDOM_PORT，`@Testcontainers` PostgreSQL 15，`@DynamicPropertySource` 配置数据源
  - `@BeforeEach` 种子 admin 用户（`admin123` 的 BCrypt），引用已种子的 ADMIN 角色
  - 2 个用例：
    - 正确凭证登录 → 200，body 中 access/refresh token 均非空
    - 错误密码 → 401

- [ ] **第 2 步：创建 DTO**
  - `LoginRequest(@NotBlank username, @NotBlank password)`
  - `TokenResponse(String accessToken, String refreshToken, long expiresInSeconds, UserInfo user)`，嵌套 `UserInfo(id, username, displayName, role)`
  - `RefreshRequest(@NotBlank refreshToken)`
  - `MeResponse(id, username, displayName, role, permissions: List<String>)`

- [ ] **第 3 步：实现 `AuthController`（`/api/auth`）**
  - `POST /login`：校验凭证（用户不存在 / 非 ACTIVE / 密码不匹配 均抛 ApiException 401 AUTH_INVALID）；返回 access（15min）+ refresh（7d）+ user info
  - `POST /refresh`：解析 refresh token；加载用户；返回新的 access token
  - （`POST /logout` 在 Task 24 操作日志中补充）

- [ ] **第 4 步：实现 `MeController`（`/api/me`）**
  - GET，`@AuthenticationPrincipal Long userId` → 加载用户 → 返回带 `role.permissions` 的 MeResponse

- [ ] **第 5 步：运行集成测试** — 预期 2 个用例通过

- [ ] **第 6 步：提交** — `feat(backend): login/refresh/me endpoints with JWT`

---

### 任务 11：登录页（前端）

**涉及文件：**
- `frontend/src/api/client.ts`、`frontend/src/api/auth.ts`
- `frontend/src/auth/AuthProvider.tsx`、`frontend/src/auth/ProtectedRoute.tsx`、`frontend/src/auth/LoginPage.tsx`
- 修改 `frontend/src/App.tsx`
- 测试：`frontend/tests/LoginPage.test.tsx`

**步骤：**

- [ ] **第 1 步：创建 `api/client.ts`** — axios 实例，baseURL `/api`；请求拦截器自动添加 `Authorization: Bearer <token>`，token 来自 `localStorage.accessToken`；响应拦截器捕获 401 一次并尝试 refresh-token 重试，refresh 失败时清空 localStorage 并跳转 `/login`

- [ ] **第 2 步：创建 `api/auth.ts`** — 类型化包装：`authApi.login`、`authApi.me`、`authApi.logout`；导出接口 `LoginRequest`、`UserInfo`、`TokenResponse`、`MeResponse`

- [ ] **第 3 步：创建 `AuthProvider`（React Context）**
  - 挂载时：若 access token 存在，调用 `authApi.me()` 填充 user；失败则 logout
  - `login(username, password)`：调用 API，将 token 存到 localStorage，更新 user 状态
  - `logout()`：清空 token 与 user
  - 在 me() 解析或 localStorage 为空之前，loading 为 true

- [ ] **第 4 步：创建 `ProtectedRoute`** — loading 时渲染 antd `Spin`；无 user 时 `<Navigate to="/login" state={{from: location.pathname}} replace>`；否则渲染 children

- [ ] **第 5 步：创建 `LoginPage`** — 居中 antd Card，内含 Form（username/password 字段、提交按钮）；提交调用 `login()`；成功后跳转 `state.from` 或 `/`；失败时 antd `message.error("登录失败：用户名或密码错误")`

- [ ] **第 6 步：更新 `App.tsx`** — 外层包裹 `AuthProvider`；路由：`/login` 公开；`/` 受保护，渲染占位 "Dashboard placeholder"

- [ ] **第 7 步：编写 `LoginPage.test.tsx`** — 在 BrowserRouter + AuthProvider 中渲染，mock `authApi` 拒绝登录；断言 username/password 字段与提交按钮均渲染

- [ ] **第 8 步：验证构建 + 测试** — `npm run build && npm test`

- [ ] **第 9 步：提交** — `feat(frontend): login page with JWT auth provider`

---

### 任务 12：利润计算器 + 货币转换器（TDD）

**涉及文件：**
- `backend/src/main/java/com/shopsku/profit/Costs.java`、`ProfitCalculator.java`、`CurrencyConverter.java`
- 测试：`ProfitCalculatorTest.java`、`CurrencyConverterTest.java`

**步骤：**

- [ ] **第 1 步：先写 `ProfitCalculator` 失败用例（4 个）**
  - 各成本项均参与计算：给定 revenue 1000 + 完整成本，断言 gross/net/margin 公式
  - 零成本即全额利润：revenue 500，零成本 → gross=net=500，margin=1.0
  - 亏损场景：revenue 100 配高成本 → gross 为负、margin 为负
  - 零收入：0/0 情况 → margin 为 0（避免除零）

  在测试名中明确定义公式：
  - `grossProfit = revenue − (platformFee + fba + cogs + freight + tariff)`
  - `netProfit   = grossProfit − (ads + refund + other)`
  - `margin      = grossProfit / revenue`（revenue=0 时为 0）
  - 金额按 2 位小数 HALF_UP 取整，margin 按 4 位小数

- [ ] **第 2 步：先写 `CurrencyConverter` 失败用例（3 个，通过 `RateProvider` 接口让测试不依赖数据库）**
  - USD→CNY 使用 provider 给出的汇率
  - CNY 按 1:1 透传
  - 缺失汇率抛 IllegalArgumentException，消息包含 currency+date

- [ ] **第 3 步：运行测试，确认失败** — 编译错误

- [ ] **第 4 步：实现 `Costs`** — record，包含 8 个 BigDecimal 字段 + 静态 `zero()` 工厂

- [ ] **第 5 步：实现 `ProfitCalculator`** — 静态 `compute(BigDecimal revenueCny, Costs)` 返回 `Result(grossProfitCny, netProfitCny, marginPct)`；按指定规则 HALF_UP 取整

- [ ] **第 6 步：实现 `CurrencyConverter`**
  - `@Component`，构造器注入 `ExchangeRateRepository`
  - 实现嵌套 `RateProvider` 接口，调用 `repo.findRateByCurrencyAndRateDate`
  - 公开方法 `toCny(BigDecimal amount, String currency, LocalDate date)`：
    - currency=CNY → 直接返回（保留 2 位小数）
    - 否则经 provider 查汇率；缺失则抛 IllegalArgumentException（消息带 code）
    - 返回 amount × rate，按 2 位小数取整

- [ ] **第 7 步：运行测试** — 预期 7 个用例全部通过

- [ ] **第 8 步：提交** — `feat(backend): profit calculator and currency converter with tests`

---

### 任务 13：SKU 与类目 实体、仓储、控制器

**涉及文件：** `backend/src/main/java/com/shopsku/sku/{Category、Sku、CategoryRepository、SkuRepository、SkuService、SkuController}.java` + DTO `SkuUpsertRequest`、`SkuResponse`、`CategoryResponse`

**步骤：**

- [ ] **第 1 步：创建实体**
  - `Category`：id、name、parentId、insertable=false createdAt；transient `children: List<Category>`（默认空列表）
  - `Sku`：id、unique code、title、categoryId、costBasisCny BigDecimal 默认 ZERO、status 默认 "ACTIVE"、insertable=false 时间戳、deletedAt

- [ ] **第 2 步：创建仓储**
  - `CategoryRepository extends JpaRepository<Category, Long>`
  - `SkuRepository extends JpaRepository<Sku, Long>`，方法 `findByCode(String)` 与 `findByCodeContainingIgnoreCaseOrTitleContainingIgnoreCase(code, title, Pageable)`

- [ ] **第 3 步：创建 DTO**（record）

- [ ] **第 4 步：实现 `SkuService`**（接口隐式，方法如下）
  - `search(q, page, size) → Page<Sku>` — q 为空时 `findAll(PageRequest)`；否则调用模糊匹配方法
  - `requireByCode(code) → Sku` — 缺失时抛 ApiException NOT_FOUND_SKU
  - `upsert(SkuUpsertRequest) → Sku` — 按 code 查找、应用变更、保存
  - `categories() → List<Category>` — findAll

- [ ] **第 5 步：实现 `SkuController`（`/api`）**
  - GET `/skus` — 接收 `search`、`page`、`size`（上限 500），返回 Page<SkuResponse>
  - POST `/skus` — `@PreAuthorize("hasAnyRole('OPS','ADMIN')")`，upsert 后返回 SkuResponse
  - GET `/categories` — 返回 List<CategoryResponse>

- [ ] **第 6 步：创建 `frontend/src/api/skus.ts`** — 类型化包装：list(search, page, size)、categories()、upsert(req)

- [ ] **第 7 步：验证构建** — 后端与前端构建均成功

- [ ] **第 8 步：提交** — `feat(sku): entities, repos, CRUD controller and frontend api`

---

### 任务 14：汇率实体与仓储

**涉及文件：** `backend/src/main/java/com/shopsku/exchange/{ExchangeRate、ExchangeRateRepository、ExchangeRateController}.java`、`backend/src/main/resources/db/migration/V4__seed_exchange_rates.sql`

**步骤：**

- [ ] **第 1 步：创建 `ExchangeRate` 实体** — id、rateDate、currency、rateToCny、source 默认 'MANUAL'、insertable=false createdAt；可写字段提供 setter；唯一约束 `(rate_date, currency)`

- [ ] **第 2 步：创建 `ExchangeRateRepository`**，方法 `findRateByCurrencyAndRateDate(String, LocalDate) → Optional<BigDecimal>`（使用投影或派生查询，仅取 rate 字段）

- [ ] **第 3 步：编写 V4 迁移脚本** — 向 `exchange_rate` 插入 `CURRENT_DATE` 的 USD/EUR/GBP/JPY/CNY 汇率（示例：USD 7.20、EUR 7.80、GBP 9.10、JPY 0.048、CNY 1.00，source 'MANUAL'）

- [ ] **第 4 步：创建 `ExchangeRateController`（`/api/exchange-rates`）**
  - GET `/lookup?currency=USD&date=YYYY-MM-DD` — 返回 `{currency, date, rateToCny}` 或 404 NOT_FOUND_RATE
  - （完整 CRUD 在 1C 管理端提供；1A 阶段仅做只读诊断）

- [ ] **第 5 步：验证** — 全栈启动；`curl -s -X POST /api/auth/login` 返回 token JSON

- [ ] **第 6 步：提交** — `feat(exchange): rate entity, repository, lookup endpoint, dev seed`

---

### 任务 15：Excel 导入 — 实体与仓储

**涉及文件：** `backend/src/main/java/com/shopsku/importdata/`
- 枚举：`ImportSource {EXCEL, AMAZON_API}`、`BatchStatus {PENDING, COMMITTED, FAILED, DISCARDED}`
- 实体：`ImportBatch`、`ImportError`、`SkuSalesRecord`
- 仓储：`ImportBatchRepository`、`ImportErrorRepository`、`SkuSalesRecordRepository`

**步骤：**

- [ ] **第 1 步：创建两个枚举**

- [ ] **第 2 步：创建 `ImportBatch`**
  - 按 spec §4 字段：id、source（enum STRING）、filename、apiAccountId、periodFrom/To、rowCount、status（enum STRING）、errorCount、createdBy、insertable=false createdAt、committedAt
  - 可写字段提供 setter

- [ ] **第 3 步：创建 `ImportError`**
  - id、batchId、rowNo、field、message、rawValue、insertable=false createdAt
  - 静态工厂 `of(batchId, rowNo, field, message, rawValue)`

- [ ] **第 4 步：创建 `SkuSalesRecord`**
  - 所有字段按 spec §4；costs 使用 `Map<String, BigDecimal>` 配 `@JdbcTypeCode(SqlTypes.JSON)`，rawRow 使用 `Map<String, Object>` jsonb
  - 所有可写字段提供 setter；id/createdAt/deletedAt 不暴露 setter（deletedAt 仅在内部软删除路径中设置，1A 不对外开放）

- [ ] **第 5 步：创建仓储**
  - `ImportBatchRepository`：继承 `JpaRepository<ImportBatch, Long>`；方法 `findAllByOrderByCreatedAtDesc(Pageable)`；`@Modifying @Query` 方法 `deleteSalesByBatch(Long batchId)`（native 或 JPQL）
  - `ImportErrorRepository`：`findByBatchIdOrderByRowNoAsc(Long)`、`countByBatchId(Long)`
  - `SkuSalesRecordRepository`：native `@Modifying @Query` `upsert(...)`，使用 `INSERT ... ON CONFLICT (sku_id, platform_code, sale_date) WHERE deleted_at IS NULL DO UPDATE SET ...`，并在 SQL 内将 `:costsJson`、`:rawJson` cast 到 jsonb

  注：upsert 签名参数较多。costs/rawRow 以 JSON 字符串传入，在 SQL 内 cast。

- [ ] **第 6 步：验证构建** — `mvn -q -DskipTests package`

- [ ] **第 7 步：提交** — `feat(import): batch/error/sales-record entities and upsert repo`

---

### 任务 16：Excel 解析器、校验器、预览/提交/作废接口

**涉及文件：**
- `ExcelRowDto` — record，对应 14 列模板（rowNo、skuCode、platformCode、saleDate、qty、grossRevenue、currency、cogs、freight、tariff、platformFee、fba、ads、refund、other）
- `ExcelRowValidator` — 纯函数
- `ExcelImportService`
- `MatViewRefresher`（组件）
- `JsonbHelper`（工具类）
- `ImportTemplateGenerator`
- `ImportController`
- DTO：`ImportPreviewResponse`
- 测试：`ExcelRowValidatorTest`

**步骤：**

- [ ] **第 1 步：先写 `ExcelRowValidator` 失败用例（4 个）**
  - 合法行通过
  - 缺失 sku_code 报错并附带字段名
  - gross_revenue 为负数报错
  - 未知 currency 报错
  - 允许的 currency：USD/EUR/GBP/JPY/CNY/CAD/AUD；允许的 platform：AMAZON/TEMU/SHOPIFY/MANUAL

- [ ] **第 2 步：运行测试，确认失败**

- [ ] **第 3 步：实现 `ExcelRowDto`** — record，含上述 14 个字段

- [ ] **第 4 步：实现 `ExcelRowValidator`** — 按上述规则；返回 `Result(valid, List<Error(field,message)>)`

- [ ] **第 5 步：运行测试** — 预期 4 个用例通过

- [ ] **第 6 步：实现 `MatViewRefresher`** — `@Component`，注入 `EntityManager`；`@Transactional` 的 `refresh()` 方法执行 `REFRESH MATERIALIZED VIEW CONCURRENTLY mat_view_daily_profit`；吞掉异常（记 warn）— 看板在刷新失败时回退到原始聚合

- [ ] **第 7 步：实现 `JsonbHelper`** — 封装 Jackson ObjectMapper；`stringify(Object) → String`

- [ ] **第 8 步：实现 `ImportTemplateGenerator`** — 使用 EasyExcel 写出空表，表头与 ExcelRowDto 字段一致；返回 byte[]

- [ ] **第 9 步：实现 `ExcelImportService.upload(MultipartFile, String username)`**
  - 创建 ImportBatch（source=EXCEL、filename、status=PENDING、createdBy=userId）
  - 使用 EasyExcel 流式 `ReadListener<ExcelRowDto>` 遍历行
  - 每行：运行校验器；失败则保存 ImportError 并加入响应的 error 列表；通过则按 code 查找 Sku；找不到则保存错误；找到则经货币转换计算收入，由 `ProfitCalculator` 计算利润/毛利率，保存 SkuSalesRecord（通过 batch_id 关联）
  - 更新 batch 的 rowCount/errorCount；返回 `ImportPreviewResponse(batchId, rowCount, errorCount, sample[:100], errors)`

- [ ] **第 10 步：实现 `ExcelImportService.commit(Long batchId, String username)`**
  - 加载 batch；若非 PENDING 则抛 CONFLICT_BATCH_STATE
  - 读取所有 batch_id = batchId 的 SkuSalesRecord
  - 对每条调用 `records.upsert(...)`（native UPSERT）以保证唯一性
  - 更新 batch：status=COMMITTED、committedAt=now()
  - 调用 `matViewRefresher.refresh()`
  - 返回导入条数

- [ ] **第 11 步：实现 `ExcelImportService.discard(Long batchId)`**
  - 加载 batch；若非 PENDING 则抛 CONFLICT
  - `batches.deleteSalesByBatch(batchId)` 然后将 batch 标记为 DISCARDED
  - （操作日志条目由 Task 24 的 AOP 写入）

- [ ] **第 12 步：实现 `ImportController`（`/api`）**
  - POST `/imports`（multipart，字段 `file`）— 调用 `imports.upload(file, usernameOf(userId))`
  - GET `/imports/{id}/preview` — 从 DB 的 error 表返回预览（无需重放文件）
  - POST `/imports/{id}/commit` — 调用 `imports.commit`
  - DELETE `/imports/{id}` — 调用 `imports.discard`
  - GET `/skus/template` — 生成 XLSX 并以 attachment 头返回
  - 注入 `UserRepository` 以解析 `usernameOf(userId)`

- [ ] **第 13 步：端到端验证**
  - 全栈启动；登录获取 token；`GET /api/skus/template` 返回 XLSX（file 命令识别为 Microsoft Excel）

- [ ] **第 14 步：提交** — `feat(import): Excel parser, validator, preview/commit/discard endpoints`

---

### 任务 17：导入历史接口

**涉及文件：** DTO `ImportHistoryResponse`；修改 `ImportController`

**步骤：**

- [ ] **第 1 步：创建 `ImportHistoryResponse`** record — id、source、filename、rowCount、errorCount、status、createdAt、committedAt

- [ ] **第 2 步：在 `ImportController` 增加接口**
  - GET `/imports?page=0&size=50` — 分页历史（size 上限 500）
  - GET `/imports/{id}` — 单批详情
  - 两者均返回 ImportHistoryResponse

- [ ] **第 3 步：验证构建**

- [ ] **第 4 步：提交** — `feat(import): history list and detail endpoints`

---

### 任务 18：导入相关前端页面

**涉及文件：** `frontend/src/api/imports.ts`、`frontend/src/pages/ImportPage.tsx`、`ImportPreviewPage.tsx`、`ImportHistoryPage.tsx`；修改 `frontend/src/App.tsx`

**步骤：**

- [ ] **第 1 步：创建 `api/imports.ts`** — 类型化包装：`upload(file)`（multipart）、`preview(id)`、`commit(id)`、`discard(id)`、`history(page, size)`、`template()`（返回 Blob）

- [ ] **第 2 步：创建 `ImportPage`**
  - antd Card，标题"导入 SKU 销售数据"，右上角"下载模板"按钮
  - 下载处理：拉取模板 Blob，创建 object URL，通过 anchor 触发下载，释放 URL
  - antd `Dragger`（Upload.Dragger），接受 `.xlsx,.xls,.csv`，单文件
  - `beforeUpload`（异步）：调用 `importApi.upload`，成功后跳转 `/imports/:id/preview`；失败时用服务端错误信息 antd message 提示；返回 `false` 阻止默认上传

- [ ] **第 3 步：创建 `ImportPreviewPage`**
  - 通过 `useParams` 取 `id`
  - 加载预览；显示 Alert 横幅（0 错误为成功，否则为警告）
  - 两张表格："抽样（前 100 行）"（列：rowNo/skuCode/platform/saleDate/qty/revenue/currency）；"错误行"（仅在有错误时显示，列：rowNo/field/message/rawValue，20 行/页）
  - 头部操作："取消"（调用 discard，返回上一页）和"确认提交"（调用 commit，成功后跳转 `/dashboard`）

- [ ] **第 4 步：创建 `ImportHistoryPage`**
  - antd Table，列：id、source（Tag）、filename、rowCount、errorCount（>0 用红色 Tag）、status（带色 Tag）、createdAt、committedAt、操作列 "预览" Link
  - 右上角"新建导入"按钮，跳转 `/imports/new`

- [ ] **第 5 步：在 `App.tsx` 注册路由** — 受保护路由 `/imports`、`/imports/new`、`/imports/:id/preview`

- [ ] **第 6 步：验证构建**

- [ ] **第 7 步：提交** — `feat(frontend): import upload, preview, history pages`

---

### 任务 19：平台连接器接口、实体、仓储

**涉及文件：** `backend/src/main/java/com/shopsku/platform/`
- `Platform` 枚举（AMAZON/TEMU/SHOPIFY/MANUAL）
- `PlatformAccount` 实体
- `PlatformAccountRepository`
- `PlatformConnector` 接口
- `SyncJob` 实体
- `SyncJobRepository`

**步骤：**

- [ ] **第 1 步：按 spec §4 创建枚举与实体**

- [ ] **第 2 步：创建 `PlatformAccountRepository`** — 方法 `findByPlatformCode(Platform)`、`findByPlatformCodeAndAccountLabel(...)`

- [ ] **第 3 步：创建 `PlatformConnector` 接口**
  - `platform() → Platform`
  - `fetch(LocalDate from, LocalDate to) → List<RawRecord>`
  - 嵌套 record `RawRecord(externalOrderId, skuCode, currency, grossRevenue, qty, saleDate, costs: Map<String, BigDecimal>)`

- [ ] **第 4 步：创建 `SyncJob` 实体** + `SyncJobRepository extends JpaRepository<SyncJob, Long>`

- [ ] **第 5 步：验证构建**

- [ ] **第 6 步：提交** — `feat(platform): connector interface, PlatformAccount, SyncJob entities`

---

### 任务 20：Amazon 连接器 + 同步服务 + 接口

**涉及文件：**
- `backend/src/main/java/com/shopsku/platform/AmazonConnector.java`（桩）
- `backend/src/main/java/com/shopsku/platform/PlatformSyncService.java`
- `backend/src/main/java/com/shopsku/platform/PlatformController.java`
- DTO：`SyncStatusResponse`、`PlatformAccountResponse`
- `backend/src/main/resources/db/migration/V5__seed_amazon_account.sql`
- 测试：`PlatformSyncServiceTest`

**步骤：**

- [ ] **第 1 步：实现 `AmazonConnector`（1A 阶段为桩）**
  - `@Component`；读取 `app.amazon.lwa-client-id` 决定 `enabled`
  - `platform()` 返回 AMAZON
  - `fetch(...)`：disabled 时抛 ApiException 412 `UPSTREAM_AMAZON_NOT_CONFIGURED`；否则返回 `List.of()`（生产环境的 SP-API orders/finances 分页调用后续接入）

- [ ] **第 2 步：实现 `PlatformSyncService`**
  - `start(Platform, from, to, triggeredBy) → SyncJob`：创建 SyncJob（PENDING），保存，触发 `runAsync(jobId, platform, from, to)`
  - `@Async void runAsync(Long, Platform, LocalDate, LocalDate)`：
    - 标记 job RUNNING + startedAt
    - 通过注入的 `List<PlatformConnector>` 按 `platform()` 解析连接器（EnumMap 索引）
    - 调用 `fetch(from, to)`；成功则创建 ImportBatch（Amazon 时 source=AMAZON_API，否则 EXCEL；status=COMMITTED；rowCount；periodFrom/To；committedAt=now）
    - 每条 RawRecord：查找 SKU；缺失则写 ImportError；否则经货币转换 + ProfitCalculator 计算利润，通过 `records.upsert(...)` 写入
    - 标记 job SUCCEEDED、rowsImported 计数、progress 100、finishedAt；调用 `matViewRefresher.refresh()`
    - 任何异常：标记 FAILED 与 lastError、finishedAt
  - 所有写入在 service 层事务边界内；MatViewRefresher 内部吞掉自身错误

- [ ] **第 3 步：编写 Testcontainers 集成测试**
  - 提供 `@TestConfiguration` bean，将真实 AmazonConnector 替换为返回固定 RawRecord（USD 100、2 qty、today、platformFee=10、fba=5）的桩
  - 种子 admin 用户、SKU `SKU-001`、当日 USD→CNY=7.20 汇率
  - 调用 `sync.start(AMAZON, today, today, adminId)`，用 Awaitility 等待最多 15s 直到 job 进入 SUCCEEDED 且 rowsImported=1

- [ ] **第 4 步：运行测试** — 预期通过

- [ ] **第 5 步：实现 `PlatformController`（`/api`）**
  - POST `/platforms/{platform}/sync?from&to` — 触发同步，返回 `{jobId, status}`
  - GET `/platforms/{platform}/sync/{jobId}` — 返回 SyncStatusResponse
  - GET `/platforms` — 列出所有账号的 PlatformAccountResponse

- [ ] **第 6 步：添加 V5 迁移** — 插入占位 AMAZON 账号 `(platform_code='AMAZON', account_label='default', credentials=NULL, status='ACTIVE')`，让 list 接口有数据可显示

- [ ] **第 7 步：验证构建 + 集成测试**

- [ ] **第 8 步：提交** — `feat(platform): Amazon connector stub, sync service with async job, endpoints`

---

### 任务 21：看板后端

**涉及文件：**
- `backend/src/main/java/com/shopsku/dashboard/DashboardRepository.java`
- `backend/src/main/java/com/shopsku/dashboard/DashboardService.java`
- `backend/src/main/java/com/shopsku/dashboard/DashboardController.java`
- DTO：`OverviewResponse`、`Kpis`、`TrendPoint`、`Waterfall`、`PlatformCompare`、`CategoryMargin`、`LossTrend`、`SkuTableRow`、`SkuDetailResponse`
- 测试：`DashboardServiceIT`

**步骤：**

- [ ] **第 1 步：创建 DTO（record）**
  - `OverviewResponse(Kpis kpis, List<TrendPoint> trend, Waterfall waterfall, List<PlatformCompare> platformCompare, List<CategoryMargin> categoryMargin, LossTrend lossTrend)`
  - `Kpis(totalRevenueCny, totalGrossProfitCny, totalNetProfitCny, grossMarginPct, netMarginPct, lossSkuCount, lossAmountCny, adsPctOfRevenue, refundPctOfRevenue)` — 除 lossSkuCount 为 long 外，其余 BigDecimal
  - `TrendPoint(date, platform, revenue, grossProfit, netProfit)`
  - `Waterfall(List<Step>)`，`Step(label, amount)`
  - `PlatformCompare(platform, revenueCny, grossProfitCny, netProfitCny, grossMarginPct)`
  - `CategoryMargin(categoryId, categoryName, revenueCny, grossMarginPct)`
  - `LossTrend(List<Point>)`，`Point(date, lossCount, lossAmount)`
  - `SkuTableRow(skuId, skuCode, skuTitle, platform, totalQty, revenueCny, costCny, grossProfitCny, netProfitCny, grossMarginPct)`
  - `SkuDetailResponse(summary, daily, costs, platforms)`，嵌套 `SkuSummary`、`DailyRecord`、`Costs`、`PlatformBreakdown`

- [ ] **第 2 步：实现 `DashboardRepository`**
  - 对 `mat_view_daily_profit` 的原生 SQL 聚合，必要时与 `sku` 联表（按 categoryId 过滤）
  - 支持过滤：日期范围、平台列表（`ANY(:platforms)`）、categoryId、lossOnly（HAVING 子句）
  - 返回 `List<AggRow>` record，含 date/platform 与各 SUM 列

- [ ] **第 3 步：实现 `DashboardService`**
  - `overview(from, to, platforms, categoryId, lossOnly)`：
    - 从 repo 聚合行
    - 计算总额（revenue、gross、net、每个成本键）
    - 构建 Kpis（margin = gross/revenue，0 守卫；adsPct = ads/revenue；等等）
    - 构建 Trend（直接映射每条 AggRow）
    - 构建 Waterfall：revenue → -platformFee → -fba → -cogs → -(freight+tariff) → -ads → -(refund+other) → net
    - 按平台分组 → PlatformCompare 列表
    - 原生 SQL 联表 category LEFT JOIN mat_view → CategoryMargin 列表
    - LossTrend：过滤 grossProfit<0 的行 → Point
  - `skuTable(from, to, platforms, categoryId, lossOnly, search, page, size, sort)`：
    - 原生 SQL，`GROUP BY (s.id, s.code, s.title, m.platform_code)`
    - lossOnly → `HAVING SUM(gross) < 0`
    - 排序白名单：`revenue` / `profit` / `margin`；方向 `asc`（默认）/ `desc`
    - 默认排序 `profit asc`（最负在前）
    - `setFirstResult/setMaxResults` 实现分页；单独 count distinct (sku, platform)
    - 映射到 SkuTableRow 并计算 margin
  - `skuDetail(skuId, from, to)`：
    - 单行 summary，联表 sku + category + mat_view
    - daily 行来自 mat_view，按日期、平台排序
    - costs：对原始 `sku_sales_record.costs` JSONB 8 个键求 SUM
    - platforms breakdown：`GROUP BY platform_code`
    - SKU 不存在返回 null（控制器映射为 404）

  service 内的辅助函数：`sum(rows, accessor)`、`pct(part, whole)`，HALF_UP/4 位小数取整

- [ ] **第 4 步：实现 `DashboardController`（`/api/dashboard`）**
  - GET `/overview` — 参数 from、to（LocalDate ISO）、platform（多值）、categoryId、lossOnly（默认 false）→ OverviewResponse
  - GET `/skus` — 同样的过滤 + search、page（默认 0）、size（默认 50，最大 500）、sort（默认 `profit:asc`）→ Page<SkuTableRow>
  - GET `/skus/{id}` — from/to → SkuDetailResponse 或 404
  - GET `/export` — 与 skus 相同，但以 CSV body 写出（header + 行），attachment 头与 `Content-Type: text/csv`

- [ ] **第 5 步：编写集成测试**
  - 种子：2 个 SKU、当日 USD 汇率、一条 Amazon 记录（10 qty、100 USD、720 CNY、成本后 gross 50）、一条 Shopify 记录（5 qty、50 USD、360 CNY、成本后 gross -50）
  - 手动 `REFRESH MATERIALIZED VIEW mat_view_daily_profit`
  - 调用 `overview(today, today)`；断言 totalRevenueCny = 1080.00，totalNetProfitCny = 0.00

- [ ] **第 6 步：运行测试**

- [ ] **第 7 步：提交** — `feat(dashboard): service computing KPIs, trend, waterfall, sku table, detail`

---

### 任务 22：看板前端 — 主页

**涉及文件：**
- `frontend/src/api/dashboard.ts`、`frontend/src/hooks/useFilters.ts`
- `frontend/src/components/{FilterBar、KpiCard、TrendChart、WaterfallChart、PlatformCompareChart、SkuTable、AppLayout}.tsx`
- `frontend/src/pages/DashboardPage.tsx`
- `frontend/src/styles.css`
- 修改 `frontend/src/App.tsx`

**步骤：**

- [ ] **第 1 步：创建 `api/dashboard.ts`**
  - 定义 `/api/dashboard/*` 返回的所有 DTO 的 interface
  - `dashboardApi.overview(filters)`、`dashboardApi.skus(filters, page, size, sort)`、`dashboardApi.detail(id, from, to)`、`dashboardApi.exportUrl(filters)`（返回 `/api/dashboard/export?...`）
  - 辅助 `filterParams(f)`：剔除空字段、platform 序列化为重复参数

- [ ] **第 2 步：创建 `useFilters` hook**
  - 默认范围：`from = today - 29 days`，`to = today`
  - 状态：`from, to, platform (string[]), lossOnly (bool), search (string)`
  - 暴露 memoized 对象与 setter
  - 空 platform 数组在序列化时视为 `undefined`

- [ ] **第 3 步：创建 `KpiCard`** — antd `Card` size small，内含 `Statistic`；props：title/value/suffix/precision/color

- [ ] **第 4 步：创建 `TrendChart`** — echarts-for-react 折线图
  - X 轴：按日期排序去重
  - 系列：每个平台两条线（revenue + grossProfit），平滑曲线，不同颜色
  - 图例置于顶部，可滚动
  - 高度 280，tooltip axis trigger

- [ ] **第 5 步：创建 `WaterfallChart`** — echarts 柱状图，x 轴标签旋转
  - 正值绿色，负值红色
  - Y 轴显示金额，tooltip axis trigger

- [ ] **第 6 步：创建 `PlatformCompareChart`** — 每个平台分组柱（revenue + grossProfit）

- [ ] **第 7 步：创建 `FilterBar`** — antd Card size small；控件：RangePicker（onChange 更新 from/to）、多选 platform、Switch "仅亏损"、Input.Search "搜 SKU/标题"、Button "⟳ 同步"、Button "导出 CSV"、lastSync 文本

- [ ] **第 8 步：创建 `SkuTable`** — antd Table，列：
  - SKU（Link 到 `/skus/:id`）、标题（ellipsis）、平台、销量、销售额、毛利（负数红色）、毛利率、操作（Link 到 `/tasks/new?sku=...`）
  - `rowClassName`：当 grossProfitCny<0 时加 `loss-row` 类
  - 分页由 props 同步

  在 `styles.css` 中加入 `.loss-row` 样式（红色背景，hover 加深）

- [ ] **第 9 步：创建 `AppLayout`** — antd Layout：Header（logo + 用户信息 + 登出按钮）、Sider（菜单 4 项：/dashboard、/imports、/platforms、/operation-logs）、Content 渲染 `<Outlet />`

- [ ] **第 10 步：创建 `DashboardPage`**
  - 使用 `useFilters`
  - 状态：overview、rows、total、page、size、loading、lastSync
  - 副作用：filter/page/size 变化时重新加载
  - 渲染顺序：FilterBar → 6 张 KpiCard 一行 → TrendChart（col 16）+ WaterfallChart（col 8）一行 → PlatformCompareChart（col 12）+ CategoryMargin 列表（col 12）一行 → SkuTable 装入 Card
  - "导出 CSV" 按钮在新窗口打开 `dashboardApi.exportUrl(f)`
  - "同步" 按钮显示占位 info 消息（完整同步 UI 在 PlatformSyncPage）

- [ ] **第 11 步：更新 `App.tsx`** — 在受保护的 layout 路由中包裹 Dashboard 与导入相关页面以及后续页面；根 `/` 重定向到 `/dashboard`

- [ ] **第 12 步：验证构建**

- [ ] **第 13 步：提交** — `feat(frontend): dashboard page with filters, KPIs, trend, waterfall, sku table`

---

### 任务 23：SKU 详情前端

**涉及文件：** `frontend/src/pages/SkuDetailPage.tsx`；修改 `frontend/src/App.tsx`

**步骤：**

- [ ] **第 1 步：创建 `SkuDetailPage`**
  - 从 URL 读 `:id`，从 query 读 `from`/`to`（默认最近 30 天）
  - 挂载时调用 `dashboardApi.detail(id, from, to)`
  - 4 个 antd Card：基础信息（Descriptions — 类目、totalQty、revenue、gross、net、margin）、成本拆解（8 个成本键）、每日表格（20 行/页）、平台对比柱图（echarts）

- [ ] **第 2 步：在受保护 AppLayout 路由组添加路由** `/skus/:id`

- [ ] **第 3 步：验证构建并提交** — `feat(frontend): SKU detail page with cost breakdown and daily records`

---

### 任务 24：OperationLog — 实体、服务、AOP 切面

**涉及文件：**
- `backend/src/main/java/com/shopsku/operationlog/`
  - `ActionType` 枚举（LOGIN、LOGOUT、REFRESH、IMPORT_UPLOAD、IMPORT_COMMIT、IMPORT_DISCARD、SYNC_START、SYNC_FAIL、DASHBOARD_EXPORT、ROLE_CHANGE、USER_CREATE、USER_DISABLE）
  - `OperationLog` 实体（payload 为 jsonb，使用 `@JdbcTypeCode`）
  - `OperationLogRepository`
  - `OperationLogService`（异步写入）
  - `OperationLogAspect`（AOP）
  - `LogAction` 注解（value、targetType、targetId）
- 测试：`OperationLogServiceTest`

**步骤：**

- [ ] **第 1 步：创建实体、枚举、仓储**
  - `OperationLog`：按 spec §4 全部字段，setter，jsonb payload
  - `OperationLogRepository`：3 个查询方法（按日期范围、可选 actor、可选 action 过滤），按 createdAt DESC 排序

- [ ] **第 2 步：实现 `OperationLogService`**
  - `@Async("logExecutor")` 的 `log(...)` 方法：按入参构造实体，从 MDC 读 traceId，从 X-Forwarded-For 取客户端 IP（取不到再 RemoteAddr），取 User-Agent 头；持久化；吞掉任何异常并 WARN（绝不能让日志失败拖垮请求）

- [ ] **第 3 步：编写测试**
  - Spring Boot Test + Testcontainers；调用 `log(1L, "admin", LOGIN, null, null, Map.of("username","admin"), mockRequest)`；Awaitility 最多 5s；断言仓储中已写入对应 LOGIN 行

- [ ] **第 4 步：实现 `OperationLogAspect` 与 `LogAction` 注解**
  - 在标注 `@LogAction` 的方法上加 `@Around`
  - 放行业务调用，然后尝试写日志（try/catch；绝不抛异常）
  - 从 `SecurityContextHolder` 取 actor — principal 是 Long userId（JwtAuthFilter 设置），通过 UserRepository 查 username
  - 从 `RequestContextHolder` 取 HttpServletRequest
  - 构造 payload：至少 `argsCount`，可选解析 targetId（1A 阶段 SpEL 可选）

- [ ] **第 5 步：标注各控制器**
  - `ImportController.upload` → `@LogAction(IMPORT_UPLOAD)`
  - `ImportController.commit` → `@LogAction(value=IMPORT_COMMIT, targetType="batch")`
  - `ImportController.discard` → `@LogAction(value=IMPORT_DISCARD, targetType="batch")`
  - `AuthController.login` → `@LogAction(LOGIN)`
  - 在 `AuthController` 新增 `POST /api/auth/logout`，标注 `@LogAction(LOGOUT)`（简单实现：清空 context，返回 204）
  - `DashboardController.export` → `@LogAction(DASHBOARD_EXPORT)`
  - `PlatformController.startSync` → `@LogAction(value=SYNC_START, targetType="platform")`

- [ ] **第 6 步：运行测试**

- [ ] **第 7 步：提交** — `feat(operationlog): entity, service, AOP aspect with annotation`

---

### 任务 25：操作日志接口 + 前端页面

**涉及文件：**
- `backend/src/main/java/com/shopsku/operationlog/OperationLogController.java`
- DTO `OperationLogResponse`
- `frontend/src/api/operationLogs.ts`
- `frontend/src/pages/OperationLogPage.tsx`

**步骤：**

- [ ] **第 1 步：创建 DTO** record，字段镜像实体（去掉内部列）

- [ ] **第 2 步：实现 `OperationLogController`（`/api/operation-logs`）**
  - GET `/` — 参数 from/to（OffsetDateTime）、可选 actor、可选 action、page、size（最大 500）
  - GET `/{id}` — 单条日志
  - 返回 Page<OperationLogResponse>

- [ ] **第 3 步：创建 `frontend/src/api/operationLogs.ts`** — 类型化包装

- [ ] **第 4 步：创建 `OperationLogPage`**
  - antd RangePicker，showTime，默认最近 7 天
  - antd Select 作为 action 类型过滤（allowClear，选项来自 ActionType 列表）
  - Table 列：createdAt（格式化）、actorUsername、action（Tag）、target 摘要、ip、traceId
  - 范围或 action 变化时重新加载

- [ ] **第 5 步：在受保护 AppLayout 添加路由** `/operation-logs`

- [ ] **第 6 步：验证构建并提交** — `feat(operationlog): endpoint and frontend page`

---

### 任务 26：1B 占位任务页

**涉及文件：** `frontend/src/pages/TaskComingSoonPage.tsx`；修改 `frontend/src/App.tsx`

**步骤：**

- [ ] **第 1 步：创建页面** — 解释 1B 范围，显示 query 参数中的目标 SKU，提供返回看板的按钮

- [ ] **第 2 步：在受保护 AppLayout 添加路由** `/tasks/new`

- [ ] **第 3 步：验证构建并提交** — `feat(frontend): task page placeholder for 1B`

---

### 任务 27：平台同步前端页面

**涉及文件：**
- `frontend/src/api/platforms.ts`
- `frontend/src/pages/PlatformSyncPage.tsx`

**步骤：**

- [ ] **第 1 步：创建 API** — 类型化包装：`list()`、`startSync(platform, from, to)`、`status(platform, jobId)`

- [ ] **第 2 步：创建 `PlatformSyncPage`**
  - 两张 Card：「平台账号」（表格，每行一个 RangePicker + 同步按钮，点击调用 startSync 然后每 2s 轮询 status 直至 SUCCEEDED/FAILED）和「同步任务进度」（展示进行中的 job 表格）
  - 存在 lastError 时显示

- [ ] **第 3 步：在受保护 AppLayout 添加路由** `/platforms`

- [ ] **第 4 步：验证并提交** — `feat(frontend): platform sync page with manual trigger and status polling`

---

### 任务 28：Playwright E2E — 登录 + 导入 + 看板

**涉及文件：** `frontend/playwright.config.ts`、`frontend/tests/e2e/auth-and-import.spec.ts`

**步骤：**

- [ ] **第 1 步：创建 `playwright.config.ts`**
  - testDir `./tests/e2e`，fullyParallel false，workers 1，retries 0
  - baseURL `http://localhost:5173`，trace retain-on-failure
  - webServer：`docker compose -f ../ops/docker-compose.yml up`，url `http://localhost:5173`，timeout 120s，reuseExistingServer true
  - 项目：chromium / Desktop Chrome

- [ ] **第 2 步：编写 `auth-and-import.spec.ts`**
  - `beforeAll`：确保 fixtures 目录存在，写入一个最小的 CSV（2 行：E2E-SKU-1 AMAZON revenue 100 USD；E2E-SKU-2 SHOPIFY revenue 50 USD）— 假定 `E2E-SKU-1` 与 `E2E-SKU-2` 已存在（后续任务会由 admin 种子；当前导入可能校验失败，可相应调整断言）
  - 用例：导航 `/login`，填写 admin/admin123，提交，期望 URL 匹配 `/dashboard`；前往 `/imports/new`，设置文件输入为该 CSV，期望 URL 匹配 `/preview`；点击 "确认提交"，期望 URL 匹配 `/dashboard`；断言 "总销售额" KPI 可见
  - 注：开发阶段空看板可接受 — 断言仅校验页面渲染了 KPI 标签

- [ ] **第 3 步：加入脚本并运行**
  - 在 `frontend/` 下：`npm run e2e:install` 再 `npm run e2e`
  - 预期：1 个用例在已启动的栈上通过

- [ ] **第 4 步：提交** — `test(e2e): login + import + dashboard happy path`

---

### 任务 29：README 与最终润色

**涉及文件：** 顶层 `README.md`

**步骤：**

- [ ] **第 1 步：编写顶层 README**
  - 简要介绍 + 设计文档链接
  - 阶段范围（仅 1A — 显式列出非目标）
  - 快速上手（`ops/.env` → `docker compose up --build`，列出 URL）
  - 仓库结构指引
  - 本地开发命令（后端 `mvn spring-boot:run`，前端 `npm run dev`，测试 `mvn test` / `npm test` / `npm run e2e`）
  - 指向 1B/1C 后续

- [ ] **第 2 步：提交** — `docs: top-level README for Phase 1A`

---

## 自审清单（完工前必跑）

完成全部 29 个任务后，实现者逐项核对：

- [ ] **设计文档覆盖：** 设计文档 §2–§16 每个章节都能指认至少一个对应实现任务（手工交叉对照）
- [ ] **构建干净：** `backend/` 下 `mvn -q -DskipTests package` 与 `frontend/` 下 `npm run build` 均成功
- [ ] **测试全绿：** `backend/` 下 `mvn -q test`（含 Testcontainers），`frontend/` 下 `npm test && npm run e2e` 均通过
- [ ] **无占位词：** 在步骤内容中 grep `TODO`、`TBD`、`"implement later"`、`"similar to"` — 应为零
- [ ] **类型一致性：** `BatchStatus` 枚举值（PENDING/COMMITTED/FAILED/DISCARDED）在 `ImportBatch`、`ImportController`、`ExcelImportService`、`PlatformSyncService` 间一致；`ActionType` 在 service 与 AOP 间一致
- [ ] **端点路径：** 所有 REST 端点与 spec §8 完全一致（`/api/...`）
- [ ] **JWT/角色：** `@PreAuthorize` 与 SecurityConfig 与 spec §11 一致
- [ ] **货币：** USD/EUR/GBP/JPY → CNY 路径覆盖；缺失汇率在预览/提交阶段以清晰错误失败
- [ ] **无密钥入库：** `.env`、`*.local` 在 `.gitignore` 中；V2 种子使用的 bcrypt 哈希仅用于开发环境
- [ ] **Docker compose：** `docker compose up` 让 3 个服务全部健康；`curl /api/health` 返回 UP

---

## 实现者提示

- 使用 `mvn -q`（quiet）减少日志噪音；失败时回退到完整输出
- 跑 Testcontainers 测试时确保本地 Docker 已运行
- `MatViewRefresher` 故意吞掉异常 — 物化视图过期或不可用时，看板查询应优雅回退
- AOP `OperationLogAspect` 故意吞掉异常 — 日志绝不能拖垮请求
- 前端路由 `/imports/new` 是上传页；`/imports` 是历史列表
- 偏好 `Map.of` / `List.of` 风格；DTO 全部使用 Java record
- 当步骤说"验证构建"时，指完整的 `mvn -q -DskipTests package` 或 `npm run build` — 失败立即暴露
- "提交"步骤含义：`git add <具体文件> && git commit -m "<conventional message>"` — 严禁提交密钥、生成的 `target/`、`node_modules/`