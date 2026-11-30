# 宿主差异线索

用于步骤 3。本表是**核对线索，不是规则**：发现路径与字段会随版本变化，执行前按当前宿主实际行为复核。

核对日期：2026-11-16。依据：各宿主官方文档与两种生成器的 README（见文末来源）；未在三个宿主逐项实测自动发现与调用。

## 入口一览

| 宿主 | 项目约定入口 | 规则目录 | 项目级 Skill | 命令 / 子 Agent |
| --- | --- | --- | --- | --- |
| Claude Code | `CLAUDE.md`（项目根、`.claude/CLAUDE.md`、`CLAUDE.local.md`）或 `AGENTS.md`（v2.1.277+，默认回退，见下） | `.claude/rules/`（支持按路径生效） | `.claude/skills/`、`~/.claude/skills/`、插件 | `.claude/commands/`、`.claude/agents/` |
| Cursor | `AGENTS.md`（根目录与子目录，子目录优先） | `.cursor/rules/*.mdc`（必须是 `.mdc`） | `.cursor/skills/`、`.agents/skills/`；兼容读 `.claude/skills/`、`.codex/skills/` 及对应用户级目录 | `.cursor/commands/`、`.cursor/agents/` |
| Codex | `AGENTS.md`（逐层合并，支持 `AGENTS.override.md`） | 无独立规则目录 | `.agents/skills/`（仓库内向上扫描至 Git 根）、`~/.agents/skills/`、`/etc/codex/skills/` | `.codex/agents/*.toml` 等，格式与 Claude 不同 |

结论：

- `.cursor/`、`.codex/` 的专属目录不反向可见：放在那里的内容只有对应宿主能读。
- **兼容读取是单向的**：Cursor 读 `.claude/skills`、`.codex/skills`，不代表 Claude Code 或 Codex 读 `.cursor/skills`。
- `.agents/skills/` 是当前 Cursor 与 Codex 共同扫描的项目级 Skill 目录；Claude Code 的入口仍是 `.claude/skills`，官方技能文档未说明它读取 `.agents/skills`，按未生效处理。

## 必须单独确认的入口细节

### Claude Code 的 AGENTS.md 回退

- 默认模式 `claude-md-or-agents-md`：当前目录及其上级没有 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md` 时，读取 `AGENTS.md` 与 `.claude/AGENTS.md`。
- 上述任一文件存在时，默认只读 `CLAUDE.md` 系，**`AGENTS.md` 不生效**。`CLAUDE.local.md` 也计入：加入一份个人本地文件会静默关掉 AGENTS.md。
- `.claude/rules/` 不计入上述判断，会与 `AGENTS.md` 并存。
- 需要两者都读时：在 `CLAUDE.md` 里用 `@AGENTS.md` 导入，或把 **Project instructions** 设为 `claude-md-and-agents-md`。该设置从 `~/.claude/settings.json`、`--settings` 文件或托管设置读取，项目级与本地设置文件不生效。
- 直接读取 `AGENTS.md` 需要 v2.1.277+；会话类型不支持时退回导入方式。
- `.agents/` 目录下的约定文件不被读取。

### Cursor 的规则与 AGENTS.md

- `AGENTS.md` 原生读取，子目录文件与父级合并，更具体者优先。
- `.cursor/rules/` 只认 `.mdc`，且需要 `description`、`globs`、`alwaysApply` frontmatter；普通 `.md` 会被忽略。
- Skill 支持嵌套目录；monorepo 中作用域限制在所在子目录。

### Codex 的 AGENTS.md

- 从项目根向下逐层合并：每层按 `AGENTS.override.md` → `AGENTS.md` → `project_doc_fallback_filenames` 取第一个非空文件；越靠近当前目录越晚加载、优先级越高。
- 合并内容达到 `project_doc_max_bytes`（默认 32 KiB）后停止加载。
- 同名 Skill 不合并，可能同时出现在选择列表中。

## 必须按宿主单独确认的差异

| 维度 | 差异点 | 影响 |
| --- | --- | --- |
| 发现路径 | 各宿主扫描的目录不同，兼容读取多为单向 | 同一份规则换个宿主就不生效；放在"公共目录"不等于所有宿主可见 |
| 调用语法 | 斜杠命令、Skill 调用、子 Agent 委派方式不同 | 共享层写死语法会误导其它宿主 |
| 权限模型 | 工具白名单、确认机制、沙箱不同 | 同一操作在不同宿主可能被拒绝或需要额外授权 |
| hook 事件 | 事件名与支持范围不一致，部分宿主跳过某些事件 | 兼容格式不等于所有事件行为一致 |
| 模型字段 | `model: inherit`、省略字段、厂商别名各不相同 | 写死型号后换设备或账号即失效 |
| 返回协议 | 子 Agent 输出结构、流式与错误格式不同 | 编排逻辑不能直接复用 |

## 核对方法

1. 先找宿主官方文档对应页面，记录版本号、访问日期与设置项名称；二手文章只当线索。
2. 用一次最小任务观察：新会话是否读到约定文件、规则是否被引用、Skill 是否出现在可选列表中。
3. 需要"被调用"证据时，用宿主自己的调用记录或产物核对，不靠模型自述。
4. 把结果与核对日期写回项目文档；差异消失时更新，不保留过期结论。

## 常见误判

- **"`AGENTS.md` 在仓库里，所以 Claude Code 也读"**：默认模式下只要存在 `CLAUDE.md` 或 `CLAUDE.local.md` 就不读。
- **"文件在 `.cursor/rules/` 里，所以规则已生效"**：只对 Cursor 成立，且必须是 `.mdc`；普通 `.md` 会被忽略。
- **"Cursor 能读 `.claude/skills`，所以目录是互通的"**：兼容读取是单向的。
- **"项目 Skill 在仓库里，所以三个宿主都能用"**：Skill 正文可复用，发现路径不可复用。
- **"插件格式兼容，所以行为一致"**：组件类型、事件与权限都可能不同。
- **"上次验证过，所以现在仍然成立"**：宿主升级后重新核对，尤其是 hooks、权限与模型字段。

## 来源

- Claude Code memory 文档：https://code.claude.com/docs/en/memory
- Cursor Rules 文档：https://cursor.com/docs/rules
- Cursor Skills 文档：https://cursor.com/docs/skills
- Codex AGENTS.md 文档：https://learn.chatgpt.com/docs/agent-configuration/agents-md
- Codex Skills 文档：https://learn.chatgpt.com/docs/build-skills
- rulesync：https://github.com/dyoshikawa/rulesync
- Ruler：https://github.com/intellectronica/ruler

以上均为 2026-11-16 抓取；文档改版或宿主升级后重新核对，不把旧结论当现行事实。
