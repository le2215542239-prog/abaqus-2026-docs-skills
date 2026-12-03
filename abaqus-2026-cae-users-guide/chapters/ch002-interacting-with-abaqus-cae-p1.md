# Chapter 002: Interacting with Abaqus/CAE（1/7）—— 启动退出、主窗口、模块与 toolset、帮助

> 来源：Abaqus/CAE User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Introduction；Starting Abaqus/CAE；Exiting；abaqus_2026.gpr files；inactive session；main window/menu bar/toolbars/context bar/viewport；What is a module/toolset；mouse buttons；context-sensitive help；HTML guides；keyword help；Learning Community；release/licensing；procedure 与 prompt area；dialog 基础、表达式、灰显组件

## 核心要点
本章讲 Abaqus/CAE 的启动/退出、主窗口各区域职责、module 与 toolset 的概念，以及帮助系统入口；新用户与写启动脚本（noGUI/startup）的人先查本章。

## 关键概念
- **Module**：按建模任务划分的功能单元（Part、Property、Assembly、Step、Interaction、Load、Mesh、Job、Visualization…），顺序对应建模逻辑流程；Abaqus/Viewer 只含 Visualization module。从 context bar 的 Module list 或 Model Tree 切换；不同 viewport 可关联不同 module。
- **Toolset**：跨模块共享的工具集（Set、Surface、Datum、Partition、Query、Amplitude、Analytical Field、Attachment、CAD Connection、Color Code、Coordinate System、Customize、Discrete Field、Display Group、Edit Mesh、Feature Manipulation、Field Output、Filter、Free Body、Geometry Edit、Path、Reference Point、Stream、Virtual Topology、XY Data、Plug-in 等），多带 manager 对话框可 edit/copy/rename/delete。
- **Procedure**：分步任务（如 Sketcher 画圆弧三步），每步指令显示在主窗口底部 prompt area；按钮 X=Cancel，左箭头=Previous，耗时操作（healing、meshing、X–Y 提取）有停止按钮。
- **abaqus_2026.gpr**：保存 GUI 设置（窗口/对话框尺寸位置，退出时自动存入 home 目录）与 display options（用 File→Save Display Options 保存）；可用 Scripting Interface 编辑，删除即恢复默认。

## 命令与启动选项
启动命令：`abaqus cae` 或 `abaqus viewer`，后接选项：

| 选项 | 作用 |
| --- | --- |
| `database=` | 启动时打开 .cae（model database）或 .odb（output database；Viewer 只能开 .odb） |
| `replay=` | 启动即回放 replay-file 中的命令；不能含控制流语句 |
| `recover=` | 用 journal 文件（model_database_name.jnl）重建 model database（Viewer 不可用） |
| `startup=` / `script=` | 启动时运行 Python 配置文件（在环境文件之后执行，不回显到 replay 文件）；`--` 后可传参数 |
| `noGUI=` | 无界面运行 Python 脚本（默认扩展名 .py），完成后退出；忽略其他命令行选项；`--` 传参 |
| `noenvstartup` | 不执行环境文件中的配置命令 |
| `noSavedOptions` / `noSavedGuiPrefs` | 不应用 abaqus_2026.gpr 中的 display options / GUI 设置 |
| `noStartupDialog` | 不显示 Start Session 对话框 |
| `custom=` | 运行 Abaqus GUI Toolkit 定制应用 |
| `guiTester` | 附带启动 Abaqus Python Development Environment (PDE)，可调试脚本 |
| `guiRecord` / `guiNoRecord` | 把 GUI 操作记录到 abaqus.guiLog（可用环境变量 ABQ_CAE_GUIRECORD 预设）；不能与 guiTester 同用 |

退出时 GUI 设置自动写入 abaqus_2026.gpr；会话操作记录到 `abaqus.rpy` 可用于重现。
闲置超时：默认 60 分钟无操作即归还 license token（用环境文件 abaqus_v6.env 中 `cae_timeout` 调整）；丢失 license 时 Abaqus/CAE 可选择保存当前 model database（仅已完成部分），Viewer 无此选项。

## 主窗口与鼠标约定
- 主窗口区域：Title bar（版本+当前 .cae 名）、Menu bar（File/Model/Viewport/View/Plug-ins/Help，随模块变化）、Toolbars、Context bar（Module list 与模块相关列表，始终对应当前 viewport=深灰标题栏）、Model Tree、Results Tree、Toolbox area、Canvas/Viewport、Prompt area、Message area 与 Command line interface（共用同一区域，点左下角图标切换；新消息时图标背景变红）。F11 切换全屏。
- Command line interface：内嵌 Python 解释器，`>>>` 主提示符、`...` 续行；可用于验证表达式求值。
- 鼠标：button 1 选择/点击；button 2 = 完成当前选择/接受 prompt area 高亮默认按钮（滚轮上下缩放视图）；button 3 按住弹出与当前 procedure 相关的快捷菜单（等价于 prompt area 按钮）。
- Toolbars：拖拽 grip 可停靠 Top/Bottom/Left/Right 或 Float（button 3 点击 grip 选位置/Flip）；含 Work Directories、View Manipulation、View Options、Views（默认不显示）、Render Style、Visible Objects、Selection（无活动 procedure 时可用）、Query、Display Group、Color Code（含 translucency 滑块）、View Cut、Field Output（Primary/Deformed/Symbol 变量选择）等。

## 对话框与表达式
- 浮点/复数输入框可写 Python 算术表达式（如 `cos(2.5/(4.9*pi))`，会话启动时已 import math）；表达式求值后只保留数值。prompt line 与部分对话框不支持表达式时，可在命令行求值后粘贴。
- 对象命名规则：part/model/instance/set/surface/feature/job 名最长 80 字符，其他 38 字符；导入对象名由内部拼接生成，合计超 80 字符会致 data check 失败；不得以数字开头（model/job 除外）、不得以下划线或空格开头结尾、不得含句点、双引号、反斜线；`Assembly` 为保留名；避免使用 `*`。
- 灰显（dimmed）组件表示当前条件不满足；灰显项仍有 context-sensitive help，但无 tooltip。

## 帮助系统
- `Help→On Context`（或菜单栏 help 工具）后点击任意界面项，显示对应文档；`Help→On Module` 打开当前模块章节；另有 Getting Started、Release Notes、`Help→About Abaqus`/`About Licensing`。
- Keyword browser：`Help→Keyword Browser`（主菜单），表格列出 keyword 与对应 module/toolset 并含文档超链接。
- HTML 文档在浏览器中浏览/搜索；Learning Community 提供教程与问答。

## 常见误区
- **在 replay 文件中写控制流**：replay 选项不能执行含控制流语句的脚本，需要逻辑请用 startup/noGUI。
- **给导入对象起过长名字**：内部拼接后超 80 字符会使 data check 失败。
- **以为闲置超时结束会话**：会话不终止，只是归还 token；无 license 时才弹出 reacquire/save/exit 对话框。

## 要点速记
1. 用 `abaqus cae noGUI=script.py -- args` 做无界面批处理。
2. 删除 abaqus_2026.gpr 即恢复全部默认 GUI/显示设置。
3. 选完对象按 button 2 确认，按 button 3 看快捷菜单。
4. prompt area 是 procedure 的操作向导，先看它再找菜单。
5. 数字输入框可直接写 Python 表达式。
6. 名字别含 `.` `"` `\`，别用保留名 Assembly。

## 关联
- **ch003**：对话框按钮、表格数据输入、manager 与 step-dependent 对象。
- **ch004**：Model Tree/Results Tree 与 viewport 管理。
- **ch009**：replay/journal 文件与 model database 的保存恢复。
- **外部概念**：Abaqus Scripting Interface、abaqus_v6.env 环境文件、PDE。
