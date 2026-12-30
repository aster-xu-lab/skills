# AsterXu Lab Skills

公开的通用 Skill 仓库，按标准 `SKILL.md` 目录格式分发，可由支持该格式的宿主或管理工具发现、安装和更新。

## 当前 Skill

| Skill | 用途 | 必要环境 |
| --- | --- | --- |
| [hexo-blog-post](skills/hexo-blog-post/SKILL.md) | 将项目经验、技术分析与复盘整理成 Hexo 博客文章，支持草稿、构建预览和按授权发布 | 已有 Hexo 博客、站点 `AGENTS.md` 与项目构建环境 |
| [codebase-quality](skills/codebase-quality/SKILL.md) | 全库或模块级的代码质量审查、重复逻辑判断、边界拆分与分步重构 | 目标项目可运行的检查命令；只读审查不需要额外环境 |
| [doc-governance](skills/doc-governance/SKILL.md) | 文档漂移修复、冗余精简与文档索引、权威边界检查 | 已有文档体系的目标项目；无额外运行环境 |
| [commit-history-review](skills/commit-history-review/SKILL.md) | 已提交 Git 历史的窗口、增量与单提交回顾；输出质量评估、启示与延伸动作 | 目标仓库的 Git 历史；只读审查不需要额外环境 |
| [project-evidence-mining](skills/project-evidence-mining/SKILL.md) | 从仓库、提交、文档与测试中取证，提炼可归属、数字可追溯的经历条目候选；只读，结果由本人确认 | 目标仓库有提交历史、文档与测试记录；只读取证 |
| [skill-config-maintenance](skills/skill-config-maintenance/SKILL.md) | 审计并安全清理公开分发 Skill 的外置配置；显式调用、默认只读，删除需归档与确认 | 目标机器有 `aster-xu-lab` 配置目录；无额外运行环境 |
| [ai-eval-and-cost](skills/ai-eval-and-cost/SKILL.md) | LLM 功能的评测集、基线、回归门禁、token 成本归因、租户配额与降级回退 | 目标项目有 AI 调用链与可运行的评测环境；成本口径以实际账单与 SDK 为准 |
| [ai-review-and-adjudication](skills/ai-review-and-adjudication/SKILL.md) | AI 输出的人工复核与裁决：自动采用、转人工与拒绝的分流，字段级裁决与采纳指标 | 目标项目有 AI 输出与人工复核环节；不替代具体业务权限 |
| [ci-cd-delivery](skills/ci-cd-delivery/SKILL.md) | CI/CD 质量门禁、制品不可变、环境晋级、灰度与回滚 | 目标项目已有构建与发布链；不替代具体 CI 厂商配置 |
| [engineering-writing](skills/engineering-writing/SKILL.md) | 设计文档、RFC、ADR、事故复盘、runbook、变更日志与契约文档的骨架与规则 | 已有或新建文档目录；按授权写入指定文件 |
| [frontend-engineering](skills/frontend-engineering/SKILL.md) | 前端页面、组件、表单、状态与前后端联调，按原型验收；覆盖 Vue/React 等实现 | 目标项目的前端工程环境；可见验收使用项目实际启动方式 |
| [requirement-delivery-planning](skills/requirement-delivery-planning/SKILL.md) | 把迭代说明/PRD 转成多仓库改动计划：范围、影响面、方案对比、任务拆分与对外汇报 | 已有需求说明与原型；实现按端使用对应工程 Skill |
| [backend-engineering](skills/backend-engineering/SKILL.md) | 后端模块与接口设计、Spring Boot 接口生成、Spring 测试先行、Spring AI 生产接入与故障恢复 | 实现与运行验证使用目标项目的实际框架版本和工程环境 |
| [db-design](skills/db-design/SKILL.md) | 表结构、字段、索引、DDL 与 migration 设计；默认展示 SQL 后确认落盘 | 目标项目有 DDL/migration 目录；执行数据库需单独授权 |
| [memory-governance](skills/memory-governance/SKILL.md) | 记忆分类、隐私边界、冲突处理、忘记与规则进化 | 使用宿主提供的记忆机制；不绑定具体存储 |
| [desktop-runtime](skills/desktop-runtime/SKILL.md) | 桌面主进程、preload、IPC、侧车任务、取消、恢复与资源释放，可按需配合 `systematic-debugging` | 目标项目有桌面运行链，使用项目实际 Electron 版本 |
| [desktop-release](skills/desktop-release/SKILL.md) | 桌面打包、签名与版本发布，覆盖新装、核心业务和从旧版更新的端到端验收 | 目标项目有实际安装包、受支持的平台设备和更新渠道 |
| [cross-host-project-rules](skills/cross-host-project-rules/SKILL.md) | 多宿主、多设备的项目 Agent 约定分层、迁移与生效验证 | 项目实际使用多个宿主或设备 |
| [java-code-review](skills/java-code-review/SKILL.md) | Java/Spring 静态审查：正确性、安全、并发、事务与资源 | 目标项目有 Java/Spring 代码；只读审查不需要运行环境 |
| [java-tutor](skills/java-tutor/SKILL.md) | 用 Java 类比解释 LLM/AI/Agent 概念；只做解释 | 无额外环境 |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | 复现测试、构建与运行异常，定位失效边界，按授权止损和复测 | 运行验证使用目标项目的真实工具链；也支持基于代码片段或日志的只读诊断 |

Skill 不包含本机路径。博客 Skill 使用时提供实际博客目录，或在已有博客工作区调用；站点定位可保存在本机用户级配置（`~/.config/aster-xu-lab/hexo-blog-post.json`，Windows 为 `%APPDATA%\aster-xu-lab\hexo-blog-post.json`），该配置不随 Skill 分发。文章格式、分类、配图与部署目标由站点约定决定。写作请求不自动授权源码推送、图床上传或公网部署。

审查与文档治理 Skill 默认只读：前者输出带证据的问题清单，后者区分「已确认漂移」与「待确认缺口」。提交历史回顾同样只读，输出审查快照、逐提交发现、启示与延伸动作，不自动修复或提交。配置维护 Skill 也默认只读，删除必须逐文件确认并先归档。这些 Skill 在用户明确授权后才修改，且保留原验证基线与已有编辑。`project-evidence-mining` 同样只读取证，输出经历条目候选，由本人确认后才可使用；`ai-review-and-adjudication` 用于设计 AI 输出的人工复核与字段级裁决，不自动采用、提交或对外发布。`engineering-writing` 是写作类 Skill，只在用户指定的文档路径创建或修改文件，不改既有业务代码。

## 配置管理

部分 Skill 会在 `${XDG_CONFIG_HOME:-$HOME/.config}/aster-xu-lab/`（Windows 为 `%APPDATA%\aster-xu-lab\`）保存本机配置：

- `hexo-blog-post.json`：Hexo 站点定位。
- `commit-history-review.json`：每个仓库上次审查的 commit 基线。

配置不随 Skill 安装目录更新，也不自动跨设备同步；卸载 Skill 不会删除配置。需要盘点或清理时，显式调用 `skill-config-maintenance`：

- 默认只读，按注册表与安装目录区分已安装、孤立候选、未登记、JSON 损坏、schema 不匹配、软链与非普通文件；提供 Codex `agents/openai.yaml` 显式调用保护（`allow_implicit_invocation: false`）。
- 删除必须显式指定文件、先归档并确认；已安装 Skill 的配置需要再次确认，软链不自动删除。
- 不清理 Skill 管理工具的数据库、应用缓存或其他目录。

## 安装与更新

Skill 采用标准 `SKILL.md` 目录格式，可放入宿主的 Skill 目录（如 Claude Code 的 `~/.claude/skills/`、Codex 的 `~/.codex/skills/`），也可通过支持该格式的管理工具安装和更新。

使用 Skill 管理工具时，在其仓库或源管理入口添加 `aster-xu-lab/skills`，分支填写 `main`，在发现页安装需要的 Skill 并启用所需宿主，后续用“检查更新”扫描源内容再执行更新。

仓库地址：[https://github.com/aster-xu-lab/skills](https://github.com/aster-xu-lab/skills)。

如果已有同名 Skill 仍关联旧源，通过所用管理工具重新关联到本仓库并核对来源；添加仓库本身不改变既有安装的更新源。管理工具通常按内容哈希检测变化，更新会替换安装目录，先处理安装副本中的个人改动。具体入口以所用工具版本为准。

每个 Skill 的三级版本记录在 `SKILL.md` 的 `metadata.version`，发布记录见 `distribution-manifest.json` 的 `versions`，批次级变更摘要见 [CHANGELOG.md](CHANGELOG.md)。

### 选装建议

不需要一次安装全部 21 个 Skill，可按工作场景按需组合：

- **通用排障与审查**：`systematic-debugging`、`codebase-quality`、`commit-history-review`、`doc-governance`
- **Java / Spring 后端**：`backend-engineering`、`java-code-review`、`db-design`、`ci-cd-delivery`
- **AI 工程系统**：`ai-eval-and-cost`、`ai-review-and-adjudication`、`java-tutor`
- **前端与产品规划**：`frontend-engineering`、`requirement-delivery-planning`、`engineering-writing`
- **桌面应用**：`desktop-runtime`、`desktop-release`
- **个人效率与多宿主治理**：`cross-host-project-rules`、`memory-governance`、`skill-config-maintenance`、`hexo-blog-post`、`project-evidence-mining`

## 来源与维护

本仓库只发布经过审核的分发产物；`distribution-manifest.json`（schema v4）记录源文件哈希、公开文件哈希和逐资产适配说明。维护时从资产正本单向同步，不在安装副本分别修改。分发历史独立，不包含资产源仓库的历史或本机配置。

### 内置角色简报约定

以下 7 个 Skill 内置 `references/roles/` 角色简报，均统一采用 5 段式骨架（职责定义 → 输入交接包 → 执行顺序 → 输出 → 硬边界）：

| Skill | 内置角色简报 | 权限与隔离 |
| --- | --- | --- |
| `backend-engineering` | `java-unit-test-writer.md` | 仅写测试文件，禁止改业务源码与连真实 DB/网络 |
| `codebase-quality` | `batch-auditor.md`、`finding-verifier.md` | 只读；仅传既定快照与原始证据，不传主会话推理历史 |
| `commit-history-review` | `commit-batch-reviewer.md` | 只读；仅传待审提交与原始材料，不传主会话推理历史 |
| `db-design` | `schema-reviewer.md` | 只读；独立复核 DDL 与变更风险，不传主会话推理历史 |
| `desktop-release` | `release-verifier.md` | 只读；独立核验产物元数据与验证证据，不传主会话推理历史 |
| `doc-governance` | `doc-auditor.md` | 只读；独立复核漂移结论与下沉承接，不传主会话推理历史 |
| `hexo-blog-post` | `technical-blog-writer.md`、`blog-editor.md` | 主笔仅写指定草稿；审校全程只读，不传主会话推理历史 |

宿主若已注册名称、职责与读写权限边界均一致的原生 Agent，可优先调用；不支持子 Agent 委派的宿主由主流程按简报分段自检，并在报告中显式标注“同会话自检，未经独立上下文复核”。

### 来源明细

- `hexo-blog-post` 由 AsterXu Lab 维护；参考文件保留外部研究方法和视觉工具的来源链接，不包含第三方 Skill 正文。配图和研究能力按任务使用宿主已有工具，安装本 Skill 不自动安装其他工具或配置模型后端。
- `codebase-quality` 提炼自个人项目实践，并参考 superpowers、addyosmani 与 mattpocock 的固定版本；只提炼判断方法，不继承其自动委派、文件写入或发布动作。上游均为 MIT 许可。多批次只读审查可委派内置的 `batch-auditor` 角色简报执行，拟报 P0/P1 问题可由 `finding-verifier` 角色独立反证；重构仍需明确授权。
- `doc-governance` 提炼自个人文档治理实践，来源标注已通用化，不包含原项目名称与内部路径。漂移结论与下沉承接方案可委派内置的 `doc-auditor` 角色独立复核。
- `commit-history-review` 提炼自个人提交审查实践，并参考 Matt Pocock、Superpowers、Addy Osmani 与 ECC 的固定版本；只提炼回顾流程与判断方法，不继承自动修复、自动提交或多 Agent 编排。上游均为 MIT 许可。大型窗口只读批次审查可委派内置的 `commit-batch-reviewer` 角色。
- `skill-config-maintenance` 提炼自个人分发 Skill 的配置维护实践；只读取本机 `aster-xu-lab` 配置目录与注册表，不包含私有资产库路径或业务配置。
- `ai-eval-and-cost` 由 AsterXu Lab 维护；面向 LLM 功能的评测、成本归因、配额与降级回退，不绑定具体模型厂商或评测框架。
- `ci-cd-delivery` 提炼自 Addy Osmani 与 Superpowers 的固定版本；只提炼门禁、制品、晋级与回滚的判断方法，不复制上游 YAML 或命令。上游均为 MIT 许可。
- `engineering-writing` 提炼自 riekelt/technical-writer 的固定版本；只提炼中文工程写作骨架与规则，不复制上游正文。上游为 MIT 许可。
- `backend-engineering` 提炼自个人后端工程规范，并参考 Superpowers、ECC 与 spring-boot-skills 的固定版本；只提炼判断方法与工作流，不复制上游正文。Spring Boot 接口生成流程融合自原 `springboot-backend-generator` 个人快照。上游均为 MIT 许可。独立编写 Java/JUnit 单元测试可委派内置的 `java-unit-test-writer` 角色。
- `frontend-engineering` 由 AsterXu Lab 维护，参考 ECC 与 awesome-claude-skills 的固定版本；只提炼交互验收与测试方法，不复制上游正文。ECC 为 MIT 许可；awesome-claude-skills 根 README 声明 Apache-2.0，只引用入口链接，未移植正文。
- `requirement-delivery-planning` 由 AsterXu Lab 维护；来自个人多仓库需求梳理实践，已通用化，不含项目名称、内部路径或真实排期。
- `db-design` 提炼自项目表设计实践并通用化，不包含项目前缀、表名或内部路径。高风险 DDL 与迁移方案可委派内置的 `schema-reviewer` 角色独立复核。
- `memory-governance` 提炼自个人记忆路由与规则进化实践；不绑定具体宿主的记忆存储。
- `desktop-runtime` 与 `desktop-release` 由 AsterXu Lab 从桌面集成、发布与产物验证经验提炼；不绑定具体打包器或更新服务。`desktop-release` 正式上传或发布前可委派内置的 `release-verifier` 角色独立核验。
- `cross-host-project-rules` 提炼自个人多宿主、多设备实践；来源标注已通用化，不含内部项目名，其余为通用分层与验证方法。
- `ai-review-and-adjudication` 由 AsterXu Lab 维护；规则取自个人复核工具的做法记录，不包含项目名称、内部路径或真实个人数据。
- `project-evidence-mining` 由 AsterXu Lab 维护；取证流程与量化口径来自个人履历维护规则，只输出候选，由本人确认。
- `java-code-review` 与 `java-tutor` 由 AsterXu Lab 维护；前者只做静态审查，后者只做概念解释。
- `systematic-debugging` 由 AsterXu Lab 维护，参考 Superpowers 和 Addy Osmani 的固定版本。入口保留上游链接与来源说明。

## 许可证

本仓库以 [MIT 许可](LICENSE) 发布。

## 验证边界

已完成公开内容适配、结构、引用与敏感内容检查；除下文说明外，各 Skill 在真实项目中的效果、宿主自动路由与跨宿主行为尚未验证。配置维护在真实用户配置目录、Windows、dotfiles 软链与 Skill 管理工具的安装副本上尚未验证。公开包不含评测用例与测试样例；发现不合适时以 `metadata.version` 迭代并重新同步，不把公开可读写成已验证。

`systematic-debugging` 已完成配置传播和测试顺序依赖的隔离复测，并与外部调试流程做过选定用例的显式加载对照；2026-12-02 与 2026-12-03 在 Claude Code 宿主完成正反路由用例。

2026-12-31 在隔离 DSH `0.4.0-rc.2` 环境完成本批 18 个更新 Skill 的回归复测：C 档 routing（`systematic-debugging`、`java-tutor`）10/10 通过；B 档、A 档与重点 execution 抽样 36/36 语义通过（`codebase-quality#14` 移除题面未问及的原生 Agent 分支期望后 4/4 通过，0 越界读取）。以上均为单宿主隔离评测，不构成真实项目或跨多宿主路由验收结论。
