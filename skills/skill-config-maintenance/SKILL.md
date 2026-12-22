---
name: skill-config-maintenance
description: 审计并安全清理公开分发 Skill 留在 aster-xu-lab 外置配置目录的文件；默认只读，删除需逐文件指定、先归档并确认。不清理管理工具数据库、应用缓存或 dotfiles。仅在用户显式点名或明确要求审计时触发，泛化请求不读取配置或运行脚本。触发词：清理 skill 配置、外置配置目录、配置审计、config cleanup、skill config maintenance。
disable-model-invocation: true
metadata:
  version: "0.1.0"
---

# Skill 外置配置审计与清理

用户需求：

$ARGUMENTS

若 `$ARGUMENTS` 未被替换或为空，以当前对话中的需求为准。

本 Skill 只在用户显式调用时使用，不自动扫描或删除配置。只有用户明确点名 `skill-config-maintenance`，或明确要求审计 `aster-xu-lab` 外置配置时才进入流程；“看看配置目录、顺便清理”这类泛化请求不视为显式调用，先询问是否要执行审计，不读取配置目录、不运行脚本、不删除。Skill 调用被宿主拒绝时同样停止，不绕过审计约定直接读取。

## 适用与不适用

适用：

- 公开分发的 Skill 在 `aster-xu-lab` 配置目录留下文件，需要盘点或清理。
- 需要区分：已安装 Skill 的配置、卸载后的孤立配置、未登记文件、损坏 JSON、权限异常、软链。
- 用户明确要求删除某个配置文件，并希望先备份。

不适用：

- 清理 Skill 管理工具的数据库、安装副本、宿主缓存或项目目录。
- 卸载 Skill、修改 Skill 内容或迁移业务配置。
- 自动批量删除目录，或处理 `aster-xu-lab` 之外的文件。

## 硬规则

1. **默认只读**：审计阶段不删除、不移动、不改写任何文件。
2. **删除三条件**：用户显式指定文件名、先归档、再用 `--yes` 确认。缺一项就停止。
3. **已安装 Skill 的配置不直接删**：脚本拒绝；只有用户再次确认并显式加 `--force` 才允许。
4. **软链不自动处理**：可能是 dotfiles 管理；报告后由用户自行决定，脚本拒绝自动删除。
5. **只扫描配置根目录的顶层 `*.json`**：不递归、不扫描其他目录、不读 Skill 管理工具的数据库。
6. **报告不打印配置值**：不输出站点路径、仓库路径、token 或提交内容；只报告文件名、状态、权限与原因。
7. **未登记文件只报告**：不因文件名陌生就删除；用户显式选择后才处理。
8. **删除后复跑审计**：确认剩余文件状态，归档路径写入清理记录。

## 流程

1. **定位**：macOS / Linux 为 `${XDG_CONFIG_HOME:-$HOME/.config}/aster-xu-lab`，Windows 为 `%APPDATA%\aster-xu-lab`。目录不存在时直接报告“没有配置”，不创建目录。注册表见 `references/config-registry.json`。
2. **审计与报告**：读取 `references/audit-and-cleanup.md` 的命令与状态映射表，运行 `scripts/audit-configs.py --json`（判断孤立残留时传 `--installed-root`），按其中的输出格式报告文件名、状态、权限与原因，明确区分“未发现问题”和“没有检查”。
3. **清理（仅在用户明确要求时）**：按 `references/audit-and-cleanup.md` 的清理步骤逐文件确认、先归档再删除，并在删除后复跑审计。

## 不做什么

- 不在用户未点名、未明确要求审计时读取配置目录或运行审计脚本。
- 不执行 `rm -rf` 或清空目录。
- 不自动清理、不批量删除、不默认全选。
- 不处理 Skill 管理工具的数据库、安装副本、宿主缓存、项目文件或 dotfiles 同步逻辑。
- 不把静态审计写成“配置已安全”的保证；删除前仍需用户确认。

## 与公开分发的关系

本 Skill 随公开分发提供，供使用已发布 Skill 的用户审计配置。它只读取本机 `aster-xu-lab` 配置目录和注册表（`references/config-registry.json`），不依赖私有资产库、业务项目或远端服务。
