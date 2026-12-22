# dsh (DeepSeek Harness) 总体架构、模块分层与启动/运行时框架

> 仓库根目录：`/Users/bytedance/codes/open-source/deepseek-harness`（下文所有路径都相对这个根目录，`:N` 表示行号）。版本：`0.2.1-alpha.2`（`package.json:3`）。
> 所有结论都来自本地源码和仓库自带文档，没有用网络资料。每条发现后面都写了"为什么重要 / 学习者该读什么、做什么"，供后续制定学习计划。
> 已有报告（`html-report/reports/dsh 插件开发入门到打包.md`、`dsh 插件生命周期与副作用.md`、`dsh 服务事件 配置与插件实战.md`）已经讲过插件编写细节（Fiber 状态、effect、inject、配置更新等），本笔记不重复这部分，只讲架构上的作用。

---

## Q1. 顶层目录里各有什么？包之间怎样分层、怎样依赖？

### Takeaway
dsh 是一个 pnpm monorepo，分层很清楚：**vendor/（自持的 Cordis 框架）→ packages/util（零依赖库）→ 各能力族的 Service Definition / Provider / Consumer → core 主干（session、tools、system-prompt、agent、agent-loop）→ typert/api（Host↔Client 远程层）→ host/client（GUI 两半）→ boot（启动胶水）→ bundle（YAML 组合层）→ apps（cli / desktop / desktop-host / web）**。另有 native/（原生沙箱与文件锁）和 python/（以子进程方式驱动 dsh 的 SDK）。关键点在于："谁和谁一起运行"不是靠 import 决定的，而是由 bundle 里的 `cordis.patch.yml` 行和服务注入（`inject`）在运行时决定。

### Cited Findings
**顶层目录**
- 根 `package.json` 的 workspaces 包括 `vendor/*`、`packages/*/*`（两级：组/包）、`native/system`、`native/system/packages/*`、`apps/*`、`website` — [package.json:10-17](/Users/bytedance/codes/open-source/deepseek-harness/package.json)
- AGENTS.md 给出的官方布局说明：`vendor/` 是 Vendored Cordis，`packages/` 下是 `@deepseek-ai/dsh-<pkg>`，放在 `packages/<group>/<pkg>/`，`python/` 是 Python SDK/runtime，`native/` 是 `@deepseek-ai/node-addon-system` 的源码，另有 `benchmarks/`、`.agents/`（Agent 工作流与决策笔记）、`docs/`、`scripts/`（gate 与生成器）、`website/` — [AGENTS.md:17-77](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)
- `apps/` 下有四个应用：`cli`（`@deepseek-ai/dsh`，bin `dsh: lib/bin.js`）、`desktop`（`@deepseek-ai/dsh-desktop`，即 "Electron desktop shell for a bundled dsh runtime"，main 为 `lib/main.js`）、`desktop-host`（"Private Node-mode host process for the Electron desktop application"）、`web`（`@deepseek-ai/dsh-web-frontend`，"vite build over the @deepseek-ai/dsh-client-web shell library; dist/ served by apps/cli's dsh web"） — [apps/cli/package.json:2,13-15](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/package.json)；desktop、desktop-host、web 三者的 package.json `name/description/main` 字段（用 `node -e` 读出）
- `vendor/` 收录的是**源码副本**，没有走 npm 依赖："so that the harness fully owns its framework layer (auditable, patchable, pinned)"。共 9 个包：cosmokit、schemastery、cordis 4.0.0-rc.7、cordis-plugin-loader 1.0.0-rc.5、include、group、timer、hmr、logger-console — [vendor/README.md:3,13-23](/Users/bytedance/codes/open-source/deepseek-harness/vendor/README.md)
- `native/system` 负责 "the Landlock launcher and POSIX flock binding"，与主仓库在同一个 pnpm workspace 和 lockfile 里，"so a launcher contract change and its consumer update can land and be tested together" — [native/README.md](/Users/bytedance/codes/open-source/deepseek-harness/native/README.md)（Summary 与 Workspace 段）
- `python/` 包含 `sdk`（`deepseek_harness`）和 `sdk-runtime`（打包好的 `dsh` 可执行文件）："The client SDK communicates with the bundled runtime over newline-delimited JSON-RPC on stdio"，"The SDK starts the matching bundled `dsh --profile sdk` runtime" — [python/README.md:1-17](/Users/bytedance/codes/open-source/deepseek-harness/python/README.md)

**packages/ 分组（43 个组）及其角色**（权威表格在 [packages/README.md:29-82](/Users/bytedance/codes/open-source/deepseek-harness/packages/README.md)）
- `core/`："Product API spine: sessions, prompts, tools, agent services, and the concrete loop"；`boot/`："Shared app-bin boot glue"；`bundle/`："Installable `dsh --profile` patch layers"；`host/`："Web GUI host services…"；`client/`："Web-GUI browser half: shell, wire, object services, slots, `ui-*` plugins"；`util/`："Low-level zero-dependency utilities"；`typert/`："Type graph generation, artifact loading, and runtime registry"；`api/`："Remote BFF assembly and Typert RPC gateway"；`preset/`："Per-session agent composition from preset `cordis.yml` files"；`settings/`："User-settings seam + file-backed provider"；`identity/`："Shared anonymous identity"；`experimental/`："Capabilities under evaluation" — 同上
- `core/` 组内部：`scope`（库，不占 ctx key）、`session`（`ctx.sessions`）、`system-prompt`（`ctx.systemPrompt`）、`tools`（`ctx.tools`）、`agent`（`ctx.agents`）、`agent-default-model`、`agent-loop`（`ctx.agentLoop`）。原文："`agent` owns the public `Agent` contract, while `agent-loop` is its default implementation, so extension plugins depend on `agent` and the driver stays swappable" — [packages/core/README.md:25-36](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/README.md)
- `boot/` 组的四个包：`app-boot`（"resolves configuration and starts the Loader"）、`cmdline`（"supplies application arguments"）、`plugin-manager`、`hmr`、`config-editor` — [packages/boot/README.md](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/README.md)（Summary）；目录列表见 `ls packages/boot`
- `bundle/` 组：`base`、`headless`、`web-app`、`sdk-app`、`sdk-minimal`、`acp-app`。每个 bundle 在自己的 package.json 中声明 `dsh.bundle.patch`，例如 base 是 `{"bundle":{"patch":"./cordis.patch.yml"}}`，web-app 有 5 个 patch 文件（含 `presets/standard|ptc|minimal|cordis.patch.yml`）— 各 `packages/bundle/*/package.json` 的 `dsh` 字段（用 `node -e` 读出）
- `util/`："Every root entry here is a library: it registers no product service or event"；`settings/`："The active profile patch stores edits, and Loader applies them. Plugins read their own volatile references"；`preset/`："The Host shares the Agent loop; each Agent sees the tools, prompts and skills of its selected revision" — 各组 README 的 Summary 段

**分层规则（依赖方向）**
- "**Extension plugins depend on Service Definitions, never concrete providers.** `dsh-agent-loop` is swappable; UI, hook, and tool plugins use `dsh-agent`. Composition bundles may depend on spine plugins." — [packages/README.md:98](/Users/bytedance/codes/open-source/deepseek-harness/packages/README.md)
- 依赖图是生成出来的："Peer dependencies among the `@deepseek-ai/dsh-*` harness packages. A peer means the consumer requires a shared instance"，按 `packages/<group>` 分 subgraph，在 CI 中做新鲜度检查 — [docs/module-graph.md:1-8](/Users/bytedance/codes/open-source/deepseek-harness/docs/module-graph.md)；[packages/README.md:96](/Users/bytedance/codes/open-source/deepseek-harness/packages/README.md)
- 插件包把 Cordis 声明为 peer："Harness packages declare `@deepseek-ai/cordis` in `peerDependencies`/`devDependencies`" — [AGENTS.md:128](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)。app-boot 把 cordis-plugin-loader、include、group 等列为 peerDependencies — [packages/boot/app-boot/package.json](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/package.json)（peerDependencies 段）
- `apps/cli/package.json` 直接依赖大量 bundle 和插件包（dsh-base、dsh-headless、dsh-sdk-app、dsh-acp-app、dsh-goal、dsh-skill……）— [apps/cli/package.json:21-60](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/package.json)。原因是 CLI 安装目录是"裸包名"插件的解析锚点：`INSTALL_ANCHOR = '../package.json'` — [apps/cli/src/profile-boot.ts:77-78](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/profile-boot.ts)
- 一系列 gate 脚本守护这些规则：`verify-package-dependencies`、`verify-default-product-isolation`、`verify-application-entrypoints`、`verify-cordis-config`、`gen-module-graph --check`、`constraints` — [package.json:142-144,151,192-194](/Users/bytedance/codes/open-source/deepseek-harness/package.json)（scripts 段）

### Inferences
- 推荐学习者使用的分层图（自下而上）：
  1. **L0 框架层**：`vendor/cordis`（Context/Fiber/Service/Registry/Events）+ `loader/include/group`（YAML 组合与 isolate 领域）+ `hmr`。
  2. **L1 基础库**：`packages/util/*`（brand、home-paths、launch-environment、timeout…），不注册服务；`native/system` 提供沙箱原语。
  3. **L2 能力缝（seam）**：每个能力族由 Service Definition（如 `dsh-llm`、`dsh-shell`、`dsh-fs`）、Provider（`llm-deepseek`、`bash-local`、`fs-local`）和 Consumer（`tool-bash`、`tool-fs`）三部分组成。
  4. **L3 产品主干**：`core/session`、`core/tools`、`core/system-prompt`、`core/agent`（契约）、`core/agent-loop`（默认驱动，可替换）。
  5. **L4 远程层**：`typert/*`（类型图与 Remote 描述符）和 `api/*`（gateway、各 controller）。
  6. **L5 GUI 两半**：`host/*`（webserver、静态资源等）和 `client/*`（浏览器端 Cordis 应用）。
  7. **L6 启动层**：`boot/*`（app-boot、cmdline、plugin-manager、hmr、config-editor）。
  8. **L7 组合层**：`bundle/*`，只有 YAML patch 加少量入口插件（如 headless runner）。
  9. **L8 应用壳**：`apps/cli`（唯一的 Node 应用入口）、`apps/desktop`（Electron）和 `apps/desktop-host`、`apps/web`（vite 前端），以及 `python/`（外部子进程客户端）。
- 为什么重要：dsh 的"分层"实际有两张图。一张是 **npm/peer 依赖图**（编译期，谁 import 谁的类型或实现）；另一张是**运行时服务图**（`inject` 加 YAML 行，谁在谁之后激活）。学习时要分开看：读 `docs/module-graph.md` 理解编译期分层；读 `packages/bundle/base/cordis.patch.yml` 理解运行期组合。
- 学习动作：在源码中运行 `pnpm dsh --profile headless --dump-config`（见 [docs/architecture.md:31-37](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)），把输出的行与 L2–L7 一一对应。

### Gaps
- `docs/module-graph.md` 有 1768 行 mermaid，本次只读了开头，没有逐组统计 peer 边数。若要画精确的分层图，需要再解析该文件或运行 `pnpm run gen-module-graph`。
- `packages/experimental/*` 的具体成员没有逐一列出。

---

## Q2. dsh 端到端怎样启动？（CLI → boot → Loader → bundle 行 → core）

### Takeaway
启动链：`bin.ts runCli()` → `parseDshArgs`（launcher 只解析自己的参数）→ `profile-boot.ts runProfile()`（解析 profile、叠加 patch 层、写入空根 `cordis.yml: []`、安装信号与 fail-loud 处理）→ `app-boot boot()`（创建根 `Context` → `ctx.plugin(Loader)` → `prepare` 提供 `profileContext`、启动环境、`PluginPackages`、`cmdlineArgs/appExit/appReady` → `mountRootInclude` 挂载 `cordis:include`，并把各层 patch 作用到空列表上 → `loader.await()` → `auditStartupEntries`）。之后**不再有任何手写的启动顺序**，几十个插件行按服务可用性自行激活。headless 模式下，由 bundle 插入的 `headless-startup` 和 `headless-runner` 两个普通插件解析任务，通过 `ctx.agents.create()` 创建 Agent 并 `followup` 用户消息。`agent-loop` 在激活时用 `setFactory` 接管 Agent 的创建，并为每个 Agent 建立一个 scope（`agent.ctx`）。

### Cited Findings
**0. 进入点**
- 从源码运行：`"dsh": "node --import tsx/esm apps/cli/src/bin.ts"` — [package.json:204](/Users/bytedance/codes/open-source/deepseek-harness/package.json)（scripts.dsh）；发布后：`"bin": { "dsh": "lib/bin.js" }` — [apps/cli/package.json:13-15](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/package.json)
- 源码启动经由 tsx 的 ESM hook，因此 "modules it reaches must stay ESM" — [AGENTS.md:129](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)

**1. `apps/cli/src/bin.ts`**
- `if (import.meta.main) await runCli()` — [apps/cli/src/bin.ts:76-78](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/bin.ts)
- `runCli` 调用 `parseDshArgs(process.argv.slice(2), …)`，按 `invocation.mode` 分派到 `profile | plugin | dump-config | dump-config-schema`。profile 模式下动态 import `./profile-boot.ts`，调用 `runProfile({ environment: loadLayeredEnv('dsh'), profile, patchFiles, args, … })`。`StartupError` 由 `reportStartupFailure` 报告后 `process.exit(1)` — [apps/cli/src/bin.ts:26-73](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/bin.ts)

**2. `apps/cli/src/args.ts`：launcher 只解析自己的参数**
- "The launcher parses only what it owns — which profile to boot, which extra patch overlays to apply, and the config dumps — and hands **everything after its own flags** to the booted tree verbatim, where injected app plugins parse their own flag families"；`dsh <name>` 是 `dsh --profile <name>` 的缩写 — [apps/cli/src/args.ts:1-15](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/args.ts)

**3. `apps/cli/src/profile-boot.ts runProfile()`**
- 模块说明："resolve the profile, stack its patch layers (bundle layers in `dsh.profile.bundles` order, the profile's own `cordis.patch.yml`, `--patch` overlays, the telemetry switch), mount the tree over the profile's empty root config, and wire fail-loud plus bounded shutdown" — [profile-boot.ts:1-11](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/profile-boot.ts)
- 第一步先装代理 `installProxyFromEnvironment(options.environment, …)`，赶在任何插件发请求之前 — [profile-boot.ts:245-252](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/profile-boot.ts)
- `composeProfile` 依次执行 `prepareProfile` → `createRuntimeResolution` → `loadOverlayPatches` — [profile-boot.ts:197-209](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/profile-boot.ts)；`prepareProfile` 每次启动都把根配置重写为空列表 `[]`："the whole composition is patch layers" — [profile-boot.ts:80-85,152-173](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/profile-boot.ts)
- 层序（文档版）："the profile's ordered bundles, its `cordis.patch.yml`, the home patch, then `--patch` overlays" — [docs/architecture.md:25](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)；代码注释写明 home 层（`$DSH_HOME/cordis.patch.yml`）"outranks the per-profile layer" — [profile-boot.ts:184-196](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/profile-boot.ts)
- 信号处理：`SIGTERM → 0`，`SIGINT → 130`，从启动窗口一开始就生效；`installFailLoud(NAME, process, …)` 把未处理的异常转成致命退出 — [profile-boot.ts:270-284](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/profile-boot.ts)
- 核心调用 `boot(NAME, rootConfig, readProfilePatches(...), async (hostCtx) => { hostCtx.provide('profileContext', …); hostCtx.provide(DSH_LAUNCH_ENVIRONMENT_KEY, options.environment); await hostCtx.plugin(PluginPackages, { resolution }); provideCmdline(hostCtx, { args, exit, ready }) })`；boot 返回后，若 Loader 仍活着则 `appReady.commit()` — [profile-boot.ts:286-319](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/profile-boot.ts)
- `provideCmdline` 提供 `cmdlineArgs`、`appExit`、`appReady` 三个宿主值，并通过 `declare module '@deepseek-ai/cordis'` 把它们合并进 Context 类型 — [packages/boot/cmdline/src/index.ts:55-62,84-88](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/cmdline/src/index.ts)
- `PluginPackages` 本身也是一个 Cordis `Service`（"Package lookup shared by metadata consumers in one profile process"）— [packages/boot/app-boot/src/profile-resolution/service.ts:59-60](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/src/profile-resolution/service.ts)

**4. `packages/boot/app-boot/src/index.ts boot()`**
- `const ctx = new Context()`；另建一个 diagnostics Context 收集 warn/error 日志 — [app-boot/src/index.ts:982-992](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/src/index.ts)
- `ctx.provide('dshHomePath', dshHomePath)`；在 `internal/update` 上注册全局 prepend 的 waterfall 监听，用于观察重启 promise — [app-boot/src/index.ts:997-1003](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/src/index.ts)
- `await ctx.plugin(Loader)` → `await prepare?.(ctx)` → `await mountRootInclude(ctx, absoluteConfigPath, patches, …)` → `await ctx.get('loader')?.await()` → `await auditStartupEntries(ctx, binName)`。失败时区分两个阶段，`host preparation failed` 和 `plugin tree failed to load`，并先 `ctx.fiber.dispose()` — [app-boot/src/index.ts:993-1041](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/src/index.ts)
- 函数文档："Loader settlement drains entry work without rejecting the whole tree. The final auditStartupEntries call rejects failures in the global required list and warns about other failed, missing, and pending entries while successful siblings remain active" — [app-boot/src/index.ts:944-974](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/src/index.ts)
- `mountRootInclude`：把 `cordis:include` 和 `cordis:group` 注册为 Loader builtin（group 的用途是 "how a composition gives one `isolate` realm to a provider and its consumers together"）；在任何 import 之前先跑兼容性预检 `prepareProfilePatches`；然后 `ctx.loader.create({ id: 'include', name: 'cordis:include', config: { path, patches } })`，id 固定以保证诊断稳定 — [app-boot/src/index.ts:540-587](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/src/index.ts)

**5. profile 模板 → bundle → 行**
- `PROFILE_TEMPLATES`：`web = [dsh-base, dsh-web-app]`，`headless = [dsh-base, dsh-headless]`，`sdk = [dsh-base, dsh-sdk-app]`，`acp = [dsh-base, dsh-acp-app]`，`sdk-minimal = [dsh-sdk-minimal]` — [packages/boot/app-boot/src/profile.ts:179-195](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/src/profile.ts)
- base 是"ONE insert over the empty profile root"，后面的层按行 id 覆盖，"A patch replaces the targeted row's whole `config` rather than merging"；"**Row order carries no load semantics (activation is service-availability driven)**" — [packages/bundle/base/cordis.patch.yml:1-15](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/base/cordis.patch.yml)
- base 中的主干行：`llm`（:34）、`session`（:40）、`typert`/`typert-loader`/`typert-gateway`（:46-53）、`agent`（:77）、`agent-default-model`（:85-89，默认 `deepseek-official / deepseek-flash`）、`settings`（:104）、`credentials`（:120）、`session-persistence-jsonl`（:133-136，`root: !!js dshHomePath('sessions')`）、`subprocess`/`sandbox`（:229-236）、`tool-bash`（:276）、`tool-fs`（:290）、`skill`（:303）、`subagent`（:354）、`tools`（:487）、`system-prompt`（:492）、`agent-loop`（:499-500）、`llm-deepseek`（:513）— [packages/bundle/base/cordis.patch.yml](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/base/cordis.patch.yml)
- 不少行用 `disabled: !!js "!ctx.get('profileContext')"`，让 plugin-manager、hmr、config-editor、settings 只在由 launcher 启动时出现 — [base/cordis.patch.yml:20-31,100-106](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/base/cordis.patch.yml)

**6. headless 应用如何"跑起来"**
- headless patch 插入两行：`headless-startup` 和 `headless-runner`（`inject: [headlessStartup]`，`config.task: !!js ctx.headlessStartup.task`），并且 `hmr disabled: true` — [packages/bundle/headless/cordis.patch.yml:19-33](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/headless/cordis.patch.yml)
- `headless-startup` 插件 `inject = ['cmdlineArgs']`，用 commander 解析任务，然后 `ctx.provide('headlessStartup', { task, sessionId, json })` — [packages/bundle/headless/src/startup.ts:16-22,78-121](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/headless/src/startup.ts)
- `headless-runner` 的 `inject = ['agentDefaultModel', 'agents', 'sessions']` — [packages/bundle/headless/src/index.ts:37-40](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/headless/src/index.ts)；`run()` 中先 `await ctx.get('loader')?.await()`（"Await the complete application before creating an Agent"）→ `agents.create({ sessionId, meta: { cwd }, agentOptions, setup })` → `agent.followup(createUserMessage(...))` → 循环 `whenIdle()` 并等待子 agent → `sessions.flush` → `io.exit(completed ? 0 : 1)` — [headless/src/index.ts:311-404](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/headless/src/index.ts)；`apply` 通过 `ctx.get('appExit')` 读取 launcher 提供的退出函数 — [headless/src/index.ts:411-420](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/headless/src/index.ts)

**7. core：`ctx.agents` → AgentLoop 工厂 → ReactLoopAgent + scope**
- `AgentRegistry extends Service`，`super(ctx, 'agents')`；Agent 的**创建**委托给 `AgentFactory`（"Kept on the `dsh-agent` interface so consumers… program against `ctx.agents` without depending on the concrete `dsh-agent-loop` package"）；没有工厂时报错 `'no agent factory registered (load an agent-loop plugin)'` — [packages/core/agent/src/index.ts:165-206,233-256](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/agent/src/index.ts)
- AgentRegistry 用 `ctx.inject(['typert'], …)` 以可选方式向 typert 注册 `agent` lookup，用 `ctx.effect` 管理 initiator 生命周期 — [agent/src/index.ts:257-283](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/agent/src/index.ts)
- `AgentLoop extends Service implements AgentFactory`，`static inject = ['agents', 'sessions', 'llm', 'tools', 'systemPrompt', 'sessionProjections']`；构造时注册 `turnBoundary` 和 `inbox` 投影，执行 `ctx.effect(() => ctx.agents.setFactory(this))`，并注册 `provider`/`model` 系统提示变量 — [packages/core/agent-loop/src/index.ts:341-391](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/agent-loop/src/index.ts)
- 创建时 `new ReactLoopAgent(loopCtx, id, options, session)`，并把 scope 挂到 loop 的 fiber 上 — [agent-loop/src/index.ts:603-612](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/agent-loop/src/index.ts)；ReactLoopAgent 构造中 `this.scope = createScope(loopCtx, this); this.ctx = this.scope.ctx` — [packages/core/agent-loop/src/agent.ts:122-138](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/agent-loop/src/agent.ts)
- 回合（turn/step）流程的权威描述：`turn/start → agent/pre-step → step/start → agent/request → llm/stream → assistant/message → tool/call → tools/pre-execute|execute|post-execute → tool/result → step/end → agent/turn-stopping → turn/end` — [docs/architecture.md:79-106](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)

**8. 其他入口复用同一条链**
- Desktop Host 直接 `import { runProfile } from '@deepseek-ai/dsh/profile-boot'`，并传入 `resolvedProfile: { profile, installAnchor }` — [apps/desktop-host/src/index.ts:6,25-28](/Users/bytedance/codes/open-source/deepseek-harness/apps/desktop-host/src/index.ts)
- "Electron starts the private Desktop Host in Electron Node mode. The Host invokes the shared CLI profile runner and complete Web application… Node IPC carries boot injections, readiness, fatal errors, and shutdown" — [docs/architecture.md:51-53](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)
- 规则："Only `dsh` profiles launch supported Node apps; package bins, demos, and public SDK argv escapes are forbidden" — [AGENTS.md:13](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)；Python SDK 同样启动 `dsh --profile sdk` — [docs/architecture.md:41-47](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)

### Inferences
- **设计要点 1：launcher 很薄，应用全部是插件。** launcher 只做五件事：选 profile、叠 patch、提供宿主事实（profileContext、启动环境、cmdline、appExit、appReady）、托管信号与退出、审计启动失败。"headless 一次性任务"、"Web 服务器"、"SDK JSON-RPC 服务器"都不是 launcher 的分支，而是 bundle 插入的普通插件行，它们通过 `inject: ['cmdlineArgs']` 取得参数。学习动作：对照 `headless/cordis.patch.yml` 和 `web-app/cordis.patch.yml` 开头的 `webStartup` 注释（[packages/bundle/web-app/cordis.patch.yml:8-13](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/web-app/cordis.patch.yml)），会发现两种模式的"启动器"结构完全相同。
- **设计要点 2：启动顺序由依赖声明决定，不由代码顺序决定。** 从 headless runner 的 `inject` 链（`cmdlineArgs → headlessStartup → runner`）和 AgentLoop 的 `static inject` 可以看出，激活顺序完全由服务可用性推导。base patch 明确写了 "Row order carries no load semantics"。学习动作：画一张 headless 启动时的服务依赖 DAG（cmdlineArgs → headlessStartup；llm/session/tools/systemPrompt/sessionProjections → agentLoop → agents.setFactory → headless-runner.create）。
- **设计要点 3：失败要显式且能定位。** `boot()` 区分两个阶段的失败标签，固定 include id 让诊断稳定，用 `auditStartupEntries` 汇总失败行，`installFailLoud` 兜底，对应 AGENTS.md 的 "Misconfiguration fails loud"。
- headless runner 在创建 Agent 前要 `await loader.await()`，说明 Loader 中的兄弟行是**并发**挂载的。想要"整棵树都就绪"，必须显式等待，这是"服务就绪 ≠ 应用就绪"的一个实例。

### Gaps
- 没有展开 `createRuntimeResolution`、`readProfilePatches` 和 `prepareProfilePatches`（兼容性预检）的内部实现，以及 `PluginPackages` 如何拦截裸包名解析（`profile-resolution/` 目录）。
- web profile 中 `webStartup → webserver → frontend-static → client roster` 的完整链路没有逐行追踪。

---

## Q3. Cordis 怎样充当骨架？（服务、事件、DI、生命周期、作用域）

### Takeaway
Cordis 在 dsh 里的位置相当于操作系统内核：**Context 是服务仓库（DI 容器），Fiber 是插件生命周期与副作用的所有者，`inject` 声明依赖并决定激活顺序，typed events（emit/waterfall/parallel/serial/bail）是所有扩展点，Loader/Include 把 YAML 行变成插件树，isolate/group 为 preset 提供独立的服务领域。** dsh 在这套机制上加了一层"per-agent scope"（`agent.ctx`），让工具、提示段、监听器既能全局生效，也能只对一个 Agent 可见，并跟随该 Agent 的生命周期一起回收。连 agent loop 本身也只是一个插件。

### Cited Findings
- 架构总纲："Every part of the product is a plugin, including the model adapter, the tool registry, the session log, and the agent loop itself, so each is replaceable from configuration… There is no privileged core to patch: you extend dsh by mounting a plugin beside the others, and registrations are effects that unwind when their plugin unloads." — [docs/architecture.md:9-11](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)
- Cordis 五个核心观念：插件（函数 + `inject`/`apply`，或 `Service` 子类）、"A context is a repository of services… other plugins find services via key instead of importing a concrete implementation"、"Declare service dependency via `inject`… load order is expressed through service requirements rather than manual boot sequencing"、typed events 的五种派发模式、"Registrations are reversible effects" — [docs/cordis-primer.md:7-13](/Users/bytedance/codes/open-source/deepseek-harness/docs/cordis-primer.md)
- 派发模式表（emit / waterfall / parallel / serial / bail：是否 await、顺序、有无返回值），以及 "The dispatch mode is part of the event's public contract"，新事件必须带 `@mode` 标签 — [docs/cordis-primer.md:15-27](/Users/bytedance/codes/open-source/deepseek-harness/docs/cordis-primer.md)
- waterfall 是"around-middleware"，"Call `next()` to delegate… return without `next()` to short-circuit" — [docs/cordis-primer.md:29-35](/Users/bytedance/codes/open-source/deepseek-harness/docs/cordis-primer.md)；AGENTS.md 把它升格为硬规则："Waterfall listeners MUST call `next()`" — [AGENTS.md:133](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)
- Loader 配置语义：`!!js` 表达式只允许出现在 `config` 和 `disabled` 中；`config` 在 "after declared injections activate, against that plugin context" 时求值，`disabled` 在每次挂载决策时针对 loader context 求值 — [docs/cordis-primer.md:37-39](/Users/bytedance/codes/open-source/deepseek-harness/docs/cordis-primer.md)；[AGENTS.md:124](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)
- 事件分三个域："**Session events** are durable facts appended to the log… **Agent events** (`agent/*`) carry a live `Agent`… **Capability events** attach policy and adapters to a seam (`fs/*`, `tools/*`, `telemetry/*`) without importing the loop"；"Events are the extension points, and picking the right domain is the first decision in most changes" — [docs/architecture.md:67-77](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)
- "Where new behavior goes" 表把每类需求映射到一个服务或事件扩展点，例如 "Add a model provider → register its adapter on `ctx.llm`"、"Give one session a different capability set → compose an agent preset; a service row there needs an `isolate` realm"、"Scope a registration to one agent → use that agent's `agent.ctx`" — [docs/architecture.md:138-163](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)
- Cordis API 参考按五个面组织：`context.md`（`ctx.extend`、`ctx.isolate(name,label)`、`ctx.intercept`、`ctx.get/set/provide/accessor/mixin`）、`fiber.md`（`ctx.effect`、`fiber.state/dispose/await/restart/update`）、`registry.md`（`ctx.inject(deps, cb)`、`ctx.plugin`）、`service.md`（`Service.init/check/config/invoke/extend/tracker/resolveConfig`）、`events.md` — `docs/cordis-api/*.md` 的标题（用 grep 列出）
- `ctx.isolate`："Create a child context with an independent service scope for `name`… a different implementation can be provided without affecting the parent scope. Passing the same `label` to two `isolate()` calls joins their scopes." — [docs/cordis-api/context.md:39-66](/Users/bytedance/codes/open-source/deepseek-harness/docs/cordis-api/context.md)
- 可选服务的读取规范："Optional services use `ctx.get(name)`. Reserve `ctx.<name>` for declared injections; the property proxy is topology-sensitive" — [packages/AGENTS.md:6](/Users/bytedance/codes/open-source/deepseek-harness/packages/AGENTS.md)。实例：headless runner 用 `ctx.get('appExit')` 读取 launcher 的宿主值 — [packages/bundle/headless/src/index.ts:412-414](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/headless/src/index.ts)
- per-agent scope（dsh 自己加的一层）："a contribution (tool, prompt section, variable, restriction, listener) is either *global*… or *scoped*… Two levels, flat"；"**agent context (`agent.ctx`)** — registrations through it are scope-visible AND scope-lifetime (one fact drives both)"；另有 shadowing（most-specific-wins）、restriction（`tools.restrict`）、setup window（"Setup registers; it never drives the agent"）、lineage（"never affects visibility"） — [docs/glossary.md](/Users/bytedance/codes/open-source/deepseek-harness/docs/glossary.md)（`## agent-scope` 段）
- scope 原语是库而不是服务：`ScopeKey = object`（"The shipped loop uses the live `Agent` object as its own key"）、`Scoped<T>` 是派发载体、`Scope { ctx, rawDispose, dispose }` — [docs/subsystems/scope.md:5-40](/Users/bytedance/codes/open-source/deepseek-harness/docs/subsystems/scope.md)；导出 `createScope/scopeOf/scopeTarget/bindScopeParent` — [packages/core/scope/src/index.ts:15,27,105,137,154,170](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/scope/src/index.ts)
- **vendored 并加固的 Cordis**：本地修改日志中与架构相关的条目包括：#6 `fiber.ts` 生命周期加固（重入 dispose、UNLOADING 时拒绝新建 effect 等）；#11 导出 `applyEntryPatches`，"so `dsh --dump-config` composes and prints exactly what the include would mount"，并修复"inserted rows silently unpatchable"；#15 Loader 配置延迟解析（"resolving it through `internal/config` only after declared injections are active"）；#18 `disabled` 的 `!!js` 插值；#22 volatile config（配置只改 volatile 字段时不重新挂载）— [vendor/README.md:38,43,47,50,57](/Users/bytedance/codes/open-source/deepseek-harness/vendor/README.md)
- 能力缝（seam）："A **seam** is a swappable capability with three roles: a **Service Definition**… a **Service Provider**… and a **Consumer**… one role alone is not a seam"；"Filesystem and subprocess providers share one execution world, so pointing them at a remote sandbox moves Bash, PTY, and LSP with them, with no provider forks" — [docs/architecture.md:130-134](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)；术语表规定 Service Definition 必须是 "the Cordis `Service`… never a TypeScript `interface`" — [docs/glossary.md](/Users/bytedance/codes/open-source/deepseek-harness/docs/glossary.md)（`## capability-seam`）

### Inferences
- **Cordis 在 dsh 中承担的五个架构职责**（建议在学习计划里作为第一主题）：
  1. **DI / 服务定位**：`ctx.<key>` 加 declaration merging，按接口编程（例：headless runner 只认识 `ctx.agents`，不认识 agent-loop）。
  2. **激活调度**：`inject` 代替手写启动顺序（Q2）。
  3. **扩展点总线**：typed events 加五种派发语义，事件的派发模式本身就是契约。
  4. **可逆副作用与 HMR**：所有注册都是 effect，卸载时自动回滚，所以 HMR、插件管理器的启停、配置热更新都可以成立。
  5. **组合即配置**：Loader/Include/patch 让"产品是什么"变成数据（YAML 行），并且用户可以逐行覆盖。
- **dsh 在 Cordis 之上的增量**：(a) per-agent scope（全局与 Agent 两级，可见性与生命周期由同一个事实驱动）；(b) capability seam 三角色纪律；(c) profile/bundle 分层 patch；(d) typert（把 Cordis 服务方法变成类型化的远程调用，见 Q4）；(e) 对 vendored Cordis 的加固与延迟配置解析。
- 学习动作：读 `docs/cordis-primer.md`（45 行）→ `docs/cordis-api/registry.md` 与 `fiber.md` → 用"ctx key、inject、注册了哪些 effect"三个问题去读 `AgentRegistry` 和 `AgentLoop` 的构造函数 → 再读 `docs/glossary.md` 的 agent-scope 段。插件编写练习已有报告覆盖，不必重复。

### Gaps
- `docs/cordis-api/events.md` 和 `inherited.md` 的全文没有逐条读，只确认了它们的存在和标题。
- `ctx.isolate` 在 preset 中的具体用法（`packages/preset/*` 如何为每个 Agent 建立隔离领域）没有追踪源码，只引用了 architecture.md 的一句话和 `mountRootInclude` 对 group builtin 的注释。

---

## Q4. Host / Client 怎样划分？什么代码运行在哪一侧？

### Takeaway
dsh 有**两个都运行 Cordis 的世界**：Host（Node 进程，运行 Agent、工具、会话、Web 服务器）和 Client（浏览器中的 Cordis 应用，运行 UI 插件）。两边都对 `Context` 做 declaration merge，而且用了相同的 key（例如 `sessions`、`loader`）但服务不同，因此 TypeScript 必须拆成 `tsconfig.host.json` 和 `tsconfig.client.json` 两个互不可见的程序。两边通过 Connection 加 Typert 生成的 Remote 方法和流通信。Client 插件和 Host 插件写在同一份 `cordis.yml` 里，带 `dsh.client` 声明的行会被 Host 扫描进 `window.__DSH_BOOT__`，交给浏览器端同一个 vendored Loader 挂载。

### Cited Findings
- 根 `tsconfig.json` 是纯 solution：`files: []`，只引用 host 和 client 两个 aggregate；注释写道 "keeps it program-less, so the host/client cordis Context merges never meet… NEVER flatten this solution into a single ts.Program" — [tsconfig.json](/Users/bytedance/codes/open-source/deepseek-harness/tsconfig.json)（全文注释）
- `tsconfig.host.json` 开头注释："Host aggregate… packages/client type-checks in tsconfig.client.json: the two sides merge cordis Context under the same keys, one program cannot see both" — [tsconfig.host.json:1-4](/Users/bytedance/codes/open-source/deepseek-harness/tsconfig.host.json)
- `tsconfig.client.json` 开头注释："Split from the host aggregate because both sides merge cordis Context under the same keys (sessions, loader) with different services; shared leaves (session/llm/tools/...) build once and are referenced by both programs" — [tsconfig.client.json:1-6](/Users/bytedance/codes/open-source/deepseek-harness/tsconfig.client.json)
- 开发文档中的正式定义：表格列出 `tsconfig.json`、`tsconfig.host.json`、`tsconfig.client.json`、`tsconfig.base.json`、`tsconfig.base.client.json` 各自的角色；三个共享叶子包是 `host/webserver`、`compaction/compaction`、`typert/registry`；六个包拆成 host/client 两套 tsconfig（`api/remotes`、`api/gateway`、`api/session-controller`、`api/workspace-controller`、`client/connection`、`session-query/session-log-export`）；"Having both a Node loader entry and a browser entry is not a reason to split a package" — [docs/development.md:57-75](/Users/bytedance/codes/open-source/deepseek-harness/docs/development.md)
- 构建顺序：`tsc -b tsconfig.host.json → tsdown host → desktop bundle → tsc -b tsconfig.client.json → tsdown client → build:web` — [docs/development.md:77-86](/Users/bytedance/codes/open-source/deepseek-harness/docs/development.md)；对应根脚本 `build:lib:host` 和 `build:lib:client` — [package.json:24-26](/Users/bytedance/codes/open-source/deepseek-harness/package.json)
- AGENTS.md 中的规则："**Keep compiler faces explicit.** A package with both Host and Client programs exposes face-specific leaf configs and a solution-only root; repo-wide programs seed a face config, never the root solution"，以及 "**Source plane vs artifact plane, never mixed.**" — [AGENTS.md:144-145](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)
- Web Client 分层表：Host application（权威状态、持久化、流的生产）→ Transport and API assembly（`client/connection`、`api/gateway`、`api/remotes`）→ Client models（`api/*-controller/client`，不依赖 React 的镜像）→ UI adapters → Conversation data → Composition and rendering（slots、renderer）。"The dependency direction is Host state → Remote transport → Client model → UI adapter → Conversation or presentation → Slots → React… A presentation component never receives Cordis `ctx`" — [docs/subsystems/web-client.md:9-20](/Users/bytedance/codes/open-source/deepseek-harness/docs/subsystems/web-client.md)
- 浏览器端启动："The Host writes the composed `WebBootGraph` to `window.__DSH_BOOT__`… The Web boot kernel creates the module system, prefetches `immediately` entries, mounts the vendored Cordis Loader, and creates every graph entry. Cordis service injection determines activation" — [docs/subsystems/web-client.md:22-26](/Users/bytedance/codes/open-source/deepseek-harness/docs/subsystems/web-client.md)
- Remote 通信："Host business services annotate callable methods with Typert Remote decorators. Host generation emits strict descriptors, runtime codecs, declaration merges… mounts concrete methods under `ctx.remote.<namespace>` and Session-scoped `agentCtx.remote.<namespace>`" — [docs/subsystems/web-client.md:28-34](/Users/bytedance/codes/open-source/deepseek-harness/docs/subsystems/web-client.md)。实例：`ctx.pluginManager` 的方法都带 `@Remote` 装饰器 — [docs/subsystems/boot.md:96-178](/Users/bytedance/codes/open-source/deepseek-harness/docs/subsystems/boot.md)
- 决策笔记："The browser client runs the same cordis plugin mechanism… the module system owns module identity and bytes — how code arrives, registers, and becomes an exports; the Loader owns plugin lifecycle"；"The governance code is byte-identical to the host side, per vendor policy"；"a package declares `dsh.client` once, the host scans the declaration into the boot graph, and the same Loader semantics govern entries on both sides" — [.agents/notes/implemented/architecture/2026-07-23-client-plugin-loading-model.md](/Users/bytedance/codes/open-source/deepseek-harness/.agents/notes/implemented/architecture/2026-07-23-client-plugin-loading-model.md)（Problem / Decision 段）
- web-app bundle 中 Host 行和 Client 行混在同一个 patch 里："`dsh.client` rows are the browser roster the modules node half scans into window.__DSH_BOOT__; the modules row is simultaneously a host row" — [packages/bundle/web-app/cordis.patch.yml:40-43](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/web-app/cordis.patch.yml)；例如同一个 patch 里有 `@deepseek-ai/dsh-api-session-controller`（:121-122）和 `@deepseek-ai/dsh-client-ui-open-in-app`（:88-89）
- `host/` 组：webserver（`ctx.webServer`）、frontend-static（SPA dist）、directory-picker 系列、open-in-app、plugin-inventory、product-telemetry-otel — [packages/host/README.md](/Users/bytedance/codes/open-source/deepseek-harness/packages/host/README.md)（Packages 表）；`client/` 组的内核包有 `web`（启动浏览器壳）、`modules`（`ctx.modules`）、`connection`（`ctx.connection`）、`ui-renderer`、`ui-slots` 等 — [packages/client/README.md](/Users/bytedance/codes/open-source/deepseek-harness/packages/client/README.md)（Packages 表）
- Desktop 形态："The window immediately loads packaged Web assets and waits for boot injections before activating client plugins in the same document. Web owns RPC and streams" — [docs/architecture.md:53](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)

### Inferences
- 运行位置速查：
  - **Host（Node）**：launcher、Loader、全部 core（agent-loop、session、tools、system-prompt、llm）、工具实现（shell、fs、sandbox、subprocess）、持久化、settings/credentials、webserver、`api/*` 的 Host 面、typert registry 与 gateway。
  - **Client（浏览器 / Electron 渲染进程）**：`client/*` 的 `ui-*` 插件、modules、connection、`api/*` 的 Client 面（Client models）、slots 与 React 渲染。
  - **共享**：类型与词汇（session、llm、tools 的类型叶子），以及三个共享叶子包。
  - **跨进程**：Python SDK、TS SDK、ACP 通过 stdio JSON-RPC 驱动 `dsh --profile sdk/acp`；Electron 主进程通过 Node IPC 驱动 desktop-host。
- 设计要点："两边都是 Cordis、同一个 Loader、同一份 YAML"是 dsh 最有辨识度的选择。UI 插件也能热插拔、能被 patch 覆盖、能按服务依赖激活。代价是要维护两个 TS 程序，并在浏览器里自建一个模块系统（`ClientModuleSystem`）去填补 Node 模块系统缺失的位置。
- 学习动作：读 `docs/development.md` 的 TypeScript project layout 段 → `docs/subsystems/web-client.md` 前 40 行 → 上述决策笔记 → 在 `packages/bundle/web-app/cordis.patch.yml` 里把行分成 host 行和 `dsh.client` 行两类。

### Gaps
- 没有阅读 `packages/client/web`（浏览器启动内核）和 `packages/client/modules` 的源码，也没有阅读 Host 侧扫描 `dsh.client` 的实现位置。
- 没有读 `docs/api-gateway.md`，Typert 生成流程的细节只引用了 web-client.md 与 typert.md 的概述。

---

## Q5. 仓库自带文档对预期架构和设计原则怎么说？（关键原话）

### Takeaway
仓库对架构的表态很一致，可以归纳为八条原则：**一切皆插件、没有特权核心；注册即 effect；用插件扩展而不改 loop；能力缝三角色；模型可见的输入必须写入日志；包边界上显式优于隐式；配置错误要大声失败；只通过 profile 启动应用**。此外还有一组工程纪律：类型化事件加派发模式契约、品牌化 id、Host/Client 编译面分离、文档与代码同提交、破坏性变更必须写升级指南。

### Cited Findings
- README：dsh "构建于**一切皆插件**的架构之上，由 Cordis 驱动，其设计参见论文 _A Programming Paradigm for Spatiotemporal Composability_"；引用标题为 "DeepSeek Harness: Everything is a Plugin" — [README.zh.md:7,83-88](/Users/bytedance/codes/open-source/deepseek-harness/README.zh.md)
- AGENTS.md 开篇："DeepSeek Harness is an all-plugin Cordis agent harness. Read docs/architecture.md before changing `packages/`" — [AGENTS.md:3](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)（`CLAUDE.md` 是指向 `AGENTS.md` 的符号链接，见 `ls -la` 与 [AGENTS.md:177](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)）
- 核心约定（[AGENTS.md:130-145](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)）：
  - "**Registrations are effects**: every contribution goes through `ctx.effect()` / `ctx.on()`; a registry's `register()` returns the disposer."（:130）
  - "**Typed events use declaration merging** and merge-extensible maps. Event JSDoc needs `@mode`…"（:131）
  - "**Model-visible ⟺ logged**: anything that reaches a model request must be reconstructable from the session log"（:134）
  - "**Plugins, not loop changes**: new behavior goes on documented extension points; changing `agent-loop` requires updating docs/architecture.md."（:135）
  - "**A capability seam comprises Service Definition / Service Provider / Consumer roles.** It is complete, never one role"（:136）
  - "**Explicit > implicit at package boundaries**: defaulting is an explicit `resolve(request): Spec` step… never a hidden `?? default` inside `run()`"（:138）
  - "**No hardcoded tunables in plugins**: deployment-varying choices are validated `Config` fields changeable from cordis.yml"（:139）
  - "**Misconfiguration fails loud** at load…; never silently skip a missing referent."（:140）
  - "**Opaque cross-boundary ids are branded** (`Branded<B>`)"（:141）
  - "**Trust TypeScript at typed same-process boundaries**… validate at parser/config, queued, model/tool JSON, durable/file, worker, process, and wire boundaries."（:142）
- Pre-stable 与持久化："Public APIs are pre-stable; update every consumer"；已发布的会话格式只允许通过"adjacent migration"演进，"never move, overwrite, or delete committed generations"；"Record each externally perceptible breaking change immediately in an upgrade guide" — [AGENTS.md:5-11](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)。`docs/upgrade-guide/` 目前按版本分为 `v0.1.7-rc.2`、`v0.2.0-rc.2`、`v0.2.1-alpha.1`（例如 `experimental-package-composition`、`plugin-option-placement`、`working-directory`、`new-session-generations` 等条目）— `ls docs/upgrade-guide/*`
- packages 级约定（[packages/AGENTS.md:5-17](/Users/bytedance/codes/open-source/deepseek-harness/packages/AGENTS.md)）：
  - "service packages default-export their service class; function plugins named-export `name` / `inject` / `Config` / `apply`"（:5）
  - "Product-visible plugins require a non-unit REAL-composition test… Boot test-only `cordis.yml` through the Loader"（:7）
  - "**Design Service Definitions for all current Consumers.** … do not let one Consumer dictate the service contract"（:10）
  - "**Enforce a decision in the operation that makes it.** Schema omission, prompt filtering, facades… are not enforcement"（:14）
  - "**Publish state only at its commit point.** … derive caches, prompts, UI echoes, replay, and query views from one authoritative source."（:15）
  - "**Registry contributions prove disposal** through the HMR-safety test"（:17）
- architecture.md 中关于会话日志的原则："The session log is the source of the context the model sees. `deriveMessages()` projects model history from it… Fork, resume, transcripts, telemetry, and persistence all derive from these durable settlements" 以及 "**Model-visible means logged.**" — [docs/architecture.md:118-124](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)
- 关于 profile 与 bundle："A **bundle** is a distribution format for Cordis config rows and the code they mount, so whatever it inserts stays patchable by the layers above it"；"Any row it prints can be replaced by a patch of your own." — [docs/architecture.md:13-37](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)
- 子系统文档采用"人写的说明 + 由源码生成的 Cordis API 段落"模式（`<!-- BEGIN GENERATED cordis-surface (gen-cordis-catalog.ts) -->`），并由 `verify-cordis-catalog` 保证新鲜度 — [docs/subsystems/boot.md:21-27](/Users/bytedance/codes/open-source/deepseek-harness/docs/subsystems/boot.md)
- 决策记录的存放处：`.agents/notes/implemented/architecture/` 下有 459 个文件（含中英双语与 i18n yaml），其中与总体架构相关的有 `2026-06-13-capability-seams`、`2026-07-15-agent-initiator-scope`、`2026-07-23-client-plugin-loading-model`、`2026-08-02-typert-remote-method-calls`、`2026-08-05-profile-plugin-bundles`、`2026-08-10-host-plane-ownership-after-presets`、`2026-08-19-session-projection-mandatory-seam` — `ls .agents/notes/implemented/architecture`

### Inferences
- 这些原则可以归成三组，作为学习计划里"设计精髓"的主线：
  1. **组合性**（一切皆插件、注册即 effect、插件优先于修改 loop、seam 三角色、bundle 可 patch）：保证产品的每一部分都可以替换、卸载和热重载。
  2. **可重建性**（模型可见即入日志、只在提交点发布状态、单一权威来源、会话格式只做相邻迁移）：保证 fork、resume、回放、遥测和 UI 都从同一份日志推导。
  3. **显式性**（配置错误大声失败、包边界显式 resolve、不硬编码可调参数、品牌化 id、只在真实边界做校验、在做出决策的操作里执行它）：让组合出错时能定位，并让策略无法被绕过。
- 这个仓库用大量 gate 脚本（`verify-*`、`gen-* --check`）把原则变成可执行的检查，"在 gate 中强制约定"本身也是值得学习的工程实践。

### Gaps
- 没有逐篇阅读 `docs/upgrade-guide/*` 的内容，只列出了目录名，不能断言每次破坏性变更背后的架构原因。
- 没有读 `docs/capability-seams.md`（692 行）全文和 `docs/defensive-patterns.md`。
- git 历史有 21,404 个提交（`git log --oneline | wc -l`），按关键词筛选到的最近提交多为局部修复，例如 `b173f3e2a2 revert(plugin): drop preset-scoped profile patches; ship optional tools as global Host rows`。重大架构决策更适合从 `.agents/notes/implemented/architecture/` 的日期序列中追溯，本次没有逐篇阅读。

---

## Q6. 学习者最好从哪 10–15 个文件入手？按什么顺序？

### Takeaway
推荐顺序是**先读原则和地图，再顺着一次真实启动走到 Agent 循环，最后看 scope 和 Host/Client 两个世界**。下面 15 项中，前 4 项讲"为什么"，第 5–12 项是一条连续调用链，第 13–15 项讲横切机制。

### Cited Findings（每一项都对应上文已经核实过的文件和行号）
1. [README.zh.md](/Users/bytedance/codes/open-source/deepseek-harness/README.zh.md)（:7）和 [AGENTS.md](/Users/bytedance/codes/open-source/deepseek-harness/AGENTS.md)（:3,13,126-145）：建立"一切皆插件"和八条原则的印象。**动作**：把 :130-145 抄成自己的原则清单。
2. [docs/architecture.md](/Users/bytedance/codes/open-source/deepseek-harness/docs/architecture.md)（165 行，全读）：Cordis 定位、profile/bundle、核心包表、事件三域、turn flow、"Where new behavior goes"。**动作**：运行 `pnpm dsh --profile web --dump-config`（:34）。
3. [docs/cordis-primer.md](/Users/bytedance/codes/open-source/deepseek-harness/docs/cordis-primer.md)（45 行），然后读 [docs/cordis-api/registry.md](/Users/bytedance/codes/open-source/deepseek-harness/docs/cordis-api/registry.md) 和 [fiber.md](/Users/bytedance/codes/open-source/deepseek-harness/docs/cordis-api/fiber.md)：五个观念、派发模式、waterfall 的 `next()`。
4. [docs/glossary.md](/Users/bytedance/codes/open-source/deepseek-harness/docs/glossary.md)：只读 capability-seam 和 agent-scope 两段，这是 dsh 自己的两个核心概念。
5. [apps/cli/src/bin.ts](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/bin.ts)（78 行）：四种模式的分派。
6. [apps/cli/src/args.ts:1-80](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/args.ts)：launcher 只解析自己的参数，其余交给插件树。
7. [apps/cli/src/profile-boot.ts](/Users/bytedance/codes/open-source/deepseek-harness/apps/cli/src/profile-boot.ts)（326 行，重点 :167-173、:197-209、:244-326）：空根配置、patch 层、宿主值、信号、appReady。
8. [packages/boot/app-boot/src/index.ts:540-587, 944-1041](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/src/index.ts)：`mountRootInclude` 和 `boot()`。
9. [packages/boot/app-boot/src/profile.ts:179-195](/Users/bytedance/codes/open-source/deepseek-harness/packages/boot/app-boot/src/profile.ts) 和 [packages/bundle/base/cordis.patch.yml](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/base/cordis.patch.yml)（517 行，先读 :1-15 的头注释，再扫一遍行 id）：产品是怎样用数据组合出来的。
10. [packages/bundle/headless/cordis.patch.yml](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/headless/cordis.patch.yml)（33 行）、[headless/src/startup.ts](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/headless/src/startup.ts)、[headless/src/index.ts:304-420](/Users/bytedance/codes/open-source/deepseek-harness/packages/bundle/headless/src/index.ts)：最小的"应用插件"示例，演示一次任务从参数到 `agents.create` 再到 `followup` 的过程。
11. [packages/core/agent/src/index.ts:160-330](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/agent/src/index.ts)：`AgentFactory` 与 `AgentRegistry`，即契约和实现的分离。
12. [packages/core/agent-loop/src/index.ts:341-391, 596-612](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/agent-loop/src/index.ts) 和 [agent.ts:122-138](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/agent-loop/src/agent.ts)：默认驱动如何通过 `setFactory` 接管创建，并为每个 Agent 建立 scope。之后对照 [docs/agent-lifecycle.md](/Users/bytedance/codes/open-source/deepseek-harness/docs/agent-lifecycle.md)（91 行时序图）。
13. [docs/subsystems/scope.md](/Users/bytedance/codes/open-source/deepseek-harness/docs/subsystems/scope.md)（59 行）和 [packages/core/scope/src/index.ts](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/scope/src/index.ts)：per-agent 注册原语。
14. [docs/development.md:57-86](/Users/bytedance/codes/open-source/deepseek-harness/docs/development.md) 和 [docs/subsystems/web-client.md:1-40](/Users/bytedance/codes/open-source/deepseek-harness/docs/subsystems/web-client.md)：Host/Client 两个世界与 Remote 层。
15. [vendor/README.md:29-60](/Users/bytedance/codes/open-source/deepseek-harness/vendor/README.md)（Local modifications）：dsh 为了让 Cordis 胜任产品骨架改了哪些地方（生命周期加固、延迟配置、patch 语义、volatile config）。

### Inferences
- 建议的实践练习（每个都对应一个设计要点）：
  - **组合即配置**：写一个 `--patch my.yml`，把 base 中某个工具行（如 `tool-web`）设为 `disabled: true`，用 `--dump-config` 对比前后差异，再用 headless 跑一次任务，观察模型可用的工具集是否变化。
  - **启动由依赖驱动**：把第 10 项中 `headless-runner` 的 `inject` 链画成 DAG，然后思考：如果 base 里没有 `agent-loop` 行会怎样？（答案见 `NO_FACTORY_MESSAGE`，[agent/src/index.ts:206](/Users/bytedance/codes/open-source/deepseek-harness/packages/core/agent/src/index.ts)。）
  - **插件优先于修改 loop**：从 architecture.md:142-163 的表中挑一行（例如 "Intercept a request… use its `agent/*` or `tools/*` event"），写一个只监听 `tools/pre-execute` waterfall 并调用 `next()` 的观察插件。插件写法参考已有报告，不必重学。
  - **Host/Client**：在 `web-app/cordis.patch.yml` 里标出所有 `dsh-client-*` 和 `dsh-api-*` 行，说明它们各自运行在哪一侧。
- 学习顺序的理由：第 5–12 项正好是 `dsh --profile headless "task"` 的真实调用路径，读完就能把"框架、组合、主干"三层串起来。之后再读 scope 和 Host/Client，这两项是 dsh 相对普通 Cordis 应用最独特的增量。

### Gaps
- 这份清单没有包含 `core/session`、`core/tools`、`llm` 等子系统的入口文件。按任务范围，它们属于后续子系统深挖，不属于总体架构。
