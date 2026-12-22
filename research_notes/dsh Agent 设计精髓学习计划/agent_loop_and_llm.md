# dsh Agent: Core Agent Loop and LLM Integration

Scope: the "heart" of dsh (DeepSeek Harness, v0.2.1-alpha.2): how one user turn becomes model calls, tool calls and results. All sources are files in the local repo `/Users/bytedance/codes/open-source/deepseek-harness` (paths below are relative to that root; `:N` / `:N-M` are line numbers). Compaction/persistence and shell/sandbox internals are covered only at the points where the loop touches them.

Vocabulary used throughout. A **turn** is one user prompt handled to completion. A **step** is one model call plus the tool batch it produced. The **session log** is the append-only `SessionEvent` log, and it is the single source of truth. **Waterfall** / **serial** / **emit** are Cordis event dispatch modes. A waterfall is middleware with `next()`. A serial event awaits each listener in order. An emit is a fire-and-forget notification.

---

## Q1. Where is the agent loop, and how does one turn flow end to end?

### Takeaway
The whole driver is a small, readable class: `ReactLoopAgent` in `packages/core/agent-loop/src/agent.ts` (705 lines), plus `tool-calls.ts` (290 lines) for scheduling. The design choices that make it distinctive:
- It is a two-level loop. `turn()` runs steps, and `step()` runs model attempts.
- Every model request is derived from the durable session log. It is never built from in-memory chat state.
- Extensibility comes only through four named hook points: `agent/pre-step`, `agent/request`, `agent/request-error` and `agent/turn-stopping`.
- Core has no step cap. The turn ends when the model stops calling tools or a tool concludes the turn.

### Cited Findings
**Location and packaging**
- The loop is not in `packages/plan` or `packages/llm`. It lives in `packages/core/agent-loop`. Its README lists the files: `src/index.ts` (plugin/service, config, factory registration), `src/agent.ts` (the `ReactLoopAgent` driver: inbox, turn/step machine, cancellation), `src/inbox.ts`, `src/tool-calls.ts` (exclusive barriers plus a bounded parallel pool), `src/runtime-context.ts` and `src/constants.ts`. — [packages/core/agent-loop/README.md:95-106](packages/core/agent-loop/README.md)
- Other plugins depend on the abstract `agent` package, never on `agent-loop`, "so the loop stays swappable". `agent-loop` registers itself as the `AgentFactory` on `ctx.agents`. — [docs/subsystems/core.md:20](docs/subsystems/core.md); [docs/subsystems/core.md:51](docs/subsystems/core.md)

**Entry: inbox and phase machine**
- `send(message, target, wakeup)` splices the message into a durable inbox with two lanes, `next-turn` and `next-step`. `followup` = (`next-turn`, wake), `steer` = (`next-step`, wake), `inject` = (`next-step`, no wake). Waking input that arrives after an abort is redirected to `next-turn`. — [agent.ts:154-173](packages/core/agent-loop/src/agent.ts)
- The agent has three phases: `idle`, `maintenance` and `running`. A `running` phase carries `{abort, turn, step, wakeRequested}`. `wakeDriver()` starts one driver inside `ctx.agents.withInitiator(this, () => this.kick())`. If the agent is in maintenance or an aborted activity, the wake is latched and replayed later. — [agent.ts:42-50](packages/core/agent-loop/src/agent.ts); [agent.ts:214-235](packages/core/agent-loop/src/agent.ts)
- `kick()` runs `while (await this.turn()) {}` and contains every failure at the driver boundary, so a plugin failure ends the turn but not the loop. — [agent.ts:252-265](packages/core/agent-loop/src/agent.ts)
- The inbox is a projection folded from durable `agent/inbox/spliced` events, so pending input survives a restart. `claim(target)` always takes all pending next-step input. At a turn boundary it also takes one queued next-turn prompt. — [inbox.ts:20-60](packages/core/agent-loop/src/inbox.ts); [inbox.ts:109-114](packages/core/agent-loop/src/inbox.ts)

**Turn level: `turn()`**
- `turn()` appends `turn/start`, then loops over steps. Each iteration calls `preStep()`. A `reject` decision ends the turn as `blocked`. An empty first batch ends it as `completed` without spending a model call. Otherwise it appends `step/start`, runs `step()` and always appends `step/end` in a `finally` block. — [agent.ts:298-359](packages/core/agent-loop/src/agent.ts)
- After a step, if the step ended the turn and the `next-step` inbox is empty, the loop runs the serial `agent/turn-stopping` checkpoint. If input is still pending after that, it continues with `target = 'next-step'`. Steering that arrives mid-turn becomes another step in the same turn. — [agent.ts:360-366](packages/core/agent-loop/src/agent.ts)
- A `max-tokens` outcome is sticky: a later step that completes normally cannot downgrade it. — [agent.ts:338-343](packages/core/agent-loop/src/agent.ts)
- On failure, the turn ends as `{kind:'aborted', reason}` if the signal was aborted. Otherwise it ends as `{kind:'error', error: LlmError.failure | {code:'UNKNOWN'}}`. `turn/end` is always appended. If anything is still pending afterwards, the driver loops into a new turn with a fresh `AbortController`. — [agent.ts:368-397](packages/core/agent-loop/src/agent.ts)
- When a step fails, `ToolCallRecovery` writes conservative `tool/result` events for unanswered calls, so the history stays paired. — [agent.ts:333-355](packages/core/agent-loop/src/agent.ts)
  - A recorded call with no result gets `TOOL_OUTCOME_UNKNOWN`. A call that was never recorded gets `TOOL_NOT_STARTED`. — [packages/core/session/src/repair.ts:15-18](packages/core/session/src/repair.ts); [README.md "Failure and cancellation"](packages/core/agent-loop/README.md)

**Pre-step: `preStep()`**
- `preStep()` claims inbox messages, then assembles the system prompt and tools via `ctx.systemPrompt.assemble(...)`. It then runs the `agent/pre-step` waterfall. The default terminal `next()` appends a runtime-context snapshot message. — [agent.ts:267-288](packages/core/agent-loop/src/agent.ts)
- Listeners on this waterfall include compaction-basic, plan-mode, goal-round-driver, repeat-tool-reminder, time-context, tmux-context, agent-instructions, tool-skill and the Claude Code/Codex hook adapters. — [docs/event-producer-consumer.md](docs/event-producer-consumer.md) (row `agent/pre-step`)

**Step level: `step()`, one or more model attempts**
- 1. `prepareRequest()`. The seed config is built from the logged `request/header`, with adapter-default fields removed so the route re-resolves them, or from `AgentOptions` on first use. Next, the `agent/request` waterfall may swap the provider, model, effort or sampling. Finally `ctx.llm.prepareCall(config, signal)` binds one adapter registration. — [agent.ts:564-613](packages/core/agent-loop/src/agent.ts); [agent.ts:63-70](packages/core/agent-loop/src/agent.ts)
- 2. Admission. The loop reconciles the rendered system prompt as `system/message` events, using the route's `systemPromptUpdate` capability. It appends the accepted `user/message`s on the first attempt only, then the runtime-context snapshot. — [agent.ts:410-441](packages/core/agent-loop/src/agent.ts)
- 3. `buildRequest()`. The loop logs `request/header` when the config or tools changed or a new series starts. When tools were added or removed, it appends a `developer/message` containing `tool-addition` / `tool-removal` blocks. It logs `request/context` when the route metadata changed. It then derives the request as `{...header.config, messages: session.deriveMessages(), toolHistory, tools: header.tools, sessionId, signal}`, deep-frozen. The request has no `system` field: the prompt travels as surface node 0 in history. — [agent.ts:616-704](packages/core/agent-loop/src/agent.ts); [docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) ("On the wire, a loop-built request is the derived history alone…")
- 4. Streaming. `preparedCall.stream(request)` is consumed with `for await`. Each chunk passes through `AssistantStreamAttempt.push()`, which feeds three things at once:
  - a compact timed accumulator (for durability)
  - a `BlockAssembler` (for the final message)
  - a live `agent/assistant-stream` frame (for UIs)

  `signal.throwIfAborted()` is checked on every chunk. — [agent.ts:443-461](packages/core/agent-loop/src/agent.ts); [assistant-stream.ts:59-71](packages/core/agent-loop/src/assistant-stream.ts)
- 5a. An error or aborted finish is settled as `assistant/attempt`. The loop then runs the `agent/request-error` waterfall. If a listener returns `{kind:'retry'}`, the loop `continue`s, which re-prepares the call but does not re-run pre-step or re-admit users. Otherwise it throws `LlmError`. — [agent.ts:504-527](packages/core/agent-loop/src/agent.ts)
- 5b. On success, the loop appends `assistant/message` with usage and the compact stream. If the finish was `max-tokens`, it returns immediately and no tools run. Otherwise it filters `tool-call` blocks. With none, the step returns `completed`, which is the natural stop. Otherwise it calls `executeToolCalls(...)` and returns `completed` only if some tool result set `concludesTurn`, else `null` (continue). — [agent.ts:529-555](packages/core/agent-loop/src/agent.ts)
- 6. Cancellation mid-stream. If the signal aborted after the stream started, the visible text and reasoning prefix (`interruptedBlocks()`) is committed as `assistant/message` with `interrupted: true`, "so the next request contains what the user saw". With no visible content, it is committed as `assistant/attempt`. — [agent.ts:462-503](packages/core/agent-loop/src/agent.ts); [packages/llm/llm/src/assembler.ts:169-179](packages/llm/llm/src/assembler.ts)

**Stop condition**
- `agent-loop` has no maximum step count. A grep for `maxSteps` / `max-steps` across `packages` returned nothing. `AgentLoop.Config` has only `agents` and `maxParallelToolCalls` (default 10). — [index.ts:303-357](packages/core/agent-loop/src/index.ts); [constants.ts:6](packages/core/agent-loop/src/constants.ts)
- The loop terminates on any of:
  - an assistant message with no tool calls
  - `max-tokens`
  - a tool calling `concludeTurn()`
  - a pre-step `reject`
  - an abort
  - an unrecovered error
- Guards against runaway loops are external plugins (the repeat-tool reminder, goal round limits).

**Official sequence diagram**
- The official sequence diagram of exactly this flow is in [docs/agent-lifecycle.md:9-81](docs/agent-lifecycle.md).

### Inferences
- This is a "ReAct loop on an event log" rather than a "ReAct loop over a messages array". Because the request is always rebuilt from `session.deriveMessages()`, everything else (compaction, resume, fork, replay, subagent seeding) is a log transformation that the loop does not need to know about. That is the main thing to learn.
- Retries live inside `step()`, while pre-step/admission happens once per step. This deliberately splits "what the model should see" (decided once) from "getting a successful response" (repeatable). This is why compaction-on-overflow can be a request-error listener that edits the surface and then asks for a retry.
- The lack of a hard step limit is a deliberate product choice: the loop core stays policy-free. Learners should note where runaway protection actually lives (Q3/Q4).
- **Exercises:**
  - (a) Read agent.ts top-down in one sitting and draw the `turn()`→`preStep()`→`step()`→`prepareRequest()`→`buildRequest()`→`executeToolCalls()` call graph with line numbers.
  - (b) Open `snapshots/sdk/max-tokens-continue/session.v4.jsonl` and `snapshots/sdk/multi-turn/` and annotate each JSONL event (`agent/inbox/spliced`, `turn/start`, `step/start`, `system/message`, `user/message`, `request/header`, `assistant/message`, `tool/call`, `tool/result`, `step/end`, `turn/end`) with the agent.ts line that wrote it.
  - (c) Run `packages/core/agent-loop/tests/loop.spec.ts`, `cancel.spec.ts` and `tool-calls.spec.ts`. Change one assertion to see the failure shape.
  - (d) Experiment: write a 10-line plugin that listens to `agent/pre-step` and returns `{kind:'reject'}` on the 3rd step, then observe `turn/end {reason:{kind:'blocked'}}`.

### Gaps
- I did not read `index.ts:447-929` (configured-agent restore, create/resume transactions) in detail. It concerns lifecycle, not the per-turn flow.
- `Session.deriveMessages()` / surface-fold internals (packages/core/session) were only skimmed through docs, since they belong to the persistence researcher.

---

## Q2. How is the LLM provider layer abstracted, and how are DeepSeek-specific features handled?

### Takeaway
`packages/llm/llm` defines a provider-neutral vocabulary (`Message`, `ContentBlock`, a closed `StreamChunk` union, `TokenUsage`, `LlmFailure`) and an `LlmAdapter` contract with only one required method, `stream()`. `LlmRuntime` routes by provider id and wraps every call in an `llm/stream` waterfall. It turns every adapter throw into an in-band `finish{kind:'error'|'aborted'}` chunk.

The first-party DeepSeek adapter is a direct `fetch` client of an Anthropic-compatible `/v1/messages` SSE API: thinking blocks with signatures, `cache_read_input_tokens`, and tool-change betas. It is not an OpenAI chat-completions client. Retries are a separate plugin that hooks `agent/request-error`, and each retry is durably logged.

### Cited Findings
**Contract (`packages/llm/llm`)**
- `StreamChunk` is a closed union: `block-start`, `text-delta`, `reasoning-delta`, `tool-call-delta`, `block-end` (carrying the assembled block), `usage`, `finish{reason, replayState?}`. — [docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) (§StreamChunk); [packages/llm/llm/src/types.ts](packages/llm/llm/src/types.ts)
- Adapter invariants:
  - usage comes before finish, and nothing comes after finish
  - tool arguments stay raw JSON strings
  - one adapter call is one provider attempt, and library retries are disabled
  - stalls are bounded by `streamIdleTimeoutMs` (default 5 min)
  - context overflow always maps to `CONTEXT_WINDOW_EXCEEDED`
  - an empty completion becomes a retryable `EMPTY_RESPONSE` error
  - every request carries an attribution `User-Agent`

  — [docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) (§"The adapter contract")
- `TokenUsage` counts are disjoint: `inputTokens` is uncached input only, and `cacheReadTokens` / `cacheWriteTokens` are separate. `reasoningTokens` is informational and already included in `outputTokens`. — [docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) (§TokenUsage); [packages/llm/llm/src/types.ts:173](packages/llm/llm/src/types.ts)

**`LlmRuntime`**
- `LlmRuntime.prepareCall(config, signal, configure?)` binds one adapter registration. It resolves exact model info (context window, default max tokens, reasoning efforts, `systemPromptUpdate`, `toolUpdate`, modalities) and validates `reasoningEffort` with no clamping, throwing `UNSUPPORTED_REASONING_EFFORT`. It materializes defaults, records `adapterDefaults`, and returns a one-shot `stream()`. That `stream()` throws `INVALID_PREPARED_CALL` on reuse or if the config drifted. — [packages/llm/llm/src/index.ts:871-995](packages/llm/llm/src/index.ts)
- `adapterStream()` projects the request before dispatch:
  - files become text handles
  - images become text for text-only models
  - tool-update projection follows the model's `toolUpdate` mode
  - `replayState` is stripped from history produced by a different adapter instance (`forAdapter`)

  Any throw from selection, dispatch or iteration becomes a terminal `finish` chunk via `adapterFailureChunk`. — [packages/llm/llm/src/index.ts:1000-1014](packages/llm/llm/src/index.ts); [packages/llm/llm/src/index.ts:1036-1130](packages/llm/llm/src/index.ts); [packages/llm/llm/src/index.ts:1161-1170](packages/llm/llm/src/index.ts)
- `stream()` = `ctx.waterfall(this, 'llm/stream', options, () => this.adapterStream(...))`, so middleware (llm-replay, session-title, checkpoint policy) can wrap or short-circuit any call. — [packages/llm/llm/src/index.ts:1143-1158](packages/llm/llm/src/index.ts); [docs/event-producer-consumer.md](docs/event-producer-consumer.md) (row `llm/stream`)

**Supported providers**
- `llm-deepseek` is the core adapter, with credential-flavored wrappers `llm-deepseek-api-key` and `llm-deepseek-account`. `llm-pi-ai` is a library-backed adapter with a large catalog (`catalog.ts`, 986 lines) and `openai-completions` handling, including a flag for an empty `reasoning_content` on replay. — [packages/llm/](packages/llm) directory listing; [packages/llm/llm-pi-ai/src/catalog.ts:414](packages/llm/llm-pi-ai/src/catalog.ts)
- The default DeepSeek catalog has two models:
  - `deepseek-flash` ("DeepSeek-V4.1-Flash"): text and image input, `systemPromptUpdate: 'in-history'`, `toolUpdate: 'addition-only'`
  - `deepseek-v4-pro`

  Defaults: 1,000,000 context window, 256,000 max output tokens, 300,000 ms stream idle timeout. — [packages/llm/llm-deepseek/src/models.ts:6-21](packages/llm/llm-deepseek/src/models.ts); [packages/llm/llm-deepseek/src/defaults.ts:25-29](packages/llm/llm-deepseek/src/defaults.ts)

**DeepSeek wire protocol**
- The adapter POSTs to `${baseURL}/v1/messages` with `anthropic-version: 2023-06-01`. Optional `anthropic-beta` values are `files-api-2025-04-14` and `mid-conversation-tool-changes-2026-07-01`. It also sends `x-deepseek-harness-user-id`, `x-deepseek-harness-session-id` and `x-deepseek-harness-compact: 1` for compaction calls. — [packages/llm/llm-deepseek/src/adapter.ts:118-136](packages/llm/llm-deepseek/src/adapter.ts); [packages/llm/llm-deepseek/src/messages-api.ts:3-17](packages/llm/llm-deepseek/src/messages-api.ts)

**Thinking / reasoning mode**
- Request side: `reasoningEffort ∈ {off, low, high, max}` maps to `thinking: {type: enabled|disabled}` plus `output_config: {effort}`. The default is `high`, or `off` if the deployment disables thinking. — [packages/llm/llm-deepseek/src/serialize.ts:146-155](packages/llm/llm-deepseek/src/serialize.ts); [packages/llm/llm-deepseek/src/model-info.ts:10-31](packages/llm/llm-deepseek/src/model-info.ts); [packages/llm/llm-deepseek/src/model-info.ts:80-98](packages/llm/llm-deepseek/src/model-info.ts)
- Response side: `thinking` content blocks become harness `reasoning` blocks (`thinking_delta` → `reasoning-delta`). `signature_delta` is accumulated into a per-block replay entry rather than shown. — [packages/llm/llm-deepseek/src/translate.ts:45-88](packages/llm/llm-deepseek/src/translate.ts)
- The signature replay envelope is `{response:{kind:'deepseek-messages',version:1,model}, blocks:[{type, signature?}]}`. On replay, signatures are sent back only when the target model equals the source model. A mismatch degrades to signature-less `thinking` blocks with a diagnostic, not an error. — [packages/llm/llm-deepseek/src/replay.ts:29-63](packages/llm/llm-deepseek/src/replay.ts); [packages/llm/llm-deepseek/src/serialize.ts:26-39](packages/llm/llm-deepseek/src/serialize.ts)
- The terms `reasoning_content` and `prompt_cache_hit_tokens` do not appear in the DeepSeek adapter source. They appear only in pi-ai's OpenAI-compatible path and in a doc comment. — grep over `packages/llm` (see [packages/llm/llm/src/types.ts:173](packages/llm/llm/src/types.ts), [packages/llm/llm-pi-ai/src/catalog.ts:414](packages/llm/llm-pi-ai/src/catalog.ts))

**Prompt cache accounting**
- `updateUsage` reads `input_tokens`, `output_tokens`, `cache_read_input_tokens` and `cache_creation_input_tokens` from `message_start` and `message_delta`. It sets `totalTokens` = sum of all four, and emits `usage` before `finish`. — [packages/llm/llm-deepseek/src/translate.ts:34-43](packages/llm/llm-deepseek/src/translate.ts); [packages/llm/llm-deepseek/src/translate.ts:143-161](packages/llm/llm-deepseek/src/translate.ts)
- There is no explicit `cache_control` in the serialized body. — [packages/llm/llm-deepseek/src/serialize.ts:151-167](packages/llm/llm-deepseek/src/serialize.ts)
- The doc comment on `TokenUsage` says DeepSeek folds cache hits into `prompt_tokens`, which must be subtracted. — [packages/llm/llm/src/types.ts:173](packages/llm/llm/src/types.ts). This is contradicted by the actual DeepSeek adapter, which uses Anthropic-style disjoint `input_tokens` / `cache_read_input_tokens`. — [packages/llm/llm-deepseek/src/translate.ts:36](packages/llm/llm-deepseek/src/translate.ts)

**Cache-prefix preservation in the loop**
- Instead of cache markers, the loop keeps history append-only within a "request series":
  - a system-prompt change on an `in-history` route is appended as a later `system` message after the cached history
  - tool changes become `tool_addition` / `tool_removal` blocks rather than a rewritten tool list
  - a new series (with prompt consolidation at the head) starts only on surface replacement (compaction or image offload), or on a tool change for a route without `toolUpdate`

  — [agent.ts:410-424](packages/core/agent-loop/src/agent.ts); [agent.ts:643-666](packages/core/agent-loop/src/agent.ts); [packages/llm/llm-deepseek/src/serialize.ts:82-115](packages/llm/llm-deepseek/src/serialize.ts); [packages/core/agent-loop/README.md "Turn and step flow"](packages/core/agent-loop/README.md); [docs/architecture.md:110](docs/architecture.md)

**Wire-level validation before sending**
- Every `tool_use` must be followed immediately by matching `tool_result`s. Duplicate ids, orphan results or unresolved calls throw `INVALID_REQUEST` locally. `tool_result`s are moved to the front of their user turn. — [packages/llm/llm-deepseek/src/serialize.ts:130-145](packages/llm/llm-deepseek/src/serialize.ts)

**Error handling**
- `providerError` maps HTTP status and type to stable codes:

  | Condition | Code |
  |---|---|
  | 401/403 | `AUTH` |
  | quota / 402 | `QUOTA` |
  | 429 / `rate_limit_error` | `RATE_LIMIT` |
  | context-window text | `CONTEXT_WINDOW_EXCEEDED` |
  | 400/413 | `INVALID_REQUEST` |
  | 5xx / overloaded | `SERVER` |

  It also parses `retry-after` (seconds or date) into `providerRetryAfterMs` and picks up `request-id` / `x-request-id` / `x-deepseek-request-id`. — [packages/llm/llm-deepseek/src/transport.ts:39-60](packages/llm/llm-deepseek/src/transport.ts)
- Other error paths:
  - In-band SSE `error` events throw `providerError`. — [packages/llm/llm-deepseek/src/sse.ts:86](packages/llm/llm-deepseek/src/sse.ts)
  - The idle watchdog is pulsed on every SSE event and heartbeat comment, and its expiry maps to `TIMEOUT`. Caller abort maps to `ABORTED`, and other transport failures map to `TRANSPORT`. — [packages/llm/llm-deepseek/src/adapter.ts:51-75](packages/llm/llm-deepseek/src/adapter.ts); [packages/llm/llm-deepseek/src/sse.ts:74-77](packages/llm/llm-deepseek/src/sse.ts)
  - `message_stop` with zero blocks and reason `stop` throws `EMPTY_RESPONSE`. Invalid tool JSON (unless the finish was max-tokens) gives `MALFORMED_RESPONSE`. A missing `message_stop` gives `STREAM_CLOSED`. — [packages/llm/llm-deepseek/src/translate.ts:147-165](packages/llm/llm-deepseek/src/translate.ts)

**Retries (`dsh-llm-retry`)**
- The plugin is a listener on `agent/request-error`. Policy is per provider route: `normal` (default 5 retries, 500 ms initial, 10 s max, 10% jitter, retryable codes `EMPTY_RESPONSE`, `RATE_LIMIT`, `SERVER`, `TIMEOUT`, `TRANSPORT`) or `always` (unbounded). — [packages/llm/llm-retry/src/index.ts:194-243](packages/llm/llm-retry/src/index.ts); [packages/llm/llm/src/retry-policy.ts:14-24](packages/llm/llm/src/retry-policy.ts)
- A provider `retry-after` is honored if it is no greater than `maxDelayMs`. Otherwise the normal policy gives up. — [packages/llm/llm-retry/src/index.ts:215-238](packages/llm/llm-retry/src/index.ts)
- Each retry appends `llm/retry` before the cancellable wait and `llm/retry-started` after it. The retry counter is a session projection that resets on `step/start` / `turn/end`, so retries are durable and resume-safe. — [packages/llm/llm-retry/src/index.ts:108-121](packages/llm/llm-retry/src/index.ts); [packages/llm/llm-retry/src/index.ts:149-192](packages/llm/llm-retry/src/index.ts)
- Other request-error listeners: `compaction-basic` (context overflow) and `compaction-image-offload` (`IMAGE_OFFLOAD_REQUIRED`). — [docs/event-producer-consumer.md](docs/event-producer-consumer.md) (row `agent/request-error`); [docs/agent-lifecycle.md:85](docs/agent-lifecycle.md)

**DeepSeek-only request extensions**
- `ctx.deepseekLlmApiExtensions` lets plugins add top-level body fields. The shipped ones are `dsh_session_log` (an incremental canonical-log suffix) and `dsh_plugin_packages`. They commit via `accept()` only after a 2xx response. — [docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) (§Official DeepSeek request extensions); [packages/llm/llm-deepseek/src/adapter.ts:108-149](packages/llm/llm-deepseek/src/adapter.ts)

### Inferences
- The essence of the provider layer is normalizing everything to one closed chunk protocol plus one failure type. Downstream code (loop, UI, token meter, retry) never sees provider text. Errors become data (`finish{error}`) instead of exceptions, which is what lets the loop treat "retry" as a policy plugin.
- "DeepSeek-specific" here mostly means Anthropic-Messages-shaped DeepSeek: thinking signatures, disjoint cache counts, and mid-conversation tool-change betas. A learner coming from OpenAI-style `reasoning_content` should calibrate expectations. The `prompt_tokens` doc comment appears stale.
- Prompt caching is achieved structurally by never rewriting the prefix (in-history system updates, tool add/remove blocks, request "series"). It is not achieved through markers. This is a central DeepSeek-oriented design choice.
- **Exercises:**
  - (a) Feed a hand-written SSE transcript through `translate()` in a vitest (model on [packages/llm/llm-deepseek/tests/adapter.spec.ts](packages/llm/llm-deepseek/tests/adapter.spec.ts)) and assert the chunk sequence, including `signature_delta` being swallowed.
  - (b) Call `serialize()` with a history whose last assistant message has an unpaired tool call, and observe `INVALID_REQUEST`.
  - (c) Run `packages/llm/llm-retry/tests/retry.spec.ts` and change `retryableCodes` to see the `next()` fallthrough.
  - (d) Using `packages/test-support/llm-mock-server`, return HTTP 429 with `retry-after: 2` and trace the `llm/retry` / `llm/retry-started` events in the session log.
  - (e) Compare the `request/header` events across a multi-turn snapshot to see when `startsSeries` appears.

### Gaps
- I did not read `llm-pi-ai/src/adapter.ts`, `stream.ts` or `catalog.ts` in detail. I cannot list the exact provider set pi-ai supports or its `reasoning_content` mapping.
- I did not trace the image/Files API path (`images.ts`, `file-store.ts`, `request-files.ts`).
- Whether the DeepSeek server-side prompt cache is purely automatic prefix caching cannot be confirmed from client code. The client sends no cache markers.

---

## Q3. How are tools defined, registered, described to the model and dispatched? Parallelism, cancellation and interruption?

### Takeaway
A tool is a `ToolDefinition` with:
- a JSON-schema DSL for parameters
- a mandatory typed `output` (schema plus `render`)
- `execute(args, exec)`
- an optional `isConcurrencySafe`
- optional `timeoutMs`
- optional UI presenters

Each call runs through a fixed pipeline: ordered `tools/pre-execute` waterfall (hooks, approval) → monotonic guards (deny-only) → `tools/execute` around-waterfall (timeouts) → body → `tools/post-execute` → `finalizeContent` → `tools/result`.

The loop schedules a step's calls with exclusive barriers and a bounded rolling parallel pool (default 10). Results are committed strictly in model order. Cancellation drains started calls and writes synthetic results for unstarted ones. Tools can be presented to the model natively, or collapsed into a single `run_code` tool (PTC, programmatic tool calling).

### Cited Findings
**Definition and presentation to the model**
- `ToolDefinition` fields: `output`, `execute(args, exec)`, `projectContent?`, `finalizeContent?`, `timeoutMs?` ("NEVER sent to the model — `schemas()` whitelists only name/description/parameters"), `isConcurrencySafe?(args)` ("Only `true` opts in"), `presentCall?` and `presentResult?` (pure, replay-safe UI presenters). — [packages/core/tools/src/index.ts:224-299](packages/core/tools/src/index.ts)
- The system-prompt service collects tool schemas from providers and orders them, lexicographically by default or by configured `toolOrder` with a `<unlisted-tools>` rest marker. They travel as `header.tools` in the logged `request/header`. — [packages/core/system-prompt/src/index.ts:192-231](packages/core/system-prompt/src/index.ts); [packages/core/system-prompt/src/index.ts:653](packages/core/system-prompt/src/index.ts); [agent.ts:626-630](packages/core/agent-loop/src/agent.ts)
- The DeepSeek wire shape is `{name, description, input_schema, defer_loading?}`. — [packages/llm/llm-deepseek/src/serialize.ts:159-165](packages/llm/llm-deepseek/src/serialize.ts)
- Presentation modes: `ToolPresentationMode = 'native' | 'ptc'`. In `ptc` mode, model-direct calls to anything except `run_code` are denied ("collapse"). Programs inside `run_code` call registry tools as nested executions, each logged as `tool/ptc-dispatch`, and only the outer result enters model history. — [packages/core/tools/src/index.ts:672](packages/core/tools/src/index.ts); [packages/core/tools/src/index.ts:1345-1359](packages/core/tools/src/index.ts); [packages/core/tools/src/ptc.ts:1-7](packages/core/tools/src/ptc.ts); [docs/tool-execution-pipeline.md](docs/tool-execution-pipeline.md)

**Dispatch pipeline**
- `prepareExecution`:
  1. Pre-cancelled → `final-result` with an aborted-before-dispatch result.
  2. `tools/pre-execute` waterfall (default `allow`).
  3. `ask` is resolved through `ctx.approval`.
  4. `cancel` → aborted result.
  5. `allow` → `guardReason()` (any guard can deny, none can force-allow).
  6. A denial becomes an `isError` result: `Error: <reason>`.
  7. Otherwise `dispatch`.

  Exceptions anywhere become `toolErrorResult`. — [packages/core/tools/src/index.ts:1499-1545](packages/core/tools/src/index.ts); [packages/core/tools/src/index.ts:1133-1160](packages/core/tools/src/index.ts)
- `dispatchToolBody` fuses the caller signal with any wrapper-replaced signal. It never abandons a started body: the body must reach quiescence, after which the result is marked `ABORTED`. — [packages/core/tools/src/index.ts:1565-1600](packages/core/tools/src/index.ts)
- The body's return value is validated against `output.schema`, rendered to `ContentBlock[]`, and optionally given presentation `meta` and `concludesTurn`. — [packages/core/tools/src/index.ts:1840-1868](packages/core/tools/src/index.ts)
- `ToolRunContext` adds two methods:
  - `deferContext(userMessage)`: extra context injected as `user/message` after the tool results
  - `concludeTurn()`: ends the agent turn after this batch

  — [packages/core/tools/src/index.ts:410-436](packages/core/tools/src/index.ts)
- Timeouts come from a separate plugin that wraps `tools/execute` and uses `timeoutMs` as a cooperative deadline. — [packages/guard/timeout-policy/src/index.ts:56-74](packages/guard/timeout-policy/src/index.ts)

**Scheduling in the loop**
- `executeToolCalls` parses arguments. Invalid JSON is kept as a raw string, and empty input becomes `{}`. For each position it classifies with `ctx.tools.executionMode(exec)`: a parallel call takes the rest of the list as a candidate pool, while an exclusive call runs alone as a barrier. — [tool-calls.ts:60-111](packages/core/agent-loop/src/tool-calls.ts); [packages/core/tools/src/index.ts:1309-1318](packages/core/tools/src/index.ts)
- `runGroup` details:
  - `tool/call` is appended at the moment of start.
  - `prepare` (pre-execute plus guards) runs in order. Only `dispatch` overlaps.
  - In-flight calls are capped at `maxParallelToolCalls`.
  - Later calls are reclassified before start, so a registry change can create a new barrier.
  - `commitReady()` advances only across contiguous finished slots, appending `tool/result` with `sourceEventSeqs: [callSeq]` in model order.
  - `additionalContexts` go to the next-step inbox.

  — [tool-calls.ts:122-247](packages/core/agent-loop/src/tool-calls.ts); [tool-calls.ts:262-290](packages/core/agent-loop/src/tool-calls.ts)
- Abort and failure handling:
  - On abort, the loop stops starting calls, drains in-flight calls and commits them. Each unstarted call gets a synthetic `tool/call` plus `tool/result` pair "Error: tool call aborted before dispatch" (`TOOL_ABORTED_BEFORE_DISPATCH`). — [tool-calls.ts:238-260](packages/core/agent-loop/src/tool-calls.ts)
  - A scheduler failure waits for `Promise.allSettled(inFlight)` and then rethrows. The step-level `ToolCallRecovery` fills in the missing results. — [tool-calls.ts:232-236](packages/core/agent-loop/src/tool-calls.ts); [agent.ts:344-355](packages/core/agent-loop/src/agent.ts)
- The design rationale for parallelism is in an internal Agent Note referenced from the JSDoc (`.agents/notes/implemented/feature/2026-07-10-parallel-tool-call-execution.md`). The subagent tool opts into parallelism with `isConcurrencySafe: () => true`. — [packages/core/tools/src/index.ts:270-284](packages/core/tools/src/index.ts); [packages/subagent/tool-subagent/src/index.ts:279](packages/subagent/tool-subagent/src/index.ts)

**Interruption and steering**
- `cancel(cause, {keepInbox?})` clears the inbox unless `keepInbox` is set, then aborts the phase controller. Cause kinds are `user`, `parent`, `disposed` and `hook`. — [agent.ts:175-181](packages/core/agent-loop/src/agent.ts); [agent.ts:80-95](packages/core/agent-loop/src/agent.ts)
- Steering mid-turn via `steer()` lands in `next-step` and is claimed at the next step boundary, so it never interrupts an in-flight model call. — [agent.ts:167-169](packages/core/agent-loop/src/agent.ts); [agent.ts:361-366](packages/core/agent-loop/src/agent.ts)

**Advisory guard example**
- `repeat-tool-reminder` (default thresholds `[3,5,8]`) counts consecutive identical calls. It adds reminder context via post-execute and pre-step, without vetoing anything. — [packages/guard/repeat-tool-reminder/src/index.ts:1-7](packages/guard/repeat-tool-reminder/src/index.ts); [packages/guard/repeat-tool-reminder/src/index.ts:37](packages/guard/repeat-tool-reminder/src/index.ts); [packages/guard/repeat-tool-reminder/src/index.ts:53](packages/guard/repeat-tool-reminder/src/index.ts)

### Inferences
- The key invariant is model-order commit with overlapping dispatch. The log is always replayable as `call → result` pairs in the exact order the model emitted them, whatever the timing. That matters both for provider validation (serialize.ts rejects unpaired calls) and for deterministic replay and snapshots.
- The concurrency classification fails closed (anything except an exact `true` is exclusive). Policy layering is also asymmetric: waterfalls can transform, while guards can only deny. Both choices are security postures worth copying.
- Cancellation never hard-kills a tool body. It relies on cooperative signals plus "quiescence before result". That costs latency but keeps the side effects visible in the log truthful.
- **Exercises:**
  - (a) Read [docs/tool-execution-pipeline.md](docs/tool-execution-pipeline.md) next to `prepareExecution` / `dispatchScheduledExecution` and map each Mermaid node to a line.
  - (b) In `packages/core/agent-loop/tests/tool-calls.spec.ts`, script a model response with 3 calls `[parallel, exclusive, parallel]`, add delays, and assert commit order.
  - (c) Define a toy tool with `isConcurrencySafe: () => true`, set `maxParallelToolCalls: 2`, emit 5 calls, and log start and finish times.
  - (d) Cancel during the 3rd call and inspect the synthetic `TOOL_ABORTED_BEFORE_DISPATCH` results.
  - (e) Look at `snapshots/sdk/ptc-turn/` to see what PTC mode looks like in the log.

### Gaps
- I did not read `ptc.ts` beyond its header or the `defineTool` / schema DSL (`schema.ts`, `json-schema.ts`).
- I did not inspect approval (`ctx.approval`) or sandbox integration. The sandbox researcher covers those.

---

## Q4. How are sub-agents, planning, goals and continuation handled?

### Takeaway
None of these live inside the loop. Each is an optional plugin that drives the public `Agent` API (`followup` / `steer` / `inject`) or hooks the four loop extension points:
- Plan mode is soft guidance: a prompt section plus an `exit_plan_mode` tool, with logged state.
- Goals continue autonomously by queuing a new `followup` "goal round" each time the agent goes idle, up to `maxGoalRounds`.
- Subagents are child `Agent`s created through `ctx.agents`. A fork child is seeded with the parent's completed-turn log prefix. Results return to the parent as an injected, steered or follow-up user message.
- `benchmarks/agent-continuation` measures the performance of long continuations. It is not a feature.

### Cited Findings
**Plan mode**
- Plan mode is "soft guidance". `plan/mode {active}` is a log-only event. While active, the `plan:policy` section is rendered at order 50. `exit_plan_mode` stays registered at all times, "so entering or leaving plan mode changes only the prompt section, never the request tool catalog". Mode changes are appended only at the next accepted in-turn `agent/pre-step`. — [docs/subsystems/plan.md](docs/subsystems/plan.md) (§§ Logged state, Pending selections, exit tool); [packages/plan/plan-mode/src/index.ts](packages/plan/plan-mode/src/index.ts)
- A dismissed plan review returns `{approved:false}` and concludes the turn (the `concludeTurn` path). — [docs/subsystems/plan.md](docs/subsystems/plan.md)

**Goals**
- The goal round driver runs on `agent/status` idle. If the goal is active and armed and `roundsStarted < maxGoalRounds`, it renders a `<goal_round>` prompt and calls `agent.followup(message)` with `source {kind:'goal', goalId, revision, round}`. At the limit it calls `ctx.goals.block(..., {code:'round-limit'})`. — [packages/goal/goal-round-driver/src/index.ts:164-192](packages/goal/goal-round-driver/src/index.ts); [packages/goal/goal-round-driver/src/index.ts:258-285](packages/goal/goal-round-driver/src/index.ts)
- Its `agent/pre-step` listener validates that the claimed goal message matches the live reservation and returns `{kind:'reject'}` for stale rounds. — [packages/goal/goal-round-driver/src/index.ts:364-400](packages/goal/goal-round-driver/src/index.ts)
- The round prompt text tells the model to "Treat the current workspace, tool results, and durable session state as authoritative… gather evidence… mark it complete". — [packages/goal/goal-round-driver/src/prompt.ts:11-26](packages/goal/goal-round-driver/src/prompt.ts)

**Subagents**
- The `tool-subagent` tool description says: "starts an independently managed subagent and immediately returns its id. The runtime notifies you when it finishes." It calls `ctx.subagents.startActivation({..., delivery:'parent'})` and returns `{kind:'activation', subagentId}`. The call is asynchronous and non-blocking. — [packages/subagent/tool-subagent/src/index.ts:223-229](packages/subagent/tool-subagent/src/index.ts); [packages/subagent/tool-subagent/src/index.ts:334-340](packages/subagent/tool-subagent/src/index.ts)
- The fork backend seeds the child with `events.slice(0, lastTurnEnd.seq+1)`, the balanced completed-turn prefix captured once at creation ("the current tool-call turn is unbalanced and cannot be replayed"). — [packages/subagent/subagent-fork-in-process/src/index.ts:1-8](packages/subagent/subagent-fork-in-process/src/index.ts); [packages/subagent/subagent-fork-in-process/src/index.ts:46-80](packages/subagent/subagent-fork-in-process/src/index.ts)
- Settlement delivery to the parent:
  - `parent.inject(message)` while the parent is closing
  - otherwise `sendWaking(parent, msg, parent idle ? 'queue' : 'steer')`, which becomes `followup` or `steer`

  — [packages/subagent/subagent/src/manager.ts:1182-1195](packages/subagent/subagent/src/manager.ts); [packages/subagent/subagent/src/manager.ts:680-691](packages/subagent/subagent/src/manager.ts)
- Activation capabilities are `agentOptions`, `outputSchema`, `depthLimit`, `toolFilter` and `persona`. Delivery is either `parent` (notifies the model) or `caller` (only returns the result, used by workflows and code mode). Other backends include ACP, claude-code, codex and dsh-sdk. — [docs/subsystems/subagent.md:7-60](docs/subsystems/subagent.md); [packages/subagent/](packages/subagent) listing

**Continuation benchmark**
- `benchmarks/agent-continuation` measures "long-history request processing, cold tool-heavy continuation, and repeated discovery of inactive fork children". Its SDK variant drives 100 turns and 800 real file reads with no network. Median budgets: 900 ms CI (1,125 ms with headroom), and 297 ms for request history. — [benchmarks/agent-continuation/README.md](benchmarks/agent-continuation/README.md)

**Turn-end checkpoint**
- `agent/turn-stopping` is a serial checkpoint whose listeners are hooks-claude-code, hooks-codex and workspace-changes. This is where a "Stop hook" can inject more work: if the next-step inbox is non-empty afterwards, the turn continues. — [docs/event-producer-consumer.md](docs/event-producer-consumer.md) (row `agent/turn-stopping`); [agent.ts:361-365](packages/core/agent-loop/src/agent.ts)

### Inferences
- The loop is unusually minimal because autonomy features are composed rather than built in. Goals are "an outer loop over turns" (`followup` on idle). Subagent results and Stop-hooks are "messages dropped into the inbox". Plan mode is "a prompt section toggled at pre-step". Learning the four extension points plus the three inbox verbs explains all of them.
- Holding the tool catalog stable (plan-mode exit tool always registered, tool add/remove blocks) is consistent with the prompt-cache preservation strategy from Q2.
- **Exercises:**
  - (a) Trace `/goal` end to end: command-goal → tool-goal → goal-round-driver `followup` → `agent/pre-step` validation. Run `packages/goal/goal-round-driver/tests/goal-round-driver.spec.ts`.
  - (b) Read `packages/subagent/subagent/tests/continuation.spec.ts` (4,103 lines) selectively for parent-delivery cases.
  - (c) Experiment: fork a subagent mid-turn and verify the child's first events end at the parent's last `turn/end`.
  - (d) Run the continuation bench (`pnpm run build:bench`, then the vitest command in its README) and profile `buildRequest` / `deriveMessages`.

### Gaps
- I did not read `packages/goal/goal/src/*` (goal state fold, `maxGoalRounds` defaults), `tool-goal`, `workflow`, or `experimental/agent-team` / `ralph`.
- The plan-mode source was read through its subsystem doc, not line by line.
- The "agent-continuation" benchmark is about performance. I found no separate feature-level "continuation" mechanism beyond the inbox and goal rounds.

---

## Q5. What is the turn/message/event data model, and how does streaming flow to UIs?

### Takeaway
There are two channels:
1. **Durable `session/event`**: the append-only SessionEvent log (`turn/start`, `step/start`, `system/message`, `user/message`, `developer/message`, `request/header`, `request/context`, `assistant/message`, `assistant/attempt`, `tool/call`, `tool/result`, `step/end`, `turn/end`, `llm/retry`, …). It is the replay and source of truth.
2. **Live `agent/*`**: transient coordination and status (`agent/status`, `agent/inbox/*`, `agent/assistant-stream` frames, `agent/error`).

Streaming is shown live as frames, but the durable copy is the compact timed stream embedded in the settling `assistant/message` or `assistant/attempt` event. UIs and SDKs reconstruct the transcript from `session/event`.

### Cited Findings
- "durable replay facts on `session/event` and live control/status on `agent/*`… SDK users that need replayable transcript data should consume `session/event`; `agent/*` is the live coordination API". — [docs/agent-lifecycle.md:7](docs/agent-lifecycle.md); [docs/agent-lifecycle.md:87](docs/agent-lifecycle.md)
- The known session event types are listed in [packages/core/session/src/known-event-types.ts:23-72](packages/core/session/src/known-event-types.ts). Snapshot JSONL shows the real shapes, e.g. `{"type":"step/start","data":{"turn":1,"step":1}}` and `user/message` with `surfaceOp:"append"`. — [snapshots/sdk/max-tokens-continue/session.v4.jsonl](snapshots/sdk/max-tokens-continue/session.v4.jsonl)
- `assistant/message` records every successful provider call, including content-less and `max-tokens` finishes, with the exact compact timed stream. A failed, retried or cancelled attempt without a surface message becomes `assistant/attempt`. "Live `agent/assistant-stream` chunk frames are transient". — [docs/agent-lifecycle.md:83](docs/agent-lifecycle.md)
- `AssistantStreamAttempt` emits frames in this order:
  - `start {attemptId, revision, turn, step}`
  - `chunk {index, time, chunk}` per chunk
  - one terminal `end {outcome: committed{eventType, seq} | abandoned}`, emitted only after the durable append succeeds

  Attempt ids are `${sessionId}:${counter}`. — [packages/core/agent-loop/src/assistant-stream.ts:37-109](packages/core/agent-loop/src/assistant-stream.ts)
- The compact stream format: consecutive deltas for one block are folded into one record with `time0` and exact gaps. `expandAssistantStream()` validates and recreates the exact chunk sequence. — [docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) (§Compact Assistant streams)
- Message-level model: `Message` roles include system, user, developer, assistant and tool. `ContentBlock` types include text, reasoning, tool-call, image, file, tool-addition and tool-removal. Each message carries a typed `source` (`MessageSourceMap`, extended by plugins via declaration merging, e.g. `'runtime-context'`, `'repeat-tool-reminder'`, `'goal'`). — [packages/llm/llm/src/message.ts](packages/llm/llm/src/message.ts); [packages/core/agent-loop/src/runtime-context.ts:12-16](packages/core/agent-loop/src/runtime-context.ts); [packages/guard/repeat-tool-reminder/src/index.ts:14-18](packages/guard/repeat-tool-reminder/src/index.ts)
- Runtime-context snapshots (cwd, sandbox policy, approval mode, …) are appended as a `user/message` only when the text differs from the retained snapshot. This keeps the cached prefix stable and makes the dynamic state model-visible. — [packages/core/agent-loop/src/runtime-context.ts:114-163](packages/core/agent-loop/src/runtime-context.ts); [snapshots/sdk/max-tokens-continue/session.v4.jsonl](snapshots/sdk/max-tokens-continue/session.v4.jsonl)
- Consumers: `agent/assistant-stream` is consumed by `headless` and `session-controller` (web/desktop API). `session/event` is consumed by headless `json-stream.ts`. — [docs/event-producer-consumer.md](docs/event-producer-consumer.md) (row `agent/assistant-stream`); [packages/bundle/headless/src/json-stream.ts:12](packages/bundle/headless/src/json-stream.ts); [packages/bundle/headless/src/json-stream.ts:319](packages/bundle/headless/src/json-stream.ts)
- The hook signatures for the four extension points are in [packages/core/agent/src/runtime-types.ts:320](packages/core/agent/src/runtime-types.ts) (pre-step), [:337](packages/core/agent/src/runtime-types.ts) (request), [:353](packages/core/agent/src/runtime-types.ts) (request-error), [:363](packages/core/agent/src/runtime-types.ts) (assistant-stream) and [:381](packages/core/agent/src/runtime-types.ts) (turn-stopping).

### Inferences
- Several ordering rules make the system crash-consistent:
  - the durable append happens before the live end frame
  - `tool/call` is logged before execution
  - `tool/result` cites its call's seq
  - every `turn/start` has a `turn/end`, even on crash (resume appends `interruptedTurnClosers`; see the README "Persistence integration")
- The stream is stored for replay fidelity, including timing, in a compact form. That gives UIs and telemetry first-token latency without a separate metrics pipeline.
- **Exercises:**
  - (a) Write a tiny SDK listener that prints `agent/assistant-stream` frames and `session/event` types side by side for one turn, and confirm that `end` follows the `assistant/message` append.
  - (b) Pick one `assistant/message` in a snapshot and run `expandAssistantStream()` on its `stream` to recover the deltas.
  - (c) Read [docs/event-producer-consumer.md](docs/event-producer-consumer.md) and list every listener of `agent/pre-step`. Each one is a "feature implemented as a hook".

### Gaps
- I did not read client-side reconstruction (`packages/client/ui-chat/src/client/conversation-nodes/*`) or the session-controller wire protocol.
- I did not inspect `packages/core/session/src/surface.ts` (surface ops, `contentGeneration`) closely. Compaction/persistence is another researcher's area.

---

## Q6. The most important 8–12 files to read, in order

### Takeaway
Read docs first for the mental model, then the ~1,000 lines of loop code, then the LLM seam, then the DeepSeek adapter, then the tool pipeline, then one example plugin per hook point.

### Cited Findings (ordered reading list with why)
1. [docs/agent-lifecycle.md](docs/agent-lifecycle.md): the official turn/step sequence diagram (91 lines). It gives the map of every event the loop writes.
2. [docs/subsystems/core.md:1-60](docs/subsystems/core.md) and [packages/core/agent-loop/README.md:80-130](packages/core/agent-loop/README.md): the "spine" table and the design notes (request series, admission rules, failure/cancellation).
3. [packages/core/agent-loop/src/agent.ts](packages/core/agent-loop/src/agent.ts) (705 lines): the driver. Focus on `turn()` 298-398, `step()` 400-561, `prepareRequest()` 564-613 and `buildRequest()` 616-704.
4. [packages/core/agent-loop/src/tool-calls.ts](packages/core/agent-loop/src/tool-calls.ts) (290 lines): the barrier and rolling pool with model-order commit.
5. [packages/core/agent-loop/src/inbox.ts](packages/core/agent-loop/src/inbox.ts) and [assistant-stream.ts](packages/core/agent-loop/src/assistant-stream.ts): the durable inbox lanes and stream framing.
6. [docs/subsystems/llm-streaming.md](docs/subsystems/llm-streaming.md) (§StreamChunk, adapter contract, TokenUsage, PreparedLlmCall) together with [packages/llm/llm/src/index.ts:933-1158](packages/llm/llm/src/index.ts): `prepareCall`, `adapterStream` and the `llm/stream` waterfall.
7. [packages/llm/llm/src/assembler.ts](packages/llm/llm/src/assembler.ts): `BlockAssembler`, including `interruptedBlocks`.
8. [packages/llm/llm-deepseek/src/adapter.ts](packages/llm/llm-deepseek/src/adapter.ts), [serialize.ts](packages/llm/llm-deepseek/src/serialize.ts), [translate.ts](packages/llm/llm-deepseek/src/translate.ts) and [replay.ts](packages/llm/llm-deepseek/src/replay.ts) (about 560 lines together): the whole DeepSeek wire layer (thinking, signatures, cache usage, tool changes).
9. [docs/tool-execution-pipeline.md](docs/tool-execution-pipeline.md) with [packages/core/tools/src/index.ts:224-299](packages/core/tools/src/index.ts) and [:1499-1660](packages/core/tools/src/index.ts): ToolDefinition and the pre/guard/around/post pipeline.
10. [packages/llm/llm-retry/src/index.ts](packages/llm/llm-retry/src/index.ts): the canonical `agent/request-error` plugin, with durable retry.
11. [packages/goal/goal-round-driver/src/index.ts](packages/goal/goal-round-driver/src/index.ts) and [packages/subagent/subagent-fork-in-process/src/index.ts](packages/subagent/subagent-fork-in-process/src/index.ts): autonomy composed on top of `followup` / pre-step and log seeding.
12. [docs/event-producer-consumer.md](docs/event-producer-consumer.md): the index of who hooks what. Use it as a lookup table while reading.

### Inferences
**Design-essence checklist for a study plan.** Each item ties back to the findings above.
1. **The event log is the source of truth.** Requests are derived and frozen, never mutated (Q1, Q5).
2. **A tiny, policy-free loop with four extension points** (`pre-step`, `request`, `request-error`, `turn-stopping`) and three inbox verbs. Every feature is a plugin (Q1, Q4).
3. **Errors as data.** One closed `StreamChunk` union and one `LlmFailure`. Retry and compaction are recovery policies (Q2).
4. **Prompt-cache-friendly, append-only history.** In-history system updates, tool add/remove blocks, request "series" and runtime-context diffs (Q2, Q5).
5. **Model-order commit with overlapping dispatch, plus a fail-closed concurrency classification** (Q3).
6. **Honest cancellation.** Interrupted prefixes are kept, unstarted calls get synthetic results, and started bodies are drained (Q1, Q3).
7. **Prepared-call binding.** One adapter registration spans config resolution, header logging and dispatch, which makes it safe under hot reload (Q2).

**Suggested 2-week sequence**
- Days 1-2: items 1-2 plus snapshot annotation.
- Days 3-4: item 3 plus loop/cancel tests.
- Day 5: item 4 plus the parallel-tool experiment.
- Days 6-7: items 6-8 plus a mock SSE through `translate()`.
- Day 8: item 9 plus a toy tool with guard and timeout.
- Day 9: item 10 plus a 429 / retry-after experiment with llm-mock-server.
- Day 10: item 11 plus a goal/fork trace.
- Days 11-12: write a minimal plugin for each of the four hook points.
- Days 13-14: run the agent-continuation bench and read the postmortems in `docs/postmortem/` (0001-0004).

### Gaps
- I did not read `docs/postmortem/*` content. Only the filenames were seen (ACP default export, js-expression filesystem tools, web GUI feedback loop, landlock notice). They appear to concern packaging and sandbox issues rather than the loop.
- I did not read the Agent Notes referenced from the code (`.agents/notes/implemented/...`: reconstructable requests, parallel tool calls, system-prompt-as-surface-node). They hold the original rationale and would strengthen a "why" narrative.
