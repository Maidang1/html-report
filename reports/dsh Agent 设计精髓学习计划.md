# 五周读透 dsh：顺着事件日志学设计

dsh（DeepSeek Harness）的设计精髓可以压成一句话：**只追加的会话事件日志是唯一的真相源。agent loop、模型适配器、工具、压缩、UI、SDK 全都是挂在 Cordis 上、可以卸载和替换的插件，它们做的事只有两种：往日志里写事实，或者从日志里推导视图。**所以这份计划按"骨架 → 心脏 → 记忆 → 手脚 → 外壳"排成五周。第 1 周学 Cordis 和 profile/bundle 组合，弄清楚为什么启动器只有薄薄一层。第 2 周读大约 1,000 行的循环代码（`agent.ts` 705 行加 `tool-calls.ts` 290 行）和 LLM 接缝。第 3 周看上下文组装、prompt 缓存、压缩和持久化怎样全部归结为对日志的变换。第 4 周看工具管线，以及"默认进沙箱，例外才审批"的安全模型。第 5 周看 SDK、ACP、Web 为什么都只是日志的投影，以及录制会话快照怎样把 agent 当成确定性程序来测试。每周都配了带行号的阅读清单、动手练习，以及专问"为什么"的自测题。结业项目有两个：写一个替换某个 seam 的插件，以及把一份录制快照从 JSONL 逐行追到写出它的代码。仓库里有几处文档已经和代码对不上，比如设计笔记里的 step 顺序、`TokenUsage` 注释对 DeepSeek 的描述。最后一节把这些地方列了出来，读到时正好拿来检验自己是不是真的读懂了代码。

> **阅读约定**：所有路径都相对仓库根目录 `/Users/bytedance/codes/open-source/deepseek-harness`，行号对应 `release-0.2.1-alpha.2` 的合并提交 `d743267388`（根 `package.json:3` 版本 `0.2.1-alpha.2`）。换了版本，行号会漂移。引用写成 `路径:行号`。插件的具体写法（Fiber 状态、effect、inject、配置更新、打包）已经有三篇配套报告，本计划不重复，到第 1 周末尾按需去读：`dsh 插件开发入门到打包.md`、`dsh 插件生命周期与副作用.md`、`dsh 服务事件 配置与插件实战.md`。

## 八条设计精髓，每条都能在代码里指认

动手读代码之前，先记住下面八条。读每个文件时都问自己一句：这里在兑现哪一条？表里的证据都是可以直接打开的行号。

| # | 精髓 | 代码里的证据 | 主要在第几周学 |
|---|---|---|---|
| 1 | **日志即真相：模型可见 ⟺ 已写入日志。** 请求从日志推导出来，冻结后才发出，绝不从内存里的对话状态拼出来 | `AGENTS.md:134`；`docs/architecture.md:118-124`；`buildRequest` 冻结 `session.deriveMessages()`（`packages/core/agent-loop/src/agent.ts:616-704`） | 2、3 |
| 2 | **一切皆插件，没有特权核心，连 loop 都能替换** | `docs/architecture.md:9-11`；`AgentFactory` 契约在 `packages/core/agent/src/index.ts:165-206`；`AgentLoop` 通过 `ctx.agents.setFactory(this)` 接管 agent 创建（`packages/core/agent-loop/src/index.ts:341-391`） | 1 |
| 3 | **注册即 effect，组合即配置。** 产品就是一叠 YAML 补丁，激活顺序由服务依赖推导 | `AGENTS.md:130`；`packages/bundle/base/cordis.patch.yml:1-15`（"Row order carries no load semantics"）；空根配置在 `apps/cli/src/profile-boot.ts:80-85` | 1 |
| 4 | **loop 极小，也不含策略：四个钩子加三个 inbox 动词。** 自主性功能全部外置 | inbox 动词在 `agent.ts:154-173`；钩子签名在 `packages/core/agent/src/runtime-types.ts:320,337,353,381`；没有 `maxSteps`（`packages/core/agent-loop/src/index.ts:303-357`） | 2 |
| 5 | **错误即数据，各项事实分开报告，不合并成一个结论** | adapter 抛出的异常会变成 `finish` chunk（`packages/llm/llm/src/index.ts:1161-1170`）；`ShellRunResult` 中的 `timedOut`、`aborted`、`exitCode` 互相独立（`docs/subsystems/shell.md`）；runner 失败和沙箱拒绝分开分类（`docs/subsystems/sandbox.md:112-150`） | 2、4 |
| 6 | **前缀不可变，变化追加在尾部。** 整套设计照顾 DeepSeek 的前缀缓存 | 324 个包 README 带必填的 "KV Cache effect" 小节；in-history 系统提示词规则在 `packages/core/agent-loop/src/runtime-context.ts:88-103`；node 0 受保护（`packages/core/session/src/surface.ts:493,539`） | 3 |
| 7 | **遇到未知一律关闭（fail closed），权限只给一次，不会延续** | 升级审批在 `packages/sandbox/sandbox/src/escalation.ts:171-208`；`never` 一律拒绝（`docs/subsystems/approval.md:27-45`）；`isConcurrencySafe` 只认精确的 `true`（`packages/core/tools/src/index.ts:224-299`）；找不到沙箱后端就抛出 `SandboxUnavailableError`（`packages/sandbox/sandbox-local/src/index.ts:1-17`） | 4 |
| 8 | **规则写成门禁，理由写进笔记，流程写成 skill** | 约 70 个 `verify-*` / `gen-* --check` 脚本（根 `package.json`）；Agent Notes 的规则在 `.agents/notes/README.md:9-45`；`docs/postmortem/README.md:5-11` | 5 |

这八条不是并列的，它们之间有因果。**第 1 条是根**。请求每一步都从 `session.deriveMessages()` 重建，所以压缩、恢复、分叉、回放、子 agent 播种都只是日志变换，loop 本身不用知道这些功能存在，第 4 条"极小的 loop"由此成立。第 6 条是第 1 条撞上 DeepSeek 前缀缓存的结果：既然请求就是日志的投影，只要日志前缀不被改写，provider 缓存就自然命中。第 2、3 条让每个功能都能单独装卸，第 5、7 条让装卸之后出错时还能说清楚到底哪里错了。区分清楚"哪些是 Cordis 给的、哪些是 dsh 自己加的"也很有用。DI、`inject` 调度、五种事件派发模式、可逆 effect、Loader/Include 来自 Cordis。per-agent scope（`agent.ctx`）、capability seam 的三角色纪律、profile/bundle 分层补丁、typert 远程层，以及对 vendored Cordis 的加固（`vendor/README.md:38,43,47,50,57`）是 dsh 自己的增量。

## 路线图：五周，每周一条主线、一份产出

| 周 | 主线 | 读完要能回答的核心问题 | 本周产出 |
|---|---|---|---|
| 1 | Cordis 骨架与"组合即配置" | `dsh --profile headless "task"` 怎样从 argv 走到第一个 Agent？中间为什么没有手写的启动顺序？ | 一张 headless 启动的服务依赖 DAG，一份自己的 `--patch` |
| 2 | Agent loop 与 LLM 接缝 | 一个 turn 写了哪些事件、按什么顺序？重试、取消、并行工具怎样保证日志始终能回放？ | 一张标了行号的 `turn → step → request` 调用图，一份逐行注释过的快照 |
| 3 | 上下文、缓存、压缩、会话 | 模型在第 N 步看到的东西，怎样只凭日志复现？什么变化会让缓存失效？ | 手工折叠一份快照的 surface，一份缓存命中实验记录 |
| 4 | 工具、沙箱、权限 | 一次 `bash` 调用从模型输出到 `tool/result` 经过哪些关卡？谁能拒绝，谁能放行？ | 两旋钮矩阵（3 种沙箱模式 × 2 种审批策略），一个 `tools/pre-execute` 拦截插件 |
| 5 | 接口、测试、工程实践 | 为什么 SDK 不需要自己的事件模型？为什么无 key 的录制快照能检验"组装好的产品"？ | 一个约 30 行的手写 JSON-RPC 客户端，一次快照 diff 实验 |

每周大约 5 个学习日。周一、周二读文档和主干代码，周三、周四做练习，周五做自测，并把答不上来的题回填到阅读清单里。

## 第 1 周：启动器只做五件事，产品是一叠 YAML 补丁

**目标**：建立 dsh 的两张依赖图。第一张是编译期的 npm/peer 依赖图，记录谁 import 谁的类型或实现。第二张是运行期的服务图，由 `inject` 和 YAML 行决定谁在谁之后激活。读完本周应该能讲清楚：启动器（`apps/cli`）只做五件事，分别是选 profile、叠补丁、提供宿主事实（`profileContext`、启动环境、`cmdlineArgs`/`appExit`/`appReady`）、托管信号与退出、审计启动失败。"headless 一次性任务""Web 服务器""SDK JSON-RPC 服务器"都不是启动器里的分支，而是 bundle 插入的普通插件行。

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `README.zh.md:7`，`AGENTS.md:3,13,126-145` | "一切皆插件"的自我定位，以及核心约定。把 `:130-145` 抄成自己的原则清单 |
| 2 | `docs/architecture.md`（165 行，全读） | Cordis 的定位、profile/bundle、事件三域（`:67-77`）、turn 流程（`:79-106`）、"Where new behavior goes" 表（`:138-163`） |
| 3 | `docs/cordis-primer.md`（45 行），然后读 `docs/cordis-api/registry.md` 和 `fiber.md` | 五个核心观念，派发模式表（`:15-27`），waterfall 必须调 `next()`（`:29-35`），`!!js` 的求值时机（`:37-39`） |
| 4 | `docs/glossary.md` 中的 `## capability-seam` 和 `## agent-scope` 两段 | dsh 自己的两个核心概念：seam 三角色，以及"可见性与生命周期由同一个事实驱动"的 per-agent scope |
| 5 | `apps/cli/src/bin.ts:26-78`，`apps/cli/src/args.ts:1-15` | 四种模式的穷尽分派；启动器只解析自己的参数，其余原样交给插件树 |
| 6 | `apps/cli/src/profile-boot.ts:80-85,152-173,184-209,245-326` | 空根 `[]`、补丁层顺序、home 层优先于 profile 层、先装代理、信号 `SIGTERM→0`/`SIGINT→130`、`installFailLoud`、`appReady.commit()` |
| 7 | `packages/boot/app-boot/src/index.ts:540-587,944-1041` | `mountRootInclude`（固定 include id，先做兼容性预检）；`boot()` 区分两个失败阶段，最后调用 `auditStartupEntries` |
| 8 | `packages/boot/app-boot/src/profile.ts:179-195`，`packages/bundle/base/cordis.patch.yml:1-15`，再把全文的行 id 扫一遍 | `PROFILE_TEMPLATES`；base 是"对空根的一次 insert"；补丁替换整行 `config`，不做深合并 |
| 9 | `packages/bundle/headless/cordis.patch.yml:19-33`，`packages/bundle/headless/src/startup.ts:78-121`，`packages/bundle/headless/src/index.ts:311-420` | 最小的"应用插件"：参数 → `headlessStartup` → `agents.create` → `followup` → `whenIdle` → `io.exit` |
| 10 | `packages/core/agent/src/index.ts:165-283`，`packages/core/agent-loop/src/index.ts:341-391,603-612`，`packages/core/agent-loop/src/agent.ts:122-138` | 契约和实现的分离：`AgentRegistry` 委托 `AgentFactory`，`AgentLoop` 用 `setFactory` 接管，并为每个 Agent 建 scope |
| 11 | `docs/subsystems/scope.md:5-40`，`packages/core/scope/src/index.ts` | `createScope/scopeOf/scopeTarget/bindScopeParent`。scope 是库，不是服务 |
| 12 | `tsconfig.json`，`tsconfig.host.json:1-4`，`tsconfig.client.json:1-6`，`docs/development.md:57-86`，`docs/subsystems/web-client.md:9-34` | Host 和 Client 两个 Cordis 世界用同一个 key 合并出不同的服务，所以 TS 必须拆成两个 program |
| 13 | `vendor/README.md:3,29-60` | 为什么把 Cordis 源码 vendor 进来，以及本地修改的条目：#6 生命周期加固、#11 `applyEntryPatches`、#15 延迟配置、#18 `disabled` 插值、#22 volatile config |

### 动手练习

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 把组合打印出来 | `pnpm install` 后运行 `pnpm dsh --profile headless --dump-config`（`docs/architecture.md:31-37`） | 把每一行对上分层：L2 能力缝、L3 主干、L4 远程层、L5 GUI、L6 启动层、L7 组合层 |
| 2. 写一份自己的补丁 | 建 `my.patch.yml`，内容为 `- id: tool-web` 加 `disabled: true`（该行位于 `packages/bundle/base/cordis.patch.yml:474`），用 `--patch my.patch.yml --dump-config` 对比前后输出 | 注释里标出的行来源；如果有 key，再用 headless 跑一次，看模型可用的工具集有没有变 |
| 3. 画启动 DAG | 从 `headless-runner` 的 `inject = ['agentDefaultModel','agents','sessions']`（`headless/src/index.ts:37-40`）和 `AgentLoop` 的 `static inject` 往回推 | `cmdlineArgs → headlessStartup → runner`；`llm/sessions/tools/systemPrompt/sessionProjections → agentLoop → setFactory` |
| 4. 思想实验 | 假设 base 里删掉 `agent-loop` 行 | 应该报 `NO_FACTORY_MESSAGE`（`packages/core/agent/src/index.ts:206`），而不是悄悄挂起 |
| 5. 给 Host/Client 分类 | 在 `packages/bundle/web-app/cordis.patch.yml` 里标出所有 `dsh-client-*` 行和 `dsh-api-*` 行（例如 `:88-89`、`:121-122`，说明见 `:40-43`） | 哪些行在 Node 里跑，哪些行被扫进 `window.__DSH_BOOT__` 交给浏览器 |

### 自测题

| 问题 | 答案线索 |
|---|---|
| 为什么 `prepareProfile` 每次启动都把根配置重写成 `[]`？换成"读一份完整的 cordis.yml"会损失什么？ | `profile-boot.ts:80-85,152-173`："the whole composition is patch layers"；`--dump-config` 之所以如实，是因为补丁是唯一的来源 |
| base 写明"行的顺序不带加载语义"。那 headless runner 怎样保证创建 Agent 时整个应用已经就绪？ | `headless/src/index.ts:311-404` 先 `await loader.await()`。服务就绪不等于应用就绪 |
| UI、hook、工具插件为什么依赖 `dsh-agent`，而不是 `dsh-agent-loop`？ | `packages/README.md:98`；`packages/core/README.md:25-36` |
| 可选服务为什么要用 `ctx.get('x')` 读，不能用 `ctx.x`？ | `packages/AGENTS.md:6`；`docs/postmortem/0001-acp-default-export-drops-inject.md:56-87` |
| 为什么绝不能把 `tsconfig` 拍平成一个 program？ | `tsconfig.client.json:1-6`：两边都在 `sessions`、`loader` 这些 key 上合并 Context，但背后是不同的服务 |
| 为什么把 Cordis vendor 成源码副本，而不用 npm 依赖？ | `vendor/README.md:3`："fully owns its framework layer (auditable, patchable, pinned)" |

## 第 2 周：705 行的 ReAct 循环跑在事件日志上，而不是消息数组上

**目标**：一口气读完 `ReactLoopAgent`，掌握它的两层结构。`turn()` 循环执行 step，`step()` 循环执行模型尝试。重试只在 `step()` 内部发生，pre-step 和用户消息准入每个 step 只做一次。这样，"模型该看到什么"（只决定一次）和"拿到一次成功的响应"（可以重复）被刻意拆开了，溢出时压缩才能做成一个 `agent/request-error` 监听器：它改写 surface，然后请求重试。同时要读懂 LLM 层的契约：一个封闭的 `StreamChunk` 联合类型，加上一个 `LlmFailure`。所以 loop、UI、计量器、重试插件都看不到 provider 的原始文本。

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `docs/agent-lifecycle.md:9-91` | 官方的 turn/step 时序图。`session/event` 是持久事实，`agent/*` 是实时协调（`:7,83,87`） |
| 2 | `docs/subsystems/core.md:1-60`，`packages/core/agent-loop/README.md:80-130` | 主干表，以及 request series、准入规则、失败与取消 |
| 3 | `packages/core/agent-loop/src/agent.ts`：inbox `154-181`，阶段机 `42-50,214-265`，`preStep` `267-288`，`turn()` `298-398`，`step()` `400-561`，`prepareRequest` `564-613`，`buildRequest` `616-704` | 驱动本身。重点看 `max-tokens` 的粘性（`338-343`）、`ToolCallRecovery`（`333-355`），以及取消时保留可见前缀（`462-503`） |
| 4 | `packages/core/agent-loop/src/inbox.ts:20-60,109-114`，`packages/core/agent-loop/src/assistant-stream.ts:37-109` | inbox 是从 `agent/inbox/spliced` 折叠出来的投影；流帧的 `end` 一定在持久 append 之后才发 |
| 5 | `packages/core/agent-loop/src/tool-calls.ts:60-290` | exclusive 屏障、有上限的滚动并行池（默认 10，见 `constants.ts:6`）、按模型顺序 `commitReady()`、取消时补写合成结果 |
| 6 | `docs/subsystems/llm-streaming.md`（§StreamChunk、adapter 契约、TokenUsage），`packages/llm/llm/src/index.ts:871-1170` | `prepareCall` 只绑定一次（复用或配置漂移时抛 `INVALID_PREPARED_CALL`）、`adapterStream` 的投影、`llm/stream` waterfall |
| 7 | `packages/llm/llm/src/assembler.ts:169-179` | `interruptedBlocks()`：被中断时，用户已经看到的内容怎样落盘 |
| 8 | `packages/llm/llm-deepseek/src/adapter.ts:51-149`，`serialize.ts:26-167`，`translate.ts:34-165`，`replay.ts:29-63`，`transport.ts:39-60` | DeepSeek 的线协议层：Anthropic 兼容的 `/v1/messages`、thinking 签名回放、各自独立的缓存计数、工具配对校验、错误码映射 |
| 9 | `packages/llm/llm-retry/src/index.ts:108-243`，`packages/llm/llm/src/retry-policy.ts:14-24` | 标准的 `agent/request-error` 插件。每次重试都写入日志，计数器是一个 session projection |
| 10 | `packages/goal/goal-round-driver/src/index.ts:164-192,258-285,364-400`，`packages/subagent/subagent-fork-in-process/src/index.ts:1-80`，`packages/subagent/subagent/src/manager.ts:680-691,1182-1195` | 自主性是组合出来的：goal 等于在空闲时 `followup`，fork 等于用已闭合的 turn 前缀播种，子 agent 结果等于往父 agent 的 inbox 投一条消息 |
| 11 | `docs/event-producer-consumer.md` | 当查找表用：每个事件有谁在生产、谁在消费 |

### 动手练习

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 调用图 | 在一张纸上画 `turn() → preStep() → step() → prepareRequest() → buildRequest() → executeToolCalls()`，每个节点标行号 | 哪些调用在重试循环里面，哪些在外面 |
| 2. 逐行注释快照 | 打开 `snapshots/sdk/max-tokens-continue/session.v4.jsonl` 和 `snapshots/sdk/multi-turn/`，给 `agent/inbox/spliced`、`turn/start`、`step/start`、`system/message`、`user/message`、`request/header`、`assistant/message`、`tool/call`、`tool/result`、`step/end`、`turn/end` 都标上写出它的 `agent.ts` 行号 | 事件顺序与代码顺序一一对应 |
| 3. 跑测试再弄坏它 | 运行 `packages/core/agent-loop/tests/loop.spec.ts`、`cancel.spec.ts`、`tool-calls.spec.ts`，改掉一条断言 | 失败信息长什么样 |
| 4. 写一个 10 行的 pre-step 插件 | 监听 `agent/pre-step`，在第 3 个 step 返回 `{kind:'reject'}` | `turn/end {reason:{kind:'blocked'}}` |
| 5. 把 SSE 喂给 translate | 参照 `packages/llm/llm-deepseek/tests/adapter.spec.ts`，手写一份 SSE 记录喂给 `translate()` | chunk 序列；`signature_delta` 被吞掉，转存为回放条目 |
| 6. 未配对的工具调用 | 用一段最后一条 assistant 消息带未配对工具调用的历史去调 `serialize()` | 本地直接抛 `INVALID_REQUEST`（`serialize.ts:130-145`） |
| 7. 限流重试 | 用 `packages/test-support/llm-mock-server` 返回 429 加 `retry-after: 2` | 日志里依次出现 `llm/retry` 和 `llm/retry-started` |
| 8. 并行顺序 | 在 `tool-calls.spec.ts` 里构造 `[parallel, exclusive, parallel]` 三个带延迟的调用，并设 `maxParallelToolCalls: 2`；在第 3 个调用时取消 | 提交顺序始终等于模型顺序；未启动的调用得到 `TOOL_ABORTED_BEFORE_DISPATCH` |

### 自测题

| 问题 | 答案线索 |
|---|---|
| `agent/request-error` 返回 retry 时，为什么只重新准备调用，不重跑 pre-step、也不重新准入用户消息？ | `agent.ts:504-527`；"看什么"和"拿到成功响应"是两件事 |
| core 没有 `maxSteps`，那防止失控的保护在哪？ | `packages/core/agent-loop/src/index.ts:303-357`；`packages/guard/repeat-tool-reminder/src/index.ts:1-7`；goal 的 `maxGoalRounds` |
| 用户中途取消时，为什么要把已经可见的文本提交为 `interrupted: true` 的 `assistant/message`？ | `agent.ts:462-503`："so the next request contains what the user saw" |
| 并行执行的工具，结果为什么必须按模型顺序提交？ | `tool-calls.ts:122-247`；`serialize.ts:130-145` 会拒绝未配对的调用；确定性回放 |
| adapter 抛出的异常为什么要转成带内的 `finish{kind:'error'}`？ | `packages/llm/llm/src/index.ts:1161-1170`；只有这样，重试才能做成一个策略插件 |
| `isConcurrencySafe` 为什么只认精确的 `true`？ | `packages/core/tools/src/index.ts:270-284`：分类按 fail closed 设计 |
| 重试计数为什么做成 session projection，而不是内存变量？ | `packages/llm/llm-retry/src/index.ts:149-192`：恢复会话后仍然正确 |
| goal、子 agent 结果、Stop hook 分别借用了 loop 的哪个入口？ | `followup`（`goal-round-driver/src/index.ts:164-192`）；`inject`/`steer`/`followup`（`manager.ts:1182-1195`）；`agent/turn-stopping`（`agent.ts:360-366`） |

## 第 3 周：上下文、缓存、压缩，全都只是日志变换

**目标**：建立一个模型。会话是一份只追加的事件日志，模型看到的是对这份日志做确定性 *surface* 折叠的结果。所有改变上下文的东西，包括系统提示词、AGENTS.md、技能目录、运行时事实和压缩摘要，都是带类型化来源（`source.kind`）的 surface 事件，而且都按"保护 provider 前缀缓存"来设计。读完要能说出三条缓存规则：**前缀不可变**（日志只追加，node 0 受保护）；**变化追加在尾部**（运行时快照、指令、技能目录、工具增量、in-history 提示词）；**失效集中发生并留下记录**（series 开始或压缩时一次性合并，日志里有 `series` header 和 `replaceGeneration` 可查）。

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `.agents/notes/implemented/architecture/2026-09-02-system-prompt-as-surface-node.md` | 心智模型：系统提示词是 surface node 0，请求里没有 `system` 字段。**注意它写的 step 顺序已经过时，见最后一节** |
| 2 | `docs/subsystems/session.md:296-445,666-745,798-802` | `SurfaceOp`、`replaceGeneration`、`deriveMessages`（有缓存，结果冻结）、分叉、end-seed、"`event.data` 必须可 JSON 序列化" |
| 3 | `packages/core/system-prompt/src/index.ts:127-172,193-228,563-668` | `SECTION_ORDERS` 的中央分配、运行时上下文的另一套顺序、`toolOrder` 中的 `<unlisted-tools>`、`refreshContext` 与 `assemble` |
| 4 | `packages/core/agent-loop/src/runtime-context.ts`（164 行，全读） | 系统提示词投影规则（`88-103`）；运行时上下文只在变化时追加（`113-164`） |
| 5 | `.agents/notes/implemented/feature/2026-09-02-in-history-system-prompt-replacement.md` | "Decision rule" 表，以及 "Alternatives considered"（为什么不在每次恢复时重建基线） |
| 6 | `.agents/notes/implemented/architecture/2026-09-20-dynamic-tool-updates.md` | 工具变化通过 `developer/message` 增量下发；同名工具的 schema 变了，即使在 in-history 路由上也会让前缀失效 |
| 7 | `packages/context/agent-instructions/README.md`，`packages/context/agent-instructions/src/render.ts:16-17,87-89,348-405` | 一个完整的、只追加的上下文生产者：预算、截断、转义 `</system-reminder>` 防注入 |
| 8 | `packages/skill/tool-skill/src/index.ts:179-245,256-336`，`packages/skill/tool-skill/README.md:75,126,135-137` | 渐进披露；目录按条目摘要比对，不按渲染后的文字比对 |
| 9 | `packages/compaction/compaction-basic/README.md`，`src/index.ts:158-176,269-345`，`src/region.ts:99-156,420-563`，`packages/compaction/compaction/src/tool-pairing.ts:112-126`，`src/summarizer.ts:22-23,33,71` | 两个触发点、区间选择（从 node 1 开始，保持工具调用配对平衡）、摘要变小检查、稳定性复核、事务提交、热前缀复用 |
| 10 | `.agents/notes/implemented/architecture/2026-07-20-routed-model-context-and-compaction-policy.md`，`packages/compaction/compaction-basic/src/config.ts:153-215` | 容量 `W` 由 adapter 按路由提供；阈值公式 `floor(min(W × 0.8, W − O − 65,536))` |
| 11 | `docs/subsystems/persistence.md`，`packages/session/session-persistence-jsonl/README.md:54-82,108,144-165`，`src/storage.ts:36,277-280` | 单写者、200 ms 批次加 fsync、`session/flush` 屏障、zstd 帧、`flock` |
| 12 | `packages/core/session/src/fork.ts:21-29`，`src/repair.ts:15-18,209-211`，`src/index.ts:1379-1398` | 分叉种子、`interruptedTurnClosers`、`TOOL_NOT_STARTED` 与 `TOOL_OUTCOME_UNKNOWN` |
| 13（加读） | `packages/core/session/src/surface.ts`（研究者没有逐行读过） | 想彻底弄懂 surface 折叠就读它，先从 `assertSystemHeadRewrite`（`:493,539`）读起 |

### 动手练习

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 手工折叠 surface | 拿 `snapshots/session/agent-instructions/session.v4.jsonl:1-12`，用笔和纸折叠出模型实际看到的消息序列 | 顺序是 `system/message`（`{{system}}`）→ 用户提示 → AGENTS.md 基线 → 运行时上下文快照，每条都带 `surfaceOp: append` |
| 2. in-history 投影 | 在 `packages/core/agent-loop/tests/system-prompt-projection.spec.ts` 里加一个 case：在 in-history 路由上切换两次 plan 模式，然后压缩 | 先产生两个追加的系统节点，压缩后合并回 node 0 |
| 3. 指令预算 | 用 `maxBytes: 300` 和三层嵌套的 AGENTS.md 跑一次，对照 `snapshots/session/agent-instructions-budget` | 先丢掉最宽泛的文件，再截断最具体的文件，并出现 `Workspace instruction budget …` 提示 |
| 4. 强制压缩 | 在 `modelPolicies` 里给回放模型配 `thresholdRatio: 0.05`，跑一个多步会话，然后 `grep '"compaction/'` | `compaction/start → summary → end`，以及带 `surfaceOp.replace` 的那条 `user/message` |
| 5. 技能目录 | 在 `.dsh/skills/` 下建一个技能，会话中途先改它的描述，再只改正文 | 改描述会追加一条替换目录消息；只改正文不产生目录消息 |
| 6. 分叉与修复 | 从某个 `turn/end` 处分叉一个会话，diff 父子两份 JSONL；再对一个在 turn 中间截断的日志调用 `interruptedTurnClosers` | 共同前缀、`session/end-seed {inherited:true}`、`isSeeded`；合成的收尾事件 |
| 7. 度量缓存 | 跑一个 20 步的会话，中途切换一个工具，比较支持和不支持 `toolUpdate` 两种路由下的 `usage.cacheReadTokens` | 增量下发和 series 重开分别要付多少代价 |

### 自测题

| 问题 | 答案线索 |
|---|---|
| cwd、审批策略为什么不放进系统提示词，而要做成追加在历史里的 user 消息？ | in-history 设计笔记的 "Problem"：任何系统提示词变化都会让整个前缀缓存失效；`runtime-context.ts:113-164` |
| 在 `deepseek-flash` 上，提示词变化为什么是追加，而不是改写 node 0？什么时候反过来合并？ | `runtime-context.ts:88-103`；`agent.ts:416-421`；"a series start already costs the cache" |
| 压缩区间为什么总从 node 1 开始？这对缓存意味着什么？ | `packages/compaction/compaction-basic/src/region.ts:99-156`：系统提示词加工具这段前缀仍然命中缓存 |
| 溢出恢复时 `retainTokens=0`，压力触发的压缩却不是，为什么？ | `packages/compaction/compaction-basic/src/index.ts:269-345` |
| 压缩锁为什么最后才释放？`session/end-seed` 解决什么问题？ | `docs/subsystems/compaction.md:19-21`；`docs/subsystems/session.md:739-743` |
| 持久化层为什么不截断、不修复残缺的尾部？ | `docs/subsystems/persistence.md`（Crash recovery）："a single turn can be huge"；收尾由读取方追加 |
| 为什么删掉 SQLite 持久化，只保留 JSONL？ | `.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.md` |
| 技能目录为什么按条目摘要比对，而不比对渲染后的文字？ | `packages/skill/tool-skill/README.md:75` |

## 第 4 周：工具管线与"默认进沙箱，例外才审批"

**目标**：吃透两件事。第一件是工具调用的固定管线：`tool/call` 入日志 → `tools/pre-execute` waterfall（hook、审批）→ 单调 guard（只能拒绝）→ `tools/execute` 环绕 waterfall（超时）→ 工具体 → `tools/post-execute` → `finalizeContent` → `tools/result`。第二件是两个独立的安全旋钮：沙箱模式（`read-only` / `workspace-write` / `danger-full-access`）和审批策略（`ask` / `never`）。普通命令不逐条审批，直接在沙箱里跑。只有"一次性、严格更宽"的升级请求才会问人。除 `allowed-once` 以外的所有结果都按 fail closed 处理。要注意 dsh 怎样分层：内核沙箱是真正的边界；fs 栅栏只是 containment；先读后改是为了正确性和并发安全；审批表达的是人的意图。

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `docs/tool-execution-pipeline.md`（65 行），`packages/core/tools/src/index.ts:224-299,410-436,1133-1160,1499-1600,1840-1868` | `ToolDefinition`（`timeoutMs` 绝不发给模型）、`deferContext`/`concludeTurn`、`prepareExecution`、"已启动的工具体必须等到静止" |
| 2 | `docs/tool-catalog.md:8,16-49` | 目录由启动后的插件生成，完整性守卫保证没有工具能漏掉文档 |
| 3 | `docs/subsystems/sandbox.md:9-200`，`packages/sandbox/sandbox/src/index.ts` | 模式只管文件效果、不管网络；策略按调用携带；`ConfinedArgv` |
| 4 | `packages/sandbox/sandbox/src/escalation.ts:28-89,171-208` | 完整的升级协议，以及给模型看的拒绝标记和提示文案 |
| 5 | `docs/subsystems/approval.md:19-85`，`packages/interaction/user-approval/src/index.ts:55-72` | `ask`/`never`；封闭的四种结果；`never` 在 waterfall 之前就执行，后注册的 answerer 无法绕过 |
| 6 | `packages/bundle/base/cordis.patch.yml:235-294` | 默认产品怎样组装这些部件：`mode = $DSH_PERMISSION_MODE ?? 'workspace-write'`，以及三个 preset |
| 7 | `packages/shell/tool-bash/src/index.ts:202-555`（重点 `207-249,379-399,477-529`） | 升级字段、以 job 承载的前台命令、超时转后台、运行时重新检查 schema 中省略的字段 |
| 8 | `docs/subsystems/shell.md`，`packages/shell/bash-sandbox/src/index.ts:92-128,163-167`，`packages/shell/bash-local/src/index.ts:35-38,102-106` | 结果中各项事实分开报告；先判断 runner 是否失败，再判断是否被拒绝；默认上限 |
| 9 | `packages/sandbox/sandbox-local/src/index.ts`（583 行），`packages/sandbox/sandbox-local/src/profiles.ts:16-58` | 平台 runner 链：Linux 依次试 bwrap、Landlock，macOS 用 Seatbelt，Windows 用 ACL；功能探测；没有可用后端就失败 |
| 10 | `native/system/docs/cli-contract.md:7-45`，与 `docs/postmortem/0004-landlock-partial-notice-misclassified-child-failures.md:7-70` 一起读 | 原生边界的约定，以及它在实践中怎样出错 |
| 11 | `packages/fs/fs-sandbox/src/index.ts:1-25,118-141`，`packages/fs/fs-observation-policy/src/index.ts:28-122`，`packages/fs/fs-local/src/fsio.ts:601-649` | "containment, not a security boundary"；先读后改加 CAS；原子写入 |
| 12 | `packages/subprocess/subprocess/src/index.ts:40-80`，`packages/terminal/terminal-bash/src/session.ts:549-596`，`packages/terminal/terminal-bash/src/index.ts:36-60` | 凭据清洗；PTY 就绪判断（OSC 133;D 标记加 `/proc` 探测）；模式变更栅栏 |
| 13 | `packages/schedule/schedule/src/runtime.ts`（166 行），`packages/experimental/webhook/src/session.ts:107-155` | 无人值守就是"普通会话加一个持久触发器" |

### 动手练习

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 两旋钮矩阵 | 画 3 种模式 × 2 种策略的矩阵，标出 `cordis.patch.yml:238-271` 里三个 preset 占了哪几格 | 哪些组合没有被 preset 覆盖，`custom` 怎样推导出来 |
| 2. 走一遍升级流程 | 默认 workspace-write 模式下，让模型往 cwd 之外写文件，然后在审批时拒绝 | `[sandbox: file access denied under <mode> mode]` → 升级提示 → 审批 → 拒绝后模型停下来解释 |
| 3. `never` 的语义 | 设 `DSH_PERMISSION_MODE=danger-full-access` 后再尝试升级 | `approval/policy` 为 `never`，升级请求被确定性地拒绝 |
| 4. 分支表 | 读 `approveEscalation`（`escalation.ts:171-208`），列出所有分支 | 哪些分支不需要审批，哪些抛错，哪些去问人 |
| 5. 拦截插件 | 写一个 `tools/pre-execute` 插件，拒绝含 `rm -rf` 的 `bash` 调用 | 结果走 `Error:` 路径（`packages/core/tools/src/index.ts:1525-1535`） |
| 6. 复现 PM-0004 | 写一个假 runner：先打印 `landlock-run: partial enforcement…`，再 `exit 1`；然后读 `packages/shell/bash-sandbox/tests/partial-landlock.spec.ts` | 为什么按前缀匹配会误判，`RunnerFailureRule` 怎样修好它 |
| 7. 先读后改 | 不先读文件就让工具去 edit；再让两个写者竞争同一个文件 | `FS_NOT_OBSERVED`；CAS 冲突 |
| 8. 环境清洗与 PTY | `export FOO_TOKEN=x` 后启动 dsh，在 bash 里 `env \| grep TOKEN`；在启用 `terminal_*` 的会话里分别跑 `python3 -c 'input()'` 和 `sleep 10` | 变量被清洗掉；`waitReason` 分别为 `stdin_read`、`inferred_idle`/`timeout` |

### 自测题

| 问题 | 答案线索 |
|---|---|
| 为什么普通命令不逐条审批？ | 避免审批疲劳；审批只留给一次性、严格更宽的升级（`escalation.ts:28-41`） |
| `never` 为什么表示"拒绝"，而不是"自动允许"？ | `docs/subsystems/approval.md:27-45`：完全放开由沙箱模式 `danger-full-access` 表达，不靠自动批准 |
| bash 超时后为什么转成后台 job，而不是直接杀掉？ | `tool-bash/src/index.ts:379-383,508-529`：不丢掉已经做了的工作，模型手里始终有 job id |
| schema 里已经省略了某个字段，为什么 execute 时还要再检查一次？ | `tool-bash/src/index.ts:497-507`；`packages/AGENTS.md:14` "Enforce a decision in the operation that makes it" |
| `working_directory` 改了 cwd，为什么沙箱根不跟着变？ | `docs/subsystems/working-directory.md:5-13`；`docs/subsystems/sandbox.md:43-47`："我在哪"和"我能碰什么"是两回事 |
| 沙箱为什么设计成"包装 argv"？ | `docs/subsystems/sandbox.md:112-150`：可以和 SSH、PTY 组合，也方便用假 runner 测试 |
| runner 失败和沙箱拒绝为什么必须分开判断？ | `docs/postmortem/0004-…md:50-55`："a shared prefix is not a protocol" |
| schedule 为什么只补最近一次错过的触发？webhook 为什么不重试？ | `docs/subsystems/schedule.md:142-148`；`docs/subsystems/webhook.md:21-25`：不去重放可能已经执行过的动作 |

## 第 5 周：前端只是组合，测试把 agent 当确定性程序

**目标**：理解两件事。第一，所有"前端"都只是 profile。headless、SDK、ACP、Web 共用 `dsh-base`，只在最后一层 app bundle 上不同，而且没有任何协议会推送日志里不存在的内容。第二，dsh 的测试哲学：优先用真实实现而不是 mock；验证外部世界，而不是 agent 的自述；走真实入口路径；行覆盖率是必要条件，但永远不是充分条件。四篇 postmortem 讲的是同一件事：**测试证明的东西，不一定是产品实际交付的样子。**

### 阅读清单

| 顺序 | 文件与行号 | 读什么 |
|---|---|---|
| 1 | `apps/cli/README.md:5-46`，`apps/cli/reference/README.md:11,30,53,137` | 唯一的启动器；补丁分层的优先级；`!!js` 读命令行参数时被整行替换覆盖的陷阱；凭据解析顺序 |
| 2 | `apps/cli/composition.md:1-120` | 生成出来的 base 树（大约 60 行） |
| 3 | `packages/sdk/protocol/src/types.ts:15-146` → `transport.ts:1-60` → `packages/sdk/server/src/server.ts:154-188,324-350` → `packages/sdk/client/src/api.ts:195-243`，`launch.ts:128-150` | SDK 的完整闭环：6 个请求，通知直接转发 `SessionEvent` 信封 |
| 4 | `packages/bundle/sdk-app/cordis.patch.yml:1-18`，`packages/bundle/headless/src/json-stream.ts:1-19` | "Stdout belongs exclusively to JSON-RPC"；`--json` 只从已提交的 `assistant/message` 投影 |
| 5 | `.agents/notes/implemented/simplification/2026-07-23-acp-automation-only-protocol.md:11-57`，`packages/acp/acp/src/index.ts:1-10,160-193`，`packages/acp/acp/src/updates.ts:1-36` | ACP 为什么砍成只做自动化，以及被否决的几个方案 |
| 6 | `docs/api-gateway.md:9-163`，`packages/client/connection/README.md:39-56` | `@Remote` 生成的类型化 RPC；会话事件流不是 Remote 方法；token 换 cookie，再加 Host/Origin 检查 |
| 7 | `docs/testing.md:9-55` | 测试分层和原则 |
| 8 | `snapshots/AGENTS.md:3-15`，`snapshots/sdk/text-turn/`（全部文件），`snapshots/sdk/sdk.snapshot.ts:1-9` | 录制会话快照：`cordis.snapshot.yml` 把真实 adapter 换成 `dsh-llm-replay`，prompt 和工具 schema 作为 sidecar 期望输出 |
| 9 | `packages/test-support/llm-replay/README.md`，`llm-mock-server/README.md`，`session-snapshot/README.md`，`agent-loop-testkit/README.md` | 测试支撑包 |
| 10 | `docs/postmortem/0001-acp-default-export-drops-inject.md`，然后读 0002 到 0004 | 每篇都有"为什么所有安全网都漏掉了"和对应的守卫措施 |
| 11 | `benchmarks/AGENTS.md:3-18`，`.agents/notes/README.md:9-45` | 性能预算写成源码常量，不允许环境变量覆盖；Agent Notes 的生命周期 |
| 12 | `packages/core/agent-loop/tests/contract-regressions.spec.ts` | "永久合约回归测试"该怎么写 |

### 动手练习

研究者根据配置推断出一个最小的本地命令子集，**他们自己没有实际跑过**：`pnpm install`；`pnpm run test:docs`（不需要构建，见 `AGENTS.md:99`）；`pnpm exec vitest run packages/sdk/protocol`；`pnpm run test:snapshot -t text-turn`（默认 replay 模式，不需要 key，源码模式也不需要构建）；有 key 时再跑 `pnpm dsh --profile headless "task"`。

| 练习 | 做法 | 观察什么 |
|---|---|---|
| 1. 手写 JSON-RPC 客户端 | 用约 30 行代码 `spawn('dsh',['--profile','sdk'])`，依次发 `initialize` 和 `session/prompt`；用 `pnpm run mock:llm` 或 llm-replay 补丁避免消耗 key | 通知流；`session.event` 带的就是完整的日志信封 |
| 2. 两份文件对读 | 把 `snapshots/sdk/text-turn/notifications.expected.jsonl` 和同目录的 `session.v4.jsonl` 并排读 | SDK 通知等于日志事件加上 seq 和时间 |
| 3. 让快照 diff 出来 | 在一个 SDK 场景里改一句工具描述，然后跑 `test:snapshot` | `tool-schemas.expected.json` 出现 diff：模型可见的部分本身就是回归测试的对象 |
| 4. 复现 PM-0001 | 给一个玩具插件加 `export default apply`，分别用 `ctx.plugin()` 和 Loader（`cordis.yml`）加载 | Loader 的 `unwrapExports` 优先取 `.default`，`inject` 就丢了 |
| 5. 信任分层 | `dsh web --no-open` 之后，不带 cookie 去 curl `/api/...`，再带一个伪造的 `Origin` | 分别得到 401 和 403 |
| 6. 从规则找到门禁 | 从 `AGENTS.md` 挑一条规则（例如不新增 `as unknown`，`:143`），找到执行它的 `verify-*` 脚本和对应的 spec | 规则怎样变成机器能检查的东西 |

### 自测题

| 问题 | 答案线索 |
|---|---|
| `HarnessSession.run` 为什么丢掉自己 messageId 的 inbox 回执之前的所有通知？ | `packages/sdk/client/src/api.ts:195-243` |
| SDK 为什么不定义自己的事件模型？ | `AGENTS.md:157` "Both SDKs project the loop"；`types.ts:89-136` |
| ACP 为什么要砍到只剩自动化？ | ACP 笔记 `:11-13`：早先的 bridge 已经长成了"second interactive product UI" |
| 快照为什么把系统 prompt 和工具 schema 也当作期望输出？ | `snapshots/AGENTS.md:11`：prompt 一漂移，PR 里就能看到 diff |
| PM-0001 有 178 个绿色单测、100% 行覆盖，为什么还是没发现问题？ | `docs/postmortem/0001-…md:13,89-98`：手工挂载绕过了 Loader，本地还有过期的 `lib/` |
| 为什么说"快照 refresh 是在生产 fixture，不是在做正确性审查"？ | `docs/postmortem/0002-…md:43-47`；后来加了守卫，拒绝 `UNKNOWN_TOOL` |
| benchmark 预算为什么不允许用环境变量覆盖？ | `benchmarks/AGENTS.md:3-18` |

## 结业项目：替换一个 seam，再追穿一份快照

结业项目有两个部分，最好都做。**A 部分检验你能不能按 dsh 的方式扩展它，B 部分检验你能不能按 dsh 的方式读懂它。**

**A：用插件替换一个能力，不改 loop 一行。** 推荐的题目是自己写一个重试策略来替换 `dsh-llm-retry`。先写一份 `--patch`，把 base 里的 `llm-retry` 行（`packages/bundle/base/cordis.patch.yml:94`）设为 `disabled: true`，再插入你自己的行。插件监听 `agent/request-error`（签名在 `packages/core/agent/src/runtime-types.ts:353`），只对 `RATE_LIMIT` 返回 `{kind:'retry'}`，其他情况调用 `next()` 往下传。要遵守第 1 条精髓：重试之前先往日志里写一个事件，计数器做成可以从日志折叠出来的 projection，不要用内存变量（参照 `packages/llm/llm-retry/src/index.ts:108-192`）。验收标准全部取自仓库自己的规则：能通过 HMR 安全测试，即卸载时所有注册都被撤销（`packages/AGENTS.md:17`）；有一个经 Loader 启动的真实组合测试，而不是 `ctx.plugin()` 手工挂载（`packages/AGENTS.md:7`、`docs/testing.md:39-41`）；模块里没有 `export default apply`（PM-0001）；用 `llm-mock-server` 返回 429，能在 JSONL 里看到你的事件；最后录一个无 key 的快照场景。想挑战更难的，可以改做第二个 `tools/pre-execute` 策略插件，用它实现 core 里没有的"命令白名单"（`git status` 直接放行，其余交给原管线）。研究者确认过，core 里没有 glob 风格的命令 allow/deny 列表，这类策略只存在于外部 hook 桥接里。

**B：把一份录制快照从 JSONL 追到代码。** 先选 `snapshots/sdk/text-turn/`，它的期望文件最全；熟练之后换成带工具调用的 `snapshots/sdk/ptc-turn/`。对 `session.v4.jsonl` 的每一行写四个注释：写出它的代码位置（`文件:行号`）；它的 `surfaceOp`；它被追加之后，`deriveMessages()` 推导出的请求变成了什么样；它有没有改变可缓存的前缀。然后对照 `notifications.expected.jsonl`（两个场景都有），确认 SDK 通知与日志一一对应；在 text-turn 里再对照 `system-prompt.expected.md` 和 `tool-schemas.expected.json`。注意 `max-tokens-continue/` 只有 `session.vN.jsonl` 和 `snapshot.yml`，没有通知期望文件，所以它只适合第 2 周的练习 2，不适合做这个项目。最后做一次变异实验：改动一个 prompt section 的文本，用 replay 模式重跑，预测哪些期望文件会 diff，再验证你的预测。交付物是注释过的 JSONL，加一页"这份日志证明了哪些不变量"，至少要覆盖：每个 `turn/start` 都有对应的 `turn/end`；`tool/result` 引用了它对应调用的 seq；持久 append 先于流的 `end` 帧；系统提示词位于 node 0。**不运行任何东西，就能准确预测一次改动会产生哪些事件和 diff，这是你真正学会 dsh 的标志。**

## 读的时候要留意的不一致与过时文档

研究者读源码时发现了下面这些地方。文档和代码对不上时，**以代码为准**。逐条弄清楚"为什么会对不上"，本身就是很好的练习。

| 位置 | 文档或注释说的 | 代码或现状 | 值得学到什么 |
|---|---|---|---|
| `.agents/notes/implemented/architecture/2026-09-02-system-prompt-as-surface-node.md`（"Ownership in the loop"） | `preStep` 投影系统提示词；顺序是"commit `system/message` → commit `user/message`s → `agent/request` waterfall → `request/header`" | `step()` 的每次尝试先调 `prepareRequest()`，其中跑 `agent/request` waterfall 和 `prepareCall`（`agent.ts:564-613`），然后才投影并提交 `system/message` 和用户消息（`agent.ts:410-441`）。投影依赖 `preparedCall.systemPromptUpdate`，所以必须先绑定路由 | 设计笔记标着 implemented，也会落后于代码；step 顺序以 `agent.ts:400-445` 为准 |
| `packages/llm/llm/src/types.ts:170-173`（`TokenUsage` 注释） | DeepSeek 把缓存命中折算进 `prompt_tokens`，需要减掉 | DeepSeek adapter 用的是 Anthropic 风格、各自独立的 `input_tokens`/`cache_read_input_tokens`（`packages/llm/llm-deepseek/src/translate.ts:34-38`）；`reasoning_content`、`prompt_cache_hit_tokens` 在 DeepSeek adapter 里根本不出现 | 熟悉 OpenAI 风格 `reasoning_content` 的读者要校准预期：这里的 DeepSeek 是 Messages API 形态 |
| `docs/postmortem/0002-js-expression-disabled-filesystem-tools.md:9-19` 对比 `AGENTS.md:124` | postmortem 说 `!!js` 只在 `config` 中求值，写在条目的 `disabled` 上是一个恒为真值的对象 | 现在 `disabled` 也会求值：vendor 本地修改 #18 加入了 "Entry `disabled` interpolation"（`vendor/README.md:50`），base 里就有 `disabled: !!js "!ctx.get('profileContext')"`（`packages/bundle/base/cordis.patch.yml:20-31`） | postmortem 是事故当时的快照；对照 vendor 修改日志，能看出事故之后框架怎样演进 |
| `BENCHMARK.md:3` | 运行 "the `jsonrpc-agent` minimal variant" | 现在叫 `sdk-minimal`，`docs/user` 和 `python/` 里都找不到 `jsonrpc-agent` | 引用已经过时 |
| `packages/sdk/server/src/server.ts:187`，`packages/acp/acp/src/index.ts:186` | — | `serverInfo.version` 和 `agentInfo.version` 都写死为 `'0.0.1'`，与包版本无关 | 是有意为之还是遗漏，研究者没能确认 |
| `apps/cli/src/args.ts:10-11,92-99`，`apps/cli/README.md:28` | 帮助示例里出现 `dsh --profile tui --resume <id>` | 本仓库没有 TUI，`apps/` 下只有 `cli`、`desktop`、`desktop-host`、`web` | TUI 是外部安装的 profile，它的协议从这里无法确认 |
| `packages/webhook/` | 看名字会以为 webhook 代码在这里 | 这是空目录，真实代码在 `packages/experimental/webhook*` | 找代码要以目录内容为准，不能只看名字 |
| `benchmarks/conversation-fold`，`benchmarks/agent-continuation` | 名字容易让人以为分别在测压缩和续写功能 | 前者测的是 Web 客户端把流式增量折叠成紧凑记录（`conversation-fold.bench.client.ts:17-45`），后者是长历史性能测试 | 这里的 "fold" 指 UI 投影；dsh 没有单独的 continuation 功能 |
| 关于 "checkpoint" | 搜索结果里有不少 checkpoint | 都是会话持久化的 flush、`agent/turn-stopping` 检查点和 Auto review 的角色，**没有文件编辑的撤销或回滚功能** | 回滚交给 git 或用户，这和 `SAFETY.md` "keep backups" 的立场一致 |
| 安全模型的不对称 | — | bash 沙箱不限制网络：bwrap 共享网络命名空间，Seatbelt 用 `allow default`（`profiles.ts:16-58`）。`web_fetch` 却有严格的 SSRF 防护和 DNS 钉扎（`packages/web/web-fetch-http/src/network.ts:1-15`） | 沙箱里的 `curl` 可以访问任何地址。`SAFETY.md:7,13` 也明说项目没有经过安全审计，沙箱"do not guarantee isolation" |
| 自认的局限 | — | `fs-sandbox` 自称 "containment, not a security boundary"（`packages/fs/fs-sandbox/src/index.ts:1-25`）；压缩默认值 0.8/0.16 "no corpus-backed guidance"；`CHARS_PER_TOKEN = 4` 会低估 CJK 文本（`packages/llm/token-meter/src/estimate.ts:13`） | 这些是诚实写明的边界，读的时候别误当成保证 |
| 行号精度 | — | 笔记里有少数行号是推算的，例如 `agent.ts` 中工具增量那段约在 `655-664`，`compaction-basic/src/index.ts` 的溢出路径约在 `190-250`；配套插件报告基于另一个提交（`4b399c3`，npm `0.2.3-alpha.2`），行号和本计划不同 | 打开文件后先 grep 函数名再定位，不要只信行号 |

## 结语

如果只能从 dsh 带走一样东西去造自己的 agent，最值得抄的不是插件系统，而是**"请求从日志推导、绝不从内存拼装"这条纪律**。插件化、per-agent scope、typert 这些机制都很精巧，但它们回答的是"怎样装卸功能"。日志纪律回答的问题更根本：怎样让压缩、分叉、恢复、回放、快照测试、SDK、UI 全都收敛到同一个机制上，同时让 DeepSeek 的前缀缓存自然命中。代价也写在代码里：事件类型多，顺序规则多，持久格式只能做相邻迁移，TS 要维护两个 program，框架要自己 vendor 和加固。这五周的计划，本质上是带你逐项看清楚这份代价换来了什么。

研究者有几处没有深入，这些正好是读完五周之后的下一站：`surface.ts` 中 surface 折叠的完整实现、`ptc.ts` 和工具 schema DSL、preset 怎样用 `ctx.isolate` 给每个 Agent 建立独立的服务领域、浏览器端的 `client/web` 启动内核和 `client/modules` 模块系统，以及 Desktop IPC 的消息词汇。当你能用第 2、3 周学到的不变量去预测这些模块的行为，再读代码去验证预测时，说明你已经从读懂 dsh 走到了能按 dsh 的方式思考。
