# DSH Codex Coding

一个面向 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的 Codex 风格 Coding 预设 + 交付契约，自动切换推理等级/工作流模式，并支持推理等级自动切换、内置与本地 Skill 开关和 DSH 插件工具开关。

[![GitHub Repo stars](https://img.shields.io/github/stars/ygzhang-lab/dsh-plugin-codex-coding?style=flat&logo=github)](https://github.com/ygzhang-lab/dsh-plugin-codex-coding)
![GitHub License](https://img.shields.io/github/license/ygzhang-lab/dsh-plugin-codex-coding)
[![NPM Version](https://img.shields.io/npm/v/dsh-plugin-codex-coding)](https://www.npmjs.com/package/dsh-plugin-codex-coding)
[![NPM Downloads](https://img.shields.io/npm/dy/dsh-plugin-codex-coding)](https://www.npmjs.com/package/dsh-plugin-codex-coding)
[![Listed on dsh-plugin.org](https://dsh-plugin.org/badges/listed.svg)](https://dsh-plugin.org/zh/plugins/ygzhang-lab/dsh-plugin-codex-coding)
[![Maintenance](https://img.shields.io/badge/maintenance-ended-red)](https://www.npmjs.com/package/dsh-coding)

它由 **一个自定义 DSH 预设（Codex Coding）+ 三个自定义 DSH 工具** 组成。插件本身不在 Host 启动时改变任何 Agent 行为；唯一入口是在新建会话时选择 **Codex Coding** 预设。

插件名/发布包名是 `dsh-plugin-codex-coding`，在 DSH 中的插件显示名是 **DSH Codex Coding**。源码与 issue 在 [ygzhang-lab/dsh-plugin-codex-coding](https://github.com/ygzhang-lab/dsh-plugin-codex-coding)。

**版本号**：当前 `0.2.2-rc.6`。插件版本号与 DSH 版本号的对应关系见[安装](#安装)和[版本策略](#版本策略)，历史见[更新日志](CHANGELOG.md)。

## 项目现状：停止更新，请迁移到 DSH Coding

> **本插件已停止更新。** 源码与 npm 包继续保留，但不再跟进 DSH 的版本迭代，也不再处理 issue、新增功能或修复缺陷。请改用下方链接的新插件。

### 停更原因：

本插件发布分享后，收到了社群和同事的反馈，正面：

- **会话卡片** 交互好，不用每次任务会话重复输入大段重复的提示词，避免要多轮对话才能开工的问答式编程
  
- **验证交付** 终于有点 Code 的感觉了，不用教学

   
反面：


- **小 Bug 类任务收益有限**：预设 + 提示词能省下几轮对话，但同样的活标准 DSH 也能完成。
- **稍大的工程任务撑不住**：模块重构、审查测试这类动辄数十个文件、需要明确边界和有界交接的任务，仅靠「预设 + 提示词」约束执行、验证、交付，很难稳定做到。

同期 DSH 的 RC 版本迭代了多次，接口与插件机制都在变，继续维护这层提示词约束的性价比越来越低。综合计量后，我重新开发了一款 Coding 插件。

### 替代方案：DSH Coding

结合 Claude Code、Codex 的使用经验，以及 DSH 的插件机制与特性，新插件把交付契约从提示词约束做成了机制：

- **工程化任务编排**：五段式契约层层推进，requirements → plan → implement → verify → deliver 由插件驱动，而不是靠提示词约束被动依赖模型自律。
- **三个子代理**：planner / implement / verify 默认跟随主代理当前模型（`auto`），也可以分别指定各自的模型，在交付质量与 Token 成本之间取舍。

新插件已迭代数个版本，通过 NPM 发布，源码托管在 GitHub：

- npm：<https://www.npmjs.com/package/dsh-coding>
- GitHub：<https://github.com/ygzhang-lab/dsh-coding>

它的 DSH 版本线与本插件相同（`engines.dsh`：`>=0.2.2-rc.5 <0.3.0`），不需要升级或降级 DSH。在 **Plugins → Add plugin** 里填 `dsh-coding`，或执行：

```bash
dsh plugin --profile <profile> add dsh-coding
```

装好后按新插件的 README 新建会话。旧插件可以先留着对照，确认迁移完成后再在 **Plugins** 页面禁用或卸载。

### English

> **This plugin is no longer maintained.** The repository and the npm package stay online, but I no longer follow DSH releases, ship fixes, or take feature requests. Please switch to the new plugin linked below.

#### Why maintenance stopped

After the plugin was shared, feedback from the community and colleagues split in two directions.

What worked:

- **Session cards**: a better interaction model — no re-pasting the same block of instructions in every session, and no several rounds of Q&A before work can start.
- **Verify and deliver**: it finally feels like a coding agent rather than a tutorial bot.

What did not:

- **Small bug-fix tasks**: the preset plus prompt constraints saved a few turns, but plain DSH does the same work.
- **Anything larger**: module refactors or reviews with tests involve tens of files, clear boundaries, and a bounded handoff; those are hard to hold together on preset + prompt constraints alone for execute → verify → deliver.

Meanwhile DSH went through several RC iterations, and both its APIs and its plugin mechanism kept moving. Maintaining a layer of prompt-level constraints stopped paying off, so I built the plugin again.

#### The replacement: DSH Coding

Drawing on my experience with Claude Code and Codex, and on DSH's plugin mechanism and features, the new plugin turns the delivery contract from prompts into machinery:

- **Engineering task orchestration**: the five-stage contract advances layer by layer — requirements → plan → implement → verify → deliver are driven by the plugin, instead of relying on the model to hold itself to a prompt.
- **Three sub-agents**: planner / implement / verify follow the lead's current model by default (`auto`), and each can be given its own model — trading delivery quality against token cost.

It is several releases in, published on npm, with the source on GitHub:

- npm: <https://www.npmjs.com/package/dsh-coding>
- GitHub: <https://github.com/ygzhang-lab/dsh-coding>

Its DSH range is the same as this plugin (`engines.dsh`: `>=0.2.2-rc.5 <0.3.0`), so there is nothing to upgrade or downgrade. In **Plugins → Add plugin**, enter `dsh-coding`, or run:

```bash
dsh plugin --profile <profile> add dsh-coding
```

Then start a session as described in the new plugin's README. You can keep this plugin installed for comparison, and disable or uninstall it from **Plugins** once the migration is done.

## 快速使用方法

1. **装对版本并重启**：按[安装](#安装)的版本对应表选择插件版本；启用 bundle 后重启 DSH。
2. **新建 Coding 会话**：新建会话时把预设选为 **Codex Coding**。其它预设的会话不会加载本插件的行为。
3. **直接提需求**：默认 `auto`，插件会按请求自动选择 问答 / 审查 / Codex 工作流和推理等级。第一次用可以直接说：

   ```text
   帮我修一下这个报错：先定位原因，再改，最后跑最窄的测试。
   ```

4. **需要时切工作流**：用会话末尾卡片上的 **自动 / 问答模式 / 审查模式 / Codex模式**，或在输入框执行 `/workflow review`；也可以让 Agent 调 `coding_mode(mode="review")`。切过之后，上一轮的卡片会自动锁定为只读。
5. **需要时调推理等级**：一般在输入框的模型选择器里手选；手选后卡片会出现 **自动** 链接，点一下就把等级交还给插件自动选择。也可以让 Agent 调 `coding_reasoning(effort="high")`，或在设置页把等级固定为 `low`/`high`/`max`。
6. **改配置**：DSH Desktop 在 **Plugins → DSH Codex Coding** 里改推理策略、会话语言、Skill 与工具开关；CLI 改 profile 的 `cordis.patch.yml`。

想确认当前状态，直接问 Agent，或执行 `/workflow`、让 Agent 调 `coding_reasoning()`。

## 特性

- **交付契约**：固定为「先建立上下文 → 定义完成标准 → 最小修改 → 最窄验证 → 紧凑交付」五段。契约作为独立的 `coding:contract` 系统提示段落，不塞进人格前缀。
- **工作流三模式**：默认自动选择 **问答模式 / 审查模式 / Codex 模式**；问答和方案讨论不会自动改代码，也可用 `coding_mode` 手动切换。
- **逐轮模式卡片**：每轮结束的卡片记录该轮自己的工作流模式与推理等级；切换只影响后续轮次，历史卡片只读、按钮置灰。
- **Codex 补丁工具**：新增 `apply_patch`，支持一次调用多文件、多 hunk 和移动（删除在底层文件系统提供 `deleteFile` 时可用），严格解析 Codex patch 语法；上下文不匹配时给出 expected 与文件片段，而不是静默改错文件。
- **Codex 工作流**：先检查、再计划（`todo_write`）、小步修改、运行最窄验证、检查自己的 diff，最后简洁汇报。
- **DSH 原生适配**：优先复用 `read` / `write` / `edit` / `glob` / `grep` / `bash` / `job_*` / `todo_write` / `web_*` 等内置工具，不重复造轮子。
- **推理等级自动切换**：`auto` 默认 **Low**；只有多文件，或一个功能模块的审查/重构，才用 **High**；项目级搭建/重构/审查或一次性无法修复的 Bug 才用 **Max**；问答、建议、简单修复、单文件审查始终 Low。
- **内置 + 本地 Skill**：插件内置 19 个 Skill（Vue、Vite、Vitest、VueUse、Nuxt、Pinia、pnpm、Slidev、tsDown、Turborepo、UnoCSS、VitePress、Go/Java/Python/FastAPI 等，位于 `skills/`，来源见 [Skill 来源与致谢](#来源与致谢)），同时加载项目目录、用户目录中的 Skill；一键允许或禁止。
- **DSH 插件工具开关**：多选控制该预设中已安装的 DSH 工具插件是否向 Agent 暴露工具。
- **中英双语**：只带中文/英文两种语言包；界面跟随 DSH 界面语言，会话回复与工作流 Todo 用同一种语言，非中文环境一律英文。自动模式还会读操作系统界面语言，所以 macOS 登录 shell 的 `LANG=C.UTF-8` 不会再把中文界面变成英文回答。
- **可视化配置 + 配置文件**：DSH Desktop 中通过插件配置页修改；CLI 中通过 profile 的 `cordis.patch.yml` 修改。
- **低 Token 开销**：不额外调用模型做复杂度判断；`coding_context` 一次收集仓库状态、`AGENTS.md`、diff 统计和验证命令，替代多次探索性 shell。

## 交付契约

`coding:contract` 是独立的系统提示段落（order 10，不塞进人格前缀），固定五段：

1. **Establish context**：先读 `AGENTS.md` 和任务涉及的文件，用 `coding_context` 获取仓库事实，不靠记忆猜代码。
2. **Define done**：先用一句话说清目标与可观察的验收标准；多步任务用 `todo_write` 写 3–6 个可验证步骤。
3. **Change surgically**：读后改，优先 `apply_patch`，最小 diff，不碰无关改动，不擅自提交。
4. **Verify before claiming success**：先复现失败，再修根因；跑最窄检查；用 `git diff` / `git status` 检查自己的改动；没跑过的检查不允许说通过。
5. **Deliver compactly**：只报告结果、改动文件、验证证据和剩余风险，不倾倒 diff 或步骤日志。

另附 Bug / Feature / Refactor / Review / Docs 五类任务的具体打法，避免“所有任务都套同一套流程”。

## 工作流模式

推理等级和工作流是两件事：`Low` 只表示推理预算低，不代表必须改代码。

| 模式                | 适用场景                           | 行为                                                                                     |
| ------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------- |
| 问答模式（Q&A）     | 问答、建议、方案比较、先规划不执行 | 先回答；不编辑、不跑测试、不建 todo；给 1–3 个选项、推荐和短计划；以“需要你决定什么”结尾 |
| 审查模式（Review）  | 代码审查、只读检查                 | 只给 findings（文件:行 + 复现路径），按影响排序；不自动修                                |
| Codex 模式（Codex） | 明确要修复、实现、修改、重构、运行 | 走完整五段式交付契约                                                                     |

默认 `auto` 由提示词按请求选择。需要手动切换时，对 Agent 说：

```text
coding_mode()                  # 查看当前模式
coding_mode(mode="consult")    # 本次会话固定为问答模式
coding_mode(mode="review")     # 只读审查模式
coding_mode(mode="code")       # 进入 Codex 模式
coding_mode(mode="auto")       # 清除手动覆盖
```

手动模式会一直生效，直到你再次切换；它只改变工作流，不改变推理等级。混合请求先完成明确的只读部分，再询问是否修改代码。

### 会话内模式卡片

Coding 会话每完成一轮，对话流末尾会出现一张 **工作流模式** 卡片（非 Coding 预设的会话不显示）：

- **自动**：由模型按本轮请求在 问答模式 / 审查模式 / Codex Coding 中选择；
- **手动 审查模式**（或 问答模式 / Codex Coding）：本会话固定，模式说明会作为动态系统提示进入下一次请求；
- 卡片上有 **自动 / 问答模式 / 审查模式 / Codex Coding** 四个按钮，点击即切换，对后续消息生效；切换结果写入会话日志，刷新或恢复会话后卡片仍显示同一模式。即使模型之后调用了 `coding_mode`，卡片也会同步。
- **历史卡片只读**：每张卡片记录的是**它自己那一轮**的工作流模式和推理等级。切换模式或调整等级只影响之后开启的轮次；下一轮结束（`turn/end`）后，上一轮的卡片就锁定——按钮置灰禁用、只保留 `aria-pressed` 标记当时生效的模式，提示文案也随之隐藏。刷新或恢复会话后，历史卡片仍显示各自的旧值，不会被当前状态覆盖。历史卡片的推理来源只区分 `会话覆盖` 与 `自动`：设置页的固定等级不写进会话日志，历史卡片不去猜一个当前值。
- **只有投影明确指认的最新一轮可交互**：卡片只有在 `latest` 等于自己那一轮时才启用按钮。`latest` 只随 `turn/end` 前进，因为宿主的回合尾部（`conversation.chat.turnTail`）在 `turn/end` 时才发布：新一轮还在跑的时候，屏幕上最后一张卡片仍是上一轮，必须继续可点，否则整个对话里没有任何可切换的控件。缺少 `turn` 或 `latest` 的投影值一律按历史卡只读处理，绝不回退到实时模式。在轮次中被强杀（没有 `turn/end`）的轮次不会发布卡片，也不需要快照。
- 卡片上另有一行 **推理等级**，显示本会话真正生效的等级和来源：`自动`（最近一次请求实际发送的 effort）、`会话覆盖`（输入框选择器里手选过，或 `coding_reasoning` 设过）、`设置固定`（插件设置页固定）；本轮还没发出请求时显示 `待确定`。来源是 `会话覆盖` 且卡片可交互时，行尾会出现 **自动** 链接：点击后用同一条 `model/selection` 事件（不带 effort）清除本会话覆盖，等级交还给插件自动分类。设置页固定的等级不算会话覆盖；链接只出现在最新一张卡片上，其他历史卡片只显示各自那一轮的数据，不提供还原入口。
- 卡片视觉直接复用 Desktop 的设计 token：`--dsw-alias-border-l1` 边框、`--dsw-radius-lg` 圆角、`--dsw-alias-label-*` 文字色、`--dsw-static-neutral-50/850` 明暗背景、`--dsw-focus-ring-*` 焦点环；样式按宿主自身的 `<style data-plugin-css>` 方式注入一次，和会话里其它官方卡片保持同一套观感。

等价的手动方式是在输入框直接执行命令：

```text
/workflow              # 查看当前模式
/workflow review       # 本会话固定为审查模式
/workflow auto         # 清除覆盖，回到自动选择
```

卡片按钮通过宿主的 `workflow` 命令切换模式，命令生命周期仍写入会话日志（投影据此得出当前模式），但聊天流里原本的通用命令卡片被替换成一行确认（如 `workflow · 工作流模式 → 问答模式`）：模式本身由上方卡片展示，不再重复整段提示。切换失败时这一行显示失败原因；直接输入不带参数的 `/workflow` 是查看状态，仍保留完整说明。

工作流按钮只切换工作流模式；推理等级的调整仍以输入框选择器、`coding_reasoning` 或插件设置页为准，卡片上的 **自动** 链接只负责清除会话覆盖。

### 工作流提示框中的推理等级

`coding:workflow` 动态提示（order 15）只写**等级来源**，不写等级本身和分类依据：

```text
Workflow mode: auto. Choose Q&A, Review, or Codex Coding from the current request; ...
Reasoning: auto (level chosen by the preset at each step)
```

| 提示内容                                                    | 含义                                                             |
| ----------------------------------------------------------- | ---------------------------------------------------------------- |
| `Reasoning: auto (level chosen by the preset at each step)` | 自动：等级由分类器在 pre-step 决定，这行对所有自动请求逐字节相同 |
| `Reasoning: manual (pinned by Coding settings)`             | 手动：插件设置页把等级固定为 `low`/`high`/`max`                  |
| `Reasoning: manual (session override)`                      | 手动：本会话用 `coding_reasoning(effort=...)` 覆盖过             |
| `Reasoning: manual (picked medium in the chat box)`         | 手动：用户在输入框的选择器里手选了 `medium`                      |

不把等级和分类依据写进提示，是因为 DSH 会把 `systemPrompt.context()` 的贡献合成为**一条** runtime-context 快照消息，任一贡献变化就整条重新追加。等级和依据几乎每轮都变，那样会把整份快照（含语言、工作目录、沙箱策略）反复写进历史；实测长会话曾积累 9 份、约 10k 字符的作废快照。等级仍有两处可见：会话卡片的 **推理等级** 行，以及 `coding_reasoning` 工具输出。

设置页的固定等级优先于会话覆盖；覆盖只在设置为 `auto` 时生效。`coding_reasoning()` 报告的等级始终是实际请求使用的值。

同一份等级信息还有第二个出口：会话卡片上的 **推理等级** 行。它读 `codingReasoning` 会话投影——`request/header` 事件给出最近一次请求实际携带的 `reasoningEffort`，`model/selection` 给出输入框里手选的等级（只统计空闲时写入的选择，见下节），`coding_reasoning` 的 `tool/call` 事件给出工具覆盖——所以用户不用问模型也能看到当前等级和来源。

### 与 DSH 输入框的模型/推理选择器

DSH 桌面端的聊天输入框可以选模型和推理等级，它会写一条 `model/selection` 事件，Host 用它在下一轮请求里生效。Coding 插件在自己的投影里折叠这条事件，规则是**用户在输入框里选了算数**：

- 推理等级设置为 `auto` 时，一旦用户在输入框里手选了推理等级，该选择成为本会话覆盖，插件不再用分类结果覆盖它；`coding_reasoning(effort="auto")` 或再次手选会更新/清除它。
- 插件自己也会写 `model/selection`（自动等级），所以投影只把**空闲时**（没有正在运行的轮次）出现的选择当成用户手选；某一轮进行中在输入框改等级会被下一次自动定档覆盖，空闲时改档仍然优先。卡片上的 **自动** 链接是唯一例外：它写的是不带 effort 的选择，插件自己从不写这种事件，所以轮次进行中也能清掉覆盖。
- 换模型本身始终生效，插件只读新 route 去查它支持哪些 effort；手选的 effort id 若不被新 route 接受，回退到该等级最接近的 effort（`mapEffort`）。
- 设置页把等级固定为 `low`/`high`/`max` 时优先级最高，输入框的手选不生效。
- 手选的 effort id 可能是 `minimal`/`medium`/`xhigh` 这类 provider 取值，卡片按该值原样显示（首字母大写）。
- 卡片推理行上的 **自动** 链接走客户端 `modelDirectories` 服务：对同一 provider/model 再选一次但不带 `reasoningEffort`，Host 会追加一条不含 effort 的 `model/selection`，投影据此清掉 `userEffort` 和 `coding_reasoning` 的覆盖，下一轮重新由分类器定档；这条写入同样遵守“轮次运行中出现的选择不算用户手选”的规则：只有不带 effort 的清除是例外，插件自己从不写这种事件，所以轮次进行中点击也能生效。链接只出现在最新一张卡片上，历史卡片不显示。
- 只换模型时，Host 也会把该模型的默认 effort 写进同一条 `model/selection` 事件，因此可能顺带固定一个等级；用 `coding_reasoning(effort="auto")` 可解除。

注意：Host 在用户改模型/等级时还会把它保存为全局默认模型（`saveSelection`），这会影响新会话的初始默认值，与插件无关。

## 安装

### 先选对版本（DSH 0.2.1.x / 0.2.2.x）

由于 DSH v0.2.1.x → v0.2.2.x 之间 `sessionController.selectionFor` 等接口已弃用，插件的模型选择与推理定档路径随之改变，请按版本线配对安装：

| DSH 版本 | 安装的插件版本                                          | 说明                                                                   |
| -------- | ------------------------------------------------------- | ---------------------------------------------------------------------- |
| v0.2.2.x | `dsh-plugin-codex-coding` v0.2.2.x（当前 `0.2.2-rc.6`） | 走 `agent.model.select()` 定档，不注册 `agent/request` 的 effort 改写  |
| v0.2.1.x | `dsh-plugin-codex-coding` v0.2.1.x（`0.2.1-rc.N`）      | 旧接口线（`sessionController.selectionFor` 时代），与 DSH 0.2.1.x 配套 |

`engines.dsh` 只声明 0.2.2 线（`>=0.2.2-rc.5 <0.3.0`），DSH 的插件安装/升级会按它拦下不匹配的组合：在 0.2.1.x 或 0.2.2-rc.4 及更早版本上装本插件会直接报 `incompatible-version`，而不是装上一个推理定档/投影读取静默失效的版本。升级 DSH 后请同步升级插件。

### 兼容性与依赖

| 项目             | 声明                                                                                                       | 说明                                                                                                                                                                                                        |
| ---------------- | ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DSH              | `engines.dsh`: `>=0.2.2-rc.5 <0.3.0`                                                                       | 这条线只在 DSH 0.2.2 上工作：推理定档依赖 `agent.model.select()`（`agent/inbox/claimed` 同步定档），会话投影读取依赖 `sessionProjections.snapshot()`，旧 Host 没有这些能力。0.2.1.x 与 0.2.2-rc.4 及更早版本请安装对应版本线，装错会被 `engines.dsh` 拦下 |
| Node.js          | `engines.node`: `>=24.9.0`                                                                                 | 与 DSH 0.2.2+ 的 Node 要求一致；DSH Desktop 内置 Node 24.x，`.node-version` 与发布 CI 同步为 24.9.0                                                                                                         |
| 宿主提供（peer） | `@deepseek-ai/cordis` `>=4.0.5 <5`、`@deepseek-ai/dsh-llm`、`@deepseek-ai/dsh-tools` `>=0.2.2-rc.5 <0.3.0` | 不随插件安装；由 DSH 安装目录按包名解析，插件只消费宿主的实例                                                                                                                                               |
| 插件自带依赖     | `@deepseek-ai/schemastery` `^3.19.0`、`zod` `4.6.6`、`yaml` `^2.9.1`                                       | 分别用于 Host 配置 schema、会话投影（工作流模式卡片）与内置 Skill 的 frontmatter 解析                                                                                                                        |
| 构建期依赖       | `markdown-to-jsx` `^7.7.17`                                                                                | 只打进 client bundle，把文档页的 README 渲染成 HTML；发布包运行时不解析它                                                                                                                                   |

peer 包必须由宿主提供。DSH 初始化的 profile 固定 `autoInstallPeers: false`，因此 `dsh plugin add` 可能打印 `missing peer` 警告，这是预期行为；不要为了消除警告把 `@deepseek-ai/cordis` 装进 profile——宿主与插件各加载一份 cordis 会让 `Service` 实例与依赖注入分裂。`dsh plugin add` 结束时出现该警告不影响安装，安装后 `dsh --profile <profile> --dump-config` 能看到 bundle 的两行即说明组合成功。

### 版本策略

| 项目           | 规则                                          | 示例                                                           |
| -------------- | --------------------------------------------- | -------------------------------------------------------------- |
| `0.2.<补丁号>` | 与 DSH 的 `0.2.<补丁号>` 对齐                 | DSH `0.2.2.x` ↔ 插件 `0.2.2.x`；DSH `0.2.1.x` ↔ 插件 `0.2.1.x` |
| `-rc.N`        | 插件自己的预发布号，不要求与 DSH 的 rc 号一致 | 插件 `0.2.2-rc.6`                                              |
| 兼容范围       | 以 `engines.dsh` 和上面的安装表为准           | `engines.dsh`: `>=0.2.2-rc.5 <0.3.0`                           |

### DSH Desktop

在 **Plugins / 插件** 页面选择 **Add plugin / 添加插件**，输入：

```text
dsh-plugin-codex-coding
```

安装并启用 bundle 后，新建会话，在预设选择器中选择 **Codex Coding**。

### CLI

```bash
dsh plugin --profile <profile> add dsh-plugin-codex-coding
```

然后启动该 profile，新建会话并选择 **Codex Coding** 预设：

```bash
dsh --profile <profile>
```

### 从源码本地安装

用于开发调试：先在仓库里构建，再把**本地目录**作为插件挂载。

```bash
pnpm install          # 需要 Node >=24.9.0
pnpm build
dsh plugin --profile <profile> add /absolute/path/to/dsh-plugin-codex-coding
```

DSH Desktop 也可以在 **Plugins → Add plugin** 里直接填本地绝对路径。本地挂载记录的是目录引用，改完源码后重新 `pnpm build`；profile 的 `patchReload` 为 `live` 时会重新加载，未生效则重启 DSH 再试。

本地挂载只用于开发验证；分发给他人请使用 npm 包名（见上一节）。

文档页的内容在 `pnpm build` 时从根目录 `README.md` 注入客户端 bundle，因此改完 README 也要重新构建才会出现在插件页里。

## 唯一运行入口

bundle 只插入两类行：

1. `dsh-plugin-codex-coding`：Host 设置服务与 Web 配置页；不注册 Agent 工具、不注入提示词。
2. `preset-coding`：声明 **Codex Coding** 预设；实际的人格、工具、Skill、推理策略都在这个预设内部挂载。

因此：

- 不选择该预设的会话完全不受影响。
- 禁用或卸载 bundle 后，预设及其工具一起消失。
- Host 侧没有常驻的 Agent 行为，只有一份可读取的配置。

> DSH 只对内置预设按界面语言本地化；自定义预设的 `name` 和 `description` 会原样显示。这里的预设名固定为 **Codex Coding**，介绍保留中英文双语。

## 配置

### DSH Desktop 可视化配置

打开 **Plugins** 页面，点进 **DSH Coding** bundle；配置项直接显示在该 bundle 页面上，位于介绍和插件行之间，不需要再进下一层：

- **Reasoning effort**
  - `Automatic`：自动切换（默认）
  - `Low` / `High` / `Max`：固定等级
- **Skills**
  - 允许 / 禁止 Skill（插件内置的 `skills/` 与项目目录、用户目录中的本地 Skill）
- **Conversation language / 会话语言**
  - `Automatic`：跟随 DSH 界面语言，未设置时跟随宿主环境语言；不是中文即英文
  - `中文` / `English`：固定会话语言
- **Installed DSH plugins**
  - 多选：勾选表示允许该插件的工具；取消勾选只隐藏工具，不卸载插件
- **插件说明及使用文档**
  - 配置页顶部的入口；点开后进入二级页面，按 Markdown 渲染完整 README。页面顶部「← 返回」和底部左下角的「← 返回 插件配置」都回到配置页

配置写入当前 profile，重启后保留。

### CLI 配置文件

编辑当前 profile 的 `cordis.patch.yml`：

```yaml
- id: dsh-plugin-codex-coding
  name: dsh-plugin-codex-coding
  config:
    reasoning: auto # auto | low | high | max
    localSkills: true # true | false（内置 + 本地 Skill 总开关）
    language: auto # auto | zh | en
    disabledPlugins: # 要隐藏工具的工具插件模块名
      - "@deepseek-ai/dsh-tool-web"
```

注意：Loader 的按 id 覆盖会**整体替换** `config`，因此覆盖时把四个字段都写全。

## 语言

插件包内只有**中文**和**英文**两种语言包，没有第三种语言的翻译，也不做机器翻译：

| 位置                                   | 语言来源                                                                                 |
| -------------------------------------- | ---------------------------------------------------------------------------------------- |
| 插件管理器标题/描述（`locale/*.json`） | DSH 界面语言，由界面语言服务挑选，缺 `zh` 时用 `en`                                      |
| 设置页与会话模式卡片                   | 同上，`ctx.locale.register(ns, { zh, en })`，界面语言切换即时生效                        |
| 会话交互（回复、追问、交付说明）       | `coding:language` 系统提示：自动 = DSH 界面语言 → 操作系统界面语言 → 宿主环境语言 → 英文 |
| 工作流 Todo（条目与状态说明）          | 同上，与回复同一种语言；代码、路径、命令、报错原文保持原样                               |

自动模式的判定顺序：

1. 设置页/`language` 字段为 `zh` 或 `en` 时直接使用；
2. 否则读取 DSH 已保存的界面语言（`locale.preference`，没有保存过就没有值）；
3. 否则读取**操作系统界面语言列表**（macOS 读 `defaults read -g AppleLanguages`，每个 Host 进程只探测一次；Windows/Linux 的 `Intl` 本身就反映系统区域，无需探测），取第一个本插件支持的语言（`zh`/`en`），跳过 `ja`、`de` 等未支持项；
4. 否则用宿主环境语言：`LC_ALL` / `LC_MESSAGES` / `LANG`；`C`、`C.UTF-8`、`POSIX` 属于"没有语言信息"，会跳过而不是当成英文；
5. 最后退回 `Intl` 默认区域：以 `zh` 开头的标签用中文，其余一律英文。

第 3 步是 macOS 桌面场景的关键：DSH 桌面把**登录 shell 环境**传给 Host，macOS 的登录 shell 通常导出 `LANG=C.UTF-8`，而窗口界面跟随的是系统语言（`AppleLanguages`）。只看环境变量就会得到"中文界面、英文回答"。

宿主侧没有可用的界面语言服务时（例如 headless 运行），第 2 步自动跳过，不会报错。

## 推理等级自动切换

`auto` 模式默认 **Low**，不产生额外模型调用。它在每次 prompt 组装前读取：

1. **请求类型**：问答/建议、简单修复、单文件审查、单文件修改 → `Low`；多文件，或一个功能模块的审查/重构 → `High`；项目级或无法一次修复 → `Max`。
2. **执行计划**：6 步以上或 5 个以上未完成项才升到 `High`；3 步计划仍是 `Low`；计划**从不**产生 `Max`。

| 等级   | 使用场景                                                                         | 使用频率           |
| ------ | -------------------------------------------------------------------------------- | ------------------ |
| `Low`  | 问答/建议/指导；简单 Bug 修复；单文件审查；单文件修改；小型计划（通常少于 6 步） | 默认，绝大多数任务 |
| `High` | 多文件修改；一个功能模块的审查/重构；6 步以上或 5 项以上未完成的计划             | 较少               |
| `Max`  | 创造性项目搭建；项目级重构；项目级代码审查；一次性无法修复的 Bug                 | 极少               |

关键约束：

- **任何寻求意见或指导的问答式任务只用 `Low`**，即使问题里出现架构、重构、并发等字眼。
- `Max` 只保留四类：创造性项目搭建、项目级重构、项目级代码审查、一次性无法修复的 Bug。
- `High` 只用于多文件，或一个功能模块的审查/重构；普通实现、简单修复、单文件审查都不升 `High`。
- 同一轮内只升不降；新的一轮重新判定。若模型不支持目标等级，会映射到该模型支持的最接近等级。用户在输入框里手选推理等级、或用 `coding_reasoning` 覆盖时，跳过上述判定，直到覆盖被清除。

这是刻意的低偏差：DeepSeek 在 `Low` 下已能处理绝大多数问答、单文件修改和简单修复；`High` 留给真正的多文件或功能模块审查/重构，`Max` 只留给项目级或无法一次修复的任务。

需要临时覆盖时，Agent 可调用自定义工具 `coding_reasoning`：

```text
coding_reasoning()                 # 查看当前模式和生效等级
coding_reasoning(effort="max")     # 本次会话固定为 Max（仅 auto 模式）
coding_reasoning(effort="auto")    # 清除会话覆盖
```

## Skill

**Codex Coding** 预设使用两类 Skill：

- **内置 Skill**：插件包 `skills/` 下的 19 个 Skill（清单与来源见下）。DSH 的 profile patch 是静态 YAML，无法把 `dsh-skill-filesystem.bundledSkillDir` 指向插件安装目录，因此由预设内置的 `codex-bundled` provider 发布，候选标记为 `source: bundled`、rank 600。
- **本地 Skill**：`@deepseek-ai/dsh-skill-filesystem` 发现项目的 `.dsh/skills`、`.agents/skills` 和用户的 `~/.dsh/skills`、`~/.agents/skills`；`@deepseek-ai/dsh-tool-skill` 提供 `skill` 工具。

同名 Skill 按 rank 取优先级：项目（100/200）> 用户（400/500）> 内置（600）。因此项目或用户目录里的同名副本会覆盖内置内容，内置 Skill 只作为兜底，且只对 Codex Coding 会话可见。

`Skills` 关闭时不会改动 Host 的 Skill 注册表，而是对该预设的新会话隐藏 `skill` 工具；`dsh-tool-skill` 会在下一次 pre-step 发布空目录，从而停用旧 Skill 名称。

### 内置 Skill 清单

目录名与声明名不一致时，`skill` 工具按声明名调用（`golang-best-practices` 目录声明为 `golang-fullstack-best-practices`）。

| Skill（声明名） | 用途 | 来源 / 致谢 | 许可 |
| --- | --- | --- | --- |
| `vue` | Vue 3 Composition API、`<script setup>`、响应式与内置组件 | Anthony Fu，生成自 [vuejs/docs](https://github.com/vuejs/docs)，脚本见 [antfu/skills](https://github.com/antfu/skills) | 未标注 |
| `vite` | Vite 配置、插件 API、SSR、Vite 8 Rolldown 迁移 | Anthony Fu，生成自 [vitejs/vite](https://github.com/vitejs/vite)，脚本见 antfu/skills | 未标注 |
| `vitest` | Vitest 测试、mock、覆盖率与过滤 | Anthony Fu，生成自 [vitest-dev/vitest](https://github.com/vitest-dev/vitest) | 未标注 |
| `vitepress` | VitePress 文档站、主题与 Markdown | Anthony Fu，生成自 [vuejs/vitepress](https://github.com/vuejs/vitepress) | 未标注 |
| `nuxt` | Nuxt SSR、自动导入与文件路由 | Anthony Fu，生成自 [nuxt/nuxt](https://github.com/nuxt/nuxt) | 未标注 |
| `pinia` | Pinia 状态管理 | Anthony Fu，生成自 [vuejs/pinia](https://github.com/vuejs/pinia) | 未标注 |
| `pnpm` | pnpm 工作区、catalog、patch、override | Anthony Fu，生成自 [pnpm/pnpm](https://github.com/pnpm/pnpm) | 未标注 |
| `unocss` | UnoCSS 规则、快捷方式与 preset | Anthony Fu，生成自 [unocss/unocss](https://github.com/unocss/unocss) | 未标注 |
| `vue-best-practices` | Vue 3、SSR、Volar、vue-tsc 与 Composition API 规范 | [vuejs-ai](https://github.com/vuejs-ai) | MIT |
| `vue-router-best-practices` | Vue Router 4 守卫、路由参数与生命周期 | [vuejs-ai](https://github.com/vuejs-ai)；LICENSE 署名 hyf0、SerKo | MIT |
| `vue-testing-best-practices` | Vitest、Vue Test Utils、Playwright | [vuejs-ai](https://github.com/vuejs-ai)；LICENSE 署名 hyf0、SerKo | MIT |
| `vueuse-functions` | VueUse composable 选型与用法 | SerKo（[serkodev](https://github.com/serkodev)） | MIT |
| `slidev` | Slidev 幻灯片、动画与演示文稿 | Slidev / Anthony Fu | MIT |
| `tsdown` | tsdown 库打包、类型声明与多格式 | VoidZero Inc.、Kevin Deng（[rolldown/tsdown](https://github.com/rolldown/tsdown)） | MIT |
| `turborepo` | Turborepo 任务管线、缓存与边界 | Vercel, Inc（[文档](https://turborepo.dev/docs)） | MIT |
| `golang-fullstack-best-practices` | Go + GORM + PostgreSQL 全栈审查（协调 9 个子 Skill） | saifoelloh（[GitHub](https://github.com/saifoelloh)） | MIT |
| `fastapi` | FastAPI + uv、Pydantic、SSE 与 OpenAPI | [eggboy/skills](https://github.com/eggboy/skills) | 未声明 |
| `java-best-practices` | Java 8–25、Spring Boot、JUnit 5 与迁移 | [eggboy/skills](https://github.com/eggboy/skills) | 未声明 |
| `python-best-practices` | Python 3.12+、Ruff、pytest、数据框与安全 | [eggboy/skills](https://github.com/eggboy/skills) | 未声明 |

### 来源与致谢

这些 Skill 的版权与许可归原作者及上游项目所有，本插件只负责打包、按声明名注册，并在 Coding 会话中按需加载；除给破坏性/全局命令示例加上安全约束外，没有修改其余正文，也没有把作者信息当作插件的作者信息。

- **Anthony Fu / [antfu/skills](https://github.com/antfu/skills)**：`vue`、`vite`、`vitest`、`vitepress`、`nuxt`、`pinia`、`pnpm`、`unocss` 由 Anthony Fu 从各项目官方文档/仓库生成，感谢其整理与持续同步。
- **[vuejs-ai](https://github.com/vuejs-ai)**：`vue-best-practices`、`vue-router-best-practices`、`vue-testing-best-practices`，MIT；其中两份路由/测试 Skill 的 LICENSE 署名为 hyf0、SerKo。
- **Vercel**：`turborepo`（MIT，Vercel, Inc）。
- **Slidev、tsdown、VueUse**：`slidev`（Anthony Fu 与 Slidev 贡献者，MIT）、`tsdown`（VoidZero Inc. 与 Kevin Deng，MIT）、`vueuse-functions`（SerKo，MIT）。
- **saifoelloh**：`golang-fullstack-best-practices`（MIT）。
- **[eggboy/skills](https://github.com/eggboy/skills)**：`fastapi`、`java-best-practices`、`python-best-practices`，来自 *Agent Skills for Copilot, Claude* 仓库。感谢整理与分享；该仓库目前没有 `LICENSE` 文件（GitHub 识别为未声明许可），如需公开再分发或商用，请先与作者确认授权。
- `slidev`、`tsdown`、`turborepo`、`vue-router-best-practices`、`vue-testing-best-practices`、`vueuse-functions` 自带 `SYNC.md`，记录了同步时的上游目录与 Git SHA；具体许可以各目录内的 `LICENSE.md` 为准。
- 以上 Skill 若有打包方式不妥、来源标注错误或遗漏，欢迎在仓库提 issue/PR，或联系删除与更正。

## DSH 插件工具开关

该预设实际挂载的 DSH 工具插件如下。取消勾选即通过 Agent 作用域的 `ctx.tools.restrict({ deny })` 隐藏对应工具；标为 **核心** 的行由 Coding 工作流强制依赖，复选框只读且始终勾选：

| 插件模块                          | 工具                                                 | 核心 |
| --------------------------------- | ---------------------------------------------------- | ---- |
| `@deepseek-ai/dsh-tool-bash`      | `bash`                                               | ✅   |
| `@deepseek-ai/dsh-tool-pwsh`      | `pwsh`                                               | ✅   |
| `@deepseek-ai/dsh-tool-fs`        | `read`, `write`, `edit`, `apply_patch`, `read_image` | ✅   |
| `@deepseek-ai/dsh-tool-fs-search` | `glob`, `grep`                                       |      |
| `@deepseek-ai/dsh-tool-jobs`      | `job_output`, `job_list`, `job_kill`                 |      |
| `@deepseek-ai/dsh-tool-todo`      | `todo_write`                                         | ✅   |
| `@deepseek-ai/dsh-tool-web`       | `web_search`, `web_fetch`                            |      |
| `@deepseek-ai/dsh-tool-skill`     | `skill`                                              |      |

设计边界：

- 开关只作用于 **该预设实际挂载的 Agent 工具插件**，不会动态改变 Cordis 组合，也不会卸载用户安装的第三方插件。
- **核心插件不可关闭**：配置页把核心行显示为灰色只读；即使手改 profile 的 `cordis.patch.yml` 把核心模块写进 `disabledPlugins`，`normalizeOptions` 也会在 Host 侧剔除它们，`disabledToolNames` 也会忽略核心模块——`bash`/`pwsh`/`read`/`edit`/`apply_patch`/`todo_write` 不会因此被隐藏。
- 第三方插件的工具没有稳定的“插件 → 工具”所有权元数据；为保证不误伤其他工具，当前不把任意第三方 bundle 暴露为开关。
- 设置对**该预设的新会话**生效；已有会话保留启动时的策略。
- 取消勾选非核心插件（如 Filesystem 之外的 `Web`、`File search`）只会隐藏其工具，不影响核心工作流。

## 自定义工具

### `apply_patch`

Codex 兼容的补丁编辑器，用于多文件、多 hunk 或文件移动：

```text
*** Begin Patch
*** Update File: src/app.ts
@@ function run()
-  return old
+  return next
*** End Patch
```

- 支持 `*** Add File:` / `*** Delete File:` / `*** Update File:`、`*** Move to:`、`@@` 分段和 `*** End of File`。
- 先解析并计算所有文件，再统一写入；某个文件上下文不匹配时，不会留下改了一半的树。
- 失败时报告 expected 行、文件片段和常见 marker 提示，方便模型一次修正。
- 写入走 DSH 的 `ctx.fs`、`fs/write-intent`、`fs/observed` 和 sandbox policy，保留 read-before-write 与版本保护。
- 删除依赖底层文件系统提供 `deleteFile`（DSH 0.2.2 的 fs 契约）；没有时明确报错，不会假装删除。

### `coding_context`

在多步编码任务开始时调用一次，返回紧凑的仓库快照：

- 当前工作目录、Git 分支和变更文件
- 从仓库根到当前目录的 `AGENTS.md` 列表（只列路径，不读内容）
- 已跟踪改动的 diff 统计（文件数、`+insertions` / `-deletions`）
- 包管理器（pnpm / npm / yarn / bun），monorepo 中取最近的 `package.json` 并显示相对目录
- 检测到的验证命令（`typecheck` → `lint` → `test`，否则 `build`）
- 当前预设策略（推理模式、工作流模式、Skill、被禁用的插件）

它不读取文件内容，不替代 `read` / `grep`，也不在每一步重复调用。

### `coding_reasoning`

查看或覆盖当前会话的推理等级。普通任务不需要调用；提示词要求只在用户明确要求或任务明显升级时使用。

### `coding_mode`

查看或手动切换当前会话的工作流模式：

- `auto`：清除手动覆盖，由提示词按请求选择。
- `consult`：问答模式（Q&A）；不自动编辑、不跑测试、不建 todo。
- `review`：审查模式（Review）；只给 findings，不自动修。
- `code`：Codex模式；完整编码工作流。

它只改变工作流，不改变推理等级；普通请求不需要调用，只有用户明确要求切换或询问当前模式时才调用。

## 开发

需要 Node `>=24.9.0`（见 `engines.node` 与 `.node-version`；发布 CI 同样使用 24.9.0）。

```bash
pnpm install
pnpm typecheck
pnpm test
pnpm build
npm pack --dry-run
```

发布到 NPM：

```bash
npm publish
```

`prepublishOnly` 会自动执行 `typecheck`、`test`、`build`。

### 发布工作流

`.github/workflows/publish.yml` 只接受**手动触发**（`workflow_dispatch`）：日常 push、合并、打 tag 都不会打包或发布。发布时在 GitHub 的 **Actions → Publish → Run workflow** 里选择分支、dist-tag 和是否 dry run；`dry_run` 默认为 `true`，只跑检查和 `npm publish --dry-run`。

发布走 **npm 可信发布（Trusted Publishing / OIDC）**，仓库里不保存任何 npm token：

- 工作流拆成两个 job：`check`（安装、typecheck、test、build，只读权限）把构建好的 `lib/` 上传为 artifact；`publish` 只下载这个 artifact 并执行 `npm publish`，`id-token: write` 只挂在 `publish` job 上；
- `npm publish` 时用这次运行的 OIDC 身份直接向 registry 换取短期发布凭证；
- 需要 npm CLI ≥ 11.5.1（Node 24 自带；工作流里有一步显式校验，不满足直接失败）；
- 不要给 `actions/setup-node` 配 `registry-url`，也不要在发布步骤里设 `NODE_AUTH_TOKEN`：前者会往 `.npmrc` 写一行 `_authToken`，npm 就不再尝试 OIDC 交换；
- Node 版本取自 `.node-version`（`setup-node` 的 `node-version-file`），本地与 CI 用同一个版本；
- 发布步骤带 `--ignore-scripts`：`prepublishOnly` 的检查和构建只在 `check` job 跑一次，持有 OIDC 权限的步骤不执行包脚本；
- provenance 由可信发布自动生成；工作流仍显式带 `--provenance`，两处一致。

`dry_run=true` 只验证构建、打包和「版本是否已存在」，**不验证发布授权**：`npm publish --dry-run` 不会触发 OIDC 交换，trusted publisher 配错、environment 不匹配这类问题只会在真实发布时暴露。

一次性配置（在 npmjs.com 上做，不在仓库里）：打开包 **Settings → Trusted Publisher → GitHub Actions**，填写

| 字段                 | 值                                                                            |
| -------------------- | ----------------------------------------------------------------------------- |
| Organization or user | `ygzhang-lab`                                                                 |
| Repository           | `dsh-plugin-codex-coding`                                                     |
| Workflow filename    | `publish.yml`                                                                 |
| Environment          | 留空（工作流没有声明 `environment`；填了就必须在 job 上声明同名 environment） |

注意可信发布只能给**已经存在**的包配置：包还没发布过时，首次发布仍然要用一次 token（或本机 `npm publish` 登录会话），发布成功后再补上 trusted publisher，之后就能删掉 `NPM_TOKEN` secret。

一次发版的完整步骤：

1. 提升 `package.json` 的 `version`，并在 [`CHANGELOG.md`](CHANGELOG.md) 追加对应条目；
2. 提交并推送；
3. 打 tag 并推送，例如 `git tag v0.2.2-rc.6 && git push origin v0.2.2-rc.6`（tag 只用于标记该版本对应的提交，**不会**触发发布）；
4. 手动 Run workflow，先 `dry_run=true` 跑一次，确认无误再 `dry_run=false`。

工作流带「版本已存在就跳过」的守卫，重复触发不会重复发布同一个版本；忘改版本号时同样会被跳过，不会报错。守卫是 fail-closed 的：只有 registry 明确返回 404 才认为「未发布」，查询超时、限流或 5xx 会让工作流失败而不是继续发布。

也可以用 CLI 触发：

```bash
gh workflow run publish.yml -f dist_tag=latest -f dry_run=false
```

### 目录

```text
cordis.patch.yml       bundle 行 + Codex Coding 预设声明
src/index.ts           Host 设置服务（dshCoding）
src/preset.ts          预设内的契约注册、工具、推理策略、插件/Skill 限制
src/bundled-skills.ts  内置 Skill 的发现、frontmatter 解析与 codex-bundled provider
src/prompt.ts          Codex 风格交付契约与工作流模式（coding:contract）
src/mode.ts            工作流模式状态与手动切换说明
src/workflow.ts        工作流模式的会话投影与逐轮模式快照（卡片读取）
src/language.ts        会话语言判定（DSH 界面语言 → 操作系统语言 → 宿主语言 → 英文）
src/system-language.ts 操作系统界面语言探测（macOS AppleLanguages，仅 Host）
src/patch.ts           Codex patch 解析与 hunk 应用
src/apply-patch.ts     apply_patch 工具、fs/sandbox 集成
src/config.ts          配置、插件工具映射、复杂度分类器
src/reasoning.ts       推理等级选择与模型能力适配
src/reasoning-projection.ts 推理等级的会话投影（卡片读取）
src/context.ts         coding_context 的仓库快照
src/client/index.ts    Desktop / Web 配置页
scripts/build.mjs      构建：注入 README 到客户端、生成类型与 entry
locale/*.json          bundle 标题/简介与 meta.detail（插件页长说明改用 detail）
locale/detail.*.md     插件页顶部简短说明；完整 README 在配置页的文档二级页面
skills/                随包内置的开源 Skill（每个目录一个 SKILL.md）
test/                  单元与预设注册测试
```

## 更新日志

按版本记录修复与变更，见 [`CHANGELOG.md`](CHANGELOG.md)。

## 后续版本更新计划

- **评估内置 `apply_patch` 是否替换自定义实现**：DSH 0.2.2-rc.2 的 `@deepseek-ai/dsh-tool-fs` 新增了内置 `apply_patch` 工具（配置项 `applyPatch`，默认关闭）。本插件目前继续注册自己的 `apply_patch`；后续版本会在测试和评估后决定是否改用内置实现替换。

## 已知问题（DSH 宿主，待修复）

- **多子任务执行完后「任务」面板可能停在第一个任务**：任务被拆成多个待办（`todo_write`）时，全部子任务已完成、最终结果也已输出，但界面上的「任务」面板仍显示第一个任务在 `in_progress`，造成「任务没执行完」的错觉。
  - 该面板由 DSH 宿主渲染：数据来自 `@deepseek-ai/dsh-tool-todo` 注册的 `todos` 会话投影，界面由 `@deepseek-ai/dsh-client-ui-conversation` 的 `TodoDock`/`TodoPanel` 绘制。本插件不注册 `conversation.input.dock`，也不渲染任何待办 UI，只通过提示词要求模型维护清单。
  - 会话日志能证明数据侧是正确的：多步任务最后一次 `todo/write` 快照都是全部 `completed`，因此问题在宿主的投影刷新/渲染，而不是模型没更新或插件丢了事件。
  - 对话流中的每张「更新任务清单」卡片按调用分别记录，第一张永远显示当时的初始清单，这是宿主的按调用记录设计，不是实时进度；实时进度请看输入框上方的「任务」面板。
  - 已记录到 [`CHANGELOG.md`](CHANGELOG.md) 的 `0.2.2-rc.4` 条目，标记为 DSH 宿主固有问题，待 DSH 修复；本插件不做规避性改动。

## 已知限制

- 类型声明直接来自 DSH npm 包自带的 `lib/types`，插件不再维护本地 shim；DSH 升级导致 API 类型变化时，`pnpm typecheck` 会直接暴露。
- 自动等级是确定性启发式，不调用额外模型；默认 `Low`，只有明确的多文件、或功能模块审查/重构信号才升 `High`，`Max` 只由项目级或无法修复信号触发。若分类器低估，可在会话内用 `coding_reasoning(effort="max")` 覆盖。
- 若入口点没有 `agent.model` 或 `llm` 服务（例如某些一次性 runner），推理等级切换会安全跳过；`coding_reasoning` 会显示 `(effort not applied)`。Skill、插件工具限制和自定义工具仍可用。
- `apply_patch` 需要 Agent 作用域内有 `ctx.fs`；没有文件系统服务时该工具不会注册，原生 `read` / `edit` / `write` 仍可用。
- `apply_patch` 的删除/移动依赖底层文件系统的 `deleteFile`；某些远程或只读后端不提供，此时会明确报错，可改用原生工具或 `bash`。
- 工作流模式目前是**提示词级约束**，不会硬性禁用编辑工具；`consult` 下模型仍可调用只读工具，是否编辑由契约和用户指令约束。需要硬门禁时再升级到动态模式提示词或工具限制。
- `coding_mode` 的手动覆盖保存在当前 Agent 会话内；重启或新建会话后恢复 `auto`。
- 配置页只展示该预设已知的 DSH 工具插件，不展示任意第三方 bundle。

## 设计参考

交付契约、`apply_patch` 单工具多文件编辑、严格 patch 诊断和「工作原则」组织方式参考了
[`@shuind/dsh-codex-harness`](https://github.com/shuind/dsh-codex-harness)。
本插件保留 DSH 原生工具与推理策略，不引入 Codex 的 `exec_command` / `write_stdin` / `update_plan` 重复层。

## License

MIT
