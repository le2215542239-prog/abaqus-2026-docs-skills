# Chapter gui-27: Creating a customized application / Creating an application

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the GUI code；Startup script；Licensing and execution

## 核心要点
本章讲定制应用的整体结构与启动方式：应用 = 内核代码 + GUI 代码；GUI 代码从 startup script 起步（创建 `AFXApp` → 主窗口 → 注册模块/工具集 → `app.run()`）；命令行用 `abaqus cae|viewer -custom startupScript` 启动，license token 决定可用的内核模块。

## 关键概念
- **应用两大件**：kernel code（Python 模块，完成建 part、后处理等任务，见 Scripting 指南）+ GUI code（收集内核所需输入的用户界面）。
- **GUI 层次**：startup script → application object（`AFXApp`，与窗口管理器交互、控制主窗口）→ main window（菜单栏/工具栏/工具箱）→ 注册 modules 与 toolsets 组织功能 → widget library 建对话框。
- **AFXApp / init / create / run**：`AFXApp(name, vendor)` 构造数据结构；`app.init(sys.argv)` 传命令行参数；`app.create()` 创建应用所需全部 GUI 窗口；`app.run()` 显示应用（含自定义启动对话框）并进入事件循环。
- **setStartupCB(func)**：注册启动完成后的回调（如弹自定义对话框）；**必须在 `app.create()` 之后调用**。
- **license token**：`abaqus cae` 检出 `cae` token，可访问全部 Abaqus/CAE 内核模块；`abaqus viewer` 检出 `viewer` token，仅可访问 visualization 内核模块。应用若需导入 Visualization 以外的 Abaqus 模块，必须用 `cae` token。
- **-noStartup 选项**：启动定制应用时用于阻止 Abaqus/CAE 弹出自己的启动对话框（见 Abaqus/CAE Execution）。

## 命令与 API
| API / 命令 | 说明 |
| --- | --- |
| `abaqus cae -custom startupScript` | 以 cae token 启动定制应用 |
| `abaqus viewer -custom startupScript` | 以 viewer token 启动（仅 visualization 内核） |
| `from abaqusGui import *` | 导入全部构造器，含 `AFXApp` |
| `app = AFXApp('Abaqus/CAE', 'SIMULIA')` | 构造应用对象 |
| `app.init(sys.argv)` | 初始化，传命令行参数 |
| `CaeMainWindow(app)` | 构造主窗口 |
| `app.create()` | 创建全部 GUI 窗口 |
| `setStartupCB(myStartupCB)` | 注册启动回调；须在 `app.create()` 之后 |
| `app.run()` | 显示应用并进入事件循环 |

## 代码示例
```python
from abaqusGui import *
import sys
from caeMainWindow import CaeMainWindow

# 启动完成后弹自定义对话框的回调
def myStartupCB():
    from myStartupDB import MyStartupDB
    db = MyStartupDB()
    db.create()
    db.show()

app = AFXApp('Abaqus/CAE', 'SIMULIA')
app.init(sys.argv)

CaeMainWindow(app)          # 构造主窗口
app.create()                # 创建 GUI 窗口

setStartupCB(myStartupCB)   # 必须在 app.create() 之后

app.run()                   # 显示并进入事件循环
```
- **说明**：典型 startup script 全骨架；`abaqus cae -custom myApp.py -noStartup` 启动且不显示 CAE 自带启动对话框。

## 常见误区
- **setStartupCB 调用时机错误**：在 `app.create()` 之前注册启动回调无效，必须在其后。
- **token 选错**：应用要导入 Part/Mesh 等非 Visualization 内核模块却用 `abaqus viewer -custom` 启动，将因只有 viewer token 而失败。
- **漏调 create/run**：`AFXApp` 构造只建数据结构，窗口由 `create()` 创建、显示与事件循环由 `run()` 完成。
- **CAE 启动对话框干扰**：定制应用未加 `-noStartup` 时会先弹 Abaqus/CAE 自己的启动对话框。

## 要点速记
1. 用 `abaqus cae -custom startupScript` 启动；只用可视化功能才用 `abaqus viewer -custom`。
2. startup 顺序固定：`AFXApp` → `init(sys.argv)` → 主窗口 → `create()` → `setStartupCB` → `run()`。
3. 启动回调 `setStartupCB` 放在 `app.create()` 之后。
4. 屏蔽 CAE 自带启动对话框：加 `-noStartup`。
5. 功能按 module/toolset 分组注册到主窗口，对话框用 widget library 搭建。

## 关联
- **gui-ch28**：AFXApp 应用对象的常用方法。
- **gui-ch29 / gui-ch30 / gui-ch31**：主窗口结构、定制与 CAE 主窗口示例。
- **gui-ch24–26**：注册到主窗口的模块与工具集。
- **外部概念**：应用框架生命周期（init/create/run 三段式）。
