# 宿主差异线索

用于步骤 3 与流程 A。本表是**核对线索，不是规则**：发现路径与字段会随版本变化，执行前按当前宿主实际行为复核。

核对日期：2026-12-16（Antigravity 2.41.1 全局规则实测；其余条目为 2026-12-11）。证据级别：**[实测]** 本机导出模型可见 prompt、解码安装包、读取宿主内建文档或观察实际目录；**[文档]** 厂商官方文档；**[推断]** 二进制字符串或代码符号，未运行验证。证据不足的单元格保留「待确认」，不写推断为结论。

## 列含义

| 列 | 说明 |
| --- | --- |
| 用户级入口 | 该宿主读取的个人全局指令文件或设置项 |
| 项目约定入口 | 项目级共享事实的入口 |
| 能否读项目根之上 | 组织层能否靠上级目录承载 |
| 项目 Skill | 项目级 Skill 的发现目录 |
| 用户级 Skill | 全局 Skill 的发现目录 |
| 验证状态 | 实测 / 文档 / 推断 / 待确认，按最高证据级别填 |

## 总表（2026-12-16 核对 Antigravity，其余 2026-12-11）

| 宿主 | 用户级入口 | 项目约定入口 | 能否读项目根之上 | 项目 Skill | 用户级 Skill | 验证状态 |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Code 2.1.337 | `~/.claude/CLAUDE.md`；managed 策略另行加载 | 逐级 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md`；以上都无时读 `AGENTS.md` | 能（会话开始读 cwd 及全部上级） | `.claude/skills/` | `~/.claude/skills/` | 文档 + 实测 |
| Codex 0.175.0 | `$CODEX_HOME/AGENTS.override.md` 优先，否则 `AGENTS.md` | Git 根 → cwd 每层 `AGENTS.override.md` → `AGENTS.md`，合计 32 KiB | 不能（Git 根为界） | `.agents/skills/`（文档口径） | `$CODEX_HOME/skills/` 与插件缓存 | 实测（prompt-input） |
| dsh 0.2.2-rc.5 | `$DSH_HOME/AGENTS.md` → `$DSH_AGENTS_HOME/AGENTS.md`（默认 `~/.dsh`、`~/.agents`），各 64 KiB | `.git` 标记的项目根 → cwd 每层 `AGENTS.md`、`CLAUDE.md`，另加 `.local.md` overlay | 不能（项目根为界） | `<repo>/.dsh/skills`、`<repo>/.agents/skills` | `$DSH_HOME/skills`、`$DSH_AGENTS_HOME/skills` | 实测（包内文档） |
| Antigravity 2.41.1 | `~/.gemini/AGENTS.md`（standalone，无需 frontmatter；另支持 `~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md` 与 modular `~/.gemini/config/rules/*.md`） | cwd → repo 根逐层 `GEMINI.md` 或 `AGENTS.md`，整目录生效、去重 | 不能（repo 根为界） | `.agents/skills/`（cwd → repo 根每层） | `~/.gemini/config/skills/` | 实测（全局规则） |
| ZCode 4.1.2 | `~/.zcode/AGENTS.md`（`/init` 明示不写用户默认） | `<workspace>/AGENTS.md` | 待确认，证据指向 workspace 根为界 | `<ws>/.zcode/skills`、`<ws>/.agents/skills` | `~/.zcode/skills`、`~/.agents/skills` | 推断（安装包符号）+ 文档 |
| Xcode 27.2 | 无通用全局指令文件；集成 Codex/Claude Code/Gemini 会话时各用其全局配置 | 项目 `AGENTS.md`（`/init` 生成，已存在则跳过） | 待确认 | Xcode 插件内的 `skills/` | 插件市场 / 导入其它宿主用户级 Skill | 推断（二进制字符串） |
| Cursor / Grok Build | Cursor User Rules 在应用内（无公开文件路径）；Grok 另读 `~/.grok/rules` 等 | `.cursor/rules/*.mdc`；根与子目录 `AGENTS.md` 合并、子目录优先 | 待确认（Grok Terminal UI 以含 `.git` 目录为项目根） | `.cursor/skills`、`.agents/skills`；Grok 另有 `.grok/skills` | `~/.cursor/skills`、`~/.agents/skills`；Grok 另有 `~/.grok/skills` | 文档 + 本机观察 |

## Claude Code（2026-12-10 文档核对，2026-12-11 复核 2.1.337）

- 用户级入口：`~/.claude/CLAUDE.md`；managed 策略与 `~/.claude/rules/` 同时加载，且不计入下述判断。
- 项目约定：`CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md`；v2.1.277+ 在默认设置下，工作目录及上级目录都没有这三类文件时改读 `AGENTS.md` 与 `.claude/AGENTS.md`。
- 项目指令设置：claude-md-or-agents-md（默认）、claude-md-and-agents-md、claude-md、managed-only；只从 `~/.claude/settings.json`、`--settings` 或 managed settings 读取，项目/本地设置无效。设置键为 `pluginConfigs["cc-plugin-agents-md@builtin"].options.instructionFiles`（2.1.285 前为 `agents-md@builtin`）。
- AGENTS.md 细节：会话开始时读取工作目录及全部上级目录；子目录 AGENTS.md 按需加载；文件内 `@path` 导入会展开；不读 `AGENTS.local.md`、`AGENTS.override.md` 与 `.agents/` 下内容。
- 陷阱：工作目录或上级目录出现 CLAUDE.md 或 CLAUDE.local.md 时，默认模式下 AGENTS.md 静默不再读取。
- 能否读项目根之上：能。可承载组织层，但其它宿主不一致，不能作为唯一分发方式。
- 项目 Skill：`.claude/skills/`；用户级 Skill：`~/.claude/skills/`。
- 组织级 managed 策略：macOS 为 `/Library/Application Support/ClaudeCode/CLAUDE.md`，需管理员配置，不是跨宿主方案。

## Codex（2026-12-10 文档核对，2026-12-11 用 prompt-input 实测 0.175.0）

- 全局范围：`$CODEX_HOME`（默认 `~/.codex`）下 `AGENTS.override.md` 或 `AGENTS.md`，只取第一个非空文件；override 覆盖同层 AGENTS.md，慎用。
- 项目范围：从项目根（通常是 Git 根）向下走到当前目录，逐层按 `AGENTS.override.md`、`AGENTS.md`、备选文件名取第一个非空文件；越靠近当前目录优先级越高。
- 找不到项目根时只查当前目录；**不读取 Git 根之上的 AGENTS.md**。
- 合并内容达到 `project_doc_max_bytes`（默认 32 KiB）后停止。
- 实测观察：导出模型可见 prompt 时，用户级 AGENTS.md 与项目文档被合并进同一段指令，用户级在前，项目部分按 cwd 生效；Skill 来源根同时列出用户级目录、内建 system skills 与插件缓存目录。
- 项目 Skill：`.agents/skills/`（文档口径，仓库内向上扫描至 Git 根）；用户级 Skill：`$CODEX_HOME/skills/`。

## DeepSeek Harness（dsh，2026-12-11 解码安装包内文档，0.2.2-rc.5）

- 用户级指令链：`$DSH_HOME/AGENTS.md`（默认 `~/.dsh/AGENTS.md`）→ `$DSH_AGENTS_HOME/AGENTS.md`（默认 `~/.agents/AGENTS.md`），两链各限 64 KiB；两条都读，不是二选一。
- 项目指令链：以 `.git` 标记的项目根为起点，到 cwd 每层读 `AGENTS.md`、`CLAUDE.md`，重复内容只渲染一次；再叠加 `AGENTS.local.md`、`CLAUDE.local.md` 本地覆盖；`@path` 导入不展开。
- 项目根之上不读，用户级靠上述两条链。
- 项目 Skill 扫描根按优先级：`<repo>/.dsh/skills` > `<repo>/.agents/skills` > 自定义目录 > `$DSH_HOME/skills` > `$DSH_AGENTS_HOME/skills` > 内建目录。
- Skill 只认根层：`<name>/SKILL.md` 或顶层 `<name>.md`，不递归发现；目录被监听，frontmatter 改动即刷新目录。
- 结论：dsh 是少数同时读 `AGENTS.md` 与 `CLAUDE.md` 的宿主，也是用户级 `.agents` 目录的实际消费者之一。

## Antigravity（2026-12-16 复核 2.41.1，全局规则实测）

- 定制根两处：项目内 `.agents/`（cwd → repo 根每层都认）、全局 `~/.gemini/config/`；Skill 放定制根下 `skills/`。Personal 作用域还包括 `~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md` 与 `~/.agents/skills/`。
- `skills.json`、`plugins.json` 可注册外部目录：`entries` 直接列路径（目录只扫一层），`inherits` 继承其它配置文件；路径支持绝对、`~/` 与 workspace 相对。
- 规则：目录级 `GEMINI.md` 或 `AGENTS.md`，cwd → repo 根逐层加载并对子目录生效，自动去重；单文件上限 24,000 字节（按展开后的 `@` 文件引用计算），always-on 与全局规则共享 20,000 token 预算，超预算降级为路径指针。
- 全局规则（[Rules 文档](https://antigravity.google/docs/rules/)，2026-12-16 访问）：standalone global files 为 `~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md`，无需 YAML frontmatter、始终生效（可加 `description`）；modular `~/.gemini/config/rules/*.md` 须以合法 YAML frontmatter `trigger` 开头（`always_on` / `model_decision` / `glob` / `manual`）。官方原文建议“Prefer placing `always_on` rules directly in `AGENTS.md` when you do not need frontmatter.” `~/.gemini/config/rules.json` 可加载共享规则。
- 2.41.1 实测：`~/.gemini/config/rules/global.md`（`trigger: always_on`）能加载，UI 的 Skills & Rules 52→53，标 `Global: Installed in ~/.gemini/config/rules`。把同一正文改投 `~/.gemini/AGENTS.md`（standalone、无 frontmatter）后同样被识别为 `Global: Installed in ~/.gemini/AGENTS.md`，计数仍 53，新会话只回复了规则中的优先级链原文；整份 always-on 用 standalone 入口，不再往 modular rules 放。缺 frontmatter 的 `rules/*.md` 会报 `Invalid rule trigger: CORTEX_MEMORY_TRIGGER_UNSPECIFIED`，standalone 无此要求。
- [Customization discovery 文档](https://antigravity.google/docs/customization-discovery/)把 rules、skills、custom agents、plugins、hooks、MCP 统称为 customizations，分为 Workspace 与 Personal 两个 scope；规则全部累计，同名冲突优先级只适用于 skills/agents。项目 `.agents/rules/*.md` 已列明，本机未单独实测。
- MCP 全局配置：`~/.gemini/config/mcp_config.json`。

## ZCode（2026-12-11 解码安装包，4.1.2）

- 全局指令：`~/.zcode/AGENTS.md`；项目指令：`<workspace>/AGENTS.md`。`/init` 的提示原文明确「目标是 workspace 根，不是用户默认 `~/.zcode/AGENTS.md`」。
- `CLAUDE.md` 只出现在记忆提示文案里，未作为指令候选。
- 项目配置：`zcode.json` 或 `.zcode/config.json`；hooks 根、workflows 目录同在 `.zcode/` 下。
- Skill 根（安装包内函数名实证）：用户 `~/.zcode/skills`、`~/.agents/skills`；workspace `<ws>/.zcode/skills`、`<ws>/.agents/skills`。
- 插件候选清单：`.zcode-plugin/plugin.json`、`.claude-plugin/plugin.json`、`.codex-plugin/plugin.json`；插件缓存 `~/.zcode/cli/plugins/cache`。
- 待确认：workspace 根之上的读取行为、`.zcode/skills` 的扫描层级，只有符号证据，未运行验证。

## Xcode（2026-12-11 分析二进制，27.2）

- 项目约定：`/init` 生成项目 `AGENTS.md`，已存在则跳过不覆盖；候选文件表里出现 `.git`、`.gitignore`、`AGENTS.md`、`CLAUDE.md`。
- 能力层：Xcode 的 Intelligence agent 走插件体系，插件可提供 skills、subagents、hooks、MCP；会话协议含 `listSkills`、`setSkillsExtraRoots`、`writeSkillConfiguration`，说明 skill 目录可由插件或设置注册，不保证有单一固定默认路径。
- 导入能力：可从 Gemini、Codex、Claude Code 导入；有 `ClaudeUserSkillImporter`，说明会吸收 `~/.claude/skills` 的 Skill。
- 配置与模板：`~/Library/Developer/Xcode/CodingAssistant/` 下按后端分目录（codex、ClaudeAgentConfig 等），另有模板覆盖目录。
- 待确认：「Xcode skills directory」的固定默认路径（二进制只暴露设置项名称与插件模型）、是否存在全局规则文件入口。
- 结论：Xcode 不读通用项目 Skill 目录，而是**导入**其它宿主或插件市场的 Skill 再下发；把它当「消费方」而不是「约定入口宿主」。

## Cursor / Grok Build（2026-12-10 文档，2026-12-11 本机观察）

- Cursor 项目约定：`.cursor/rules/` 只认 `.mdc` 且需 description、globs、alwaysApply frontmatter；项目根与子目录 `AGENTS.md` 合并，子目录优先。
- Cursor User Rules：在应用内 Customize → Rules，无公开文件路径，属账号/应用内部存储，不是仓库文件；盘点时只能记「应用内设置」。
- Cursor Skill：项目 `.cursor/skills`、`.agents/skills`；用户 `~/.cursor/skills`、`~/.agents/skills`；兼容读 `.claude/skills` 与 `.codex/skills`，兼容为单向。
- Grok Build 文档口径：Project Rules 用 `.cursor/rules`；Terminal UI 读 `.grok/rules/*.md`、`.cursor/rules/*.md`、`.claude/rules/*.md` 全文，项目根为含 `.git` 目录；Skill 分两套（Agents Window：`.agents/skills`、`.cursor/skills` 与 `~/.agents/skills`、`~/.cursor/skills`；Terminal UI：`.grok/skills`、`~/.grok/skills`、`~/.agents/skills`）；subagent 分别 `.cursor/agents`/`~/.cursor/agents` 与 `.grok/agents`/`~/.grok/agents`。`~/.agents/skills` 是两界面唯一共读目录。
- 本机观察：`~/.cursor` 下有用户 Skill 目录、内建 Skill 目录与 agent 状态；`~/.grok` 下有主机数据与按账号缓存的技能清单，但未见独立 Grok Build 应用包；Grok 主机进程由 Cursor 应用内的运行时代码启动。
- 待确认：Cursor 是否读项目根之上；Grok Build 是否已独立发布、两者安装边界。

## 横切差异（决定「一套全局定义」能否成立）

| 维度 | 差异 |
| --- | --- |
| 指令继承范围 | Claude 能读 cwd 以上全部；dsh、Antigravity 到项目/repo 根；Codex、ZCode 到 Git/workspace 根；Cursor 根加子目录 |
| 大小限制 | Codex 32 KiB 合计；dsh 用户级 64 KiB、源 1 MiB；Antigravity 单文件 24 KB 且规则总预算 20K token；Claude 未设硬上限，靠分层 |
| CLAUDE.md | 只有 Claude Code 与 dsh 读；其余宿主不认，不能当跨宿主入口 |
| 共享 Skill 目录 | 项目级 `.agents/skills` 覆盖面最广（dsh、ZCode、Antigravity、Grok Agents Window、Cursor 单向）；Claude 需 `.claude/skills`；Codex 文档口径为 `.agents/skills` |
| 用户级共读目录 | 只有 `~/.agents/skills` 被 dsh、ZCode、Grok Terminal UI 共同读取；Claude、Codex、Antigravity 各用私有目录，组织不了单一全局目录 |
| 合并方式 | Codex 把用户级与项目文档合并进同一指令块；dsh 对重复内容只渲染一次；Antigravity 规则去重 |

## 结论

1. `AGENTS.md` 是事实上的跨宿主项目入口；项目级再加一个 `.agents/skills/` 即可覆盖多数宿主，Claude 项目 Skill 需补 `.claude/skills`，Xcode 走导入。
2. 用户级没有统一入口：全局正本必须生成到各宿主私有入口（Claude、Codex、dsh、ZCode、Antigravity 至少五个；Antigravity 的整份 always-on 用 standalone `~/.gemini/AGENTS.md`，modular `~/.gemini/config/rules/*.md` 需要 `trigger` frontmatter），不能只建一个目录。
3. 组织层不能靠上级目录：Codex 不读 Git 根之上、dsh/Antigravity 以项目根为界、ZCode 以 workspace 根为界，靠上级目录必有多宿主失效。个人侧默认放本机 `org-<name>.md`，用户级入口只放「当前组织 + 路径 + 适用条件」指针；团队级强制分发（每仓生成块 + CI）属组织职责，不作为个人侧默认方案。

## 待确认

| 项 | 现状 | 核对方法 |
| --- | --- | --- |
| Cursor 是否读项目根之上的 AGENTS.md | 文档未覆盖 | 在仓库子目录建会话，观察上级 AGENTS.md 是否生效 |
| Xcode skills 固定默认路径 | 二进制只暴露设置项名称 | 在 Xcode 设置与插件目录中实际配置一次并观察落点 |
| ZCode workspace 根之上与扫描层级 | 仅符号证据 | 在仓库内建 Skill 后观察目录刷新 |
| Grok Build 独立安装形态 | 未见独立应用包 | 确认官方安装方式与本机进程来源 |
| Antigravity 项目级 `.agents/rules/*.md` | 官方文档列明，本机未单测 | 在仓库放一条带 frontmatter 的规则，开新会话观察是否生效 |
| rulesync、Ruler 是否支持用户级输出 | 未核对 | 读项目文档与 CLI 参数 |

核对方法统一原则：查官方文档并记录版本与访问日期；在设置里找 Rules/Instructions 类入口；用一次最小任务观察新会话是否读到约定文件；需要「被调用」证据时看宿主调用记录或产物，不靠模型自述。

## 统一安装源（示例，不是规则）

- 统一安装源保存 Skill 安装副本，再由工具软链到各宿主发现目录；启停按宿主独立。
- 各宿主启用数量不同属预期；数量差异不能直接当漂移。
- 直接读「公共目录」不等于所有宿主可见：兼容读取多为单向，公共目录的覆盖范围要单独核对。

## 时效规则

- 每行记录核对日期与宿主版本。
- 超过 30 天或宿主大版本升级后重新核对。
- 厂商路径、字段、事件名与模型别名只作线索，执行前复核。

## 来源

- Claude Code memory 文档：https://code.claude.com/docs/en/memory
- Cursor Rules 文档：https://cursor.com/docs/rules（2026-12-11 访问时重定向到 docs.grok.com，与 Grok Build 同族）
- Cursor Skills 文档：https://cursor.com/docs/skills
- Codex AGENTS.md 文档：https://learn.chatgpt.com/docs/agent-configuration/agents-md
- Codex Skills 文档：https://learn.chatgpt.com/docs/build-skills
- Antigravity Rules 文档：https://antigravity.google/docs/rules/
- Antigravity Customization discovery 文档：https://antigravity.google/docs/customization-discovery/
- rulesync：https://github.com/dyoshikawa/rulesync
- Ruler：https://github.com/intellectronica/ruler
- dsh、ZCode、Xcode 条目来自宿主内建文档、安装包解码与二进制符号；无公开文档 URL，证据级别见条目内标注。

以上文档均为 2026-12-10 至 2026-12-16 抓取或核对；文档改版或宿主升级后重新核对，不把旧结论当现行事实。
