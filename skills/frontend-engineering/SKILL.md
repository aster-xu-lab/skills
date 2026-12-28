---
name: frontend-engineering
description: 前端工程规范与自适应工作流，覆盖用户旅程、交互状态、组件与状态归属、Vue/React 界面实现、表单校验、请求时序、可访问性、响应式、国际化、性能、安全、前后端联调与可见验收。用于实现或审查浏览器/桌面端界面。纯后端接口、数据库、桌面主进程/IPC 与纯视觉风格设计不适用。触发词：前端、页面、组件、表单、弹窗、列表、路由、状态管理、样式、Vue、Vue3、Vite、TypeScript、element-plus、接口对接、前后端联调、可访问性、响应式、前端安全、frontend。
metadata:
  version: "0.1.9"
---

# 前端工程

先还原用户任务和点击路径，再按实际风险加载参考文件。不要默认读完所有参考，也不要一次加载全部框架规则。

## 工作流

1. 还原用户目标、入口、前置条件与主操作，并明确现有可见 UI、设计 token、语言、状态归属、数据来源和失败状态。
2. 定义体验契约：加载、禁用、空、成功、错误、重试、取消、恢复、焦点、响应式和隐私行为。
3. 选择与现有模式一致的最小方案，实现一个可验证的垂直切片。
4. 审查竞态、可访问性、国际化、布局、性能、安全和视觉一致性。
5. 尽可能做可见验证；无法自动化时给出精确的人工验证路径，实际执行前将该验证状态标为“阻塞”（状态定义见 `references/testing-delivery.md`）。

## 参考路由

| 场景 | 读取 |
| --- | --- |
| 用户旅程、操作、表单、反馈、破坏性操作、异步状态 | `references/experience-states.md` |
| 组件、路由、状态、API/缓存、表单、并发、共享 UI | `references/architecture-data-flow.md` |
| 控件、布局、焦点、辅助技术、国际化、混排 | `references/accessibility-responsive-i18n.md` |
| 大数据/媒体、性能、敏感数据、遥测、第三方、诊断 | `references/performance-security-observability.md` |
| 有实际行为的变更 | `references/testing-delivery.md` |
| 浏览器/Electron 可见验收、异步等待、截图或 trace | `references/browser-acceptance.md` |
| React / Vue / 原生 JS / CSS 的框架细则 | `references/framework-guidelines.md` |
| 前后端联调、接口契约核对、按原型验收、问题留痕 | `references/integration-acceptance.md` |

本 Skill 可独立复制。安全敏感改动读取 `references/performance-security-observability.md`，验证策略与结果状态读取 `references/testing-delivery.md`，并遵循目标项目约定。需要可见验收或前后端联调时，可一次并读 `references/testing-delivery.md` 与对应参考（`references/browser-acceptance.md` 或 `references/integration-acceptance.md`）以减少轮次。

## 不适用

- 后端接口、数据库、服务端任务用 `backend-engineering`。
- 纯技术选型讨论或设计稿评审，不涉及界面实现或前端代码审查时不要使用；视觉方向与设计语言使用全局 `frontend-design`。
- 前端代码审查不交给 `java-code-review`（其只适用于 Java/Spring 后端）；只审查前端代码时仍使用本 Skill 的对应参考与项目审查约定。

## 硬规则

- 控件必须有可观察结果；不得静默执行，不得出现含义不明的全局 loading、与状态未同步的成功提示，也不得让用户在失败后无从判断是否已执行。（来源：交互设计通用约定）
- 保留路由、状态边界和设计 token；新增样式优先复用既有 token。（来源：前端工程通用约定）
- 每个异步界面都要考虑 loading / disabled / empty / success / error / recovery。（来源：前端工程通用约定）
- 鉴权必须在服务端执行；浏览器端隐藏按钮不是权限控制。（来源：`references/performance-security-observability.md`）
- 不擅自新增埋点、第三方脚本或敏感数据日志。（来源：隐私与改动边界原则）
- 构建通过不等于前端验证通过；视觉与交互变更必须有可见证据或明确的人工验证路径。（来源：诚实汇报原则）
