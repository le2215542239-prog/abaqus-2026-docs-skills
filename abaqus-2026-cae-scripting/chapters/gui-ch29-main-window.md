# Chapter gui-29: Creating a customized application / The main window

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the main window；The title bar；The menu bar；Toolbars；The context bar；The module toolbox；The drawing area and canvas；The prompt area；The message area；The command line interface

## 核心要点
本章逐一介绍主窗口的九大组件（标题栏、菜单栏、工具栏、context bar、module toolbox、canvas/绘图区、提示区、消息区、CLI）及各自的访问方法；主窗口本身只提供基础设施，功能靠注册模块与工具集加入，同一时刻只显示一个模块的组件并负责换入换出。

## 关键概念
- **AFXMainWindow 构造**：`AFXMainWindow(app, title, icon=None, miniIcon=None, opts=DECOR_ALL, x=0, y=0, w=0, h=0)`。
- **标题栏**：默认由 `AFXApp` 构造参数生成，格式 `productName + majorNumber + '.' + minorNumber + '-' + updateNumber`（如 `Abaqus/CAE 6.12-1`）；未指定版本号默认取当前 Abaqus/CAE 版本；`prerelease=True` 时 update 前加 `PRE`（`6.12-PRE1`）；打开 MDB 后附加 `MDB: <路径>`，路径超 50 字符时取前 25 + … + 后 25。在 AFXMainWindow 构造中指定 title 可覆盖默认（忽略 AFXApp 参数），但 MDB 名与最大化视口名仍会显示。`getAFXMainWindow().getTitle()` 取标题串。
- **菜单栏三区**：persistent toolset menus（会话全程可见）、module menus（随当前模块换入换出）、help menu。访问：`getMenubar()`。
- **工具栏**：默认显示在主菜单栏下一行；模块/toolset 内用 `self.getToolbarGroup(toolbarName)` 取自己的工具栏组（名称见主菜单相应对话框）。
- **context bar**：含当前模块等上下文控件（如当前 part）；访问：`getContextBar()`。
- **module toolbox**：当前模块常用工具图标，切模块时整体替换；访问：`getToolbox()`。
- **canvas 与 drawing area**：canvas 是可创建/操控视口的无限空间，drawing area 是其可见部分的窗口；访问：`getAFXMainWindow().i_getCanvas()`。
- **prompt area**：显示引导用户的提示与 WIP 消息；procedure 中在此显示提示（见 gui-ch23）。
- **message area**：显示信息与警告消息；`mainWindow.writeToMessageArea('...')` 写入。
- **CLI**：内核侧 Python 解释器接口，**不**提供 GUI 侧解释器访问；用户输入的 Scripting Interface 命令发往内核，也可当计算器用。toolkit 不期望用户用 CLI 发命令（正常命令经 mode 发送）。不用时可 `mainWindow.hideCli()` 隐藏。

## 命令与 API
| 访问语句 | 目标 |
| --- | --- |
| `getAFXApp().getAFXMainWindow()` | 主窗口 |
| `mw.getTitle()` | 标题栏字符串 |
| `mw.getMenubar()` | 菜单栏 |
| `self.getToolbarGroup(name)` | 模块/toolset 内取工具栏组 |
| `mw.getContextBar()` | context bar |
| `mw.getToolbox()` | module toolbox |
| `mw.i_getCanvas()` | canvas |
| `mw.writeToMessageArea('Warning: ...')` | 写消息区 |
| `mw.hideCli()` | 隐藏 CLI |

## 常见误区
- **向主窗口直接加功能**：主窗口只做基础设施，功能必须通过注册 module/toolset 加入。
- **CLI 当 GUI 控制台**：CLI 连接的是内核解释器，不能访问 GUI 侧 Python 对象；GUI 命令也不应靠 CLI 手敲，应走 mode。
- **覆盖标题后丢信息**：在 AFXMainWindow 指定 title 会忽略 AFXApp 的产品名/版本参数（MDB 名与最大化视口名除外，仍显示）。
- **以为多模块组件共存**：同一时刻只显示一个模块的菜单/工具栏/工具箱。

## 要点速记
1. 主窗口组件访问一律经 `getAFXApp().getAFXMainWindow().<方法>`。
2. 标题默认自动拼版本；定制标题在 `AFXMainWindow(app, title, ...)` 中指定。
3. 警告/信息用 `writeToMessageArea`；procedure 引导写在 prompt area。
4. 应用不用 CLI 时调 `hideCli()` 隐藏。
5. 模块自有工具栏用 `self.getToolbarGroup(toolbarName)` 访问。

## 关联
- **gui-ch30 / gui-ch31**：主窗口定制与 CAE 主窗口完整示例。
- **gui-ch24**：模块的菜单/工具栏/工具箱如何注册进主窗口。
- **gui-ch23**：procedure 在 prompt area 的提示。
- **外部概念**：MVC 中的 shell/容器角色。
