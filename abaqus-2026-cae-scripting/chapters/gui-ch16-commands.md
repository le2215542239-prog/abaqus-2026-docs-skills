# Chapter gui-16: Issuing Commands / Commands

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：An overview of commands · The kernel and GUI processes · Executing commands · Kernel commands

## 核心要点
本章建立命令体系的基础：kernel 命令与 GUI 命令的分工、kernel/GUI 两进程的通信机制、kernel 命令的结构，以及用 `sendCommand` 执行命令时 replay/journal 记录与异常处理的规则。

## 关键概念
- **两类命令**：**kernel commands** 构建、分析、后处理有限元模型（Abaqus Scripting Reference Guide）；**GUI commands** 处理用户输入并构造发往 kernel 的命令字符串（Abaqus GUI Toolkit Reference Guide）。
- **两进程通信**：Abaqus/CAE 跑在 kernel 与 GUI 两个进程中，用 IPC 协议通信（GUI 查询 kernel 数据、kernel 通知 GUI 数据变更）；GUI 进程内部用 targets/messages 与 GUI updating 机制通信。
- **kernel 命令结构**：object + method + arguments(keywords)，如 `session.viewports['Viewport: 1'].setValues(width=50, height=100)`；也可无 object，如 `LeafFromElementSets(elementSets='PART-1-1.E1')`。
- **sendCommand(command, writeToReplay, writeToJournal)**：默认写 replay 文件、不写 journal 文件。改模型的命令应两者都记录；只改 session 数据（如 viewport 视图）的只记 replay。
- **journal 与恢复**：约定 replay 文件应能完整重现交互会话；只有写入 journal 的命令才能在应用退出后用于数据恢复。
- **journalMethodCall**：自写 kernel 模块时用它记录命令到 journal，优于 `sendCommand` 的 writeToJournal 参数；改 Mdb 的 `customData` 的命令应调用它。

## 命令与 API
- `from abaqusGui import sendCommand`；`sendCommand("mdb.customData.myCommand('Cmd-1', 50, 200)")`
- kernel 侧查询/通知：`registerQuery` / `unregisterQuery`（详见 gui-ch18）

## 代码示例
```python
from abaqusGui import sendCommand
try:
    sendCommand("mdb.customData.myCommand('Cmd-1', 50, 200)")
except ValueError as x:
    print('an exception was raised: ValueError: %s' % (x))
except:
    exc_type, exc_value = sys.exc_info()[:2]
    print('error. %s.%s' % (exc_type.__name__, exc_value))
```
- **说明**：`sendCommand` 应包在 try 块中捕获 kernel 命令抛出的异常；异常必须是 class-based 而非字符串才能被捕获。

## 常见误区
- **对 Abaqus Scripting Interface 命令设 writeToJournal=True**：ASI 命令会自动 journal 自己，再设 True 会在 journal 里记两遍。
- **改 Mdb 内置内容的命令调 journalMethodCall**：内置 ASI 命令已默认 journaled，重复记录；只有改 `customData` 的命令才需调。
- **发命令不做异常处理**：kernel 命令异常应捕获；且异常需为类异常，字符串异常捕不到。

## 要点速记
1. 区分两类命令：kernel 命令动模型，GUI 命令收集输入并组装 kernel 命令字符串。
2. 用 `sendCommand` 执行命令字符串，并用 try/except 包裹。
3. 改模型的命令记 replay+journal；只改视图等 session 数据的只记 replay。
4. 自写 kernel 函数用 `journalMethodCall` 记 journal，不要用 writeToJournal 参数。
5. ASI 命令已自动 journaled——别再开 writeToJournal。

## 关联
- **gui-ch17**：GUI commands——GUI 命令构造、keyword/target 细节。
- **gui-ch18**：Receiving notification of kernel data changes——registerQuery 机制。
- **gui-ch02**：Getting Started——kernel/GUI 分工的开发流程含义。
- **外部概念**：进程间通信（IPC）、命令模式、replay/journal 日志。
