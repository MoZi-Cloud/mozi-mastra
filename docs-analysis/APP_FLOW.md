# 应用流程（APP_FLOW）—— 开发者视角

## 分析快照

- 分支：`docs/multi-agent-collab-analysis` / HEAD：`51086d3a17` / 工作区：clean / 子模块：无
- 分析范围：`mozi-mastra`（Mastra 框架 + CLI + Studio + mastracode）
- 未覆盖：动态运行验证（仅源码/命令追踪）

## 证据分类

- Evidence：CLI 命令、源码入口直接证明
- Inference：多证据推导
- Unknown：见文末

## 核心结论

[Evidence] 本项目是**框架**，其"应用流程"的主体是**开发者**从脚手架到部署的工作流，而非终端用户使用 SaaS 的流程。**不存在终端用户登录/注册/账户流程**。
证据：`packages/cli/src/index.ts`、`packages/cli/src/commands/auth/credentials.ts:11-12`、`packages/core/src/auth/ee/`。

---

## 1. 安装 / 脚手架

**前置条件**：Node ≥ 22.13、pnpm ≥ 11。

```
npm create mastra@latest
→ packages/create-mastra/src/index.ts:1-117（thin wrapper）
→ packages/cli/src/commands/create/create.ts:21（决定 默认模式 vs --template 模式）
```

- **默认模式**（`create.ts:51-142` → `init.ts:27-262`）：
  - 创建 `src/mastra/{agents,tools,workflows,scorers}/`、写 `index.ts` + 示例代码、写 `.env`（API key 占位）。
  - 自动装依赖：`@mastra/libsql`、`@mastra/duckdb`、`@mastra/memory`、`@mastra/loggers`、`@mastra/observability`、`@mastra/evals`（`init.ts:97-127`）。
  - 可选 `gitInit`、可选 provision Mastra Cloud Observability project。
- **模板模式**（`--template`，`create.ts:264-436`）：fetch `https://mastra.ai/api/templates.json`（`template-utils.ts:14`）→ `cloneTemplate()`（`degit` 优先，`git clone` 兜底）。模板源在仓库 `templates/`（19 个），由 bot 同步到独立 GitHub repo。

> 数据变化：磁盘生成一个可运行项目（`package.json` dev 脚本 = `mastra dev`）。

## 2. 本地开发（mastra dev）

**前置条件**：已生成项目，配好 `.env`（LLM API key）。

```
npm run dev → mastra dev
→ packages/cli/src/commands/dev/dev.ts:415-640
  - findMastraEntryFile() 定位 src/mastra/index.ts
  - DevBundler（rollup watch）bundle 到 .mastra/output/index.mjs
  - 文件系统路由 prepareFsAgentsEntry()：agents/*.ts 自动注册
  - execa spawn Node 子进程跑 .mastra/output/index.mjs
  - 子进程 IPC 报告 server-ready（dev.ts:214-246）
  - 启动后 POST /__restart-active-workflow-runs 续跑崩溃前 workflow（dev.ts:82-100,220）
  - 文件变化 → rebundle → checkAndRestart 热重启
```

[Evidence] `.mastra/output/index.mjs` 是 deployer 生成的自包含 Hono server（`BuildBundler.getEntry()` 模板，`packages/cli/src/commands/build/BuildBundler.ts:77-96`）：
- `createNodeServer(mastra, { tools, studio })`（`packages/deployer/src/server/index.ts:534-588`）→ 端口 `PORT || 4111`（4111–4131 探测）。
- 注册 `/api/*`（`MastraServer.registerRoutes`，32 域）。
- `options.studio === true` 时挂 Studio 静态资源 + SPA fallback（`index.ts:361-525`）。

> 数据变化：storage.init()（如 LibSQL 建表）、workflow scheduler/worker 启动。

## 3. 进入 Studio（本地 UI）

**用户操作**：浏览器打开 `http://localhost:4111`。

**系统响应**：Studio SPA（`packages/playground`，React Router 7）加载 → 通过 `@mastra/client-js` 调 `/api/*`。

[Evidence] Studio 页面（每条对应 `packages/playground/src/pages/*/index.tsx` 真实路由）：

| 用户场景 | 页面 | 调用 API |
|---|---|---|
| 测试 agent 聊天 | Agent Playground | `POST /api/agents/:id/generate`（stream） |
| 评测 agent | Agent Evaluate | scorers/experiments API |
| 看 agent run span | Agent Traces | `/api/observability/traces` |
| 跑 workflow | Workflows（图视图 xyflow） | `/api/workflows/:id/runs`（SSE 进度） |
| 单测 tool | Tools | `/api/tools/:id/execute` |
| 看 MCP servers/tools | MCP | `/api/...` |
| 看记忆/观察记忆 flame graph | Memory panel | `/api/memory/...` |
| 看 logs/metrics | Observability | `/api/logs`、`/api/metrics` |
| 数据集/实验 | Datasets/Experiments | `/api/datasets`、`/api/experiments` |
| 编辑 stored scorer/prompt block | CMS | `/api/scorers`、`/api/prompt-blocks` |
| 零代码建 agent（EE） | Agent Builder | `/api/.../agent-builder` |

## 4. 登录 / 认证（关键澄清）

[Evidence] **当前源码未发现面向终端用户的注册/登录/账户流程。** 这是框架，不是 SaaS。

具体三种"auth"语义：

1. **`mastra auth login`（开发者登录 Mastra Cloud）**：OAuth 开浏览器到 mastra.ai → 回调本地临时 HTTP server → token 存 `~/.mastra/credentials.json`（`credentials.ts:11-12,78-100`）。用途：部署/observability，**与应用终端用户无关**。
2. **Studio login/signup 页面**（`packages/playground/src/pages/{login,signup}/`）：**仅在配置了 `studio.auth` 时启用**。Auth provider 是 pluggable（用户自配 `MastraJwtAuth` / SSO / Credentials），**无内置用户表**。
3. **EE 认证**（`packages/core/src/auth/ee/`）：RBAC/FGA/SSO/credentials sign-up/in 接口 + license 校验。route 如 `POST /auth/credentials/sign-up`（`packages/server/src/server/handlers/auth.ts:698-755`），但仅在用户注册对应 provider 时工作，**不开箱即用创建账号**。

## 5. 部署

**前置条件**：项目可本地 dev 跑通。

| 路径 | 命令 | 产物/行为 | Evidence |
|---|---|---|---|
| 自托管 | `mastra build` → `mastra start` | `.mastra/output/index.mjs`（自包含 Hono）拷到任意 Node 环境 | `build.ts:25`、`start.ts:33-37` |
| Mastra Cloud | `mastra deploy` | zip `.mastra/output` + `.env` POST 到 cloud，拿回 `<slug>.{studio,server}.mastra.cloud` | `commands/deploy/index.ts` |
| 仅 Studio | `mastra studio deploy` | 部署 Studio 前端 | `commands/studio` |
| 仅 Server | `mastra server deploy` | 部署到 Mastra Server PaaS | `cli/src/index.ts:368-438` |
| 平台 deployer | 内置 cloudflare/netlify/vercel | 各平台适配 | `deployers/*` |

## 6. 升级 / migration / 数据恢复

- **migration**：`mastra migrate`（`cli/src/index.ts:319-327`），由各 store `init()` 建表。
- **崩溃恢复**：`Mastra.restartAllActiveWorkflowRuns()`（`core/src/mastra/index.ts:3326-3347`）+ 可选 `recoverAllDurableAgents()`。dev 时 server-ready 自动触发。
- **升级**：通过 changesets 发版；用户侧 `npm update @mastra/core`。

## 7. 异常分支（抽样）

- cc/外部 CLI 非零退出 → step `execute` 抛错 → step 级 `retries`（默认 0）或 workflow `retryConfig`。
- workflow 长任务 → `suspend` 持久化 snapshot → 跨进程 `resume`。
- storage 后端不可用 → `init()` 抛错（如 DuckDB 文件锁，`deployer/server/index.ts` 注释）。

## 用户流程 ↔ 源码调用链对应

| 用户步骤 | 源码入口 |
|---|---|
| `npm create mastra` | `packages/create-mastra/src/index.ts` → `cli create.ts` → `init.ts` |
| `npm run dev` | `cli dev.ts:415` → deployer `createNodeServer` |
| 打开 Studio | `packages/playground/src/App.tsx` → `@mastra/client-js` |
| 部署 | `cli deploy/index.ts` |

## 已确认事实

- 完整的开发者工作流：create → dev → Studio 调试 → build/deploy。
- 无终端用户 SaaS 账户流程。

## 合理推断

- [Inference] Studio 既服务本地 dev 也服务 Cloud Studio（playground-ui "Target Environments: Local/Cloud Studio"）。

## Unknown 与待验证事项

- [Unknown] `mastra deploy` 实际网络交互细节（未运行动态验证）。
- [Unknown] 各远端 sandbox provider 的真实可用性。

## 批判性评估

- `mastra auth login` 文档语义易误解为"终端用户登录"，实为开发者 Cloud 登录——PRD/文档应区分。

## 建设性改善建议

- [Recommendation] 在 docs 显式区分"开发者 auth（Cloud）"与"应用终端用户 auth（provider 接口）"。优先级：中。难度：低。依据：上述语义混淆。

## 主要证据索引

- `packages/create-mastra/src/index.ts`、`packages/cli/src/commands/{create,init,dev,deploy}/**`
- `packages/deployer/src/server/index.ts:534-588`
- `packages/playground/src/App.tsx`、`packages/playground/src/pages/`
- `packages/cli/src/commands/auth/credentials.ts`、`packages/core/src/auth/ee/`
