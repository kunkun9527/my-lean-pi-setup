<div align="center">

# 我的 Pi 精简配置

**给 Pi 装上电池，能耗更低，干活一样好。**

4 个常用 Pi 扩展的精简版、长上下文管理，外加一份 `AGENTS.md` 规则模板。<br>
功能和效果不变，常驻上下文只剩一小部分。

[English](README.md)

<br>

<img src="benchmarks/chart.zh-CN.svg" alt="启动时的常驻上下文：精简版与锁定上游对比，以及两个长上下文扩展" width="800">

</div>

## 为什么做这个

这是我自己在用的 [Pi coding agent](https://github.com/earendil-works/pi) 配置，目标是让每次请求少带点没用的上下文。这样 token 更少、成本更低，模型也能把注意力放在真正重要的内容上，表现更聪明。仓库里有四样东西：

* **4 个常用扩展的精简版**：功能不变，工具说明短得多。
* **长上下文管理**：我自己写的 [pi-context-logbook](#pi-context-logbook)，或 [billion-context-pi-lean](#billion-context-pi-lean)，二选一。
* **2 个搭配使用的组件**：分别负责基础 Prompt 和用量查看。
* **一份 `AGENTS.md` 规则模板**。

## 快速开始

1. 装 [`pi-context-view`](#pi-context-view)，看一下现在的 token 占用，作为对比基准：

   ```bash
   pi install npm:pi-context-view
   ```

2. 用 [`pi-docs-slim`](#pi-docs-slim) 缩短 Pi 自带的基础 Prompt。它精简的是 Pi 本身，不是扩展：

   ```bash
   pi install npm:@ssk_dev/pi-docs-slim
   ```

3. 安装你需要的 [lean 版扩展](#精简版扩展)：

   ```bash
   pi install npm:@ssk_dev/pi-subagents-lean
   pi install npm:@ssk_dev/pi-web-access-lean
   pi install npm:@ssk_dev/rpiv-ask-user-question-lean
   pi install npm:@ssk_dev/rpiv-todo-lean
   ```

4. 会话长的话，装一个[长上下文扩展](#长上下文管理)：

   ```bash
   pi install npm:pi-context-logbook    # 或 billion-context-pi-lean
   ```

5. 再用 `pi-context-view` 测一次，看省了多少。

注意：

* 配置细节看各个仓库的 README。
* 原版扩展和它的精简版只能装一个，同时装会重复注册工具。

## 搭配使用的组件

| 管哪部分 | 组件 | 做什么 |
| --- | --- | --- |
| 查看用量 | [pi-context-view](#pi-context-view) | 看各部分分别占多少 token |
| 基础 Prompt | [pi-docs-slim](#pi-docs-slim) | 去掉默认附带的文档说明，每条请求少约 1,400 字符（约 350 tokens） |

### pi-context-view

[pi-context-view](https://github.com/dimk90/pi-context-view) 用来查看 token 都花在哪：基础 Prompt、工具、扩展、对话各占多少。它只负责看，不负责压缩。

```bash
pi install npm:pi-context-view
```

### pi-docs-slim

[pi-docs-slim](https://github.com/kunkun9527/pi-docs-slim) 让 Pi 默认附带的文档说明改成需要时才加载（用 `/pi` 提问），基础 Prompt 因此变短。这段说明是一个约 1,400 字符（约 350 tokens）的 `<docs>` 块，每条请求都会带上；在一个裸系统提示词上，去掉它后从 2,561 字符降到 1,153 字符（−55%）。它精简的是 Pi 自己的提示词而不是扩展，所以不计入扩展的基准；测量方式见[它的 README](https://github.com/kunkun9527/pi-docs-slim/blob/main/README.zh-CN.md#能省多少)。它 fork 自 Rob Zolkos 的 [pi-slim](https://github.com/robzolkos/pi-slim)，改成能在 Pi 0.87.1 上用；原版在这个版本上已经去不掉文档说明了。

```bash
pi install npm:@ssk_dev/pi-docs-slim
```

## 精简版扩展

不少好用的 Pi 扩展会带很长的工具说明，每次请求都要发一遍，对话还没开始就占掉不少 token。精简版主要改模型看到的那部分：把工具的 Schema、说明和注入的提示词缩短到够用为止。

| 扩展 | 做什么 | 精简了什么 |
| --- | --- | --- |
| [pi-subagents-lean](https://github.com/kunkun9527/pi-subagents-lean) | 把任务交给子代理，支持后台运行和中途调整方向 | 启动、取结果、调整方向合成一个 `subagent` 工具；代理发现和生命周期管理保留 |
| [pi-web-access-lean](https://github.com/kunkun9527/pi-web-access-lean) | 搜索网页、核实说法、抓取页面，长结果可分页 | 4 个工具合成一个 `web_access`，高级参数要用时再查帮助 |
| [rpiv-ask-user-question-lean](https://github.com/kunkun9527/rpiv-ask-user-question-lean) | 需求或决定不明确时，用选择题问用户 | 删掉说明里重复的话；提问界面和选项校验没动 |
| [rpiv-todo-lean](https://github.com/kunkun9527/rpiv-todo-lean) | 拆任务、记依赖、跟进度 | 换成更短、更平的 Schema；功能一个没少 |

billion-context-pi-lean 也是精简版，但它放在[长上下文管理](#长上下文管理)里，和 pi-context-logbook 一起对比。

### 启动时的上下文占用

<!-- token-benchmark:aggregate:start -->
4 个精简版合计，模型每轮都要读的常驻上下文比锁定的上游版本少 **11,667 tokens（92.1%）**，对比图见[开头](#我的-pi-精简配置)。

<details>
<summary>逐项数字和测量方式</summary>

| 扩展 | 精简版 | 锁定上游 | 少 | 降幅 |
| --- | ---: | ---: | ---: | ---: |
| `pi-web-access-lean` | **153** | 1,161 | 1,008 | **86.8%** |
| `rpiv-ask-user-question-lean` | **220** | 1,258 | 1,038 | **82.5%** |
| `rpiv-todo-lean` | **354** | 1,303 | 949 | **72.8%** |
| `pi-subagents-lean` | **275** | 8,947 | 8,672 | **96.9%** |
| **合计** | **1,002** | **12,669** | **11,667** | **92.1%** |

- 用 Pi `1.4.0` 和仓库里的 `npm run benchmark` 测量。
- 每个版本在独立的临时进程里测，工作目录、Home 和 Pi Agent 目录都是空的。
- 不计内置工具、Skills、上下文文件、会话历史、用户消息、其他扩展、运行时 UI 和 Slash Commands；计入 `before_agent_start` 注入的系统提示和消息。
- Token 按 `ceil(字符数 / 4)` 估算，不是实际计费值。上游版本是各精简包锁定的版本，已对照 lockfile 和已安装的包核对。

</details>
<!-- token-benchmark:aggregate:end -->

## 长上下文管理

这类扩展负责把长会话（比如一个会话连续跑好几天，累计几十亿 tokens）的上下文控制在一定范围内：比如 1M 窗口的模型，上下文也不超过 200k 左右，让模型一直待在表现最好的区间（smart zone），避免 context rot（上下文越长，模型越容易忽略或记错前面的内容）。

我现在默认用 **pi-context-logbook**；**billion-context-pi-lean** 仍在维护，依然是不错的备选。**二选一，只装一个**：两个都会接管 Pi 的压缩，同时装会互相覆盖。

压缩点我设在 150k–200k。按 Opus 5.5 的价格回放我自己的会话，成本最低的点在 95k 左右，但压缩太勤；150k–200k 只贵 10%–21%，压缩次数少 57%–72%；一直跑到 1M 要贵 175%。推导见[成本怎么算](docs/long-context.zh-CN.md)。

| | pi-context-logbook | billion-context-pi-lean |
| --- | --- | --- |
| 什么时候压缩 | 上下文到你设的大小（默认 200K） | 可压缩的旧内容攒够一定量（Nudge interval，默认 50K；在我的会话里约等于总量 150k） |
| 谁决定、谁来写 | 扩展自己决定；笔记在后台由主模型或你指定的便宜模型写 | 主模型调用 `compress` 选范围；摘要由主模型或便宜的摘要模型写 |
| 找回原文 | `recall` 搜索原文（支持中文）或按消息编号取回；原文始终留在会话里 | `decompress` 把原文还原回上下文 |
| 压缩后的缓存 | 笔记只追加；压缩后第一次请求缓存命中 85%–88%（实测） | 对缓存友好 |

每次请求固定多带的上下文：

<!-- token-benchmark:context:start -->
| 扩展 | 每次请求固定多带 | 构成 | 对照 |
| --- | ---: | --- | --- |
| `pi-context-logbook` | **234** | `recall` (234) | 全新设计，没有上游 |
| `billion-context-pi-lean` | **503** | `compress` (231) + `acp_context` (87) + 提示词注入 (185) | 上游 `billion-context-pi@0.1.83` 为 8,670 |

<sub>测量方式同[精简版扩展](#启动时的上下文占用)：Pi 1.4.0，Token 按 `ceil(字符数 / 4)` 估算。</sub>
<!-- token-benchmark:context:end -->

### pi-context-logbook

[pi-context-logbook](https://github.com/kunkun9527/pi-context-logbook/blob/master/README_zh-CN.md) 是我自己写的扩展。维护 billion-context-pi-lean 的这段时间，让我弄清了长会话真正需要什么，于是基于 Pi 自带的压缩重新设计了一个：较早的消息在后台写成笔记，原始消息永远不会丢。

**为什么现在默认用它：**

* **压缩不打断工作。** 笔记在后台写，你和模型照常干活；写好后在 Pi 空闲时、或一次运行的两步之间换上。模型不用花一轮去决定压什么。
* **缓存一直热着。** 笔记只追加，前面放一段固定开场，最新笔记之前的内容都不变。实测：压缩后第一次请求的缓存命中率 85%–88%，笔记放在最前时只有 26%–39%（[测试记录](https://github.com/kunkun9527/pi-context-logbook/blob/master/docs/VERIFY.md)，英文）。
* **原文不丢。** 每条原始消息都留在会话里。笔记里每一条都标了消息编号，`recall` 能搜索原文（支持中文），也能按编号取回。
* **开箱就在合适的范围。** 默认 200K 压缩，正好落在上面说的 150k–200k 之间，另有 500K 兜底，不用调。
* **笔记可以交给便宜模型写。** 默认由主模型写；在 `/ctx-settings` 里可以换成更便宜的模型。
* **轻，也容易撤回。** 常驻的只有一个 `recall` 工具。它不改 Pi 的任何设置，卸掉后 Pi 自带的压缩就回来了。

代价：每次压缩要调用一次模型；它也比较新，真实会话测试用的笔记模型是 Claude Haiku 5.5。

<details>
<summary><b>配置方法</b>：安装、确认已加载，可选指定更便宜的笔记模型</summary>

1. 安装：`pi install npm:pi-context-logbook`（需要 Pi 1.2.0 或更新）。
2. 启动 Pi（或执行 `/reload`），运行 `/ctx-status`：第一行以 `compaction: on` 开头，说明已经加载。
3. 可选：在 `/ctx-settings` 里指定更便宜的笔记模型。

不要和 billion-context-pi-lean 或 pi-blackhole 同时启用。其他配置见它的 [README](https://github.com/kunkun9527/pi-context-logbook/blob/master/README_zh-CN.md)；设计细节和示意图见[工作原理](https://github.com/kunkun9527/pi-context-logbook/blob/master/docs/HOW-IT-WORKS.zh-CN.md)。

</details>

### billion-context-pi-lean

[billion-context-pi-lean](https://github.com/kunkun9527/billion-context-pi-lean) 会把较早的对话压成摘要，需要时再把细节找回来。由模型自己决定什么时候压、压哪一段，而不是到了上限一刀切。长会话、上下文窗口小的模型最用得上。

**什么时候选它，而不是 pi-context-logbook：**

* 想让模型自己决定什么时候压、压哪一段。
* 想把原文直接还原回上下文（`decompress`），而不是按需取回。

可压缩的旧内容攒够一定量（Nudge interval，默认 50K）时，它会提醒模型压缩。这个数不是上下文总量：在我的会话里，默认值大约在 150k 时压缩，我用的 70K 大约在 185k，基本不用调。

**推荐用我维护的分支，而不是官方版。** 它基于 [billion-context-pi](https://github.com/ranxianglei/billion-context-pi) v0.1.83，专注于运行稳定性和降低 token 消耗：

* **常驻上下文 503 token**，比上游默认配置（8,670）少 94.2%，比上游开 `lean` 提示词包（4,877）少 89.7%。差距里有一部分是上游的子代理工具，本分支已删除这项功能，详见[对比](https://github.com/kunkun9527/billion-context-pi-lean/blob/main/README_zh-CN.md#上下文占用对比)。
* **摘要可以交给便宜模型写。** 主模型只负责选范围，每次压缩提示里的规则从约 1,460 token 降到约 220。
* **修了上游的一些 bug**，比如紧急截断算出来了却没用到请求上、并发保存状态会失败。

<details>
<summary><b>配置方法</b>：安装，可选指定摘要模型</summary>

1. 安装：`pi install npm:billion-context-pi-lean`。
2. 可选：用 `/acp compact <provider/model>` 指定一个便宜的摘要模型，会保存为 `~/.pi/acp.json` 里的 `compressionModelId`。不指定的话，和上游一样由主模型写摘要。
3. 新开一个会话就生效。

不要和 `billion-context-pi` 或 `billion-context` 同时装，工具和钩子会重复注册。子代理委派已删除，子代理请用单独的扩展，比如 [pi-subagents-lean](#精简版扩展)。其他配置见分支的 [README](https://github.com/kunkun9527/billion-context-pi-lean/blob/main/README_zh-CN.md#配置)。

</details>

> 我以前做的精简提示词已经被官方采纳，成了内置的 `lean` 提示词包（见 [issue #4](https://github.com/kunkun9527/billion-context-pi-lean/issues/4)）。想用官方版的话，安装 `npm:billion-context-pi`，并在 `acp.json` 里设置 `"compress": { "promptPack": "lean" }`。

### pi-blackhole

已经不是我的首选，留作参考。

<details>
<summary><b>pi-blackhole</b>：按规则压缩，带后台记忆。什么时候选它、配置方法、中文 fork</summary>

[pi-blackhole](https://github.com/k0valik/pi-blackhole) 用算法压缩替代 Pi 自带的 `/compact`，从旧对话里提取结构化信息，不调用模型。它自带观察式记忆：后台 worker 持续记下关键事实和决策，压缩时一起带上。

**什么时候选它**（而不是上面两个）：

* 想让压缩本身完全不花模型 token：它按规则提取目标、文件、提交、偏好等，不调用模型。
* 想要后台记忆，持续记下关键事实和决策。
* 有便宜的模型给它的 worker 用（比如 GPT Luna，或者本地模型），也不介意每次压缩后重新写一次前缀缓存：提取的信息和记忆会组成新的前缀，不过量不大。

它的 `recall` 搜原始会话记录，按需取回片段。它的默认阈值比上面说的 150k–200k 宽松，记得调低（见下面第 3 步）。

<details>
<summary><b>配置方法</b>：安装、给记忆配便宜模型、调低压缩阈值</summary>

1. 安装：`pi install npm:pi-blackhole`。装过单独的 `pi-vcc` 或 `pi-observational-memory` 的话，先卸掉。
2. **推荐：给记忆 worker 配便宜的模型。** 在 `~/.pi/agent/pi-blackhole/pi-blackhole-config.json` 里写：

   ```json
   {
     "observerModel":  { "provider": "...", "id": "..." },
     "reflectorModel": { "provider": "...", "id": "..." },
     "dropperModel":   { "provider": "...", "id": "..." }
   }
   ```

   我建议配上。不配的话，worker 会默认改用你的主模型，照样花主模型的钱。想彻底避免这种情况，可以再加 `"sessionFallback": false`，这样没有可用的便宜模型时就跳过记忆。也可以用 `/blackhole settings` 在界面里配置，详见官方的 [CONFIG.md](https://github.com/k0valik/pi-blackhole/blob/main/docs/CONFIG.md)。
3. **推荐：调低压缩阈值。** 默认 1M 窗口要用到 40%（约 419k）才压缩。这是我在用的曲线，把 1M 模型控制在 200k 左右，同样写在上面那个配置文件里：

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

   `ratio` 表示用到窗口的多少比例时压缩，两个点之间按比例过渡，超出最后一个点后比例不变。比如 128k 窗口约 102k 时压缩，272k 窗口约 190k，1M 窗口约 175k。
4. `/reload` 或重启 Pi 后生效。

默认情况下，压缩后只保留最近一条用户消息及之后的内容，更早的细节靠摘要、记忆和 `recall` 找回。

</details>

<details>
<summary><b>非英语用户</b>：增强中文支持的实验性 fork</summary>

原版对中文等非英语内容支持一般，比如 token 估算偏低、`recall` 搜不准中文关键词。我维护了一个[增强中文支持的 fork](https://github.com/kunkun9527/pi-blackhole)，**目前仍处于非常实验性的阶段**，愿意尝鲜可以这样装：

```bash
pi install git:github.com/kunkun9527/pi-blackhole
```

用 git 安装需要先在 `~/.pi/agent/settings.json` 里设置 `"npmCommand": ["npm"]`。原版和 fork 只能装一个。

</details>

</details>

## AGENTS.md 规则模板

仓库里附了一份我自己在用的 `AGENTS.md`，有[中文版](agents/zh-CN/AGENTS.md)和[英文版](agents/en/AGENTS.md)。

* **放在哪**：全局放 `~/.pi/agent/AGENTS.md`，单个项目放项目根目录（或更上层目录）的 `AGENTS.md`，Pi 启动时会自动读取。
* **先装 Skills**：需求对齐那条规则用的是 [mattpocock/skills](https://github.com/mattpocock/skills) 里的 `grilling` skill，安装：`npx skills@latest add mattpocock/skills`。
* **子代理部分要自己改**：`Subagents Delegation` 一节是配合子代理扩展写的，只用了上游的标准类型（`Explore`、`Plan`、`general-purpose`）。按自己的工作流改；没装子代理扩展就整节删掉。
* **来源**：参考 [i-have-adhd](https://github.com/ayghri/i-have-adhd)（先给结果、给出下一步、不说客套话）和 [ponytail](https://github.com/DietrichGebert/ponytail)（防止过度设计，按顺序选第一个够用的方案）精简而成。

---

## 原理和自己动手做

精简主要靠三种方法：

1. **说明写短**：同一件事只说一遍；schema 已经表达的类型、枚举、长度不再用文字重复；去掉只对人有用的界面说明和 MUST 这类狠话。代码能处理的交给代码，比如缺了能确定补全的参数就直接补。
2. **合并工具**：多个工具合成一个，用 `op` 区分操作，冷门参数放进 `op: help`，要用时再查。
3. **会话中途不改工具列表**：工具定义在请求最前面，中途增减工具会让之前的 prompt 缓存全部失效。所以 `pi-web-access-lean` 拦掉了上游的 `web_enable`。

原理、原文对比和 Anthropic 的相关说法，见文章：[中文（知乎）](https://zhuanlan.zhihu.com/p/2087689382069383746) · [English (dev.to)](https://dev.to/shengkai_su/cut-91-of-your-tool-prompts-a-practical-guide-for-pi-agent-users-and-extension-authors-4jo9)。想给别的扩展做 lean 版，可以直接用[这两段提示词](docs/make-your-own-lean.zh-CN.md)交给 agent：一段用来做，一段用来跟进上游更新。

## 维护与测量

上游发新版时，看看改了什么、有没有破坏 API 或 Schema，需要的话升级依赖、调整适配代码，然后跑测试、重新测一下 token。

<details>
<summary><b>测量命令</b></summary>

测量脚本会把每个精简版和它锁定的上游版本，分别放在独立的临时 Pi 进程里测：

```bash
npm run benchmark          # 测量，显示变化，并更新 JSON、对比图和 README 里的数字
npm run benchmark:report   # 只测量、只输出，不改文件
npm run benchmark:check    # 检查结果和 README 是不是最新的
```

结果保存在 `benchmarks/results.json`，对比图会重新生成为 `benchmarks/chart.svg` 和 `benchmarks/chart.zh-CN.svg`。README 里脚本只改 `token-benchmark` 标记之间的内容；数字没变就不会改文件。

</details>

## 延伸阅读

* [为什么把压缩点设在 150k–200k](docs/long-context.zh-CN.md)：Opus 5.5 成本推导、真实会话回放，以及成本和压缩频率怎么取舍。
* [实测后撤下的工具](docs/retired-tools.zh-CN.md)：RTK 和 Headroom 为什么不再推荐，附实测数据。

## 许可与署名

文中提到的各个项目，版权和许可证都归原作者所有。每个精简版都在自己的仓库和 npm 包信息里注明了上游来源。
