# 产品需求文档（PRD）—— 当前实际实现视角

## 分析快照

- 分支：`docs/multi-agent-collab-analysis` / HEAD：`51086d3a17` / 工作区：clean / 子模块：无
- 分析范围：`mozi-mastra`（Mastra 框架源码实现）
- 未覆盖：`node_modules`/`dist` 等产物；动态运行验证
- 坐标约定：本文「已实现」= 有源码并被运行时调用；「文档声称」= README/docs 声明；「仅示例」= 只在模板/示例里

## 证据分类

- Evidence：源码直接证明
- Inference：多证据推导
- Unknown：证据不足/冲突

## 核心结论

[Evidence] 当前代码实现的产品是：**一个面向 TypeScript 的 AI agent 应用框架（Mastra）+ 配套本地开发 Studio（mastra dev）+ CLI 脚手架（create-mastra / mastra）+ 多云部署能力 + 一个旗舰终端 coding agent（mastracode）**。它不是 SaaS 应用，不提供终端用户账户系统。
证据：`README.md:11-13`、`packages/core/src/mastra/index.ts:637-650`、`packages/cli/src/index.ts`、`mastracode/tui/README.md`。

---

## 1. 项目定位

[Evidence] "Mastra is a framework for building AI-powered applications and agents with a modern TypeScript stack."（`README.md:13`）。定位为**框架/库 + 可选 server + CLI**，让开发者从原型到生产构建可靠 AI 产品。

## 2. 目标用户

[Inference] 目标用户是**后端/全栈 TypeScript 开发者**与**AI 应用构建团队**。依据：(a) API 以代码定义（`new Agent({})`、`createWorkflow`）；(b) Studio 是开发者调试工具而非终端用户产品；(c) `mastra auth login` 是**开发者**登录 Mastra Cloud（`packages/cli/src/commands/auth/credentials.ts:11-12`），非终端用户。

## 3. 解决的问题 / 适用场景

- 用统一接口接入大量 LLM provider（model routing）。
- 构建 autonomous agent（工具调用、reasoning loop、记忆）。
- 用图式 workflow 编排多步流程，支持 suspend/resume（HITL）。
- 给 agent 注入上下文（对话历史、RAG、observational/working memory）。
- 可观测（trace/metric/log/eval）与评测（scorer/dataset/experiment）。
- 一键部署到 Cloud / Vercel / Netlify / Cloudflare。

## 4. 产品边界

- **是框架，不是 SaaS**：无终端用户注册/登录/账户系统。
- **认证是 provider 接口**：JWT/SSO/Credentials/RBAC/FGA，需用户自配（RBAC/FGA/AgentBuilder/Editor 为 EE，需 license）。

## 5. 功能实现状态矩阵（核心）

| 功能 | 文档声明 | 源码状态 | 运行时入口 | 测试证据 | 最终判断 |
|---|---|---|---|---|---|
| Model routing（README "40+ providers"） | 40+ providers | **200+ providers**（`provider-registry.json` ~210 条） | `@mastra/core/llm`，`router.ts` | `router.e2e.test.ts` | 已完整实现（文档数字过期） |
| Agents（autonomous + tools + loop） | 是 | `Agent` 类 + `MastraLLMVNext` loop | `@mastra/core/agent` | 306 个 `__tests__` | 已完整实现 |
| Workflows（.then/.branch/.parallel） | 是 | `workflow.ts:1690/2006/2069/2289` | `@mastra/core/workflows` | `control-flow` 测试 | 已完整实现 |
| Human-in-the-loop（suspend/resume） | 是 | step `suspendSchema`/`resumeSchema` + tool approval | workflow/agent | `human-in-the-loop.mdx`、tool-approval 测试 | 已完整实现 |
| 对话历史 | 是 | `packages/memory/src/index.ts:360-820` | `@mastra/memory` | memory 测试 | 已完整实现 |
| RAG | 是 | `packages/rag/src/`（document/rerank/graph-rag/tools） | `@mastra/rag` | rag 测试 | 已完整实现 |
| Observational Memory | 是 | **90+ 文件**子系统 | `packages/memory/src/processors/observational-memory/` | OM 测试 | 已完整实现（重型） |
| Working Memory | 是 | `tools/working-memory.ts` | `@mastra/memory` | 测试 | 已完整实现 |
| Integrations: React/Next/Node | 是 | `@mastra/react`、`@mastra/client-js`、server adapters | client-sdks/server-adapters | 测试 | 已完整实现 |
| Integrations: AI SDK UI | 是 | `@mastra/ai-sdk`（"compatible with AI SDK UI parts"） | `client-sdks/ai-sdk` | — | 已实现 |
| Integrations: CopilotKit | 是（README:31） | **本仓库无源码**，仅模板 README 提及 | — | — | **仅文档/示例**（框架层无适配器） |
| MCP servers（author + consume） | 是 | `MCPServer`、`MCPClient`（stdio/SSE/StreamableHTTP） | `@mastra/mcp` | mcp 测试 | 已完整实现 |
| Evals（scorers） | 是 | 25+ scorers（LLM-judge + code-based） | `@mastra/evals` + `@mastra/core/evals` | evals 测试 | 已完整实现 |
| Live Evals（runtime hook） | 是 | `agent.ts:6081` `runScorer(...)` | agent generate | `evals/hooks.ts` | 已完整实现（真实接入 runtime） |
| Observability（traces/metrics/logs） | 是 | core 提供 context/types；**`@mastra/observability` 外部包** | `core/observability` + 外部 | exporter 包测试 | 已完整实现（核心 exporter 在外部包） |
| Studio（local UI） | 是 | playground + playground-ui，20+ 页面 | `mastra dev` | MSW + E2E | 已完整实现 |
| create-mastra 脚手架 | 是 | 生成可运行项目 | `packages/create-mastra` | e2e/create-mastra | 已完整实现 |
| Agent Builder（no-code UI） | 是（EE） | `@mastra/agent-builder` + `@mastra/editor` | Studio agent-builder | 测试 | 已完整实现（**EE，需 license**） |
| RBAC / FGA | 是（EE） | `core/auth/ee/` | server auth | ee 测试 | 已完整实现（**EE**） |
| 部署（build/start/deploy） | 是 | `mastra build/start/deploy` + 4 deployer | CLI | e2e/deployers | 已完整实现 |
| Durable workflow（Inngest/Temporal） | 是（docs） | `workflows/inngest`、`workflows/temporal` | `init(...)` 工厂 | 测试 | 已完整实现 |
| Voice（STT/TTS） | 是 | 17 个 voice provider | `core/voice` | voice 测试 | 已完整实现 |
| Browser agent | 是 | `MastraBrowser`（agent-browser/browser-viewer/stagehand/firecrawl） | `core/browser` | 测试 | 已完整实现 |
| Channels（Slack 等） | 是 | `core/channels` + `channels/slack` | `core/channels` | 测试 | 已完整实现 |
| 终端用户登录/注册/账户 | （无声明） | **不存在** SaaS 账户系统 | — | — | **未实现**（非目标） |

## 6. 已废弃 / 未进入运行路径

- `agent.network(...)`：`packages/core/src/agent/agent.ts:7094` 仍存在但 docs 标注 "Deprecated — Use supervisor agents"（`docs/.../agents/networks.mdx:12-18`）。
- `MastraStorage` / `harnesses`：已 `@deprecated` 别名（`storage/base.ts:598-603`、`mastra/index.ts:300`）。
- [Unknown] 是否有仅类型定义而无实现的功能：抽样未见，但 core 体量大，未穷尽。

## 7. 非目标

- 不是 SaaS，不提供托管终端用户账户/计费前端。
- 不内置特定 LLM provider（靠 AI SDK + provider registry）。

## 8. 当前限制

- 测试 CI 仅 Linux 单平台（无 macOS/Windows、Node 多版本矩阵）。
- 覆盖率声明但 CI 不收集（见 `测试与CI.md`）。
- `@mastra/observability`、CopilotKit 适配器源码不在本仓库。
- 部分测试 `.skip`（166 处，多为缺 API key 的远端集成）。

## 9. 数据和隐私边界

- [Evidence] 框架本身不收集终端用户数据；posthog 遥测为**开发者侧产品分析**（可关）。Mastra Cloud 部署/observability 需开发者授权（`mastra auth login`）。
- 凭据存 `~/.mastra/credentials.json`（`packages/cli/src/commands/auth/credentials.ts`）。

## 已确认事实

- README 绝大部分声明真实；唯一明显过期是 "40+ providers"（实际 200+）。
- Observational Memory、Live Evals 都是真实重型实现，非概念。
- 模板源在仓库 `templates/`，但经 mastra.ai API + GitHub 间接分发。

## 合理推断

- [Inference] CopilotKit 集成为营销/模板级，框架层无适配器（README:31 vs 无源码）。
- [Inference] `@mastra/observability` 为独立 npm 包（外部化），monorepo 仅提供 context/types。

## Unknown 与待验证事项

- [Unknown] `provider-registry.json` 中 200+ providers 是否每个都有可工作的 AI SDK 适配（部分可能仅 models.dev 元数据）。
- [Unknown] 远端 workspace sandbox 各 provider 实际可用性。

## 批判性评估

- README "40+ providers" 与源码 200+ 严重不符——文档漂移（`README.md:21` vs `provider-registry.json`）。
- README "CopilotKit" 暗示框架级集成，实际仅模板示例——易误导（`README.md:31`）。
- EE 功能（AgentBuilder/Editor/RBAC/FGA）在开源仓库内 source-available，生产需 license——边界清晰（README "Licensing"）。

## 建设性改善建议

- [Recommendation] 更新 README provider 数量与 CopilotKit 措辞，避免文档漂移。优先级：中。难度：低。依据：上述冲突。
- [Recommendation] 明确标注 `@mastra/observability` 为外部包（docs 已隐含，但 PRD/README 可更清晰）。优先级：低。

## 主要证据索引

- `README.md`、`docs/src/content/en/docs/*/overview.mdx`
- `packages/core/src/llm/model/provider-registry.json`、`packages/core/src/agent/agent.ts:6081`
- `packages/memory/src/processors/observational-memory/`、`packages/rag/src/`
- `packages/mcp/src/server/server.ts`、`packages/evals/src/scorers/`
- `packages/cli/src/commands/{create,init,dev,deploy}`、`packages/create-mastra/src/index.ts`
