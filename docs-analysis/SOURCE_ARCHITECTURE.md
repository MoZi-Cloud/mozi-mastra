# 源码架构（SOURCE_ARCHITECTURE）

## 分析快照

- 分支：`docs/multi-agent-collab-analysis` / HEAD：`51086d3a17` / 工作区：clean / 子模块：无
- 分析范围：`mozi-mastra` monorepo 全量自有源码
- 未覆盖：`node_modules`/`dist`/`.turbo` 产物；第三方依赖内部；未穷尽每个函数

## 证据分类

- Evidence：import 关系、类声明、`package.json` exports 直接证明
- Inference：多证据推导的分层/职责
- Unknown：见文末

## 核心结论

[Evidence] 本仓库是 **Mastra 框架的 pnpm/turborepo monorepo**，约 150+ workspace 包。中央编排器是 `Mastra` 类（`packages/core/src/mastra/index.ts:637-650`），采用**自研双钩子依赖注入**（`__registerMastra` + `__registerPrimitives`），无 IoC 容器。core 内部分层清晰、循环依赖已被显式打破。

---

## 1. 仓库总体结构（顶层目录职责）

| 目录 | 职责 | Evidence |
|---|---|---|
| `packages/` | 核心包（core/server/deployer/cli/memory/rag/evals/mcp/playground/playground-ui/auth/agent-builder/editor/schema-compat/fastembed/loggers/create-mastra/codemod/mcp-docs-server + `_internals`/`_vendored`/`_changeset-cli` 等内部包） | `pnpm-workspace.yaml:8-9` |
| `stores/` | ~25 个存储/向量后端（libsql/pg/redis/mongodb/dynamodb/cloudflare-d1/upstash/...） | `stores/*/package.json` |
| `deployers/` | 4 个部署目标（cloud/cloudflare/netlify/vercel） | `deployers/*/package.json` |
| `server-adapters/` | 7 个 web 框架适配器（hono/express/fastify/koa/nestjs/next/tanstack-start） | `server-adapters/*/package.json` |
| `client-sdks/` | client-js / react / ai-sdk | `client-sdks/*/package.json` |
| `auth/` | 11 个 auth provider（clerk/auth0/supabase/better-auth/workos/okta/firebase/google/neon/cloud/studio） | `auth/*/package.json` |
| `observability/` | 12 个可观测 exporter（langfuse/datadog/braintrust/langsmith/arize/arthur/laminar/posthog/sentry/otel-bridge/otel-exporter/mastra） | `observability/*/package.json` |
| `workflows/` | durable runner（inngest/temporal） | `workflows/*/package.json` |
| `pubsub/` | redis-streams / google-cloud-pubsub | `pubsub/*/package.json` |
| `voice/` | 17 个 voice provider | `voice/*/package.json` |
| `browser/` | agent-browser / browser-viewer | `browser/*/package.json` |
| `channels/` | slack 等 | `channels/*/package.json` |
| `signals/` | github 等 | `signals/*/package.json` |
| `workspaces/` | 远程 sandbox（e2b/daytona/railway/apple-container/modal/blaxel/s3/gcs/azure） | `workspaces/*/package.json` |
| `embedders/`、`integrations/`、`agent-sdks/`、`templates/`、`e2e-tests/`、`explorations/` | 各自辅助 | — |
| `mastracode/` | 旗舰 coding agent（sdk + tui + web） | `mastracode/*/package.json` |
| `ee/` | 企业版 license 文件 | `ee/LICENSE` |
| `docs/` | Docusaurus 文档站 | `docs/package.json` |

## 2. `@mastra/core` 公共导出面

[Evidence] `packages/core/package.json:13-825` 定义约 **75 个子路径入口**（ESM+CJS 双发，`sideEffects:false`）。根 `.` 仅导出 `Mastra` 与 `Config`（`src/index.ts:1`），实际功能必须用子路径（`@mastra/core/agent`、`/workflows`、`/tools`、`/memory`、`/storage`、`/llm`、`/mcp`、`/a2a`、`/workspace`、`/voice`、`/evals`、`/observability`、`/server`、`/deployer`、`/auth`、`/auth/ee`、`/agent-builder/ee` 等）。另有 14 个 storage domain 子路径（`./storage/domains/*`）。

## 3. 分层与依赖方向（core 内部）

```mermaid
graph TD
    Mastra[mastra/ 顶层编排器] --> Agent[agent/]
    Mastra --> Storage[storage/]
    Mastra --> MCP[mcp/]
    Mastra --> A2A[a2a/]
    Mastra --> WS[workspace/]
    Mastra --> Server[server/]
    Mastra --> Workflows[workflows/]
    Mastra --> Tools[tools/]
    Mastra --> LLM[llm/]
    Mastra --> MemoryCore[memory/ abstract]
    Agent --> Loop[loop/]
    Agent --> LLM
    Agent --> MemoryCore
    Loop --> Workflows
    Workflows -. type-only .-> Agent
    Storage -. type-only .-> Agent
    Tools --> Base[(base/error/logger/observability/schema/types)]
    LLM --> Base
    Workflows --> Base
    Loop --> Base
```

[Evidence] 关键边界：
- `mastra/` 从几乎所有子系统 import（`mastra/index.ts:1-79`）——顶层编排器。
- `agent/agent.ts` import `loop/network`、`llm/model/*`、`memory/*`，但**不直接 import `storage`**，经 `mastra.getStorage()` 访问。
- `workflows/workflow.ts` & `step.ts` **不 import** storage/agent/llm/mcp/loop（grep 验证）。
- `storage/` → `agent/` 仅 `import type`（`storage/types.ts:2`）——运行时无依赖。
- `loop/loop.ts` import `workflows/stream`（位于 workflow 与 agent 之间）。
- `llm/model/model.loop.ts` import `../../loop` 与 `../../mastra`（仅类型）——core 内唯一非 mastra/ 模块 import mastra/。

**循环依赖已显式打破**（源码注释）：
- `workflows/create.ts:1-15`：拆分工厂打破 `workflow.ts ↔ agent.ts` ESM 循环。
- `agent/index.ts:35-37`：DurableAgent 不在 `./agent/index.ts` re-export 以避免循环。

## 4. 模块依赖图（包间，主要）

```mermaid
graph LR
    Core["@mastra/core"] --> SchemaCompat["@mastra/schema-compat"]
    Memory["@mastra/memory"] -. peer .-> Core
    Rag["@mastra/rag"] -. peer .-> Core
    Evals["@mastra/evals"] -. peer .-> Core
    Server["@mastra/server"] --> Core
    Deployer["@mastra/deployer"] --> HonoAdapter["@mastra/hono"]
    HonoAdapter --> Server
    CLI["mastra (CLI)"] --> Deployer
    CLI --> Server
    Stores["stores/*"] --> InternalCore["@internal/core"]
    Stores --> Core
    InternalCore -. thin base .-> Core
    ClientJS["@mastra/client-js"] --> Core
    ReactSDK["@mastra/react"] --> ClientJS
    Playground["@internal/playground"] --> ReactSDK
    Playground --> PlaygroundUI["@mastra/playground-ui"]
```

[Evidence] `@mastra/memory`/`rag`/`evals` 均 `peerDependencies: @mastra/core`，core **从不反向 import** 它们。

## 5. 应用入口

[Evidence] 作为库无单一 main。`Mastra` 实例在用户代码构造（`src/mastra/index.ts`），或由 deployer 打包、或由 server 按请求 `registerMastra`。CLI 入口：`packages/cli/src/index.ts:1`（`#! /usr/bin/env node`）。服务入口：`packages/deployer/src/server/index.ts:534` `createNodeServer`。

## 6. 依赖注入机制（`__registerMastra` / `__registerPrimitives`）

[Evidence] 双钩子模式：
- `__setLogger`（`MastraBase`，`packages/_internal-core/src/base/MastraBase.ts:45-50`）——唯一通用钩子。
- `__registerMastra(mastra)`：Mastra 构造函数对每个已注册子系统调用（`mastra/index.ts:1310-1641`）。实现：`Agent`（`agent.ts:3090`）、`MastraCompositeStore`（`storage/base.ts:413`）、`MastraLLMV1`/`VNext`、`MastraMemory`、`Processor`、`BackgroundTaskManager`、`DurableAgent`、`MastraWorker` 等。
- `__registerPrimitives({logger, storage, agents, tts, vectors, memory})`（`action/index.ts:9-16`）：Mastra → Agent（`agent.ts:2292-2298`）→ LLM。

**注册顺序不变量**（`mastra/index.ts:1472-1473` 注释）：tools/processors 必须在 agents/MCP servers 之前注册（"agents 和 MCP servers 可能引用其他原语"）。在 Agent 之后 addTool **不会**触发自动注册。

**默认值自动创建**（未提供时）：`InMemoryServerCache`、`InMemoryStore`（带警告）、`EventEmitterPubSub`、`InMemoryDB`（workflows + backgroundTasks fallback）。

## 7. 状态所有权 / 生命周期

- `Mastra` 持有所有子系统引用（私有字段 `#agents`/`#workflows`/`#storage`/...）。
- Workflow 运行态：snapshot 持久化（`workflows` storage domain），suspend/resume。
- 后台 worker：`startWorkers()`（`mastra/index.ts:5182-5360`）启动 `SchedulerWorker`/`OrchestrationWorker`/`BackgroundTaskWorker`，崩溃恢复 `restartAllActiveWorkflowRuns`。
- 优雅关闭：SIGINT/SIGTERM → `mastra.shutdown()`（`deployer/server/index.ts:618-652`，5s 超时）。

## 8. 配置系统

[Evidence] `Config` 接口（`mastra/index.ts:234-591`）：~35 字段（agents/storage/vectors/logger/workflows/agentControllers/tts/observability/server/studio/mcpServers/bundler/pubsub/cache/scorers/tools/processors/memory/workspace/gateways/...）。环境变量：`MASTRA_DEV`、`MASTRA_OFFLINE`、`MASTRA_LICENSE_KEY`、`MASTRA_EE_LICENSE`、`MASTRA_WORKERS`、`MASTRA_STEP_EXECUTION_URL`、`PORT`。

## 9. 错误模型 / 日志 / 安全边界

- 错误：`MastraError` + `ErrorDomain` 枚举（`_internal-core/src/error/index.ts:7-27,142`）。
- 日志：`@internal/core/logger`（`ConsoleLogger` 等），`__setLogger` 级联。
- 安全边界：tool `requireApproval`、MCP elicitation、FGA/RBAC（EE，`core/auth/ee`）、license 校验（`mastra/index.ts:1436-1442`）。`run-command-tool.ts` 带命令白名单/黑名单。

## 10. 进程 / 异步任务模型

- 单 Node 进程内 async（`DefaultExecutionEngine`）。
- 多进程：PubSub（Redis Streams pull / GCP PubSub push）+ `OrchestrationWorker` 订阅 `workflows` topic。
- 后台进程：`LocalProcessManager`（sandbox）、`background:true` tool。

## 11. 平台抽象 / 扩展机制

见 `扩展机制.md`。核心抽象（abstract class + 子类化）：`MastraCompositeStore`、`MastraVector`、`MastraMemory`、`MastraVoice`、`MastraBrowser`、`MastraAuthProvider`、`ObservabilityExporter`、`PubSub`、`SignalProvider`、`ChannelProvider`、`ExecutionEngine`、`MastraModelGatewayInterface`。

## 12. 测试结构 / 部署结构

- 测试：colocated（`*.test.ts` + `__tests__/`），见 `测试与CI.md`。
- 部署：`.mastra/output/index.mjs` 自包含；4 个 deployer + Cloud PaaS。

## 13. 生成代码 / vendored

- 生成：`provider-types.generated.d.ts`、client-js `route-types.generated.ts`、CLI `route-metadata.generated.ts`。
- vendored：`packages/_vendored/*`；patches：3 个（`patches/`）。

## 14. 技术债务 / 架构风险 / 文档冲突

见「架构边界审计」与文末。

## 启动时序图

```mermaid
sequenceDiagram
    participant U as 用户代码/CLI
    participant B as BuildBundler/DevBundler
    participant D as createNodeServer(deployer)
    participant M as Mastra 实例
    participant S as Storage
    participant W as Workers
    U->>B: mastra dev/build
    B->>D: 生成 .mastra/output/index.mjs
    D->>M: new Mastra({...}) + DI 注册
    D->>S: storage.init()
    D->>M: mastra.startWorkers()
    M->>W: Scheduler/Orchestration/BackgroundTaskWorker.start()
    D->>D: serve(4111) + registerRoutes(/api/*)
    D->>U: server-ready (IPC)
```

## 关键调用链（agent generate）

```mermaid
graph LR
    A["agent.generate/stream"] --> LLM["MastraLLMVNext.loop()"]
    LLM --> AISDK["@ai-sdk/* v4-7"]
    LLM --> Tools["工具调用 (createTool.execute)"]
    Tools --> Mem["memory/ storage"]
    Tools --> WS["workspace/sandbox"]
    A --> Scorers["runScorer (agent.ts:6081)"]
```

## 架构边界审计

| 检查项 | 发现 | Evidence |
|---|---|---|
| 循环依赖 | 已显式打破（2 处源码注释） | `workflows/create.ts:1-15`、`agent/index.ts:35-37` |
| 跨层调用 | `model.loop.ts` import `../../mastra`（仅类型）——轻微 | `model.loop.ts:8` |
| 全局状态 | `GatewayRegistry` 单例（`provider-registry.ts:614`）；`LicenseClient.getInstance`（`mastra/index.ts:1436`） | — |
| 模块职责重叠 | `@internal/core` 与 core 的 base/error/logger re-export 同名类（薄抽取，非重复实现） | `_internal-core/src/**` |
| 数据访问泄漏 | agent 不直接 import storage，经 `mastra.getStorage()` | `agent.ts` |
| UI 与业务耦合 | playground 是 composition 层，UI primitives 在 playground-ui | `packages/playground/CLAUDE.md` |
| 错误边界 | step 抛错 → step `retries` / workflow `retryConfig`；`bail()`/`abort()` | `workflows/**` |
| 生命周期边界 | 注册顺序不变量（tools before agents） | `mastra/index.ts:1472-1473` |

## 已确认事实

- 清晰分层 + 自研 DI，循环依赖已打破。
- core 仅 `zod` 为真正 peer；AI SDK provider 包均为 devDeps（不随 core 发布）。
- 多版本 AI SDK（v4–v7）共存。

## 合理推断

- [Inference] `@internal/core` 抽取是为了让 storage 适配器包不拖入整个 core。

## Unknown 与待验证事项

- [Unknown] core 75 个子路径是否每个都被实际消费（未穷尽）。
- [Unknown] `packages/_vendored/*` 具体内容（未深入）。

## 批判性评估

- `model.loop.ts` import `../../mastra`（仅类型）是 core 内少有的"反向"依赖，虽类型擦除后无害，但属架构异味。
- 多版本 AI SDK 共存是真实维护负担。

## 建设性改善建议

- [Recommendation] `model.loop.ts` 对 `mastra/` 的类型依赖改经 `@internal/core` 或显式接口，消除反向引用。优先级：低。难度：中。依据：`model.loop.ts:8`。
- [Recommendation] 为 `Mastra` 构造函数注册顺序不变量加运行时断言/测试（防回归）。优先级：中。难度：低。依据：`mastra/index.ts:1472-1473`。

## 主要证据索引

- `packages/core/src/mastra/index.ts`、`packages/core/src/agent/agent.ts`、`packages/core/src/workflows/{workflow,create,step}.ts`
- `packages/core/src/storage/base.ts`、`packages/core/src/llm/model/{model,model.loop,router}.ts`
- `packages/core/src/loop/loop.ts`、`packages/core/src/action/index.ts`
- `packages/_internal-core/src/base/MastraBase.ts`、`packages/core/package.json`
