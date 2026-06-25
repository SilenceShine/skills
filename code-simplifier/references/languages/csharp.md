# C# 简化规范

## 风格

- 遵循 `.editorconfig`、StyleCop、Roslyn analyzer 和项目命名约定。
- 保持 namespace、可见性、属性、特性和 nullable reference types 语义。
- 删除未使用 `using`，但不改变公共 API。

## 类型与控制流

- 使用模式匹配、空合并和表达式体成员时，以可读性为准。
- 多条件逻辑优先使用清晰的 `switch` expression 或 `if`/`else`；复杂嵌套表达式应拆开。
- 不把可调试的业务逻辑压成过密的 LINQ 链。

## 异步与资源

- 不改变 `async`/`await` 行为、取消令牌、ConfigureAwait 策略或异常传播。
- 保持 `using`、`await using`、dispose 时机和锁边界。
- 不改变 LINQ 延迟执行与立即执行语义，除非确认行为一致。

## 错误处理

- 保持异常类型、消息、inner exception 和日志行为。
- 不捕获宽泛异常后静默失败。
