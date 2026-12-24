# Spring 测试选择与执行证据

先读取构建文件、Spring/JDK 版本及已有测试，选择能暴露目标缺陷的最低层；下面是选择依据，不是新增依赖清单。

| 需要证明 | 测试形式 | 不能证明 |
| --- | --- | --- |
| 纯规则/状态流转/依赖错误 | JUnit，必要时 Mockito | Spring 代理、事务、SQL 或真实鉴权 |
| 请求绑定、校验、异常映射 | `@WebMvcTest` / MockMvc Web 切片 | 完整 Bean 装配或真实数据库；导入的配置决定实际范围 |
| 装配、事务代理、持久化行为 | `@SpringBootTest` 或项目切片 + 同方言隔离数据库 | 单用 Mock repository 不能证明事务回滚/锁语义 |
| 真实 HTTP 入口与序列化 | 实际服务/随机端口 + HTTP 客户端 | 仅 MockMvc 不证明网络、代理或部署入口 |
| RPC/事件消费方兼容 | 契约测试 + 必要边界联调 | 只编译 DTO 不证明旧消费方可读取 |

## 测试先行

明确要求 TDD 或测试先行时，每轮只推进一个可观察的业务行为。

1. **红**：从生产入口或可测试的公开接口编写该行为的断言。复用现有夹具，将真实网络或时钟等可变依赖隔离在既有接缝上。用项目命令运行，记录测试确实被发现且因目标行为缺失而失败。
2. **绿**：做能满足这个断言的最小实现，复跑同一测试和受影响的正常路径。针对扣费、库存等副作用，覆盖应发生一次与应完全拒绝的场景。
3. **重构**：在测试通过后整理职责，再跑原测试。若更改断言或夹具契约，说明它对应哪项已确认的行为变化。

测试发现、编译与依赖错误分别修到可执行，再确认红灯。需要验证代理事务、真实 HTTP 或方言约束时，按上表升级测试层级，并记录宿主与环境前提。

## 单元测试骨架

按实际类和框架替换；领域规则可以直接构造对象，只有外部依赖需隔离时才 Mock。断言输出和不变量，调用次数只在“不能执行副作用”等契约下有价值。

```java
@Test
void cancel_rejects_shipped_order_without_releasing_stock() {
    var order = orderInState(SHIPPED);
    assertThrows(InvalidOrderState.class, () -> service.cancel(order));
    verify(stockClient, never()).release(any());
    assertEquals(SHIPPED, order.state());
}
```

这是结构示例，类型和辅助方法取自目标项目，不能宣称直接可编译。Mock 的返回必须代表真实契约；避免深层 Mock 将错误装配和空返回掩盖。

## 事务与数据库

使用目标数据库方言和 schema；项目已有隔离数据库优先，已有 Testcontainers 时按锁定镜像版本使用。MyBatis 映射、唯一约束、事务自调用和提交后行为需实际装配；不复制 JPA 模型替代项目 Mapper。

检查测试自身 `@Transactional` 是否掩盖生产缺失事务、提交后回调或异步行为。必要时经生产入口调用，在独立事务中读取持久化结果，制造中途异常验证回滚；清理测试数据不等于证明业务事务成立。

## 测试发现与覆盖率

核对 Surefire/Failsafe 或 Gradle task 的 include/exclude、profile 与实际测试数。Maven 常见单测在 `test`、Failsafe 集测在 `integration-test`/`verify`，只有项目真实绑定时才成立；零测试、skip 或只编译不可报告测试通过。

Gradle 构建缓存（`FROM-CACHE` / `UP-TO-DATE`）叠加 `@Testcontainers(disabledWithoutDocker = true)` 时，Docker 不可用可能跳过集测却让构建成功并把跳过结果写入缓存。对必选集成测试，先确认 Docker 可用，必要时禁用构建缓存（如 `--no-build-cache` 并清理该任务输出）重跑，再核对本次生成的 JUnit XML 报告，明确区分 required skips（任一即判未通过）与项目允许的 optional skips。（来源：ECC `springboot-verification` 2026-12-24 巡检吸收）

JaCoCo `report` 生成报告，`check` 或项目等价任务才执行覆盖门禁；阈值来自项目约定。记录目标类/分支覆盖和关键行为断言。针对小步红绿复测，保留同一命令及目标断言结果。

方法参考：ECC [springboot-tdd](https://github.com/affaan-m/everything-claude-code/blob/b38be6a7f6350964d59328b52f0624e1d1d552d1/skills/springboot-tdd/SKILL.md)、[springboot-verification](https://github.com/affaan-m/everything-claude-code/blob/b38be6a7f6350964d59328b52f0624e1d1d552d1/skills/springboot-verification/SKILL.md)，commit `b38be6a7f6350964d59328b52f0624e1d1d552d1`，2026-10-31 中文重写；修正测试类型、发现和覆盖门禁的边界，未移植上游构建配置。
