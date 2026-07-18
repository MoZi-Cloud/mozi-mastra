# 测试与 CI

## 分析快照

- 分支：`docs/multi-agent-collab-analysis` / HEAD：`51086d3a17` / 工作区：clean / 子模块：无
- 分析范围：测试框架/分布/类型、`.github/workflows/*`、changesets 发布
- 未覆盖：未实际运行测试/构建（仅静态阅读配置）

## 证据分类

- Evidence：测试文件/CI 配置/package.json 脚本直接证明
- Inference：多证据推导
- Unknown：见文末

## 核心结论

[Evidence] 测试用 **Vitest 4.1.10**（catalog 统一），colocated（`*.test.ts` + `__tests__/`）。**严格四层**：(1) 测试文件存在；(2) 测试命令被配置；(3) 测试被 CI 执行；(4) 测试被跳过。CI 为 GitHub Actions，单一 Linux runner（`starsling-ubuntu-24.04`）、Node 24.18.0 钉死。**覆盖率仅声明，CI 从未收集**。`turbo.json` 无 `test` 任务——CI 绕过 turbo 直接调 vitest。
证据：`pnpm-workspace.yaml:43`、`turbo.json:7-38`、`.github/workflows/*`。

---

## 1. 测试框架

[Evidence]
- Vitest 4.1.10 + `@vitest/coverage-v8` 4.1.10 + `@vitest/ui` 4.1.10（catalog 统一，`pnpm-workspace.yaml:35-45`）。
- 特例：`@ai-sdk/provider-utils@3.0.25` 经 packageExtensions 钉 vitest 4.1.8（注释：避免第二个 SnapshotClient，`pnpm-workspace.yaml:53-61`）。
- 配置分布：**无根 `vitest.config.ts`、无 `vitest.workspace.ts`**；~173 个 `vitest.config.ts` 分布在各包；唯一根级聚合配置 `vitest.config.observability.ts`（projects: `observability/*`，由 `scripts/test-observability.cjs` 调用）。
- 多 project 模式（`packages/core/vitest.config.ts:17-62`、`packages/mcp`）：`unit:*`（`*.test.ts` 排除 e2e）、`e2e:*`（`*.e2e.test.ts`）、`typecheck:*`（`*.test-d.ts` + `typecheck.enabled`，不跑运行时）——这套命名是 CI 选择性调用的契约。

## 2. 测试分布（抽样统计）

| 包 | 测试文件数 | 组织 |
|---|---|---|
| `packages/core/src` | **743**（含 17 个 `.test-d.ts`、若干 `.e2e.test.ts`） | 混用 colocated + `__tests__/` |
| `packages/server/src` | 63 | handlers + `__tests__/` + `*.integration.test.ts` |
| `packages/memory/src` | 38（+ 独立 `integration-tests/`） | colocated + `processors/.../__tests__/` |
| `packages/playground/src` | **217**（大量 `*.msw.test.tsx`） | `__tests__/*.test.tsx` |
| `packages/playground-ui/src` | 87 | `ds/components/*/*.test.tsx` + `__tests__/` |
| `packages/cli/src` | 60+ | `commands/*/__tests__/` |
| `packages/deployer/src` | 37 | `build/__tests__/`、`plugins/` |
| `packages/mcp/src` | 13（+ `integration-tests/`） | client/server + e2e |
| `e2e-tests/` | 22 | client-js/{zod-v3,zod-v4}、create-mastra、monorepo、deployers、commonjs、no-bundling、pkg-outputs、workspace-compat |

## 3. 各包 test 脚本差异（区分「配置」vs「实际跑」）

[Evidence]
- `packages/core`：`test:unit`（排除 tool-builder）、`test = test:unit`（tool-builder 单独 `pnpm test:tool-builder`，root `package.json:73`）。
- `packages/memory`：`test = test:integration && test:unit`。
- `packages/mcp`：`test = test:server && test:client && test:integration`。
- `packages/playground-ui`：`test = vitest`（**无 run，默认 watch**——CI 需 `test:run`）。
- `packages/playground`：`test = vitest`、`test:run = vitest run`。
- root：`test = vitest run`（`package.json:59`）；CI 实际用 `prebuild.yml` 的 `pnpm vitest run --project 'unit:*' --project 'typecheck:*'`。

## 4. 测试类型与代表目录

- 单元：`*.test.ts` colocated。
- 集成：`*.integration.test.ts` 或 `integration-tests/` 子包（memory/mcp/agent-builder/stores/workspaces）。
- 包内 E2E：`*.e2e.test.ts`（vitest project 拆分）。
- 仓库级 E2E（vitest）：`e2e-tests/*`（多依赖 verdaccio 本地 registry）。
- 仓库级 E2E（Playwright）：`packages/playground/e2e/tests/**`（90+ spec）、`docs/tests/*`、`mastracode/tui/e2e/`（shards）。
- 类型测试：`*.test-d.ts`（core 17 个 + `e2e-tests/type-check/`）。
- MSW：61 个 `*.msw.test.tsx`（59 在 playground/mastracode-web），规范 `.claude/skills/playground-msw-tests/SKILL.md`。

## 5. CI 工作流（`.github/workflows/`）

| 工作流 | 触发 | 用途 |
|---|---|---|
| `prebuild.yml` | PR on main/0.x | **PR 测试总调度**：changes 检测 → prebuild build → affected-tests（50% 阈值决定全量 vs 子集）→ fan-out 6 个 workflow_call |
| `test-suite.yml` | workflow_call | sharded unit（4 片，`--project unit:* typecheck:*`）+ affected-unit + e2e（`--project e2e:packages/*`）+ merge-reports |
| `vitest-all.yml` | **workflow_dispatch only** | 手动全量（unit 4 片 + e2e 矩阵 packages/stores/voice/workflows/pubsub） |
| `lint.yml` | PR on main/0.x | lint + check-bundle + validator + agents-md-check + peerdeps-check + validate-pkg-json |
| `e2e-tests.yml` | workflow_call | verdaccio 本地 registry E2E（monorepo/no-bundling/create-mastra/commonjs/deployers/type-check）+ kitchen-sink Playwright + client-js（`continue-on-error`，optional） |
| `e2e-docs.yml` | PR paths docs/** | docs Playwright（smoke/og/navigation） |
| `test-combined-stores.yml` | workflow_call | `stores/*` 矩阵 |
| `test-workspaces.yml` | workflow_call | `workspaces/*` test:unit + docker `[s3,gcs,azure]` |
| `secrets.test-workspaces.yml` | workflow_run on Prebuild completed | Cloud workspace tests（fork 安全，E2B/DAYTONA/BL/S3/GCS 密钥） |
| `mastracode-e2e.yml` | workflow_call | mastracode/tui e2e |
| `changed-test-gate.yml` | PR opened/reopened/ready/sync | **测试存在性门禁**：改动测试在 base 上必须失败（OWNER/MEMBER 豁免） |
| `npm-publish.yml` | workflow_dispatch(prerelease/stable/snapshot) + push main | 发布（alpha 自动 by `dane-ai-mastra[bot]` / stable 手动 / snapshot canary） |
| `version-packages.yml` | push main | changesets/action 自动开 "chore: version packages" PR |
| `cron-alpha-publish.yml` | schedule `0 4,16 * * *` | 每 12h 确认 alpha pre mode + changeset version |
| `trigger-cloud-tests.yml` | workflow_dispatch + push main/0.x | 触发外部 `mastra-cloud` 仓 test-mastra-branch |
| `lint-docs.yml` | PR | check-deleted-pages + validate-redirects + lint-docs |
| `renovate.yml` | schedule `0 */6 * * *` | self-hosted Renovate |

## 6. CI 关键动作

[Evidence]
- `.github/actions/setup-pnpm-node`：Node 24.18.0 + pnpm；store 缓存损坏自愈（仅删 index 保留 content，`:47-107`）。
- `.github/actions/turbo-changed`：turbo dry-run hash 比对（含传递依赖）。
- `scripts/affected-tests.mjs`（879 行）：madge + 自定义 webpack 构建全仓模块图 + 反向 BFS + symbol-aware barrel traversal（TS Compiler API）+ dist-leak guard；默认 `--symbol-aware`。

## 7. 覆盖率

[Evidence] **仅配置存在，CI 从未收集/上报。**
- `@vitest/coverage-v8` 在 root + 30+ 包 devDeps 以 catalog 声明。
- **无任何 `.github/workflows/*.yml` 含 `coverage` 字符串**（grep 无命中）。
- 仅少数 `vitest.config.ts` 有 `coverage:` 块（server-adapters、部分 stores/workspaces、client-sdks/react），且无阈值无采集。
- 无 workflow 上传 coverage artifact 或跑 `--coverage`。

## 8. 发布流程（changesets）

[Evidence]
- `.changeset/config.json`：fixed groups（`[@mastra/core,@mastra/server,@mastra/deployer,@mastra/deployer-cloud]`、`[mastra,create-mastra,@internal/playground]`）；`baseBranch: main`；`updateInternalDependencies: patch`。
- `.changeset/` 下 121 文件。
- alpha 流水线：`cron-alpha-publish.yml`（每 12h）+ `dane-ai-mastra[bot]` 触发 `npm-publish.yml` prerelease（`pnpm publish -r --tag alpha` + provenance + R2 studio 上传）。
- stable：`npm-publish.yml` stable（手动）。
- snapshot/canary：非 main 分支手动。
- provenance：`NPM_CONFIG_PROVENANCE: true`（OIDC）。

## 9. 测试缺口 / 隐患

[Evidence]
- `.skip`/`describe.skip`/`test.skip`：**166 处/84 文件**（重灾区：workspaces/daytona integration 13 次、e2e-tests/pkg-outputs 4 次、stores/pinecone 3 次、workspaces/s3 3 次、voice 多个、packages/editor、packages/server 部分、packages/playground Playwright 大量）。
- **无 `it.only`/`describe.only` 提交**（良好实践）。
- 失效/可疑：`e2e-client-js` `continue-on-error`（optional）；`npm-publish.yml` R2 production `continue-on-error`（TODO 注释）；`vitest-all.yml` 仅手动（无夜间全量回归）；`cron-alpha-publish.yml` 只 version 不测试；`memory-test` job 不带 `--frozen-lockfile`（可能漂移）。
- 平台矩阵：**仅 Linux**（无 macOS/Windows、无 Node 多版本）。

## 测试覆盖矩阵（抽样）

| 模块/功能 | 单元测试 | 集成测试 | E2E | CI 执行 | 主要缺口 |
|---|---|---|---|---|---|
| core/agent | ✅（306 文件） | ✅（e2e） | — | ✅ test-suite | 巨型文件覆盖深度未知 |
| core/workflows | ✅ | ✅ | — | ✅ | 控制流边界已覆盖 |
| server | ✅（63） | ✅ integration | — | ✅ | 部分 handler skipped |
| memory | ✅（38） | ✅ integration-tests | — | ✅（memory-test job） | — |
| mcp | ✅（13） | ✅ integration | — | ✅ | — |
| playground | ✅ MSW（217） | — | ✅ kitchen-sink | ✅ | Playwright 大量 skip |
| playground-ui | ✅（87） | — | — | ⚠️（test=watch，CI 需 test:run） | — |
| cli | ✅（60+） | — | ✅ create-mastra/monorepo | ✅ | — |
| deployer | ✅（37） | — | ✅ deployers | ✅ | — |
| stores/* | 各异 | ✅ integration | — | ✅ test-combined-stores | 多 vector-only 缺 key skip |
| workspaces/* | ✅ | ✅ integration | ✅ cloud（密钥） | 部分 | 远端 sandbox skip 多 |
| evals | ✅ | ✅ | — | ✅ | — |

## 四层实证（防混淆）

| 层次 | 示例 |
|---|---|
| 测试文件存在 | playground-ui `test=vitest`（无 run），未被 prebuild 直接调 |
| 测试命令被配置 | workspaces 各有 test:unit/test:cloud |
| 测试被 CI 执行 | prebuild → affected-tests（50% 阈值）→ test-suite |
| 测试被跳过 | `.skip` 166 处；`continue-on-error` e2e-client-js；`--passWithNoTests` |

## 已确认事实

- Vitest 4.1.10 catalog 统一；多 project（unit/e2e/typecheck）契约。
- CI 单一 Linux、Node 24.18.0；覆盖率声明但不收集。
- changesets alpha/stable/snapshot 三轨发布。

## 合理推断

- [Inference] `vitest-all.yml` 仅手动 + 无夜间 schedule → 全量回归依赖人工，存在覆盖盲区风险。

## Unknown 与待验证事项

- [Unknown] 各 `.skip` 测试的真实原因（缺 key vs 真未实现）未逐个核实。
- [Unknown] `vitest-all.yml` 实际多久手动跑一次（仓库外部流程）。

## 批判性评估

- 覆盖率声明但 CI 不收集——`@vitest/coverage-v8` 为"配置存在≠运行时启用"典型案例。
- `vitest-all.yml` 无夜间 schedule，全量回归有盲区。
- `.skip` 166 处，部分远端集成长期 skip。
- 仅 Linux 单平台 + 单 Node 版本——跨平台/版本回归无保障。

## 建设性改善建议

- [Recommendation] 给 `vitest-all.yml` 加夜间 schedule（cron）跑全量回归。优先级：高。难度：低。依据：`vitest-all.yml` 仅手动。
- [Recommendation] 覆盖率要么 CI 真收集上报，要么移除 `@vitest/coverage-v8` 声明以免误导。优先级：中。难度：低。依据：无 workflow 含 coverage。
- [Recommendation] 增加 macOS（至少）平台矩阵或显式声明仅支持 Linux。优先级：中。难度：中。依据：`.github/actions/setup-pnpm-node`。
- [Recommendation] 审计 166 处 `.skip`，缺 key 的改条件 skip + 标记，真未实现的补实现。优先级：中。难度：中。

## 主要证据索引

- `package.json:59-87`、`pnpm-workspace.yaml:35-65`、`turbo.json:7-38`
- `.github/workflows/{prebuild,test-suite,vitest-all,lint,e2e-tests,e2e-docs,test-combined-stores,test-workspaces,secrets.test-workspaces,mastracode-e2e,changed-test-gate,npm-publish,version-packages,cron-alpha-publish,trigger-cloud-tests,lint-docs}.yml`
- `.github/actions/{setup-pnpm-node,turbo-changed}/action.{yml,yaml}`
- `scripts/affected-tests.mjs`、`vitest.config.observability.ts`、`packages/core/vitest.config.ts:17-62`
- `.changeset/config.json`、`packages/playground-ui/package.json:110`、`packages/playground/vitest.setup.ts:1-139`
