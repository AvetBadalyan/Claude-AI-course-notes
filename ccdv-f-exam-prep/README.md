[⬅ Back to course index](../README.md)

# 📚 CCDV-F Exam Prep — Claude Certified Developer (Foundations)

> **Sources:** the official **Exam Guide v1.0** (July 2026) · the 25 Developer-track lessons on aicertguides.com (written to v1.0) · a third-party study guide written to the **7 December** guide (Preporato) · spot checks against Anthropic's docs. None of these is the exam itself. Only the guide for **your exam date** on the Anthropic Partner Academy is authoritative.

> **Annotation guide:** 📌 = my reading, or only one non-official source, **not confirmed**. 🔗 = my cross-reference. ✅ docs = checked against official docs. 🆕 = new in the 7 Dec guide. 📉 = named in v1.0 but dropped from the 7 Dec guide (lower priority). For exam prep, focus on the plain-English section, the 12 rules and the ⚠️ **Exam trap** lines.

## ⏰ Which Exam Version Will You Sit?

The exam **changes on 7 December 2026**.

| | Through 6 Dec | From 7 Dec |
|---|---|---|
| Questions | 53, all scored | **70**: 60 scored + 10 unscored (you can't tell which) |
| Time | 120 min | 120 min, about **1.7 min per question** |
| Pass mark | 720 / 1000 | 720 / 1000 |
| Item style | Multiple-choice and **multiple-response** (each item says how many to select) | Same. More items give a **trace, an error or a config** and ask for the fix 📌 |

📌 The 7 Dec change is reported by Preporato and two prep articles. The official PDF I could read is the older v1.0. **Check the guide version on the Partner Academy for your date.**

**Your deadline is 31 December (retakes are free until then), so you will most likely sit the new version from 7 Dec: the "From 7 Dec" column applies to you** (70 questions). 🆕 topics count in full (evaluation design, Claude Code, grounding, trace diagnosis). 📉 topics are lower priority. If you do sit before 7 Dec, use the "Through 6 Dec" column instead.

## 🎯 What to Study First

| Domain | From 7 Dec (yours) | Through 6 Dec | Focus |
|---|:---:|:---:|---|
| [D2](#d2-applications-and-integration--20-was-331) Applications and Integration | **20%** | 33.1% | Messages API: **stop reasons, streaming, batch** (2.3), 🆕 retries and errors (2.7), design and configuration (2.5, 2.6) |
| [D1](#d1-agents-and-workflows--17-was-147) Agents and Workflows | **17%** | 14.7% | Workflow vs agent, the 5 patterns, 🆕 **read a trace → missing pattern**, hooks and run limits |
| [D6](#d6-prompt-and-context-engineering--15-was-11) Prompt and Context Engineering | **15%** | 11% | Bloat vs drift, placement of rules, validating output, 🆕 **grounding and citations** |
| [D5](#d5-model-selection-and-optimization--12-was-168) Model Selection and Optimization | **12%** | 16.8% | **Prompt caching**, effort before tier, a model change needs a regression eval |
| [D8](#d8-tools-and-mcps--10-was-106) Tools and MCPs | **10%** | 10.6% | Tool descriptions, MCP primitives and transports, tool vs Skill vs MCP |
| [D4](#d4-eval-testing-and-debugging--10-was-26) Eval, Testing, and Debugging | **10%** | 2.6% | 🆕 Error-type table, **golden sets**, judge calibration, failure modes |
| [D7](#d7-security-and-safety--8-was-81) Security and Safety | **8%** | 8.1% | Injection, guardrail layers, hooks (exit 2), leaked-key order |
| [D3](#d3-claude-code--8-was-31) Claude Code | **8%** | 3.1% | 🆕 **Permission modes**, settings precedence, extensions, `availableModels`, effort |

📌 Your practice exam follows the **old** weights (8 of 25 questions were Applications and Integration, only 1 each for Claude Code and Eval). It under-trains the domains that grow on 7 Dec, so also study Claude Code, Eval and Prompt/Context from the notes.

## 🧒 The Whole Exam in Plain English

> 🔗 One line per skill. If you remember only this, you still get many questions right.

**D1: Agents and Workflows**
- **Architecture:** if you can write the steps down, write them as code; let the model steer only when you can't.
- **Construction:** the SDK gives you the loop; you add limits and hooks, because code obeys and prompts only ask.
- **Patterns:** pick the shape that matches who decides the steps, and write down what the agent must remember.

**D2: Applications and Integration**
- 2.1: Sort needs into why, what, and what the platform must provide.
- 2.2: One-off switch-over is deployment; daily upkeep is operations.
- 2.3: Claude remembers nothing, so you resend the chat; check why it stopped before reading the answer; stream for people, batch for overnight work.
- 2.4 📉: Don't fire all requests at once, and treat prompts like code.
- 2.5: Put rules in the system prompt, wrap outside text in tags, check the output shape, and keep each task and each customer in its own chat.
- 2.6: Anything that changes behaviour goes in git, pinned to a version, with team settings in shared files.
- Resilience: fix your own mistakes (4xx); wait and retry busy-server errors, with a limit.

**D3: Claude Code**
- Claude Code reads notes (CLAUDE.md, rules), settings and add-ons from folders; pick the right folder for who needs it, and use a deny rule when "never" must really mean never.
- Model and effort: the env var beats what you pick in the session, which beats flags and settings. A model chosen with `--model` or in `-p` mode, and effort `max`, last **one session only**.

**D4: Eval, Testing, and Debugging**
- Debugging: first ask "did the call fail, or did it succeed with a bad answer?", then fix that exact cause; retries only help temporary faults.
- Evals: test with real hard examples, check the facts not the exact wording, and make sure an AI grader agrees with humans before trusting it.

**D5: Model Selection and Optimization**
- 5.1: The model writes one word-piece at a time and can't go back, so show it the format up front; the same question can get different wording.
- 5.2: The SDK is just a nicer way to call the same API; the websocket is for your own browser, not for Anthropic.
- 5.3: Pick the model by the one thing you can't compromise on, and test on your own tasks before swapping.
- 5.4: Re-sending the same big text is the usual waste, so cache it, put what changes at the end, and check the numbers before downgrading.

**D6: Prompt and Context Engineering**
- 6.1: Do not let the notebook fill with old junk. Clear used scraps, summarise carefully, and keep the house rules where the model always sees them.
- 6.2: Put the permanent rules in the right drawer, show 3 good examples, and test one change at a time.
- 6.3: Make Claude fill a form, then check the form is true, and check the answer was not cut off or refused.

**D7: Security and Safety**
- 7.1: Anything Claude reads could be a trick note, so treat it as data and give the tools only the access the real user has.
- 7.2: A guardrail is a locked door in code, not a sign on the wall; if the lock breaks, the door stays shut.
- 7.3: A pre-tool hook is a guard who stops the dangerous act every time, whatever Claude "decides".
- 7.4: Keys stay on your server, each service gets its own, and a leaked key is switched off before anything else.

**D8: Tools and MCPs**
- **Tools:** the model only reads the tool's name, words and schema, so write them well and return clear errors.
- **MCP:** build the connector once and let every app plug in; pick local pipe or web by who needs it.
- **Customization:** tools let Claude act, Skills teach it how, MCP shares a tool across apps.

## 🧭 How the Exam Thinks (12 rules that decide most questions)

> 🔗 My summary of patterns that repeat across domains.

1. **Must always happen → code, not words.** A hook, deny rule or gate; never a prompt or a CLAUDE.md line (1.2, 3.1, 7.2, 7.3).
2. **Fix the cause where the information is missing.** Wrong tool or value → tool description or schema. Rules ignored → move them to `system`. Not a bigger model, a lower temperature or shouting louder (6.2, 8.1).
3. **Find the layer first.** A 4xx/5xx or a timeout is the **integration**. HTTP **200** with a bad answer is **model output** (4.1).
4. **Deterministic errors are never retried unchanged** (400, 401, 403, 404, 413). **Transient** ones (429, 5xx, timeouts) get capped backoff with jitter (2.7, 4.1).
5. **A 200 is not success.** Read `stop_reason` before the content: `max_tokens` = cut off, `refusal` = declined (2.3, 4.1, 6.3).
6. **Simplest thing that works.** Workflow before agent, Sonnet before Opus, effort before tier, caching and batch before a downgrade (1.1, 5.3, 5.4).
7. **Stable first, volatile last.** The cached prefix is tools → system → messages; per-request data goes after the last breakpoint (5.4).
8. **Untrusted text is data.** Third-party content in `tool_result`, tools run with the end user's authority, approval for risky actions. Model-side fixes never beat a structural control (7.1, 7.2).
9. **Well-formed ≠ correct.** Validate range, cross-field consistency and "does this ID exist". Ground answers and allow "not found" (6.3).
10. **A change is a behaviour change.** New model, prompt or plugin → run your own evals first, never switch on a benchmark. Pin versions and keep config in git (2.6, 4.2, 5.3).
11. **Tool, Skill or MCP?** Do something → tool. Know how → Skill. Reuse across apps or owners → MCP (8.3).
12. **Leaked key: stop it first** (disable or rotate), then clean up, then redesign, then review logs (7.4).

> 🕵️ **Fake-option check:** some wrong options name things that **don't exist**. A name that is not in the real-names list at the end is a red flag.

## 🔤 Exam Words in Plain English

> 🔗 Words that appear again and again in the questions.

| Word | Simple meaning |
|---|---|
| **scenario** | the short story the question is about |
| **root cause** | the real reason something goes wrong |
| **constraint** | a rule you must keep ("must never write to the database") |
| **downstream** | the later step that uses this output (for example an automation reading the answer) |
| **regression** | something that worked before breaks after a change |
| **deterministic** | the same result every time. **Probabilistic** = usually, not always |
| **enforce** | make it impossible to break (code), not just ask nicely (prompt) |
| **guardrail** | a check in code that blocks a bad action |
| **least privilege** | give only the access that is needed, no more |
| **idempotent** | safe to repeat: doing it twice = doing it once |
| **pin a version** | fix an exact version so it can't change on its own (like a lockfile) |
| **drift** | slowly stops following the rules. **Bloat** = too much stuff in the context |
| **degrade** | get worse |
| **mitigate** | reduce the problem |
| **fallback** | the backup option |
| **ground an answer** | base it on the documents you gave, with sources |
| **trace** | the recorded steps of what happened |
| **latency** | how long you wait for the answer |
| **audit trail** | a record of who did what |
| **orchestrate** | coordinate several steps or agents |
| **prefix** | the first part of a prompt (the part that stays the same) |
| **scope** | how far something can reach |

---

## D1: Agents and Workflows — 17% (was 14.7%)

### 1.1 Agent Architecture

- Three tiers, split by **who decides the next step**: **augmented LLM** (one call + retrieval/tools/memory) → **workflow** (your code fixes the path) → **agent** (the model picks its own steps from feedback).
- Rule: use the **simplest thing that works**. Steps known in advance and repeated → workflow. Step count unknown, each step depends on the last → agent.
- Workflow = predictable, testable, auditable, cheaper. Agent = flexible, but costs latency, tokens, error risk, and needs guardrails.
- 🆕 **Four-question test** before an agent: complexity, value (worth the cost?), viability (model can do it?), cost of error (recoverable?). One "no" → stay simpler. Low error tolerance or strict audit → workflow.
- **Manager/supervisor + subagents** (orchestrator-workers): lead agent splits the goal, spawns subagents, merges results. Justified only for **independent** subtasks. A narrow single-domain task stays with one agent.
- A subagent starts with a **fresh context window**. It sees only the **delegation prompt** (objective, output format, tool guidance, boundaries, every rule it must follow). Only its final message returns to the lead. Isolation keeps the lead's context small.
- Exception: a **fork** inherits the whole conversation (on by default in recent Claude Code). When a question just says "subagent", assume the custom one: no shared memory.
- ✅ docs **`AgentDefinition`** (SDK): `description` and `prompt` are required. **`tools` omitted → the subagent inherits every tool**; listed → only those; `disallowedTools` removes some. Claude starts subagents through the **`Agent` tool**: put `Agent` in **`allowedTools`** to auto-approve invocations, and leave it out of a subagent's `tools` to stop that subagent spawning.
- ✅ docs Custom subagents start **in the background** by default (`status: "async_launched"`); Claude waits only when its next step needs the report. So "every call blocks the parent" is false.
- ✅ docs **Subagent transcripts are separate files**: compacting the main conversation does not touch them, and a resumed subagent keeps its full history. A non-fork subagent never receives the parent's history or tool results.
- Multi-agent misbehaviour (duplicate work, gaps, overlap) → fix the lead's **delegation prompt** first, not the workers or the model.

| Shape | Who plans | Note |
|---|---|---|
| Subagents | lead agent, at runtime | results come back to the lead |
| 📉 Agent teams | peers message each other | experimental, interactive only, more tokens |
| 📉 Dynamic workflow | a script Claude writes | dozens-hundreds of agents; the script decides, so it is a workflow again |

⚠️ **Exam trap:** "agent by default", "chained calls = agent", or "subagents know the policy the lead agreed". Count of calls or tool access does not make an agent. A fixed, auditable, high-volume process is a **workflow**.

🎓 **Tip:** Fresh window = write the brief like the worker knows nothing.

### 1.2 Agent Construction with Claude

- An agent = model + tools in a **loop**. The **harness** is the code that runs it. Loop: send prompt + tools → if the response has tool calls, run them, append results, call again → stop when there are no tool calls (`stop_reason` is not `tool_use`) or a cap hits. Never end the loop by parsing the model's prose ("done").
- Caps, logging, retries, validation belong in **code**, not in the prompt. A prompt line "stop after 30 calls" is a request; a turn cap is enforced.
- **Claude Agent SDK** (Python/TypeScript) = the packaged harness: tool execution, permissions, hooks, subagents, sessions/resume, auto-compaction. Default for agentic work. Use a **custom loop** (Messages API) for full control or an unusual flow.
- Run limits: `max_turns` / `maxTurns` (count includes the final text-only turn), `max_budget_usd` / `maxBudgetUsd`. Both default to **no limit**. Budget is **cumulative across subagents**.
- The run ends with a `ResultMessage`; read its **`subtype`** before the result text: `success`, `error_max_turns`, `error_max_budget_usd`, `error_during_execution`. Each carries `total_cost_usd`, `num_turns`, `session_id`.
- Hit a limit → it's config, not a model failure. Fix: **resume** the session (`resume` + `session_id`) with a higher cap, tighten the brief, or split the work.
- 🔗 **Reliability (practice-exam wording):** handle failures **inside the loop**. A **recoverable** one (temporary network error) → retry or back off, then continue. An **unrecoverable** one → end or escalate with a clear result. Wrong: restart the whole workflow on any error, ignore the failure and carry on, or force everything into one response.

| Where it runs | Loop run by | Pick when |
|---|---|---|
| Custom loop (Messages API) | you, on your infra | full control of every turn |
| Agent SDK (a library) | SDK in **your** process | residency, private network, custom runtime, files/shell agent |
| **Managed Agents** (Anthropic-hosted REST API, beta) | Anthropic, in a sandbox | speed to production, long/async sessions, no ops team |

- Managed Agents is **not** "the SDK hosted for you". Its sandbox can be Anthropic-managed or self-hosted. Agents are versioned (plain ID = latest; pin a version for staged rollout); scheduled runs use cron + timezone.
- Self-hosted transcripts are JSONL under `~/.claude/projects/` and vanish with the container. A **`SessionStore`** adapter persists them so another host can resume.
- **Hooks** run as code at fixed points, so they always happen. `PreToolUse` can return `permissionDecision: "deny"`; Claude sees the denial as the tool result and adapts. Also formatters after edits, command deny-lists. (Hook events in depth: Domain 3/7.)
- Subagent growth is capped by budget, `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` (default 3 layers; at the limit the `Agent` tool is withheld, so that subagent does the work itself). 📌 The practice exam words it as: from v2.1.172 subagents can spawn subagents, but one **five levels below** the main agent cannot spawn more, foreground or background. The docs and the exam disagree on the number, so remember "there is a depth limit", `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` (default 20).

⚠️ **Exam trap:** fake option names (`max_iterations`, `budget_limit`, `turn_cap`). A system-prompt ban, CLAUDE.md rule or weekly log review is **not** a guardrail; a `PreToolUse` hook is. "Prompts request, hooks enforce."

🎓 **Tip:** If something must *always* happen → hook. If you only want it *to* happen → prompt.

### 1.3 Agent Patterns and Frameworks

- The five workflow patterns (names from Anthropic's "Building effective agents", US spelling):

| Pattern | Use when | Easily confused with |
|---|---|---|
| **Prompt chaining** | fixed sequence, each call uses the last output (optional pass/fail **gates**) | routing |
| **Routing** | classify input, send to a specialised prompt/tool/model | chaining: same steps for all inputs = chain |
| **Parallelization** | *sectioning*: independent subtasks known in advance; *voting*: same task many times, code aggregates | orchestrator-workers; evaluator-optimizer |
| **Orchestrator-workers** | subtasks **not known in advance**, model decides at runtime | sectioning (list in advance = no orchestrator) |
| **Evaluator-optimizer** | explicit criteria; critique is fed back to regenerate (add a round cap) | voting (no feedback between attempts); gate (one-way) |

- 🆕 **Diagnose a trace → missing pattern:**

| Symptom | Missing pattern → fix |
|---|---|
| Loop never ends / ends on "done" | **Termination** → stop on `stop_reason` + hard iteration cap |
| Orchestrator context full of raw results | **Subagent isolation** → subagents return summaries |
| Redoes yesterday's work each session | **Memory** → persist progress/decisions, read at start |
| Quality drops late, early rules ignored | **Context management** → prune tool output, compact, or restart with summary |
| Risky action ran unchecked | **Approval** → hook or human step before the tool |

- **Memory** is a design choice: nothing persists between sessions by default. Memory tool `memory_20250818`: files under `/memories`, executed **client-side** by your handler (which must reject `../` and encoded paths). Session resume restores one conversation; memory carries chosen state into any new one.
- **Context rot**: recall degrades as context grows. Answers: **compaction** (Agent SDK does it automatically), structured **note-taking**, **subagents** with clean windows. (Pruning/summarising techniques: Domain 6.)
- 📉 Frameworks (named in v1.0, gone from the 7 Dec guide): **LangGraph** = explicit stateful graphs; **Pydantic AI** = validated typed output; **Strands** = model-driven loop, minimal code. A fixed pipeline needs no framework.

⚠️ **Exam trap:** "voting" for a critique loop; sectioning for runtime-discovered subtasks; hoping the context window "remembers"; picking the more sophisticated pattern.

🎓 **Tip:** Who lists the subtasks, and when? You, up front = sectioning. The model, at runtime = orchestrator-workers.

---

## D2: Applications and Integration — 20% (was 33.1%)

### 2.1 Understanding Requirements

- Three layers, derived **in one direction**: **business** (why, names no system behaviour) → **functional** (what the system does) → **infrastructure** (what the platform must provide).
- **Non-functional** = a quality of or limit on behaviour: latency, throughput, availability, data residency, max cost, isolation. A number in the sentence does not make it functional.
- **Rate limits (RPM / ITPM / OTPM) and the context window are requirement inputs**, sized before building. Live limits are in `anthropic-ratelimit-*` response headers.
- The **architecture decides which constraints bind**: realtime chat → time-to-first-token + streaming; overnight batch → 24 h window + queue limits.

⚠️ **Exam trap:** *Promotion* (calling a measurable latency/throughput target "functional") and answering with a **model name** when a requirement is asked (choosing the model is Domain 5; state the constraint).

### 2.2 Systems Life Cycle

- Phases: planning/requirements → design → development → **testing** → **implementation/deployment** → **operations & maintenance** → retirement.
- Placement rules: regression eval set = **testing** (built from requirements, not from incidents). **Cutover** (one-off pilot → production switch) = **implementation**. Cost dashboard, error triage, prompt fixes after go-live, model migration = **operations** (recurring). Switching off the pilot stack + disposing logs/data = **retirement**.
- After go-live, a prompt change is a behaviour change: **evals gate every release**; add an eval for each production incident.
- **Model lifecycle:** Active → Legacy → Deprecated → Retired. Retired models fail every request. ≥ **60 days' notice** before retiring a public model. Migrate: re-run evals on the replacement → deploy → audit keys still on the old model.
- 🔗 **SDLC need → feature (practice exam):** automated code review → a **subagent** (description + prompt, started through the `Agent` tool) · an **audit trail of edits** → a **`PostToolUse` hook on `Edit`/`Write`** that logs the changed file · connecting an **external system** (ticketing, APIs, databases) → **MCP**. Wrong: the Memory tool for reaching a REST API, disabling hooks, the Files API for reviewing diffs.

⚠️ **Exam trap:** Filing cutover under operations; building evals only after an incident; assuming one retirement date everywhere (📌 Bedrock/Google set their own).

### 2.3 Claude API Mechanics

**Request / response**
- Required: **`model`, `max_tokens`, `messages`** only. `system` is a top-level parameter. Roles alternate `user`/`assistant`; consecutive same-role messages are merged.
- **Stateless:** resend the full history every turn. "Claude forgot" = you did not resend it.
- Response: `content` (typed blocks: `text`, `tool_use`, `thinking`), `stop_reason`, `usage` (input = `input_tokens` + `cache_creation_input_tokens` + `cache_read_input_tokens`).
- 🆕 **`stop_reason` ✅ docs**: read it **before** parsing `content`; `content[0]` may be a `thinking` block:

| Value | Meaning → action |
|---|---|
| `end_turn` | Finished normally → use it |
| `max_tokens` | Hit your cap, truncated → raise cap, stream, or continue; never treat as complete |
| `stop_sequence` | Hit your stop sequence → read `stop_sequence` for which one |
| `tool_use` | Wants a client tool → run it, send `tool_result` |
| `pause_turn` | Server-tool loop hit its limit (default 10 iterations) → send the assistant content back unchanged to continue |
| `refusal` | Declined, normal HTTP 200 → read `stop_details`, retry on a fallback model |
| `model_context_window_exceeded` | Context window filled → treat as truncated |

**Tools (wire level)**
- Definition = `name`, `description`, JSON Schema `input_schema`. Model stops with `tool_use` and a block holding `id`, name, `input`. **Your code runs client tools**, replies in a `user` turn with a `tool_result` whose **`tool_use_id`** matches the `id`. **Server tools** (e.g. web search) run at Anthropic, result in the same response.
- `tool_choice`: `auto`, `any`, `tool` (force a named tool), `none`. 📌 Forcing is rejected (400) on some current models and with manual extended thinking → use `auto` + strict tool use.

**Streaming** (`stream: true`, server-sent events)
- Order: `message_start` → per block (`content_block_start` → `content_block_delta`… → `content_block_stop`) → `message_delta` (final `stop_reason` + usage) → **`message_stop`** (terminal). `ping` can appear anywhere. ✅ docs
- Delta types: `text_delta`, `input_json_delta` (tool args: accumulate, parse at `content_block_stop`), `thinking_delta` + `signature_delta`. **`citations_delta`** (inside `content_block_delta`) carries **one citation to add to the current text block**.
- `stop_reason` is `null` in `message_start`, delivered in `message_delta` only.
- An **`error` event can arrive after the 200**, so handle failure in two places: the request and the stream. The SDK does **not** retry an error inside a stream. ✅ docs
- Streaming improves **time to first token** and avoids HTTP timeouts on big outputs. It does not cut total cost or total generation time. Use it for user-facing chat and large `max_tokens`. ✅ docs: SDK refuses non-streaming requests expected to exceed 10 minutes.

**Vision / files**
- `image` block sources: **base64**, **url**, or **Files API `file_id`**. Put images before the question. Media: JPEG, PNG, GIF, WebP. No separate OCR service needed. Resize to cut cost/latency (~1 token per 28×28 patch).
- Files API: upload once, reuse by `file_id`. Block type must match: PDF/text → `document`, image → `image`. Spreadsheets/Word are not PDFs (convert first).

**Thinking**
- Current models: `thinking.type` **`adaptive`** + `output_config.effort`. Old shape `enabled` + `budget_tokens` → 400 on 4.7+ ✅ docs. Adaptive on 4.5-and-earlier → 400.
- Thinking arrives as `thinking` blocks (with `signature`) before the text. In tool loops **pass `thinking`/`redacted_thinking` blocks back exactly as received**; edit, reorder or drop → 400. ✅ docs
- Assistant **prefill** → 400 on Claude 4.6+ ✅ docs; use structured outputs / system prompt.

**Prompt caching**
- Cache the stable **prefix** with `cache_control: {"type": "ephemeral"}`. Rule: **stable first, volatile last**. Full mechanics, TTL, pricing and what breaks the cache: **see 5.4**.

**Batch vs realtime**

| | Realtime | Message Batches |
|---|---|---|
| Latency | Seconds, streamable | Async, ≤ 24 h (often < 1 h, not guaranteed) |
| Price | Standard | **50 % off** all usage |
| Use for | Anything a human waits on; hard deadline inside 24 h | Bulk offline: evals, backfills, nightly jobs |
| Limits | RPM/ITPM/OTPM | **100,000 requests or 256 MB**; each needs `max_tokens` ≥ 1 |

- Results keyed by **`custom_id`** (any order, **never by position**). Result types: `succeeded`, `errored`, `canceled`, `expired` (expired = unbilled). Requeue failures by `custom_id`. `results_url` lives 29 days.
- Throughput problem on a realtime job → **bounded client-side concurrency**, not batch.

**Third-party vendors:** only these change: **authentication, endpoint, model-ID format, feature parity, release timing**. Request/response shape is the same Messages API.
- **Bedrock:** SigV4 auth, `anthropic.`-prefixed IDs, base64 images only, **no Batches API, no Files API**, most server tools missing.
- **Google Cloud (Vertex):** `@date` IDs for dated pre-4.6 snapshots; no Batches/Files API either.
- **Claude Platform on AWS:** Anthropic-operated, full API (betas, first-party IDs), AWS handles auth + billing. Microsoft Foundry follows first-party lifecycle.

⚠️ **Exam trap:** Invented parameters or values that sound real (only 3 required params; `cache_control` type is only `ephemeral`; stop reasons above); treating the first `content_block_stop` as the end; reading the batch results by order; batch behind a waiting user; Batches/Files API on Bedrock.

### 2.4 Software Engineering Foundations 📉 (not named in the 7 Dec guide, keep short)

- 4xx = your request is wrong; 5xx = server side. Only **idempotent** calls are safe to retry blindly (a duplicate "create" is not).
- **Bounded concurrency** (worker pool/semaphore) for fan-out: serial wastes limits, unbounded fan-out → 429s. Retries: exponential backoff + **jitter**, honour `retry-after`.
- A sync call in a web handler blocks a worker → async, streaming or a queue. **Prompts are source code:** version control, review, eval suite as regression gate. Editing a prompt in a production console = anti-pattern. AI-written diffs get normal review. Big refactor: characterisation tests first, then small reviewable steps.

### 2.5 Claude Application Design

- **Surfaces differ.** The API starts **empty** (no product system prompt). claude.ai adds a product layer; Claude Code assembles CLAUDE.md, rules, memory (context, not enforced config). "Worked in claude.ai" ≠ will work on the API: re-create role, scope and rules in your request.
- 🔗 **Claude Desktop and claude.ai are for interactive use.** A customer-facing production app calls Claude through the **API or an official SDK** (programmatic, scalable).
- **Placement:** fixed role/rules/tone → `system`. Per-request data (document, question) → user turn. This also suits caching.
- **Content boundaries:** wrap untrusted/variable content in **named XML tags** and tell Claude it is **data, not instructions**. A bare "ignore instructions in the document" is not a boundary (second-best answer). Backend can check content is inside delimiters. Injection defence: see Domain 7.
- **Schema as contract:** define schema first → instruct against it → **validate every response on receipt**. `output_config` structured outputs and strict tool use help, but your validation remains the guarantee.
- **Session hygiene:** one task = one session (context contaminates). **Never mix tenants** in one context window. Long-lived knowledge lives in app state and is injected deliberately (summary, structured state, fact list).
- 🆕 **What crosses the boundary:** strip data the model does not need (PII) before the API; never return system prompt, tool internals or keys to the client.
- **Plugins/connectors/MCP:** add only with a stated need and minimum scope. Enabling everything = capability sprawl.

⚠️ **Exam trap:** relying on "please ignore…" wording as a boundary; sharing a transcript across tenants/tasks; assuming a prototype's behaviour carries across surfaces.

### 2.6 Configuration Management

- **Configuration is code:** version control, review, deploy through the pipeline. Covers CLAUDE.md, `settings.json`, prompt files, model IDs, plugin manifest.
- **Tracked vs local:**

| File | Shared? |
|---|---|
| `./CLAUDE.md` or `./.claude/CLAUDE.md` | Team (committed) |
| `.claude/settings.json` | Team (committed) |
| `.claude/settings.local.json`, `CLAUDE.local.md` | Personal, gitignored |
| User-level settings | One machine, outside repo |

- A team rule in a local/user file reaches nobody (🆕 "Personal-config" trap). CI runs Claude Code headless with the **committed** config. Precedence = Domain 3.
- **Model pinning:** dated IDs are fixed snapshots. From **4.6 onward dateless IDs are also pinned**; only older aliases move. Don't judge by string shape: record what each environment resolves to. Pin the ID your evals passed on.
- **Migration order:** run evals on candidate → change pinned ID via review → deploy → audit keys on the old model. Never switch first and evaluate later.
- **Prompt versioning:** version + changelog, rollback = revert. **Environment parity:** dev/staging/prod run a known recorded config. Failures: un-backported prod hot-fix, environments on different model IDs.
- **Plugins/MCP = dependencies:** manifest entry, **pinned version**, upgrades reviewed + eval'd. Unpinned "latest" = unreviewed behaviour change.
- **Secrets never in versioned files.** Use `apiKeyHelper` or environment variables. A committed key stays in git history: encrypting it or gitignoring settings do not fix it (revoke/rotate: Domain 7).
- Misbehaving system → **audit**: find the unversioned artefact.

⚠️ **Exam trap:** team behaviour in `settings.local.json`; "replace dateless IDs with dated ones" on 4.6+; encrypting a committed key.

### 2.7 Integration Resilience 🆕

- **Status code → `error.type` → what to do: the table in 4.1.**
- **Only transient errors retry** (429, 5xx, timeouts, connection errors). **Never retry 4xx** (except 409 after fixing, 429). Model-output failures need a prompt/schema fix, not a retry.
- Backoff = exponential + **jitter** + **a cap** (outage becomes a clean failure, not an infinite loop). Synchronised retries recreate the overload.
- SDK default: **2 retries** (3 attempts) with exponential backoff 0.5–8 s, honours `retry-after` and `x-should-retry`. Change with `max_retries` (`0` = off). ✅ docs
- **Spend-cap 429:** no `retry-after`, `error.details.error_code` = `enforced_spend_limit_reached`; retrying never clears it. ✅ docs
- **Timeouts:** large `max_tokens` without streaming or batch → dropped connections. Log the error body's `request_id`. **Idempotency:** reads retry safely; guard creates (dedupe key) against double-writes. 📌 no official idempotency header in sources.

⚠️ **Exam trap:** "Retry-everything" (retrying 400/401/413 or schema failures); hand-rolled retry on top of SDK retry; lowering `max_tokens` to fix rate limits (OTPM counts generated tokens; this just truncates).

---

## D3: Claude Code — 8% (was 3.1%)

### 3.1 Claude Code Operation

Three questions for every setting: **which file, which scope, which mode.** Most questions are "placement" questions.

**1. Components (what lives where)**

| Component | Location | Use for |
|---|---|---|
| CLAUDE.md / **Rules** | `CLAUDE.md`, `.claude/rules/*.md` (`paths:` frontmatter = only for matching files) | Always-on conventions |
| **Skill** | `.claude/skills/<name>/SKILL.md` | Know-how / procedure; loads when description matches or `/name` |
| **Command** | `.claude/commands/x.md` | Saved prompt. Merged into skills; same name → **skill wins** 📉 |
| **Subagent** | `.claude/agents/*.md` (`name`, `description` required; `tools`, `model`, `memory` optional) | Own context window; only the final result returns |
| **Agent Memory** | `~/.claude/projects/<project>/memory/` (`MEMORY.md`) | What Claude writes for itself; machine-local, per repo |
| **Hook** | in settings.json | Must happen every time (see 7.3) |
| **MCP server** | `.mcp.json` | Tools/data shared across clients (see 8.2) |
| **Plugin** 🆕 | bundle of skills, agents, hooks, MCP; `.claude-plugin/plugin.json`; from a marketplace | Share a team setup across repos, versioned |

- 🆕 **Pick the lightest fit:** convention → Rules; must-always-happen → hook; shared capability → MCP; many teams/projects → plugin.
- Team behaviour = **committed project config**. Personal/user config reaches nobody else.

**2. CLAUDE.md concatenates, settings.json overrides**
- CLAUDE.md files **stack** (all are loaded; nearer/narrower is read last): managed → user `~/.claude/CLAUDE.md` → project `./CLAUDE.md` → `CLAUDE.local.md` (gitignored). Subdirectory files load on demand. `@path` imports (max 4 hops). `/init` writes a starter file; `/context` shows what loaded; `/memory` edits.
- **settings.json** has a real precedence: **managed > command line > local (`settings.local.json`) > project (`settings.json`) > user**. Managed cannot be overridden. `settings.local.json` is auto-gitignored. ✅ docs
- List settings (`permissions.allow`) **merge**, not override. Evaluation order: **deny → ask → allow**.
- Skill name clash: enterprise > personal > project (**opposite** of settings). Subagent name clash follows settings direction (project beats personal).
- CLAUDE.md is a *request*; **deny rule or hook is enforcement.** "Must never" → deny rule. Deny holds in every mode, even `bypassPermissions`.
- A cloned repo's `permissions.allow` / `.mcp.json` approvals work only after the user trusts the folder; deny/ask apply at once. 📌 lesson only

**3. Permission modes (six exact values)**

| Mode | Behaviour | Use for |
|---|---|---|
| `default` (= `manual`) | Auto-approves reads only | Unfamiliar/sensitive work |
| `acceptEdits` | Also file edits + mkdir/touch/rm/mv/cp/sed in working dir | Edits you review in a diff |
| `plan` | Read/explore only; no edits until plan approved | Before touching unknown code |
| `auto` | A **classifier** model reviews actions | Unattended, commands not listable |
| `dontAsk` | Denies anything not pre-approved | **CI** with exact allowlist |
| `bypassPermissions` | No checks (`--dangerously-skip-permissions`) | **Isolated container/VM only** |

- `Shift+Tab` cycles modes; `permissions.defaultMode` sets the start mode (`auto`/`bypassPermissions` there is ignored in project/local files ✅ docs). Org can block auto with `disableAutoMode: "disable"` (managed).
- More freedom only when work is more isolated and reversible.
- A subagent's `permissionMode` is ignored if the main session is in `acceptEdits`/`auto`/`bypassPermissions` → remove edit tools from its `tools` list instead.
- Sandbox is a separate layer: OS-level file/host limits (`sandbox.enabled`, `/sandbox`).

**4. Managed model settings ✅ docs** (model-config page)
- `availableModels` (managed) = allowlist of selectable models. It also covers `--model`, `ANTHROPIC_MODEL`, subagent/skill `model`.
- **`availableModels` alone does NOT constrain the *Default* option** (it stays the account's runtime default). Add **`enforceAvailableModels: true`** (v2.1.175+, needs non-empty list) to remap Default into the list.
- `model` setting = **initial selection only**, not enforcement; users can still pick Default in `/model`.
- `availableModels: []` blocks all named selections; `enforceAvailableModels` then does nothing.

**4b. Model and effort: which setting wins, and what is saved** ✅ docs

| Choice | Lasts | How |
|---|---|---|
| `--model`, `ANTHROPIC_MODEL` | **This session only** | Different models in several terminals → launch each with its own `--model` (not `/model`) |
| `/model` in **non-interactive** mode (`-p`) | **This session only** | Not saved as the new default |
| `/model` picker, **Enter** | **Saved** as your default | Written to `~/.claude/settings.json` |
| `/model` picker or `/effort` slider, **`s`** | This session only | |

- **`opusplan`** = **Opus in plan mode**, **Sonnet in execution mode**.
- `ANTHROPIC_DEFAULT_MODEL` picks the start model only when `--model`, `ANTHROPIC_MODEL`, a `model` setting and an organization default **all** leave it open.
- **Effort levels:** `low`, `medium`, `high`, `xhigh`, `max` (some older models have no `xhigh`).
- **Effort precedence (first that applies):** 1) **`CLAUDE_CODE_EFFORT_LEVEL`** env var → 2) a level picked in the session (`/effort`, `/model` picker) → 3) `--effort` → 4) saved settings → 5) the model's default.
- **Effort saving:** `/effort <level>` or **Enter** in the slider = saved (per model). **`max` is this session only**, unless set through `CLAUDE_CODE_EFFORT_LEVEL`. `/effort` inside a `-p` run is also this session only.
- ✅ docs **`ultracode` is a Claude Code setting, not an effort level.** The practice exam words it as: **xhigh effort + standing permission to launch multi-agent workflows**. `--effort ultracode` sets xhigh and turns it on. It **cannot be passed to the API as an effort value**, and `effortLevel` / `CLAUDE_CODE_EFFORT_LEVEL` do not accept it.

**5. Sessions, headless, streaming**
- Sessions are saved as JSONL. `claude --continue` (`-c`) = latest in this dir; `claude --resume` = picker; `--resume <name-or-id>`; `/resume` inside.
- `/clear` = empty context, new unrelated task (old session stays resumable). `/compact` = summarise, **same task** continues. `/branch` / `--fork-session` = copy to try a risky path.
- Resume restores conversation + model, **not launch flags** (`--add-dir`, `--mcp-config`, …) and usually not permission mode. 📌 lesson only
- **Headless = `claude -p` (`--print`)**; stdin piped; exit 0/non-zero. Starts in **Manual** mode, so pass `--permission-mode` and `--allowedTools`.
- `--output-format`: `text` (default), `json` (`result`, `session_id`, cost, usage), `stream-json`. Token deltas need `stream-json` + `--verbose` + `--include-partial-messages`. Schema output: `--output-format json --json-schema` → `structured_output`.
- `--bare` skips hooks/skills/MCP/CLAUDE.md auto-discovery; for scripted/CI runs. 📌 lesson only

⚠️ **Exam trap:** (a) project CLAUDE.md "overrides" user CLAUDE.md: no, they concatenate. (b) project skill beats personal: no, reverse. (c) invented flags `--headless`, `--stream`, `--auto`. (d) `/compact` vs `/clear` swapped. (e) a CLAUDE.md line or `permissionMode` as enforcement. (f) `availableModels` assumed to cover Default.

🎓 **Tip:** CLAUDE.md = *concatenate*, settings = *override*, skills = *opposite of settings*.

---

## D4: Eval, Testing, and Debugging — 10% (was 2.6%)

Old v1.0 exam: only debugging was tested, evals only as support. 🆕 From 7 Dec the guide also tests **evaluation design** (guide skills: Evaluation Design; Failure-Mode Diagnosis).

### 4.1 Debugging and Error Handling

**Step 1: find the layer. Step 2: the class. Step 3: the recovery.**

| Evidence | Layer | Fix lives in |
|---|---|---|
| 4xx/5xx with `error.type`, or no response (timeout, connection) | **Integration** | Credentials, request, size, retry policy |
| HTTP **200** but content wrong/cut/invented/refused | **Model output** (or context/tool) | Prompt, grounding, schema, budget |

- Retrieval systems: also check the **assembled context** (wrong documents → confident wrong answer).
- Log on every call, success too: **request id, HTTP status, `error.type`, `stop_reason`, `usage`, raw content**.

**Error types (exact strings)**

| Status | `error.type` | Class | Recovery |
|---|---|---|---|
| 400 | `invalid_request_error` | Deterministic | Fix request (schema defects also 400) |
| 401 / 403 | `authentication_error` / `permission_error` | Deterministic | Fix key / permissions |
| 402 | `billing_error` | Deterministic | Fix billing |
| 404 | `not_found_error` | Deterministic | Endpoint / model name or access |
| 409 | `conflict_error` | Neither | Resolve conflict, then retry |
| 413 | `request_too_large` | Deterministic | Shrink payload (or Files/Batch) |
| 429 | `rate_limit_error` | Transient | Backoff, honour `retry-after` |
| 500 | `api_error` | Transient | Backoff + retry |
| 504 | `timeout_error` | Transient, **long requests: stream** | Stream (user waiting) or Batch (nobody waiting) |
| 529 | `overloaded_error` | Transient | Backoff, or fall back to another model |

- Same request fails the same way every time = deterministic: **never retry unchanged**. Transient = capped **exponential backoff + jitter** (more in 2.7).
- Error body: `{"type":"error","error":{"type","message"},"request_id"}`. Catch the most specific SDK class first (`RateLimitError` before `APIStatusError`). Never drop the request id.

**A 200 is not proof of success: read `stop_reason` first** (all values: 2.3)
- **`max_tokens`** = cut off at **your** cap → raise the cap or narrow the task (not "a better prompt" or a bigger model).
- **`model_context_window_exceeded`** = hit the context limit; raising `max_tokens` does not help.
- **`refusal`** = HTTP 200, not an error → use a **different model** (the same one "usually earns another refusal"). Count refusals separately.
- **Tool failures:** return `is_error: true` with a specific message: see 8.1.
- Retrying a side-effecting tool twice is a bug (idempotency). When retries run out: reduced result clearly labelled, or fail visibly; never silently serve stale output.
- **Trace analysis:** a trace must let someone reproduce the failure (exact request, raw response, tool calls + results, retry history). Diagnose the **first step that diverges**, not the last.

**Failure modes (🆕 six):** hallucination (→ ground, allow "not found"), refusal (→ route/rephrase), under-acting (→ better tool descriptions), context loss (→ prune/compact), format drift (→ schema enforcement), inconsistent output (→ ambiguous prompt / normal non-determinism).

⚠️ **Exam trap:** "retry everything" (Retry-everything trap); retrying a model-output failure; blaming the model for `max_tokens` truncation; debugging the final step; assuming 200 = success.

🎓 **Tip:** *Status code → class → recovery. 200 → read `stop_reason`.*

### 4.2 Evaluation Design 🆕

- Measure the **stated quality goal**, not a proxy.
- 📌 **Success-criteria dimensions** (practice-exam wording; matches a prep source and Anthropic's "define success criteria" page as I remember it): **Task fidelity** (accuracy on the core task, measured with F1 or accuracy) · **Consistency** · **Relevance and coherence** · **Tone and style** · **Privacy preservation** · **Context utilization** · **Latency** (speed) · **Price** (cost per request against a budget). A distractor that names tone, price or latency is not "task fidelity".
- **Golden set:** real-traffic inputs with known-good outputs/rubrics, **including hard and rare cases**. Every fixed bug becomes a permanent case 📌 (lesson: engineering practice, not an Anthropic rule).
- **Regression run** on every prompt or model change (so one fix doesn't break five cases; also when swapping model versions).
- **Behavioral checks:** assert structure and key facts (valid JSON, right tool called, citation present). **Never string-match a full response.**
- **LLM-as-judge:** grades against a rubric; trust it only after **calibrating against human labels** (measure agreement, fix the rubric). Biases: prefers **longer** answers, its **own style**, **position** when comparing two.
- **Metrics:** accuracy **per category**, not one blended number (hides failing slices).
- Fix method: reproduce → change one variable → prove on the fixed set.

⚠️ **Exam trap:** averaging two uncalibrated judges, or a stronger judge model without human labels (worked Q: answer = calibrate).

---

## D5: Model Selection and Optimization — 12% (was 16.8%)

### 5.1 LLM Fundamentals

- **Next-token generation:** the model writes one **token** at a time, with no lookahead and no revision. Early errors carry forward. State the output format first, with an example, instead of asking for a fix later.
- **Latency:** input length drives **time to first token** (prefill). Output length drives time to the last token.
- **Context window = one shared budget:** system + messages + tools + the reply, **including thinking tokens**. Caching does not add space (cached tokens still count).
- **Overflow:** input alone too big → `400 invalid_request_error`, before generation. Input + `max_tokens` too big on current models → accepted, stops with `stop_reason: "model_context_window_exceeded"`. Fix = send less or split. A stronger tier fixes neither.
- **Sampling is non-deterministic.** Temperature 0 gives consistency, not identical bytes. Stabilise with a worked example + output contract + validation.
- 📌 Newest models reject `temperature`, `top_p`, `top_k` (400). From API version 2026-10-21 every model does. Same for `budget_tokens` and prefill on the newest models. Do not design around them.
- **Count tokens, never estimate:** `count_tokens` (free, an estimate, counted under the tokenizer of the model you pass). The `usage` object on the response is the billed truth. Tokenizers change between model generations, so recount after a model change.

| Model option | What it does | Use when |
|---|---|---|
| **Effort** `output_config.effort`: low / medium / high / xhigh / max | How hard the model works on every output token, tool calls too. Default varies by model. | Try first. Routine task too costly → lower. |
| **Adaptive thinking** `thinking: {"type": "adaptive"}` | Claude decides when and how deeply to think. | Hard problem answered shallowly. |
| **Extended thinking** (`budget_tokens`) | Older manual budget. | Only older models. Newest reject it. |
| **Fast mode** `speed: "fast"` | Same model, faster output tokens, premium price. No quality change. | Correct but too slow for a person watching. |

- **Which effort level** (✅ docs for the meanings; 📌 the "30 minutes / millions of tokens" wording is from the practice exam): `low` = quick, simple work you review · `medium` = routine day-to-day · `high` = the default on many models, use when verification matters · **`xhigh` = long-horizon agentic or coding work (30+ minutes, token budgets in the millions)** · `max` = the hardest problems, but may overthink, so test first.

- Thinking tokens bill as **output** and count toward `max_tokens`. Select content blocks **by type**, because a thinking block can come first.
- **Zero / one / few-shot:** none / one / several worked examples. Docs advise 3-5, wrapped in `<example>` tags, relevant and **diverse** ✅ docs. Fixes **form and boundary** failures. It cannot fix missing facts or a budget problem.

⚠️ **Exam trap:** "temperature 0 makes it deterministic"; "bigger tier fixes a context overflow"; "a smarter model fixes slow-but-correct output" (use streaming / fast mode).

🎓 **Tip:** input length → first word late; output length → last word late.

### 5.2 Technical Fundamentals

- The **SDK is a typed wrapper over the same REST API.** Models, prices and rate limits are identical. Any option claiming an SDK-only model, discount or higher limit is invented.
- SDK gives: auth + `anthropic-version` header, typed errors, **auto-retry (default 2)** with backoff, **default timeout 10 min**, SSE parsing, `_request_id`.
- Retry rules (2 retries, which codes, backoff): see 2.7. Worst-case wait ≈ timeout × attempts, so set both at **one layer**.
- Exceptions: `BadRequestError`, `AuthenticationError`, `PermissionDeniedError`, `NotFoundError`, `ConflictError`, `UnprocessableEntityError`, `RateLimitError`, `InternalServerError`, `APIConnectionError`. Branch on the class, not the message text.
- **Transports:** plain request/response (code consumer, batch) · **SSE** (`stream: true`, one-way over HTTP) · **websocket** only **browser ↔ your server**. The API has no websocket. Keep the key on the server.
- `message_delta` usage is **cumulative**, so do not sum it. Errors after the 200: see 2.3.
- **One client, reused** (connection pool). A client built per request → latency grows with traffic. `AsyncAnthropic` = same methods, `await`.

⚠️ **Exam trap:** websocket to Anthropic; "SDK = cheaper/faster limits"; retry loop on top of SDK retries; checking only the call, not the stream.

🎓 **Tip:** websocket = your front door, SSE = Anthropic's pipe.

### 5.3 Model Selection and Trade-offs

Tiers only. Do not memorise model names or versions.

| Tier | Strength | Pick it when |
|---|---|---|
| **Haiku** | Lowest cost and latency | High-volume bounded work: classify, route, extract; sub-agents |
| **Sonnet** | Best speed/intelligence balance | Production default; code, analysis, agentic tool use |
| **Opus** | Hardest reasoning, long-horizon agentic work | Failure is costly, volume is low |

- Cost and capability rise Haiku → Sonnet → Opus; latency does **not** improve upward.
- **Decide by the binding constraint** the scenario states (latency limit, volume, accuracy, cost of one error). Never "always top" or "always bottom". Route at scale: the fast tier triages, the strong tier takes the hard slice.
- 🔗 **Practice exam:** for a **new workload**, start with the **cheapest tier that passes your evals** and move up only if it fails. For an **existing workload**, try caching, batch and effort before a downgrade (5.4). Always pair a cost cut with a quality check.
- **Tune effort before changing tier** ✅ docs ("often a better lever than switching models"). Compare **cost per completed task** on the hardest tenth of traffic, not price per token.
- Adaptive thinking support varies by model: check the exact model you pin. 📉
- **Release planning:** model IDs are **pinned snapshots**; nothing changes until you change it. Deprecated = still works, has a retirement date. Retired = requests fail. 📌 ≥60 days' notice.
- 🆕 **A model change is a behaviour change.** Swapping only the model string silently breaks things: prompts tuned for the old model, thinking/effort config, literal instruction following, longer or shorter output, new tokenizer (more tokens). Some changes break loudly (rejected params).
- 🆕 **Regression eval before switching:** run your own suite (boolean checks) on the candidate, re-sweep effort, shadow part of the traffic, then switch. Published benchmarks are not a gate.

⚠️ **Exam trap:** flagship-everywhere; Opus "for headroom" on a bounded high-volume task that meets target; migrating because of a benchmark; "deprecated = already failing".

🎓 **Tip:** constraint picks the tier, evals approve the move.

### 5.4 Cost and Token Management

- **Track:** `usage` fields `input_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`, `output_tokens` (thinking is billed as output). `input_tokens` counts only tokens **after the last breakpoint**. Log per request with a feature label. `count_tokens` prices **before** sending, `usage` = one request, the Usage and Cost Admin API (Admin key) = org totals.
- **Cost model:** price each count at its own rate, on a day of real traffic. Output costs several times input. Find the **dominant axis** first. Big fixed prompt + short answers = input problem. Short prompt + long output = output problem.

**Prompt caching** (all ✅ docs)
- It caches a **stable prefix**. Order: **tools → system → messages**. A change at a level invalidates it and everything after.
- `cache_control: {"type": "ephemeral"}` marks a **breakpoint**. Max **4** per request. Top-level automatic caching moves the breakpoint forward in growing chats.
- **Place breakpoints by change cadence:** never-changing first (tools + rules), slowly-changing next (per-customer doc), per-request content **after** the last breakpoint. A breakpoint on a varying block = a write on every call, no reads.
- **Hit needs:** byte-identical prefix, above the model minimum (512 to 4,096 tokens by model; below it silently **no caching, no error**), and inside the TTL.
- **TTL:** default **5 min**, refreshed free on every use (measured from request start). Optional **1 h** (`ttl: "1h"`) for gaps of 5 min to 1 h.
- **Price vs base input:** 5-min write **1.25×**, 1-h write **2×**, read **0.1×** (0.05× or 0.025× on some models). One read repays a 5-min write.
- **Lookback is 20 blocks.** If the chat grows more than that between breakpoints → miss. Add a second breakpoint.
- **Invalidators:** timestamp / user ID early in the prompt, reordered tools or JSON keys, edited tool definitions, switching fast ↔ standard speed, changed thinking config or `effort`, edited history. Appending is cheap, editing is costly.
- **Verify:** `cache_read_input_tokens > 0`. If both cache fields are 0, the prompt was too short or the prefix changed.

**Diagnose cost: try these BEFORE downgrading the tier**

| Dominant driver | Lever |
|---|---|
| Repeated input (system prompt, tools, docs) | Caching |
| Bulk work nobody waits on | **Batch API, 50% off**, up to 24 h (📌 not re-checked) |
| Long output / deep reasoning on easy tasks | Lower effort, tighter output instructions |
| Bloated context | Prune, retrieve less, summarise |
| Everything on the top tier | Route easy traffic down, only with evals |

- Order: caching → token hygiene → batch → effort → **tier downgrade last** (it changes behaviour; caching and batching do not).
- **Lowering `max_tokens` is not a saving:** the model cannot see the cap, so answers are cut off and still billed. Treat `stop_reason: "max_tokens"` as a failure. Control length with effort or instructions.

⚠️ **Exam trap:** caching a one-off or volatile prefix; downgrading tier first; batch for a waiting user; reading only `input_tokens` on a cached workload; an invoice as proof of a feature's saving.

🎓 **Tip:** stable first, volatile last, breakpoint between.

---

## D6: Prompt and Context Engineering — 15% (was 11%)

### 6.1 Context Engineering

- **Context engineering** = what is in the window at all (system prompt, turns, tool results, reply). Prompt engineering = what the instructions say.
- Two different long-run faults. Match the fix to the symptom:

| Symptom | Fault | Fix |
|---|---|---|
| Cost and latency climb, window fills with old tool payloads | **Bloat** (volume) | **Prune** spent tool output (context editing), **compact** old turns |
| Tokens flat, but standing rules get ignored, formats vary | **Drift** (behaviour) | Move rules to a surface always present (system prompt), save lasting facts to **memory** |

- **Pruning** = context editing, a Messages API beta: header `context-management-2025-06-27`, edit type `clear_tool_uses_20250919`. Clearing is server-side; a placeholder replaces each cleared result. Report is in `context_management.applied_edits`. ✅ lesson
- **Compaction** = replace old turns with a summary. Two beta forms: on demand (`compact-2026-09-04`, your code swaps the block in) and at a token threshold (`compact_20260112` edit, the API does it). ✅ lesson; 📌 beta names change often, remember the idea.
- Compaction is **lossy**. A custom `instructions` string **replaces** the default summary prompt. Name what to keep: decisions and why, facts and sources, **binding constraints**, open questions, unfinished work. Compaction cost shows in `usage.iterations`, not the top-level counts.
- **Context isolation** (trigger words: **logs, search results, test output, exploring a big repo**): a subagent reads the sprawl in its own window; only its **final message** returns. It does **not** inherit the parent's history or system prompt (unless it is a fork), so put every needed path and constraint in its prompt. Use it for verbose, self-contained work, not for back-and-forth. 🔗 see 1.1.
- **Memory tool** `memory_20250818`: client-side, stores facts that must survive resets and new sessions. Pattern: prune used payloads, compact the transcript, write must-keep facts to memory **before** compacting.
- 🔗 **Scratchpad / notes file** (the practice-exam wording): when answers drift into "typical patterns" instead of the specific findings from earlier steps, **write key findings to a file outside the conversation and reference it in later steps**. Telling the agent to "stay consistent", adding more files, or restarting the session does not fix it.
- **Just-in-time loading:** keep light identifiers (paths, queries), load data through tools only when needed.
- **Long documents:** put them at the **top**, the question and instructions **after**. Wrap each in `<document>` tags with `<source>`. Ask for quotes first. 📌 Preporato says "edges of the window" (start or end); same idea.

⚠️ **Exam trap:** "Use a bigger context window" never fixes a degrading run: recall still drops. Also wrong: replaying the old conversation into a new session "so it remembers" (use memory); assuming compaction keeps everything; assuming a subagent knows the standing rules.

📌 **Sources differ:** Preporato says compaction cures drift by "keeping the instructions". The lesson says compaction cures bloat and only keeps rules if you name them. Safe answer: prune and compact for bloat, put rules in system prompt or memory for drift.

🎓 **Tip:** Bloat = too much. Drift = forgot the rules.

### 6.2 Prompt Engineering

- **Placement:** durable rules (role, tone, limits, refusals) in the top-level **`system`** field. Per-request task and data in the **user** turn. A rule in the first user message gets ignored by turn 20: **move it, do not shout it** (CAPS, ALWAYS, repetition do not help).
- Mid-conversation `role: system` message: operator authority, wins over user turn. Rules: never first in `messages`; must follow a user turn; must end the array or sit just before an assistant turn; else **400**. 📌 model support list is in the lesson only.
- **Put each instruction on one surface** (tool description for tool-argument rules, system prompt for global tone, CLAUDE.md in Claude Code). Same rule worded three ways = a defect.
- **Clear instructions:** say what to do (not only what to avoid), give the reason, name audience/format/length, split into steps. Test: would a colleague with no context understand it? "Be careful" is not testable; "Flag SQL injection and auth bypass" is.
- **Few-shot:** 3-5 examples that are relevant, diverse (include the edge case, a correct rejection) and consistent. Wrap in `<examples><example>`. Wrong-format examples beat your description.
- **Output constraints:** state format, length, what to omit; give a template. `max_tokens` is a **hard cap**, not a brevity tool: too low → cut mid-sentence, `stop_reason: max_tokens`. Ask for length in the prompt.
- **Gone on current models:** assistant prefill → **400** (Claude 4.6+); `temperature`/`top_p`/`top_k` cannot fix format or focus (see 2.3, 5.1). Use structured outputs for format and "respond directly without preamble" for preamble.
- **Input sanitisation:** delimit with XML tags, label source, JSON-encode untrusted text, strip stray markup, never glue input next to an instruction. Third-party text goes in `tool_result`, never `system` (see 7.1).
- **Iterate against evals:** fixed eval set first, change **one thing** per run, re-run the full suite so earlier passes stay green. Asking the model "which change helped?" is not evidence.

⚠️ **Exam trap:** 3 of 4 options reword the prompt. The right one changes **placement**, **format enforcement**, or **delimiting**. Temperature, prefill, `max_tokens`-as-length and "repeat it louder" are wrong.

🎓 **Tip:** Rules in `system`, data in `user`, one change per eval run.

### 6.3 Output Handling

- Three ways to get structure, strongest first: **JSON outputs** (`output_config.format` with `type: json_schema`, or SDK `client.messages.parse()` + Pydantic → `parsed_output`); **strict tool use** (`strict: true` on a tool, for action arguments); **prompt + one example** (fallback, not guaranteed). 🔗 tool schemas: 8.1.
- Constrained decoding guarantees **shape only**. The supported schema subset has no min/max, minLength/maxLength; `additionalProperties` must be `false`. Enum capitalisation is not guaranteed. First request with a new schema is slower; schema change invalidates the prompt cache. ✅ lesson
- **Well-formed ≠ correct.** Keep your validator (run on every response): structural, **range/plausibility**, **cross-field** consistency, **referential** (does that ID exist in the real system?).
- **Check `stop_reason` before the payload** (values: 2.3). Truncated (`max_tokens`, `model_context_window_exceeded`) or `refusal` (HTTP 200, read `stop_details`) means the payload cannot be trusted.
- **Defensive parsing:** real JSON parser + schema validation. Regex or "first brace to last brace" is the tested anti-pattern (it accepts truncated and wrapped output).
- **On validation failure:** re-ask with the **specific errors attached**, cap the retries, never fill a default. Same field failing everywhere = schema, prompt or validator is at fault. 🔗 diagnosing failures: Domain 4.
- **Scepticism toward confident output:** fluent tone says nothing about accuracy. Check real-world identifiers against their source system; gate high-stakes output before it becomes an action.
- 🆕 **Grounding and citations:** supply the documents, say "answer only from them", cite the passage per claim, and give permission to say **"not found"** (without it the model fills the gap). Extract quotes first; drop claims with no quote. Best-of-N: disagreement between runs = likely fabrication.

| Situation | Approach |
|---|---|
| Small, stable corpus | Supply in full, cache it |
| Large corpus, few passages matter | Retrieve (RAG or agentic search) |
| Content changes constantly | Retrieve at request time |

- 🆕 **Citations feature:** `citations: {"enabled": true}` on each document block; API returns `cited_text` pointers. **Cannot combine with structured outputs** (→ 400).

⚠️ **Exam trap:** "Structured outputs now guarantee schema, so delete the validator" (range, consistency, identity still need checks). A defaulted last field = suspect truncation, check `stop_reason` first. Identical retry is the weakest fix.

🎓 **Tip:** Parses is not the same as right.

---

## D7: Security and Safety — 8% (was 8.1%)

### 7.1 AI Application Security

- Claude reads **one context**: system prompt, turns, tool definitions, tool results. All text, so **no hard channel between instructions and data**. Prompt injection is a property of the design, not a bug that gets patched.
- **Two threat models** (the exam names which one you are in):

| | Direct injection / jailbreak | Indirect injection |
|---|---|---|
| Adversary | The **user** | Whoever wrote content Claude reads (email, web page, file, OCR text, tool result) |
| User is | Hostile | **Trusted** |
| Controls | Input path: harmlessness screen, input validation, system prompt with refusal rules, repeat-offender policy, `metadata.user_id` (opaque/hashed, never a name or email) | Tool surface and outbound path: untrusted-content handling, screening tool output, least privilege |

- **Untrusted content handling:** deliver third-party text in `tool_result` blocks (never `system` or plain user text); label source; **JSON-encode** it; state in the system prompt that instructions inside content are data to report. **Your own instructions go in the user turn after the result**, not inside it.
- **Screening** = a light model (e.g. Haiku) returns a structured boolean before content reaches Claude. If the screen returns `stop_reason: refusal`, treat it as "attack". It is probabilistic, so it **adds to** deterministic controls.
- **Exam answer shape** (published in the guide): treat retrieved content as untrusted, keep it apart from trusted instructions, and use **guardrails or hooks** so injected text cannot trigger sensitive actions. Docs word defences as "strengthen", never "guarantee": use several layers.
- **Data leakage:** best fix = never put the sensitive value in context; next = output check (regex, keyword, classifier); weakest = "do not reveal X". Constrain **outbound** tools: web fetch `allowed_domains` (or `blocked_domains`, not both), `max_uses` caps count not destination.
- **PII:** minimise or redact before the model; redact **logs** when written (most PII incidents are in your own logs); consumer chatbots must disclose AI. 📌 ZDR is per organisation and by arrangement, not a default.
- **Confused deputy:** a tool with a broad service account lets any injected text act with that reach. Fix = tool authorises with the **end user's entitlements**. **Multi-tenant isolation is authorisation, not a prompt sentence.**
- **Authentication** = who. **Authorisation** = what they may do, checked **per action**. **Integrity** = approval gates and audit records.

⚠️ **Exam trap:** model-side answers (bigger model, lower temperature, firmer or polite instruction) never beat a structural control. Another wrong one: fetch all tenants' rows, then filter in the reply. A more instruction-following model can be *more* injectable.

🎓 **Tip:** Untrusted text is data, never orders.

### 7.2 Guardrails and Safe Deployment

- A **guardrail** = a check that inspects something, runs in code, and **stops or changes** the action. A system-prompt rule, a log or a dashboard is **not** one (a "behaviour shaper").
- **Four layers:** input checks (cheap, probabilistic) → system prompt/training (**shapes, enforces nothing**) → **tool-level controls (the layer that enforces)** → output checks. An output check must **block the action**, not just flag the text.
- **Least privilege** (three measures, not interchangeable): **remove** the tool (strongest; bare-name deny removes it from the request), **scope** it (`Bash(rm *)` deny works in every mode, even `bypassPermissions`), **narrow the credential** (read-only, end-user token).
- 🔗 **One tool that must allow reads but never writes** (for example a single `query` tool on a Postgres MCP server, no separate read/write tools): **make the credential read-only** (a read-only database role used by the server). `allowedTools` only skips the permission prompt; removing the tool or the server (`disallowedTools`, omitting `mcpServers`) also blocks the reads you need; `bypassPermissions` removes checks.
- Permission evaluation order: **hooks → deny → ask → mode → allow → `canUseTool`**. Auto-approved calls never reach `canUseTool`, so security checks go in a **hook**. 🔗 see 7.3.
- **Fail closed** on the security path: if the classifier times out or the check is unavailable, **hold** the action, queue it, notify an owner. Never "proceed and reconcile later", never fall back to model judgement. Headless agent → `dontAsk` mode denies anything that would prompt.
- **High-risk AI Recommendation** (legal, medical, finance, credit, insurance, housing, employment, education, healthcare access, public benefits, legal status): needs a **qualified human** who can change it, plus **disclosure** that AI was used. A stronger classifier does not satisfy it.
- **Rollout:** red-team with injected documents, stage the exposure, monitor security events, keep a rollback.

⚠️ **Exam trap:** "Degrade gracefully and publish anyway", "raise the other layer's strictness", or a purely technical fix for a policy duty.

🎓 **Tip:** If the check cannot run, the answer is no.

### 7.3 Claude Hooks

- A **hook** is your code on a lifecycle event. It is the **deterministic** control: the model has no say, so "I told it three times" scenarios → hook, not firmer prompt.
- **`PreToolUse`** runs before the tool: **exit code 2 blocks**, stderr text goes to Claude. Exit 0 = no objection (normal permission flow still applies). **Exit 1 or other = non-blocking error, action proceeds.** ✅ lesson; 📌 `onFailure: "block"` option is Oct 2026, lesson only.
- JSON form: `hookSpecificOutput` with `permissionDecision` = `allow`/`deny`/`ask`/`defer` + `permissionDecisionReason`. Precedence: deny > defer > ask > allow; exit 2 always wins.
- A hook **deny works even in `bypassPermissions`**. A hook `allow` does **not** override a deny/ask rule: hooks can tighten, not loosen.
- Other events: **`UserPromptSubmit`** (block a prompt before Claude sees it; secret still lands in local history), **`PostToolUse`** (runs after: audit or `updatedToolOutput` redaction, **cannot undo**).
- **Matcher:** only letters, digits, `_ - , |` and spaces = exact name(s); any other character = unanchored regex. `mcp__admin` matches nothing; `mcp__admin__.*` matches the whole server. Preporato adds `"if": "Bash(rm *)"` to narrow a hook. 📌 one source
- Limits: hooks check **observable actions** (tool + input), not intent. Async hooks and timed-out hooks **cannot block**. `disableAllHooks` exists (managed settings keep managed hooks). `prompt`/`agent` hook types use a model, so are **not deterministic**; use `command` for boundaries.
- 🔗 Hook configuration in Claude Code: 3.1. Hooks in the Agent SDK: 1.2.

⚠️ **Exam trap:** `PostToolUse` audit hook "restores/records" = detection, not prevention. Exit 1 does not block. `acceptEdits` mode removes prompts, it prevents nothing.

🎓 **Tip:** Exit 2 = stop. Anything else = go.

### 7.4 Identity, Secrets, and Key Management

- **Anything shipped to a client is public** (JS bundle, mobile app, desktop app). Obfuscation is not secrecy. Fix = a **backend proxy**: holds the key, authenticates the user, authorises requests, applies **per-user rate limits and quotas**. (Three benefits; wrong options give only the first.)
- Keys live in an **environment variable** (`ANTHROPIC_API_KEY`) or **secrets manager**, injected at run time. Never in code, prompts, logs, screenshots, or committed config. **One key per environment** (dev, staging, prod), each in its own **workspace**.
- **Admin keys** manage the organisation, never belong in an app; workspace keys call one workspace. **Rotate** on a schedule and right after exposure; expiry is fixed at creation and is not a substitute for hygiene.
- **Exposed key, in this order:** 1) **disable / delete / rotate it** (stops the attacker now), 2) remove it from git history, caches, CDN, screenshots, 3) fix the design (move calls server-side), 4) review logs for misuse.
- **Key types:** personal key (acts as one person; stops when they leave), service account key (shared or automated workloads), legacy workspace key. Production services use a **service account** or **Workload Identity Federation** (short-lived tokens via `POST /v1/oauth/token`, no static secret). 📌 details lesson-only.
- **Attribution:** one shared key = spike cannot be traced. Fix = **distinct key per service, own workspace**; then usage and cost reporting names the caller. Throttling, shorter expiry or extra logging do not give attribution.
- **Verify at the point of use:** authenticate once, authorise every privileged action; an agent carries the **caller's** authority, not a service account's. Org roles: user, claude_code_user, developer, billing, admin. 🔗 Practice exam: to let someone add and remove members in **one workspace only**, give a **workspace-scoped role** (for example `workspace_admin`) through the workspace members endpoint. Not an org admin or billing role, and Admin API keys are **not** "automatically scoped per workspace".

⚠️ **Exam trap:** every option is a real step; the question is the **order**. Server-side proxy and secrets manager are right but come **after** disabling the exposed key. A rate limit caps cost, not access.

🎓 **Tip:** Stop the key first, then fix the house.

---

## D8: Tools and MCPs — 10% (was 10.6%)

### 8.1 Tool Implementation

- The model sees only three things: tool **`name`**, **`description`**, **`input_schema`**. Wrong tool or wrong value → the info is missing from one of those. Fix it **there**, not with a bigger model, lower temperature, a router tool, or more tools.
- Description is "by far the most important factor". Include: what it does, **when to use it and when NOT to**, what each parameter means, limits (what it does *not* return). At least 3-4 sentences.
- Two overlapping tools → each description **names the other** and states the boundary (the when-not-to-use half is what people skip). Hard to state? Merge into one tool with a parameter.
- Schema: closed sets in `enum`, mandatory fields in `required`, format in the property description. `strict: true` → inputs match the schema exactly. `input_examples` → validated examples (worth it for nested/format-sensitive tools, not one-field lookups).
- **Failure = interface design.** Return `tool_result` with **`is_error: true`** and an actionable message (what failed, what to try next, valid format). Empty list or last-known value on failure → the model invents an answer. Longer timeouts and retries only make failure rarer; they don't change what the model receives.
- Return minimal, high-signal results (only fields the next decision needs, stable IDs); paginate/truncate and say what was left out. 🆕 Results carry `tool_use_id`; all parallel results go back in **one** user message after the full assistant turn.
- **Tool set:** few well-scoped tools beat one per endpoint (sprawl) or overlapping ones. Namespace by service (`github_list_prs`). Very large sets → tool search with `defer_loading` (keep the 3-5 most used loaded).

| | Client-side tool | Server-side tool |
|---|---|---|
| Runs where | **your** app/network, your credentials | Anthropic's infrastructure |
| Your job | run it, return `tool_result` | nothing: result arrives in the same turn (`server_tool_use`) |
| Reaches private systems | yes | **no** |
| Examples | your functions; Anthropic-defined schemas you execute (e.g. browser use, memory) | web search, web fetch, code execution |

- "Anthropic-provided" ≠ "Anthropic-executed". Don't assume where a tool runs unless the question says.
- **Anthropic-defined client tools** (for example `bash`, text editor) keep Anthropic's **fixed name and schema**: renaming one does not repurpose it. To reach a **private system**, use a **fully custom client tool**: Claude returns `stop_reason: "tool_use"`, your app runs it, you send back a `tool_result`. **Server tools** (web search, web fetch, code execution) run on Anthropic's infrastructure and **cannot reach your private database**; Anthropic gets no network access to it just because a tool is declared.
- **Claude Code file tools:** **Glob** finds files by **name pattern** (for example `**/*Dockerfile*`); **Grep** searches file **contents**; **Read** opens a file. Do not read a whole directory to filter by hand.
- **Approval** is decided per operation, enforced in the harness at dispatch: read-only → automatic; consequential/reversible → user confirm; dangerous/irreversible → second-person approval. **Unknown tools default to the strictest band.** Too many confirms → rubber-stamping. (Enforcement as a control: Domain 7.) MCP `readOnlyHint`/`destructiveHint` are untrusted hints from unvetted servers.
- Run independent read-only calls in parallel; side-effect calls one at a time. Skipped call still needs a `tool_result` with `is_error: true`.

⚠️ **Exam trap:** "add a third tool", "router tool", "bigger model", "tell the model in the prompt to be careful", "retry harder". All fail to fix a description/overlap problem. Dropping or swallowing a failed call hides it from the model.

🎓 **Tip:** Wrong tool → fix the words. Made-up data → fix the error.

### 8.2 MCP Server Development

- **MCP** = standard protocol: write a capability **once**, any client connects. Reason to use it is **reuse + ownership** (several apps, owning team maintains one integration), not capability: a custom tool could do the same job.
- **Host** (the AI app) creates one **client** per **server**. Your Claude app = client side; the program wrapping the system = server. Local/remote describes where it runs, not what it is.

| Primitive | Controlled by | Use for | Methods |
|---|---|---|---|
| **Tool** | the model | actions/lookups | `tools/list`, `tools/call` |
| **Resource** | the application | passive read-only data by URI (schema, docs, files) | `resources/list`, `resources/read` |
| **Prompt** | the user | reusable template, shown as slash command | `prompts/list`, `prompts/get` |

- Python SDK: `@mcp.tool()`, `@mcp.resource(uri)`, `@mcp.prompt()`.
- **Transport follows topology:** local, single user, child process → **stdio**. Remote, shared by many clients → **Streamable HTTP** (HTTP POST + optional SSE) with real auth (OAuth, bearer tokens). Remote server = a service you run (owner, availability, access control).
- 📉 The v1.0 guide says "stdio, sockets"; the current spec lists stdio + Streamable HTTP, sockets only as a custom transport. 📌 Old HTTP+SSE is deprecated.
- **stdio rule:** stdout is the protocol channel. A stray `print()` breaks it; log to **stderr** or a file.
- **Claude API MCP connector** (beta, `mcp_servers` + `mcp_toolset`): **tools only**, server must be **public over HTTP**; no local stdio, no prompts/resources (use SDK client helpers). Not on Bedrock.
- Team servers: committed project config, secrets from env variables (see Domain 3).

⚠️ **Exam trap:** making schema/template/reference data into **tools**; stdio for a shared capability; HTTP for one developer's local script; "a custom tool could do it" as the answer to an ownership/reuse question.

🎓 **Tip:** Model calls tools, app reads resources, user picks prompts.

### 8.3 Agentic Customization

- Four mechanisms; run the questions **in order** for each requirement: (1) does the platform already provide it? (2) must Claude **do** something in a system or **know** how to do something it can already do? (3) if doing: more than one app, or another team owns the system? (4) if knowing: procedural and only sometimes needed?

| Mechanism | What it is | Choose when |
|---|---|---|
| **Built-in tool** | Anthropic-provided (web search/fetch, code execution, browser...) | generic, public-web, sandbox needs. Cheapest. Does **not** reach your internal APIs |
| **Custom tool** | your function, your code runs it | one product/app only; needs a private system |
| **Skill** | `SKILL.md` + YAML frontmatter + optional files, loaded on demand | knowledge/procedure/conventions the model can already act on but does inconsistently |
| **MCP server** | separate server, any MCP client | same capability for **several** apps/surfaces, or independent ownership |

- Rule: **Skills change what the model knows, tools change what it can do, MCP = reuse across surfaces.** A Skill and a tool are not alternatives; one task often needs both (tool fetches the data, Skill shapes the report).
- Skill cost: **progressive disclosure**: metadata ~100 tokens always, body (<5k) on trigger, bundled files only when read. Description must say **what it does and when to use it**. `name` ≤64 chars, lowercase/digits/hyphens, no "anthropic"/"claude"; `description` ≤1024 chars.
- Skills on the API need the code execution tool + `container` `skills` (`skill_id`), no network access. Claude Code: `.claude/skills/`. Custom Skills do not sync across surfaces.
- Custom tool → MCP later is a relocation of the same implementation, not a rewrite.

⚠️ **Exam trap:** built-in fetch for an internal API; a Skill that "documents" a private DB (instructions give no access); pasting data into prompts (stale, wastes context); copying a procedure into every system prompt (drift); fine-tuning; MCP for a one-app integration. An answer giving every requirement the **same** mechanism is almost always wrong.

🎓 **Tip:** Do or know? Do → tool. Know → Skill. Shared → MCP.

---

## 🕵️ Fake-Option Detector: Real Names

> Some wrong options name a parameter, flag, file or function that **does not exist** (like a `file.scan()`). Check unfamiliar names against this list. 📌 This is a warning sign, not proof: the exam may mention a real feature these notes skip.

| Domain | Real names (each listed once, in the domain where it first appears) |
|---|---|
| **D1: Agents and Workflows** | `max_turns`, `maxTurns`, `max_budget_usd`, `maxBudgetUsd`, `ResultMessage`, `subtype`, `success`, `error_max_turns`, `error_max_budget_usd`, `error_during_execution`, `total_cost_usd`, `num_turns`, `session_id`, `resume`, `SessionStore`, `ClaudeAgentOptions`, `ClaudeSDKClient`, `query()`, `PreToolUse`, `HookMatcher`, `permissionDecision`, `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`, `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`, `CLAUDE_CODE_FORK_SUBAGENT`, `memory_20250818`, `/memories`, `stop_reason`, `tool_use`, `managed-agents-2026-04-01` (beta header), `AgentDefinition`, `tools`, `disallowedTools`, `allowedTools`, `Agent`, `background`, `async_launched`, `omitClaudeMd`, `isolation: worktree` |
| **D2: Applications and Integration** | `model`, `max_tokens`, `messages`, `system`, `tools`, `tool_choice` (`auto`, `any`, `tool`, `none`), `input_schema`, `tool_result`, `tool_use_id`, `stop_details`, `stop_sequence`, `end_turn`, `pause_turn`, `refusal`, `model_context_window_exceeded`, `usage`, `input_tokens`, `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`, `cache_control` (`ephemeral`, `ttl: "1h"`), `thinking` (`adaptive`, `enabled`, `budget_tokens`), `output_config` (`effort`, `format`), `redacted_thinking`, `signature`, `stream`, `message_start`, `content_block_start`, `content_block_delta`, `content_block_stop`, `message_delta`, `message_stop`, `ping`, `error`, `text_delta`, `input_json_delta`, `thinking_delta`, `signature_delta`, `client.messages.stream`, `client.messages.batches.create`, `custom_id`, `results_url`, `succeeded`, `errored`, `canceled`, `expired`, `file_id`, `document`, `image`, `retry-after`, `x-should-retry`, `anthropic-ratelimit-*`, `request_id`, `max_retries`, `invalid_request_error`, `authentication_error`, `billing_error`, `permission_error`, `not_found_error`, `conflict_error`, `request_too_large`, `rate_limit_error`, `api_error`, `timeout_error`, `overloaded_error`, `enforced_spend_limit_reached`, `CLAUDE.md`, `CLAUDE.local.md`, `.claude/settings.json`, `.claude/settings.local.json`, `apiKeyHelper`, `RPM`, `ITPM`, `OTPM`, `SigV4`, `citations_delta` |
| **D3: Claude Code** | `~/.claude/settings.json`, `.claude/rules/`, `.claude/skills/<name>/SKILL.md`, `.claude/commands/`, `.claude/agents/`, `.claude-plugin/plugin.json`, `.mcp.json`, `claude -p`, `--print`, `--continue`, `-c`, `--resume`, `--fork-session`, `--output-format text\|json\|stream-json`, `--include-partial-messages`, `--verbose`, `--json-schema`, `--permission-mode`, `--allowedTools`, `--bare`, `--dangerously-skip-permissions`, `/init`, `/clear`, `/compact`, `/context`, `/memory`, `/resume`, `/branch`, `/permissions`, `/model`, `/agents`, `/hooks`, `/mcp`, `/plugin`, `permissions.allow\|ask\|deny\|defaultMode`, `acceptEdits`, `dontAsk`, `bypassPermissions`, `disableAutoMode`, `availableModels`, `enforceAvailableModels`, `claudeMdExcludes`, `autoMemoryEnabled`, `enabledPlugins`, `extraKnownMarketplaces`, `$ARGUMENTS`, `opusplan`, `/effort`, `--effort`, `CLAUDE_CODE_EFFORT_LEVEL`, `ANTHROPIC_MODEL`, `--model`, `ANTHROPIC_DEFAULT_MODEL`, `modelSettings`, `effortLevel`, `maxEffortLevel`, `xhigh`, `ultracode`, `--effort ultracode` |
| **D4: Eval, Testing, and Debugging** | `event: error`, `is_error`, `RateLimitError`, `BadRequestError`, `APIStatusError`, `APIConnectionError`, `output_config.format`, `strict: true` |
| **D5: Model Selection and Optimization** | `cache_creation`, `ephemeral_5m_input_tokens`, `ephemeral_1h_input_tokens`, `{"type": "ephemeral"}`, `ttl: "1h"`, `stop_reason: "model_context_window_exceeded"`, `/v1/messages/count_tokens`, `output_config.effort`, `thinking: {"type": "adaptive"}`, `budget_tokens`, `speed: "fast"`, `temperature`, `top_p`, `top_k`, `anthropic-version`, `ANTHROPIC_API_KEY`, `timeout`, `AsyncAnthropic`, `_request_id`, `has_more`, `after_id`, `stream: true`, `AuthenticationError` |
| **D6: Prompt and Context Engineering** | `type: json_schema`, `client.messages.parse()`, `parsed_output`, `additionalProperties: false`, `citations: {"enabled": true}`, `cited_text`, `context_management`, `applied_edits`, `clear_tool_uses_20250919`, `clear_thinking_20251015`, `compact_20260112`, `compaction`, `usage.iterations`, `metadata.user_id` |
| **D7: Security and Safety** | `PostToolUse`, `UserPromptSubmit`, `hookSpecificOutput`, `permissionDecisionReason`, `updatedToolOutput`, `onFailure`, `disableAllHooks`, `$CLAUDE_PROJECT_DIR`, `command`, `http`, `mcp_tool`, `prompt`, `agent`, `disallowed_tools`, `disallowedTools`, `allowed_tools`, `permissionMode` (`default`, `dontAsk`, `acceptEdits`, `bypassPermissions`), `canUseTool`, `Bash(rm *)`, `allowed_domains`, `blocked_domains`, `max_uses`, `sk-ant-api...`, `sk-ant-admin...`, `x-api-key`, `POST /v1/oauth/token`, `workspace:inference`, `status`, `inactive`, `archived`, `workspace_admin` |
| **D8: Tools and MCPs** | `name`, `description`, `strict`, `input_examples`, `server_tool_use`, `defer_loading`, `allowed_callers`, `search_result`, `readOnlyHint`, `destructiveHint`, `tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list`, `prompts/get`, `stdio`, `Streamable HTTP`, `mcp_servers`, `mcp_toolset`, `mcp_tool_use`, `mcp_tool_result`, `outputSchema`, `structuredContent`, `SKILL.md`, `skill_id`, `container`, `.claude/skills/`, `browser_toolset_20260801`, `Glob`, `Grep`, `Read` |

**Seen as fake in the lessons:** `max_iterations`, `budget_limit`, `turn_cap` (agent run limits) · `--headless`, `--stream`, `--auto` (Claude Code flags) · a **websocket** connection to the Claude API (the API has none; websockets are for browser ↔ your own server).

## ⏱️ Exam-Day Notes

> 🔗 My suggestions, not from the exam guide.

- **70 questions in 120 minutes ≈ 1.7 min each** (10 are unscored and not marked, so treat all as scored). Through 6 Dec: 53 questions, ≈ 2.3 min each.
- **Read how many answers to select** (multiple-response items).
- **Never leave a question blank.** An unanswered question scores 0. With 10 minutes left, guess every remaining one. (Practice run: 12 of 25 unanswered = 257/1000.)
- **Do not stop to look things up or ask for help mid-exam.** Flag it, answer, review at the end.
- **"Select 3" questions:** judge every statement **true or false on its own**. A wrong statement is usually a true one with **one detail flipped**, often an **exception** (for example "`max` is saved like the other levels" is false: `max` is session-only).
- **Read the last line first**, then look for the one detail the scenario stresses (for example "but does **not** set `enforceAvailableModels`").
- **Say the question in one simple sentence in your own words** (for example "the output is too big for the chat; what keeps it out?"). If you can't, reread only the last two lines of the scenario.
- **Name the symptom in a few words** while reading ("strict structure" → output constraints; "typical patterns" → context degradation), and **guess the fix before you read the options**.
- **Cross out by type** (🔗 pattern from practice questions, not an official rule): **more of the same** (bigger window, more files, higher temperature) · **try harder** ("add instructions to be consistent") · **throw it away** (restart, skip the step) · **wrong place** (moving rules out of `system`) · **invented names** · absolute words ("always", "automatically"). The right answer usually **changes the design** (schema, file outside the chat, separate context).
- If you are stuck after about 90 seconds, pick your best guess, flag it, and move on.
