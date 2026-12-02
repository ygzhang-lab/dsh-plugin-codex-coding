# 更新日志

本文件记录 `dsh-plugin-codex-coding` 的发布变化，格式参照 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。版本号规则与 DSH 的对应关系见 README 的[版本策略](README.md#版本策略)。

## [0.2.2] - 2026-12-03

### 变更

- **最终版本**：插件定为 `0.2.2`，是项目的最后一个版本。本版**只有文档更新**、没有功能变更与缺陷修复：README 增加停止维护提示与迁移说明（中英文）、两条 locale 简介补充停更提示、本更新日志同步；源码、提示词、工具行为与依赖范围都与 `0.2.2-rc.5` 一致，`engines.dsh` 仍为 `>=0.2.2-rc.5 <0.3.0`。
- **停止维护**：本插件不再跟进 DSH 的版本迭代，也不再新增功能或修复缺陷。工程化任务的执行 → 验证 → 交付改由新插件 [`dsh-coding`](https://www.npmjs.com/package/dsh-coding) 承担（源码：[ygzhang-lab/dsh-coding](https://github.com/ygzhang-lab/dsh-coding)）；本仓库只保留现状说明与历史记录。

## [0.2.2-rc.5] - 2026-11-20

### 变更

- **版本线与 DSH 0.2.2-rc.5 对齐**：`engines.dsh` 下界从 `0.2.2-rc.4` 提升到 `>=0.2.2-rc.5 <0.3.0`，peer 依赖 `@deepseek-ai/dsh-llm`、`@deepseek-ai/dsh-tools` 同步收窄；开发依赖升到 `0.2.2-rc.5`。插件源码、提示词与工具行为没有变化。
- **按 rc.4 → rc.5 的包内容核对适配**：对 npm 上 DSH 依赖树中的全部 `@deepseek-ai/*` 包逐包比较后，本插件直接消费的 `dsh-llm`、`dsh-tools`、`dsh-agent`、`dsh-session`、`dsh-system-prompt`、`dsh-fs-local`、`dsh-fs-sandbox`、`dsh-user-approval`、`dsh-scope`、`dsh-session-projection` 的 `lib`（含 `lib/types`）没有差异；`agent.model.select()`、`sessionProjections.snapshot()`、`agents.turnBoundaryOf()`、`ctx.fs.deleteFile()`、`ctx.tools.restrict()` 等调用点不需要改动。预设挂载的 `dsh-agent-preset`、`dsh-persona`、`dsh-tool-bash`、`dsh-tool-fs`、`dsh-tool-fs-search`、`dsh-tool-jobs`、`dsh-tool-todo`、`dsh-tool-skill`、`dsh-skill-filesystem` 与 compaction 相关包同样没有差异。
- **Web 搜索相关变更不影响本插件挂载**：rc.5 的差异主要是 Web 搜索/设置相关包（`dsh-base`、`dsh-web`、`dsh-tool-web`、`dsh-web-search-deepseek`、`dsh-client-ui-settings-web-search`）、生成的 API 目录（`dsh-api-remotes`、`dsh-tool-cordis`、`dsh-client-modules`）与文档。本插件的 `@deepseek-ai/dsh-tool-web` 配置仍只有 `fetch: true` 与 `searchTimeoutMs: 60000`，该包 rc.5 的配置 schema 与类型声明未变；插件不设置 `searchProvider`，新的默认选择逻辑由宿主自行生效。
- **宿主随附依赖未变**：`@deepseek-ai/cordis` `~4.1.0`、`@deepseek-ai/schemastery` `~3.19.0`、`zod` `4.6.6` 与 rc.4 相同，因此除版本线外不需要调整依赖。本机 DSH Desktop `0.2.2-rc.5` 下 `pnpm typecheck`、`pnpm test`、`pnpm build` 通过。

## [0.2.2-rc.4] - 2026-11-19

### 变更

- **版本线与 DSH 0.2.2-rc.4 对齐**：`engines.dsh` 下界从 `0.2.2-rc.3` 提升到 `>=0.2.2-rc.4 <0.3.0`，peer 依赖 `@deepseek-ai/dsh-llm`、`@deepseek-ai/dsh-tools` 同步收窄；开发依赖升到 `0.2.2-rc.4`。插件源码与工具行为没有变化。
- **按 DSH 0.2.2-rc.4 更新说明核对依赖**：rc.4 是 rc.3 的补丁式发布，只修「模型请求收到异常消息响应」与「LiveShare 在桌面端无法创建分享」两项，没有改动本插件消费的 `agent.model.select()`、`sessionProjections.snapshot()`、`agents.turnBoundaryOf()` 等接口。`@deepseek-ai/dsh-llm`、`@deepseek-ai/dsh-tools` 在 rc.3 → rc.4 之间依赖清单相同（内部包版本号随发布线递增）；宿主随附的 `@deepseek-ai/cordis` `~4.1.0`、`@deepseek-ai/schemastery` `~3.19.0`、`zod` `4.6.6` 也没有变化，因此除版本线外不需要调整依赖。

### 已知问题（DSH 宿主，待修复）

- **多子任务会话结束后「任务」面板可能停在第一个任务**：DSH 0.2.2-rc.2/rc.3（插件 `0.2.2-rc.2`/`0.2.2-rc.3`）下，任务被拆成多个待办（`todo_write`）执行时，全部子任务已完成、最终结果也已输出，但界面上的「任务」面板仍显示第一个任务处于 `in_progress`，看起来像没执行完。
  - **定位**：该面板由宿主渲染，不在本插件内。面板读取 `@deepseek-ai/dsh-tool-todo` 注册的 `todos` 会话投影，由 `@deepseek-ai/dsh-client-ui-conversation` 的 `TodoDock`/`TodoPanel` 绘制；插件只注册每轮的「工作流模式」卡片与 `/workflow` 命令行，不注册 `conversation.input.dock`，也不渲染任何 todo UI。
  - **证据**：会话日志中多步任务最后一次 `todo/write` 快照都是全部 `completed`，说明数据已正确写入、最终结果已产出；剩余问题在宿主的投影刷新/渲染环节。对话流里每张「更新任务清单」卡片按调用分别记录，第一张永远显示当时的初始清单，属于宿主的按调用记录设计，不是实时进度。
  - **结论**：标记为 DSH 宿主固有问题，待 DSH 修复；本插件不做规避性改动（插件侧只通过提示词要求模型维护待办，无法改变宿主渲染）。

## [0.2.2-rc.3] - 2026-11-16

### 新增

- **内置开源 Skill**：插件包新增 `skills/`（19 个 Skill：Vue、VueUse、Vite、Vitest、VitePress、Nuxt、Pinia、pnpm、Slidev、tsDown、Turborepo、UnoCSS、Go/Java/Python/FastAPI 规范等）。DSH 的 profile patch 是静态 YAML，无法把 `bundledSkillDir` 指向插件安装目录，因此 Coding 预设注册自己的 `codex-bundled` provider（`source: bundled`、rank 600），只在该预设作用域生效；项目/用户目录的同名 Skill 仍按更低 rank 优先。README 新增内置 Skill 清单与来源致谢；`fastapi`、`java-best-practices`、`python-best-practices` 标注来源 [eggboy/skills](https://github.com/eggboy/skills)（该仓库未声明许可证）。
- 设置项「本地 Skill」改名为「Skill」，允许/禁止现在同时覆盖内置与本地 Skill；`localSkills` 配置键不变。
- `yaml` 从 devDependency 改为运行时依赖，用于解析内置 Skill 的 frontmatter；构建时保持 external，与 `zod` 一致。

### 移除

- **移除内置 Skill `web-design-guidelines`**：其 `SKILL.md` 要求模型在每次审查前用 `WebFetch` 拉取 `raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md`，并按其中的规则和输出格式执行；该内容不在包内、未固定 commit，属于间接提示注入面，故不再随包提供。README 的清单、来源致谢与 Skill 计数同步为 19。

### 变更

- **收紧内置 Skill 的破坏性/全局命令示例**：四个受影响的 `SKILL.md` 新增 `Safety boundaries` 一节。`pnpm` 的清理命令改成项目内显式路径（`./node_modules`、`./dist`），`chmod ~/.pnpm-store` 改为先用 `pnpm store path` 定位、只处理实际 store，`link --global`/`add -g`/`publish` 标注全局与发布影响，CI 的 `config set` 加 `--location project`；`tsdown` 的 release 示例改用 `rm('dist')` + `execFileSync`，去掉自动 `npm publish`，清理改用 `tsdown --clean`；`nuxt` 的 `npm i -g vercel/netlify-cli` 改为 `npx`，`rsync` 加 `--dry-run` 与占位主机，容器加 `--rm`；`slidev` 改为项目内安装 CLI，并注明 `${PWD}` 读写挂载风险。
- **开发依赖对齐 DSH 0.2.2-rc.3**：`@deepseek-ai/dsh-llm`、`@deepseek-ai/dsh-tools` 升到 `0.2.2-rc.3`，`@deepseek-ai/cordis` 升到 `4.1.0`，`@deepseek-ai/schemastery` 升到 `^3.19.0`，`zod` 升到 `4.6.6`，与本机 DSH 内置版本一致；`pnpm typecheck` 与 240 个测试在 rc.3 的类型定义下通过。

### 兼容性

- `engines.dsh` 与 `peerDependencies` 中的 `@deepseek-ai/dsh-llm`、`@deepseek-ai/dsh-tools` 下界统一为 `>=0.2.2-rc.3 <0.3.0`（此前 peer 仍是 `>=0.2.1-rc.5`）。DSH 0.2.2-rc.2 及更早版本会被 `incompatible-version` 拦下，需先升级 DSH。

## [0.2.2-rc.2] - 2026-11-12

### 修复

- **`apply_patch` 的删除与移动在 DSH 0.2.2-rc.2 上失败**：DSH 的 `ctx.fs` 只提供 `deleteFile(target, expected, signal, policy?)`（`@deepseek-ai/dsh-fs-local`、`dsh-fs-sandbox` 均如此），没有旧名 `remove`。插件仍按旧名调用，于是 `*** Delete File:` 直接报 `apply_patch: deleting files is not supported by the configured filesystem`，`*** Move to:` 报 `apply_patch: the filesystem no longer supports deletion`；`Add` / `Update` 不受影响。改为 `fs.deleteFile()`，版本守卫仍是 `{ version }`；移动保持“先以 `createIfAbsent` 写目标、再删除源”的既有顺序，不依赖 `moveFile`。
  - `FileSystemLike` 接口同步改名，并注明 DSH 0.2.2 的契约字段。
  - 测试用 `MemoryFs` 从 `remove` 改为 `deleteFile`，回归用例改为“后端没有 `deleteFile` 时拒绝删除”，避免 mock 再次与真实 API 漂移而让该问题漏测。

### 变更

- **会话投影读取迁移到 DSH 0.2.2 支持的 `snapshot()`**：`sessionProjections.stateOf(session, key)` 在 0.2.2 已弃用，首次读每个 key 会写一条 `logger.warn`。工作流/推理两个投影改读 `sessionProjections.snapshot(session, [key]).values[key]`（只计算选中的客户端可见单元）；`turnBoundary` 改走 `agents.turnBoundaryOf(session)`；`todos` 改读 `snapshot(session, ['todos'])`（todo 工具注册的投影自带 wire view）。插件不再调用任何弃用投影读取，也不再产生弃用告警。
- `coding_reasoning` 的诊断输出把 `agents` 一并列出，便于定位 `turnBoundary` 服务不可见的情况。
- **插件页不再整篇铺开 README，改为二级页面**：DSH 的 bundle 页把包内 README 当作长说明直接渲染，且渲染器设置了 `omitHtml`，在那边用 `<details>` 折叠会被丢弃。现在 `locale/zh.json`、`locale/en.json` 的 `meta.detail` 指向 `locale/detail.zh.md` / `locale/detail.en.md` 的简短说明；完整 README 在构建时由 `scripts/build.mjs` 注入客户端 bundle，配置页顶部只留一个「插件说明及使用文档」入口，点击后切换到二级页面，用 `markdown-to-jsx` 渲染成 HTML 全文（表格、代码块、标题、链接）。页面顶部「← 返回」与底部左下角「← 返回 插件配置」都能回到配置页。未经过构建的运行环境（如单测）显示“未找到随包发布的说明文档”。
- 客户端新增构建期依赖 `markdown-to-jsx`（仅打入 client bundle，运行时不从 profile 解析）。

### 兼容性

- `engines.dsh` 下界收窄为 `>=0.2.2-rc.2 <0.3.0`：会话投影读取改用 `sessionProjections.snapshot()` 与 `agents.turnBoundaryOf()`，只在下界版本起确认可用；安装/升级时由 DSH 的 `incompatible-version` 检查拦下更早的 Host。

### 文档

- README 新增「后续版本更新计划」：记录 DSH 0.2.2-rc.2 的 `dsh-tool-fs` 内置 `apply_patch`（配置项 `applyPatch`，默认关闭），以及后续版本测试评估后再决定是否替换本插件自定义 `apply_patch` 的计划。
- README 把 `apply_patch` 删除/移动依赖的文件系统方法名从 `remove` 更正为 `deleteFile`，与 0.2.2 的 fs 契约一致。

## [0.2.2-rc.1] - 2026-11-06

### 新增

- **卡片推理行的「自动」链接**：推理来源显示为 `会话覆盖`（在输入框里手选过等级，或 `coding_reasoning` 设过）且卡片可交互时，行尾出现 `自动` 链接文本。点击后客户端通过 `modelDirectories` 服务对当前 provider/model 重新选择一次、但不带 `reasoningEffort`，Host 追加一条不含 effort 的 `model/selection`；`codingReasoning` 投影据此把 `userEffort` 与工具覆盖一起清空，下一轮重新交给分类器定档；不带 effort 的选择即使在轮次运行中也按“交还自动”折叠，其余选择保持原规则。该投影 `stateVersion` 递增（5 → 6），旧检查点按日志重新折叠。设置页固定的等级和历史卡片不显示该链接。

### 修复

- **自动推理等级把整轮打成失败（DSH 0.2.2）**：0.2.2 在 `agent/pre-step` 之前就定格本步的 selection，并禁止 `agent/request` 再改 `provider` / `model` / `reasoningEffort`，否则抛出 `agent/request proposed reasoning effort "high" after step preparation fixed "low"; use agent.model.select() before step preparation`。插件的旧写入路径 `sessionController.selectionFor()` 在该版本已被移除，`setEffort()` 实际上什么也没做，于是分类结果总在请求阶段才出现，与已定格的默认 `low` 冲突，整轮中止。
  - 删除 `agent/request` 监听；等级改为 `agent.model.select()` 写入会话的模型选择。
  - 在 `agent/inbox/claimed`（Host 定格 selection 之前同步派发）用预缓存的能力表同步定档，本轮第一步即生效；能力表未就绪时退回 `agent/pre-step`，从下一步生效，不再抛错。
  - `codingReasoning` 投影新增 `running`：只有空闲时出现的 `model/selection` 才算用户手选，插件自己的自动写入不会被回读成"用户选档"而把 `auto` 永久钉死。
  - 该投影 `stateVersion` 递增（3 → 5），旧检查点按日志重新折叠。
- **历史模式卡片仍会跟着当前状态变（rc.3 修复的遗漏边界）**：
  - **根因**：`conversation.chat.turnTail` 交给卡片的 `turn` 是槽位契约里的 `TurnLocation`（`{ kind, turn }`），不是数字。插件原来按数字读，`turn` 永远取不到值，于是每张卡都被当成"没有轮次"：`record` 找不到快照 → 推理等级行整行消失；按钮全部禁用。rc.3 之前则因为回退到实时模式，变成所有卡片跟着当前状态变。现在改为读 `turn.turn`（同时兼容直接传数字）。
  - 客户端只在 `turn === latest` 时把卡片当控件；缺少 `turn` 或 `latest` 的投影值一律按历史卡只读，不再回退到实时模式。
  - `latest` 改为只随 `turn/end` 前进：宿主的回合尾部卡片在 `turn/end` 才发布，若按 `turn/start` 前进，新一轮运行期间屏幕上最后一张卡片会被判成历史卡，整个对话没有任何可点的切换控件。
  - 在轮次中被强杀（只有 `turn/start`、没有 `turn/end`）的轮次不发布卡片，也不再补写快照。
  - 卡片冻结时若对应的推理快照还没落地（尾部与投影更新同刻到达），推理等级行回退到当前值，不再整行消失。
  - `codingWorkflow` 投影 `stateVersion` 递增（3 → 5），旧检查点按日志重新折叠。
  - 新增回归测试：同一张历史卡在投影多次更新后必须渲染出逐字节相同的 HTML。

### 兼容性

- `engines.dsh` 收窄为 `>=0.2.2-rc.1 <0.3.0`（原 `>=0.2.1-rc.5 <0.3.0`）。这条线只在 DSH 0.2.2 上工作：推理定档依赖 `agent.model.select()`，旧 Host 没有该服务，`agent/pre-step` 同样写不进去；而 DSH 只用 `engines.dsh` 判断能否安装，原来的范围会让 0.2.1.x 装上一个"自动等级静默失效"的版本。0.2.1.x 继续用 0.2.1 线。
- README 的兼容表与版本策略同步：删掉“更早版本走 pre-step 兜底”的说法，改为说明 0.2.1.x 会被 `engines.dsh` 直接拦下；`test/package.test.ts` 的断言随包清单一起更新。

### 文档

- README「推理等级自动切换」补充新的定档时机与 `agent/request` 契约；「与 DSH 输入框的模型/推理选择器」说明"运行中的选择视为插件自动写入"的取舍；「会话内模式卡片」补充 `latest` / `turn` 缺失时一律只读、缺 `turn/end` 的补写规则；「已知限制」把 `sessionController` 改为 `agent.model`。
- README 在插件介绍之后新增「快速使用方法」；「安装」新增 DSH 0.2.1.x / 0.2.2.x 与插件版本线的对应说明（`sessionController.selectionFor` 已弃用，两条线不通用）。

## [0.2.1-rc.3] - 2026-11-05

### 修复

- **macOS 桌面出现「中文界面、英文回答」**：DSH 桌面用用户的**登录 shell 环境**启动 Host，macOS 的登录 shell 通常导出 `LANG=C.UTF-8`，而窗口界面跟随的是系统语言（`AppleLanguages`）。现在自动模式的判定顺序为：设置项 → DSH 界面语言偏好 → **操作系统界面语言** → POSIX 环境变量 → `Intl` 默认区域。
  - `C`、`C.UTF-8`、`POSIX` 属于「没有语言信息」，不再被当成英文，而是跳过继续往下找。
  - 操作系统列表按顺序取第一个本插件支持的语言（`zh` / `en`），跳过 `ja`、`de` 等未支持项。
  - 新增 `src/system-language.ts`：仅 Host 使用，macOS 读 `defaults read -g AppleLanguages`，进程内只探测一次（1s 超时），失败静默回落，不影响 prompt 组装。
- **会话内模式卡片的历史项会跟着当前状态一起变**：之前每张卡片读的是会话级实时投影，任意一次模式切换或等级调整都会重渲染整段会话的所有卡片。现在卡片按轮冻结：
  - `codingWorkflow` 与 `codingReasoning` 投影新增 `latest` 与 `turns`（逐轮快照），折叠日志里已有的 `turn/start` / `turn/end`，不新增事件类型；`stateVersion` 2 → 3，旧检查点作废并按日志重新折叠。
  - 新一轮一开始（`turn/start`）上一轮卡片即锁定：按钮置灰禁用，`aria-pressed` 只标记当时生效的模式，切换提示与错误文案隐藏。
  - 历史卡片的推理行用该轮快照，不再读当前设置固定值或最近一次请求；历史最多保留 100 轮。

### 变更

- 人设新增身份回答约束：被问「你是谁」时只回答角色与优化目标，不复述 runtime context，不输出 GUI URL。
- **点模式卡片不再往对话里灌一整段命令输出**：卡片通过宿主的 `workflow` 命令切换模式，DSH 会为每次命令追加 `command/run` / `command/done` 并渲染成通用命令卡片（`workflow` + 整段 `workflow mode set to ...`）。现在客户端向 keyed 插槽 `conversation.chat.commandview` 注册 key `workflow` 的渲染器，替换成一行确认（`workflow · 工作流模式 → 问答模式`）：
  - 命令生命周期仍写入会话日志，模式投影照常从 `command/run` 折叠，刷新/恢复会话后卡片状态一致；
  - 切换失败时该行显示 handler 给出的原因（红色），运行中不渲染；
  - 不带参数的 `/workflow` 是查看状态，保留完整说明。
- **npm 发布改为 OIDC 可信发布**：`.github/workflows/publish.yml` 不再读 `NPM_TOKEN` / `NODE_AUTH_TOKEN`，改为用工作流的 `id-token: write` 在 `npm publish` 时换取短期凭证。
  - 去掉 `actions/setup-node` 的 `registry-url`：它写入的 `_authToken` 行会让 npm 跳过 OIDC 交换。
  - 新增 npm ≥ 11.5.1 的显式校验（major/minor/patch 三段都比较），版本不够直接失败，而不是无提示地回退到空 token。
  - 拆成 `check` / `publish` 两个 job：`id-token: write` 只挂在 `publish` 上，该 job 只下载 `check` 上传的 `lib/` artifact 并执行 `npm publish --ignore-scripts`，安装与构建不再持有 OIDC 权限，也不会把 `prepublishOnly` 再跑一遍。
  - 「版本已存在就跳过」的守卫改为 fail-closed：只有 registry 明确返回 404 才算未发布，查询超时、限流、5xx 一律失败退出。
  - Node 版本改用 `.node-version`（`node-version-file`），两个 job 都加 `timeout-minutes: 15`。
  - provenance 由可信发布自动生成，工作流仍保留显式 `--provenance`。

### 文档

- README「语言」补上操作系统语言这一步，并说明 macOS 桌面为什么会走到它。
- README「会话内模式卡片」补充历史卡片只读的规则：何时锁定、按钮状态、刷新后仍显示旧值。
- README「会话内模式卡片」说明命令回显被压缩成一行确认的范围与例外。
- README「发布工作流」补上 npm 可信发布的一次性配置步骤（Trusted Publisher 字段、环境留空、首次发布仍需 token 的限制）。

## [0.2.1-rc.2] - 2026-11-05

### 新增

- 新增 `coding:language` 动态提示与 `language` 设置：`auto` 先读 DSH 界面语言偏好，再回退宿主 locale，只发 `zh` / `en`。
- 新增语言解析、推理投影、快照稳定性的测试。
- 补齐客户端会话卡片、icon、locale 与构建脚本。

### 变更

- 插件与 bundle 行由 `dsh-plugin-coding` 更名为 `dsh-plugin-codex-coding`，预设改称 **Codex Coding**。
- 精简 `coding:contract`（5853 → 4489 字符）：五类任务打法并入五个阶段，Working principles 压到两行，并加体积护栏测试。
- `coding:workflow` 只写推理等级来源，不再写每轮都变的 level 与分类依据，避免 runtime-context 快照整条重复追加。

## [0.2.1-rc.1] - 2026-11-05

### 新增

- 首个发布：Codex Coding 预设、`apply_patch` 补丁工具、问答 / 审查 / Codex 三模式工作流、推理等级自动切换、本地 Skill 与 DSH 插件工具开关。

[0.2.2]: https://github.com/ygzhang-lab/dsh-plugin-codex-coding/releases/tag/v0.2.2
[0.2.2-rc.5]: https://github.com/ygzhang-lab/dsh-plugin-codex-coding/releases/tag/v0.2.2-rc.5
[0.2.2-rc.4]: https://github.com/ygzhang-lab/dsh-plugin-codex-coding/releases/tag/v0.2.2-rc.4
[0.2.2-rc.3]: https://github.com/ygzhang-lab/dsh-plugin-codex-coding/releases/tag/v0.2.2-rc.3
[0.2.2-rc.2]: https://github.com/ygzhang-lab/dsh-plugin-codex-coding/releases/tag/v0.2.2-rc.2
[0.2.1-rc.3]: https://github.com/ygzhang-lab/dsh-plugin-codex-coding/compare/v0.2.1-rc.2...v0.2.1-rc.3
[0.2.1-rc.2]: https://github.com/ygzhang-lab/dsh-plugin-codex-coding/compare/v0.2.1-rc.1...v0.2.1-rc.2
[0.2.1-rc.1]: https://github.com/ygzhang-lab/dsh-plugin-codex-coding/releases/tag/v0.2.1-rc.1
