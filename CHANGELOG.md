# Changelog

本文件按发布批次记录 `aster-xu-lab/skills` 的公开版本变化与破坏性/结构性调整。逐文件哈希与完整适配说明见 [distribution-manifest.json](distribution-manifest.json)。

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
