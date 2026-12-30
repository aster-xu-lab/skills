# Problem Details 与错误契约

RFC 9457 规定的是**错误响应**，不影响成功响应的包装。一个 API 只保留一套错误策略。

## 先选错误契约

1. 检查现有异常处理、鉴权入口和 API 测试。
2. 已有遗留错误格式时，默认保留；迁移需要明确要求。
3. 成功 DTO 或统一响应包装可以和 Problem Details 共存；只有错误策略需要一致。
4. 不要在同一 API 混用多种错误体。

## 启用方式（按项目版本核对）

Servlet 栈常见配置：

```yaml
spring:
  mvc:
    problemdetails:
      enabled: true
```

WebFlux 使用对应属性与响应式异常处理；Servlet 模板不能直接当 WebFlux 处理器。具体键名以目标 Spring 版本文档为准。

## 字段

```json
{
  "type": "https://api.example.com/errors/order_not_found",
  "title": "Not Found",
  "status": 404,
  "detail": "Order not found",
  "instance": "/api/orders/123",
  "errorCode": "ORDER_NOT_FOUND"
}
```

规则：

- `type` 使用项目自有、稳定的 URI；省略时默认 `about:blank`，此时 `title` 应与 HTTP 状态短语一致。
- HTTP 状态与响应体 `status` 必须一致。
- JSON 错误使用 `application/problem+json`。
- 机器可读信息放扩展字段（如 `errorCode`、`violations`），不要让客户端解析人类可读文本。

## 异常映射

1. 领域异常带稳定错误码与 HTTP 状态；不要在领域层依赖 Web 类型（框架无关时由适配层映射）。
2. 处理器继承框架的异常基类，保留框架错误的默认处理。
3. 校验错误返回 400 + 字段级信息。
4. 未预期异常返回通用 500，完整异常只进服务端日志。
5. **过滤器链的鉴权失败**需要单独的入口点/拒绝处理器；Controller Advice 覆盖不到过滤器。
6. 方法级安全拒绝可能发生在 Dispatcher 内，要单独映射为 403，否则会被通用异常捕获成 500。
7. 不把持久化或基础设施异常的原始消息返回给客户端。

## 验证

用真实 HTTP 响应验证：

- 领域 404/422。
- 校验 400 与字段信息。
- 未预期 500 不含堆栈或内部消息。
- 畸形 JSON、不支持的方法等框架错误。
- 过滤器 401 与 403 单独测试。
- 断言内容类型、状态、稳定错误码。

## 常见坑

- 处理器捕获的异常类型与领域实际抛出的不一致。
- 强行把 Problem Details 塞进遗留 API。
- 每个错误都要求显式 `type`，忽略 `about:blank` 默认值。
- 把成功包装与错误契约当成互斥。
- 依赖 Advice 处理过滤器异常。
- 500 响应里返回内部异常消息。

（来源：RFC 9457；Spring MVC/WebFlux 错误响应文档；rrezartprebreza/spring-boot-skills 的 problem-details-rfc9457 方法，来源与许可见公开仓库说明）
