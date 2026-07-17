# 多 Agent 协作工作流：可行性分析与实施方案

> 主题：用 Mastra 编排「claude code cli（cc）写码 → codex 复核 → cc 修改 → 循环 3 次 → openclaw 自动化测试」的多 agent 协作流程。
>
> 范围：基于 `mozi-mastra`（Mastra 框架）的文档与源码分析（忽略 `node_modules` 等依赖目录），评估当前是否可实现，并给出含代码骨架的详细实施方案。
>
> 结论先行：**完全可以实现，且无需对 Mastra 框架做任何二次开发。** 只需写应用层胶水代码，MVP 预估 ≈ 2 人天。

---

## 目录

1. [需求与执行决策](#1-需求与执行决策)
2. [可行性结论与依据](#2-可行性结论与依据)
3. [总体架构](#3-总体架构)
4. [前置准备](#4-前置准备)
5. [文件清单](#5-文件清单)
6. [代码骨架（逐文件）](#6-代码骨架逐文件)
7. [运行方式](#7-运行方式)
8. [关键设计决策与取舍](#8-关键设计决策与取舍)
9. [工作量评估](#9-工作量评估)
10. [风险与验证清单](#10-风险与验证清单)
11. [后续可增强项](#11-后续可增强项)
12. [关键参考文件](#12-关键参考文件)

---

## 1. 需求与执行决策

### 1.1 原始需求

1. 设定多 agent 协作工作流。
2. 流程举例：agent 1（claude code cli，简称 cc）写代码 → agent 2（codex）读取代码并给出复核意见 → cc 读取审核意见后修改代码 → codex 写二次复核建议 → cc 再次修改 → 如此循环 3 次 → 第三个 agent（openclaw）做自动化测试。

### 1.2 已确认的执行决策

| 维度 | 决策 |
|---|---|
| 本次产出 | 分析报告 + 详细实施方案（含代码骨架） |
| Agent 形态 | **混合**：cc 为外部 CLI；codex 为 Mastra 内置 Agent + LLM；openclaw 为外部 CLI |
| 代码隔离 | **同一工作目录、同一分支**，靠 `git commit` + `git diff` 区分每轮 |
| 人工介入 | **纯自动**，不要 human-in-the-loop 审批门 |

---

## 2. 可行性结论与依据

### 2.1 结论

**可实现，且无需对 Mastra 框架做任何二次开发。** 全部能力已由 `@mastra/core` 的工作流引擎 + 工具/沙箱系统原生提供，只需写应用层胶水代码。

### 2.2 四个关键能力的证据

#### 2.2.1 工作流引擎原生支持「循环 + 条件分支」

`packages/core/src/workflows/` 提供完整控制流原语（见 `docs/src/content/en/docs/workflows/control-flow.mdx:407-510`）：

| 原语 | 作用 | 对应需求 |
|---|---|---|
| `.then(step)` | 顺序串联 | cc → codex 串行 |
| `.dowhile(step, cond)` / `.dountil(...)` | 循环；条件函数带 `iterationCount` | 「循环 3 次」直接用 `iterationCount < 3` |
| `.branch([[cond, step]...])` | 条件分支（多条件可同时命中） | codex 通过则跳过剩余轮次 |
| `.foreach(step)` | 数组迭代 | 批量处理多个文件/任务 |
| `.map(fn)` | 输入重塑 | 把上一步输出转成 agent 的 `prompt` |

**能力边界（重要）**：

- `.dowhile` / `.dountil` 的循环体**只能是单个 step**（见 `packages/core/src/workflows/types.ts:532-557` 的 `StepFlowEntry` 联合类型）。
- `createStep` 的重载**只接受 `StepParams | Agent | Tool | Processor`，不接受 Workflow**（已核实 `packages/core/src/workflows/workflow.ts:207-364`）。所以「把 codex+cc 打包成子 workflow 再 `createStep(subWorkflow)`」不通。
- 引擎主循环是线性遍历 stepFlow 数组，没有 `goto`/跳转，但本流程不需要。
- 无 `break/continue` 关键字，但有 `bail(result)`（提前结束整个 workflow）与 `abort()`（取消）。

**应对**：把一轮「codex 复核 + cc 修改」放进**单个 `createStep` 的 `execute`** 内部（先调 codex，再按结论决定是否 spawn claude），外面用 `.dowhile` 循环。

#### 2.2.2 step 内部可执行任意外部 CLI（无沙箱限制）

workflow 的 step 是普通 async 函数，运行在宿主 Node.js 进程内，可 `import` 任何模块（`node:child_process`、`execa`、`fs`）。Mastra 自带两套 spawn shell 设施：

- `packages/core/src/workspace/tools/execute-command.ts` — 内置 `execute_command` 工具，支持前台/后台、流式输出、超时；
- `packages/core/src/loop/network/run-command-tool.ts` — 带命令白名单/黑名单的安全版，可直接作为模板；
- `packages/core/src/workspace/sandbox/local-sandbox.ts` — `LocalSandbox` 用 `execa` 在宿主机直接 spawn，可选 Linux bubblewrap / macOS seatbelt 隔离。

因此 `claude -p "..."`、`openclaw ...` 这类调用都是直接 spawn 即可。

#### 2.2.3 Agent 作为 workflow step 是一等公民

`createStep(agent)`（`packages/core/src/workflows/workflow.ts:338-364`、`createStepFromAgent` `:438-606`）把任意 `Agent` 包成 step，支持 `structuredOutput` 强制结构化输出（见 `docs/src/content/en/docs/workflows/agents-and-tools.mdx:80-114`）。也可在 step 的 `execute` 内用 `mastra.getAgent('xxx').generate(...)` 调用（`examples/agent/src/mastra/workflows/refund-workflow.ts:37-42` 的现成范例）。

#### 2.2.4 持久化、恢复、可观测都是原生特性

- `suspend` / `resume` + 快照持久化（LibSQL/Postgres/Redis/Upstash 可插拔）：长任务可挂起、跨进程恢复、支持 human-in-the-loop 审批门（`suspendSchema`/`resumeSchema`）。
- `mastra dev` / `mastra build` 起一个 Hono server 长期运行 workflow，崩溃后 `restartAllActiveWorkflowRuns()` 自动续跑。
- 完整的 tracing/observability（OTLP span），Studio UI 可视化。

---

## 3. 总体架构

```
目标仓库（同目录、同分支，靠 git commit 区分每轮）
        │
  ┌─────┴──────────────────────────────────────────────┐
  │  Mastra workflow: cc-codex-review-loop             │
  │                                                    │
  │  .then(ccWrite)            ← spawn claude 写初版代码，git commit
  │  .dowhile(reviewRevise,    ← 一轮循环体（单 step）：
  │     iterationCount<3 &&      1) codex(内置 Agent).generate 读 diff
  │     verdict!=='pass')         → 结构化 { verdict, comments }
  │                              2) 若未通过：spawn claude 按意见改，git commit
  │  .then(openclawTest)       ← spawn openclaw 跑自动化测试
  │  .commit()                                         │
  └────────────────────────────────────────────────────┘
```

三种 agent 形态（按「混合」决策）：

- **cc** = 外部 CLI（`execa` spawn `claude -p`）
- **codex** = Mastra 内置 `Agent` + LLM（`generate` + `structuredOutput`）
- **openclaw** = 外部 CLI（`execa` spawn）

---

## 4. 前置准备

| 项 | 说明 |
|---|---|
| Node | ≥ 22.13（Mastra `engines.node`） |
| 依赖 | `pnpm add @mastra/core @mastra/libsql zod execa`；模型 SDK（如 `@ai-sdk/openai` 或走 `__GATEWAY_OPENAI_MODEL__`） |
| 外部 CLI | `claude`、`openclaw` 已登录、在 `PATH` 中可执行；**先用 `claude -p "say hi"` / `openclaw --help` 实测非交互调用方式与退出码**（落地最大不确定点） |
| 目标仓库 | 一个独立 git 仓库路径（`REPO_DIR`），cc 直接在里面改；建议先 `git checkout -b agent-review` |

---

## 5. 文件清单

建议放在被改造仓库的 `src/mastra/` 下：

```
src/mastra/
├── mastra.config.ts            # （可选）模型/环境配置
├── tools/
│   └── cli.ts                  # cc / openclaw 的 execa 封装
├── agents/
│   └── codex-reviewer.ts       # 内置复核 Agent（配 workspace + structuredOutput）
├── workflows/
│   └── cc-codex-loop.ts        # 全部 step + 主 workflow
└── index.ts                    # Mastra 实例，注册 agent + workflow + storage
```

---

## 6. 代码骨架（逐文件）

### 6.1 `src/mastra/tools/cli.ts` — 外部 CLI 封装

> 参考 `packages/core/src/loop/network/run-command-tool.ts`（带白名单的安全版）与 `packages/core/src/workspace/tools/execute-command.ts`。

```typescript
import { execa, type Result } from 'execa';

const REPO_DIR = process.env.REPO_DIR!;            // 被改造仓库的绝对路径
const CC_TIMEOUT = Number(process.env.CC_TIMEOUT ?? 600_000); // cc 单次最长 10min

/** 通用：在某 cwd 下 spawn 一条命令，捕获 stdout/stderr/退出码 */
async function runCli(
  cmd: string,
  args: string[],
  opts: { cwd?: string; timeoutMs?: number; env?: Record<string, string> } = {},
) {
  let result: Result;
  try {
    result = await execa(cmd, args, {
      cwd: opts.cwd ?? REPO_DIR,
      timeout: opts.timeoutMs ?? CC_TIMEOUT,
      env: { ...process.env, ...opts.env },
      reject: false,                                // 非零退出码不抛，交给业务判断
      buffer: true,
    });
  } catch (err) {
    // 超时 / spawn 失败
    throw new Error(`CLI "${cmd}" failed to run: ${(err as Error).message}`);
  }
  return {
    exitCode: result.exitCode ?? -1,
    stdout: result.stdout,
    stderr: result.stderr,
    ok: result.exitCode === 0,
  };
}

/** 调 claude code cli：非交互模式，prompt 走 -p */
export async function runClaudeCode(prompt: string, cwd = REPO_DIR) {
  // ⚠️ 实测 claude 的非交互参数；常见为 `claude -p "<prompt>"`，按你的版本调整
  return runCli('claude', ['-p', prompt], { cwd });
}

/** 调 openclaw 跑测试 */
export async function runOpenclaw(testArgs: string[] = [], cwd = REPO_DIR) {
  // ⚠️ 若 openclaw 不可用，换成 ['npx','vitest','run'] 即可，机制相同
  return runCli('openclaw', testArgs, { cwd });
}

/** git helper：每轮提交，返回 commit sha + diff */
export async function gitCommitAll(message: string, cwd = REPO_DIR) {
  await runCli('git', ['add', '-A'], { cwd });
  await runCli('git', ['commit', '-m', message, '--allow-empty'], { cwd });
  const sha = (await runCli('git', ['rev-parse', 'HEAD'], { cwd })).stdout.trim();
  const diff = (await runCli('git', ['diff', 'HEAD~1', 'HEAD'], { cwd })).stdout;
  const fullDiff = (await runCli('git', ['diff', 'main...HEAD'], { cwd })).stdout; // 相对基线累计 diff
  return { sha, diff, fullDiff };
}
```

### 6.2 `src/mastra/agents/codex-reviewer.ts` — 内置复核 Agent

> 用内置 Agent 做「读 diff + 给结构化复核意见」。`structuredOutput` schema 在 step 里给出。Agent 挂 `workspace` 后可拿到 `execute_command` 工具去 `git show`/读文件做更细核查（可选）。

```typescript
import { Agent } from '@mastra/core/agent';
import { Workspace, LocalFilesystem, LocalSandbox } from '@mastra/core/workspace';

const REPO_DIR = process.env.REPO_DIR!;

const workspace = new Workspace({
  filesystem: new LocalFilesystem({ basePath: REPO_DIR }),
  sandbox: new LocalSandbox({ workingDirectory: REPO_DIR }), // 让 codex 能 git show / 读源码
});

export const codexReviewer = new Agent({
  id: 'codex-reviewer',
  name: 'codex-reviewer',
  model: '__GATEWAY_OPENAI_MODEL__',          // 或你的 model provider 配置
  instructions: `你是一名严格的代码审查员（角色名 codex）。
你只会收到一个 git diff。请：
1. 阅读完整 diff，必要时用 execute_command 运行 git show / cat 查看上下文。
2. 给出结构化审查结论：verdict=pass 表示可合并，changes-requested 表示需要修改。
3. comments 列出每条具体、可执行的意见（文件:行 + 问题 + 建议）。
不要自己改代码，只给意见。`,
  workspace,
});
```

### 6.3 `src/mastra/workflows/cc-codex-loop.ts` — 步骤 + 主流程

> 关键设计：**循环体是单个 step**（因为 `createStep` 不接收 Workflow）。其 `execute` 内部先调 codex，再按结论决定是否 spawn claude。step 输出 `{ sha, diff, verdict, comments }`，`.dowhile` 条件读 `inputData.verdict` 做提前退出。

```typescript
import { createStep, createWorkflow } from '@mastra/core/workflows';
import { z } from 'zod';

import { codexReviewer } from '../agents/codex-reviewer.js';
import { runClaudeCode, runOpenclaw, gitCommitAll } from '../tools/cli.js';

// ---- 共享 schema ----
const reviewSchema = z.object({
  verdict: z.enum(['pass', 'changes-requested']),
  summary: z.string(),
  comments: z.array(
    z.object({ file: z.string(), issue: z.string(), suggestion: z.string() }),
  ),
});

const roundOutputSchema = z.object({
  sha: z.string(),
  diff: z.string(),
  verdict: z.enum(['pass', 'changes-requested']),
  comments: z.array(z.object({ file: z.string(), issue: z.string(), suggestion: z.string() })),
});

// ---- step 1：cc 写初版 ----
const ccWriteStep = createStep({
  id: 'cc-write',
  inputSchema: z.object({ task: z.string().describe('本次编码任务的描述') }),
  outputSchema: roundOutputSchema,
  execute: async ({ inputData }) => {
    const r = await runClaudeCode(
      `请在当前仓库完成以下任务，直接修改文件：\n${inputData.task}`,
    );
    if (!r.ok) throw new Error(`cc 写码失败 (exit ${r.exitCode}): ${r.stderr}`);

    const { sha, diff, fullDiff } = await gitCommitAll('cc: initial implementation');
    // 初版不附带 verdict，设为 changes-requested 让循环体至少跑一次复核
    return { sha, diff: fullDiff, verdict: 'changes-requested' as const, comments: [] };
  },
});

// ---- step 2：循环体 = codex 复核 + (按需) cc 修改 ----
const reviewReviseStep = createStep({
  id: 'review-and-revise',
  inputSchema: roundOutputSchema,
  outputSchema: roundOutputSchema,
  execute: async ({ inputData, mastra }) => {
    // (a) codex 复核当前累计 diff
    const codex = mastra!.getAgent('codex-reviewer');
    const { object } = await codex.generate<z.infer<typeof reviewSchema>>(
      `请审查以下 diff：\n\n${inputData.diff}`,
      { structuredOutput: { schema: reviewSchema } },
    );
    const review = object!;

    // (b) 通过 → 直接返回，循环条件会退出
    if (review.verdict === 'pass') {
      return { ...inputData, verdict: 'pass', comments: review.comments };
    }

    // (c) 未通过 → cc 按意见修改
    const commentsBlock = review.comments
      .map((c, i) => `${i + 1}. [${c.file}] ${c.issue}\n   建议: ${c.suggestion}`)
      .join('\n');
    const r = await runClaudeCode(
      `代码审查员给出了以下修改意见，请据此修改代码：\n${commentsBlock}\n\n注意：只改这些点，不要大重构。`,
    );
    if (!r.ok) throw new Error(`cc 修改失败 (exit ${r.exitCode}): ${r.stderr}`);

    const { sha, diff, fullDiff } = await gitCommitAll(`cc: revise per codex round`);
    return { sha, diff: fullDiff, verdict: 'changes-requested', comments: review.comments };
  },
});

// ---- step 3：openclaw 自动化测试 ----
const openclawTestStep = createStep({
  id: 'openclaw-test',
  inputSchema: roundOutputSchema,
  outputSchema: z.object({
    finalSha: z.string(),
    testExitCode: z.number(),
    testOutput: z.string(),
    passed: z.boolean(),
  }),
  execute: async ({ inputData }) => {
    const r = await runOpenclaw([]); // 参数按你的 openclaw 调整
    return {
      finalSha: inputData.sha,
      testExitCode: r.exitCode,
      testOutput: r.stdout + (r.stderr ? `\n[stderr]\n${r.stderr}` : ''),
      passed: r.ok,
    };
  },
});

// ---- 主 workflow ----
export const ccCodexLoop = createWorkflow({
  id: 'cc-codex-review-loop',
  description: 'cc 写码 → codex 复核 → cc 修改，最多循环 3 次，最后 openclaw 测试',
  inputSchema: z.object({ task: z.string() }),
  outputSchema: z.object({
    finalSha: z.string(),
    testExitCode: z.number(),
    testOutput: z.string(),
    passed: z.boolean(),
  }),
  retryConfig: { attempts: 1, delay: 0 }, // 外部 CLI 失败策略自己控，这里不整体重试
})
  .then(ccWriteStep)
  .dowhile(
    reviewReviseStep,
    // iterationCount 从 1 起；verdict==='pass' 时提前退出，否则最多 3 轮
    async ({ inputData, iterationCount }) =>
      inputData.verdict !== 'pass' && iterationCount < 3,
  )
  .then(openclawTestStep)
  .commit();
```

### 6.4 `src/mastra/index.ts` — 注册

```typescript
import { Mastra } from '@mastra/core';
import { LibSQLStore } from '@mastra/libsql';
import { codexReviewer } from './agents/codex-reviewer.js';
import { ccCodexLoop } from './workflows/cc-codex-loop.js';

export const mastra = new Mastra({
  agents: { codexReviewer },
  workflows: { ccCodexLoop },
  storage: new LibSQLStore({ url: 'file:./.mastra/mastra.db' }), // 持久化 run 状态/trace
  // server: { port: 4111 }, // mastra dev 默认 4115
});
```

---

## 7. 运行方式

```bash
# 1) 在被改造仓库里装依赖、build（如上）
# 2) 配环境
export REPO_DIR=/path/to/target-repo          # cc/codex/openclaw 的工作目录
export ANTHROPIC_API_KEY=...                   # 若 codex 内置 Agent 用 Claude
# 3) 起服务（带 Studio UI，默认 http://localhost:4115）
pnpm mastra dev
```

触发执行的两种方式：

**A. Studio UI**：在 Workflows 面板选 `cc-codex-review-loop`，输入 `{ "task": "给 src/api.ts 加 /health 接口" }` → Run。

**B. 代码 / 脚本**：

```typescript
import { mastra } from './mastra/index.js';
const wf = mastra.getWorkflow('ccCodexLoop');
const run = await wf.createRun();
const { result } = await run.start({ inputData: { task: '给 src/api.ts 加 /health 接口' } });
console.log(result); // { finalSha, testExitCode, testOutput, passed }
```

---

## 8. 关键设计决策与取舍

| 决策 | 选择 | 理由 |
|---|---|---|
| 循环体形态 | 单 `createStep`，内部串 codex+cc | `createStep` 不接收 Workflow；这样 100% 可用。代价：Studio 里这一轮显示为单个 step（可加 `writer.write(...)` 把 codex/cc 子过程流式打出来提升可见性） |
| 循环终止 | `iterationCount<3 && verdict!=='pass'` | 既满足「最多 3 轮」，又能在 codex 一次通过时提前结束，省 token/时间 |
| diff 口径 | 每轮 `git commit` + 取 `git diff main...HEAD` | 同目录同分支下唯一可靠的「当前累计改动」来源；cc 不依赖自身记忆，每轮把 diff+意见显式喂进 prompt |
| codex 形态 | 内置 Agent + `structuredOutput` | 强制 `{ verdict, comments }` 结构化，循环条件能判；挂 workspace 让它能 `git show` 看上下文 |
| codex 复核对象 | 累计 diff（非单轮增量） | 评审「最终代码质量」，而非「这轮改得对不对」——更接近真实 review |
| 失败处理 | `execa` `reject:false` + 业务抛错 | 外部 CLI 非零退出码语义各异，由 step 显式判断 `ok` 后 `throw`，触发 step 级 `retries`（可加） |
| 持久化 | LibSQL | 跑得久、可断点续跑、Studio 可视化 trace |

---

## 9. 工作量评估

**框架二次开发：0。** Mastra 不需要改任何源码。

**应用层胶水代码**：

| 工作项 | 估算 |
|---|---|
| cc / openclaw 两个 CLI 的 spawn step（含超时、退出码、stdout 截断） | 0.5 人天 |
| codex 内置 Agent（instructions + `structuredOutput` schema + 读 diff 工具） | 0.5 人天 |
| 主 workflow：`.then(cc) → .then(codex) → .dowhile(cc-revise, 轮次<3 且未通过) → .then(openclaw)` | 0.5 人天 |
| git 每轮 commit + diff/SHA 在 step 间流转（`stateSchema` / `getStepResult`） | 0.3 人天 |
| LibSQL 持久化 + `mastra dev` 跑通 + trace 验证 | 0.3 人天 |
| **MVP 合计** | **≈ 2 人天** |

加分项（HITL 审批门、Studio 细粒度可视化、MCP 化、测试报告结构化回传）：+1～2 人天。

---

## 10. 风险与验证清单

落地时逐项过：

1. **`claude -p` 真实参数**：不同版本非交互调用可能是 `claude -p`、`claude --print`、或需 `--output-format json`。先在 shell 里测通再写进 `runClaudeCode`。
2. **claude 会话隔离**：每次 spawn 是全新会话，不会自动记得上一轮——务必把「上一轮 codex 意见 + 当前 diff」塞进 prompt（骨架已这么做）。
3. **claude 改的是否是 `REPO_DIR`**：`execa` 的 `cwd` 必须指向目标仓库，否则 cc 在错误目录改码。`runClaudeCode` 已透传 `cwd`。
4. **`openclaw` 可用性**：若该 CLI 不存在，直接把 `runOpenclaw` 换成 `runCli('npx', ['vitest','run'])`（官方 `docs/src/content/en/guides/guide/dev-assistant.mdx` 有等价范例）。
5. **并发/锁**：`.then`/`.dowhile` 天然串行，cc 与 codex 不会同时写盘。但若之后引入 `.parallel`，要对 git 操作加锁。
6. **超时与长任务**：cc 单次可能跑几分钟，`CC_TIMEOUT` 调够；极长任务可改用 `background:true` + `get_process_output` 轮询（见 `execute-command.ts` 的后台模式）。
7. **structuredOutput 模型能力**：codex 用的模型须支持 JSON schema 结构化输出；`__GATEWAY_OPENAI_MODEL__` 或 `gpt-4o` 等都支持。
8. **git 初始状态**：运行前确保 `REPO_DIR` 干净、有 `main` 基线分支，`git diff main...HEAD` 才有意义。

**主要不确定点全部集中在外部 CLI（claude/openclaw）的可脚本化调用细节，不在 Mastra 本身。**

---

## 11. 后续可增强项（非 MVP）

- 把 codex/cc 拆成独立 step 并用 `writer.write` 流式上报 → Studio 里每轮可见两个子阶段。
- 加 HITL 审批门：在 codex 复核后 `await suspend({ review })`，等人 `resume({ decision })`（当前选了纯自动，先不做）。
- 接 MCP：claude/codex 支持 MCP server 模式时，用 `@mastra/mcp` 的 stdio client 替代 execa，长驻复用、双向通信。
- 测试报告结构化（解析 openclaw/vitest 的 JSON 输出）回写 `outputSchema`。
- 多任务用 `.foreach` 并发跑（每个任务一个 worktree，避免同分支冲突）。

---

## 12. 关键参考文件

均位于 `mozi-mastra` 仓库，已核实：

- **控制流与循环**：`docs/src/content/en/docs/workflows/control-flow.mdx:407-510`；`packages/core/src/workflows/workflow.ts`（`.dowhile`/`.dountil`/`createStep` 重载 `:207-364` / `createStepFromAgent` `:438-606`）。
- **Agent 在 step 中调用**：`docs/src/content/en/docs/workflows/agents-and-tools.mdx`；范例 `examples/agent/src/mastra/workflows/refund-workflow.ts:37-42`（`mastra.getAgent().generate()`）。
- **外部命令执行**：`packages/core/src/workspace/tools/execute-command.ts`；`packages/core/src/loop/network/run-command-tool.ts`（带白名单的安全版模板）。
- **Workspace / Sandbox**：`docs/src/content/en/docs/workspace/sandbox.mdx`；`packages/core/src/workspace/sandbox/local-sandbox.ts`。
- **端到端范例**：`docs/src/content/en/guides/guide/dev-assistant.mdx`（agent 改码 → 跑测试 → 迭代，最贴近本场景）。
