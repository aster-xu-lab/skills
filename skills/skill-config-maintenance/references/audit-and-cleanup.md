# 审计命令、清理步骤与输出模板

> 以下命令以本 Skill 所在目录为工作目录（脚本位于 `scripts/`、注册表位于 `references/`）；外置配置目录默认使用 `${XDG_CONFIG_HOME:-$HOME/.config}/aster-xu-lab`（Windows 为 `%APPDATA%\aster-xu-lab`），默认只读、删除前须逐文件确认并先归档。

## 1. 审计命令与状态映射

运行：

```bash
python3 scripts/audit-configs.py --json
```

默认不检查安装目录；需要判断孤立残留时，把所用管理工具的安装目录传给 `--installed-root`：

```bash
python3 scripts/audit-configs.py --root <配置目录> --installed-root <已安装 Skill 目录> --json
```

把脚本状态映射为报告标签：

| 脚本状态 | 报告标签 | 处理 |
| --- | --- | --- |
| `ok` | 已登记且已安装 | 默认保留 |
| `unverified` | 已登记（未检查安装） | 默认保留；未传 `--installed-root` 时无法判断是否孤立 |
| `orphan` | 孤立候选 | 可能是卸载残留；用户确认后可清理 |
| `unknown` | 未登记 | 只报告，不自动删除 |
| `invalid` | JSON 损坏 | 报告；用户决定备份后删除或修复 |
| `schema-mismatch` | schema 不匹配 | 报告；先确认版本迁移 |
| `symlink` | 软链 | 报告；不自动删除 |
| `non-file` | 非普通文件 | 如同名目录；报告且拒绝自动删除 |

权限不是 `0600` 时单独提示，不改变文件状态。

## 2. 清理步骤（仅在用户明确要求时）

1. 让用户逐项选择要删除的文件；不默认全选。
2. 确认目标文件不在已安装 Skill 的有效配置中；如果是，先说明影响并要求再次确认。
3. 先归档，再删除：

```bash
python3 scripts/audit-configs.py \
  --installed-root <已安装 Skill 目录> \
  --archive-dir <归档目录> \
  --delete --file <文件名> --yes
```

   必须传 `--installed-root`：不传时已登记文件会被标为 `unverified` 并拒绝删除，需传 `--installed-root` 判断孤立候选，不要为此改用 `--force`。归档目录使用独立目录；同名文件或悬空软链已存在时脚本拒绝移动，不会覆盖旧备份。
4. 已安装 Skill 的配置需要额外加 `--force`，并在命令前再次向用户确认。
5. 软链配置不自动删除；提示用户用 dotfiles 管理方式处理。
6. 删除后复跑审计，输出清理记录与剩余状态。

## 3. 输出格式

```markdown
## 配置审计

- 配置目录：<路径>
- 注册表：<路径>
- 安装目录：<路径或「未检查」>
- 扫描文件：<N>

| 文件 | 状态 | 权限 | 说明 |
| --- | --- | --- | --- |
| <name>.json | 已登记且已安装 / 已登记（未检查安装） / 孤立候选 / 未登记 / JSON 损坏 / schema 不匹配 / 软链 / 非普通文件 | 600 / 其他 | <原因> |

## 清理记录

| 文件 | 原状态 | 归档位置 |
| --- | --- | --- |
| <name>.json | <状态> | <归档路径> |

## 未处理

<未登记、软链、schema 不匹配或用户未选择的文件；没有则写「无」。>
```

## 4. 配置注册表字段

`config-registry.json`（位于本文件同级 `references/` 目录）是公开分发 Skill 的配置清单，字段：

- `file`：配置文件名。
- `schema_version`：期望版本。
- `description`：存什么。
- `reset`：删除后的影响与重新配置方式。

新增公开 Skill 写外置配置时，同步登记；未登记文件会被报告为“未登记”，不会被自动处理。
