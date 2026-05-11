# TypeScript 全栈 AI 应用开发学习指南

> 基于项目驱动的学习路线，从前端工程师转向 AI 应用工程师。
> **架构**：Next.js（前端）+ NestJS + Prisma（后端）前后端分离

---

## 目录

1. [技术栈总览](#技术栈总览)
2. [NestJS + Prisma 快速入门](#nestjs--prisma-快速入门)
3. [项目一：智能客服聊天机器人（Week 1-2）](#项目一智能客服聊天机器人week-1-2)
4. [项目二：个人知识库问答（Week 3-4）](#项目二个人知识库问答week-3-4)
5. [项目三：AI Agent 任务助手（Week 5-6）](#项目三ai-agent-任务助手week-5-6)
6. [项目四：AI 原生 SaaS 应用（Week 7-8）](#项目四ai-原生-saas-应用week-7-8)
7. [学习资源](#学习资源)
8. [前端工程师的差异化优势](#前端工程师的差异化优势)
9. [常见问题](#常见问题)

---

## 技术栈总览

| 层级 | 技术 | 用途 |
|------|------|------|
| **前端框架** | Next.js 14+ (App Router) | UI 渲染、路由、状态管理 |
| **前端样式** | Tailwind CSS | 快速 UI 开发 |
| **前端 AI SDK** | Vercel AI SDK | 流式聊天 UI、前端状态管理 |
| **后端框架** | NestJS | REST API、业务逻辑、AI 编排 |
| **后端 ORM** | Prisma | 数据库模型、迁移、类型安全查询 |
| **数据库** | PostgreSQL | 业务数据持久化 |
| **向量库** | Pinecone / pgvector | RAG 检索存储 |
| **部署** | Vercel（前端）+ Docker/VPS（后端） | 生产部署 |

### 前后端分工

| 职责 | 前端 (Next.js) | 后端 (NestJS) |
|------|----------------|---------------|
| 页面渲染 | 负责 | 不负责 |
| API 路由 | 不直接提供业务 API | 提供 `/api/*` REST 接口 |
| 数据库操作 | 不直接访问 | 通过 Prisma 操作 |
| AI 模型调用 | 通过后端代理 | 直接调用 OpenAI/LangChain |
| 环境变量 | 只放前端配置（NEXT_PUBLIC_） | 放 API Key、数据库密码等敏感信息 |
| 认证 | 管理登录态、Token 存储 | JWT 签发、鉴权 Guard |

---

## NestJS + Prisma 快速入门

### NestJS 核心概念（2-3 天）

| 概念 | 作用 | AI 场景中的应用 |
|------|------|-----------------|
| **Module** | 组织代码的单元 | 按功能拆分：`ChatModule`, `RagModule`, `AgentModule` |
| **Controller** | 接收 HTTP 请求 | 定义 `POST /api/chat`, `POST /api/upload` 等端点 |
| **Service** | 业务逻辑 | 调用 OpenAI、处理向量检索、执行 AI 工作流 |
| **Provider/DI** | 依赖注入 | 注入 PrismaService、OpenAIClient、Redis |
| **Guard/Interceptor** | 中间件 | JWT 鉴权、日志、统一响应格式 |
| **ConfigModule** | 环境变量管理 | `process.env.OPENAI_API_KEY` |

### Prisma 在 NestJS 中使用（1 天）

```typescript
// backend/src/prisma/prisma.service.ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }
}
```

```typescript
// backend/src/prisma/prisma.module.ts
import { Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}
```

```typescript
// 在 Service 中注入使用
@Injectable()
export class ChatService {
  constructor(private prisma: PrismaService) {}

  async saveMessage(data: CreateMessageDto) {
    return this.prisma.message.create({ data });
  }
}
```

### 全局项目目录结构（前后端分离）

```
my-ai-project/
├── frontend/                    # Next.js 前端
│   ├── app/
│   ├── components/
│   ├── lib/
│   │   └── api.ts              # 封装后端 API 调用
│   ├── package.json
│   └── .env.local
├── backend/                     # NestJS 后端
│   ├── src/
│   │   ├── main.ts             # 入口
│   │   ├── app.module.ts       # 根模块
│   │   ├── chat/               # 聊天模块
│   │   ├── upload/             # 文件上传模块
│   │   ├── rag/                # RAG 模块
│   │   ├── agent/              # Agent 模块
│   │   ├── prisma/             # Prisma 服务与模块
│   │   └── common/             # 通用过滤器、拦截器、守卫
│   ├── prisma/
│   │   └── schema.prisma       # 数据库模型
│   ├── package.json
│   └── .env
└── docker-compose.yml           # 可选：一键启动 PostgreSQL
```

---

## 项目一：智能客服聊天机器人（Week 1-2）

### 目标
掌握基础 LLM 调用 + 流式输出，构建一个类似 ChatGPT 的聊天界面。

### 功能清单
- [ ] 类似 ChatGPT 的聊天界面
- [ ] 支持多轮对话历史
- [ ] 流式输出（SSE）
- [ ] 可切换模型（GPT-4 / Claude / 本地模型）

### 技术点
- 前端：Vercel AI SDK `useChat` hook + `api` 指向 NestJS 后端
- 后端：NestJS Controller + Service，调用 OpenAI SDK 流式响应
- 后端：Prisma 保存对话历史
- CORS 配置（前端 3000 端口 -> 后端 3001 端口）

---

### 脚手架命令

#### 前端（Next.js）

```bash
# 1. 创建前端项目
npx create-next-app@latest frontend --typescript --tailwind --eslint --app --src-dir --no-turbopack

# 2. 进入前端目录
cd frontend

# 3. 安装 AI SDK（仅用于前端流式 UI）
npm install ai

# 4. 安装图标库
npm install lucide-react

# 5. 启动前端开发服务器
npm run dev          # 默认 http://localhost:3000
```

#### 后端（NestJS）

```bash
# 1. 安装 NestJS CLI（全局）
npm install -g @nestjs/cli

# 2. 创建后端项目
nest new backend

# 3. 进入后端目录
cd backend

# 4. 安装 Prisma
npm install prisma @prisma/client
npx prisma init

# 5. 安装 OpenAI SDK + Config 模块
npm install openai @nestjs/config

# 6. 安装 DTO 校验
npm install class-validator class-transformer

# 7. 启动后端开发服务器
npm run start:dev    # 默认 http://localhost:3001
```

---

### 项目结构建议

#### 前端（frontend/）

```
frontend/
├── app/
│   ├── page.tsx                  # 主聊天界面
│   ├── layout.tsx                # 根布局
│   └── globals.css               # 全局样式
├── components/
│   ├── chat/
│   │   ├── chat-container.tsx    # 聊天容器
│   │   ├── chat-message.tsx      # 单条消息组件
│   │   ├── chat-input.tsx        # 输入框组件
│   │   └── chat-loading.tsx      # 加载状态
│   └── ui/                       # 通用 UI 组件
├── lib/
│   └── api.ts                    # 后端 API 基础配置
├── .env.local                    # 前端环境变量
└── package.json
```

#### 后端（backend/）

```
backend/
├── src/
│   ├── main.ts                   # 入口，配置 CORS
│   ├── app.module.ts             # 根模块
│   ├── chat/
│   │   ├── chat.controller.ts    # POST /api/chat
│   │   ├── chat.service.ts       # 调用 OpenAI 流式输出
│   │   ├── chat.module.ts        # Chat 模块
│   │   └── dto/
│   │       └── chat.dto.ts       # 请求 DTO
│   ├── prisma/
│   │   ├── prisma.service.ts     # Prisma 客户端
│   │   └── prisma.module.ts      # Prisma 模块
│   └── common/
│       └── http-exception.filter.ts
├── prisma/
│   └── schema.prisma             # 数据库模型
├── .env                          # 后端环境变量
└── package.json
```

---

### 关键文件示例

#### 后端：CORS 配置（backend/src/main.ts）

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // 允许前端跨域访问
  app.enableCors({
    origin: 'http://localhost:3000',
    credentials: true,
  });

  // 全局前缀
  app.setGlobalPrefix('api');

  await app.listen(3001);
}
bootstrap();
```

#### 后端：数据库模型（backend/prisma/schema.prisma）

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Conversation {
  id        String    @id @default(cuid())
  title     String?
  messages  Message[]
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}

model Message {
  id             String       @id @default(cuid())
  role           String       // user / assistant
  content        String       @db.Text
  conversationId String
  conversation   Conversation @relation(fields: [conversationId], references: [id])
  createdAt      DateTime     @default(now())
}
```

#### 后端：Controller（backend/src/chat/chat.controller.ts）

```typescript
import { Controller, Post, Body, Res } from '@nestjs/common';
import { Response } from 'express';
import { ChatService } from './chat.service';
import { ChatDto } from './dto/chat.dto';

@Controller('chat')
export class ChatController {
  constructor(private readonly chatService: ChatService) {}

  @Post()
  async chat(@Body() body: ChatDto, @Res() res: Response) {
    const stream = await this.chatService.streamChat(body.messages);

    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache');
    res.setHeader('Connection', 'keep-alive');

    for await (const chunk of stream) {
      const content = chunk.choices[0]?.delta?.content || '';
      res.write(`data: ${JSON.stringify({ content })}\n\n`);
    }

    res.write('data: [DONE]\n\n');
    res.end();
  }
}
```

#### 后端：Service（backend/src/chat/chat.service.ts）

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import OpenAI from 'openai';

@Injectable()
export class ChatService {
  private openai: OpenAI;

  constructor(private config: ConfigService) {
    this.openai = new OpenAI({
      apiKey: this.config.get<string>('OPENAI_API_KEY'),
    });
  }

  async streamChat(messages: any[]) {
    return this.openai.chat.completions.create({
      model: 'gpt-4o',
      messages,
      stream: true,
    });
  }
}
```

#### 后端：DTO（backend/src/chat/dto/chat.dto.ts）

```typescript
import { IsArray, IsObject } from 'class-validator';

export class ChatDto {
  @IsArray()
  messages: { role: string; content: string }[];
}
```

#### 前端：API 封装（frontend/lib/api.ts）

```typescript
export const API_BASE = process.env.NEXT_PUBLIC_API_URL || 'http://localhost:3001/api';

export async function* streamChat(messages: { role: string; content: string }[]) {
  const response = await fetch(`${API_BASE}/chat`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ messages }),
  });

  const reader = response.body?.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { done, value } = await reader!.read();
    if (done) break;

    const chunk = decoder.decode(value);
    const lines = chunk.split('\n').filter((line) => line.startsWith('data: '));

    for (const line of lines) {
      const data = line.replace('data: ', '');
      if (data === '[DONE]') return;
      yield JSON.parse(data);
    }
  }
}
```

#### 前端：页面（frontend/app/page.tsx）

```typescript
'use client';

import { useState } from 'react';
import { streamChat } from '@/lib/api';

export default function ChatPage() {
  const [messages, setMessages] = useState<{ role: string; content: string }[]>([]);
  const [input, setInput] = useState('');
  const [isLoading, setIsLoading] = useState(false);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!input.trim() || isLoading) return;

    const userMessage = { role: 'user', content: input };
    setMessages((prev) => [...prev, userMessage]);
    setInput('');
    setIsLoading(true);

    // 添加 AI 占位消息
    setMessages((prev) => [...prev, { role: 'assistant', content: '' }]);

    const stream = streamChat([...messages, userMessage]);
    let fullContent = '';

    for await (const chunk of stream) {
      fullContent += chunk.content;
      setMessages((prev) => {
        const newMessages = [...prev];
        newMessages[newMessages.length - 1] = {
          role: 'assistant',
          content: fullContent,
        };
        return newMessages;
      });
    }

    setIsLoading(false);
  };

  return (
    <div className="flex flex-col h-screen max-w-3xl mx-auto p-4">
      <div className="flex-1 overflow-y-auto space-y-4">
        {messages.map((message, i) => (
          <div
            key={i}
            className={`p-4 rounded-lg ${
              message.role === 'user' ? 'bg-blue-100 ml-auto' : 'bg-gray-100'
            }`}
          >
            <p className="font-semibold">{message.role === 'user' ? '你' : 'AI'}</p>
            <p className="whitespace-pre-wrap">{message.content}</p>
          </div>
        ))}
        {isLoading && messages[messages.length - 1]?.content === '' && (
          <div className="text-gray-500">AI 正在思考...</div>
        )}
      </div>
      <form onSubmit={handleSubmit} className="mt-4">
        <input
          value={input}
          onChange={(e) => setInput(e.target.value)}
          placeholder="输入消息..."
          className="w-full p-3 border rounded-lg"
        />
      </form>
    </div>
  );
}
```

---

### 环境变量配置

#### 前端（frontend/.env.local）

```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

#### 后端（backend/.env）

```env
# 数据库
DATABASE_URL="postgresql://user:password@localhost:5432/ai_chatbot"

# AI
OPENAI_API_KEY=sk-your-openai-key
```

---

### 验收标准
- [ ] 前端能正常与 AI 对话
- [ ] 回复是流式输出，不是一次性出现
- [ ] 支持连续多轮对话
- [ ] 对话历史保存到 PostgreSQL（通过 Prisma）
- [ ] 界面美观，有 Loading 状态

---

## 项目二：个人知识库问答（Week 3-4）

### 目标
掌握 RAG（检索增强生成），实现基于个人文档的智能问答。

### 功能清单
- [ ] 上传 PDF/MD/TXT 文件
- [ ] 自动切分文本、生成 Embedding、存入向量库
- [ ] 基于文档内容回答问题
- [ ] 显示引用来源（哪篇文档的哪段内容）

### 技术点
- 后端：OpenAI Embedding API
- 后端：Pinecone / pgvector 向量检索
- 后端：LangChain 文档处理链路（NestJS 中调用）
- 后端：文件上传处理（Multer）
- 后端：检索结果 + 问题 -> LLM -> 生成回答
- 前端：文件上传组件、引用来源展示

---

### 脚手架命令

#### 前端

```bash
cd frontend

# 安装文件上传相关依赖
npm install react-dropzone

# 安装数据获取库（可选）
npm install @tanstack/react-query
```

#### 后端

```bash
cd backend

# 1. 安装 LangChain 相关
npm install @langchain/core @langchain/openai @langchain/community

# 2. 安装向量数据库客户端（选择其一）
# 方案 A: Pinecone
npm install @pinecone-database/pinecone

# 方案 B: pgvector（推荐，直接用 PostgreSQL）
# 需要安装 pgvector 扩展，然后使用 prisma 的扩展类型

# 3. 安装文件处理依赖
npm install pdf-parse markdown-to-text

# 4. 安装文件上传
npm install @nestjs/platform-express multer
npm install -D @types/multer
```

---

### 项目结构建议

#### 后端（backend/）

```
backend/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── chat/
│   │   ├── chat.controller.ts        # POST /api/chat（RAG 模式）
│   │   ├── chat.service.ts           # RAG 流程编排
│   │   └── chat.module.ts
│   ├── upload/
│   │   ├── upload.controller.ts      # POST /api/upload
│   │   ├── upload.service.ts         # 文件保存、文本提取
│   │   └── upload.module.ts
│   ├── document/
│   │   ├── document.controller.ts    # GET /api/documents
│   │   ├── document.service.ts       # 文档 CRUD
│   │   └── document.module.ts
│   ├── rag/
│   │   ├── rag.service.ts            # Embedding + 向量检索封装
│   │   └── rag.module.ts
│   ├── prisma/
│   │   ├── prisma.service.ts
│   │   └── prisma.module.ts
│   └── common/
│       └── multer.config.ts          # 文件上传配置
├── prisma/
│   └── schema.prisma                 # 数据库模型
├── uploads/                          # 上传文件临时存储
└── package.json
```

---

### 关键流程

```
用户上传 PDF
    |
    v
后端接收文件（Multer）
    |
    v
文本提取（pdf-parse / LangChain）
    |
    v
文本切分（LangChain TextSplitter）
    |
    v
生成 Embedding（OpenAI text-embedding-3-small）
    |
    v
存入向量库（Pinecone / pgvector）
    |
    v
用户提问 -> 前端发送 POST /api/chat
    |
    v
后端：问题转为 Embedding
    |
    v
向量相似度检索（Top-K）
    |
    v
检索结果 + 问题 -> LLM -> 生成回答
    |
    v
返回回答 + 引用来源（documentId, chunkId）
```

---

### 数据库模型（backend/prisma/schema.prisma）

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Document {
  id        String   @id @default(cuid())
  name      String
  filePath  String?
  content   String   @db.Text
  chunks    Chunk[]
  createdAt DateTime @default(now())
}

model Chunk {
  id         String   @id @default(cuid())
  content    String   @db.Text
  embedding  Bytes?   // 或者使用 pgvector 扩展
  documentId String
  document   Document @relation(fields: [documentId], references: [id])
  createdAt  DateTime @default(now())
}
```

---

### 后端关键代码示例

#### RAG Service（backend/src/rag/rag.service.ts）

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { OpenAIEmbeddings } from '@langchain/openai';
import { RecursiveCharacterTextSplitter } from '@langchain/textsplitters';
import OpenAI from 'openai';

@Injectable()
export class RagService {
  private embeddings: OpenAIEmbeddings;
  private openai: OpenAI;
  private textSplitter: RecursiveCharacterTextSplitter;

  constructor(private config: ConfigService) {
    this.embeddings = new OpenAIEmbeddings({
      openAIApiKey: this.config.get('OPENAI_API_KEY'),
    });
    this.openai = new OpenAI({
      apiKey: this.config.get('OPENAI_API_KEY'),
    });
    this.textSplitter = new RecursiveCharacterTextSplitter({
      chunkSize: 1000,
      chunkOverlap: 200,
    });
  }

  async splitText(text: string) {
    return this.textSplitter.splitText(text);
  }

  async embedTexts(texts: string[]) {
    return this.embeddings.embedDocuments(texts);
  }

  async generateAnswer(query: string, contexts: string[]) {
    const prompt = `基于以下上下文回答问题：

${contexts.join('\n\n---\n\n')}

问题：${query}

请给出准确、简洁的回答，并注明引用来源。`;

    const response = await this.openai.chat.completions.create({
      model: 'gpt-4o',
      messages: [{ role: 'user', content: prompt }],
      stream: true,
    });

    return response;
  }
}
```

---

### 验收标准
- [ ] 能上传 PDF 并正确提取文本
- [ ] 问答基于上传的文档内容，不胡说八道
- [ ] 能显示回答引用了哪篇文档
- [ ] 上传多文档后能综合回答
- [ ] 后端正确管理文档和 Chunk 数据（Prisma）

---

## 项目三：AI Agent 任务助手（Week 5-6）

### 目标
掌握工具调用（Function Calling）+ Agent 编排，让 AI 能调用外部工具完成任务。

### 功能清单
- [ ] 自然语言查询天气、股票、日历
- [ ] Agent 自主决策调用哪个工具
- [ ] 多步骤任务执行（如：查天气 -> 推荐穿搭）
- [ ] 工具执行结果回传 LLM 继续推理

### 技术点
- 后端：OpenAI Function Calling / Tool Use
- 后端：Zod schema 定义工具参数（配合 `zod-to-json-schema`）
- 后端：Agent 循环（Observation -> Thought -> Action）
- 前端：展示 Agent 思考过程和工具调用结果

---

### 脚手架命令

#### 后端

```bash
cd backend

# 安装 Zod（工具参数校验）
npm install zod zod-to-json-schema

# 安装 HTTP 客户端（工具调用）
npm install ofetch
```

---

### 项目结构建议

#### 后端（backend/）

```
backend/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── agent/
│   │   ├── agent.controller.ts     # POST /api/agent
│   │   ├── agent.service.ts        # Agent 核心循环
│   │   ├── agent.module.ts
│   │   └── dto/
│   │       └── agent.dto.ts
│   ├── tools/
│   │   ├── tools.registry.ts       # 工具注册表
│   │   ├── weather.tool.ts         # 天气工具
│   │   ├── stock.tool.ts           # 股票工具
│   │   └── calendar.tool.ts        # 日历工具
│   └── common/
│       └── types/
│           └── tool.type.ts        # Tool 类型定义
└── prisma/
    └── schema.prisma
```

---

### 后端关键代码示例

#### 工具定义（backend/src/tools/weather.tool.ts）

```typescript
import { z } from 'zod';
import { zodToJsonSchema } from 'zod-to-json-schema';

export const weatherParams = z.object({
  city: z.string().describe('城市名称，如：北京、上海'),
});

export const weatherToolDefinition = {
  type: 'function' as const,
  function: {
    name: 'getWeather',
    description: '获取指定城市的当前天气',
    parameters: zodToJsonSchema(weatherParams),
  },
};

export async function getWeather(params: z.infer<typeof weatherParams>) {
  // 调用天气 API
  const response = await fetch(
    `https://api.weatherapi.com/v1/current.json?key=${process.env.WEATHER_API_KEY}&q=${params.city}`
  );
  return response.json();
}
```

#### Agent Service（backend/src/agent/agent.service.ts）

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import OpenAI from 'openai';
import { weatherToolDefinition, getWeather } from '../tools/weather.tool';

@Injectable()
export class AgentService {
  private openai: OpenAI;
  private tools = [weatherToolDefinition];
  private toolMap: Record<string, Function> = {
    getWeather: getWeather,
  };

  constructor(private config: ConfigService) {
    this.openai = new OpenAI({
      apiKey: this.config.get('OPENAI_API_KEY'),
    });
  }

  async *runAgent(userInput: string) {
    const messages: any[] = [{ role: 'user', content: userInput }];
    const maxIterations = 5;

    for (let i = 0; i < maxIterations; i++) {
      const response = await this.openai.chat.completions.create({
        model: 'gpt-4o',
        messages,
        tools: this.tools,
        tool_choice: 'auto',
      });

      const message = response.choices[0].message;
      messages.push(message);

      // 通知前端：AI 正在思考
      yield { type: 'thinking', content: message.content || '正在分析...' };

      if (message.tool_calls) {
        for (const toolCall of message.tool_calls) {
          const toolName = toolCall.function.name;
          const toolParams = JSON.parse(toolCall.function.arguments);

          // 通知前端：正在调用工具
          yield { type: 'tool_call', tool: toolName, params: toolParams };

          const toolFn = this.toolMap[toolName];
          const result = await toolFn(toolParams);

          messages.push({
            role: 'tool',
            tool_call_id: toolCall.id,
            content: JSON.stringify(result),
          });

          // 通知前端：工具执行结果
          yield { type: 'tool_result', tool: toolName, result };
        }
      } else {
        // AI 直接回答了
        yield { type: 'answer', content: message.content };
        break;
      }
    }
  }
}
```

#### Agent Controller（backend/src/agent/agent.controller.ts）

```typescript
import { Controller, Post, Body, Sse } from '@nestjs/common';
import { Observable } from 'rxjs';
import { AgentService } from './agent.service';
import { AgentDto } from './dto/agent.dto';

@Controller('agent')
export class AgentController {
  constructor(private readonly agentService: AgentService) {}

  @Sse('stream')
  async streamAgent(@Body() body: AgentDto): Promise<Observable<MessageEvent>> {
    return new Observable((subscriber) => {
      const generator = this.agentService.runAgent(body.message);

      (async () => {
        for await (const chunk of generator) {
          subscriber.next({ data: chunk } as MessageEvent);
        }
        subscriber.complete();
      })();
    });
  }
}
```

---

### 验收标准
- [ ] 用户说"北京今天天气怎么样"，Agent 调用天气工具
- [ ] 用户说"特斯拉股价"，Agent 调用股票工具
- [ ] 复杂请求如"查北京天气，然后推荐穿搭"能分步执行
- [ ] 前端能看到 Agent 的思考过程（调用了什么工具、结果是什么）
- [ ] 后端 Agent 循环有最大迭代次数限制，防止死循环

---

## 项目四：AI 原生 SaaS 应用（Week 7-8）

### 目标
掌握全栈工程化 + 商业化基础，构建可对外提供服务的完整 SaaS。

### 功能清单
- [ ] 用户注册/登录（JWT）
- [ ] 团队/工作区多租户
- [ ] Stripe 订阅支付
- [ ] AI 使用额度限制（按次/按 Token）
- [ ] 异步任务队列（AI 生成报告）
- [ ] 使用统计仪表盘

### 技术点
- 后端：Passport + JWT 认证
- 后端：NestJS Guard 鉴权
- 后端：Stripe 订阅支付集成
- 后端：BullMQ + Redis 任务队列
- 后端：中间件/拦截器统计 AI 用量
- 前端：仪表盘 UI、团队管理、订阅页面

---

### 脚手架命令

#### 后端

```bash
cd backend

# 1. 安装认证（Passport + JWT）
npm install @nestjs/passport @nestjs/jwt passport passport-jwt
npm install -D @types/passport-jwt

# 2. 安装 Stripe
npm install stripe

# 3. 安装任务队列（BullMQ + Redis）
npm install @nestjs/bullmq bullmq ioredis

# 4. 安装 bcrypt（密码加密）
npm install bcrypt
npm install -D @types/bcrypt

# 5. 安装 Class Transformer/Validator（进阶 DTO）
npm install class-transformer class-validator
```

#### 前端

```bash
cd frontend

# 安装 UI 组件库
npx shadcn-ui@latest init
npx shadcn-ui@latest add button card dialog input tabs table badge

# 安装图表库
npm install recharts

# 安装状态管理（可选）
npm install zustand
```

---

### 项目结构建议

#### 后端（backend/）

```
backend/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── auth/
│   │   ├── auth.controller.ts      # POST /api/auth/login, /register
│   │   ├── auth.service.ts         # JWT 签发、密码校验
│   │   ├── auth.module.ts
│   │   ├── guards/
│   │   │   └── jwt.guard.ts        # JWT 鉴权 Guard
│   │   └── strategies/
│   │       └── jwt.strategy.ts     # Passport JWT 策略
│   ├── users/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   └── users.module.ts
│   ├── workspaces/
│   │   ├── workspaces.controller.ts
│   │   ├── workspaces.service.ts
│   │   └── workspaces.module.ts
│   ├── billing/
│   │   ├── billing.controller.ts   # Stripe 结账、订阅管理
│   │   ├── billing.service.ts
│   │   └── billing.module.ts
│   ├── usage/
│   │   ├── usage.interceptor.ts    # 拦截器统计 AI 用量
│   │   ├── usage.service.ts
│   │   └── usage.module.ts
│   ├── jobs/
│   │   ├── report.processor.ts     # BullMQ 消费者
│   │   └── jobs.module.ts
│   ├── chat/
│   ├── upload/
│   ├── prisma/
│   └── common/
│       └── decorators/
│           └── current-user.decorator.ts
├── prisma/
│   └── schema.prisma
└── package.json
```

---

### 数据库模型（backend/prisma/schema.prisma）

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String            @id @default(cuid())
  email         String            @unique
  password      String            // bcrypt 加密
  name          String?
  workspaces    WorkspaceMember[]
  createdAt     DateTime          @default(now())
}

model Workspace {
  id           String            @id @default(cuid())
  name         String
  slug         String            @unique
  members      WorkspaceMember[]
  subscription Subscription?
  usageRecords UsageRecord[]
  createdAt    DateTime          @default(now())
}

model WorkspaceMember {
  id          String    @id @default(cuid())
  userId      String
  workspaceId String
  role        String    @default("member") // owner, admin, member
  user        User      @relation(fields: [userId], references: [id])
  workspace   Workspace @relation(fields: [workspaceId], references: [id])

  @@unique([userId, workspaceId])
}

model Subscription {
  id                   String    @id @default(cuid())
  workspaceId          String    @unique
  workspace            Workspace @relation(fields: [workspaceId], references: [id])
  stripeCustomerId     String?   @unique
  stripeSubscriptionId String?   @unique
  stripePriceId        String?
  status               String    @default("inactive")
  currentPeriodStart   DateTime?
  currentPeriodEnd     DateTime?
  createdAt            DateTime  @default(now())
}

model UsageRecord {
  id          String    @id @default(cuid())
  workspaceId String
  workspace   Workspace @relation(fields: [workspaceId], references: [id])
  type        String    // chat, embedding, image
  tokens      Int       @default(0)
  cost        Float     @default(0)
  createdAt   DateTime  @default(now())
}
```

---

### 后端关键代码示例

#### JWT Guard（backend/src/auth/guards/jwt.guard.ts）

```typescript
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

#### 用量拦截器（backend/src/usage/usage.interceptor.ts）

```typescript
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';
import { UsageService } from './usage.service';

@Injectable()
export class UsageInterceptor implements NestInterceptor {
  constructor(private usageService: UsageService) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const workspaceId = request.user?.workspaceId;

    const startTime = Date.now();

    return next.handle().pipe(
      tap(async () => {
        if (workspaceId) {
          // 计算 Token 用量（简化版，实际需根据响应计算）
          await this.usageService.recordUsage({
            workspaceId,
            type: 'chat',
            tokens: 100, // 实际应从响应中获取
            cost: 0.001,
          });
        }
      }),
    );
  }
}
```

#### BullMQ 处理器（backend/src/jobs/report.processor.ts）

```typescript
import { Processor, WorkerHost } from '@nestjs/bullmq';
import { Job } from 'bullmq';
import { OpenAIService } from '../openai/openai.service';

@Processor('report')
export class ReportProcessor extends WorkerHost {
  constructor(private openai: OpenAIService) {
    super();
  }

  async process(job: Job<{ prompt: string; userId: string }>) {
    const { prompt } = job.data;

    // 长耗时任务：生成报告
    const report = await this.openai.generateReport(prompt);

    // 保存到数据库或发送通知
    return report;
  }
}
```

---

### 环境变量配置

#### 后端（backend/.env）

```env
# 数据库
DATABASE_URL="postgresql://user:password@localhost:5432/ai_saas"

# JWT
JWT_SECRET="your-super-secret-jwt-key"
JWT_EXPIRES_IN="7d"

# AI
OPENAI_API_KEY="sk-..."

# Stripe
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."
STRIPE_PRICE_ID="price_..."

# Redis（BullMQ）
REDIS_URL="redis://localhost:6379"

# 天气 API（示例）
WEATHER_API_KEY="..."
```

#### 前端（frontend/.env.local）

```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

---

### 验收标准
- [ ] 用户能注册登录（JWT Token）
- [ ] 能创建/切换工作区（多租户）
- [ ] 能订阅付费计划（Stripe 测试模式）
- [ ] AI 使用有额度限制（中间件拦截）
- [ ] 能看到使用统计仪表盘
- [ ] 支持异步生成长报告（BullMQ）
- [ ] 未登录用户无法访问受保护 API（Guard）

---

## 学习资源

### 必看文档

| 资源 | 链接 | 用途 |
|------|------|------|
| **NestJS 官方文档** | https://docs.nestjs.com | 后端框架核心 |
| **Prisma 文档** | https://www.prisma.io/docs | ORM、迁移、查询 |
| **Vercel AI SDK** | https://sdk.vercel.ai/docs | 前端流式 UI |
| **LangChain.js** | https://js.langchain.com | AI 流程编排 |
| **OpenAI API** | https://platform.openai.com/docs | 底层 API 参考 |
| **NestJS + Prisma 教程** | https://docs.nestjs.com/recipes/prisma | 官方最佳实践 |

### NestJS 专项学习路径

1. **第一天**：跟着 NestJS 官方 First Steps 创建一个 CRUD API
2. **第二天**：集成 Prisma，实现数据库增删改查
3. **第三天**：学习 Module、Provider、依赖注入，重构代码
4. **第四天**：添加 ConfigModule 管理环境变量
5. **第五天**：实现文件上传、异常过滤器、拦截器

### 关键 npm 包速查

#### 后端

```bash
# NestJS 核心
npm install @nestjs/core @nestjs/common @nestjs/platform-express
npm install @nestjs/config           # 环境变量
npm install @nestjs/jwt @nestjs/passport passport passport-jwt  # 认证
npm install @nestjs/bullmq bullmq ioredis  # 任务队列

# Prisma
npm install prisma @prisma/client
npx prisma init
npx prisma migrate dev --name init
npx prisma generate

# AI
npm install openai
npm install @langchain/core @langchain/openai @langchain/community

# 工具
npm install zod zod-to-json-schema   # 类型校验
npm install class-validator class-transformer  # DTO 校验
npm install stripe                   # 支付
npm install bcrypt                   # 密码加密
npm install multer @types/multer     # 文件上传
```

#### 前端

```bash
# AI UI
npm install ai                       # Vercel AI SDK

# UI 组件
npx shadcn-ui@latest init
npx shadcn-ui@latest add button card dialog input tabs table badge

# 工具
npm install lucide-react             # 图标
npm install recharts                 # 图表
npm install react-dropzone           # 文件上传
npm install @tanstack/react-query    # 数据获取
npm install zustand                  # 状态管理
```

---

## 前端工程师的差异化优势

不要只学"调 API"，发挥你的前端专长：

| 前端能力 | AI 应用场景 |
|----------|-------------|
| **组件化设计** | 构建可复用的 AI 交互组件（ChatBubble、ThinkingStream） |
| **状态管理** | 复杂 AI 工作流的状态机（空闲/思考/工具调用/完成） |
| **动画/交互** | Token 逐字打印效果、Agent 思考过程可视化 |
| **性能优化** | 大列表虚拟化、流式渲染优化 |
| **类型安全** | 前后端共享 Zod Schema，API 类型安全 |
| **数据可视化** | AI 生成内容的图表、思维导图展示 |
| **工程化** | Monorepo 管理前后端（pnpm workspace / Turborepo） |

### 推荐深入的方向

1. **AI 原生应用架构**
   - 流式 UI 设计模式
   - 乐观更新与 AI 响应
   - 多模态交互（文本/图片/语音）

2. **Monorepo 工程化**
   - pnpm workspace 管理前后端
   - 共享 types / schemas 包
   - Turborepo 构建优化

3. **WebML（浏览器端 AI）**
   - Transformers.js
   - ONNX Runtime Web
   - MediaPipe

---

## 常见问题

### Q: 数学不好能学 AI 吗？
A: 做 AI **应用开发** 不需要深入数学。理解概念即可（向量是什么、Embedding 是什么）。如果以后想做模型训练或研究，再补数学。

### Q: Python 还需要学吗？
A: **暂时不需要**。NestJS + TypeScript 已经可以完成绝大多数 AI 应用后端开发。当你需要做数据科学或训练模型时，Python 几天就能上手。

### Q: 前后端分离比 Next.js 全栈麻烦吗？
A: 初期确实多一个服务要启动。但好处是：
- 后端可以独立部署、扩展
- Prisma 比 Next.js 的原生 ORM 强大得多
- NestJS 的模块化设计更适合大型项目
- 前后端可以分开迭代

### Q: API Key 费用高吗？
A: 学习阶段费用很低：
- OpenAI GPT-4o-mini: $0.15/1M tokens
- Embedding: $0.02/1M tokens
- 建议设置用量上限防止意外

### Q: 国内网络怎么调用 OpenAI？
A: 方案：
1. 使用代理中转 API（如：API2D、OneAPI）
2. 使用国产模型（通义千问、智谱 GLM、DeepSeek）
3. 使用本地模型（Ollama + Llama 3）

---

## 学习检查清单

### 基础能力
- [ ] 能用 NestJS + Prisma 搭建 REST API
- [ ] 能用 Next.js 搭建前端并对接后端
- [ ] 理解前后端分离架构下的数据流
- [ ] 能实现流式 SSE 通信
- [ ] 理解 Embedding 和向量检索原理
- [ ] 能实现 RAG 问答系统
- [ ] 理解 Function Calling 和 Agent 循环

### 进阶能力
- [ ] 能用 NestJS Guard + JWT 实现认证鉴权
- [ ] 能设计带权限的多租户系统
- [ ] 能集成 Stripe 支付和订阅
- [ ] 能用 BullMQ 处理异步任务
- [ ] 能优化流式输出的前端体验
- [ ] 能用 Zod 保障前后端类型安全
- [ ] 能部署生产环境（Docker / VPS）

---

> **建议**：不要看完文档再动手。从项目一的第一天就开始写代码，遇到问题再查文档。AI 领域变化太快，实践是最好的学习。

**开始时间**：___________
**预计完成**：___________
**实际完成**：___________
