# 后端开发指南（BACKEND_Development）

## 分析快照

- 分支：`docs/multi-agent-collab-analysis` / HEAD：`51086d3a17` / 工作区：clean / 子模块：无
- 分析范围：`@mastra/server` / `@mastra/deployer` / `mastra` CLI / `server-adapters/*` / `stores/*` / `workflows/{inngest,temporal}` / `pubsub/*`
- 未覆盖：动态运行验证

## 证据分类

- Evidence：源码/配置直接证明；Inference：多证据推导；Unknown：见文末

## 核心结论

[Evidence] 后端核心是 **`@mastra/server`（抽象 + 路由清单）+ `@mastra/hono`（实现）+ `@mastra/deployer`（装配 + bundler）+ `mastra` CLI**。`@mastra/server` 顶层入口故意 throw（禁止整包 import）。HTTP 框架为 Hono，但经 server-adapters 可挂到 express/fastify/koa/nestjs/next/tanstack-start。
证据：`packages/server/src/index.ts:1-3`、`packages/deployer/src/server/index.ts:11-12`。

---

## 1. 后端入口

- **库入口**：用户 `new Mastra({...})` → 通过 deployer 打包成 `.mastra/output/index.mjs`。
- **服务入口**：`createNodeServer(mastra, {tools, studio})`（`packages/deployer/src/server/index.ts:534-654`）。
- **CLI 入口**：`packages/cli/src/index.ts:1`（`mastra` bin）。

## 2. 初始化流程（createNodeServer）

[Evidence] `deployer/src/server/index.ts:108-654`：
1. `createHonoServer`（装配，不绑端口）：注入 bundled tools → typed Hono app → `describeRoute` 中间件 → custom route auth config → `new MastraServer({app, mastra, tools, taskStore: new InMemoryTaskStore()})` → middleware 顺序（context/auth/httpLog/EE license/FGA/customApiRoutes/registerRoutes）→ 可选 swagger + dev-only `/__restart-active-workflow-runs` + Studio 静态资源。
2. `serve(...)` 绑端口（`PORT || 4111`）。
3. `injectWebSocket?.(server)`（browser stream）。
4. `mastra.startWorkers()`（或老 API `startEventEngine()`）。
5. SIGINT/SIGTERM → `mastra.shutdown()`（5s 超时，释放如 DuckDB 文件锁）。

## 3. 服务注册 / 路由注册

[Evidence] `SERVER_ROUTES`（`packages/server/src/server/server-adapter/routes/index.ts:164-197`）：32 个域（AGENTS/AUTH/WORKFLOWS/TOOLS/PROCESSORS/RESPONSES/CONVERSATIONS/MEMORY/SCORES/OBSERVABILITY/LOGS/VECTORS/A2A/WORKSPACE/LEGACY/MCP/STORED_*/TOOL_PROVIDER/PROCESSOR_PROVIDER/SYSTEM/DATASETS/BACKGROUND_TASK/EDITOR_BUILDER/AGENT_BUILDER/SCHEDULES/CHANNELS/AGENT_CONTROLLER）。

- `MastraServer.registerRoutes()`（`server-adapter/index.ts:1089-1106`）逐个调抽象 `registerRoute(app, route, {prefix})`。
- `init()` 固定顺序（`:703-712`）：`registerContextMiddleware → registerAuthMiddleware → registerHttpLoggingMiddleware → validateEELicense → validateAgentBuilderLicense → validateFGAPolicyCoverage → registerCustomApiRoutes → registerRoutes`。
- OpenAPI `/openapi.json` 末尾按需追加。

## 4. 配置加载 / 日志初始化

- 配置：`Config` 接口（`mastra/index.ts:234-591`）；env：`MASTRA_DEV/OFFLINE/LICENSE_KEY/EE_LICENSE/WORKERS/STEP_EXECUTION_URL/PORT`。
- 日志：`__setLogger` 级联；默认 `ConsoleLogger`。

## 5. API 接口（抽样 handler）

[Evidence] 典型 handler 模板（以 workflow 为例，`packages/server/src/server/handlers/workflows.ts`）：

```
入口：POST /api/workflows/:workflowId/runs/create
→ 参数：{inputData}（Zod 校验）
→ 调用服务：mastra.getWorkflow(id).createRun()
→ 数据访问：workflow storage domain（snapshot 持久化）
→ 事务边界：单 run snapshot（CAS）
→ 错误类型：MastraError
→ 调用方：@mastra/client-js / Studio / CLI api
→ Evidence：packages/server/src/server/handlers/workflows.ts、routes/workflows.ts:28-53（23 路由）
```

其他关键 handler 域：agents（generate/stream/evaluate）、memory（threads/messages）、observability（traces/metrics/logs）、scores、tools、mcp、auth（EE）。

## 6. 应用服务 / 领域逻辑 / 数据访问

- 应用服务层：核心是 `Agent`/`Workflow`/`Tool`/`Memory` 类自身（非传统 service/repository 三层）。
- 数据访问：`MastraCompositeStore`（22 domain，`storage/base.ts:31-54`）。LibSQL 实现 22 域（`stores/libsql/src/storage/index.ts:166-266`），PG 实现 21 域（少 threadState）。
- 组合优先：`domains > editor > default`（`base.ts:333-401`）——可"memory 放 LibSQL、workflows 放 PG"。

## 7. 数据库 / Schema / migration

- 无统一 ORM；各 store `init()` 建表（如 LibSQL 应用 PRAGMA：WAL/busy_timeout/synchronous=NORMAL，`stores/libsql/src/storage/index.ts:306-338`）。
- `mastra migrate`（`cli/src/index.ts:319-327`）。
- 数据域：threads/messages（memory 域）、workflow_snapshots（workflows 域）、traces（observability 域）、scores/scorerDefinitions（scores/harness 域）。

## 8. 事务 / 并发 / 缓存 / 队列

- 事务：单 workflow run snapshot CAS；scheduler CAS claim（集群只有一个实例能 claim，`scheduler.ts:22-26`）。
- 并发：foreach 用 fastq 队列（concurrency）；PubSub competing consumers（Redis Streams consumer group）。
- 缓存：`InMemoryServerCache`；memory embedding LRU（`packages/memory/src/index.ts:1080`，`DEFAULT_EMBEDDING_CACHE_MAX_SIZE=1000`）。
- 队列：PubSub（`workflows` topic）；`OrchestrationWorker` 订阅执行。

## 9. 后台任务 / 调度

[Evidence] `Mastra.startWorkers()`（`mastra/index.ts:5182-5360`）：
- `SchedulerWorker`（cron tick 10s，CAS claim，发 `workflow.start` 事件——**scheduler 不执行 workflow**，`scheduler.ts:22-26`）。
- `OrchestrationWorker`（订阅 `workflows` topic → `WorkflowEventProcessor` 执行 step）。
- `BackgroundTaskWorker`、`AgentScheduleWorker`。
- `MASTRA_WORKERS` env 过滤 worker（`mastra/index.ts:1278-1313`）。

## 10. 鉴权 / 权限 / 安全边界

- Auth provider 抽象：`MastraAuthProvider`（`packages/_internals/auth/src/provider/index.ts:67-114`）+ 11 实现。
- EE：RBAC（`StaticRBACProvider`）、FGA（`core/auth/ee/fga-check`）、license 校验（`mastra/index.ts:1436-1442`）。
- Tool `requireApproval`；MCP elicitation；`run-command-tool.ts` 命令白名单/黑名单。

## 11. 错误处理

- `MastraError` + `ErrorDomain`；step 抛错 → `retries`/`retryConfig`；`bail()`/`abort()`。

## 12. 外部服务 / 文件系统

- 外部：LLM provider（AI SDK）、observability exporter、PubSub broker、远端 sandbox。
- 文件系统：`LocalFilesystem`（`packages/core/src/workspace/filesystem`）+ sandbox（execa，可选 bubblewrap/seatbelt）。

## 13. 扩展方式 / 测试方式 / 调试入口

- 扩展：见 `扩展机制.md`（abstract class + 子类化）。
- 测试：colocated `*.test.ts` + `*.integration.test.ts` + `*.e2e.test.ts`；server 63 测试文件。
- 调试：`mastra dev`（rollup watch + 子进程 + 热重启）；Studio Observability 面板看 trace。

## 14. 已知限制 / 后端技术债务

- `@mastra/server` 顶层 throw（必须用子路径）——对 IDE 自动补全略不友好。
- 多版本 AI SDK 共存（core 维护负担）。
- [Unknown] 部分远端 storage backend（Couchbase/Astra 等）仅 vector，不能作 `storage`——易误用。

## 主要 API 索引（抽样）

| 入口 | 方法 | Evidence |
|---|---|---|
| `Mastra` | `getAgent`/`getWorkflow`/`getStorage`/`setStorage`/`startWorkers`/`shutdown`/`restartAllActiveWorkflowRuns` | `mastra/index.ts` |
| `MastraServer` | `registerRoutes`/`init` | `server/server-adapter/index.ts:703-1106` |
| `MastraCompositeStore` | `getStore`/`prune`/`__registerMastra` | `storage/base.ts:413-476` |
| `Workflow` | `.then/.branch/.parallel/.dowhile/.foreach/.commit/.createRun` | `workflows/workflow.ts` |

## 已确认事实

- server 抽象（`@mastra/server`）与实现（`@mastra/hono`）分离；deployer 仅用 hono adapter。
- scheduler 不执行 workflow，只发事件；OrchestrationWorker 执行。

## 合理推断

- [Inference] server-adapters 中 express/fastify/koa/nestjs 主要服务"集成已有框架"场景，非默认路径（deployer 只用 hono）。

## Unknown 与待验证事项

- [Unknown] 各远端 storage backend 实际生产可用性（仅静态阅读）。

## 批判性评估

- `@mastra/server` 顶层 throw 是有意设计但略显突兀。
- worker 数量受 env 静默过滤（`MASTRA_WORKERS`），配置不当时可能功能缺失且无明显报错。

## 建设性改善建议

- [Recommendation] 为 `MASTRA_WORKERS` 过滤未启用关键 worker 时加启动告警。优先级：中。难度：低。依据：`mastra/index.ts:1278-1313`。
- [Recommendation] 文档明确区分 "storage backend"（全域）与 "vector-only backend"。优先级：中。依据：`stores/*/src`（多包仅 vector）。

## 主要证据索引

- `packages/server/src/server/server-adapter/{index.ts,routes/index.ts}`
- `packages/deployer/src/server/index.ts:108-654`、`packages/deployer/src/bundler/index.ts`
- `packages/cli/src/{index.ts,commands/dev/dev.ts,commands/build/BuildBundler.ts}`
- `packages/core/src/mastra/index.ts:5182-5360`、`packages/core/src/workflows/scheduler/scheduler.ts`
- `packages/core/src/storage/base.ts`、`stores/libsql/src/storage/index.ts`
