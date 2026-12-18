# 跨工具交接指南 · 资料核对

以下结论来自产品文档。尚未在三个客户端逐一实测。

## S1 · [Codex 项目指令](https://developers.openai.com/codex/guides/agents-md/)

Codex 会在开始工作前读取适用的项目指令。同一目录若有有效的 `AGENTS.override.md`，它优先于 `AGENTS.md`。如果 Codex 没有识别出项目根目录，它只检查当前目录。因此交接时应从项目根目录打开。

## S2 · [Cursor 项目规则](https://cursor.com/docs/context/rules)

项目根目录的 `AGENTS.md` 可用来提供通用指令。规则里提到某个文件名，并不保证该文件的内容已经加载。接手指令应明确要求打开进度记录与实际初稿。

## S3 · [Kiro 工作区指令](https://kiro.dev/docs/steering/)

Kiro 支持自动发现工作区根目录的 `AGENTS.md`。该文件不支持按条件加载的模式。常驻指令宜保持简短，具体任务进度可另存并按需读取。
