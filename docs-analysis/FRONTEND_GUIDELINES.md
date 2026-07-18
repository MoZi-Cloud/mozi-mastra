# 前端规范（FRONTEND_GUIDELINES）

## 分析快照

- 分支：`docs/multi-agent-collab-analysis` / HEAD：`51086d3a17` / 工作区：clean / 子模块：无
- 分析范围：`packages/playground-ui`（design system）、`packages/playground`（local Studio）、`client-sdks/{react,client-js,ai-sdk}`、`docs/`、`mastracode/{tui,web}`
- 未覆盖：动态运行验证

## 证据分类约定

本文严格区分：(1) 源码中明确存在并实际执行的规范；(2) 可从重复模式推断的约定；(3) 仓库中不存在证据的规范；(4) Recommendation（建议）。

## 核心结论

[Evidence] 前端由三层组成：**design system 包 `@mastra/playground-ui`**（多入口 library，Tailwind v4 + CSS var + TS token 三联，Base UI primitives）+ **local Studio `@internal/playground`**（React Router 7 SPA，composition 层）+ **client SDK**（`@mastra/react` hooks、`@mastra/client-js` HTTP）。`@mastra/playground-ui` 被三个 surface 消费（local playground、mastracode/web、推断的 cloud studio）。
证据：`packages/playground-ui/theme.css`、`packages/playground-ui/vite.config.ts`、`packages/playground/package.json:58`、`mastracode/web/src/web/ui/main.tsx:11`。

---

## 1. 前端入口 / 页面 / 路由 / 布局

[Evidence]
- **playground（local Studio）入口**：`index.html` → `src/bootstrap.ts` → `src/main.ts`（`startStudio()`）→ `src/App.tsx:712-745`（`createBrowserRouter` react-router v7）。
- **页面**：`packages/playground/src/pages/*/index.tsx`（agents/workflows/tools/mcps/memory/traces/logs/metrics/datasets/experiments/scorers/prompt-blocks/processors/templates/workspace/settings/login/signup/agent-builder 等 20+ 路由）。
- **mastracode/web 入口**：`src/web/ui/main.tsx:1-40`（mount ThemeProvider + TooltipProvider + QueryClientProvider + RouterProvider，import `@mastra/playground-ui/style.css`）。

## 2. 组件层级 / 目录组织

[Evidence] playground-ui 自上而下：
- `src/ds/components/`：**通用 UI 组件**，每组件一目录（`<C>.tsx` + `index.ts` + 可选 `.stories.tsx`/`.test.tsx`），共 102 个组件目录（含嵌套如 `ai/plan/`）。例：`Button/{Button.tsx, button.stories.tsx, index.ts}`。
- `src/ds/primitives/`：底层 atomic helpers（`control-size.ts`、`form-element.ts`、`transitions.ts`、`portal-container.tsx`）。
- `src/ds/icons/`：约 60 个品牌图标 + `Icon.tsx` wrapper。
- `src/ds/tokens/`：TS token 镜像（`{colors,borders,fonts,shadows,sizes,spacings,animations,index}.ts`）。
- `src/domains/`：业务 hooks+components（仅 logs/memory/metrics/traces 4 个）。
- `src/ee/`：企业版业务模块。
- `src/hooks/`、`src/store/`（仅 `playground-store.ts` Zustand）、`src/lib/`（`cn()` 等）。

[规范-存在] 每个组件目录必须有 `index.ts`，否则"silently disappears from dist"——由测试强制（`src/components-exports.test.ts:33-75`）。

## 3. 状态管理 / 数据获取

[Evidence]
- **client state**：Zustand 5（`packages/playground-ui/src/store/playground-store.ts:1-19`，requestContext + persist）。
- **server state**：TanStack React Query 5（playground 用 RQ；`@mastra/react` 的 `useChat` **不依赖 RQ**，用原生 React state，`client-sdks/react/src/agent/hooks.ts:298-310`）。
- **API 封装**：`@mastra/client-js`（`MastraClient` 顶级 class 聚合 25+ resource，`client.ts:207`）；route 类型 codegen 自 server（`route-types.generated.ts`）。

## 4. 表单 / 校验 / 错误 / 加载 / 空状态

[规范-推断]
- 表单：`react-hook-form` + zod（playground deps）。
- 校验：zod（v3/v4 兼容）。
- 错误/加载/空状态：见组件（`Notice/`、`Spinner`-类）——具体规范散落在组件内，无统一规范文件。

## 5. 样式系统 / Design Token / 主题

[Evidence] **存在且成熟**：
- **三联 token**：(a) CSS variables（`theme.css:9-167`，`:root` dark + `html.light` light，`--surface1..6`/`--accent1..6`/`--neutral1..6`/`--border1..2`/`--shadow-*`/`--font-*`）；(b) Tailwind v4 `@theme`（`theme.css:169-412`）；(c) TS const（`src/ds/tokens/*.ts`）。
- **ThemeProvider**：`useSyncExternalStore` 订阅 system theme，切 `html` dark/light class（`src/ds/components/ThemeProvider/theme-provider.tsx:1-81`）。
- **variant 模式**：`class-variance-authority` + `clsx` + `tailwind-merge`，`cn()` 在 `src/lib/utils.ts:1-7`。
- **primitive 底层**：Base UI（`@base-ui/react`）；AGENTS.md 规定"不要新增 `asChild`，用 Base UI 的 `render` prop"。
- Radix 仅 1 个组件（`@radix-ui/react-visually-hidden`）。

[Evidence] **docs 有独立 design system**（`docs/custom.css`，`--mastra-*` 命名空间），**不共享** playground-ui token。

## 6. 响应式 / 移动端 / 可访问性 / 国际化 / 图标 / 静态资源

[规范-推断/不存在]
- 响应式：Tailwind breakpoints（推断）。
- 移动端：[规范-不存在证据] 无专门移动适配规范。
- 可访问性：[规范-不存在证据] 未发现统一 a11y 规范文件。
- i18n：[规范-不存在证据] 未发现 i18n 框架（docs 有多语言内容目录但前端 UI 英文）。
- 图标：`src/ds/icons/`（品牌图标）。
- 静态资源：随包发布。

## 7. 前端测试

[Evidence]
- **PRIMARY：MSW + Vitest**（`packages/playground/vitest.setup.ts:1-139`，`server.listen({onUnhandledRequest:'error'})`，未处理请求 = 测试失败）。规范在 `.claude/skills/playground-msw-tests/SKILL.md`（277 行）："drive the real transport, mock the network"；fixture 类型从 `@mastra/client-js` re-export；禁 `vi.mock('@/domains/.../hooks/*')`、禁 `as any`。共 61 个 `*.msw.test.tsx`。
- **SECONDARY：Playwright E2E**（仅跨页/真实 server 场景，体量小）。规范 `.claude/skills/e2e-tests-studio/SKILL.md`（BDD 三层结构）。
- playground-ui vitest 默认 **node 环境**（纯 unit），组件级测试需显式 `// @vitest-environment jsdom`。
- Storybook 10（组件开发，非 test gate，97 个 stories）。

## 8. 前端构建 / 多 surface 差异

[Evidence]
- 构建：Vite 7 + `@vitejs/plugin-react` + `@tailwindcss/vite` + `vite-plugin-dts` + `vite-plugin-lib-inject-css` + `rollup-plugin-node-externals`。
- **多入口 library**（无根 barrel `src/index.ts`）：`vite.config.ts:11-143` readdirSync 动态生成 Rollup 入口（hooks/utils/domains/ee/primitives/resize/store/icons/components）。
- 三 surface 共享 playground-ui：local playground、mastracode/web、（推断）cloud studio。

## 9. 代码组织约定 / UI 技术债务

[规范-存在]
- playground = composition 层，UI primitives 来自 playground-ui（`packages/playground/CLAUDE.md`："Pages should be thin wrappers around playground-ui components"）。
- `client-js` 是 wire 契约 single source of truth（route 类型 codegen）。

[技术债务]
- `packages/playground-ui/CLAUDE.md` 的 example 写 `useAgents()`/`<AgentsTable>` 在 playground-ui，**实际它们在 `packages/playground/src/domains/agents/`**（playground-ui 的 domains 只有 4 个）——文档与源码不符。
- docs styleguides：仓库 AGENTS.md（`AGENTS.md:18`）说 `docs/styleguides`，实际源在 `.claude/skills/mastra-docs/references/`（`docs/styleguides/` 目录不存在）。
- docs 与 playground-ui 各一套 token。

## 10. 前端安全边界

[Evidence] 本地 URL 自动加 `x-mastra-dev-playground: true` header（`client-sdks/react/src/mastra-client-context.tsx:78`）；`isLocalUrl` 判断 loopback。Studio auth 仅在配置 `studio.auth` 时启用。

## 已确认事实

- Tailwind v4 + CSS var + TS 三联 token；Base UI primitives；cva + cn；多入口 library。
- MSW+Vitest 为 PRIMARY 测试，规范成文（skill 文件）。
- `client-js` 为 HTTP 契约唯一来源（codegen）。

## 合理推断

- [Inference] playground-ui 同时服务 local/cloud studio（设计目标 + 三 surface 消费证据）。

## Unknown 与待验证事项

- [Unknown] 统一 a11y / i18n / 移动端规范——未发现证据（可能存在但未成文）。

## 批判性评估

- playground-ui CLAUDE.md example 不准确（hooks 在 playground 不在 playground-ui）。
- styleguides 路径文档与实际位置不一致（实际在 `.claude/skills/`）。
- docs 独立 token 与 playground-ui 不统一。

## 建设性改善建议

- [Recommendation] 修正 `packages/playground-ui/CLAUDE.md` 中 hook/example 位置，使其与源码一致。优先级：中。难度：低。依据：上述不符。
- [Recommendation] 统一 docs 与 playground-ui 的 design token（或显式声明两者故意分离）。优先级：低。难度：中。依据：`docs/custom.css` vs `theme.css`。
- [Recommendation] 修正仓库 `AGENTS.md:18` 的 `docs/styleguides` 指向（实际在 `.claude/skills/mastra-docs/references/`）。优先级：低。难度：低。

## 主要证据索引

- `packages/playground-ui/{theme.css,vite.config.ts,src/lib/utils.ts,src/ds/components/Button/Button.tsx,src/components-exports.test.ts}`
- `packages/playground/src/{App.tsx,pages/}`、`packages/playground-ui/CLAUDE.md`
- `client-sdks/react/src/{agent/hooks.ts,mastra-client-context.tsx}`、`client-sdks/client-js/src/client.ts`
- `.claude/skills/{playground-msw-tests,e2e-tests-studio}/SKILL.md`
- `docs/{docusaurus.config.ts,custom.css}`、`mastracode/web/src/web/ui/main.tsx`
