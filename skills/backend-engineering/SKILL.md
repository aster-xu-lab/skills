---
name: backend-engineering
description: 后端工程通用规范与自适应工作流，覆盖模块与 API/RPC/事件契约设计、数据库与事务、缓存、外部集成、运行时安全、可观测性和故障恢复，以及 Spring 测试和 Spring AI 生产接入。用于设计、实现或审查服务端变更。纯前端页面、组件、状态与样式问题不适用。触发词：后端、接口、服务、定时任务、事件、数据库、事务、缓存、集成、运行时配置、线上故障恢复、Spring AI 生产接入、Spring 测试先行、backend、Spring TDD。
metadata:
  version: "0.3.11"
---

# 后端工程

先看清完整链路：`触发/传输 → 应用/领域 → 持久化 → 副作用`。按任务的实际风险，只加载需要的参考文件。

## 工作流

1. 定位请求入口、规则归属模块和数据/配置真值，并明确必须保持的不变量、信任边界和失败模式。
2. 明确输入输出、边界校验、鉴权、错误语义、幂等性、兼容性和运行时期望。
3. 选择能保持模块边界与数据正确性的最小方案；复杂改动先形成可确认的计划。
4. 复用项目既有模式，实现一个可测试的垂直切片。
5. 审查正确性、并发、部分失败、安全、性能、兼容性和可运维性。
6. 按风险选择验证证据，并在交付时说明未覆盖项。

## 任务类变更的交付清单

定时任务、后台任务、队列消费者或第三方轮询等变更，交付必须包含：

- 超时、有限重试/退避与总时间预算；幂等与重叠控制（单实例与多实例）。
- 失败可观测性：结构化日志字段、成功/失败/积压/重试耗尽/死信指标、告警或诊断入口。
- 补偿与恢复：部分批次失败处理、死信或人工对账、外部副作用核对、重启后的检查点/恢复点。

契约未知时也要把这些写成待确认的设计要求与阻塞项，不能省略。

## 参考路由

### 通用后端层

| 场景 | 读取 |
| --- | --- |
| 新模块、跨模块调用、重构、领域归属、同步/异步边界及影响实现的需求澄清 | `references/architecture-boundaries.md` |
| HTTP、RPC、事件、Webhook、Schema、公共 DTO、兼容性 | `references/api-contracts.md` |
| 数据库、事务、迁移、缓存、搜索索引、并发、批处理 | `references/data-consistency.md` |
| 重试、重复提交、消息重复、幂等键 | `references/idempotency.md` |
| RFC 9457 错误体、异常映射、稳定错误码 | `references/problem-details.md` |
| Flyway 迁移命名、安全变更、兼容与回滚 | `references/flyway-migrations.md` |
| 鉴权、密钥、外部系统、重试、任务、性能、配置、日志/指标/追踪、线上故障恢复 | `references/runtime-security-observability.md` |
| 慢请求、吞吐下降、GC/线程池/数据库/RPC 瓶颈或消息积压 | `references/performance-diagnosis.md` |
| 有实际行为的变更 | `references/testing-delivery.md` |

### Java / Spring 扩展层

| 场景 | 读取 |
| --- | --- |
| Java、Spring、MyBatis、Dubbo 等项目栈约定（含公开 API JavaDoc 规则） | `references/java-spring.md` |
| Spring AI 模型、检索、工具调用的生产接入与安全验收 | `references/spring-ai-production.md` |
| 新增/修改 Spring Boot 接口、CRUD、分页、导出 | `references/springboot-generation.md` |
| Spring 测试先行、单元/切片/真实数据库测试、测试发现与覆盖率 | `references/spring-test-selection.md` |
| 需要独立编写 Java/JUnit 单元测试 | `references/roles/java-unit-test-writer.md` |

不要默认读完所有参考。小改动只读直接相关的一份；常规改动通常再加测试参考；高风险改动只读被风险触及的参考。高频组合可一次共读以减少轮次：涉及 HTTP/错误响应时并读 `references/api-contracts.md` 与 `references/problem-details.md`；涉及有行为变更的 Spring 测试时并读 `references/testing-delivery.md` 与 `references/spring-test-selection.md`。

角色委派：仅在需要独立编写或补齐非平凡 Java/JUnit 单元测试（涉及复杂不变量、边界或回归用例）时，按 `references/roles/java-unit-test-writer.md` 委派子 Agent 执行；只传该简报要求的输入包。若宿主已注册名称、职责及“仅写测试”权限边界均一致的原生 Agent 则优先调用；若不支持子 Agent 委派，由主流程按该简报约束执行并标注“同会话执行”。

本 Skill 可独立复制。安全敏感改动读取 `references/runtime-security-observability.md`，验证策略与结果状态读取 `references/testing-delivery.md`，并遵循目标项目约定。

## 不适用

- 纯前端任务（页面、组件、状态、样式、前端路由）使用目标项目约定或全局前端能力，不要加载本 Skill；即使请求提到接口，也先确认是否需要改服务端契约。只做表结构设计用 `db-design`。
- 新增 Spring Boot 接口的生成流程由本 Skill 的 `references/springboot-generation.md` 承担；已有表生成全链路使用外部生成能力。
- 独立 Java/Spring 静态审查可用 `java-code-review`；其他后端技术栈仍使用本 Skill 的对应参考。

## 硬规则

- 对外契约与持久化模型分离；Controller / RPC provider 保持薄，只做协议转换、校验、鉴权和响应映射。
- 事务边界围绕一个业务一致性单元，而不是 Controller 或工具方法边界。
- 远端调用必须有明确超时；只对瞬时且幂等的操作重试，避免多层叠加重试。
- 密钥、令牌、个人数据不得进入源码、日志、错误响应/错误信息、测试夹具或报告。
- 兼容性、性能或“恰好一次”等结论，没有证据支持时不得写成已确认。
- 行为变更必须能对应到验证证据；无法执行时标注 `blocked`，已执行但存在非阻断缺口时标注 `verified_with_risk`，不得把未完成验证写成通过。
