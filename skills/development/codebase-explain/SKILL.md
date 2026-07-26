---
name: explain-codebase
description: 生成对代码库的全面概览，用于新成员入门、知识传承或架构理解。适用于用户说“解释这个项目”“这个代码库是怎么工作的”“带我入门”“给我一个整体概览”“我刚接触这个项目”“带我过一遍架构”或“帮我梳理这个代码库”。
allowed-tools: Read, Grep, Glob, Bash
---

# 代码库说明技能

在解释一个代码库时，请遵循这一套结构化流程。目标是让他人能够全面理解项目，并有信心开始贡献。

## 1. 探索与发现 — 扫描项目

在解释任何内容之前，先收集信息：

### 项目身份
```bash
# 这个项目是什么？
cat README.md 2>/dev/null
cat package.json 2>/dev/null | grep -E '"name"|"description"|"version"'
cat pyproject.toml 2>/dev/null | head -20
cat Cargo.toml 2>/dev/null | head -20
cat go.mod 2>/dev/null | head -5
cat pom.xml 2>/dev/null | head -30
cat Gemfile 2>/dev/null | head -10
cat composer.json 2>/dev/null | grep -E '"name"|"description"'

# 目录结构是什么样的？
find . -maxdepth 2 -type d ! -path '*/node_modules/*' ! -path '*/.git/*' ! -path '*/vendor/*' ! -path '*/__pycache__/*' ! -path '*/dist/*' ! -path '*/build/*' | sort
```

### 技术栈识别
```bash
# 语言 — 按文件类型统计行数
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.py" -o -name "*.go" -o -name "*.rs" -o -name "*.java" -o -name "*.rb" -o -name "*.php" -o -name "*.swift" -o -name "*.kt" \) ! -path '*/node_modules/*' ! -path '*/vendor/*' | sed 's/.*\//' | sort | uniq -c | sort -rn

# 框架识别
cat package.json 2>/dev/null | grep -E "react|next|vue|nuxt|angular|express|fastify|nest|svelte|remix|astro"
cat requirements.txt pyproject.toml 2>/dev/null | grep -E "django|flask|fastapi|celery|sqlalchemy"
cat Gemfile 2>/dev/null | grep -E "rails|sinatra|sidekiq"
cat go.mod 2>/dev/null | grep -E "gin|echo|fiber|chi"
cat pom.xml build.gradle 2>/dev/null | grep -E "spring|quarkus|micronaut"

# 数据库
cat docker-compose.yml 2>/dev/null | grep -E "postgres|mysql|mongo|redis|elasticsearch"
grep -rn "DATABASE_URL\|MONGO_URI\|REDIS_URL" .env.example .env.sample 2>/dev/null

# 基础设施
ls Dockerfile docker-compose.yml k8s/ terraform/ .github/workflows/ .circleci/ 2>/dev/null
```

### 代码库规模
```bash
# 文件数量和代码行数（排除依赖和构建产物）
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.py" -o -name "*.go" -o -name "*.rs" -o -name "*.java" -o -name "*.rb" -o -name "*.php" \) ! -path '*/node_modules/*' ! -path '*/vendor/*' ! -path '*/dist/*' ! -path '*/build/*' | wc -l

# 代码行数
find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.py" -o -name "*.go" \) ! -path '*/node_modules/*' ! -path '*/dist/*' -exec cat {} + | wc -l

# 测试文件数量
find . -type f \( -name "*.test.*" -o -name "*.spec.*" -o -name "test_*" -o -name "*_test.*" \) ! -path '*/node_modules/*' | wc -l
```

## 2. 30秒概览

先给出一个任何人都能快速理解的简明总结：
```
[项目名称] 是一个为 [目标用户] 提供 [功能用途] 的 [应用类型]。

基于 [主要技术栈]，它具备 [核心能力 1]、[核心能力 2] 和 [核心能力 3]。

这个代码库属于 [规模：小/中/大]，大约包含 [X] 个文件和 [X]k 行代码。
```

示例：
```
Acme Dashboard 是一个为电商商家提供实时分析和报告的 Web 应用。

基于 Next.js、PostgreSQL 和 Redis，它会处理订单数据、生成销售报表，并在指标超出阈值时发送自动告警。

这个代码库属于中等规模，大约包含 320 个源文件和 4.5 万行 TypeScript 代码。
```

## 3. 架构概览

### 系统架构图

请始终提供一张展示主要组件的 ASCII 图：
```
┌─────────────────────────────────────────────────────────┐
│                        CLIENT                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │  Pages    │  │Components│  │  Hooks   │              │
│  │ (Routes)  │──│  (UI)    │──│ (State)  │              │
│  └────┬─────┘  └──────────┘  └────┬─────┘              │
│       │                           │                      │
│       └───────────┬───────────────┘                      │
│                   │ API Calls                            │
└───────────────────┼──────────────────────────────────────┘
                    │
┌───────────────────┼──────────────────────────────────────┐
│                   │        SERVER                         │
│  ┌────────────────▼───────────────┐                      │
│  │        API Layer               │                      │
│  │   (Routes / Controllers)       │                      │
│  └────────────────┬───────────────┘                      │
│                   │                                      │
│  ┌────────────────▼───────────────┐                      │
│  │       Service Layer            │                      │
│  │    (Business Logic)            │                      │
│  └───┬────────────┬───────────┬──┘                      │
│      │            │           │                           │
│  ┌───▼───┐  ┌────▼────┐  ┌──▼──────┐                   │
│  │  DB   │  │  Cache  │  │ External│                    │
│  │(Postgres)│ │(Redis) │  │  APIs   │                   │
│  └───────┘  └─────────┘  └─────────┘                    │
└──────────────────────────────────────────────────────────┘
```

### 目录结构地图

解释每个顶层目录包含什么，以及它为什么这样组织：
```
project/
├── src/
│   ├── api/          → HTTP 路由处理器。负责校验输入、调用服务层并返回响应。
│   │                    不包含业务逻辑。
│   ├── services/     → 核心业务逻辑。负责编排跨仓库和外部服务的操作。
│   │                    这里承载“规则”。
│   ├── db/           → 数据访问层。包含查询、模型和迁移。
│   │                    只有这一层会直接引入 ORM。
│   ├── models/       → 共享的 TypeScript 接口和类型定义。
│   │                    不包含运行时代码，只是类型定义。
│   ├── middleware/   → Express/Fastify 中间件：鉴权、日志、限流、错误处理。
│   ├── utils/        → 纯工具函数。无副作用，无外部依赖。
│   ├── config/       → 配置加载与校验。从环境变量读取配置。
│   ├── jobs/         → 后台任务定义（队列 worker、定时任务）。
│   └── lib/          → 第三方服务封装（Stripe、SendGrid、S3）。
│                        将外部依赖隔离在干净的接口后面。
├── tests/
│   ├── unit/         → 针对单个函数或类的快速测试。
│   ├── integration/  → 会访问数据库或外部服务的集成测试。
│   └── e2e/          → 模拟真实用户流程的端到端测试。
├── scripts/          → 开发工具脚本：填充数据、迁移、部署脚本。
├── docs/             → 架构决策、API 文档、入门指南。
├── infra/            → 基础设施代码：Terraform、Kubernetes、Docker。
└── .github/          → CI/CD 工作流、PR 模板、问题模板。
```

## 4. 核心概念与领域模型

解释核心业务领域：

### 领域实体
识别并解释主要实体/模型：
- 它们是什么？
- 它们之间如何关联？
- 它们在代码中的定义位置是什么？
```
┌──────────┐     ┌──────────┐     ┌──────────┐
│   User   │────▶│  Order   │────▶│  Item    │
│          │ 1:N │          │ 1:N │          │
└──────────┘     └────┬─────┘     └──────────┘
                      │ 1:1
                 ┌────▼─────┐
                 │ Payment  │
                 └──────────┘
```

### 关键业务规则
列出驱动行为的非显而易见规则：
- “订单金额超过 100 美元时免运费”
- “用户只能在 24 小时内取消订单”
- “结账时会预留库存，若 30 分钟内未付款则释放库存”

### 术语表
定义项目特有术语：
| 术语 | 含义 | 代码位置 |
|------|-----|----------|
| Merchant | 使用平台的商家 | `src/models/merchant.ts` |
| Fulfillment | 发货处理流程 | `src/services/fulfillment/` |
| Webhook | 来自支付服务商的回调事件 | `src/api/webhooks/` |

## 5. 关键路径

跟踪项目中最重要的用户流程：

### 示例：用户登录流程
```
1. 客户端：POST /api/auth/login { email, password }
   → src/api/routes/auth.ts:login()

2. 控制器校验输入
   → src/api/validators/auth.ts:loginSchema

3. 调用 AuthService.login(email, password)
   → src/services/auth.ts:login()

4. AuthService 按邮箱查找用户
   → src/db/repositories/user.ts:findByEmail()

5. 比较密码哈希（bcrypt）
   → src/services/auth.ts:verifyPassword()

6. 生成 JWT token
   → src/lib/jwt.ts:generateToken()

7. 创建会话记录
   → src/db/repositories/session.ts:create()

8. 返回 token 给客户端
   → { token: "eyJ...", expiresIn: 3600 }
```

### 识别并跟踪这些流程
- **认证** — 注册、登录、登出、密码重置
- **核心功能 #1** — 应用最主要做什么
- **核心功能 #2** — 第二重要的功能
- **支付流程** — 如果适用
- **数据导入** — 数据如何进入系统
- **通知流程** — 用户如何收到通知

## 6. 数据流与状态管理

### 数据存放在哪里
| 数据 | 存储方式 | 代码位置 | 说明 |
|------|----------|----------|------|
| 用户账户 | PostgreSQL | `src/db/models/user.ts` | 真正的数据源 |
| 会话 | Redis | `src/lib/session.ts` | 24 小时 TTL |
| 购物车 | 客户端状态 | `src/store/cart.ts` | 关闭页面后会丢失 |
| 商品图片 | S3 | `src/lib/storage.ts` | CDN 缓存 |
| 搜索索引 | Elasticsearch | `src/lib/search.ts` | 每晚重建 |

### 数据如何流转
```
用户操作 → API 请求 → 校验 → 服务逻辑 → 数据库
                                              │
                                              ├── 更新缓存
                                              ├── 发出事件
                                              └── 发送通知
```

### 状态管理（前端）
- 使用了什么状态管理方案（Redux、Zustand、Pinia、Context 等）？
- 全局状态定义在哪里？
- 数据是如何从 API 流向 UI 的？
- 是否存在实时特性（WebSocket、SSE）？

## 7. 外部依赖与集成

### 第三方服务
| 服务 | 作用 | 封装位置 | 文档 |
|------|------|----------|------|
| Stripe | 支付 | `src/lib/stripe.ts` | stripe.com/docs |
| SendGrid | 邮件 | `src/lib/email.ts` | sendgrid.com/docs |
| AWS S3 | 文件存储 | `src/lib/storage.ts` | aws.amazon.com/s3 |
| Sentry | 错误追踪 | `src/lib/sentry.ts` | sentry.io/docs |

### 内部服务（如果是微服务）
| 服务 | 通信方式 | 作用 |
|------|----------|------|
| Auth Service | REST API | 用户认证 |
| Notification Service | 消息队列 | 邮件/SMS/推送 |
| Analytics Service | 事件流 | 使用情况统计 |

## 8. 配置与环境

### 环境变量
| 变量 | 作用 | 是否必需 | 示例 |
|------|------|----------|------|
| DATABASE_URL | PostgreSQL 连接 | 是 | postgres://... |
| REDIS_URL | Redis 连接 | 是 | redis://... |
| STRIPE_SECRET_KEY | 支付处理 | 是 | sk_live_... |
| JWT_SECRET | Token 签名 | 是 | random-256-bit |
| PORT | 服务端口 | 否 | 3000 |

### 环境差异
| 特性 | 开发环境 | 测试环境 | 生产环境 |
|------|----------|----------|----------|
| 数据库 | 本地 Postgres | 共享 RDS | 专用 RDS |
| 邮件 | 控制台输出 | SendGrid 沙箱 | SendGrid 正式 |
| 支付 | Stripe 测试模式 | Stripe 测试模式 | Stripe 正式 |
| 日志 | Debug 级别 | Info 级别 | Warn 级别 |

## 9. 开发工作流

### 快速开始
```bash
# 前置条件
node --version  # >= 18
docker --version  # 用于本地数据库

# 初始化
git clone <repo>
cp .env.example .env
npm install
docker-compose up -d  # 启动 Postgres + Redis
npm run db:migrate
npm run db:seed
npm run dev
```

### 常见任务
| 任务 | 命令 | 说明 |
|------|------|------|
| 启动开发服务器 | `npm run dev` | 端口 3000，支持热更新 |
| 运行测试 | `npm test` | 仅运行单元测试 |
| 运行全部测试 | `npm run test:all` | 包括单元、集成和端到端测试 |
| 创建迁移 | `npm run db:migrate:create` | 创建空迁移文件 |
| 代码检查 | `npm run lint` | ESLint + Prettier |
| 构建 | `npm run build` | 生成 dist/ 产物 |
| 部署 | `npm run deploy` | 部署到测试环境 |

### Git 工作流
- 分支命名：`feature/`、`fix/`、`chore/`
- PR 流程：草稿 → 审查 → 合并到 main
- CI 会执行：lint、test、build、安全扫描
- 部署：合并后自动部署到测试环境，生产环境需要手动推进

## 10. 常见坑点与团队经验

列出从代码里不容易直接看出来的内容：

### 常见陷阱
- “`OrderService.create()` 方法不是幂等的——调用两次会生成重复订单。请先检查是否已有订单。”
- “Redis 键在生产环境使用前缀 `app:`，但在开发环境不使用前缀。这之前曾导致数据冲突。”
- “2023 年的用户迁移留下了一些邮箱为空的账号。请始终处理这种情况。”

### 历史背景
- “我们在 2024 年第二季度从 MongoDB 迁移到了 PostgreSQL。部分旧代码仍保留 Mongo 风格模式。”
- “`legacy/` 目录包含旧版 API，仍被低于 3.0 的移动端版本使用。不要修改。”
- “限流机制是在 2024 年 1 月事故后添加的。见 ADR-023。”

### 技术债务区域
- “`UserService` 有 800 行代码，未来需要拆分为 AuthService 和 ProfileService”
- “`tests/integration/orders.test.ts` 的测试容易受队列时序影响而变得不稳定”
- “搜索索引器是同步运行的——在大规模目录更新时会阻塞 API，大约 2 秒”

## 11. 什么时候看什么地方

常见任务的快速参考：

| 我需要…… | 看哪里 |
|----------|--------|
| 新增一个 API 接口 | `src/api/routes/`，复制已有路由 |
| 新增一张数据库表 | `src/db/migrations/` 和 `src/db/models/` |
| 修改业务逻辑 | `src/services/` — 找到对应服务 |
| 新增后台任务 | `src/jobs/` — 参考现有模式 |
| 修复 UI 组件 | `src/components/` — 按功能组织 |
| 更新邮件模板 | `src/templates/email/` |
| 修改环境配置 | `.env` 和 `src/config/` |
| 调试失败测试 | `tests/` — 与 src/ 结构保持一致 |
| 理解历史决策 | `docs/adr/` — 架构决策记录 |
| 检查部署配置 | `.github/workflows/` 或 `infra/` |

## 输出格式

建议按以下结构来解释：

1. **30秒概览** — 它是什么、给谁用、基于什么技术栈
2. **架构图** — 主要组件的 ASCII 视觉图
3. **目录结构图** — 每个文件夹的作用以及为何这样组织
4. **领域模型** — 核心实体以及它们之间的关系
5. **关键路径** — 追踪 2-3 个核心用户流程
6. **数据流** — 数据存在哪里、如何流转
7. **外部依赖** — 第三方服务和集成方式
8. **快速开始** — 如何在本地搭建和运行
9. **坑点** — 团队经验与常见陷阱
10. **快速参考** — 常见任务应该去哪里找

## 适配规则

- **小型项目（< 50 个文件）**：跳过第 6-8 节，保持简洁
- **单仓库多包项目**：分别解释每个包/应用，然后说明它们之间如何连接
- **微服务**：先从服务映射开始，再深入到指定服务
- **前端项目**：重点关注组件层级、状态管理和路由
- **后端项目**：重点关注 API 结构、数据库 schema 和任务处理
- **新贡献者**：强调快速开始、目录结构图和“去哪里找”
- **架构评审**：强调设计决策、取舍和技术债务

## 总结

每次完成代码库说明时，最后都要包含：
1. **快速启动命令** — 用来启动项目的一个命令
2. **第一份要读的文件** — 最适合理解代码的入口文件
3. **关键文件** — 5-10 个最重要的文件
4. **建议的第一个任务** — 一个小而安全的任务，帮助建立熟悉感
5. **可以向谁请教** — 问题联系人或团队频道
