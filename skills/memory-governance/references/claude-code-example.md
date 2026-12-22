# Claude Code 宿主记忆格式示例

> 仅在目标环境确实使用 Claude Code 项目记忆时适用。Codex、Cursor 或其他宿主优先使用该环境提供的记忆机制与写入规则，不复制目录假装已接入。

当目标环境使用 Claude Code 项目记忆时，可按其实际目录约定处理（例如 `~/.claude/projects/<project-slug>/memory/`）：

- 每条记忆一个 Markdown 文件，文件名使用短横线小写
- 文件头包含 `name`、`description`、`metadata.type`
- `MEMORY.md` 只放一行索引，不放正文
- 项目记忆是机器本地的；需要跨设备传播的耐久决策应同时写入仓库文档
