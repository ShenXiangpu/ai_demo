# ChatGPT Web 后端服务

## 概述

这是 ChatGPT Web 项目的后端服务，基于 Express 框架构建。它作为前端和 OpenAI API（或第三方兼容 API）之间的桥梁，处理聊天请求、认证、限流和代理等逻辑。

## 技术栈

| 技术 | 用途 |
|------|------|
| **Node.js** (^16 \|\| ^18 \|\| ^20) | 运行时环境 |
| **Express** | HTTP 服务框架 |
| **TypeScript** | 开发语言 |
| **tsup** | TypeScript 打包工具 |
| **esno** | 开发时直接运行 TypeScript |
| **chatgpt** | OpenAI ChatGPT API 封装库 |
| **express-rate-limit** | 请求限流中间件 |
| **socks-proxy-agent / https-proxy-agent** | 代理支持 |
| **dotenv** | 环境变量管理 |

## 目录结构

```
service/
├── .env                  # 环境配置文件（敏感信息，不提交）
├── .env.example          # 环境变量模板
├── .eslintrc.json        # ESLint 配置
├── .npmrc                # npm/pnpm 配置
├── tsconfig.json         # TypeScript 编译配置
├── tsup.config.ts        # tsup 打包配置
├── package.json
└── src/
    ├── index.ts                 # 服务入口（Express 路由和启动）
    ├── types.ts                 # 请求/响应类型定义
    ├── chatgpt/
    │   ├── index.ts             # ChatGPT 核心适配层
    │   └── types.ts             # ChatGPT 模块类型定义
    ├── middleware/
    │   ├── auth.ts              # 认证中间件
    │   └── limiter.ts           # 限流中间件
    └── utils/
        ├── index.ts             # 统一响应工具函数
        └── is.ts                # 类型判断工具函数
```

## 搭建过程详解

### 1. 项目初始化

```json
// package.json 核心配置
{
  "scripts": {
    "start": "esno ./src/index.ts",       // 开发启动
    "dev": "esno watch ./src/index.ts",   // 热重载开发
    "build": "pnpm clean && tsup",        // 生产构建
    "prod": "node ./build/index.mjs",      // 生产运行
    "lint": "eslint ."                     // 代码检查
  }
}
```

**关键依赖说明：**
- `esno` — 基于 esbuild 的 TypeScript 执行器，开发时无需预先编译，直接运行 `.ts` 文件
- `tsup` — 基于 esbuild 的打包工具，将 TypeScript 编译为单一 ESM 文件输出到 `build/` 目录
- `chatgpt` — 社区维护的 ChatGPT API 封装库，同时支持官方 API 和非官方代理两种模式

### 2. 环境变量配置

```
# .env 文件 - 服务运行所需的全部配置

# 两种认证方式二选一：
OPENAI_API_KEY=sk-xxx           # 官方 API 方式（推荐）
OPENAI_ACCESS_TOKEN=xxx          # 非官方代理方式

# API 地址（默认 OpenAI，可改为任意兼容 API）
# 例如 DeepSeek: https://api.deepseek.com/v1
OPENAI_API_BASE_URL=

# 模型名称（默认 gpt-3.5-turbo）
# 例如 DeepSeek: deepseek-v4-flash
OPENAI_API_MODEL=

# 安全与限流
AUTH_SECRET_KEY=                 # 访问密码（留空则不启用）
MAX_REQUEST_PER_HOUR=100         # 每小时最大请求数
TIMEOUT_MS=100000                # 请求超时（毫秒）

# 代理配置（如需在国内访问 OpenAI）
SOCKS_PROXY_HOST=127.0.0.1
SOCKS_PROXY_PORT=7890
HTTPS_PROXY=http://127.0.0.1:7890
```

### 3. Express 服务入口

`src/index.ts` 是整个服务的入口，核心功能如下：

```typescript
import express from 'express'

const app = express()
const router = express.Router()

app.use(express.static('public'))  // 静态文件服务
app.use(express.json())            // JSON 请求体解析

// CORS 跨域配置
app.all('*', (_, res, next) => {
  res.header('Access-Control-Allow-Origin', '*')
  res.header('Access-Control-Allow-Headers', 'authorization, Content-Type')
  res.header('Access-Control-Allow-Methods', '*')
  next()
})
```

**路由说明：**

| 路由 | 方法 | 中间件 | 功能 |
|------|------|--------|------|
| `/chat-process` | POST | auth + limiter | 处理聊天请求（流式响应） |
| `/config` | POST | auth | 获取当前配置信息 |
| `/session` | POST | 无 | 获取会话状态（是否有密码、当前模型类型） |
| `/verify` | POST | 无 | 验证密码是否正确 |

服务同时监听 `/` 和 `/api` 两个路径前缀，所以前端可以通过 `/api/chat-process` 访问。

#### 流式聊天响应

```typescript
router.post('/chat-process', [auth, limiter], async (req, res) => {
  res.setHeader('Content-type', 'application/octet-stream')

  const { prompt, options, systemMessage, temperature, top_p } = req.body
  let firstChunk = true

  await chatReplyProcess({
    message: prompt,
    lastContext: options,
    process: (chat) => {
      // 每块数据用换行分隔，第一块不带前置换行
      res.write(firstChunk ? JSON.stringify(chat) : `\n${JSON.stringify(chat)}`)
      firstChunk = false
    },
    systemMessage,
    temperature,
    top_p,
  })
})
```

流式响应的设计要点：
- 设置 `Content-type: application/octet-stream` 使响应保持长连接
- 使用 `res.write()` 逐步推送数据，而非 `res.send()` 一次性返回
- 数据以换行符 `\n` 分隔，前端按行解析即可还原每个数据块

### 4. ChatGPT 适配层

`src/chatgpt/index.ts` 是核心适配层，封装了 `chatgpt` npm 包的两种调用方式。

#### 双模式支持

```typescript
// 根据环境变量选择模式
if (有 OPENAI_API_KEY) {
  // 模式一：官方 API（推荐）
  api = new ChatGPTAPI({
    apiKey: process.env.OPENAI_API_KEY,
    apiBaseUrl: 'https://api.deepseek.com/v1',  // 可自定义
    completionParams: { model: 'deepseek-v4-flash' },
  })
  apiModel = 'ChatGPTAPI'
}
else {
  // 模式二：非官方代理
  api = new ChatGPTUnofficialProxyAPI({
    accessToken: process.env.OPENAI_ACCESS_TOKEN,
    apiReverseProxyUrl: 'https://ai.fakeopen.com/api/conversation',
  })
  apiModel = 'ChatGPTUnofficialProxyAPI'
}
```

**模式对比：**

| 特性 | 官方 API (ChatGPTAPI) | 非官方代理 (ChatGPTUnofficialProxyAPI) |
|------|----------------------|--------------------------------------|
| 触发条件 | 设置 `OPENAI_API_KEY` | 仅设置 `OPENAI_ACCESS_TOKEN` |
| 费用 | 按量付费 | 免费（有频率限制） |
| 稳定性 | 高 | 依赖第三方代理 |
| 代理支持 | SOCKS5 / HTTPS 代理 | 同左 |
| 兼容性 | 兼容任何 OpenAI 格式的 API（如 DeepSeek） | 仅适用于 ChatGPT 网页版 |

#### 模型参数智能适配

```typescript
// 根据模型名称自动调整 token 限制
if (model.includes('gpt-4')) {
  if (model.includes('32k')) {
    options.maxModelTokens = 32768
    options.maxResponseTokens = 8192
  }
  else if (/-4o-mini/.test(model)) {
    options.maxModelTokens = 128000
    options.maxResponseTokens = 16384
  }
  else if (/-preview|-turbo/.test(model)) {
    options.maxModelTokens = 128000
    options.maxResponseTokens = 4096
  }
}
```

#### 代理配置

支持 SOCKS5 和 HTTPS 两种代理方式，按优先级判断：

```typescript
function setupProxy(options) {
  if (有 SOCKS_PROXY_HOST && SOCKS_PROXY_PORT) {
    const agent = new SocksProxyAgent({
      hostname: SOCKS_PROXY_HOST,
      port: SOCKS_PROXY_PORT,
    })
    options.fetch = (url, opts) => fetch(url, { agent, ...opts })
  }
  else if (有 HTTPS_PROXY || ALL_PROXY) {
    const agent = new HttpsProxyAgent(HTTPS_PROXY)
    options.fetch = (url, opts) => fetch(url, { agent, ...opts })
  }
}
```

使用 `node-fetch` 配合代理 agent，替换 `chatgpt` 库默认的 `fetch` 实现，确保 API 请求通过代理发送。

### 5. 中间件

#### 认证中间件 (auth.ts)

```typescript
const auth = async (req, res, next) => {
  const AUTH_SECRET_KEY = process.env.AUTH_SECRET_KEY
  if (AUTH_SECRET_KEY 不为空) {
    const Authorization = req.header('Authorization')
    // 验证 Bearer token 是否与配置的密钥一致
    if (!Authorization || Authorization.replace('Bearer ', '') !== AUTH_SECRET_KEY)
      throw new Error('无访问权限')
    next()
  }
  else {
    next()  // 未配置密钥则不验证
  }
}
```

设计特点：只有当 `AUTH_SECRET_KEY` 有值时才会启用认证，留空则完全开放访问。

#### 限流中间件 (limiter.ts)

```typescript
const limiter = rateLimit({
  windowMs: 60 * 60 * 1000,   // 时间窗口：1 小时
  max: maxCount,                // 最大请求数（0 表示不限制）
  statusCode: 200,              // 返回 200 而非 429，但消息提示限流
})
```

当 `MAX_REQUEST_PER_HOUR` 设为 0 或留空时，限流不生效。

### 6. 统一响应工具

```typescript
// src/utils/index.ts
export function sendResponse<T>(options) {
  if (options.type === 'Success') {
    return Promise.resolve({
      message: options.message ?? null,
      data: options.data ?? null,
      status: 'Success',
    })
  }
  return Promise.reject({
    message: options.message ?? 'Failed',
    data: options.data ?? null,
    status: 'Fail',
  })
}
```

所有 API 响应使用统一的 `{ status, message, data }` 格式，前端可以统一处理。

### 7. 构建与部署

#### 开发运行

```bash
# 一键启动（开发模式）
pnpm start

# 带文件监听的热重载
pnpm dev
```

#### 生产构建

```bash
# 1. 构建（输出到 build/ 目录）
pnpm build

# 构建产物说明：
# - 使用 tsup 将 TypeScript 打包为单个 ESM 文件
# - 输出格式: build/index.mjs
# - 开启 sourcemap 方便调试
# - 自动添加 ESM 需要的 import shims

# 2. 运行构建后的代码
pnpm prod
```

`tsup.config.ts` 打包配置：

```typescript
import { defineConfig } from 'tsup'

export default defineConfig({
  entry: ['src/index.ts'],    // 入口文件
  outDir: 'build',            // 输出目录
  target: 'es2020',           // 输出目标
  format: ['esm'],            // ESM 模块格式
  splitting: false,            // 不拆分包
  sourcemap: true,             // 生成 sourcemap
  minify: false,               // 不压缩（便于调试）
  shims: true,                 // 添加 ESM shims
})
```

#### Docker 部署

项目根目录的 `Dockerfile` 会构建包含前后端的容器，后端服务运行在容器内的 3002 端口。也可参考 `docker-compose/` 目录的配置。

## API 接口文档

### `POST /chat-process`

聊天请求接口（流式响应）。

**请求体：**
```json
{
  "prompt": "用户消息",
  "options": {
    "conversationId": "可选，对话 ID",
    "parentMessageId": "可选，父消息 ID"
  },
  "systemMessage": "可选，系统提示词",
  "temperature": 0.8,
  "top_p": 1
}
```

**响应：** 流式返回多个 JSON 对象，以换行符分隔。

### `POST /config`

获取当前后端配置信息（模型类型、代理设置、用量等）。

### `POST /session`

获取会话状态。

**响应示例：**
```json
{
  "status": "Success",
  "data": {
    "auth": true,
    "model": "ChatGPTAPI"
  }
}
```

### `POST /verify`

验证密码。

**请求体：**
```json
{ "token": "用户输入的密码" }
```

## 常见问题

**Q: 收到 400 错误 "model not found"？**
A: 当前 API 服务不支持 `gpt-3.5-turbo` 模型，在 `.env` 中设置 `OPENAI_API_MODEL` 为正确的模型名，如 `deepseek-v4-flash`。

**Q: 收到 429 错误？**
A: 请求过于频繁，检查 `MAX_REQUEST_PER_HOUR` 配置，或确认网络代理状态正常。

**Q: 如何切换 DeepSeek / 其他兼容 API？**
A: 配置以下三个变量即可：
```
OPENAI_API_KEY=你的密钥
OPENAI_API_BASE_URL=https://api.deepseek.com/v1
OPENAI_API_MODEL=deepseek-v4-flash
```
