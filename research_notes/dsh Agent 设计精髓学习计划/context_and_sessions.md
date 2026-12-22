# dsh 的上下文管理、Prompt 构建、压缩（Compaction）与会话持久化

本文所有引用都相对于仓库根目录 `/Users/bytedance/codes/open-source/deepseek-harness`（版本 0.2.1-alpha.2，根 `package.json`）。行号是我在本次检出中直接读源码确认的；标 "≈" 的是从相邻读取推算出来的。`.agents/notes/...` 下的文件是仓库自己的设计决策记录（"Agent Notes"），属于一手的设计依据。

贯穿下面所有内容的一句话模型：**会话是一个只追加（append-only）的事件日志；模型看到的东西是对这个日志的确定性 *surface* 折叠（fold）结果；所有改变上下文的操作（系统提示词、AGENTS.md、技能目录、运行时事实、压缩摘要）都是带有类型化来源的 surface 事件，而且都按"保护 provider 前缀缓存"的原则设计。**

---

## Q1：系统提示词和每轮上下文是怎么组装的？

### 要点
dsh 把上下文分成三条通道：(1) 一个有序的*系统提示词*，由带编号的 section 组成，渲染后作为 surface 节点 0 上的 `system/message`；(2) 一份*运行时上下文快照*（cwd、沙箱、审批、委派等），只在变化时作为 user 角色消息提交；(3) 带来源的 user 角色 `<system-reminder>` 消息（AGENTS.md、技能目录、附件），追加到历史里，**不放进**系统提示词。

### 有出处的发现
- `PromptSection` 由 order 和 name 排序；"会变的事实"走另一种类型 `PromptContext`，文档称之为"cache-safe counterpart"（缓存安全的对应物），它以持久化的 user 角色快照形式记录，并且"only when it changed or compaction removed it"（只在变化或被压缩移除时记录）。来源：[docs/subsystems/system-prompt.md:40-105]
- section 的位置统一在中央分配，不由各插件自己决定：`SECTION_ORDERS` = `HARNESS_IDENTITY:-1000`、`DEPLOYMENT_PERSONA_PREFIX:0`、`PLAN_POLICY:500` … 各工具指引 `1000–3100` … `STRUCTURED_OUTPUT:9900`，然后是 `HARNESS_SOURCE:10000`、`WEB_SURFACE:10100`、`DEPLOYMENT_PERSONA_SUFFIX:10200`。代码注释（中文）写的是"本地路径和 endpoint 位于可复用指令之后"，也就是"把本地路径/endpoint 放在可复用指令之后"。来源：[packages/core/system-prompt/src/index.ts:127-162]
- 运行时上下文的顺序是另一套分配：`WORKING_DIRECTORY:100`、`SANDBOX_POLICY:110`、`APPROVAL_POLICY:115`、`SUBAGENT_DELEGATION:120`。来源：[packages/core/system-prompt/src/index.ts:166-172]
- 工具 schema 默认按名字排序；也可以配置 `toolOrder`，但其中必须恰好出现一次保留项 `<unlisted-tools>`，用来放未列出的工具。来源：[packages/core/system-prompt/src/index.ts:193-228]
- `assemble()` 的流程：解析变量（作用域越近的变量会遮蔽全局变量），合并全局层和作用域层的 section/context，克隆工具参数，按顺序排序，执行 `system-prompt/assemble` waterfall，最后强制执行 `complete` section（只能有一个）并处理运行时上下文的抑制。来源：[packages/core/system-prompt/src/index.ts:593-668]
- `refreshContext()` 在每次请求准入（admission）时只刷新 context provider 的文本；sections、tools、variables 保留已接受的那次组装结果，所以重试时 prompt 本身不会被重新计算。来源：[packages/core/system-prompt/src/index.ts:563-584]
- 服务自身注册了 harness identity 和 persona prefix/suffix 三个 section。来源：[packages/core/system-prompt/src/index.ts:438-450]。`dsh-persona` 在挂载它的作用域里注册 `deployment:persona-prefix/suffix`（同名遮蔽），可选 `complete: true`，即用前缀替换整个提示词。来源：[packages/preset/persona/src/index.ts:42-71]
- Agent 预设（preset）声明式地选择工具、prompt section 和技能，每个预设对应一个注册表持有的 scope；插件注册会继承这个 preset scope。来源：[packages/preset/agent-preset-registry/README.md:12,56]
- 循环中的步骤顺序（由设计说明确定）："claim inbox → `systemPrompt.assemble()` → project runtime context → `agent/pre-step` waterfall → project system prompt → `step/start` → commit `system/message` (when changed) → commit `user/message`s → `agent/request` waterfall → `request/header` → `request/context` → stream"。来源：[.agents/notes/implemented/architecture/2026-09-02-system-prompt-as-surface-node.md 中的 "Ownership in the loop" 一节]
- 对应代码：`preStep()` 先组装，再在 `agent/pre-step` 的默认分支里把运行时上下文快照追加到已 claim 的消息之后。来源：[packages/core/agent-loop/src/agent.ts:267-288]。`step()` 渲染 prompt（L407），每次尝试都执行 `refreshContext`（L411），用 `inHistory`/`startsSeries` 调用 `SystemPromptProjection.project` 做投影（L416-421），然后追加 `system/message` 提交（L422-424）。来源：[packages/core/agent-loop/src/agent.ts:400-424]
- 请求是*从 surface 推导出来的*，不是拼字段拼出来的：`buildRequest` 冻结 `session.deriveMessages()`（系统消息在最前），加上 `header.config`、`header.tools` 和 `toolHistory`；请求里没有单独的 `system` 字段。来源：[packages/core/agent-loop/src/agent.ts:686-703]；设计依据见 [.agents/notes/implemented/architecture/2026-09-02-system-prompt-as-surface-node.md]
- 运行时上下文的去重：`RuntimeContextProjection` 记住最后一份保留下来的快照，只有渲染文本不同时才产生新消息；如果某个上下文被清空，会提交固定文本 `"Current runtime context: none. Earlier runtime-context snapshots no longer apply."`；当快照被某次替换（如压缩）遮蔽时，状态会重置，于是下一步会重新注入快照。来源：[packages/core/agent-loop/src/runtime-context.ts:20,113-164]。快照的开头是 "Current runtime context. This snapshot supersedes earlier runtime-context snapshots."。来源：[packages/core/system-prompt/src/index.ts:304]
- AGENTS.md / CLAUDE.md 加载（`dsh-agent-instructions`）：用户全局链（`$DSH_HOME/AGENTS.md`，然后 `~/.agents/AGENTS.md`）加上从项目根（`.git` 标记）到 cwd 的项目链，按"从宽到窄"排列；`*.local.md` 作为叠加层；裁剪后内容相同的文件去重；在 `<system-reminder>` 中作为**一条持久化的 user 消息**注入，位置在第一个 pre-step。`maxBytes` 是必填项（dsh-base 用 65,536）；超预算时先丢弃较宽泛的文件，再截断最具体的那个，并附带可见的 `Workspace instruction budget …` 提示。来源：[packages/context/agent-instructions/README.md "What the agent gets"/"Configuration"/"Observing the budget"]；预算逻辑见 [packages/context/agent-instructions/src/render.ts:348-405]
- 嵌套指令的发现由*触碰*驱动：成功的 `read`/`write`/`edit` 访问到更深目录时，会追加 "Additional instructions from: …" 消息；文件变化追加 "Updated instructions"，文件删除追加 "Instructions removed"。shell 里的 `cd` 不会触发（"shell syntax … is not a reliable filesystem seam"）。来源：[packages/context/agent-instructions/README.md "Main flow"/"Known Limitations"]；inbox 拼接逻辑见 [packages/context/agent-instructions/src/index.ts:247-270]
- 防注入：指令内容里的字面量 `</system-reminder>` 会被转义，这样仓库里的文本无法提前闭合插件拥有的框架。来源：[packages/context/agent-instructions/src/render.ts:16-17,87-89]
- 落盘后的实际顺序（录制的快照）：`system/message`（`{{system}}`）→ 用户的提示 → AGENTS.md 基线（`source.kind: "agent-instructions", baseline: true, baselineIdentity`）→ 运行时上下文快照（`source.kind: "runtime-context", form: "snapshot", sections: […]`），每一条都带 `"surfaceOp":"append"`。来源：[snapshots/session/agent-instructions/session.v4.jsonl:1-12]
- 附件：二进制内容存在日志之外，以内容寻址、不可变的 `ImageAttachmentRef`（`sha256:` id）存储，并且"persist-before-event"（先落盘再写事件）；事件和模型可见的块中只有引用，绝不出现 base64 或本地路径。本地后端的限制：每条消息 20 张图 / 200 MiB，单张源图 20 MiB / 64 MP / 每边 8192 px，归一化到长边 2048 px / 4 MiB。来源：[docs/subsystems/attachment.md:3-6, "Identity and verified metadata"]

### 推断
- 系统提示词里放的是*跨会话可复用、很少变化*的指令；凡是*针对本会话或会变化*的内容（cwd、策略、AGENTS.md、技能、时间）都作为带类型来源的 user 角色历史消息进入。这是整套设计最核心的"上下文卫生"决策，下面的缓存设计和压缩设计都依赖它。
- 由于每条上下文消息都是日志里带来源（`source.kind`）的事件，"模型在第 N 步看到了什么"可以只靠日志复现，不依赖进程状态。

### 学习练习
1. **阅读**：完整读一遍 `SECTION_ORDERS`，把每个 section 名对应到注册它的包（`grep -rn "getSectionOrder('" packages --include='*.ts' | grep -v /lib/`）。思考：为什么 `HARNESS_SOURCE` 和 `WEB_SURFACE` 要排在所有工具指引之后？
2. **追踪**：在 `agent.ts` 的 `preStep` 和 `step` 里打断点或加日志，运行一个带 AGENTS.md 的单轮会话，把提交事件的顺序和 `snapshots/session/agent-instructions/session.v4.jsonl` 对照。
3. **实验**：用 `maxBytes: 300` 和三层嵌套的 AGENTS.md 运行，确认先丢弃宽泛文件、再截断最具体文件，以及预算提示的效果（参考快照 `snapshots/session/agent-instructions-budget`）。

### 未能确认的部分
- `renderPrompt`/`renderContextSections` 的确切格式（各 section 之间的分隔符）没有逐行读。这些在 `packages/core/system-prompt/src/index.ts` 中（≈L280-320）。

---

## Q2：提示词缓存是怎么优化的？

### 要点
缓存稳定性是一条贯穿全局的设计约束：每个包的 README 都有必填的 "KV Cache effect" 小节。核心手段是：把会变的事实移出系统提示词，写成只追加的 user 消息；系统提示词作为 surface 节点 0，在支持的路由（`deepseek-flash`）上提示词变化时*追加*新的系统消息，而不是改写消息 0；工具变化作为 `developer/message` 增量下发；压缩时的摘要请求逐字节重放会话前缀。

### 有出处的发现
- 文档约定：`packages/` 下有 324 个 `README.md` 包含 "KV Cache effect" 小节（`grep -rln "KV Cache effect" packages --include=README.md`）。来源：[这次运行 grep 的结果]
- 问题描述原文："Every system prompt change costs the whole provider prefix cache… the DeepSeek context cache misses from the first token"；而运行时上下文快照设计之所以存在，"precisely because moving a changing fact out of the prompt was the only way to keep the prefix stable"。来源：[.agents/notes/implemented/feature/2026-09-02-in-history-system-prompt-replacement.md "Problem"]
- 模型能力 `systemPromptUpdate: 'in-history'`（每个 catalog 模型单独声明；内置的 `deepseek-flash` 声明了它）：模型"accepts a `system` message at any position … and treats the latest one as the complete effective system prompt"（接受任意位置的 system 消息，并把最新一条当作完整生效的系统提示词）。在支持的路由上，如果当前请求 series 还在延续，循环会在本步 user 消息*之前*追加一个新的 `system/message`；当 series 重新开始（压缩/替换导致 surface 代数变化，或者路由不支持 `toolUpdate` 时工具集合变化）时，它会合并，即重写节点 0 并把后面的副本清空，因为"a series start already costs the cache"（新 series 本来就已经丢了缓存）。来源：[同一篇设计说明的 "Decision rule" 表格]；代码见 [packages/core/agent-loop/src/runtime-context.ts:88-103] 和 [packages/core/agent-loop/src/agent.ts:416-421]
- 被否决的备选方案里也有缓存方面的推理："Re-baseline on every resume" 被否决，因为"The cache persists across restarts for hours to days"（缓存能跨重启保留数小时到数天）；只发送增量 section 被否决，因为最新的系统消息就是完整提示词。来源：[in-history 设计说明 "Alternatives considered"]
- 节点 0 受保护：`assertSystemHeadRewrite` 会拒绝覆盖节点 0 的替换操作，除非替换者本身是 `system/message`。来源：[packages/core/session/src/surface.ts:493,539]
- 工具增量：`request/header.tools` 记录的是当前生效的工具；名字层面的增减作为一条 `developer/message`（来源 `tool-registry`）下发，DeepSeek 会把它翻译成 `tool_addition`/`tool_removal` 块和 `defer_loading`；`deepseek-flash` 声明的是 `addition-only`。同名工具的 schema 变化"invalidate prefix reuse even on in-history routes"（即使在 in-history 路由上也会让前缀复用失效）。来源：[.agents/notes/implemented/architecture/2026-09-20-dynamic-tool-updates.md "Decision"/"Alternatives"]；代码见 [packages/core/agent-loop/src/agent.ts:≈655-664]
- `request/header` 只在配置或工具变化时以 reason `change` 写入；提示词替换之后跟一个 `series` header，所以"prompt change vs tool change are distinguishable in the log"（日志里能区分是提示词变了还是工具变了）。来源：[system-prompt-as-surface-node 设计说明 "Consequences"]；代码见 [packages/core/agent-loop/src/agent.ts:632-650]
- AGENTS.md 和技能目录的 "KV Cache effect" 都写着"Append-only after the existing reusable prefix"（追加在已有可复用前缀之后）；指令基线如果身份不兼容，会追加一份完整替换，而不是改写。来源：[packages/context/agent-instructions/README.md "KV Cache effect"]；[packages/skill/tool-skill/README.md:135-137]
- 时间上下文是*每步*持久化事件，不在提示词里："The plugin contributes nothing to system-prompt assembly or `request/header`"。来源：[.agents/notes/implemented/feature/2026-07-16-durable-per-step-time-context.md:54]
- 附件：归一化和请求投影是确定性的，所以"An unchanged attachment and route policy reuse identical cached request bytes on later turns"（附件和路由策略不变时，后续轮次复用相同的缓存请求字节）。来源：[packages/attachment/attachment-local/README.md:124-126]
- 压缩时的摘要器复用热前缀："Replaying the system prompt held by the `system/message` at surface node 0, the last routed request's tools, and the shadowed-region messages byte-for-byte makes the auxiliary call a genuine prefix of the conversation, so only the trailing instruction and the summary output are uncached." 来源：[packages/compaction/compaction-basic/README.md "Design philosophy"]；代码见 [packages/compaction/compaction-basic/src/region.ts:531-563]
- 可观测性：`cacheReadTokens` 是可观察的缓存效果；有一个功能专门在 TUI 页脚显示缓存命中率，另一个是高命中率时显示小数。来源：[in-history 设计说明 "Presentation and accounting"]；[.agents/notes/*/feature/2026-07-21-tui-footer-cache-hit-rate.md]、[2026-08-19-high-cache-hit-decimal-display.md]（只看了文件名）
- 恢复会话不是新 series（`resume` header ≠ series 开始），所以如果重启前后提示词有变化，新提示词会被追加，跨进程的 provider 缓存可能仍然有效。来源：[in-history 设计说明 "Decision rule"，最后一段]

### 推断
- 缓存策略可以概括成三条规则：**(a) 前缀不可变**（日志只追加，节点 0 受保护）；**(b) 变化以追加形式落在尾部**（运行时快照、指令、技能目录、工具增量、in-history 提示词）；**(c) 失效要集中、要有记录**（series 开始/压缩时一次性合并，日志里有 `series` header 和 `replaceGeneration` 可查）。
- 运行时上下文快照放在用户提示*之后*（见快照文件），所以每步只有变化的尾部不会命中缓存。
- 代价也是明确接受的：追加的提示词版本会一直占 token，直到被压缩遮蔽（"A deployment whose prompt changes on most steps is better served by moving that fact into runtime context"）。

### 学习练习
1. **阅读**：通读 in-history 设计说明的 "Decision rule" 表格，然后对照 `runtime-context.ts:88-103`，把四行规则分别对应到代码分支。
2. **实验**：把 `runtime-context.spec` 风格的测试（`packages/core/agent-loop/tests/system-prompt-projection.spec.ts`）跑起来，加一个 case：在 in-history 路由上切换 plan 模式两次，确认会产生两个追加节点，并且压缩之后会合并回节点 0。
3. **度量**：构造一个 20 步的会话，中途切换一个工具，比较 `assistant/message` 里的 `usage.cacheReadTokens`，分别看 `toolUpdate` 支持和不支持两种路由。

### 未能确认的部分
- 我没有在 `packages/llm/llm-deepseek` 里核对确切的 DeepSeek 线协议（`tool_addition` 块、beta header 名称），这些信息来自设计说明。另一位研究者如果负责 LLM 层，应该能确认。

---

## Q3：压缩是怎么工作的？

### 要点
压缩是一个可选的*能力接缝*（`ctx.compaction`），默认后端是 `compaction-basic`。它有两个自动触发点：步骤前的压力检查，以及 provider 确认的上下文溢出。先做无模型调用的工具结果裁剪，再找出最老的、工具调用配对平衡的那段 span（不含系统提示头，保留按价格计算的近期尾部），用一次复用缓存的 LLM 调用生成结构化 Markdown 检查点，最后用一条 `user/message` 以 `surfaceOp: replace` 原地替换那段 span。整个过程包在一个记录进日志的 `compaction/start … compaction/end` 锁里；原始事件不会被删除，只是被遮蔽。

### 有出处的发现
- 接缝划分：服务定义 `dsh-compaction`、提供者 `dsh-compaction-basic`、用户侧消费者 `dsh-command-compact`（`/compact`）。三个只写日志的事件 `compaction/start|summary|end`；"the summary itself rides on a separate `user/message` with `surfaceOp: { op: 'replace', startSeq, endSeq }` — the only surface mutation performed by summary compaction"（摘要本身走一条单独的 user/message，这是摘要压缩对 surface 做的唯一修改）。来源：[docs/subsystems/compaction.md:5-15]
- 崩溃安全的锁："Releasing the lock last turns a crash mid-operation into a detectable orphaned lock"（最后才释放锁，因此中途崩溃会留下可检测的孤儿锁）；在更新的 `session/end-seed` 之前的未匹配 start 被视为过期。来源：[docs/subsystems/compaction.md:19-21]；end-seed 的说明见 [docs/subsystems/session.md:737-745]
- 触发公式：`floor(min(W × thresholdRatio, W − O − headroomTokens))`，默认 `thresholdRatio 0.8`、`headroomTokens 65,536`；保留部分 = `retainRatio 0.16 × (W − O)`（或绝对值 `retainTokens`）；`compactionRetries 1`、`maxOverflowRetries 1`；`modelPolicies` 按精确的 `{provider, model}` 覆盖。来源：[packages/compaction/compaction-basic/README.md "Tuning when condensation starts"]；代码见 [packages/compaction/compaction-basic/src/config.ts:153-215]
- 容量 `W` 由 LLM 适配器按精确路由提供（`resolveModelInfo`），不由压缩插件决定；DeepSeek 内置条目声明 1,000,000 token 上下文。来源：[.agents/notes/implemented/architecture/2026-07-20-routed-model-context-and-compaction-policy.md "Adapters own exact-route capacity"]
- 压力路径：`agent/pre-step` 监听器调用 `compactIfNeeded(agent,'pressure')`；配置错误时只警告一次，然后带着完整历史继续。来源：[packages/compaction/compaction-basic/src/index.ts:158-176]。溢出路径：`agent/request-error` 上收到 `CONTEXT_WINDOW_EXCEEDED_CODE`，按 agent 计数重试；只有 `replaceGeneration` 前进了才重试。来源：[packages/compaction/compaction-basic/src/index.ts:190-≈250]
- `compactIfNeeded`：溢出时会裁剪，然后以 `retainTokens=0` 选区间（尽量多地缩减）；压力时先解析容量，低于阈值就退出，然后裁剪，重新测量，再最多执行 `compactionRetries+1` 次"选区间 → 压缩 → 重新测量"的循环，仍超阈值则抛错。来源：[packages/compaction/compaction-basic/src/index.ts:269-345]
- 区间选择：起点是第一个非 system 节点（`firstIdx = systemHead ? 1 : 0`），从尾部往前累加价格直到 ≥ `retainTokens`，再把切点往前移，直到 `toolPairingBalancedBefore` 为真（绝不拆开 assistant 工具调用和它的结果）。来源：[packages/compaction/compaction-basic/src/region.ts:99-156]；配对检查见 [packages/compaction/compaction/src/tool-pairing.ts:112-126]。保留的边界是"preserve tool-call/result pairing but not whole turns"（保留工具调用/结果配对，但不保证整轮完整），所以一个超大轮次里较早的已关闭步骤也可以被压缩。来源：[docs/subsystems/compaction.md:57]
- 正确性检查：拒绝不比原文小的摘要（`summary is not smaller than the shadowed content`）。来源：[packages/compaction/compaction-basic/src/region.ts:420]。自动路径要求整个 surface 稳定；手动 `/compact` 只要求选中的 span 稳定，因此并发注入的上下文能保留下来。来源：[packages/compaction/compaction-basic/src/region.ts:431-470]；[docs/subsystems/compaction.md:21]
- 提交：追加 `compaction/summary`（包括 `rawOutput`、`shadowedSeqs`、`shadowedTokenCount`、provider/model/maxTokens/usage，所以这次一次性调用"reconstructable from log + code"，能从日志加代码重建），然后追加替换用的 `user/message`，其 `sourceEventSeqs: [startSeq, summarySeq, ...shadowedSeqs]`。来源：[packages/compaction/compaction-basic/src/region.ts:471-522]；[docs/subsystems/compaction.md:15-17]
- 摘要提示词：最后一条 user 消息 "You are now acting as a compaction engine…"，要求固定的章节：Primary Request and Intent / Key Technical Concepts / Files and Code / Errors and Fixes / Pending Jobs / Current Work / Next Step / Critical Context；规则包括逐字保留路径、命令、错误字符串，以及合并已有的 `<compacted-summary>`，而不是原样复制。模型之后看到的检查点会带上前言 "This is an automatically generated checkpoint …"，内容包在 `<compacted-summary>` 里。来源：[packages/compaction/compaction-basic/src/summarizer.ts:22-23,33,71]；[README "Model Experience"]
- 工具结果裁剪器（无模型调用，在摘要前运行）：超过 `thresholdChars 8192` 的结果只保留头 4096 和尾 1024 个码点，中间替换掉；被替换的原文由一个 `compaction/prune` 影子价格事件引用。来源：[packages/compaction/compaction-tool-result-pruner/src/config.ts:11-13]；[packages/compaction/compaction-tool-result-pruner/src/index.ts:87-109]；[docs/subsystems/compaction.md:115-133]
- 图片卸载：较老的图片被永久替换为文本，文本里写明附件和只读路径；这个选择在换路由、恢复、重放之后仍然生效。来源：[packages/compaction/compaction-image-offload/README.md "Summary"]
- 度量：`ctx.tokenMeter` 是一个单例，做重放折叠；它以 provider 的 usage 为锚点，回退方案是 `CHARS_PER_TOKEN = 4` 的启发式估算（README 承认这会低估 CJK 文本和 JSON Schema 的 token 数）。来源：[packages/llm/token-meter/src/estimate.ts:13]；[compaction-basic README "Dev Note"]
- 已知限制：无法缩减系统提示词、工具或前缀；无法拆分一个不可分的巨大单元；摘要失败时会带着完整超预算历史继续。来源：[compaction-basic README "Known Limitations"]
- **关于 `benchmarks/conversation-fold` 的澄清**：它测量的*不是*压缩，而是 Web 客户端把 200 条回复、500,000 个流式增量折叠成 1,600 条紧凑记录的速度（预期 16 ms，增量规模扩大时的缩放比 2.5×）。这里的 "fold" 指 UI 投影折叠。来源：[benchmarks/conversation-fold/conversation-fold.bench.client.ts:17-45]

### 推断
- 压缩是*非破坏性*的：被遮蔽的事件仍在日志里（人类可读的对话记录读的是追加来源的事件），所以 UI 能完整显示历史，模型看到的则是压缩后的视图。"surface vs log" 的区分正是让这件事成立的关键抽象。
- 正确性来自不变量，而不是靠"希望摘要写得好"：工具配对平衡的边界、受保护的头部、缩小检查、稳定性重校验、单一记录锁，以及基于代数的重试证明。
- 压缩会让缓存失效，"from the first replaced history token"（从第一个被替换的历史 token 开始），但由于压缩区间总从节点 1 开始，系统提示词加工具这段前缀依然保持热缓存。

### 学习练习
1. **阅读**：按顺序读 `region.ts`：`selectCompactableRange` → `compactSurfaceRegion` → `commitCompactionBody` → `buildSummarizationInput`。
2. **追踪测试**：`packages/compaction/compaction-basic/tests/compaction-loop-repro.spec.ts`（防止反复压缩）和 `manual-compaction.spec.ts`（busy/changed/summary 等错误码）。
3. **实验**：在 `modelPolicies` 里把 `thresholdRatio: 0.05` 配给回放模型，运行一个多步会话，然后用 `grep '"compaction/'` 查看 JSONL，观察 start/summary/end，以及带 `surfaceOp.replace` 的那条 `user/message`。
4. **思考题**：为什么溢出恢复时 `retainTokens=0`，压力压缩时却不是？如果被遮蔽的 span 里含有一个 in-history 的 `system/message`，会发生什么？

### 未能确认的部分
- 没有找到按语料统计的默认值依据：README 明确说 0.8/0.16 "fixed defaults … no corpus-backed guidance"（固定默认值，没有语料支撑）。

---

## Q4：技能是怎么发现、加载和注入的？

### 要点
技能采用渐进披露：一份持久化的、按名字排序的*目录*（只有名字和描述，默认每条最多 500 字符）在第一个 pre-step 作为 user 角色 `<system-reminder>` 注入；完整内容只在模型调用 `skill({name})` 时以工具结果返回，或者在用户输入 `/name` 时注入。目录变化通过摘要（digest）比较检测，并以完整替换的形式追加（只追加、对缓存友好）。

### 有出处的发现
- 组成：注册表 `ctx.skills`（`dsh-skill`）、文件系统提供者、打包提供者（office、badge、Windows ACL），以及消费者 `dsh-tool-skill`（负责目录和 `skill` 工具）。来源：[docs/subsystems/skills.md:3-5]
- 本地发现的优先级：`project-dsh 100 (<root>/.dsh/skills)`、`project-agents 200 (.agents/skills)`、`custom 300`、`user-dsh 400`、`user-agents 500`、`bundled 600`；用 Chokidar 监听；名字必须是 kebab-case；支持 `<name>/SKILL.md` 或 `<name>.md` 两种形式。来源：[docs/subsystems/skills.md "Local discovery priority"/"Skill identity"]
- 调用策略：frontmatter 里的 `disable-model-invocation` 和 `user-invocable` 规范化为 `{modelInvocable, userInvocable}`；只能由用户调用的技能只能通过 `/name` 进入。来源：[docs/subsystems/skills.md "Summaries…"]；[packages/skill/tool-skill/README.md:89]
- 不完整的快照不会被缓存，并保留上一次可用的视图；注册表不缓存完整定义，每次 `get()` 都会重新读取内容。来源：[docs/subsystems/skills.md "Lookup and configuration"]
- 目录的生命周期：`agent/pre-step` 监听器对 `<available_skills>` 条目计算摘要，与最新可见的 `skill-catalog` 消息比较，有变化时追加完整替换；全部删除时追加显式的空目录；压缩把旧目录遮蔽后会重新建立目录。来源：[packages/skill/tool-skill/src/index.ts:179-245,256-336]；[docs/subsystems/skills.md "Session catalog and tool contract"]
- 设计理念："the catalog is a durable projection, diffed by a digest over the published entries rather than the rendered prose"（目录是持久化投影，按已发布条目的摘要做差异比较，而不是比较渲染后的文字）；工具加载和 `/name` 两条路径共用一个 `renderSkillContent`（`<skill_content>`、`<skill_resources>`、`<skill_instructions>`）。来源：[packages/skill/tool-skill/README.md:75]
- 目录提示词规定先加载再行动："do not infer or follow a skill's instructions until it has been loaded"。来源：[packages/skill/tool-skill/README.md:126]
- KV Cache 效果：初始目录追加在可复用前缀之后，后续变化也是只追加。来源：[packages/skill/tool-skill/README.md:135-137]

### 推断
- 技能沿用了和 AGENTS.md、运行时上下文一样的模式（持久化、带来源、只追加、压缩后可重建）。学会了一个，另外几个就都看得懂。
- 只修改技能正文"change later tool calls without producing catalog messages"（会影响后续工具调用，但不会产生目录消息），因为正文只活在工具结果里。

### 学习练习
1. 在 `.dsh/skills/` 下创建一个技能，在会话中途修改它的描述，观察 JSONL 里的替换目录消息；再只改正文，确认没有产生目录消息。
2. 读 `tool-skill/tests/tool-skill.spec.ts` 里关于压缩隐藏了目录的那些 case。

### 未能确认的部分
- 我没有逐行读 `skill-filesystem/src/index.ts` 里的监听器内部实现。

---

## Q5：会话是怎么持久化、分叉、恢复和重连的？

### 要点
一个会话就是一份只追加的 JSONL 事件日志（默认存成带校验的拼接 Zstandard 帧）。写入通过单写者句柄完成，写后批处理窗口为 200 ms，每批都 fsync。崩溃恢复从不截断已提交的轮次；读取方会追加合成的收尾事件。分叉 = 深拷贝事件前缀 + `session/end-seed {inherited:true}`。格式版本化时保留不可变的历史文件代，并逐级做相邻迁移。重连就是 Web 客户端从一个"基线 + 游标"重新建立数据。

### 有出处的发现
- 接缝：`ctx.sessionPersistence` 提供 `create/open/stat/list`，每个会话一个 `SessionHandle`（`read/append/flush/close`）；同一 id 第二次 `open(id,'write')` 会以 `SessionAlreadyOwnedError` 拒绝。"no parallel persisted event type"（不另设持久化事件类型），持久化的就是 `SessionEvent` 本身。来源：[docs/subsystems/persistence.md:3-12]
- 唯一的第一方后端是 JSONL；SQLite 持久化被移除，以免同时维护两套权威格式（"an unselected production provider still multiplies every durable-format, lifecycle, platform, and migration obligation"）。SQLite 只用于 FTS 查询，那是一个可重建的派生索引。来源：[.agents/notes/implemented/simplification/2026-08-30-jsonl-only-session-persistence.md]
- 磁盘布局：`<root>/--<normalized-cwd>--/<encoded-id>/session.v3.jsonl.zstd`（以及更高的 `vN`）；一个头帧加上每次追加批次一个帧；每行一个事件；`sourceEventSeqs` 中长度 ≥3 的连续序列存成 `[start,end]`；列会话时只读头帧；会话延迟物化（第一次 `append` 才落盘）；跨进程用 `flock(2)` 锁 `session.lock`。来源：[packages/session/session-persistence-jsonl/README.md:54-82,108,165]
- 写后批处理：`LIVE_WRITE_BATCH_MAX_DELAY_MS = 200`；`session/event` 是同步的，不会阻塞生产者；`session/flush` 是持久化屏障，循环在 claim 下一轮之前会用它。来源：[packages/session/session-persistence-jsonl/src/storage.ts:36,277-280]；[docs/subsystems/persistence.md "The flush checkpoint"]
- 崩溃恢复："Persistence does **not** truncate or repair it — a single turn can be huge"（持久化层不截断也不修复，因为单个轮次可能非常大）；残缺的尾部帧只贡献其中完整的记录；恢复时会追加 `interruptedTurnClosers`（缺失的工具错误、`step/end`、`turn/end{interrupted}`）。来源：[docs/subsystems/persistence.md "Crash recovery…"]；[packages/core/session/src/repair.ts:209-211]。模型看到的是 `TOOL_NOT_STARTED` 或 `TOOL_OUTCOME_UNKNOWN`，后者会告诉模型只重试只读或幂等的操作。来源：[packages/session/session-persistence-jsonl/README.md:144]
- 持久化契约：所有 `event.data` 必须可 JSON 序列化，由 `Session.append` 在源头强制检查。来源：[docs/subsystems/session.md:798-802]
- 推导出的历史：`deriveMessages()` 有缓存（每个 surface 节点只投影一次，改写时重建）并被冻结；`deriveEventMessage` 是公开的，让外部重建者用完全相同的规则。来源：[docs/subsystems/session.md:666-675]；[packages/core/session/src/index.ts:984]
- 分叉：`SessionStore.fork(source, boundary?, childId?)` 要求前缀结束在已关闭的轮次之外，深拷贝种子，设置 `parentSession`、`isSeeded:true`、`inheritedEventCount`；`buildForkSeed` 追加 `session/end-seed {inherited:true}` 和 `forked` 收尾事件。来源：[packages/core/session/src/index.ts:1379-1398]；[packages/core/session/src/fork.ts:21-29]；[docs/subsystems/session.md:677-683]
- end-seed 存在的理由："seed history and live work are otherwise byte-identical, which defeats any plugin owning a standalone open/close bracket"（否则种子历史和实时工作字节上完全相同，任何拥有独立开闭括号的插件都无法分辨）。例如压缩时的孤儿锁就靠它区分。来源：[docs/subsystems/session.md:739-743]
- 恢复会话：`ctx.agents.resume({resumeSessionId})`；新循环组装*当前*的请求外壳；"A resumed loop can reuse provider cache only when its reconstructed history, current envelope, and model route match"（只有重建的历史、当前外壳和模型路由都匹配时，恢复后的循环才能复用 provider 缓存）。来源：[docs/subsystems/persistence.md "CreateSessionOptions"]；[packages/session/session-persistence-jsonl/README.md:151]
- 格式版本化：`SESSION_FORMAT_VERSION = 4`；V4 已定稿，最新发布版本 4（证据标签 `dsh-v0.2.0-rc.2`）；历史文件代保持不变（"source path, byte, and inode unchanged"），新文件代以排他方式发布；每次持久化类型变化都要在 `docs/persistence-changes/` 下写一份带日期的确认记录（含 schema 快照），并给出 same-version 或 version-bump 的判定规则。来源：[packages/core/session/src/types.ts:89]；[docs/session-format-status.md]；[docs/persistence-changes/README.md "Compatibility rules"]
- 快照测试：`snapshots/session/<scenario>/session.vN.jsonl` 同时是回放输入和预期输出；系统提示词和工具 schema 被规范化为 `{{system}}` 加 sidecar 文件（`system-prompt.expected.md`、`tool-schemas.expected.json`）。来源：[snapshots/AGENTS.md]；[snapshots/session/agent-instructions/]
- 重连（Web）：物理恢复和逻辑恢复分开；"A durable Session journal … replaces its window from every generation's opening snapshot; `page()` supplies older history"（持久化会话日志在每一代连接的开头快照处替换窗口，更早的历史用 `page()` 获取）；`follow()` 的第一帧包含 header、尾页、游标和投影基线；普通通知不会重放。来源：[docs/subsystems/web-client.md:48,77-87]。实时增量是仅客户端的 `assistant/live-chunk`；"Reconnect baselines expand the active process-local compact stream into the same transient events"（重连基线会把活跃的进程内紧凑流展开成同样的临时事件）。来源：[docs/subsystems/conversation.md:72]
- 基准测试（性能门槛）：`session-open`：一个 127,400 事件的会话，预期 迁移打开 220 ms / 读取 8 / 恢复 24 / 投影 14 / 重新打开时首屏历史 48 / agent 恢复 40 ms，重新打开预算 63 ms，保留堆 26.1 MB。来源：[benchmarks/session-open/session-open.bench.ts:51-76,87-90,318]。`active-stream-reconnect`：重连时带一个未完成的 100,000 增量推理前缀，预期 50 ms，上限 125 ms，堆 30 MiB。来源：[benchmarks/active-stream-reconnect/README.md]。`long-session-browser`：240 轮会话，测打开、翻页、Trajectory 视图、流式中输入。来源：[benchmarks/long-session-browser/README.md]

### 推断
- 选择"日志即真相 + 派生 surface"，换来四样东西：(1) 精确的请求重建，用于调试和快照测试；(2) 非破坏性的压缩；(3) 分叉只是复制前缀，并且得到相同的 provider 缓存前缀；(4) 崩溃恢复是读取方的工作，不需要持久化层的修复逻辑。
- 200 ms 的批处理窗口和每批 fsync，是在延迟和"最多丢多少"之间的明确取舍；`session/flush` 保证在轮次边界上的顺序。

### 学习练习
1. `zstd -dc session.v3.jsonl.zstd | jq -c '{type, surfaceOp}'` 解码一个真实会话，用笔和纸手工折叠 surface（重点看 replace 区间）。
2. 在 `packages/core/session/tests` 里，给一个日志在轮次中间截断的场景调用 `interruptedTurnClosers`，看它生成了哪些收尾事件。
3. 从一个 `turn/end` 处分叉某个会话，然后 diff 父子两个 JSONL：共同前缀、`session/end-seed {inherited:true}`、头部的 `isSeeded`。
4. 运行 `benchmarks/session-open`（`pnpm run build:bench`，再执行 vitest bench 配置），阅读分阶段的预算。

### 未能确认的部分
- `session-projection-cache`（让会话列表无需扫描正文的提示缓存）只从文档层面看过（[docs/subsystems/persistence.md "Lightweight source revisions"]），没有读源码。
- 服务端如何为 `follow()` 生成重连基线（`packages/api/session-controller`）没有读。

---

## Q6：最该读的 8–12 个文件（按顺序）

### 要点
按照数据在系统里流动的顺序阅读：先看日志/surface 模型，再看提示词如何进入 surface，然后是各个上下文生产者，再到压缩，最后是持久化。

### 有出处的发现（推荐阅读顺序）
1. `.agents/notes/implemented/architecture/2026-09-02-system-prompt-as-surface-node.md`：心智模型，以及完整的循环步骤顺序。
2. `docs/subsystems/session.md`（L296-445 surface 类型，L666-745 推导历史、分叉、end-seed）：`SurfaceOp`、`replaceGeneration`、`deriveMessages`。
3. `packages/core/system-prompt/src/index.ts`（L127-228 顺序，L563-668 refresh/assemble）：组装过程。
4. `packages/core/agent-loop/src/runtime-context.ts`（全部 164 行）：系统提示词和运行时上下文的投影规则。
5. `packages/core/agent-loop/src/agent.ts`（L267-288 preStep，L400-430 step 准入，L590-703 请求构建）：接口边界（循环本身的细节由其他研究者负责）。
6. `.agents/notes/implemented/feature/2026-09-02-in-history-system-prompt-replacement.md`：缓存策略的推理过程。
7. `packages/context/agent-instructions/README.md` + `src/render.ts`：一个完整的、只追加的上下文生产者。
8. `packages/skill/tool-skill/src/index.ts`：基于摘要的目录投影。
9. `packages/compaction/compaction-basic/README.md` + `src/region.ts` + `src/index.ts`：压缩算法和事务。
10. `.agents/notes/implemented/architecture/2026-07-20-routed-model-context-and-compaction-policy.md`：容量归属与阈值数学。
11. `docs/subsystems/persistence.md` + `packages/session/session-persistence-jsonl/README.md`：持久化、崩溃恢复、磁盘格式。
12. `packages/core/session/src/fork.ts` + `src/repair.ts`：分叉种子和崩溃收尾事件（两个都很短）。

### 推断
- 一个两周的学习计划可以这样安排：第 1–3 天（文件 1–5，加上 Q1 的练习），第 4–5 天（6–8，缓存实验），第 6–8 天（9–10，压缩实验），第 9–10 天（11–12，持久化、分叉和恢复练习），最后一天把一个快照会话（`snapshots/session/agent-instructions/session.v4.jsonl`）的 surface 端到端手工折叠一遍。

### 未能确认的部分
- 我没有逐行读 `packages/core/session/src/surface.ts`（surface 折叠的实现本身，约 500 行以上）；对想彻底弄懂的学习者来说，它是值得加读的第 13 个文件。
