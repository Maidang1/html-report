---
title: 五周读透 dsh：顺着事件日志学 agent 设计
kicker: 学习计划
deck: dsh 的设计可以压成一句话：只追加的会话事件日志是唯一的真相源，loop、模型适配器、工具、压缩、UI、SDK 都是可替换的 Cordis 插件，它们要么往日志里写事实，要么从日志里推导视图。本文按“骨架 → 心脏 → 记忆 → 手脚 → 外壳”排成五周，每周配源码对照、带行号的阅读清单、动手练习和自测题，最后是两个结业项目和一张“文档与代码对不上”的清单。
meta:
  - deepseek-harness @ d743267388（0.2.1-alpha.2）
  - 五周计划 + 结业项目
  - 源码与说明左右对照
footer: 来源：本地仓库 deepseek-harness，提交 d743267388（release-0.2.1-alpha.2 合并提交，根 package.json 版本 0.2.1-alpha.2）。标“仓库原文”的代码按行号原样摘录，JSONL 快照每行截断到 200 字符；标“示意（未运行）”的代码是本文写的，没有运行。练习里的命令根据仓库配置推断，没有实际跑过。配套的三篇插件文章基于另一个提交（4b399c3），行号和本文不同。
index: index.html
updated: 2026-11-24
created: 2026-11-24 23:13
---

dsh（DeepSeek Harness）的源码量很大：几十个包、九层结构、上百份设计笔记。直接从目录树读下去很容易迷路。这份计划换一个读法：先记住它最核心的一条纪律，**请求每一步都从只追加的会话日志重新推导，绝不从内存里的对话状态拼出来**，然后每周带着这条纪律去读一个子系统，看它怎样兑现这条纪律、又为此付出了什么代价。

每一节对应一周。左边讲这周要看懂什么，右边是对应的真实源码；节末是阅读清单、练习和自测题。所有路径相对仓库根目录，行号对应提交 `d743267388`，换了版本会漂移，打开文件后先 grep 函数名再定位。插件的具体写法已经有三篇配套文章，本文不重复：[给 dsh 写插件](dsh_plugin_guide.html)、[dsh 插件的生命周期与副作用](dsh_lifecycle_and_effects.html)、[dsh 的服务、事件、配置与插件实战](dsh_services_events_config_plugin.html)。

- **第 1 周 · 骨架**：Cordis 与“组合即配置”，启动器为什么只有薄薄一层
- **第 2 周 · 心脏**：约 1,000 行的 ReAct 循环（`agent.ts` 705 行 + `tool-calls.ts` 290 行）和 LLM 接缝
- **第 3 周 · 记忆**：上下文、前缀缓存、压缩、持久化，全都只是日志变换
- **第 4 周 · 手脚**：工具管线，以及“默认进沙箱，例外才审批”
- **第 5 周 · 外壳**：SDK、ACP、Web 只是日志的投影，录制快照把 agent 当确定性程序测
- **结业**：写一个替换 seam 的插件，再把一份快照从 JSONL 追到代码

## 八条设计精髓：每条都能在代码里指认

动手读代码之前先记住下面八条。读每个文件时都问自己一句：这里在兑现哪一条？

| # | 精髓 | 代码里的证据 | 主要在第几周学 |
|---|---|---|---|
| 1 | **日志即真相：模型可见 ⟺ 已写入日志。** 请求从日志推导出来，冻结后才发出 | `AGENTS.md:134`；`docs/architecture.md:118-124`；`buildRequest` 冻结 `session.deriveMessages()`（`packages/core/agent-loop/src/agent.ts:616-704`） | 2、3 |
| 2 | **一切皆插件，没有特权核心，连 loop 都能替换** | `docs/architecture.md:9-11`；`AgentFactory` 契约（`packages/core/agent/src/index.ts:165-206`）；`ctx.agents.setFactory(this)`（`packages/core/agent-loop/src/index.ts:388`） | 1 |
| 3 | **注册即 effect，组合即配置。** 产品是一叠 YAML 补丁，激活顺序由服务依赖推导 | `AGENTS.md:130`；`packages/bundle/base/cordis.patch.yml:1-15`；空根配置（`apps/cli/src/profile-boot.ts:80-85`） | 1 |
| 4 | **loop 极小且不含策略：四个钩子加三个 inbox 动词** | inbox 动词（`agent.ts:154-173`）；钩子签名（`packages/core/agent/src/runtime-types.ts:320,337,353,381`）；没有 `maxSteps` | 2 |
| 5 | **错误即数据，各项事实分开报告** | adapter 异常变成 `finish` chunk（`packages/llm/llm/src/index.ts:1160-1169`）；`ShellRunResult` 的 `timedOut`/`aborted`/`exitCode` 互相独立；runner 失败与沙箱拒绝分开分类（`docs/subsystems/sandbox.md:112-150`） | 2、4 |
| 6 | **前缀不可变，变化追加在尾部**，整套设计照顾 DeepSeek 前缀缓存 | 324 个包 README 带必填的 “KV Cache effect” 小节；`runtime-context.ts:88-103`；node 0 受保护（`packages/core/session/src/surface.ts:493,539`） | 3 |
| 7 | **遇到未知一律关闭（fail closed），权限只给一次** | `escalation.ts:171-208`；`never` 一律拒绝（`docs/subsystems/approval.md:27-45`）；`isConcurrencySafe` 只认精确的 `true`；无沙箱后端就失败 | 4 |
| 8 | **规则写成门禁，理由写进笔记，流程写成 skill** | 约 70 个 `verify-*` / `gen-* --check` 脚本；`.agents/notes/README.md:9-45`；`docs/postmortem/README.md:5-11` | 5 |

### 八条之间有因果：第 1 条是根

这八条不是并列的。请求每一步都从 `session.deriveMessages()` 重建，所以压缩、恢复、分叉、回放、子 agent 播种都只是日志变换，loop 本身不用知道这些功能存在，第 4 条“极小的 loop”由此成立。第 6 条是第 1 条撞上 DeepSeek 前缀缓存的结果：请求既然是日志的投影，只要日志前缀不被改写，provider 缓存就自然命中。

第 2、3 条让每个功能都能单独装卸，第 5、7 条让装卸之后出错时还能说清楚到底哪里错，第 8 条让这些规则不靠人记住。读的时候还要分清“哪些是 Cordis 给的、哪些是 dsh 自己加的”：DI、`inject` 调度、五种事件派发模式、可逆 effect、Loader/Include 来自 Cordis；per-agent scope、capability seam 的三角色纪律、profile/bundle 分层补丁、typert 远程层，以及对 vendored Cordis 的加固（`vendor/README.md:38,43,47,50,57`）是 dsh 自己的增量。

```svg title="图 1：八条精髓的因果关系，日志纪律在最上面" tone="light"
<svg viewBox="0 0 760 330" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, PingFang SC, Noto Sans SC, sans-serif" role="img" aria-label="八条设计精髓的因果关系">
<defs><marker id="e1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#504e49"/></marker></defs>
<rect x="250" y="14" width="260" height="62" rx="8" fill="#eaf1fe" stroke="#2f6feb" stroke-width="1.6"/>
<text x="380" y="40" font-size="15" font-weight="700" fill="#141413" text-anchor="middle">① 日志即真相</text>
<text x="380" y="62" font-size="12" fill="#504e49" text-anchor="middle">每次请求 = 日志的投影，冻结后发出</text>
<path d="M300 76 L135 128" stroke="#504e49" stroke-width="1.3" fill="none" marker-end="url(#e1)"/>
<path d="M380 76 L380 128" stroke="#504e49" stroke-width="1.3" fill="none" marker-end="url(#e1)"/>
<path d="M460 76 L625 128" stroke="#504e49" stroke-width="1.3" fill="none" marker-end="url(#e1)"/>
<rect x="20" y="130" width="230" height="62" rx="8" fill="#f5f4f0" stroke="#b9b5ab"/>
<text x="135" y="156" font-size="14" font-weight="700" fill="#141413" text-anchor="middle">④ 极小的 loop</text>
<text x="135" y="177" font-size="12" fill="#504e49" text-anchor="middle">压缩、恢复、分叉都在 loop 外</text>
<rect x="265" y="130" width="230" height="62" rx="8" fill="#f5f4f0" stroke="#b9b5ab"/>
<text x="380" y="156" font-size="14" font-weight="700" fill="#141413" text-anchor="middle">⑥ 前缀不可变</text>
<text x="380" y="177" font-size="12" fill="#504e49" text-anchor="middle">DeepSeek 前缀缓存自然命中</text>
<rect x="510" y="130" width="230" height="62" rx="8" fill="#f5f4f0" stroke="#b9b5ab"/>
<text x="625" y="156" font-size="14" font-weight="700" fill="#141413" text-anchor="middle">回放与快照测试</text>
<text x="625" y="177" font-size="12" fill="#504e49" text-anchor="middle">同一份日志可确定性重放</text>
<line x1="20" y1="222" x2="740" y2="222" stroke="#d6d2c8" stroke-dasharray="4 4"/>
<text x="380" y="242" font-size="12" fill="#504e49" text-anchor="middle">支撑层：让上面的结构可装卸、可诊断、可维持</text>
<rect x="20" y="254" width="230" height="62" rx="8" fill="#ffffff" stroke="#b9b5ab"/>
<text x="135" y="280" font-size="13" font-weight="700" fill="#141413" text-anchor="middle">② 一切皆插件 · ③ 组合即配置</text>
<text x="135" y="301" font-size="12" fill="#504e49" text-anchor="middle">每个功能能单独装卸</text>
<rect x="265" y="254" width="230" height="62" rx="8" fill="#ffffff" stroke="#b9b5ab"/>
<text x="380" y="280" font-size="13" font-weight="700" fill="#141413" text-anchor="middle">⑤ 错误即数据 · ⑦ fail closed</text>
<text x="380" y="301" font-size="12" fill="#504e49" text-anchor="middle">出错时说得清哪里错</text>
<rect x="510" y="254" width="230" height="62" rx="8" fill="#ffffff" stroke="#b9b5ab"/>
<text x="625" y="280" font-size="13" font-weight="700" fill="#141413" text-anchor="middle">⑧ 门禁 · 笔记 · skill</text>
<text x="625" y="301" font-size="12" fill="#504e49" text-anchor="middle">规则由机器守住，不靠记忆</text>
</svg>
```

### 五周路线：每周一条主线、一份产出

| 周 | 主线 | 读完要能回答的核心问题 | 本周产出 |
|---|---|---|---|
| 1 | Cordis 骨架与“组合即配置” | `dsh --profile headless "task"` 怎样从 argv 走到第一个 Agent？中间为什么没有手写的启动顺序？ | 一张 headless 启动的服务依赖 DAG，一份自己的 `--patch` |
| 2 | Agent loop 与 LLM 接缝 | 一个 turn 写了哪些事件、按什么顺序？重试、取消、并行工具怎样保证日志始终能回放？ | 一张标了行号的 `turn → step → request` 调用图，一份逐行注释过的快照 |
| 3 | 上下文、缓存、压缩、会话 | 模型在第 N 步看到的东西，怎样只凭日志复现？什么变化会让缓存失效？ | 手工折叠一份快照的 surface，一份缓存命中实验记录 |
| 4 | 工具、沙箱、权限 | 一次 `bash` 调用从模型输出到 `tool/result` 经过哪些关卡？谁能拒绝，谁能放行？ | 两旋钮矩阵（3 种沙箱模式 × 2 种审批策略），一个 `tools/pre-execute` 拦截插件 |
| 5 | 接口、测试、工程实践 | 为什么 SDK 不需要自己的事件模型？为什么无 key 的录制快照能检验“组装好的产品”？ | 一个约 30 行的手写 JSON-RPC 客户端，一次快照 diff 实验 |

每周大约 5 个学习日：周一、周二读文档和主干代码，周三、周四做练习，周五做自测，把答不上来的题回填到阅读清单里。

## 第 1 周：启动器只做五件事，产品是一叠 YAML 补丁

这一周要建立两张依赖图。第一张是编译期的 npm/peer 依赖图：谁 import 谁的类型或实现。第二张是运行期的服务图：由 `inject` 和 YAML 行决定谁在谁之后激活。读完要能讲清：启动器（`apps/cli`）只做五件事，分别是选 profile、叠补丁、提供宿主事实（`profileContext`、启动环境、`cmdlineArgs`/`appExit`/`appReady`）、托管信号与退出、审计启动失败。“headless 一次性任务”“Web 服务器”“SDK JSON-RPC 服务器”都不是启动器里的分支，而是 bundle 插入的普通插件行。

### 根配置永远是空列表：整个产品都是补丁层

启动器每次启动都把 profile 目录里的 `cordis.yml` 重写成一个空列表 `[]`。注释说得很直白：整个组合就是补丁层，先是 `package.json` 里 `dsh.profile.bundles` 列出的每个 bundle，再是 profile 的 `cordis.patch.yml`，最后是命令行 `--patch`。

为什么要每次重写？`prepareProfile` 的注释给了原因：vendored Loader 在插件自我销毁时会把当前树写回文件，如果不重写，下次启动时每个 bundle 的 insert 都会被重复一遍。这个文件存在只是因为 Loader 需要一个真实的 include 根来锚定 `baseUrl`。

这就是第 3 条精髓的起点：**补丁是唯一的来源**，所以 `--dump-config` 打印出来的组合是如实的，不会有“文件里一份、内存里另一份”的漂移。

```ts title="仓库原文 · apps/cli/src/profile-boot.ts:80-85"
/** The empty root entry list every profile tree patches over. */
const PROFILE_ROOT_CONFIG = `# dsh profile root — an empty entry list. The tree is composed as patches:
# each bundle in package.json's dsh.profile.bundles, then cordis.patch.yml, then any
# --patch overlays. Edit cordis.patch.yml, not this file.
[]
`
```

```ts title="仓库原文 · apps/cli/src/profile-boot.ts:152-173"
/**
 * Load a resolved profile for `name` and (re)write the empty root config. The
 * root is always rewritten: the whole composition is patch layers, and the
 * vendored Loader's tree write-back (a plugin self-disposing persists the
 * current tree) can bake composed rows into this file — which would duplicate
 * every bundle insert on the next boot. The file exists on disk only because
 * the Loader needs a real include root to anchor `baseUrl` at the profile
 * directory (the config dump anchors on the same file, so both compose over
 * the identical base).
 * @param name - the profile name.
 * @param userLayer - `false` skips parsing `cordis.patch.yml` (the default dump).
 * @param fromDefaultProfile - shipped template used once to initialize a missing profile.
 * @returns the loaded profile.
 * @throws when explicit initialization names an unknown template or an existing profile.
 */
export function prepareProfile(name: string, userLayer = true, fromDefaultProfile?: string): Profile {
  if (fromDefaultProfile !== undefined) initializeProfileFromDefault(name, fromDefaultProfile)
  const profile = loadProfile(NAME, name, INSTALL_ANCHOR, undefined, { userLayer })
  reportSkippedBundles(NAME, profile)
  writeFileSync(join(profile.dir, PROFILE_ROOT_FILENAME), PROFILE_ROOT_CONFIG)
  return profile
}
```

### base bundle：一次 insert，行的顺序不带加载语义

`dsh-base` 是所有 profile 共用的核心，它对空根做**一次** insert。后面的 bundle 补丁和用户的 `cordis.patch.yml` 按行 id 寻址，同一行以最后一次写入为准。

文件头的两段注释是本周最值得抄下来的设计说明。第一段：补丁替换目标行的**整个** `config`，不做深合并，所以按模式取值不同的行不放在 base 里，而由各模式 bundle 完整重述。第二段：“Row order carries no load semantics”，激活顺序由服务可用性驱动，分组只是为了好读。

注意 `disabled: !!js "!ctx.get('profileContext')"`：条目的 `disabled` 也能写表达式。这是 vendor 本地修改 #18 加进来的，和 postmortem 0002 当时的说法不一样，最后一节会讲。

```yaml title="仓库原文 · packages/bundle/base/cordis.patch.yml:1-32"
# The dsh-base bundle patch: the shared core of each base-backed profile, applied as
# ONE insert over the empty profile root. Later bundle patches and the user's
# profile cordis.patch.yml address these rows by id, with the last write
# winning per row.
#
# A patch replaces the targeted row's whole `config` rather than merging into
# it, so a row whose value differs by mode does NOT live here: it belongs to
# each mode bundle, keeping any single row down to one bundle layer plus the
# user's. Mode-specific rows appear below only with shared plugin identity and
# neutral defaults; each mode bundle restates its complete configuration.
#
# Row order carries no load semantics (activation is service-availability
# driven); the grouping is for readers.

- insert:
    - id: tool-plugin-manager
      name: '@deepseek-ai/dsh-plugin-manager/tools'
      disabled: true

    - id: plugin-manager
      name: '@deepseek-ai/dsh-plugin-manager'
      disabled: !!js "!ctx.get('profileContext')"

    - id: timer
      name: '@deepseek-ai/cordis-plugin-timer'

    # Profile configuration reloads by default; module roots are opt-in.
    - id: hmr
      name: '@deepseek-ai/dsh-hmr'
      disabled: !!js "!ctx.get('profileContext')"
      config:
        root: []
```

### 连 agent 循环都是插件：`setFactory` 接管创建

`AgentRegistry`（`packages/core/agent`）只是契约：`create` / `resume` 都委托给一个 `AgentFactory`。没有注册工厂时，调用会以 `NO_FACTORY_MESSAGE` 失败，而不是悄悄挂起。

默认的工厂是 `AgentLoop` 插件，它在 `apply` 里用一个 effect 调 `ctx.agents.setFactory(this)`。effect 是可逆的：插件卸载时工厂注册随之撤销。这就是“连 loop 都能替换”的具体含义：换一个实现了 `AgentFactory` 的插件，UI、hook、工具插件都不用改，因为它们依赖的是 `dsh-agent` 契约，而不是 `dsh-agent-loop`。

```ts title="仓库原文 · packages/core/agent/src/index.ts:205-208"
/** Thrown when create/resume is called before an agent factory is registered. */
const NO_FACTORY_MESSAGE = 'no agent factory registered (load an agent-loop plugin)'
const NO_INITIATOR_MESSAGE = 'no initiating agent is active'
const DISPOSED_INITIATOR_MESSAGE = 'agent initiator scope is disposed'
```

```ts title="仓库原文 · packages/core/agent-loop/src/index.ts:383-390"
      yield () => ownership.dispose().finally(() => {
        unregisterInbox()
        unregisterTurnBoundary()
      })
    }, 'agentLoop.transactions()')
    ctx.effect(() => ctx.agents.setFactory(this), 'agentLoop.setFactory()')
    ctx.systemPrompt.variable('provider', context => context.agent?.options.provider)
    ctx.systemPrompt.variable('model', context => context.agent?.options.model)
```

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `README.zh.md:7`，`AGENTS.md:3,13,126-145` | “一切皆插件”的自我定位和核心约定。把 `:130-145` 抄成自己的原则清单 |
| 2 | `docs/architecture.md`（165 行，全读） | Cordis 的定位、profile/bundle、事件三域（`:67-77`）、turn 流程（`:79-106`）、“Where new behavior goes” 表（`:138-163`） |
| 3 | `docs/cordis-primer.md`（45 行），再读 `docs/cordis-api/registry.md` 和 `fiber.md` | 五个核心观念，派发模式表（`:15-27`），waterfall 必须调 `next()`（`:29-35`），`!!js` 的求值时机（`:37-39`） |
| 4 | `docs/glossary.md` 的 `## capability-seam` 和 `## agent-scope` | seam 三角色；“可见性与生命周期由同一个事实驱动”的 per-agent scope |
| 5 | `apps/cli/src/bin.ts:26-78`，`apps/cli/src/args.ts:1-15` | 四种模式的穷尽分派；启动器只解析自己的参数，其余原样交给插件树 |
| 6 | `apps/cli/src/profile-boot.ts:80-85,152-173,184-209,245-326` | 空根、补丁层顺序、home 层优先于 profile 层、先装代理、`SIGTERM→0`/`SIGINT→130`、`installFailLoud`、`appReady.commit()` |
| 7 | `packages/boot/app-boot/src/index.ts:540-587,944-1041` | `mountRootInclude`（固定 include id，先做兼容性预检）；`boot()` 区分两个失败阶段，最后调 `auditStartupEntries` |
| 8 | `packages/boot/app-boot/src/profile.ts:179-195`，`packages/bundle/base/cordis.patch.yml` 全文扫一遍行 id | `PROFILE_TEMPLATES`；base 是“对空根的一次 insert” |
| 9 | `packages/bundle/headless/cordis.patch.yml:19-33`，`headless/src/startup.ts:78-121`，`headless/src/index.ts:311-420` | 最小的“应用插件”：参数 → `headlessStartup` → `agents.create` → `followup` → `whenIdle` → `io.exit` |
| 10 | `packages/core/agent/src/index.ts:165-283`，`packages/core/agent-loop/src/index.ts:341-391,603-612`，`agent.ts:122-138` | 契约与实现分离；`AgentLoop` 为每个 Agent 建 scope |
| 11 | `docs/subsystems/scope.md:5-40`，`packages/core/scope/src/index.ts` | `createScope/scopeOf/scopeTarget/bindScopeParent`。scope 是库，不是服务 |
| 12 | `tsconfig.json`，`tsconfig.host.json:1-4`，`tsconfig.client.json:1-6`，`docs/development.md:57-86`，`docs/subsystems/web-client.md:9-34` | Host 和 Client 两个 Cordis 世界在同一个 key 上合并出不同的服务，所以 TS 必须拆成两个 program |
| 13 | `vendor/README.md:3,29-60` | 为什么把 Cordis 源码 vendor 进来；本地修改 #6、#11、#15、#18、#22 |

### 动手练习

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 把组合打印出来 | `pnpm install` 后运行 `pnpm dsh --profile headless --dump-config`（`docs/architecture.md:31-37`） | 把每一行对上分层：能力缝、主干、远程层、GUI、启动层、组合层 |
| 2. 写一份自己的补丁 | 建 `my.patch.yml`，写 `- id: tool-web` 加 `disabled: true`（该行在 `packages/bundle/base/cordis.patch.yml:474`），用 `--patch my.patch.yml --dump-config` 对比前后 | 注释里标出的行来源；有 key 时用 headless 跑一次，看工具集有没有变 |
| 3. 画启动 DAG | 从 `headless-runner` 的 `inject = ['agentDefaultModel','agents','sessions']`（`headless/src/index.ts:37-40`）和 `AgentLoop` 的 `static inject` 往回推 | `cmdlineArgs → headlessStartup → runner`；`llm/sessions/tools/systemPrompt/sessionProjections → agentLoop → setFactory` |
| 4. 思想实验 | 假设 base 里删掉 `agent-loop` 行 | 应该报 `NO_FACTORY_MESSAGE`，而不是悄悄挂起 |
| 5. 给 Host/Client 分类 | 在 `packages/bundle/web-app/cordis.patch.yml` 里标出所有 `dsh-client-*` 行和 `dsh-api-*` 行（如 `:88-89`、`:121-122`，说明见 `:40-43`） | 哪些行在 Node 里跑，哪些行被扫进 `window.__DSH_BOOT__` 交给浏览器 |

### 自测题

| 问题 | 答案线索 |
|---|---|
| 为什么 `prepareProfile` 每次启动都把根配置重写成 `[]`？换成“读一份完整的 cordis.yml”会损失什么？ | `profile-boot.ts:80-85,152-173`：补丁是唯一来源，`--dump-config` 才如实 |
| base 写明“行的顺序不带加载语义”。headless runner 怎样保证创建 Agent 时整个应用已经就绪？ | `headless/src/index.ts:311-404` 先 `await loader.await()`。服务就绪不等于应用就绪 |
| UI、hook、工具插件为什么依赖 `dsh-agent`，而不是 `dsh-agent-loop`？ | `packages/README.md:98`；`packages/core/README.md:25-36` |
| 可选服务为什么要用 `ctx.get('x')` 读，不能用 `ctx.x`？ | `packages/AGENTS.md:6`；`docs/postmortem/0001-acp-default-export-drops-inject.md:56-87` |
| 为什么绝不能把 `tsconfig` 拍平成一个 program？ | `tsconfig.client.json:1-6`：两边在 `sessions`、`loader` 等 key 上合并 Context，背后是不同的服务 |
| 为什么把 Cordis vendor 成源码副本，而不用 npm 依赖？ | `vendor/README.md:3`：“fully owns its framework layer (auditable, patchable, pinned)” |

## 第 2 周：705 行的 ReAct 循环跑在事件日志上，而不是消息数组上

这一周一口气读完 `ReactLoopAgent`（`packages/core/agent-loop/src/agent.ts`），掌握它的两层结构：`turn()` 循环执行 step，`step()` 循环执行模型尝试。重试只在 `step()` 内部发生，pre-step 和用户消息准入每个 step 只做一次。“模型该看到什么”（只决定一次）和“拿到一次成功的响应”（可以重复）被刻意拆开，所以溢出时的压缩可以做成一个 `agent/request-error` 监听器：改写 surface，然后请求重试。

LLM 层的契约同样要读懂：一个封闭的 `StreamChunk` 联合类型，加上一个 `LlmFailure`。loop、UI、计量器、重试插件都看不到 provider 的原始文本。

```svg title="图 2：turn、step、模型尝试三层循环，重试只发生在最内层" tone="light"
<svg viewBox="0 0 760 380" xmlns="http://www.w3.org/2000/svg" font-family="-apple-system, PingFang SC, Noto Sans SC, sans-serif" role="img" aria-label="turn step attempt 三层循环">
<defs><marker id="e2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10z" fill="#504e49"/></marker></defs>
<rect x="10" y="10" width="740" height="360" rx="10" fill="#fbfaf7" stroke="#b9b5ab"/>
<text x="26" y="34" font-size="14" font-weight="700" fill="#141413">turn()　agent.ts:298-398</text>
<text x="734" y="34" font-size="12" fill="#504e49" text-anchor="end">写 turn/start … turn/end</text>
<rect x="30" y="50" width="700" height="268" rx="8" fill="#f5f4f0" stroke="#b9b5ab"/>
<text x="46" y="72" font-size="13" font-weight="700" fill="#141413">每个 step（while 循环）：step/start … step/end</text>
<rect x="46" y="96" width="170" height="70" rx="6" fill="#ffffff" stroke="#b9b5ab"/>
<text x="131" y="122" font-size="13" font-weight="700" fill="#141413" text-anchor="middle">preStep()</text>
<text x="131" y="142" font-size="12" fill="#504e49" text-anchor="middle">agent/pre-step</text>
<text x="131" y="158" font-size="12" fill="#504e49" text-anchor="middle">准入 inbox，每 step 一次</text>
<path d="M216 131 L246 131" stroke="#504e49" stroke-width="1.3" fill="none" marker-end="url(#e2)"/>
<rect x="248" y="86" width="466" height="160" rx="8" fill="#eaf1fe" stroke="#2f6feb" stroke-width="1.4"/>
<text x="262" y="106" font-size="13" font-weight="700" fill="#141413">step()：每次模型尝试（while 循环）</text>
<rect x="262" y="118" width="134" height="52" rx="6" fill="#ffffff" stroke="#b9b5ab"/>
<text x="329" y="140" font-size="12" font-weight="700" fill="#141413" text-anchor="middle">prepareRequest</text>
<text x="329" y="158" font-size="12" fill="#504e49" text-anchor="middle">agent/request</text>
<path d="M396 144 L414 144" stroke="#504e49" stroke-width="1.3" fill="none" marker-end="url(#e2)"/>
<rect x="416" y="118" width="134" height="52" rx="6" fill="#ffffff" stroke="#b9b5ab"/>
<text x="483" y="140" font-size="12" font-weight="700" fill="#141413" text-anchor="middle">提交 system / user</text>
<text x="483" y="158" font-size="12" fill="#504e49" text-anchor="middle">用户消息仅首次尝试</text>
<path d="M550 144 L568 144" stroke="#504e49" stroke-width="1.3" fill="none" marker-end="url(#e2)"/>
<rect x="570" y="118" width="130" height="52" rx="6" fill="#ffffff" stroke="#b9b5ab"/>
<text x="635" y="140" font-size="12" font-weight="700" fill="#141413" text-anchor="middle">buildRequest</text>
<text x="635" y="158" font-size="12" fill="#504e49" text-anchor="middle">流式调用模型</text>
<path d="M635 170 L635 192" stroke="#504e49" stroke-width="1.3" fill="none" marker-end="url(#e2)"/>
<rect x="416" y="194" width="284" height="40" rx="6" fill="#ffffff" stroke="#b9b5ab"/>
<text x="558" y="219" font-size="12" fill="#141413" text-anchor="middle">失败 → agent/request-error，retry 则重来</text>
<path d="M416 214 L329 214 L329 172" stroke="#504e49" stroke-width="1.3" fill="none" marker-end="url(#e2)"/>
<rect x="248" y="258" width="466" height="44" rx="6" fill="#ffffff" stroke="#b9b5ab"/>
<text x="481" y="285" font-size="12" fill="#141413" text-anchor="middle">成功 → assistant/message → executeToolCalls（tool/call、tool/result）</text>
<text x="380" y="342" font-size="12" fill="#504e49" text-anchor="middle">agent/turn-stopping：模型不欠回复、inbox 也没有新的 steer，turn 才结束</text>
</svg>
```

### 三个 inbox 动词：所有自主性功能都从这里进来

loop 对外只暴露三个动词，区别只在“插到哪”和“要不要唤醒”：`followup` 进下一个 turn 并唤醒；`steer` 进下一个 step 并唤醒；`inject` 进下一个 step 但不唤醒。`cancel` 清空 inbox（除非 `keepInbox`）并中止当前活动。

goal、子 agent 结果、Stop hook 都借用这些入口：goal 等于在空闲时 `followup`；子 agent 结果等于往父 agent 的 inbox 投一条消息；Stop hook 挂在 `agent/turn-stopping` 上，反对结束时调 `agent.steer(...)`。

注意 `send` 里的一个细节：如果当前活动已经被中止，唤醒型输入不能加入它，而是被改投到 `next-turn`。这个判断在插入**之前**就先算好，防止 splice 的观察者重入 cancel 时把它重新分类。

```ts title="仓库原文 · packages/core/agent-loop/src/agent.ts:154-181"
  send(message: UserMessage, target: InboxTarget, wakeup: boolean): void {
    // Waking input cannot join an aborted activity, so it starts the next turn.
    // Captured before the insertion so a reentrant cancel from a splice observer cannot reclassify it.
    const wakingAfterAbort = wakeup && this.phase.kind !== 'idle' && this.phase.abort.signal.aborted
    const resolvedTarget = wakingAfterAbort ? 'next-turn' : target
    this.inbox.splice(resolvedTarget, Infinity, 0, [message])
    if (wakeup) this.wakeDriver(wakingAfterAbort)
  }

  followup(input: UserMessage): void {
    this.send(input, 'next-turn', true)
  }

  steer(input: UserMessage): void {
    this.send(input, 'next-step', true)
  }

  inject(input: UserMessage): void {
    this.send(input, 'next-step', false)
  }

  cancel(cause: AgentCancelCause, options: CancelOptions = {}): void {
    if (!options.keepInbox) {
      this.inbox.clear()
      if (this.phase.kind !== 'idle') this.phase.wakeRequested = false
    }
    if (this.phase.kind !== 'idle') this.phase.abort.abort(cause)
  }
```

### `turn()`：每个出口都写 `turn/end`，max-tokens 是“粘性”的

读 `turn()` 抓三处。第一，`finally` 里无条件 `append('turn/end', { reason })`，代码注释说每个出口都给 `turnEnds` 赋了值，所以每个 `turn/start` 一定有对应的 `turn/end`，结业项目 B 要你在快照里验证这一点。

第二，`max-tokens` 是粘性的：某个 step 撞到输出上限后，后面正常完成的 step 不能把整个 turn 的结局“降级”成 completed。

第三，step 抛错时，`ToolCallRecovery` 把已经观察到但还没写结果的工具调用补写成 `tool/result`，保证日志里不会留下没配对的调用；补写本身也失败时，用 `AggregateError` 把两个错误一起抛出。

```ts title="仓库原文 · packages/core/agent-loop/src/agent.ts:298-398"
  private async turn(): Promise<boolean> {
    if (this.phase.kind !== 'running') {
      this.throwError(new Error(`agent "${this.id}": turn without driver reservation`))
    }
    const phase = this.phase
    const { signal } = phase.abort
    signal.throwIfAborted()
    const turn = phase.turn + 1
    try {
      this.session.append('turn/start', { turn })
    } catch (error: unknown) {
      this.throwError(error)
    }
    phase.turn = turn
    let turnEnds: TurnEndReason | null = null
    let target: InboxTarget = 'next-turn'
    try {
      while (true) {
        signal.throwIfAborted()
        const step = phase.step + 1
        const decision = await this.preStep(target, { turn, step })
        if (decision.kind === 'reject') {
          turnEnds = { kind: 'blocked' }
          return false
        }
        if (turnEnds && decision.messages.length === 0) break
        // A removed waking message or an enter decision rewritten to empty
        // still owns the initial turn boundary, but it spends no model call.
        if (phase.step === 0 && decision.messages.length === 0) {
          turnEnds = { kind: 'completed' }
          return false
        }
        signal.throwIfAborted()
        this.session.append('step/start', { turn, step })
        phase.step = step
        const toolRecovery = new ToolCallRecovery()
        const stopRecovery = this.ctx.on('session/event', (session, event) => {
          if (session === this.session) toolRecovery.observe(event)
        })
        try {
          // max-tokens is sticky: once any step hits the ceiling, later steps
          // that complete normally must not downgrade the turn outcome.
          const stepEnd = await this.step(decision)
          // max-tokens stays sticky: a later completed step must not
          // downgrade the turn outcome.
          if (turnEnds === null || turnEnds.kind !== 'max-tokens') turnEnds = stepEnd
        } catch (error: unknown) {
          try {
            for (const event of toolRecovery.results()) {
              this.session.append('tool/result', event.data, {
                surfaceOp: 'append',
                ...event.sourceEventSeqs === undefined ? {} : { sourceEventSeqs: event.sourceEventSeqs },
              })
            }
          } catch (recoveryError: unknown) {
            throw new AggregateError([error, recoveryError], 'Step failed and its pending tool results could not be recorded', { cause: error })
          }
          throw error
        } finally {
          stopRecovery()
          this.session.append('step/end', { turn, step })
        }
        signal.throwIfAborted()
        if (turnEnds && this.inbox.nextStep.length === 0) {
          await this.dispatch.serial('agent/turn-stopping', { turn, signal })
          signal.throwIfAborted()
        }
        if (turnEnds && this.inbox.nextStep.length === 0) break
        target = 'next-step'
      }
    } catch (error: unknown) {
      // A cause is present exactly while the signal is aborted.
      const cause = abortedCancelCause(signal)
      if (cause !== undefined) {
        turnEnds = { kind: 'aborted', reason: cause }
        throw error
      }
      // Every failure is structured: an `LlmError` keeps its facts, anything
      // else flattens to `errorChain` text under the `UNKNOWN` code.
      turnEnds = {
        kind: 'error',
        error: error instanceof LlmError
          ? error.failure
          : { message: errorChain(error), code: 'UNKNOWN' },
      }
      this.throwError(error)
    } finally {
      try {
        // oxlint-disable-next-line typescript/no-non-null-assertion -- every exit assigns a turn ending
        this.session.append('turn/end', { turn, reason: turnEnds! })
      } catch (error: unknown) {
        this.throwError(error)
      }
    }
    if (!this.inbox.hasPending) return false
    phase.abort = new AbortController()
    // A fresh controller makes a latch set on the old one stale: the live driver claims the queue itself.
    phase.wakeRequested = false
    phase.step = 0
    return true
  }
```

### 四个钩子：loop 不含策略，策略都挂在钩子上

loop 只开了四个钩子：`agent/pre-step`（waterfall，可以改写或拒绝这一步）、`agent/request`（waterfall，替换冻结的调用配置）、`agent/request-error`（waterfall，返回 `{ kind: 'retry' }` 表示由我负责恢复）、`agent/turn-stopping`（serial，turn 即将结束前的最后机会）。

`agent/request` 的注释值得细读：它“cannot mutate messages”，模型可见的内容必须走写入日志的通道。`agent/turn-stopping` 的注释则写明了“Data decides, so listener order cannot change the outcome”：反对结束的监听器不是返回一个布尔值，而是往 inbox 里 steer，loop 再读一次 inbox 决定是否继续。

core 里没有 `maxSteps`。防失控的保护全在插件里：`packages/guard/repeat-tool-reminder`、goal 的 `maxGoalRounds` 等。

```ts title="仓库原文 · packages/core/agent/src/runtime-types.ts:320-353"
    'agent/pre-step'(this: Scoped<Agent>, payload: { agent: Agent; messages: UserMessage[]; turn: number; step: number; signal: AbortSignal }, next: () => Promise<PreStepDecision>): Promise<PreStepDecision>
    /**
     * Replace the frozen call configuration. `await next()` yields the config
     * the machine would use (agent options on the first request, the logged
     * header afterwards); return a replacement to switch. On step admission,
     * this runs after assembly and `step/start`, before the system prompt and
     * accepted user batch are committed. Cancellation here or during subsequent
     * `prepareCall()` resolution commits neither. The prepared call capability
     * governs prompt admission. Model-visible content must use logged channels;
     * this waterfall cannot mutate messages.
     * @param payload.agent - the agent making the model call.
     * @param payload.turn - the open turn number.
     * @param payload.step - the step whose request this is.
     * @param payload.signal - the current turn's explicit abort signal.
     * Scope-filtered dispatch (`@deepseek-ai/dsh-scope`): agent-scoped listeners receive only that agent.
     * @mode waterfall
    */
    'agent/request'(this: Scoped<Agent>, payload: { agent: Agent; turn: number; step: number; signal: AbortSignal }, next: () => Promise<LlmCallConfig>): Promise<LlmCallConfig>
    /**
     * Handle one failed model-request attempt before the loop retries or closes
     * its step. A listener returns `{ kind: 'retry' }` without calling `next()`
     * when it owns recovery, or calls `next()` to delegate. The default
     * `undefined` leaves the failure terminal.
     * @param payload.agent - the agent whose request failed.
     * @param payload.turn - the turn containing the failed request.
     * @param payload.step - the step containing the failed request attempt.
     * @param payload.provider - the provider selected for the failed request.
     * @param payload.failure - serializable facts normalized at the final adapter boundary.
     * @param payload.retryPolicy - the policy of the adapter registration that served the failed request.
     * @param payload.signal - the turn abort signal.
     * Scope-filtered dispatch (`@deepseek-ai/dsh-scope`): agent-scoped listeners receive only that agent.
     * @mode waterfall
     */
    'agent/request-error'(this: Scoped<Agent>, payload: { agent: Agent; turn: number; step: number; provider: string; failure: LlmFailure; retryPolicy: ResolvedRetryPolicy | undefined; signal: AbortSignal }, next: () => Promise<RequestErrorAction>): Promise<RequestErrorAction>
```

```ts title="仓库原文 · packages/core/agent/src/runtime-types.ts:364-381"
    /**
     * The turn is about to close: the model owes no response (no live tool
     * calls, no fresh steering). Awaited before the boundary commits — a
     * listener that objects steers (`agent.steer(...)`) and the machine
     * re-reads its inbox: fresh steering runs another step, none closes the
     * turn. Data decides, so listener order cannot change the outcome. The
     * inverse control (stop a tool loop early) is data too: a tool result
     * carrying `concludesTurn` ends the turn at its step. The conclusion
     * never short-circuits already-submitted next-step work: same-step
     * `additionalContexts` or racing steering still runs, and the turn
     * closes only when that inbox drains.
     * @param payload.agent - the agent whose turn is at its stop boundary.
     * @param payload.turn - the turn about to close.
     * @param payload.signal - the current turn's explicit abort signal.
     * Scope-filtered dispatch (`@deepseek-ai/dsh-scope`): agent-scoped listeners receive only that agent.
     * @mode serial
     */
    'agent/turn-stopping'(this: Scoped<Agent>, payload: { agent: Agent; turn: number; signal: AbortSignal }): Promise<void> | void
```

### `step()`：先绑定路由，再提交消息；失败先交给钩子

`step()` 的 `while (true)` 是模型尝试循环。每次尝试先 `prepareRequest()`（跑 `agent/request` waterfall 并绑定路由），再根据 `preparedCall.systemPromptUpdate` 投影系统提示词并提交 `system/message`。用户消息只在 `firstAttempt` 时提交，所以重试不会重复准入。

流被中断时，如果用户已经看到了一部分内容，`interruptedBlocks()` 把它们提交为 `interrupted: true` 的 `assistant/message`，下一次请求就包含“用户看到的东西”；什么都没看到，就只记一条 `assistant/attempt`。

流正常结束但 `finish.kind` 是 `error` 或 `aborted` 时，loop 先记 `assistant/attempt`，再把失败交给 `agent/request-error` waterfall；默认值是 `undefined`，即失败终止。只有监听器返回 retry 才 `continue`。

```ts title="仓库原文 · packages/core/agent-loop/src/agent.ts:400-442"
  private async step(decision: Extract<PreparedStep, { kind: 'enter' }>): Promise<StepEndReason | null> {
    /* v8 ignore next -- private callers establish the running phase before executing a step */
    if (this.phase.kind !== 'running') throw new Error(`agent "${this.id}": step outside running phase`)
    const { turn, step, abort: { signal } } = this.phase
    signal.throwIfAborted()

    const { assembly } = decision
    const renderedPrompt = renderPrompt(assembly)
    let firstAttempt = true
    while (true) {
      const { config, preparedCall } = await this.prepareRequest(turn, step, signal)
      const currentContext = this.loopCtx.systemPrompt.refreshContext(assembly, assembleContextFor(this, signal))
      const sections = renderContextSections(currentContext)
      const context = this.runtimeContext.project(joinContextSections(sections), sections)
      signal.throwIfAborted()
      const startsRequestSeries = firstAttempt && decision.startsRequestSeries === true
      const commits = this.systemPrompt.project(renderedPrompt, {
        inHistory: preparedCall?.systemPromptUpdate === 'in-history',
        startsSeries: startsRequestSeries
          || this.requestSurfaceGeneration !== this.session.surface.contentGeneration
          || (preparedCall?.toolUpdate === undefined && this.toolsChanged(assembly.tools)),
      })
      for (const { message, intent } of commits) {
        this.session.append('system/message', { turn, step, message }, intent)
      }
      let contextAdmitted = false
      if (firstAttempt) {
        for (const message of decision.messages) {
          if (message.source.kind === 'runtime-context') {
            if (context !== undefined && !contextAdmitted) {
              this.session.append('user/message', context, { surfaceOp: 'append' })
              contextAdmitted = true
            }
          } else {
            this.session.append('user/message', message, { surfaceOp: 'append' })
          }
        }
      }
      if (context !== undefined && !contextAdmitted) {
        this.session.append('user/message', context, { surfaceOp: 'append' })
      }
      firstAttempt = false
      const request = this.buildRequest(config, preparedCall, assembly.tools, { turn, step }, startsRequestSeries, signal)
```

```ts title="仓库原文 · packages/core/agent-loop/src/agent.ts:504-527"
      try {
        const finish = live.finish
        if (finish.kind === 'error' || finish.kind === 'aborted') {
          live.settle(
            'assistant/attempt',
            () => this.session.append('assistant/attempt', { turn, step, stream: live.stream }).seq,
          )
          const action = await this.dispatch.waterfall(
            'agent/request-error', {
              turn,
              step,
              provider: request.provider,
              failure: finish.failure,
              retryPolicy: preparedCall?.retryPolicy,
              signal,
            },
            () => Promise.resolve<RequestErrorAction>(undefined),
          )
          signal.throwIfAborted()
          if (action?.kind !== 'retry') {
            throw new LlmError(finish.failure.message, finish.failure.code, finish.failure)
          }
          continue
        }
```

### 错误即数据：adapter 抛出的异常变成带内的 `finish`

为什么重试能做成一个插件？因为 adapter 抛出的任何异常都会在 LLM 层边界被归一化成 `LlmFailure`，再包进一个 `finish` chunk。loop 看到的永远是同一种流协议，不用 try/catch 各家 SDK 的异常。

`llm-retry` 就是 `agent/request-error` 的一个标准监听器。它有两个值得学的地方：每次重试**先写日志**（`llm/retry`，等待结束后再写 `llm/retry-started`），然后才返回 `{ kind: 'retry' }`；重试计数不放在内存变量里，而是一个 session projection，从 `llm/retry` 事件折叠出来，遇到 `step/start` 或 `turn/end` 清零。所以恢复会话后计数依然正确。

```ts title="仓库原文 · packages/llm/llm/src/index.ts:1160-1169"
/** Convert one adapter throw into the stream protocol's terminal outcome. */
function adapterFailureChunk(error: unknown, signal?: AbortSignal): StreamChunk {
  const failure = normalizeLlmFailure(error)
  return {
    type: 'finish',
    reason: signal?.aborted || failure.code === 'ABORTED'
      ? { kind: 'aborted', failure }
      : { kind: 'error', failure },
  }
}
```

```ts title="仓库原文 · packages/llm/llm-retry/src/index.ts:125-138"
  ctx.sessionProjections.register({
    key: 'llmRetry',
    stateVersion: 1,
    stateSchema: llmRetryStateSchema,
    init: () => ({}),
    apply: (state, event) => {
      if (event.type === 'step/start' || event.type === 'turn/end') return {}
      if (event.type !== 'llm/retry') return state
      const key = retryStateKey(event.data.provider, event.data.policyKey)
      const entry = state[key]
      if (entry?.retry === event.data.retry && entry.retryId === event.data.retryId) return state
      return { ...state, [key]: { retry: event.data.retry, retryId: event.data.retryId } }
    },
  })
```

```ts title="仓库原文 · packages/llm/llm-retry/src/index.ts:188-191"
    agent.session.append('llm/retry', eventData)
    if (!await cancellableDelay(delayMs, fusedSignal)) return
    agent.session.append('llm/retry-started', { retryId, turn, step, retry })
    return { kind: 'retry' }
```

### 工具并行执行，但严格按模型顺序提交

工具调用按“exclusive 屏障 + 有上限的并行池”调度，默认上限 10（`maxParallelToolCalls`）。工具要并行，必须显式声明 `isConcurrencySafe`，而且分类是 fail closed 的：没声明、返回值不是精确的 `true`、或者分类函数抛错，一律按 exclusive 处理。

执行可以乱序结束，提交不能。`commitReady()` 只沿着模型顺序的连续槽位推进 `committed`，前面的结果没回来，后面的就等着。这样日志里 `tool/call` / `tool/result` 的顺序与模型输出一致，DeepSeek 的 `serialize()` 也不会因为未配对的调用拒绝请求（`serialize.ts:130-145`）。

取消时，已启动的工具等它跑完并提交；还没启动的调用会补写一对 `tool/call` + `tool/result`，结果是 `TOOL_ABORTED_BEFORE_DISPATCH`。日志始终是闭合的。

```ts title="仓库原文 · packages/core/tools/src/index.ts:1309-1318"
  executionMode(exec: ToolExecutionInput): ToolExecutionMode {
    const tool = this.resolveExecution(exec.name, exec.agent, exec.parent !== undefined)
    if (!tool?.isConcurrencySafe) return { kind: 'exclusive' }
    try {
      const concurrencySafe: unknown = tool.isConcurrencySafe(exec.arguments)
      return concurrencySafe === true ? { kind: 'parallel' } : { kind: 'exclusive' }
    } catch {
      return { kind: 'exclusive' }
    }
  }
```

```ts title="仓库原文 · packages/core/agent-loop/src/tool-calls.ts:146-160"
  // `committed` advances only across contiguous model-order slots.
  const commitReady = async (): Promise<void> => {
    while (committed < group.length) {
      const slot = slots[committed]
      if (slot === undefined) break
      const call = group[committed]
      const result = slot.needsPost
        ? await ctx.tools[TOOL_RUNTIME_SCHEDULER].finalize(slot.exec, slot.result)
        : ctx.tools[TOOL_RUNTIME_SCHEDULER].finish(slot.exec, slot.result)
      // oxlint-disable-next-line typescript/no-non-null-assertion -- bounded index
      appendToolResult(session, turn, step, call!.block, result, callSeqs[committed]!)
      for (const context of result.additionalContexts ?? []) acceptContext(context)
      concluded ||= result.concludesTurn === true
      committed++
    }
```

```ts title="仓库原文 · packages/core/agent-loop/src/tool-calls.ts:249-260"
/** Append the durable call/result pair for a model call skipped after cancellation. */
function appendSkippedToolCall(session: Session, turn: number, step: number, block: ToolCallBlock): void {
  const callSeq = appendToolCall(session, turn, step, block)
  appendToolResult(session, turn, step, block, {
    content: [{ type: 'text', text: 'Error: tool call aborted before dispatch' }],
    isError: true,
    error: {
      message: 'tool call aborted before dispatch',
      info: { name: 'AbortError', code: TOOL_ABORTED_BEFORE_DISPATCH },
    },
  }, callSeq)
}
```

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `docs/agent-lifecycle.md:9-91` | 官方的 turn/step 时序图。`session/event` 是持久事实，`agent/*` 是实时协调（`:7,83,87`） |
| 2 | `docs/subsystems/core.md:1-60`，`packages/core/agent-loop/README.md:80-130` | 主干表、request series、准入规则、失败与取消 |
| 3 | `agent.ts`：inbox `154-181`，阶段机 `42-50,214-265`，`preStep` `267-288`，`turn()` `298-398`，`step()` `400-561`，`prepareRequest` `564-613`，`buildRequest` `616-704` | 驱动本身。重点看 max-tokens 的粘性、`ToolCallRecovery`、取消时保留可见前缀（`462-503`） |
| 4 | `agent-loop/src/inbox.ts:20-60,109-114`，`agent-loop/src/assistant-stream.ts:37-109` | inbox 是从 `agent/inbox/spliced` 折叠出来的投影；流帧的 `end` 一定在持久 append 之后才发 |
| 5 | `agent-loop/src/tool-calls.ts:60-290` | exclusive 屏障、滚动并行池（默认 10，见 `constants.ts:6`）、按模型顺序提交、取消时补写合成结果 |
| 6 | `docs/subsystems/llm-streaming.md`，`packages/llm/llm/src/index.ts:871-1170` | `prepareCall` 只绑定一次（复用或配置漂移时抛 `INVALID_PREPARED_CALL`）、`adapterStream` 的投影、`llm/stream` waterfall |
| 7 | `packages/llm/llm/src/assembler.ts:169-179` | `interruptedBlocks()`：被中断时，用户已经看到的内容怎样落盘 |
| 8 | `packages/llm/llm-deepseek/src/adapter.ts:51-149`，`serialize.ts:26-167`，`translate.ts:34-165`，`replay.ts:29-63`，`transport.ts:39-60` | DeepSeek 线协议：Anthropic 兼容的 `/v1/messages`、thinking 签名回放、独立的缓存计数、工具配对校验、错误码映射 |
| 9 | `packages/llm/llm-retry/src/index.ts:108-243`，`packages/llm/llm/src/retry-policy.ts:14-24` | 标准的 `agent/request-error` 插件 |
| 10 | `packages/goal/goal-round-driver/src/index.ts:164-192,258-285,364-400`，`packages/subagent/subagent-fork-in-process/src/index.ts:1-80`，`packages/subagent/subagent/src/manager.ts:680-691,1182-1195` | 自主性是组合出来的：goal 是空闲时 `followup`，fork 是用已闭合的 turn 前缀播种，子 agent 结果是往父 inbox 投消息 |
| 11 | `docs/event-producer-consumer.md` | 当查找表用：每个事件谁生产、谁消费 |

### 动手练习

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 调用图 | 在纸上画 `turn() → preStep() → step() → prepareRequest() → buildRequest() → executeToolCalls()`，每个节点标行号 | 哪些调用在重试循环里面，哪些在外面 |
| 2. 逐行注释快照 | 打开 `snapshots/sdk/max-tokens-continue/session.v4.jsonl` 和 `snapshots/sdk/multi-turn/`，给每种事件标上写出它的 `agent.ts` 行号 | 事件顺序与代码顺序一一对应 |
| 3. 跑测试再弄坏它 | 跑 `packages/core/agent-loop/tests/loop.spec.ts`、`cancel.spec.ts`、`tool-calls.spec.ts`，改掉一条断言 | 失败信息长什么样 |
| 4. 10 行的 pre-step 插件 | 监听 `agent/pre-step`，在第 3 个 step 返回 `{kind:'reject'}` | `turn/end {reason:{kind:'blocked'}}` |
| 5. 把 SSE 喂给 translate | 参照 `packages/llm/llm-deepseek/tests/adapter.spec.ts`，手写一份 SSE 记录喂给 `translate()` | chunk 序列；`signature_delta` 被吞掉，转存为回放条目 |
| 6. 未配对的工具调用 | 用最后一条 assistant 消息带未配对工具调用的历史去调 `serialize()` | 本地直接抛 `INVALID_REQUEST`（`serialize.ts:130-145`） |
| 7. 限流重试 | 用 `packages/test-support/llm-mock-server` 返回 429 加 `retry-after: 2` | 日志里依次出现 `llm/retry` 和 `llm/retry-started` |
| 8. 并行顺序 | 在 `tool-calls.spec.ts` 里构造 `[parallel, exclusive, parallel]` 三个带延迟的调用，设 `maxParallelToolCalls: 2`，在第 3 个调用时取消 | 提交顺序始终等于模型顺序；未启动的调用得到 `TOOL_ABORTED_BEFORE_DISPATCH` |

### 自测题

| 问题 | 答案线索 |
|---|---|
| `agent/request-error` 返回 retry 时，为什么只重新准备调用，不重跑 pre-step、也不重新准入用户消息？ | `agent.ts:504-527`；“看什么”和“拿到成功响应”是两件事 |
| core 没有 `maxSteps`，防止失控的保护在哪？ | `packages/core/agent-loop/src/index.ts:303-357`；`packages/guard/repeat-tool-reminder/src/index.ts:1-7`；goal 的 `maxGoalRounds` |
| 用户中途取消时，为什么要把已经可见的文本提交为 `interrupted: true` 的 `assistant/message`？ | `agent.ts:462-503`：下一次请求要包含用户看到的东西 |
| 并行执行的工具，结果为什么必须按模型顺序提交？ | `tool-calls.ts:122-247`；`serialize.ts:130-145` 拒绝未配对的调用；确定性回放 |
| adapter 抛出的异常为什么要转成带内的 `finish{kind:'error'}`？ | `packages/llm/llm/src/index.ts:1160-1169`；只有这样重试才能做成策略插件 |
| `isConcurrencySafe` 为什么只认精确的 `true`？ | `packages/core/tools/src/index.ts:1309-1318`：分类按 fail closed 设计 |
| 重试计数为什么做成 session projection，而不是内存变量？ | `packages/llm/llm-retry/src/index.ts:125-138`：恢复会话后仍然正确 |
| goal、子 agent 结果、Stop hook 分别借用了 loop 的哪个入口？ | `followup`（`goal-round-driver/src/index.ts:164-192`）；`inject`/`steer`/`followup`（`manager.ts:1182-1195`）；`agent/turn-stopping` |

## 第 3 周：上下文、缓存、压缩，全都只是日志变换

这一周要建立一个模型：会话是一份只追加的事件日志，模型看到的是对这份日志做确定性 *surface* 折叠的结果。所有改变上下文的东西，包括系统提示词、AGENTS.md、技能目录、运行时事实和压缩摘要，都是带类型化来源（`source.kind`）的 surface 事件，而且都按“保护 provider 前缀缓存”来设计。

读完要能说出三条缓存规则：**前缀不可变**（日志只追加，node 0 受保护）；**变化追加在尾部**（运行时快照、指令、技能目录、工具增量、in-history 提示词）；**失效集中发生并留下记录**（series 开始或压缩时一次性合并，日志里有 `series` header 和 `replaceGeneration` 可查）。

### 一份真实快照：模型看到的就是这几行日志

先看一份录制快照的开头，它就是本周所有概念的实物。系统提示词是 surface node 0 上的一条 `system/message`（文本在快照里被替换成 `{{system}}` 令牌），请求里没有单独的 `system` 字段。

紧随其后的三条 `user/message` 依次是：用户原始提示、AGENTS.md 基线（包在 `<system-reminder>` 里）、运行时上下文快照（cwd、文件策略、审批设置）。每条都带 `surfaceOp: append`。cwd 和审批策略不写进系统提示词，因为系统提示词任何变化都会让整个前缀缓存失效。

这个场景的用户提示里故意放了 `scope</system-reminder>/task.txt` 这样的路径，测的正是指令渲染时的转义：文件内容里的 `</system-reminder>` 会被改写成 `<\/system-reminder>`，防止提前闭合外框（`render.ts:87-89`）。

```jsonl title="仓库原文 · snapshots/session/agent-instructions/session.v4.jsonl:1-13（每行截到 200 字符）"
{"type":"session","version":4,"id":"{{session:1}}","createdAt":0,"cwd":"{{cwd}}","isSeeded":false,"delegationDepth":0}
{"type":"permission/preset","data":{"preset":"danger-full-access"}}
{"type":"sandbox/mode","data":{"mode":"danger-full-access"}}
{"type":"approval/policy","data":{"policy":"never"}}
{"type":"agent/inbox/spliced","data":{"target":"next-turn","start":0,"inserted":[{"content":[{"type":"text","text":"Read nested/task.txt, then read scope</system-reminder>/task.txt with the read tool, …
{"type":"turn/start","data":{"turn":1}}
{"type":"agent/inbox/spliced","data":{"target":"next-turn","start":0,"removedCount":1,"inserted":[]}}
{"type":"step/start","data":{"turn":1,"step":1}}
{"type":"system/message","data":{"turn":1,"step":1,"message":{"role":"system","content":[{"type":"text","text":"{{system}}"}],"source":{"kind":"system-prompt"},"id":"{{message:2}}"}},"surfaceOp":"appe …
{"type":"user/message","data":{"content":[{"type":"text","text":"Read nested/task.txt, then read scope</system-reminder>/task.txt with the read tool, then reply DONE."}],"source":{"kind":"user"},"role …
{"type":"user/message","data":{"content":[{"type":"text","text":"<system-reminder>\nThe following workspace instructions may be relevant to your work. Use them as guidance when applicable. More specif …
{"type":"user/message","data":{"content":[{"type":"text","text":"Current runtime context. This snapshot supersedes earlier runtime-context snapshots.\n\nCurrent working directory: \"{{cwd}}\".\n\nCurr …
{"type":"request/header","data":{"header":{"config":{"provider":"deepseek-official","model":"deepseek-v4-flash"},"tools":"{{tools}}"},"reason":"initial"}}
```

```ts title="仓库原文 · packages/context/agent-instructions/src/render.ts:87-89"
function escapeInstructionFrameBody(body: string): string {
  return body.replaceAll(SYSTEM_REMINDER_CLOSE, '<\\/system-reminder>')
}
```

### 系统提示词变了：追加，还是改写 node 0？

`SystemPromptProjection.project()` 是第 6 条精髓最集中的代码。没有 head 时追加一条；路由**不支持** in-history 更新、或者本次开启了新的 request series、或者提示词为空时，把 node 0 之后的提示词节点清空并改写 node 0；否则（例如 `deepseek-flash` 这类 in-history 路由），只要最新文本变了，就在历史尾部**追加**一条新的 `system/message`。

背后的道理写在设计笔记 “in-history system prompt replacement” 里：改写 node 0 等于放弃整段缓存；但如果这一步本来就要开启新 series（缓存已经丢了），就顺便把追加的副本合并回 node 0，把账一次结清。

运行时上下文用同一套思路：`RuntimeContextProjection.project()` 只在渲染文本与上一份保留的快照不同时才产出一条新 user 消息，否则返回 `undefined`，什么都不写。

```ts title="仓库原文 · packages/core/agent-loop/src/runtime-context.ts:88-110"
  project(rendered: string, input: SystemPromptDecisionInput): SystemPromptCommit[] {
    const nodes = this.systemNodes()
    const head = nodes[0]
    if (head === undefined) {
      return [{ message: createSystemMessage(rendered), intent: { surfaceOp: 'append' } }]
    }
    const latest = nodes.findLast(node => node.text !== '') ?? head
    if (!input.inHistory || input.startsSeries || rendered.length === 0) {
      const updates = nodes.slice(1).filter(node => node.text !== '')
        .map(node => this.replace(node.seq, ''))
      if (head.text !== rendered) updates.push(this.replace(head.seq, rendered))
      return updates
    }
    if (latest.text === rendered) return []
    return [{ message: createSystemMessage(rendered), intent: { surfaceOp: 'append' } }]
  }

  private replace(seq: SessionSeq, text: string): SystemPromptCommit {
    return {
      message: createSystemMessage(text),
      intent: { surfaceOp: { op: 'replace', startSeq: seq, endSeq: seq }, sourceEventSeqs: [seq] },
    }
  }
```

```ts title="仓库原文 · packages/core/agent-loop/src/runtime-context.ts:150-163"
   * @returns a candidate user message, or `undefined` when no update is needed.
   */
  project(current: string, sections: readonly ContextSnapshotSection[]): UserMessage | undefined {
    if (this.retained === undefined && current.length === 0) return
    const snapshot = current.length === 0 ? CLEARED : current
    if (this.retained?.text === snapshot) return
    return createUserMessage({
      content: [{ type: 'text', text: snapshot }],
      // The cleared marker has no contributions left to attribute.
      source: sections.length === 0
        ? { kind: SOURCE }
        : { kind: SOURCE, form: 'snapshot', sections },
    })
  }
```

### 压缩：从 node 1 开始选区间，不拆工具配对，摘要必须更小

压缩阈值是 `floor(min(W × 0.8, W − O − 65,536))`：W 是 adapter 按路由报告的上下文窗口，O 是输出预留，65,536 是默认 headroom。超过阈值就触发；provider 报告上下文溢出时也会触发（这时 `retainTokens=0`）。

区间选择有三条硬约束。第一，surface node 0 上的 `system/message` 永远不进区间，所以“系统提示词 + 工具”这段前缀在压缩后依然命中缓存。第二，从尾部往前累加 token，保留约等于 `retainTokens` 的最近尾巴原样不动。第三，切点不能把 assistant 的工具调用和它的结果拆开，不平衡就继续往前挪。

摘要生成后还有一道检查：带外框的摘要估算 token 数必须**小于**被替换内容的路由 token 数，否则抛错放弃。压缩在日志里只是一条带 `surfaceOp.replace` 的 `user/message`，原始事件仍留在日志里。

```ts title="仓库原文 · packages/compaction/compaction-basic/src/config.ts:191-194"
  const thresholdTokens = Math.floor(Math.min(
    contextWindow * policy.thresholdRatio,
    pressureBudgetTokens,
  ))
```

```ts title="仓库原文 · packages/compaction/compaction-basic/src/region.ts:107-155"
/**
 * Resolve the next range starting at the first non-system surface node while
 * retaining a priced recent tail and never splitting an assistant
 * tool-call/result pair. A `system/message` at surface node 0 is never inside
 * the range; without one the range starts at node 0.
 * @param session - session supplying authoritative current surface positions.
 * @param measurement - unified pressure and surface measurement from the conversation meter.
 * @param retainTokens - minimum recent tail budget retained verbatim.
 * @returns the inclusive positional seq range to compact, or `null`.
 */
export function selectCompactableRange(
  session: Session,
  measurement: TokenMeasurement,
  retainTokens: number,
): { start: SessionSeq; end: SessionSeq } | null {
  const pricedNodes = measurement.nodes
  if (pricedNodes.length === 0) return null

  const surfaceNodes = session.surface.nodes
  if (surfaceNodes.length !== pricedNodes.length
    || surfaceNodes.some((seq, index) => seq !== pricedNodes[index]?.seq)) {
    throw new Error('compaction: token-meter surface does not match the current session surface')
  }
  // oxlint-disable-next-line typescript/no-non-null-assertion
  const firstIdx = systemHead(session, surfaceNodes[0]!) === undefined ? 0 : 1

  let accumulated = 0
  let keepFromIdx = pricedNodes.length
  for (let index = pricedNodes.length - 1; index >= 0; index -= 1) {
    // oxlint-disable-next-line typescript/no-non-null-assertion
    accumulated += pricedNodes[index]!.tokens
    keepFromIdx = index
    if (accumulated >= retainTokens) break
  }
  if (keepFromIdx <= firstIdx) return null

  while (keepFromIdx > firstIdx) {
    // oxlint-disable-next-line typescript/no-non-null-assertion
    if (toolPairingBalancedBefore(session, surfaceNodes[keepFromIdx]!)) break
    keepFromIdx -= 1
  }
  if (keepFromIdx <= firstIdx) return null

  // oxlint-disable-next-line typescript/no-non-null-assertion
  const first = surfaceNodes[firstIdx]!
  // oxlint-disable-next-line typescript/no-non-null-assertion
  const cutoff = surfaceNodes[keepFromIdx - 1]!
  return { start: first, end: cutoff }
}
```

```ts title="仓库原文 · packages/compaction/compaction-basic/src/region.ts:417-422"
  const framedSummaryTokenCount = dependencies.meter.estimateMessage(checkpointMessage)
  if (framedSummaryTokenCount >= prepared.shadowedRouteTokenCount) {
    throw new Error(
      `summary is not smaller than the shadowed content (${framedSummaryTokenCount} estimated framed tokens >= ${prepared.shadowedRouteTokenCount})`,
    )
  }
```

### 分叉只是复制前缀，再补一个 end-seed

会话持久化只有 JSONL 一种格式（SQLite 已删掉，理由见 `.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.md`），默认写成带校验和的 zstd 帧，200 ms 一批加 fsync，每个会话一个写者，用 `flock` 保证。持久化层从不截断或修复残缺的尾部：中断的 turn 由读取方追加合成的收尾事件。

分叉是最能体现“一切皆日志变换”的地方：`buildForkSeed` 复制到边界为止的事件前缀，追加一条 `session/end-seed {inherited: true}`，再补上未闭合 turn 的收尾事件。子会话从这份种子开始继续追加，前缀和父会话逐字节一致，缓存自然可以复用。

```ts title="仓库原文 · packages/core/session/src/fork.ts:21-29"
export function buildForkSeed(events: readonly SessionEvent[], boundary: SessionSeqType): SessionEvent[] {
  const prefix = events.slice(0, boundary + 1)
  prefix.push({
    type: 'session/end-seed', seq: SessionSeq(boundary + 1),
    // oxlint-disable-next-line typescript/no-non-null-assertion -- the caller validated this exact source event.
    time: events[boundary]!.time,
    data: { inherited: true },
  })
  return prefix.concat(openTurnClosers(prefix, { kind: 'forked' }))
```

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `.agents/notes/implemented/architecture/2026-09-02-system-prompt-as-surface-node.md` | 心智模型：系统提示词是 surface node 0，请求里没有 `system` 字段。**它写的 step 顺序已经过时，见最后一节** |
| 2 | `docs/subsystems/session.md:296-445,666-745,798-802` | `SurfaceOp`、`replaceGeneration`、`deriveMessages`（有缓存，结果冻结）、分叉、end-seed、“`event.data` 必须可 JSON 序列化” |
| 3 | `packages/core/system-prompt/src/index.ts:127-172,193-228,563-668` | `SECTION_ORDERS` 的中央分配、运行时上下文的另一套顺序、`toolOrder` 中的 `<unlisted-tools>`、`refreshContext` 与 `assemble` |
| 4 | `packages/core/agent-loop/src/runtime-context.ts`（164 行，全读） | 系统提示词投影规则（`88-103`）；运行时上下文只在变化时追加（`113-164`） |
| 5 | `.agents/notes/implemented/feature/2026-09-02-in-history-system-prompt-replacement.md` | “Decision rule” 表，以及 “Alternatives considered” |
| 6 | `.agents/notes/implemented/architecture/2026-09-20-dynamic-tool-updates.md` | 工具变化通过 `developer/message` 增量下发；同名工具 schema 变了，即使在 in-history 路由上也会让前缀失效 |
| 7 | `packages/context/agent-instructions/README.md`，`src/render.ts:16-17,87-89,348-405` | 完整的只追加上下文生产者：预算、截断、转义 `</system-reminder>` |
| 8 | `packages/skill/tool-skill/src/index.ts:179-245,256-336`，`packages/skill/tool-skill/README.md:75,126,135-137` | 渐进披露；目录按条目摘要比对，不按渲染后的文字比对 |
| 9 | `packages/compaction/compaction-basic/README.md`，`src/index.ts:158-176,269-345`，`src/region.ts:99-156,420-563`，`packages/compaction/compaction/src/tool-pairing.ts:112-126`，`src/summarizer.ts:22-23,33,71` | 两个触发点、区间选择、摘要变小检查、稳定性复核、事务提交、热前缀复用 |
| 10 | `.agents/notes/implemented/architecture/2026-07-20-routed-model-context-and-compaction-policy.md`，`compaction-basic/src/config.ts:153-215` | 容量 W 由 adapter 按路由提供；阈值公式 |
| 11 | `docs/subsystems/persistence.md`，`packages/session/session-persistence-jsonl/README.md:54-82,108,144-165`，`src/storage.ts:36,277-280` | 单写者、200 ms 批次加 fsync、`session/flush` 屏障、zstd 帧、`flock` |
| 12 | `packages/core/session/src/fork.ts:21-29`，`src/repair.ts:15-18,209-211`，`src/index.ts:1379-1398` | 分叉种子、`interruptedTurnClosers`、`TOOL_NOT_STARTED` 与 `TOOL_OUTCOME_UNKNOWN` |
| 13（加读） | `packages/core/session/src/surface.ts` | 想彻底弄懂 surface 折叠就读它，先从 `assertSystemHeadRewrite`（`:493,539`）读起 |

### 动手练习

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 手工折叠 surface | 拿 `snapshots/session/agent-instructions/session.v4.jsonl:1-12`，用纸笔折叠出模型实际看到的消息序列 | `system/message`（`{{system}}`）→ 用户提示 → AGENTS.md 基线 → 运行时上下文快照，每条都是 `surfaceOp: append` |
| 2. in-history 投影 | 在 `packages/core/agent-loop/tests/system-prompt-projection.spec.ts` 里加一个 case：在 in-history 路由上切换两次 plan 模式，然后压缩 | 先产生两个追加的系统节点，压缩后合并回 node 0 |
| 3. 指令预算 | 用 `maxBytes: 300` 和三层嵌套的 AGENTS.md 跑一次，对照 `snapshots/session/agent-instructions-budget` | 先丢最宽泛的文件，再截断最具体的文件，出现 `Workspace instruction budget …` 提示 |
| 4. 强制压缩 | 在 `modelPolicies` 里给回放模型配 `thresholdRatio: 0.05`，跑一个多步会话，然后 `grep '"compaction/'` | `compaction/start → summary → end`，以及带 `surfaceOp.replace` 的那条 `user/message` |
| 5. 技能目录 | 在 `.dsh/skills/` 下建一个技能，会话中途先改它的描述，再只改正文 | 改描述会追加一条替换目录消息；只改正文不产生目录消息 |
| 6. 分叉与修复 | 从某个 `turn/end` 处分叉，diff 父子两份 JSONL；再对一个在 turn 中间截断的日志调 `interruptedTurnClosers` | 共同前缀、`session/end-seed {inherited:true}`、`isSeeded`；合成的收尾事件 |
| 7. 度量缓存 | 跑一个 20 步的会话，中途切换一个工具，比较支持和不支持 `toolUpdate` 两种路由下的 `usage.cacheReadTokens` | 增量下发和 series 重开分别要付多少代价 |

### 自测题

| 问题 | 答案线索 |
|---|---|
| cwd、审批策略为什么不放进系统提示词，而要做成追加在历史里的 user 消息？ | in-history 设计笔记的 “Problem”；`runtime-context.ts:113-164` |
| 在 `deepseek-flash` 上，提示词变化为什么是追加，而不是改写 node 0？什么时候反过来合并？ | `runtime-context.ts:88-103`；`agent.ts:416-421`；“a series start already costs the cache” |
| 压缩区间为什么总从 node 1 开始？这对缓存意味着什么？ | `region.ts:107-155`：系统提示词加工具这段前缀仍然命中缓存 |
| 溢出恢复时 `retainTokens=0`，压力触发的压缩却不是，为什么？ | `packages/compaction/compaction-basic/src/index.ts:269-345` |
| 压缩锁为什么最后才释放？`session/end-seed` 解决什么问题？ | `docs/subsystems/compaction.md:19-21`；`docs/subsystems/session.md:739-743` |
| 持久化层为什么不截断、不修复残缺的尾部？ | `docs/subsystems/persistence.md`（Crash recovery）：“a single turn can be huge”；收尾由读取方追加 |
| 为什么删掉 SQLite 持久化，只保留 JSONL？ | `.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.md` |
| 技能目录为什么按条目摘要比对，而不比对渲染后的文字？ | `packages/skill/tool-skill/README.md:75` |

## 第 4 周：工具管线与“默认进沙箱，例外才审批”

这一周吃透两件事。第一件是工具调用的固定管线：`tool/call` 入日志 → `tools/pre-execute` waterfall（hook、审批）→ 单调 guard（只能拒绝）→ `tools/execute` 环绕 waterfall（超时）→ 工具体 → `tools/post-execute` → `finalizeContent` → `tools/result`。

第二件是两个独立的安全旋钮：沙箱模式（`read-only` / `workspace-write` / `danger-full-access`）和审批策略（`ask` / `never`）。普通命令不逐条审批，直接在沙箱里跑；只有“一次性、严格更宽”的升级请求才会问人；除 `allowed-once` 以外的所有结果都按 fail closed 处理。

还要注意 dsh 怎样分层：内核沙箱是真正的边界；fs 栅栏只是 containment；先读后改是为了正确性和并发安全；审批表达的是人的意图。

### 两个旋钮在默认产品里怎样组装

base bundle 把这些部件组装起来：`sandbox-policy` 的模式取 `$DSH_PERMISSION_MODE`，缺省 `workspace-write`；`approval` 的策略由同一个变量推导，只有 `danger-full-access` 时才是 `never`，其他都是 `ask`。三个 preset 把两个旋钮绑成常用组合。

`never` 的语义值得停下来想：它表示“拒绝”，不是“自动允许”。完全放开由沙箱模式 `danger-full-access` 表达，审批层从不替人自动批准。所以 `danger-full-access` + `never` 的组合里，请求升级会被确定性地拒绝，而这时也没有更宽的模式可升了。

```yaml title="仓库原文 · packages/bundle/base/cordis.patch.yml:235-271"
    - id: sandbox
      name: '@deepseek-ai/dsh-sandbox-local'

    - id: sandbox-policy
      name: '@deepseek-ai/dsh-sandbox-policy'
      config:
        mode: !!js process.env.DSH_PERMISSION_MODE ?? 'workspace-write'
        workspaceRoot: !!js process.cwd()

    - id: bash-sandbox
      name: '@deepseek-ai/dsh-bash-sandbox'
      disabled: !!js process.platform === 'win32'
      config:
        timeoutMs: 60000

    - id: pwsh-sandbox
      name: '@deepseek-ai/dsh-pwsh-sandbox'
      disabled: !!js process.platform !== 'win32'

    - id: approval
      name: '@deepseek-ai/dsh-user-approval'
      config:
        policy: !!js "(process.env.DSH_PERMISSION_MODE ?? 'workspace-write') === 'danger-full-access' ? 'never' : 'ask'"

    - id: permission
      name: '@deepseek-ai/dsh-permission-presets'
      config:
        presets:
          read-only:
            sandbox: read-only
            approval: ask
          workspace-write:
            sandbox: workspace-write
            approval: ask
          danger-full-access:
            sandbox: danger-full-access
            approval: never
```

### 升级协议：只能严格变宽，只批一次，拒绝就停下解释

模型想做沙箱外的事，要在 bash 调用里带上 `sandbox_permissions`（目标模式）和 `justification`（给用户看的一句理由）。`approveEscalation` 依次检查：目标等于当前模式就直接放行；不是**严格更宽**就抛错（这是执行期检查，不是 schema 约束，因为当前模式是每次调用的事实）；没有审批服务或没有 agent 可路由，也抛错。

审批结果是封闭的四种：只有 `allowed-once` 返回目标模式，并且只给发起请求的这一次调用用；`rejected` 的错误信息直接告诉模型 “it stays denied, so stop and explain instead of working around it”，堵住模型换个方式绕过去的路。

`WIDER_MODES` 表就是“严格更宽”的全部定义：`read-only` 可以升到另外两个，`workspace-write` 只能升到 `danger-full-access`。

```ts title="仓库原文 · packages/sandbox/sandbox/src/escalation.ts:28-31"
export const WIDER_MODES: Record<string, readonly SandboxMode[]> = {
  'read-only': ['workspace-write', 'danger-full-access'],
  'workspace-write': ['danger-full-access'],
}
```

```ts title="仓库原文 · packages/sandbox/sandbox/src/escalation.ts:171-208"
export async function approveEscalation<A, C>(request: EscalationRequest, approval: EscalationApproval<A, C>): Promise<SandboxMode> {
  const { requestedMode: mode, effectiveMode, justification, subject } = request
  if (mode === effectiveMode) return effectiveMode
  // Strict widening is an EXECUTION check against the call's effective mode —
  // deliberately not a schema constraint (the enum is the closed target
  // vocabulary; the effective mode is per-call truth).
  if (!(WIDER_MODES[effectiveMode] ?? []).includes(mode as SandboxMode)) {
    throw new Error(`sandbox escalation to "${mode}" is not strictly wider than this call's current "${effectiveMode}" mode`)
  }
  if (approval.approver === undefined) {
    throw new Error(`sandbox escalation to "${mode}" requires approval, but no approval service is composed`)
  }
  if (approval.agent === undefined) {
    throw new Error(`sandbox escalation to "${mode}" requires approval, but the call has no agent to route it through`)
  }
  // Self-contained for the audit trail: approval/asked stores this reason,
  // and the target mode is part of the grant's identity.
  const outcome = await approval.approver.request({
    agent: approval.agent,
    toolName: approval.toolName,
    callId: approval.callId,
    reason: `escalate sandbox to ${mode}: ${justification}`,
    displayReason: {
      en: `Allow this operation with ${mode} permissions: ${justification}`,
      zh: `允许本次操作使用 ${mode} 权限：${justification}`,
    },
    ...approval.signal ? { signal: approval.signal } : {},
  })
  switch (outcome) {
    // The schema enum already pinned `mode` to the closed target vocabulary;
    // the check above proved it is strictly wider.
    case 'allowed-once': return mode as SandboxMode
    case 'rejected': throw new Error(`the user rejected escalating this ${subject} to "${mode}"; it stays denied, so stop and explain instead of working around it`)
    case 'cancelled': throw new Error(`approval for escalating to "${mode}" was cancelled`)
    case 'unavailable': throw new Error(`sandbox escalation to "${mode}" requires approval, but no approval channel is available`)
    default: return assertNever(outcome, 'EscalationOutcome')
  }
}
```

### bash：超时转后台而不是杀掉，省略的字段运行时再查一次

前台 bash 命令本身就是一个 job，工具只是在等它。超时到了，命令转成后台 job 继续跑，而不是被杀掉：已经做了的工作不会丢，模型手里始终有 job id，可以用 `job_output` 取结果、`job_kill` 停掉。job 注册被拒绝时（达到上限等），才退回到“超时即杀”的老路，并记一条 warn。

另一个细节体现了 `packages/AGENTS.md:14` 的规则 “Enforce a decision in the operation that makes it”：部署关掉后台运行时，schema 里已经省略了 `run_in_background`，但执行时还要再检查一次，因为调用方仍可能传入未声明的键。

```ts title="仓库原文 · packages/shell/tool-bash/src/index.ts:379-384"
        timeoutMs: {
          type: 'number',
          description: promote
            ? 'Timeout in milliseconds. The executor applies its configured default and cap; on expiry the command moves to the background as a job instead of being killed.'
            : 'Timeout in milliseconds. The executor applies its configured default and cap, and kills the command on expiry.',
        },
```

```ts title="仓库原文 · packages/shell/tool-bash/src/index.ts:497-529"
        if (args.run_in_background === true) {
          // Undeclared keys are allowed, so schema omission also needs enforcement.
          if (!backgroundEnabled) {
            throw new Error('run_in_background is disabled for this deployment (enableRunInBackground: false)')
          }
          if (jobs === undefined) {
            throw new Error('background jobs unavailable: load @deepseek-ai/dsh-jobs and @deepseek-ai/dsh-tool-jobs')
          }
          // The caller owns cancellation until ctx.jobs commits detached ownership.
          if (exec.signal.aborted) throw toolAborted()
          const spec = ctx.shell.resolve({ ...request, onExpiry: 'none' })
          return { kind: 'background' as const, jobId: startJob(jobs, args, exec, spec).id, cwd: spec.workdir }
        }
        // A foreground call is a job the tool waits on, so the command is
        // visible and killable from the moment it starts and outlives the wait
        // when the timeout passes. Admission refused at the start (the owner's
        // job limit, no controller) runs the command under the deadline kill
        // instead, exactly as a composition without a registry does.
        if (jobs !== undefined && promote) {
          const spec = ctx.shell.resolve({ ...request, onExpiry: 'none' })
          let attached: StartedJob | undefined
          try {
            attached = startJob(jobs, args, exec, spec)
          } catch (error) {
            ctx.logger.warn(`bash: job registration refused, running in the foreground with the timeout kill instead: ${String(error)}`)
          }
          if (attached !== undefined) return waitOnJob(jobs, attached, exec, spec)
        }
        const spec = ctx.shell.resolve({ ...request, signal: exec.signal })
        const foreground = await ctx.shell.execute(spec)
        const result = await foreground.result()
        if (result.aborted) throw toolAborted()
        return { kind: 'foreground' as const, ...canonicalBashResult(result, spec.workdir) }
```

### 沙箱找不到后端就失败；fs 栅栏自认不是安全边界

本地沙箱按平台选 runner 链：Linux 先试 bwrap 再试 Landlock，macOS 用 Seatbelt，Windows 用受限 token 加 ACL。文件头写明：没有可用的隔离时 fail closed，绝不退回到原始 argv 直接执行。沙箱只管文件写入，不限制网络：bwrap 共享网络命名空间，Seatbelt 用 `allow default`。`web_fetch` 反而有严格的 SSRF 防护和 DNS 钉扎。

fs 栅栏的注释是一段很好的威胁建模示范：它是受信代码对模型控制的路径做的策略检查，先规范化再判断包含关系；“This is containment, not a security boundary”，对不受信**代码**的内核级隔离仍然是 `ctx.shell` 的职责；残留的 TOCTOU 被收窄并在这个威胁模型下接受。

另外，每个子进程启动前都会剥掉名字匹配 `/KEY|PASSWORD|SECRET|TOKEN/i` 的环境变量（`packages/subprocess/subprocess/src/index.ts:47`）。

```ts title="仓库原文 · packages/sandbox/sandbox-local/src/index.ts:1-6"
/**
 * Local sandbox backend. It selects the platform runner chain (Linux bwrap then
 * Landlock; macOS Seatbelt; Windows the ACL restricted-token runner), functionally probes
 * competing candidates once, and reports each wrap's enforcement and stderr
 * classification facts. Missing or unusable confinement fails closed rather
 * than returning the original argv.
```

```ts title="仓库原文 · packages/fs/fs-sandbox/src/index.ts:1-24"
/**
 * `SandboxedFileSystem`: the sandbox-enforcing implementation of the
 * `@deepseek-ai/dsh-fs` Service Definition. It extends `LocalFileSystem` so all
 * text-storage mechanics — resolve, stat, read/stream, list, the atomic
 * write and the read-match-write edit critical section — are the local
 * implementation's, verbatim; this package adds only the per-call POLICY fence
 * on the two mutations. Reads pass through untouched: every mode permits
 * reading.
 *
 * The fence is a policy check in TRUSTED code over a MODEL-CONTROLLED path,
 * NOT a kernel boundary — the operations are the seam's own (open, rename),
 * and only the target path is untrusted, so canonicalize-then-contain is the
 * complete answer to this surface. This is containment, not a security
 * boundary; kernel-grade isolation of untrusted CODE stays `ctx.shell`'s job
 * (`@deepseek-ai/dsh-bash-sandbox`). The residual
 * TOCTOU (an ancestor symlink swapped between the containment re-check and the
 * syscall) is narrowed by re-canonicalizing immediately before delegating and
 * is accepted for this threat model.
 *
 * Per-call policy: `read-only` denies every mutation; `workspace-write` allows
 * a mutation only when the target canonicalizes under the policy's workspace
 * root or a platform temp area from the shared `writableRoots` policy;
 * `danger-full-access` delegates unfenced. A denial throws the structured
 * `FS_SANDBOX_DENIED`.
```

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `docs/tool-execution-pipeline.md`（65 行），`packages/core/tools/src/index.ts:224-299,410-436,1133-1160,1499-1600,1840-1868` | `ToolDefinition`（`timeoutMs` 绝不发给模型）、`deferContext`/`concludeTurn`、`prepareExecution`、“已启动的工具体必须等到静止” |
| 2 | `docs/tool-catalog.md:8,16-49` | 目录由启动后的插件生成，完整性守卫保证没有工具漏掉文档 |
| 3 | `docs/subsystems/sandbox.md:9-200`，`packages/sandbox/sandbox/src/index.ts` | 模式只管文件效果、不管网络；策略按调用携带；`ConfinedArgv` |
| 4 | `packages/sandbox/sandbox/src/escalation.ts:28-89,171-208` | 完整的升级协议，以及给模型看的拒绝标记和提示文案 |
| 5 | `docs/subsystems/approval.md:19-85`，`packages/interaction/user-approval/src/index.ts:55-72` | `ask`/`never`；封闭的四种结果；`never` 在 waterfall 之前执行，后注册的 answerer 无法绕过 |
| 6 | `packages/bundle/base/cordis.patch.yml:235-294` | 默认产品怎样组装这些部件 |
| 7 | `packages/shell/tool-bash/src/index.ts:202-555`（重点 `207-249,379-399,477-529`） | 升级字段、以 job 承载的前台命令、超时转后台、运行时重查省略的字段 |
| 8 | `docs/subsystems/shell.md`，`packages/shell/bash-sandbox/src/index.ts:92-128,163-167`，`packages/shell/bash-local/src/index.ts:35-38,102-106` | 结果中各项事实分开报告；先判 runner 失败，再判是否被拒绝；默认上限 |
| 9 | `packages/sandbox/sandbox-local/src/index.ts`（583 行），`src/profiles.ts:16-58` | 平台 runner 链、功能探测、没有可用后端就失败 |
| 10 | `native/system/docs/cli-contract.md:7-45`，与 `docs/postmortem/0004-landlock-partial-notice-misclassified-child-failures.md:7-70` 一起读 | 原生边界的约定，以及它在实践中怎样出错 |
| 11 | `packages/fs/fs-sandbox/src/index.ts:1-25,118-141`，`packages/fs/fs-observation-policy/src/index.ts:28-122`，`packages/fs/fs-local/src/fsio.ts:601-649` | containment；先读后改加 CAS；原子写入 |
| 12 | `packages/subprocess/subprocess/src/index.ts:40-80`，`packages/terminal/terminal-bash/src/session.ts:549-596`，`src/index.ts:36-60` | 凭据清洗；PTY 就绪判断（OSC 133;D 标记加 `/proc` 探测）；模式变更栅栏 |
| 13 | `packages/schedule/schedule/src/runtime.ts`（166 行），`packages/experimental/webhook/src/session.ts:107-155` | 无人值守就是“普通会话加一个持久触发器” |

### 动手练习

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 两旋钮矩阵 | 画 3 种模式 × 2 种策略的矩阵，标出 `cordis.patch.yml:259-271` 里三个 preset 占了哪几格 | 哪些组合没被 preset 覆盖，`custom` 怎样推导 |
| 2. 走一遍升级流程 | 默认 workspace-write 下让模型往 cwd 之外写文件，审批时拒绝 | `[sandbox: file access denied under <mode> mode]` → 升级提示 → 审批 → 拒绝后模型停下来解释 |
| 3. `never` 的语义 | 设 `DSH_PERMISSION_MODE=danger-full-access` 后再尝试升级 | `approval/policy` 为 `never`，升级被确定性拒绝 |
| 4. 分支表 | 读 `approveEscalation`，列出所有分支 | 哪些不需要审批，哪些抛错，哪些去问人 |
| 5. 拦截插件 | 写一个 `tools/pre-execute` 插件，拒绝含 `rm -rf` 的 `bash` 调用 | 结果走 `Error:` 路径（`packages/core/tools/src/index.ts:1525-1535`） |
| 6. 复现 PM-0004 | 写一个假 runner：先打印 `landlock-run: partial enforcement…` 再 `exit 1`；然后读 `packages/shell/bash-sandbox/tests/partial-landlock.spec.ts` | 为什么按前缀匹配会误判，`RunnerFailureRule` 怎样修好它 |
| 7. 先读后改 | 不先读文件就让工具去 edit；再让两个写者竞争同一个文件 | `FS_NOT_OBSERVED`；CAS 冲突 |
| 8. 环境清洗与 PTY | `export FOO_TOKEN=x` 后启动 dsh，在 bash 里 `env \| grep TOKEN`；在启用 `terminal_*` 的会话里分别跑 `python3 -c 'input()'` 和 `sleep 10` | 变量被清洗掉；`waitReason` 分别为 `stdin_read`、`inferred_idle`/`timeout` |

### 自测题

| 问题 | 答案线索 |
|---|---|
| 为什么普通命令不逐条审批？ | 避免审批疲劳；审批只留给一次性、严格更宽的升级（`escalation.ts:28-41`） |
| `never` 为什么表示“拒绝”，而不是“自动允许”？ | `docs/subsystems/approval.md:27-45`：完全放开由沙箱模式表达 |
| bash 超时后为什么转成后台 job，而不是直接杀掉？ | `tool-bash/src/index.ts:379-384,508-524`：不丢已做的工作，模型手里始终有 job id |
| schema 里已经省略了某个字段，为什么 execute 时还要再检查一次？ | `tool-bash/src/index.ts:497-501`；`packages/AGENTS.md:14` |
| `working_directory` 改了 cwd，为什么沙箱根不跟着变？ | `docs/subsystems/working-directory.md:5-13`；`docs/subsystems/sandbox.md:43-47`：“我在哪”和“我能碰什么”是两回事 |
| 沙箱为什么设计成“包装 argv”？ | `docs/subsystems/sandbox.md:112-150`：能和 SSH、PTY 组合，也方便用假 runner 测试 |
| runner 失败和沙箱拒绝为什么必须分开判断？ | `docs/postmortem/0004-…md:50-55`：“a shared prefix is not a protocol” |
| schedule 为什么只补最近一次错过的触发？webhook 为什么不重试？ | `docs/subsystems/schedule.md:142-148`；`docs/subsystems/webhook.md:21-25`：不重放可能已经执行过的动作 |

## 第 5 周：前端只是组合，测试把 agent 当确定性程序

这一周理解两件事。第一，所有“前端”都只是 profile：headless、SDK、ACP、Web 共用 `dsh-base`，只在最后一层 app bundle 上不同，而且没有任何协议会推送日志里不存在的内容。第二，dsh 的测试哲学：优先用真实实现而不是 mock；验证外部世界，而不是 agent 的自述；走真实入口路径；行覆盖率是必要条件，但永远不是充分条件。

四篇 postmortem 讲的是同一件事：**测试证明的东西，不一定是产品实际交付的样子。**

### SDK 就是一个 bundle：stdout 只属于 JSON-RPC

SDK 应用对 base 只做了很少的事：关掉用 LLM 生成会话标题的插件，插入 `sdk-app-startup` 和 `sdk-jsonrpc-server` 两行。文件第一行就是它唯一的约定：“Stdout belongs exclusively to JSON-RPC”。

协议本身很小：6 个请求、4 种通知，以 NDJSON 走 stdio。`session/prompt` 只返回一个持久的入队回执 `messageId`；之后的一切都通过 `session.event` 通知推送，而通知里装的就是会话日志的事件信封。TypeScript 客户端和 Python SDK 都是启动 `dsh --profile sdk` 子进程。SDK 不需要自己的事件模型，因为日志就是事件模型（`AGENTS.md:157` “Both SDKs project the loop”）。

```yaml title="仓库原文 · packages/bundle/sdk-app/cordis.patch.yml:1-16"
# The SDK application over dsh-base. Stdout belongs exclusively to JSON-RPC.

- id: session-title-llm
  disabled: true

- insert:
    - id: sdk-app-startup
      name: '@deepseek-ai/dsh-sdk-app'
      config:
        profile: sdk

    - id: sdk-jsonrpc-server
      name: '@deepseek-ai/dsh-sdk-jsonrpc-server'
      inject: [sdkAppStartup, loader]
      config:
        maxTokensAsSuccess: !!js "process.env.DSH_MAX_TOKENS_AS_SUCCESS === undefined ? true : JSON.parse(process.env.DSH_MAX_TOKENS_AS_SUCCESS)"
```

```ts title="仓库原文 · packages/sdk/protocol/src/types.ts:35-59"
/** One user turn on one SDK session. */
export interface SessionPromptParams {
  /** The SDK-side session id; an unknown id lazily creates the agent+session pair. */
  sessionId: string
  /** The prompt content blocks, sent verbatim as the user message. */
  contentBlocks: SdkPromptContentBlock[]
}

/** Inline raster input admitted into the runtime's durable attachment store. */
export interface SdkEncodedImageBlock {
  type: 'image'
  /** Canonical base64-encoded raster bytes. */
  data: string
  /** Declared raster MIME type, verified during admission. */
  mimeType: 'image/png' | 'image/jpeg' | 'image/webp' | 'image/gif'
}

/** SDK prompt input: ordinary durable blocks plus inline images awaiting admission. */
export type SdkPromptContentBlock = ContentBlock | SdkEncodedImageBlock

/** Durable enqueue receipt for one prompt. */
export interface SessionPromptResult {
  /** Identity of the queued user message. */
  messageId: string
}
```

### 录制会话快照：换掉 adapter，其余都是真的

快照测试的核心是一个补丁：`cordis.snapshot.yml` 关掉真实的 DeepSeek adapter，插入 `dsh-llm-replay`，从提交进仓库的 JSONL 回放模型输出。被测进程仍然通过 `dsh` CLI 和真实 profile 启动，`snapshots/AGENTS.md` 明确禁止为测试另开入口。

一个场景目录里放着多份期望输出：会话日志本身、SDK 通知流、系统提示词（`system-prompt.expected.md`）、工具 schema（`tool-schemas.expected.json`）、结果和改动后的工作区。系统提示词和工具 schema 在日志里被替换成 `{{system}}`、`{{tools}}` 令牌，各自有一份可读的 sidecar，所以 prompt 一漂移，PR 里就能看到 diff。最后一句规则尤其值得记住：“Model prose and tool-result text do not prove the external effect”，外部效果要用 `workspace.expected/` 单独验证。

```yaml title="仓库原文 · snapshots/sdk/text-turn/cordis.snapshot.yml"
# Keyless TypeScript SDK replay patch over the live profile patch.

- id: llm-deepseek
  name: '@deepseek-ai/dsh-llm-deepseek-api-key'
  disabled: true

- insert:
    - id: llm-replay
      name: '@deepseek-ai/dsh-llm-replay'
      config:
        providers:
          - id: deepseek-official
            name: DeepSeek
            models:
              - id: deepseek-v4-flash
```

```text title="仓库原文 · ls snapshots/sdk/text-turn/"
cordis.snapshot.yml
cordis.yml
feedback-producer.mjs
notifications.expected.jsonl
result.expected.json
session.v2.jsonl
session.v3.jsonl
session.v4.jsonl
snapshot.yml
system-prompt.expected.md
tool-schemas.expected.json
```

### 四篇 postmortem：测试没覆盖到实际交付的东西

| # | 根因 | 为什么漏过了 |
|---|---|---|
| 0001 | 多余的 `export default` 让插件 Loader 丢掉了插件的服务声明（`inject`） | 178 个绿色单测、100% 行覆盖，但测试用 `ctx.plugin()` 手工挂载，绕过了 Loader；本地还有过期的 `lib/` |
| 0002 | 一个不在求值位置的 `!!js` 表达式让文件系统工具被永久禁用 | 快照 refresh 把坏掉的输出当成了期望值；后来加了守卫，拒绝 `UNKNOWN_TOOL` |
| 0003 | agent 验证的是一个替身服务器，而不是用户正在用的 GUI | 当前 GUI 的 URL 和运行模式对模型不可见 |
| 0004 | 无害的 Landlock 提示加一次正常的非零退出，被报告成沙箱失败 | 按共同的文本前缀分类失败：“a shared prefix is not a protocol” |

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `apps/cli/README.md:5-46`，`apps/cli/reference/README.md:11,30,53,137` | 唯一的启动器；补丁分层优先级；`!!js` 读命令行参数时被整行替换覆盖的陷阱；凭据解析顺序 |
| 2 | `apps/cli/composition.md:1-120` | 生成出来的 base 树（约 60 行） |
| 3 | `packages/sdk/protocol/src/types.ts:15-146` → `transport.ts:1-60` → `packages/sdk/server/src/server.ts:154-188,324-350` → `packages/sdk/client/src/api.ts:195-243`，`launch.ts:128-150` | SDK 的完整闭环：6 个请求，通知直接转发 `SessionEvent` 信封 |
| 4 | `packages/bundle/sdk-app/cordis.patch.yml:1-18`，`packages/bundle/headless/src/json-stream.ts:1-19` | stdout 只属于 JSON-RPC；`--json` 只从已提交的 `assistant/message` 投影 |
| 5 | `.agents/notes/implemented/simplification/2026-07-23-acp-automation-only-protocol.md:11-57`，`packages/acp/acp/src/index.ts:1-10,160-193`，`src/updates.ts:1-36` | ACP 为什么砍成只做自动化，以及被否决的方案 |
| 6 | `docs/api-gateway.md:9-163`，`packages/client/connection/README.md:39-56` | `@Remote` 生成的类型化 RPC；会话事件流不是 Remote 方法；token 换 cookie，再加 Host/Origin 检查 |
| 7 | `docs/testing.md:9-55` | 测试分层和原则 |
| 8 | `snapshots/AGENTS.md:3-15`，`snapshots/sdk/text-turn/`（全部文件），`snapshots/sdk/sdk.snapshot.ts:1-9` | 录制会话快照 |
| 9 | `packages/test-support/llm-replay/README.md`，`llm-mock-server/README.md`，`session-snapshot/README.md`，`agent-loop-testkit/README.md` | 测试支撑包 |
| 10 | `docs/postmortem/0001-acp-default-export-drops-inject.md`，然后 0002 到 0004 | 每篇都有“为什么所有安全网都漏掉了”和对应的守卫措施 |
| 11 | `benchmarks/AGENTS.md:3-18`，`.agents/notes/README.md:9-45` | 性能预算写成源码常量，不允许环境变量覆盖；Agent Notes 的生命周期 |
| 12 | `packages/core/agent-loop/tests/contract-regressions.spec.ts` | “永久合约回归测试”该怎么写 |

### 动手练习

下面的最小命令集是根据仓库配置推断的，**没有实际跑过**：`pnpm install`；`pnpm run test:docs`（不需要构建，见 `AGENTS.md:99`）；`pnpm exec vitest run packages/sdk/protocol`；`pnpm run test:snapshot -t text-turn`（默认 replay 模式，不需要 key）；有 key 时再跑 `pnpm dsh --profile headless "task"`。

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 手写 JSON-RPC 客户端 | 用约 30 行代码 `spawn('dsh',['--profile','sdk'])`，依次发 `initialize` 和 `session/prompt`；用 `pnpm run mock:llm` 或 llm-replay 补丁避免消耗 key | 通知流；`session.event` 带的就是完整的日志信封 |
| 2. 两份文件对读 | 把 `snapshots/sdk/text-turn/notifications.expected.jsonl` 和同目录的 `session.v4.jsonl` 并排读 | SDK 通知等于日志事件加上 seq 和时间 |
| 3. 让快照 diff 出来 | 在一个 SDK 场景里改一句工具描述，然后跑 `test:snapshot` | `tool-schemas.expected.json` 出现 diff：模型可见的部分本身就是回归测试对象 |
| 4. 复现 PM-0001 | 给一个玩具插件加 `export default apply`，分别用 `ctx.plugin()` 和 Loader 加载 | Loader 的 `unwrapExports` 优先取 `.default`，`inject` 就丢了 |
| 5. 信任分层 | `dsh web --no-open` 之后，不带 cookie 去 curl `/api/...`，再带一个伪造的 `Origin` | 分别得到 401 和 403 |
| 6. 从规则找到门禁 | 从 `AGENTS.md` 挑一条规则（例如不新增 `as unknown`，`:143`），找到执行它的 `verify-*` 脚本和对应的 spec | 规则怎样变成机器能检查的东西 |

### 自测题

| 问题 | 答案线索 |
|---|---|
| `HarnessSession.run` 为什么丢掉自己 messageId 的 inbox 回执之前的所有通知？ | `packages/sdk/client/src/api.ts:195-243` |
| SDK 为什么不定义自己的事件模型？ | `AGENTS.md:157` “Both SDKs project the loop”；`types.ts:89-136` |
| ACP 为什么要砍到只剩自动化？ | ACP 笔记 `:11-13`：早先的 bridge 已经长成了 “second interactive product UI” |
| 快照为什么把系统 prompt 和工具 schema 也当作期望输出？ | `snapshots/AGENTS.md:11`：prompt 一漂移，PR 里就能看到 diff |
| PM-0001 有 178 个绿色单测、100% 行覆盖，为什么还是没发现问题？ | `docs/postmortem/0001-…md:13,89-98`：手工挂载绕过了 Loader，本地还有过期的 `lib/` |
| 为什么说“快照 refresh 是在生产 fixture，不是在做正确性审查”？ | `docs/postmortem/0002-…md:43-47` |
| benchmark 预算为什么不允许用环境变量覆盖？ | `benchmarks/AGENTS.md:3-18` |

## 结业项目：替换一个 seam，再追穿一份快照

结业项目有两部分，最好都做。**A 检验你能不能按 dsh 的方式扩展它，B 检验你能不能按 dsh 的方式读懂它。**

### A：用插件替换重试策略，不改 loop 一行

先写一份 `--patch`：把 base 里的 `llm-retry` 行（`packages/bundle/base/cordis.patch.yml:94`）设为 `disabled: true`，再插入你自己的行。插件监听 `agent/request-error`（签名在 `packages/core/agent/src/runtime-types.ts:353`），只对 `RATE_LIMIT` 返回 `{ kind: 'retry' }`，其他情况调 `next()` 往下传。

要遵守第 1 条精髓：重试之前先往日志里写一个事件，计数器做成从日志折叠出来的 projection，不用内存变量。右边的代码是按 `llm-retry` 的结构写的骨架，只用于说明思路，没有运行过；事件类型声明、`stateSchema` 和等待逻辑要照 `packages/llm/llm-retry/src/index.ts:108-192` 补全。

验收标准全部取自仓库自己的规则：通过 HMR 安全测试，卸载时所有注册都被撤销（`packages/AGENTS.md:17`）；有一个经 Loader 启动的真实组合测试，而不是 `ctx.plugin()` 手工挂载（`packages/AGENTS.md:7`、`docs/testing.md:39-41`）；模块里没有 `export default apply`（PM-0001）；用 `llm-mock-server` 返回 429，能在 JSONL 里看到你的事件；最后录一个无 key 的快照场景。

```yaml title="示意（未运行）· my.patch.yml"
- id: llm-retry
  disabled: true

- insert:
    - id: my-rate-limit-retry
      name: 'my-rate-limit-retry'
```

```ts title="示意（未运行）· my-rate-limit-retry/src/index.ts"
import type { Context } from '@deepseek-ai/cordis'
import type { RequestErrorAction } from '@deepseek-ai/dsh-agent'

export const name = 'my-rate-limit-retry'
export const inject = ['agents', 'sessionProjections']

const MAX_RETRIES = 3

// 不要写 export default（PM-0001）
export function apply(ctx: Context): void {
  // 计数器从日志折叠出来：step/start、turn/end 清零
  ctx.sessionProjections.register({
    key: 'myRateLimitRetry',
    stateVersion: 1,
    stateSchema: countSchema,          // countSchema、delay 需自行定义，照 llm-retry 用 zod 声明
    init: () => 0,
    apply: (count, event) =>
      event.type === 'step/start' || event.type === 'turn/end' ? 0
        : event.type === 'my-retry/scheduled' ? count + 1
          : count,
  })

  // ctx.on 返回的注册在插件卸载时自动撤销（HMR 安全）
  ctx.on('agent/request-error', async (payload, next): Promise<RequestErrorAction> => {
    const { agent, turn, step, failure, signal } = payload
    if (failure.code !== 'RATE_LIMIT') return next()
    const count = ctx.sessionProjections.stateOf(agent.session, 'myRateLimitRetry') as number
    if (count >= MAX_RETRIES) return next()
    // 先写日志，再等待，再请求重试
    agent.session.append('my-retry/scheduled', { turn, step, retry: count + 1 })
    await delay(failure.providerRetryAfterMs ?? 1000, signal)
    if (signal.aborted) return
    return { kind: 'retry' }
  })
}
```

想挑战更难的，可以改做一个 `tools/pre-execute` 策略插件，实现 core 里没有的“命令白名单”：`git status` 直接放行，其余交给原管线。core 里没有 glob 风格的命令 allow/deny 列表，这类策略目前只存在于外部 hook 桥接里。

### B：把一份录制快照从 JSONL 追到代码

先选 `snapshots/sdk/text-turn/`，它的期望文件最全；熟练之后换成带工具调用的 `snapshots/sdk/ptc-turn/`。对 `session.v4.jsonl` 的每一行写四个注释：写出它的代码位置（`文件:行号`）；它的 `surfaceOp`；它被追加之后 `deriveMessages()` 推导出的请求变成了什么样；它有没有改变可缓存的前缀。

然后对照 `notifications.expected.jsonl`，确认 SDK 通知与日志一一对应；在 text-turn 里再对照 `system-prompt.expected.md` 和 `tool-schemas.expected.json`。注意 `max-tokens-continue/` 只有 `session.vN.jsonl` 和 `snapshot.yml`，没有通知期望文件，只适合第 2 周的练习 2。

最后做一次变异实验：改动一个 prompt section 的文本，用 replay 模式重跑，先预测哪些期望文件会 diff，再验证。交付物是注释过的 JSONL，加一页“这份日志证明了哪些不变量”，至少覆盖：每个 `turn/start` 都有对应的 `turn/end`；`tool/result` 引用了它对应调用的 seq；持久 append 先于流的 `end` 帧；系统提示词位于 node 0。**不运行任何东西，就能准确预测一次改动会产生哪些事件和 diff，这是你真正学会 dsh 的标志。**

```jsonl title="仓库原文 · snapshots/sdk/text-turn/session.v4.jsonl（每行截到 200 字符）"
{"type":"session","version":4,"id":"{{session:1}}","createdAt":1785097381464,"cwd":"{{cwd}}","isSeeded":false,"delegationDepth":0}
{"type":"permission/preset","data":{"preset":"workspace-write"}}
{"type":"sandbox/mode","data":{"mode":"workspace-write"}}
{"type":"approval/policy","data":{"policy":"ask"}}
{"type":"agent/inbox/spliced","data":{"target":"next-turn","start":0,"inserted":[{"content":[{"type":"text","text":"Reply with exactly: SDK snapshot OK"}],"source":{"kind":"user"},"role":"user","id":" …
{"type":"turn/start","data":{"turn":1}}
{"type":"agent/inbox/spliced","data":{"target":"next-turn","start":0,"removedCount":1,"inserted":[]}}
{"type":"step/start","data":{"turn":1,"step":1}}
{"type":"system/message","data":{"turn":1,"step":1,"message":{"role":"system","content":[{"type":"text","text":"{{system}}"}],"source":{"kind":"system-prompt"},"id":"{{message:2}}"}},"surfaceOp":"appe …
{"type":"user/message","data":{"content":[{"type":"text","text":"Reply with exactly: SDK snapshot OK"}],"source":{"kind":"user"},"role":"user","id":"{{message:1}}"},"surfaceOp":"append"}
{"type":"user/message","data":{"content":[{"type":"text","text":"Current runtime context. This snapshot supersedes earlier runtime-context snapshots.\n\nCurrent working directory: \"{{cwd}}\".\n\nCurr …
{"type":"request/header","data":{"header":{"config":{"provider":"deepseek-official","model":"deepseek-v4-flash"},"tools":"{{tools}}"},"reason":"initial"}}
{"type":"request/context","data":{"provider":"deepseek-official","model":"deepseek-v4-flash"}}
{"type":"session/title","data":{"title":"Reply with exactly: SDK snapshot","messageSeqs":[8],"source":{"kind":"fallback"}}}
{"type":"session-log-deepseek/delivery-accepted","data":{"sessionId":"{{session:1}}","sessionFormatVersion":4,"throughSeq":12}}
{"type":"assistant/message","data":{"turn":1,"step":1,"message":{"role":"assistant","content":[{"type":"reasoning","text":"The user wants me to reply with exactly \"SDK snapshot OK\". Let me do that." …
{"type":"step/end","data":{"turn":1,"step":1}}
```

```jsonl title="仓库原文 · snapshots/sdk/text-turn/notifications.expected.jsonl:1-6（每行截到 200 字符）"
{"method":"session.event","params":{"sessionId":"{{session:1}}","event":{"type":"agent/inbox/spliced","seq":3,"time":0,"data":{"target":"next-turn","start":0,"inserted":[{"content":[{"type":"text","te …
{"method":"session.status","params":{"sessionId":"{{session:1}}","status":"running"}}
{"method":"session.event","params":{"sessionId":"{{session:1}}","event":{"type":"turn/start","seq":4,"time":0,"data":{"turn":1}}}}
{"method":"session.event","params":{"sessionId":"{{session:1}}","event":{"type":"agent/inbox/spliced","seq":5,"time":0,"data":{"target":"next-turn","start":0,"removedCount":1,"inserted":[]}}}}
{"method":"session.event","params":{"sessionId":"{{session:1}}","event":{"type":"step/start","seq":6,"time":0,"data":{"turn":1,"step":1}}}}
{"method":"session.event","params":{"sessionId":"{{session:1}}","event":{"type":"system/message","seq":7,"time":0,"data":{"turn":1,"step":1,"message":{"role":"system","content":[{"type":"text","text": …
```

## 读的时候要留意：文档与代码对不上的地方

下面这些地方，文档或注释和代码对不上。遇到时**以代码为准**；逐条弄清楚“为什么会对不上”，本身就是很好的练习。

### 一条注释和 adapter 代码说的不一样：`TokenUsage`

`TokenUsage` 的注释说，像 DeepSeek 这样把缓存命中折算进 `prompt_tokens` 的 provider，adapter 要把它减掉。但 dsh 的 DeepSeek adapter 走的是 Anthropic 兼容的 `/v1/messages`，usage 字段本来就是各自独立的 `input_tokens` / `cache_read_input_tokens` / `cache_creation_input_tokens`，直接一一映射，没有任何减法；`reasoning_content`、`prompt_cache_hit_tokens` 在这个 adapter 里根本不出现。

熟悉 OpenAI 风格 DeepSeek API 的读者要校准预期：这里的 DeepSeek 是 Messages API 形态。

```ts title="仓库原文 · packages/llm/llm/src/types.ts:167-176"
/**
 * Token accounting for one model call (cache fields are optional).
 *
 * Counts are DISJOINT: `inputTokens` is uncached input only; cached input is
 * reported separately as `cacheReadTokens`/`cacheWriteTokens` (billed input =
 * sum of the three). Adapters whose providers fold cache hits into a total
 * prompt count (DeepSeek's `prompt_tokens`) subtract them out.
 */
export interface TokenUsage {
  inputTokens: number
```

```ts title="仓库原文 · packages/llm/llm-deepseek/src/translate.ts:34-43"
function updateUsage(usage: TokenUsage, raw: unknown): void {
  const fields = object(raw)
  const keys = { input_tokens: 'inputTokens', output_tokens: 'outputTokens', cache_read_input_tokens: 'cacheReadTokens', cache_creation_input_tokens: 'cacheWriteTokens' } as const
  for (const [wire, local] of Object.entries(keys)) {
    const value = fields[wire]
    if (value === undefined) continue
    if (!Number.isSafeInteger(value) || (value as number) < 0) return malformed(`invalid ${wire}`)
    usage[local] = value as number
  }
}
```

### 其余不一致与过时之处

| 位置 | 文档或注释说的 | 代码或现状 | 值得学到什么 |
|---|---|---|---|
| `.agents/notes/implemented/architecture/2026-09-02-system-prompt-as-surface-node.md`（“Ownership in the loop”） | `preStep` 投影系统提示词；顺序是“commit `system/message` → commit `user/message`s → `agent/request` waterfall → `request/header`” | `step()` 的每次尝试先调 `prepareRequest()`（跑 `agent/request` 和 `prepareCall`，`agent.ts:564-613`），然后才投影并提交 `system/message` 和用户消息（`agent.ts:410-441`）。投影依赖 `preparedCall.systemPromptUpdate`，所以必须先绑定路由 | 标着 implemented 的设计笔记也会落后于代码 |
| `docs/postmortem/0002-js-expression-disabled-filesystem-tools.md:9-19` 对比 `AGENTS.md:124` | postmortem 说 `!!js` 只在 `config` 中求值，写在 `disabled` 上是一个恒为真值的对象 | 现在 `disabled` 也会求值：vendor 本地修改 #18 “Entry `disabled` interpolation”（`vendor/README.md:50`），base 里就有 `disabled: !!js "!ctx.get('profileContext')"` | postmortem 是事故当时的快照；对照 vendor 修改日志能看出框架之后怎样演进 |
| `BENCHMARK.md:3` | 运行 “the `jsonrpc-agent` minimal variant” | 现在叫 `sdk-minimal`，`docs/user` 和 `python/` 里都找不到 `jsonrpc-agent` | 引用已经过时 |
| `packages/sdk/server/src/server.ts:187`，`packages/acp/acp/src/index.ts:186` | — | `serverInfo.version` 和 `agentInfo.version` 都写死为 `'0.0.1'`，与包版本无关 | 是有意为之还是遗漏，没能确认 |
| `apps/cli/src/args.ts:10-11,92-99`，`apps/cli/README.md:28` | 帮助示例里有 `dsh --profile tui --resume <id>` | 本仓库没有 TUI，`apps/` 下只有 `cli`、`desktop`、`desktop-host`、`web` | TUI 是外部安装的 profile |
| `packages/webhook/` | 看名字会以为 webhook 代码在这里 | 空目录，真实代码在 `packages/experimental/webhook*` | 以目录内容为准，不能只看名字 |
| `benchmarks/conversation-fold`，`benchmarks/agent-continuation` | 名字像在测压缩和续写 | 前者测 Web 客户端把流式增量折叠成紧凑记录，后者是长历史性能测试 | 这里的 “fold” 指 UI 投影 |
| 关于 “checkpoint” | 搜索结果里有不少 checkpoint | 都是持久化 flush、`agent/turn-stopping` 检查点和 Auto review 的角色，**没有文件编辑的撤销或回滚** | 回滚交给 git 或用户，与 `SAFETY.md` “keep backups” 一致 |
| 安全模型的不对称 | — | bash 沙箱不限制网络（`profiles.ts:16-58`），`web_fetch` 却有 SSRF 防护和 DNS 钉扎（`packages/web/web-fetch-http/src/network.ts:1-15`） | 沙箱里的 `curl` 可以访问任何地址；`SAFETY.md:7,13` 明说没有经过安全审计 |
| 自认的局限 | — | fs 栅栏自称 “containment, not a security boundary”；压缩默认值 0.8/0.16 “no corpus-backed guidance”；`CHARS_PER_TOKEN = 4` 会低估 CJK 文本（`packages/llm/token-meter/src/estimate.ts:13`） | 这些是诚实写明的边界，别误当成保证 |
| 行号精度 | — | 少数行号是推算的，例如 `agent.ts` 中工具增量那段约在 `655-664`，`compaction-basic/src/index.ts` 的溢出路径约在 `190-250` | 打开文件后先 grep 函数名再定位 |

## 结语：最值得抄的是日志纪律，不是插件系统

如果只能从 dsh 带走一样东西去造自己的 agent，最值得抄的不是插件系统，而是**“请求从日志推导、绝不从内存拼装”这条纪律**。插件化、per-agent scope、typert 这些机制都很精巧，但它们回答的是“怎样装卸功能”。日志纪律回答的问题更根本：怎样让压缩、分叉、恢复、回放、快照测试、SDK、UI 全都收敛到同一个机制上，同时让 DeepSeek 的前缀缓存自然命中。

代价也写在代码里：事件类型多，顺序规则多，持久格式只能做相邻迁移，TS 要维护两个 program，框架要自己 vendor 和加固。这五周的计划，本质上是带你逐项看清这份代价换来了什么。

读完五周之后的下一站：`surface.ts` 中 surface 折叠的完整实现、`ptc.ts` 和工具 schema DSL、preset 怎样用 `ctx.isolate` 给每个 Agent 建立独立的服务领域、浏览器端的 `client/web` 启动内核和 `client/modules` 模块系统，以及 Desktop IPC 的消息词汇。当你能用第 2、3 周学到的不变量去预测这些模块的行为，再读代码去验证预测，就说明你已经从读懂 dsh 走到了能按 dsh 的方式思考。
