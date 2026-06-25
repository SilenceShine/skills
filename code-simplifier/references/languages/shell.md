# Shell / PowerShell 简化规范

## 通用原则

- 保持命令执行顺序、退出码、环境变量、副作用和当前工作目录语义。
- 不把一次性脚本改成长期驻留进程。
- 不改变路径解析、通配符展开、引用和编码行为。

## PowerShell

- Windows 项目中优先使用 PowerShell 原生命令，例如 `Get-Content`、`Set-Content`、`Select-Object`、`Where-Object`。
- 文件路径使用 `-LiteralPath` 处理特殊字符。
- 删除重复管道和无用变量，但保留能解释步骤意图的中间变量。
- 不在 PowerShell 中引入 Unix 文本工具，除非项目明确依赖它们。

## POSIX Shell

- 保持 `set -euo pipefail` 等 shell option 语义。
- 引用变量，避免 word splitting 和 glob 意外行为。
- 不把清晰的多行命令压成难调试的一行。
- 保持 trap、临时文件清理和退出码处理。
