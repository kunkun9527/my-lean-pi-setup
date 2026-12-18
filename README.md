<div align="center">

# My Lean Pi Setup

**Your Pi, batteries included. Same power, less drain.**

Lean versions of 4 popular Pi extensions, long-context management, and an `AGENTS.md` template.<br>
Same features, same quality, a fraction of the always-on context.

[简体中文](README.zh-CN.md)

<br>

<img src="benchmarks/chart.svg" alt="Always-on context at startup: lean versions versus pinned upstream, plus the two long-context extensions" width="800">

</div>

## Why

This is the [Pi coding agent](https://github.com/earendil-works/pi) setup I use every day. The goal is simple: send less useless context with every request. Fewer tokens means lower cost, and the model can focus on what matters, so it works smarter. The repo has four parts:

* **Lean versions of 4 popular extensions**: same features, much shorter tool prompts.
* **Long-context management**: [pi-context-logbook](#pi-context-logbook), my own extension, or [billion-context-pi-lean](#billion-context-pi-lean); pick one.
* **2 companion tools**: for the base prompt and seeing where tokens go.
* **An `AGENTS.md` template**.

## Getting started

1. Install [`pi-context-view`](#pi-context-view) and check your current token usage so you have a baseline:

   ```bash
   pi install npm:pi-context-view
   ```

2. Shorten Pi's own base prompt with [`pi-docs-slim`](#pi-docs-slim). This one trims Pi itself, not an extension:

   ```bash
   pi install npm:@ssk_dev/pi-docs-slim
   ```

3. Install the [lean extensions](#lean-extensions) you need:

   ```bash
   pi install npm:@ssk_dev/pi-subagents-lean
   pi install npm:@ssk_dev/pi-web-access-lean
   pi install npm:@ssk_dev/rpiv-ask-user-question-lean
   pi install npm:@ssk_dev/rpiv-todo-lean
   ```

4. For long sessions, install one [long-context extension](#long-context-management):

   ```bash
   pi install npm:pi-context-logbook    # or billion-context-pi-lean
   ```

5. Measure again with `pi-context-view` to see what you saved.

Keep in mind:

* Configuration details live in each repo's README.
* Install either the original extension or its lean version, not both; loading both registers the same tools twice.

## Companion tools

| Area | Tool | What it does |
| --- | --- | --- |
| Usage view | [pi-context-view](#pi-context-view) | Shows how many tokens each part uses |
| Base prompt | [pi-docs-slim](#pi-docs-slim) | Drops the built-in documentation guidance, ~1,400 chars (~350 tokens) per request |

### pi-context-view

[pi-context-view](https://github.com/dimk90/pi-context-view) shows where your tokens go: base prompt, tools, extensions, and messages. It only measures; it doesn't compress anything.

```bash
pi install npm:pi-context-view
```

### pi-docs-slim

[pi-docs-slim](https://github.com/kunkun9527/pi-docs-slim) makes Pi's built-in documentation guidance load only when needed (ask with `/pi`), so the base prompt gets shorter. That guidance is a `<docs>` block of about 1,400 characters (~350 tokens) sent with every request; on a bare system prompt, removing it takes 2,561 characters down to 1,153 (−55%). It trims Pi's own prompt rather than an extension's, so it isn't counted in the extension benchmark; see [its README](https://github.com/kunkun9527/pi-docs-slim#how-much-it-saves) for how it was measured. It's my fork of Rob Zolkos's [pi-slim](https://github.com/robzolkos/pi-slim), updated to work on Pi 0.87.1; the original no longer removes the docs there.

```bash
pi install npm:@ssk_dev/pi-docs-slim
```

## Lean extensions

Many great Pi extensions ship long tool descriptions that get sent with every request, eating tokens before the conversation even starts. The lean versions mainly change what the model sees: tool schemas, descriptions, and injected prompts are cut down to what's actually needed.

| Extension | What it does | What was trimmed |
| --- | --- | --- |
| [pi-subagents-lean](https://github.com/kunkun9527/pi-subagents-lean) | Hands tasks to subagents that can run in the background and be redirected mid-task | Start, fetch results, and redirect merged into one `subagent` tool; agent discovery and lifecycle kept |
| [pi-web-access-lean](https://github.com/kunkun9527/pi-web-access-lean) | Searches the web, checks claims, fetches pages, pages through long results | Four tools merged into one `web_access`; advanced options in on-demand help |
| [rpiv-ask-user-question-lean](https://github.com/kunkun9527/rpiv-ask-user-question-lean) | Asks multiple-choice questions when a requirement or decision is unclear | Repeated wording removed; question UI and option validation unchanged |
| [rpiv-todo-lean](https://github.com/kunkun9527/rpiv-todo-lean) | Breaks work into tasks, tracks dependencies and progress | Shorter, flatter schema; no task features dropped |

billion-context-pi-lean is also a lean version, but it is compared with pi-context-logbook under [Long-context management](#long-context-management).

### Context used at startup

<!-- token-benchmark:aggregate:start -->
Together, the 4 Lean extensions cut the always-on context the model reads every turn by **11,667 tokens (92.1%)** versus their pinned upstream versions; the chart is [at the top](#my-lean-pi-setup).

<details>
<summary>Per-extension numbers and methodology</summary>

| Extension | Lean | Pinned upstream | Saved | Reduction |
| --- | ---: | ---: | ---: | ---: |
| `pi-web-access-lean` | **153** | 1,161 | 1,008 | **86.8%** |
| `rpiv-ask-user-question-lean` | **220** | 1,258 | 1,038 | **82.5%** |
| `rpiv-todo-lean` | **354** | 1,303 | 949 | **72.8%** |
| `pi-subagents-lean` | **275** | 8,947 | 8,672 | **96.9%** |
| **Total** | **1,002** | **12,669** | **11,667** | **92.1%** |

- Measured with Pi `1.4.0` and the repository's `npm run benchmark`.
- Each variant runs in its own temporary process with an empty working directory, home and Pi agent directory.
- Built-in tools, skills, context files, session history, user messages, other extensions, runtime UI and slash commands are not counted; system-prompt and message additions from `before_agent_start` are.
- Tokens are estimated as `ceil(characters / 4)`, not billed tokens. Upstream versions are the ones each Lean package pins, checked against the lockfile and the installed package.

</details>
<!-- token-benchmark:aggregate:end -->

## Long-context management

These extensions keep a long session (say, one running for days and adding up to billions of tokens) within a set context range: even on a 1M-window model, context stays around 200k or less, so the model stays in its smart zone and avoids context rot (the longer the context, the more the model overlooks or misremembers earlier content).

By default I now use **pi-context-logbook**; **billion-context-pi-lean** is still maintained and remains a good alternative. **Pick one and install only one**: both take over Pi's compaction and would overwrite each other.

I compact at 150k–200k. Replaying my own sessions at Opus 5.5 prices, the cheapest point is about 95k, but it compacts too often; 150k–200k costs only 10%–21% more with 57%–72% fewer compactions, while running up to 1M costs 175% more. See [the cost math](docs/long-context.md).

| | pi-context-logbook | billion-context-pi-lean |
| --- | --- | --- |
| When it compacts | At a context size you set (default 200K) | When enough old, compressible content piles up (Nudge interval, default 50K; about 150k total in my sessions) |
| Who decides, who writes | The extension decides on its own; notes are written in the background by the main model or a cheaper model you pick | The main model calls `compress` and picks the ranges; the main model or a cheap summary model writes the summary |
| Getting originals back | `recall` searches the originals (Chinese included) or fetches them by message number; they never leave the session | `decompress` restores the original content into context |
| Cache after compaction | Notes are append-only; 85–88% cache hits on the first request after a compaction (measured) | Cache-friendly |

Always-on context each one adds to every request:

<!-- token-benchmark:context:start -->
| Extension | Always-on per request | Breakdown | Reference |
| --- | ---: | --- | --- |
| `pi-context-logbook` | **234** | `recall` (234) | original design, no upstream |
| `billion-context-pi-lean` | **503** | `compress` (231) + `acp_context` (87) + prompt additions (185) | upstream `billion-context-pi@0.1.83`: 8,670 |

<sub>Measured like [the lean extensions](#context-used-at-startup): Pi 1.4.0, tokens estimated as `ceil(characters / 4)`.</sub>
<!-- token-benchmark:context:end -->

### pi-context-logbook

[pi-context-logbook](https://github.com/kunkun9527/pi-context-logbook) is my own extension. Maintaining billion-context-pi-lean taught me what long sessions need; this is a redesign built on Pi's own compaction. Older messages become notes, written in the background, and the original messages are never lost.

**Why it's now my default:**

* **Compaction doesn't interrupt work.** Notes are written in the background while you and the model keep going, then switched in when Pi is idle or between two steps of a run. The model never spends a turn deciding what to compress.
* **The prompt cache stays warm.** Notes are only appended, behind a fixed opening, so everything before the newest notes is unchanged. Measured: 85–88% cache hits on the first request after a compaction, versus 26–39% with notes placed first ([test log](https://github.com/kunkun9527/pi-context-logbook/blob/master/docs/VERIFY.md)).
* **Nothing is lost.** Every original message stays in the session. Each note cites message numbers, and `recall` searches the originals (Chinese included) or fetches them by number.
* **In range out of the box.** It compacts at 200K by default, inside the 150k–200k range above, with a backstop at 500K. No tuning needed.
* **A cheap model can write the notes.** The main model writes them by default; pick a cheaper one in `/ctx-settings`.
* **Light and easy to undo.** One always-on tool, `recall`. It changes no Pi setting; remove it and Pi's own compaction comes back.

Trade-offs: every compaction is one model call, and it is new: its real-session tests used Claude Haiku 5.5 as the notes model.

<details>
<summary><b>Setup</b>: install, check it's loaded, optionally pick a cheaper notes model</summary>

1. Install: `pi install npm:pi-context-logbook` (needs Pi 1.2.0 or later).
2. Start Pi (or run `/reload`) and run `/ctx-status`: a first line starting with `compaction: on` means it's loaded.
3. Optional: pick a cheaper notes model in `/ctx-settings`.

Don't enable it together with billion-context-pi-lean or pi-blackhole. Other options: its [README](https://github.com/kunkun9527/pi-context-logbook#readme); the design, with diagrams: [How it works](https://github.com/kunkun9527/pi-context-logbook/blob/master/docs/HOW-IT-WORKS.md).

</details>

### billion-context-pi-lean

[billion-context-pi-lean](https://github.com/kunkun9527/billion-context-pi-lean) turns older conversation into summaries and brings details back when you need them. The model decides when and what to compress, instead of everything getting cut off at a hard limit. Most useful for long sessions and models with small context windows.

**When to choose it instead of pi-context-logbook:**

* You want the model itself to decide when and what to compress.
* You want originals restored straight into context (`decompress`) rather than fetched on demand.

It nudges the model to compress once enough old, compressible content has piled up (Nudge interval, default 50K). That is not the total context: in my sessions the default compacts at about 150k and the 70K I use at about 185k, so it stays in range with little or no tuning.

**I recommend my fork over the official version.** It is based on [billion-context-pi](https://github.com/ranxianglei/billion-context-pi) v0.1.83 and focuses on runtime stability and spending fewer tokens:

* **Always-on context: 503 tokens**, 94.2% fewer than upstream's default (8,670) and 89.7% fewer than its `lean` prompt pack (4,877). Part of the gap is upstream's sub-agent tools, which the fork removed; see the [benchmark](https://github.com/kunkun9527/billion-context-pi-lean#context-footprint-benchmark).
* **A cheap model can write the summaries.** The main model only picks ranges, and the rules in each compression nudge drop from about 1,460 tokens to about 220.
* **Upstream bugs fixed**, such as emergency truncation never reaching the request and concurrent state saves failing.

<details>
<summary><b>Setup</b>: install, optionally pick a summary model</summary>

1. Install: `pi install npm:billion-context-pi-lean`.
2. Optional: pick a cheap summary model with `/acp compact <provider/model>`; it is saved as `compressionModelId` in `~/.pi/acp.json`. Without one, the main model writes summaries, as upstream does.
3. Start a new session for it to take effect.

Don't install it together with `billion-context-pi` or `billion-context`: tools and hooks would register twice. Sub-agent delegation is removed, so use a separate sub-agent extension such as [pi-subagents-lean](#lean-extensions). Other options: the fork's [README](https://github.com/kunkun9527/billion-context-pi-lean#configuration).

</details>

> My earlier lean prompts were adopted upstream as its built-in `lean` prompt pack (see [issue #4](https://github.com/kunkun9527/billion-context-pi-lean/issues/4)). If you prefer the official version, install `npm:billion-context-pi` and set `"compress": { "promptPack": "lean" }` in `acp.json`.

### pi-blackhole

No longer my first choice; kept for reference.

<details>
<summary><b>pi-blackhole</b>: rule-based compaction with background memory. When to choose it, setup, Chinese fork</summary>

[pi-blackhole](https://github.com/k0valik/pi-blackhole) replaces Pi's built-in `/compact` with algorithmic compaction: it extracts structured information from older turns without calling a model. It also has observational memory: background workers keep recording key facts and decisions, which are carried into each compaction.

**When to choose it** (over the two above):

* You want compaction itself to cost no model tokens: it extracts goals, files, commits, preferences, etc. by rule, without calling a model.
* You want background memory that keeps recording key facts and decisions as you go.
* You have a cheap model for its workers (e.g. GPT Luna, or a local model), and don't mind re-caching the prefix after each compaction: the extracted info and memory form a new prefix, though a small one.

Its `recall` searches the raw session log and returns snippets on demand. Its default threshold is looser than the 150k–200k above, so lower it (step 3 below).

<details>
<summary><b>Setup</b>: install, give memory a cheap model, lower the compaction threshold</summary>

1. Install: `pi install npm:pi-blackhole`. If you have standalone `pi-vcc` or `pi-observational-memory` installed, remove them first.
2. **Recommended: point the memory workers at a cheap model.** In `~/.pi/agent/pi-blackhole/pi-blackhole-config.json`:

   ```json
   {
     "observerModel":  { "provider": "...", "id": "..." },
     "reflectorModel": { "provider": "...", "id": "..." },
     "dropperModel":   { "provider": "...", "id": "..." }
   }
   ```

   I'd suggest doing this: without it, the workers fall back to your main model by default and you pay main-model prices. To rule that out entirely, also set `"sessionFallback": false`, so memory is skipped when no cheap model is available. You can also configure it in `/blackhole settings`; see upstream [CONFIG.md](https://github.com/k0valik/pi-blackhole/blob/main/docs/CONFIG.md).
3. **Recommended: lower the compaction threshold.** By default, a 1M window isn't compacted until it's 40% full (about 419k). This is the curve I use, which keeps 1M models around 200k; add it to the same config file:

   ```json
   {
     "compactAfterPreset": "smart-zone",
     "compactAfterPresets": {
       "smart-zone": [
         { "window": 131072,  "ratio": 0.8 },
         { "window": 272000,  "ratio": 0.7 },
         { "window": 1000000, "ratio": 0.175 }
       ]
     }
   }
   ```

   `ratio` is the fraction of the window at which compaction fires. Between points it changes linearly; past the last point it stays constant. For example, a 128k window compacts at about 102k, 272k at about 190k, and 1M at about 175k.
4. `/reload` or restart Pi.

By default, compaction keeps only your latest message and what follows it; earlier details come back through the summary, memory, and `recall`.

</details>

<details>
<summary><b>Non-English users</b>: experimental fork with better Chinese support</summary>

Upstream's support for Chinese and other non-English text is limited (token estimates run low, and `recall` struggles with Chinese keywords). I maintain a [fork with better Chinese support](https://github.com/kunkun9527/pi-blackhole). **It's still highly experimental.** To try it:

```bash
pi install git:github.com/kunkun9527/pi-blackhole
```

Installing from git requires `"npmCommand": ["npm"]` in `~/.pi/agent/settings.json`. Install either upstream or the fork, not both.

</details>

</details>

## AGENTS.md template

This repo includes the `AGENTS.md` I use, in [English](agents/en/AGENTS.md) and [简体中文](agents/zh-CN/AGENTS.md).

* **Where to put it**: `~/.pi/agent/AGENTS.md` for global rules, or `AGENTS.md` in a project root (or a parent directory). Pi reads it automatically at startup.
* **Install the skills first**: the requirement-alignment rule uses the `grilling` skill from [mattpocock/skills](https://github.com/mattpocock/skills). Install with `npx skills@latest add mattpocock/skills`.
* **Adjust the subagent section**: `Subagents Delegation` is written for a subagent extension and only covers upstream's standard types (`Explore`, `Plan`, `general-purpose`). Change it to fit your workflow, or delete it if you don't use a subagent extension.
* **Where the rules come from**: trimmed down from [i-have-adhd](https://github.com/ayghri/i-have-adhd) (lead with the result, end with a next step, skip small talk) and [ponytail](https://github.com/DietrichGebert/ponytail) (avoid over-engineering; stop at the first option that's enough).

---

## How it works, and making your own

The trimming comes down to three methods:

1. **Shorter descriptions**: say each thing once; don't repeat types, enums, or lengths the schema already expresses; drop UI notes meant for humans and aggressive MUST-style wording. Let code handle what code can, such as filling in a missing parameter when the guess can't be wrong.
2. **Merge tools**: combine several tools into one with an `op` parameter, and move rarely used options behind `op: help`.
3. **Keep the tool list fixed for the session**: tool definitions sit at the front of the request, so adding or removing tools mid-session invalidates the whole prompt cache. That's why `pi-web-access-lean` blocks upstream's `web_enable`.

For the reasoning, before/after examples, and what Anthropic says about it, see the article: [English (dev.to)](https://dev.to/shengkai_su/cut-91-of-your-tool-prompts-a-practical-guide-for-pi-agent-users-and-extension-authors-4jo9) · [中文（知乎）](https://zhuanlan.zhihu.com/p/2087689382069383746). To make a lean version of another extension, hand [these two prompts](docs/make-your-own-lean.md) to your agent: one to build it, one to keep it in sync with upstream.

## Maintenance and measuring

When upstream releases a new version, check what changed and whether it breaks the API or schema, bump the dependency and adjust the adapter if needed, then run the tests and re-measure tokens.

<details>
<summary><b>Benchmark commands</b></summary>

The benchmark script runs each lean version and its pinned upstream version in their own isolated, temporary Pi process:

```bash
npm run benchmark          # measure, show what changed, update the JSON, charts, and README numbers
npm run benchmark:report   # measure and print only; no files change
npm run benchmark:check    # check that the results and READMEs are up to date
```

Results are saved to `benchmarks/results.json`, and the charts are regenerated as `benchmarks/chart.svg` and `benchmarks/chart.zh-CN.svg`. In the READMEs the script only edits text between the `token-benchmark` markers, and it leaves files alone if the numbers haven't changed.

</details>

## Further reading

* [Why compact at 150k–200k](docs/long-context.md): Opus 5.5 cost math, a replay of real sessions, and cost versus compaction frequency.
* [Tools I dropped after measuring](docs/retired-tools.md): why RTK and Headroom are no longer recommended, with measurements.

## License and credits

Every project mentioned here keeps its own license, authorship, and terms. Each lean version credits its upstream project in its repo and npm package metadata.
