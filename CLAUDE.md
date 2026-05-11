# Learn Agent - 项目规则

> 这是一个基于项目驱动的 AI 全栈学习项目，通过构建 4 个渐进式项目掌握 AI 应用开发。

---

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端 | Next.js 14+ (App Router) + Tailwind CSS |
| 前端 AI SDK | Vercel AI SDK |
| 后端 | NestJS |
| 后端 ORM | Prisma |
| 数据库 | PostgreSQL |
| 向量库 | Pinecone / pgvector |
| 包管理器 | **pnpm** |
| Monorepo | pnpm workspace |

---

## Monorepo 结构

```
learn-agent/
├── frontend/          # Next.js 项目（端口 3000）
├── backend/           # NestJS 项目（端口 3001）
├── package.json       # 根脚本
├── pnpm-workspace.yaml
└── pnpm-lock.yaml
```

**原则：** 前后端各一个项目，从项目一到项目四渐进式迭代，不重复创建新项目。

---

## 包管理器规则

- **始终使用 pnpm**，禁止直接使用 npm 或 yarn
- 安装依赖：`pnpm add <pkg>`（在项目子目录内执行）
- 安装开发依赖：`pnpm add -D <pkg>`
- 运行脚本：`pnpm run <script>`
- 在根目录执行跨包命令：`pnpm --filter frontend dev`
- 如检测到 `package-lock.json` 或 `yarn.lock`，提醒迁移到 pnpm

---

## 常用命令

```bash
# 同时启动前后端（并行）
pnpm dev

# 单独启动
pnpm dev:frontend    # 前端 http://localhost:3000
pnpm dev:backend     # 后端 http://localhost:3001

# 构建
pnpm build           # 前后端一起构建
pnpm build:frontend
pnpm build:backend

# Prisma（后端数据库操作）
pnpm db:migrate      # 创建迁移
pnpm db:generate     # 生成客户端
pnpm db:studio       # 打开数据库 GUI
```

---

## AI SDK 使用规则

| SDK | 使用位置 | 用途 |
|-----|---------|------|
| **OpenAI SDK** | 后端 | 最底层：直接发请求给 AI 模型 |
| **Vercel AI SDK** | 前端 | 流式聊天 UI、状态管理（`useChat`） |
| **LangChain** | 后端（可选） | 复杂场景才用：文档切分、RAG、Agent 编排 |

**决策原则：**
- 后端单纯调 GPT 接口 → 只用 OpenAI SDK
- 后端要做文档切分 + 向量检索 + 组装 Prompt → 用 LangChain
- 后端要做多步 Agent（调工具 -> 看结果 -> 再调）→ 可用 LangChain AgentExecutor，或手写循环
- 前端显示流式聊天界面 → 必须用 Vercel AI SDK

---

## 前后端通信规则

- 前端通过 `fetch` / Vercel AI SDK 调用后端 API
- 后端提供 REST API（`POST /api/chat`、`POST /api/upload` 等）
- 流式输出使用 SSE（Server-Sent Events）
- 后端 `main.ts` 中配置 CORS，允许前端 `http://localhost:3000` 访问
- 敏感信息（API Key、数据库密码）只存放在后端 `.env`，禁止暴露给前端

---

## 数据库规则

- 数据库模型定义在 `backend/prisma/schema.prisma`
- 所有数据库操作通过 Prisma Client 在后端完成
- 前端不直接访问数据库
- 模型演进方式：项目一加基础表 -> 项目二追加 Document/Chunk -> 项目四追加 User/Workspace/Subscription

---

## 项目演进规则

| 阶段 | 前端新增 | 后端新增 | 数据库变更 |
|------|----------|----------|-----------|
| **项目一：聊天机器人** | `app/page.tsx` + `components/chat/*` | `chat/` module | 初始表：Conversation、Message |
| **项目二：知识库问答** | `app/knowledge/*` + `components/upload/*` | `knowledge/` + `rag/` module | 追加：Document、Chunk |
| **项目三：AI Agent** | `app/agent/*` + `components/agent/*` | `agent/` + `tools/` module | 可能不新增 |
| **项目四：AI SaaS** | `app/dashboard/*` + 订阅页面 | `auth/` + `billing/` + `usage/` + `jobs/` | 追加：User、Workspace、Subscription、UsageRecord |

**原则：** 每个项目在前一项目基础上增量开发，不删旧代码。

---

## 代码风格

- 使用 TypeScript Strict Mode
- 优先使用 `type` 而非 `interface`
- 函数使用命名导出（Named Export）
- 后端 DTO 使用 `class-validator` + `class-transformer` 校验
- 环境变量使用 `@nestjs/config` 管理（后端）

---

## 学习原则

- 不要看完文档再动手，边写边查
- AI 应用开发不需要深入数学，理解概念即可
- 优先跑通代码，再补理论细节
- 遇到问题先看官方文档（NestJS、Prisma、Vercel AI SDK），再问 AI
