---
name: code-simplifier
description: 在保持行为完全不变的前提下简化、清理、重构或提升代码可读性。用于最近修改代码的整理、降低复杂度、消除重复、改进命名、统一项目规范、按语言惯例改写、避免过度抽象，以及在实现后主动做代码精炼。支持按 TypeScript/JavaScript、React、Python、Go、Rust、Java、C#、Shell 等语言加载差异化规范。
---

# Code Simplifier

这是 Codex 入口。触发后先读取 `references/core.md`，再按涉及语言读取 `references/languages/` 中的对应规范。

## 共享规范

- 核心流程：`references/core.md`
- 通用语言规则：`references/languages/common.md`
- TypeScript/JavaScript：`references/languages/typescript-javascript.md`
- React 或 JSX/TSX 组件：`references/languages/react.md`
- Python：`references/languages/python.md`
- Go：`references/languages/go.md`
- Rust：`references/languages/rust.md`
- Java：`references/languages/java.md`
- C#：`references/languages/csharp.md`
- Shell/PowerShell：`references/languages/shell.md`

如果语言不在列表中，使用核心流程、通用语言规则、项目规范和该语言相邻代码风格，不臆造大规模规则。
