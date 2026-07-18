# 技术栈（TECH_STACK）

## 分析快照

- 分支：`docs/multi-agent-collab-analysis`
- HEAD：`51086d3a17783f84fdc1d977399d449659508fa4`（源码内容等同上游 Mastra main `d0b7ff5c5a`）
- 工作区状态：clean
- 子模块状态：无（`.gitmodules` 不存在）
- 分析范围：`mozi-mastra` monorepo（即 Mastra AI agent 框架，MoZi-Cloud fork），约 150+ workspace 包
- 未覆盖范围：`node_modules/`、`dist/`、`.turbo/`、`.mastra/output/` 等依赖缓存与构建产物；未做动态运行验证

## 证据分类

- Evidence：依赖来源、构建配置、源码 import、`package.json` 字段直接证明
- Inference：由多个包的依赖/用途推断的职责归属
- Unknown：见文末

## 核心结论

[Evidence] 本仓库是一个 **pnpm + turborepo monorepo**（`mastra-turbo`，Apache-2.0，仅 `ee/` 目录为 Mastra Enterprise License）。主语言为 **TypeScript**（strict），前端使用 React 19。运行时为 Node.js ≥ 22.13。
证据：`package.json:1-112`、`pnpm-workspace.yaml:1-34`、`turbo.json`、README "Licensing" 段。

---

## 1. 编程语言与用途

| 语言 | 用途 | Evidence |
|---|---|---|
| TypeScript（strict） | 几乎全部包的源码与测试；通过 catalog 统一 `typescript: ^6.0.3` | `pnpm-workspace.yaml:42`、`tsconfig.json`、各包 `tsconfig.json` |
| JavaScript（ESM/CJS） | CLI bin（`#! /usr/bin/env node`）、构建产物（`.mjs`）、配置脚本（`.cjs`/`.mjs`） | `packages/cli/src/index.ts:1`、`packages/deployer/src/bundler/*` |
| MDX | 文档站内容（约 826 个 mdx） | `docs/src/content/en/**` |
| CSS | 设计系统 token（Tailwind v4 `@theme` + CSS variables） | `packages/playground-ui/theme.css`、`docs/custom.css` |
| Shell | husky hooks、scripts | `.husky/*` |

## 2. 构建工具 / 包管理器 / workspace

| 项 | 实际值 | Evidence |
|---|---|---|
| 包管理器 | pnpm 11.8.0（`preinstall` 强制 only-allow pnpm） | `package.json:101-105`、`pnpm-workspace.yaml` |
| Monorepo 编排 | turborepo（`turbo.json` 定义 build/lint/typecheck/clean/dev/validate:package，**无 test 任务**） | `turbo.json:7-38` |
| 库构建 | **tsup**（核心包，多入口）、**rollup**（deployer bundler）、**esbuild**（dev bundler）、**Vite 7**（前端）、**api-extractor + ts-morph**（`.d.ts` 生成） | `packages/core/tsup.config.ts`、`packages/deployer/src/bundler/index.ts`、`packages/cli/src/commands/dev/dev.ts`、`packages/playground-ui/vite.config.ts`、`packages/_types-builder` |
| 版本/发布 | changesets（`.changeset/config.json`，fixed groups） | `.changeset/config.json:8` |
| 依赖治理 | Renovate（self-hosted）、`minimumReleaseAge: 1440`、`trustPolicy: no-downgrade`、`blockExoticSubdeps: true` | `renovate.json`、`pnpm-workspace.yaml:67-86` |

## 3. 前端框架与 UI

| 项 | 实际值 | Evidence |
|---|---|---|
| 前端框架 | React 19（catalog `react: ^19.2.5`） | `pnpm-workspace.yaml:39-40` |
| Local Studio（playground） | Vite 7 SPA + React Router 7 + TanStack Query/Table + Zustand + xyflow（workflow 图） | `packages/playground/package.json`、`packages/playground/src/App.tsx:6` |
| 设计系统包 | `@mastra/playground-ui`：多入口 library，Tailwind v4 + CSS variables + TS token 三联；Base UI 作为 primitive 底层；cva + `cn()` variant 模式 | `packages/playground-ui/theme.css`、`packages/playground-ui/src/lib/utils.ts:1-7` |
| 客户端 SDK | `@mastra/client-js`（HTTP，route 类型 codegen 自 server）、`@mastra/react`（hooks，不依赖 RQ）、`@mastra/ai-sdk`（AI SDK UI 桥接） | `client-sdks/*/package.json` |
| 文档站 | Docusaurus 3.10 + Tailwind v4（独立 design system） | `docs/package.json`、`docs/docusaurus.config.ts` |
| 终端 coding agent | mastracode（pi-tui，**非 ink**），逻辑在 `@mastra/code-sdk` | `mastracode/tui/package.json:102`、`mastracode/sdk/package.json` |
| Storybook | playground-ui 用 Storybook 10 做组件开发 | `packages/playground-ui/.storybook/main.ts` |

## 4. 后端框架 / 服务

| 项 | 实际值 | Evidence |
|---|---|---|
| Web 框架 | **Hono**（`@mastra/server` 提供抽象 + 路由清单，`@mastra/hono` 提供实现） | `packages/server/package.json:155-157`、`packages/deployer/src/server/index.ts:11-12` |
| 框架适配器 | express / fastify / koa / nestjs / next / tanstack-start（均 `extends MastraServerBase`） | `server-adapters/*/src/index.ts` |
| HTTP 服务器 | `@hono/node-server`，默认端口 `PORT || 4111` | `packages/deployer/src/server/index.ts:534-588` |
| 依赖注入 | 自研 `__registerMastra` / `__registerPrimitives` 双钩子模式（非 IoC 容器） | `packages/core/src/mastra/index.ts:1460-1641` |

## 5. 数据库 / ORM / 数据访问

[Evidence] 不使用单一 ORM。存储抽象为 `MastraCompositeStore`（22 个 domain 接口，`packages/core/src/storage/base.ts:31-54`），各后端各自实现：

| 后端 | 驱动 | 用途 |
|---|---|---|
| LibSQL | `@libsql/client`（默认） | 全 storage + vector |
| PostgreSQL | `pg`（Pool） | 全 storage（21 域）+ vector（pgvector） |
| Cloudflare D1/Durable Objects/KV | `@cloudflare/*` | serverless storage |
| MongoDB / DynamoDB / ClickHouse / MSSQL / MySQL / Spanner / Convex / DuckDB / Upstash / Couchbase / DSQL | 各原生驱动 | storage 子集 |
| 向量后端 | Pinecone / Qdrant / Chroma / Lance / ElasticSearch / OpenSearch / Turbopuffer / S3Vectors / Vectorize / Upstash / Astra / Convex 等 | **仅 vector**，不可作 `storage` |

迁移：`mastra migrate`（`packages/cli/src/commands/migrate`），由各 store 的 `init()` 创建 schema。

## 6. API 与通信协议

[Evidence] REST JSON over HTTP（`/api/*`，32 个路由域，`packages/server/src/server/server-adapter/routes/index.ts:164-197`）+ SSE/chunked stream（agent stream、workflow run 进度）+ WebSocket（browser stream，`packages/deployer/src/server/index.ts:211-242`）+ MCP（stdio/SSE/StreamableHTTP，`packages/mcp`）+ A2A（JSON-RPC over HTTP，`packages/core/src/a2a`）。OpenAPI 路由 `/openapi.json`。客户端 route 类型 codegen：`@mastra/client-js` 的 `route-types.generated.ts`。

## 7. 状态管理 / 数据获取

- 前端 client state：Zustand 5（`playground-store.ts`）。
- 前端数据获取：TanStack React Query 5（playground）/ 原生 React state（`@mastra/react` 的 `useChat`）。
- 服务端运行时状态：`Mastra` 实例内私有字段 + storage 持久化；workflow 运行态通过 snapshot 持久化（suspend/resume）。
- 跨进程：PubSub（EventEmitter 默认 / Redis Streams pull / GCP PubSub push）。

## 8. 样式系统 / Design Token

[Evidence] playground-ui 采用 **Tailwind v4 + CSS variables + TS 三联 token**（`theme.css` + `src/ds/tokens/*.ts`）。ThemeProvider 用 `useSyncExternalStore` 切 dark/light。docs 有**独立的** design system（`docs/custom.css`，`--mastra-*` 命名空间，不共享 playground-ui token）。

## 9. 测试框架 / CI/CD

| 项 | 实际值 | Evidence |
|---|---|---|
| 测试框架 | Vitest 4.1.10（catalog 统一） | `pnpm-workspace.yaml:43` |
| 覆盖率 | `@vitest/coverage-v8` 仅声明，**CI 从未收集/上报** | 见 `测试与CI.md` |
| 前端测试 | MSW + Vitest（PRIMARY）、Playwright（SECONDARY） | `.claude/skills/playground-msw-tests` |
| CI | GitHub Actions（`starsling-ubuntu-24.04` 单一 Linux runner，Node 24.18.0 钉死） | `.github/actions/setup-pnpm-node/action.yaml` |
| 发布 | changesets + `npm-publish.yml`（alpha 自动 / stable 手动 / snapshot） | `.changeset/config.json` |

## 10. 容器 / 部署

- 内置 deployer：`deployers/cloud`（Mastra Cloud PaaS）、`deployers/cloudflare`、`deployers/netlify`、`deployers/vercel`。
- `mastra build` 产物 `.mastra/output/index.mjs` 自包含 Hono server，`node .mastra/output/index.mjs` 可跑。
- Workspace sandbox：本地（execa，可选 bubblewrap/seatbelt）/ 远程（E2B、Daytona、Modal、Railway、AWS AgentCore、Apple Container）。
- `.dev/docker-compose.yaml`（dev services，如 Postgres/Redis）。

## 11. 日志 / 监控 / 可观测

- 日志：`@mastra/loggers` + `@internal/core/logger`（`ConsoleLogger` 等）。
- 可观测：OTLP（`@mastra/otel-exporter`/`otel-bridge`）+ 多个 LLM 专用 exporter（Langfuse/Datadog/Braintrust/Langsmith/Arize/Arthur/Laminar/PostHog/Sentry）+ `@mastra/observability`（**外部 npm 包，源码不在本仓库**）。
- 遥测：posthog（`posthog-node`、`posthog-js`）。

## 12. 代码生成 / vendored source

- 代码生成：`provider-types.generated.d.ts`（由 `scripts/generate-providers.ts` 从 provider registry 生成）、client-js `route-types.generated.ts`（自 server Hono 路由）、CLI `route-metadata.generated.ts`。
- vendored：`packages/_vendored/*`（workspace 声明，`pnpm-workspace.yaml:7`）。
- patches：`patches/`（`@changesets/get-dependents-graph`、`pi-tui`、`tsup` 三个 patch，`pnpm-workspace.yaml:47-50`）。

## 13. 关键运行时依赖（抽样深核）

| 依赖 | 用途 | 初始化位置 | 关键路径 | Evidence |
|---|---|---|---|---|
| `@ai-sdk/*`（v4/v5/v6/v7 多版本别名） | LLM provider 接入 | `packages/core/src/llm/model/aisdk/v{4,5,6,7}` | 是（agent 核心） | `packages/core/package.json:841-902` |
| `@modelcontextprotocol/sdk` | MCP 协议 | `packages/mcp` | 是 | `packages/core/package.json` |
| `@a2a-js/sdk` | A2A 协议 | `packages/core/src/a2a` | 是 | `packages/core/package.json` |
| `execa` | spawn 子进程（CLI、sandbox、deployer） | `packages/cli/src/commands/dev/dev.ts:134` | 是 | `packages/core/src/workspace/sandbox/execa.ts` |
| `fastq` | foreach 并发队列 | workflow foreach handler | 是 | `packages/core/package.json` |
| `croner` | cron 调度 | `packages/core/src/workflows/scheduler` | 是 | `packages/core/package.json` |
| `ws` | WebSocket（browser stream） | `packages/deployer/src/server` | 是 | `packages/core/package.json` |
| `zod`（peer） | schema 校验（唯一真正的 peer dep） | 全局 | 是 | `packages/core/package.json:874-876` |
| `xxhash-wasm` | embedding 缓存键 | `packages/memory/src/index.ts:1080` | 否 | — |

## 已确认事实

- TypeScript strict monorepo，pnpm + turbo，React 19 前端，Hono 后端。
- 存储无统一 ORM，靠 `MastraCompositeStore` 抽象 + 22 个 domain 接口 + 多后端实现。
- 多版本 AI SDK（v4–v7）共存于 core。

## 合理推断

- [Inference] `packages/_internal-core` 是为了让外部 storage 适配器包不拖入整个 `@mastra/core` 而抽取的薄基础层（`MastraBase`/`MastraError`/logger/routes/storage 原语）。依据：`packages/_internal-core/package.json` + core 在 `base.ts`/`error/`/`logger/` re-export 同名类。

## Unknown 与待验证事项

- [Unknown] `@mastra/observability` 外部包的具体实现细节（源码不在本仓库）。
- [Unknown] 部分远端 workspace sandbox（E2B/Daytona/Modal/Railway/AgentCore/Apple Container）的具体运行时行为（仅见接口与测试，未动态验证）。

## 批判性评估

- 多版本 AI SDK（v4–v7）同时承载是真实的维护负担，但保证了 provider 混用能力（`packages/core/package.json:841-902`）。
- `turbo.json` 无 `test` 任务——CI 绕过 turbo 直接 `pnpm vitest run`，说明测试编排与构建编排解耦（见 `测试与CI.md`）。

## 建设性改善建议

- [Recommendation] 收敛 AI SDK 版本到单一 major（当 provider 生态允许），降低 core 维护成本。优先级：低。难度：高。依据：`packages/core/package.json:841-902`。
- [Recommendation] 将 client-js 与 docs 的 design token 统一（当前 playground-ui 与 docs 各一套 token）。优先级：低。难度：中。依据：`docs/custom.css` vs `packages/playground-ui/theme.css`。

## 主要证据索引

- `package.json`、`pnpm-workspace.yaml`、`turbo.json`
- `packages/core/package.json`、`packages/core/tsup.config.ts`
- `packages/server/package.json`、`packages/deployer/src/server/index.ts`
- `packages/playground-ui/theme.css`、`client-sdks/*/package.json`
- `.changeset/config.json`、`.github/actions/setup-pnpm-node/action.yaml`
