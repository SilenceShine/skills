# Java 简化规范

## 风格

- 遵循项目格式化、Checkstyle、Spotless、Error Prone 或 IDE 规则。
- 保持包结构、可见性、注解和序列化相关声明。
- 删除未使用导入，避免无关重排。

## 类型与 API

- 不改变 public/protected 方法签名、异常声明、泛型边界、注解和重载解析。
- 不把清晰的领域类型替换成裸 `Map` 或 `Object`。
- 不为单次使用逻辑新增抽象类、接口或 builder。

## 控制流

- 使用早返回减少嵌套。
- 多状态分支优先使用 `switch` 或清晰的策略选择；不要引入反射或复杂动态分发。
- Stream 适合简单集合转换；复杂逻辑或需要调试的流程使用显式循环。

## 错误处理

- 保持 checked/unchecked exception 语义、错误消息和 cause 链。
- 不吞异常，不扩大捕获范围。
