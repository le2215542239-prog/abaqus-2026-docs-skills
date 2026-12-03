# Chapter scr-01: About the Abaqus Scripting Interface

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus/CAE and the Abaqus Scripting Interface；How does the Abaqus Scripting Interface interact with Abaqus/CAE?

## 核心要点
介绍 Abaqus Scripting Interface（ASI）与 Abaqus/CAE 的关系：它是 Python 的扩展，让用户绕过 GUI 直接与内核通信；本章同时列出运行脚本的各种入口方式。

## 关键概念
- **Abaqus Scripting Interface (ASI)**：Python 的面向对象扩展，包含 ASI 命令的文件称为 script；ASI 使用 Python 的语法与运算符。
- **GUI 与内核**：GUI 每个操作都会内部生成 Python 命令发送给 Abaqus/CAE kernel；kernel 解释命令并构建模型的内部表示，是 Abaqus/CAE 的"大脑"。
- **script**：纯 ASCII 文本文件，包含一串 Python 语句；适合重复执行的多条命令或让 Abaqus/CAE 以预定状态启动（标准打印配置、远程队列、标准材料库等）。
- **Macro Manager**：可把 GUI 生成的一串 ASI 命令录制到宏文件中（见 Creating and running a macro）。
- **CLI**：主窗口左下角切换出的命令行界面，可输入单条命令或粘贴命令序列，也可当作简单计算器；消息/错误显示在 message area。

## 命令与 API
- `abaqus cae script=myscript.py` — 启动 Abaqus/CAE 时运行脚本。
- `abaqus viewer script=myscript.py` — Abaqus/Viewer 的等价命令。
- `abaqus cae noGUI=myscript.py` / `abaqus viewer noGUI=myscript.py` — 无 GUI 运行：只启动内核，脚本结束后内核终止；适合自动化前/后处理。
- 命令行向脚本传参：脚本名后加 `--`，后跟以空格分隔的参数；执行过程忽略这些参数，但脚本内可访问。
- CLI 中执行脚本：`execfile('myscript.py')`（文件位于当前目录）。
- GUI 入口：启动屏幕的 **Run Script**，或主菜单 **File→Run Script**。

## 代码示例
```bash
# 带参数启动并运行脚本
abaqus cae script=myscript.py -- arg1 arg2

# 无界面批处理
abaqus cae noGUI=postprocess.py
```
- **说明**：两种最常用的脚本启动方式——正常 GUI 会话内运行与纯内核批处理模式。

## 参考表
| 运行方式 | 命令/操作 | 适用场景 |
| --- | --- | --- |
| 启动时运行 | `abaqus cae script=myscript.py` | 会话初始化到预定状态 |
| 无 GUI 运行 | `abaqus cae noGUI=myscript.py` | 自动化前后处理，省显示开销 |
| 启动屏幕 | 点击 Run Script | 交互式选择脚本 |
| File 菜单 | File→Run Script | 会话中随时运行 |
| CLI | `execfile('myscript.py')` | 调试、小段脚本 |

## 常见误区
- **以为 noGUI 模式功能完整**：无 GUI 时脚本不能与用户交互、不能监控作业、不能生成动画。
- **以为 noGUI 下作业排队生效**：无界面运行时作业总是交互式执行，指定的作业队列会被忽略。

## 要点速记
1. 用 `abaqus cae script=xxx.py` 让会话启动即进入预定状态。
2. 批量前后处理用 `abaqus cae noGUI=xxx.py`，省去 GUI 开销。
3. 在 CLI 里用 `execfile('xxx.py')` 快速试验脚本。
4. 用 Macro Manager 录制 GUI 操作来反向学习对应的 ASI 命令。
5. 脚本传参走 `--` 之后的命令行参数。

## 关联
- **scr-ch07**：执行脚本的更多细节与内核交互。
- **scr-ch02**：第一个完整建模仿例脚本。
- **外部概念**：Python 脚本文件、命令行参数传递（`sys.argv`）。
