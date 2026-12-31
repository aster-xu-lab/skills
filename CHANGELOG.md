# Changelog

本文件按发布批次记录 `aster-xu-lab/skills` 的公开版本变化与破坏性/结构性调整。逐文件哈希与完整适配说明见 [distribution-manifest.json](distribution-manifest.json)。

## 2026-12-31（文档治理规则增补）

更新 `doc-governance`（`0.2.9` → `0.2.10`）：在 `references/checks.md` 新增漂移检查 #12「已落地过程稿仍充当现行权威」（现行规范仍以仓库外设计稿、原型或过渡方案为唯一准绳而实现已落入仓库代码、配置或样式时，无法核对外部原稿全文则先归入「待确认」并向作者核实，确认后移除过程稿引用并改为指向已落地实现），并在指针完整性 #4 补充短指针指向该项，避免仅补「仓库外」标签而遗漏退场检查。

### 更新 Skill 版本表（1 个）

| Skill | 版本变化 |
| --- | --- |
| `doc-governance` | `0.2.9` → `0.2.10` |

## 2026-12-31（复核收尾补丁）

完成外部复核报告中 2 处脚本边界 Bug 修复、7 处文案与内部词清理、全库 `$ARGUMENTS` 写法统一、`cross-host-project-rules` 参考按需读取提示及 `frontend-engineering` 上游外链清理；本批共更新 **8** 个 Skill（`hexo-blog-post` 仅同步审核规则哈希，文件无变更）。

### 重点变更

- **配置维护脚本边界修复（`skill-config-maintenance`）**：`scripts/audit-configs.py` 将 `0600` 权限检查移到软链与非普通文件早退之后，避免目录与软链误报权限告警；显式传入不存在或非目录的 `--installed-root` 时直接报错返回非零退出码；`SKILL.md` 适用清单补上“非普通文件”。
- **清理历史迁移痕迹与内部维护用语**：移除 `backend-engineering`、`frontend-engineering`、`codebase-quality`、`commit-history-review` 正文中的历史迁移说明与跨 Skill 同步备忘；移除 `db-design/references/fields.md` 内部评审日期，并将其 `SKILL.md` 底部角色读取时机对齐步骤 6。
- **统一移除 `$ARGUMENTS` 占位块**：移除 `codebase-quality`、`commit-history-review`、`cross-host-project-rules`、`db-design`、`doc-governance`、`skill-config-maintenance` 中的单宿主 `$ARGUMENTS` 占位块，全库 21/21 统一直接以对话上下文作为需求输入。
- **按需读取与来源清理**：`cross-host-project-rules` 流程 B 第 4 步补充 `hosts.md` 按在用宿主章节读取提示；`frontend-engineering` 移除 `awesome-claude-skills` 外链引用。
- **公开说明卫生与验证边界**：`distribution-manifest.json` 清理私有仓文件名表述；`README.md` 同步 `frontend-engineering` 来源明细，并精简验证边界表述（补充本轮 9/9 单宿主回归抽样结果）。

### 更新 Skill 版本表（8 个）

| Skill | 版本变化 |
| --- | --- |
| `backend-engineering` | `0.3.11` → `0.3.12` |
| `codebase-quality` | `0.2.10` → `0.2.11` |
| `commit-history-review` | `0.1.5` → `0.1.6` |
| `cross-host-project-rules` | `0.3.11` → `0.3.12` |
| `db-design` | `0.1.9` → `0.1.10` |
| `doc-governance` | `0.2.8` → `0.2.9` |
| `frontend-engineering` | `0.1.12` → `0.1.14` |
| `skill-config-maintenance` | `0.1.2` → `0.1.3` |

## 2026-12-31

集中完成角色简报架构统一、公开文本卫生清理、配置维护脚本边界修复、`cross-host-project-rules` 入口精简、`java-tutor` 触发词收敛与 `distribution-manifest.json` 升级至 schema v4；本批共更新 **18** 个 Skill（其余 3 个保持不变）。

### 重点变更

- **统一内置角色简报（7 个 Skill）**：全部收敛为 5 段式骨架（职责定义 → 输入交接包 → 执行顺序 → 输出 → 硬边界）；7 个只读复核角色统一补充“隔离主会话推理历史”；各主入口补齐触发阈值、原生 Agent 权限一致核对及不支持子 Agent 宿主的分段自检降级口径。
- **角色增删与改名**：
  - `backend-engineering`：删除 `references/roles/doc-writer.md`（JavaDoc 规范并入 `references/java-spring.md`），`references/roles/test-writer.md` 改名为 `references/roles/java-unit-test-writer.md`；路由表拆分为通用后端层与 Java/Spring 扩展层。
  - `codebase-quality`：`references/roles/auditor.md` 改名并收窄为 `references/roles/batch-auditor.md`；内部评测笔记 `references/evaluation.md` 移出公开包。
  - `commit-history-review`：新增只读批次审查角色 `references/roles/commit-batch-reviewer.md`。
- **公开文本卫生与去仓外名**：清理全部 21 个 Skill 中残留的私有源仓文档引用、HTML 同步注释及未随本公开仓库分发的仓外/弃用 Skill 名称；`README.md` 补全全部 7 个带角色 Skill 的披露与选装建议。
- **配置维护脚本修复与多宿主保护**：`skill-config-maintenance` 修复 `scripts/audit-configs.py` 的非普通文件识别、未传安装目录时 `unverified` 状态、两阶段原子 `--delete` 预检及悬空软链判定；新增 Codex `agents/openai.yaml`（`allow_implicit_invocation: false`）。
- **入口精简与触发词收敛**：
  - `cross-host-project-rules` 精简 `SKILL.md` 入口体积并保留完整参考路由。
  - `java-tutor` 收紧泛化单名词触发词，减少与工程 Skill 的子串重叠。
  - `doc-governance` 在 `references/checks.md` 补充全局规则精简时的下沉实查、指针具体入口与压缩防漏检查。
- **清单格式升级**：`distribution-manifest.json` 升级至 `schema_version: 4`，`adaptations` 改为按资产键组织。

### 更新 Skill 版本表（18 个）

| Skill | 版本变化 |
| --- | --- |
| `ai-eval-and-cost` | `0.1.7` → `0.1.8` |
| `backend-engineering` | `0.3.10` → `0.3.11` |
| `ci-cd-delivery` | `0.2.5` → `0.2.6` |
| `codebase-quality` | `0.2.9` → `0.2.10` |
| `commit-history-review` | `0.1.4` → `0.1.5` |
| `cross-host-project-rules` | `0.3.10` → `0.3.11` |
| `db-design` | `0.1.8` → `0.1.9` |
| `desktop-release` | `0.3.6` → `0.3.7` |
| `desktop-runtime` | `0.2.5` → `0.2.6` |
| `doc-governance` | `0.2.7` → `0.2.8` |
| `engineering-writing` | `0.1.5` → `0.1.6` |
| `frontend-engineering` | `0.1.11` → `0.1.12` |
| `hexo-blog-post` | `0.1.10` → `0.1.11` |
| `java-code-review` | `0.1.4` → `0.1.5` |
| `java-tutor` | `0.1.3` → `0.1.4` |
| `requirement-delivery-planning` | `0.1.3` → `0.1.4` |
| `skill-config-maintenance` | `0.1.1` → `0.1.2` |
| `systematic-debugging` | `0.1.9` → `0.1.10` |

### 移除或改名的公开文件（4 个）

- `skills/backend-engineering/references/roles/doc-writer.md`（已并入 `references/java-spring.md`）
- `skills/backend-engineering/references/roles/test-writer.md` → `references/roles/java-unit-test-writer.md`
- `skills/codebase-quality/references/evaluation.md`（移出公开包）
- `skills/codebase-quality/references/roles/auditor.md` → `references/roles/batch-auditor.md`
