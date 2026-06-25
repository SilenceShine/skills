---
name: code-simplifier
description: 在保持行为完全不变的前提下简化、清理、重构或提升代码可读性。用于最近修改代码的整理、降低复杂度、消除重复、改进命名、统一项目规范、按语言惯例改写、避免过度抽象，以及在实现后主动做代码精炼。支持按 TypeScript/JavaScript、React、Python、Go、Rust、Java、C#、Shell 等语言加载差异化规范。
---

# Code Simplifier

这是 Claude Code 入口。触发后读取仓库中的共享规范，再按涉及语言读取对应语言规范。

## 共享规范

- 核心流程：`../../../code-simplifier/references/core.md`
- 通用语言规则：`../../../code-simplifier/references/languages/common.md`
- TypeScript/JavaScript：`../../../code-simplifier/references/languages/typescript-javascript.md`
- React 或 JSX/TSX 组件：`../../../code-simplifier/references/languages/react.md`
- Python：`../../../code-simplifier/references/languages/python.md`
- Go：`../../../code-simplifier/references/languages/go.md`
- Rust：`../../../code-simplifier/references/languages/rust.md`
- Java：`../../../code-simplifier/references/languages/java.md`
- C#：`../../../code-simplifier/references/languages/csharp.md`
- Shell/PowerShell：`../../../code-simplifier/references/languages/shell.md`

如果语言不在列表中，使用核心流程、通用语言规则、项目规范和该语言相邻代码风格，不臆造大规模规则。
