# Chapter scr-07: Using the Abaqus Scripting Interface / Using Python and the Abaqus Scripting Interface

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Executing scripts

## 核心要点
明确不同脚本该用什么方式执行：纯 Python 脚本可用 `abaqus python`，凡访问 Abaqus/CAE 模块功能的脚本必须由内核解释、在 CAE 内运行；并介绍长脚本的中止按钮。

## 关键概念
- **纯 Python 脚本**：不访问 Abaqus/CAE 功能时，可在系统提示符下用 `abaqus python scriptname.py` 执行，跑完返回系统提示符。
- **访问 CAE 模块的脚本**：语句必须由 Abaqus/CAE kernel 解释，不能用系统 Python 解释器运行；须在 CAE 内通过主菜单 File→Run Script 选择文件执行。
- **必备导入**：访问 CAE 功能的脚本必须含 `from abaqus import *` 与 `from abaqusConstants import *`。
- **ODB 脚本**：访问和操作输出数据库数据的脚本两种执行方式皆可。
- **stop 按钮**：从 CLI、宏或菜单运行的脚本运行超过预定时长后，CAE 显示 stop 按钮可中止脚本。

## 命令与 API
- `abaqus python scriptname.py` — 系统级执行纯 Python 脚本。
- `showStopButtonInGui`（`abaqus` 模块中的命令）— 其他运行方式（如插件）下想让 stop 按钮出现，需在运行脚本前执行该命令；从用户界面运行脚本时该命令不会自动发出。

## 代码示例
```python
from abaqus import *
from abaqusConstants import *

# 插件或其他非标准方式运行长脚本前，先启用中止按钮
showStopButtonInGui()
# ... 脚本主体 ...
```
- **说明**：任何访问 CAE 模块的脚本都以两行标准导入开头；需要可中止性时显式调用 `showStopButtonInGui()`。

## 常见误区
- **用系统 Python 跑 CAE 脚本**：访问 CAE 模块功能的脚本不能在系统提示符的 Python 解释器中运行，必须由内核解释。
- **以为 stop 按钮自动出现**：插件等非 CLI/菜单方式运行的脚本不会自动显示 stop 按钮，要手动调 `showStopButtonInGui`。

## 要点速记
1. 纯 Python 用 `abaqus python xxx.py`，CAE 功能脚本必须在 CAE 内 Run Script。
2. CAE 脚本开头固定 `from abaqus import *` + `from abaqusConstants import *`。
3. 只碰 ODB 的脚本两种运行方式都可以。
4. 长脚本运行前调 `showStopButtonInGui()` 以允许用户中止。

## 关联
- **scr-ch01**：所有脚本运行入口的完整清单（启动参数、noGUI 等）。
- **scr-ch02**：标准脚本骨架示例。
- **外部概念**：解释器宿主差异（嵌入式内核 vs 独立解释器）。
