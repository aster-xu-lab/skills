# 浏览器与桌面界面验收

先选择当前宿主允许的浏览器工具；已有原生浏览器工具或 Playwright 套件时复用。缺工具时给出人工路径，不能绕过宿主限制另启自动化实现。

## 准备可观察的场景

- 明确实际入口、目标版本、隔离数据、前置状态和可清理的副作用。
- 执行写操作或状态变更路径前，核实真实目标 origin、测试身份、隔离存储，以及支付/钱包/通知等外部依赖已 stub 或隔离；主机名或环境变量本身不足以证明隔离，无法核实时在变更前停止并退回本地夹具。（来源：ECC `e2e-testing` 2026-12-24 巡检吸收）
- 端口可连接只是网络条件；等待应用健康、目标页面/数据和必要依赖的业务就绪信号。存在长连接时，`networkidle` 不适合作为通用就绪条件。
- 优先可访问角色/名称、稳定 test ID 与可观测状态。动态索引和过时 DOM 需重新定位，不靠固定等待猜状态。
- 只结束本次启动的进程，不能按端口批量杀已有服务；启动器需要持续消费输出并清理所属子进程，避免 PIPE 填满或遗留子进程。

## 执行与断言

对于一次重要操作，先注册网络/事件等待，再触发操作；匹配目标请求的方法、业务 ID 和路径，避免命中同 URL 的旧请求。随后断言用户可见结果和持久化状态，而不是只检查 HTTP 200 或 toast。

```typescript
// 仅在项目已使用 Playwright 且宿主允许时采用；按真实协议调整。
const responsePromise = page.waitForResponse(r =>
  r.request().method() === 'POST' && new URL(r.url()).pathname === '/orders');
await page.getByRole('button', { name: '创建订单' }).click();
const response = await responsePromise;
expect(response.ok()).toBeTruthy();
await expect(page.getByRole('status')).toContainText('创建成功');
// 还需按实际页面断言订单出现；toast 本身不足以证明已持久化。
```

按风险覆盖成功、拒绝/失败后恢复、重复提交、取消/关闭、刷新或重新进入。重试测试前保存第一次失败的证据；“重试后通过”不能掩盖竞态。键盘焦点、窄窗口、长文案和实际 Electron 窗口分别验证；Web 预览不证明 preload/IPC、打包资源或原生窗口正常。

## 交付证据

记录入口、版本、操作步骤、断言、首次失败与复测结果；保留必要的截图/trace/console 和相关请求，脱敏 token、Cookie 与业务载荷。按目标项目约定保留产物，不默认上传 trace 或安装新测试依赖。视觉或布局巡检发现折行、遮挡、语义色误用等问题并修复后，若未重新截图复验，交付结论必须显式标注“修复后未二次截图复验”，不能用修复前截图或纯离线构建代替复验。（来源：2026-12-28 实机 UI 巡检实践提炼）

完整 E2E 套件可按需读取 ECC `e2e-testing`；多服务启动参考可读取 Awesome `webapp-testing`，但其端口就绪、未消费输出与子进程清理需先复核，不能直接作为可靠启动器。

方法参考：[ECC E2E](https://github.com/affaan-m/everything-claude-code/blob/b38be6a7f6350964d59328b52f0624e1d1d552d1/skills/e2e-testing/SKILL.md)、[Awesome webapp-testing](https://github.com/ComposioHQ/awesome-claude-skills/blob/be2a406907dbc61b73e6827ded415c96139d13a2/webapp-testing/SKILL.md)，2026-10-31 中文提炼；未复制或执行第三方启动脚本。
