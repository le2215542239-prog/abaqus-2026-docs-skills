---
name: abaqus-2026-cae-scripting
description: 'Abaqus 2026 脚本接口与 GUI 定制知识库（官方 Scripting/GUI Toolkit 用户指南提炼），写 Abaqus Python 脚本、ODB 后处理、CAE 插件/工具集时查阅'
---

<!-- argument-hint: [主题、API 名或章节号，如 odb 读取 / gui-ch08 / scr-ch25] -->

# Abaqus 2026 CAE Scripting 知识库
**来源**：Abaqus 2026 官方文档（本机 SIMULIA2026doc）· Scripting User's Guide（scr-ch01~39）+ GUI Toolkit User's Guide（gui-ch01~31）
**生成**：2026-09-27 · **定位**：技术细节速查。keyword 级语法与精确签名以原文档为准；全局规划与验收以用户项目记忆为准。

## 如何使用

- **无参数** — 加载本页核心框架与速查路线
- **按主题** — 问 "odb 读取"、"form mode"、"table widget" 等，按主题索引定位章节文件后阅读回答
- **按章节** — 说 `scr-ch25` / `gui-ch08` 直接加载对应章节
- 章节文件在 `chapters/` 下按需加载，不一次占满上下文

---

## 核心框架与速查路线

### 1. 脚本接口总体架构（Abaqus Scripting Interface, ASI）
- **三命令层**：`abaqus/abaqus cae` 启动命令 → 内核命令（model/odb 数据操作，记入 .jnl/.rpy）→ GUI 命令（abaqusGui 模块，仅 GUI 进程）。
- **对象模型导航**：session（视图/视口）→ mdb（Model 仓库：Part/Assembly/Material/Step/Load/BC/Mesh/Job）→ odb（结果库）。写脚本先用 `__members__`/tab 补全探对象路径（scr-ch08/13）。
- **数据类型约定**：返回值多为 `SymbolicConstant`（比较用 `==` 或 `str()` 归一）、`Boolean`（ON/OFF）、Repository（`mdb.models['Name']` 键访问）（scr-ch09）。
- **错误处理**：内核抛标准 Python 异常 + ASI 专有异常（如 `OdbError`）；noGUI 脚本 print 不回显，须写标记/报告文件（scr-ch11，结合项目经验）。

### 2. ODB 后处理路线（最高频场景）
1. `from odbAccess import openOdb` → `odb = openOdb('job.odb')`（scr-ch25）
2. model data：`odb.rootAssembly.instances[...].nodes/elements`
3. results data：`odb.steps['Step-1'].frames[-1].fieldOutputs['S'].getSubset(region=...)`
4. history：`odb.steps[...].historyRegions[...].historyOutputs['U2'].data`
5. 运算/包络：`maxEnvelope()`、`getTransformedField()`（scr-ch27）；12 个官方示例脚本（scr-ch28）
- 写 ODB：`Odb()` → Part/addNodes/addElements → Step/Frame → FieldOutput.addData（scr-ch26）
- C++ 接口：`odb_initializeAPI/odb_finalizeAPI`，bulk data 读法提速（scr-ch29~39）

### 3. CAE 插件/GUI 定制决策路线（GUI Toolkit）
1. **选形态**：plug-in（改现有 CAE，AFXToolsetGui/AFXModuleGui 注册）vs 自定义应用（AFXApp，独立 GUI）。绝大多数选 plug-in（gui-ch01/02）。
2. **选 mode**：无拾取/多对话框向导 → form mode（AFXForm）；视口拾取/高亮 → procedure mode（AFXProcedure + AFXPickStep）（gui-ch19~23）。
3. **对话框**：收集数据一律 `AFXDataDialog` 派生；widget 用 keyword 连接（target-message），简单联动 `addTransition`，复杂联动 `processUpdates`（gui-ch13/14/17）。
4. **注册**：`registerGuiMenuButton` 挂菜单；toolset 挂主窗口（持久）或模块（随模块显隐）（gui-ch24/25）。
5. **两阶段创建**：构造只建对象，`create()` 才实例化 X11 资源（gui-ch09）。

### 4. 常用命令速查
- 提交作业并等待：`mdb.jobs['Job-1'].submit()` + `waitForCompletion()`；消息队列回调见 scr-ch16。
- 打开 CAE 偏好：`caePrefsAccess.openAbaqusPrefs(...)`（scr-ch22）。
- noGUI 可靠调用、RP 集合、Equation 约束等**项目验证经验见用户记忆**（abaqus_2022/abaqus_2026_local 条目），本册只覆盖官方文档内容。

### 5. 已知提取缺口（用前注意）
- scr-ch24 执行方式列表、ch27/37 包络规则细则、ch32 具体目录列表在纯文本提取中缺失；公式符号（θ 等）部分丢失。涉及这些点时回查原文档（路径见各章节"来源"行）。

---

## 章节索引

### Scripting User's Guide（scr，39 章）

| # | 章节 | 内容 |
|---|---|---|
| [scr-ch01](chapters/scr-ch01-about-the-scripting-interface.md) | ASI 概述 | CAE 与脚本接口关系 |
| [scr-ch02](chapters/scr-ch02-creating-a-part.md) | 示例：创建 part | 首个建模脚本 |
| [scr-ch03](chapters/scr-ch03-reading-from-an-output-database.md) | 示例：读 ODB | 首个后处理脚本 |
| [scr-ch04](chapters/scr-ch04-introduction-to-python.md) | Python 入门 | 解释器、资源 |
| [scr-ch05](chapters/scr-ch05-the-basics-of-python.md) | Python 基础 | 变量、类型、控制流 |
| [scr-ch06](chapters/scr-ch06-programming-techniques.md) | 编程技巧 | 函数、字典、文件 IO |
| [scr-ch07](chapters/scr-ch07-using-python-and-the-scripting-interface.md) | 执行脚本 | 脚本运行方式 |
| [scr-ch08](chapters/scr-ch08-documentation-style.md) | 文档约定 | Access/Path/命令顺序 |
| [scr-ch09](chapters/scr-ch09-scripting-interface-data-types.md) | 数据类型 | SymbolicConstant/Boolean/Repository |
| [scr-ch10](chapters/scr-ch10-object-oriented-programming-and-the-scripting-interface.md) | OOP 与接口 | 接口的面向对象结构 |
| [scr-ch11](chapters/scr-ch11-error-handling.md) | 错误处理 | 异常体系 |
| [scr-ch12](chapters/scr-ch12-extending-the-scripting-interface.md) | 扩展接口 | 自定义数据、CommandRegister、GUI 交互 |
| [scr-ch13](chapters/scr-ch13-the-abaqus-object-model.md) | 对象模型 | session/mdb 结构、Model 对象模型 |
| [scr-ch14](chapters/scr-ch14-copying-deleting-and-renaming-objects.md) | 复制/删除/重命名 | 对象管理操作 |
| [scr-ch15](chapters/scr-ch15-prompting-the-user-for-input.md) | 用户输入 | 单值/多值/警告确认 |
| [scr-ch16](chapters/scr-ch16-interacting-with-standard-and-explicit.md) | 与求解器交互 | 消息处理、等 job、回调 |
| [scr-ch17](chapters/scr-ch17-the-abaqus-python-development-environment.md) | PDE 概述 | 开发环境定位 |
| [scr-ch18](chapters/scr-ch18-abaqus-pde-basics.md) | PDE 基础 | 启动、文件管理、编辑 |
| [scr-ch19](chapters/scr-ch19-using-the-abaqus-pde.md) | PDE 使用 | 运行、调试器、断点 |
| [scr-ch20](chapters/scr-ch20-reproducing-the-cantilever-beam-tutorial.md) | 悬臂梁复现 | 完整建模脚本示例 |
| [scr-ch21](chapters/scr-ch21-generating-a-customized-plot.md) | 定制云图 | openOdb+视口+批量 PNG |
| [scr-ch22](chapters/scr-ch22-investigating-skew-sensitivity-of-shell-elements.md) | 斜板参数研究 | 参数化建模/作业/XY 图 |
| [scr-ch23](chapters/scr-ch23-using-the-abaqus-scripting-interface-to-access-an-output-database.md) | ODB 访问概述 | 预备知识、对象模型映射 |
| [scr-ch24](chapters/scr-ch24-object-model-for-the-output-database.md) | ODB 对象模型（Python） | model/results 数据结构 |
| [scr-ch25](chapters/scr-ch25-reading-from-an-output-database.md) | 读 ODB（Python） | field/history/getSubset 全链条 |
| [scr-ch26](chapters/scr-ch26-writing-to-an-output-database.md) | 写 ODB（Python） | Odb/Step/Frame/addData |
| [scr-ch27](chapters/scr-ch27-computations-with-abaqus-results.md) | 结果运算（Python） | 运算规则、包络、变换 |
| [scr-ch28](chapters/scr-ch28-example-scripts-that-access-data-from-an-output-database.md) | Python 示例目录 | 12 个官方示例脚本 |
| [scr-ch29](chapters/scr-ch29-using-c-to-access-an-output-database.md) | C++ 接口概述 | 定位与前置知识 |
| [scr-ch30](chapters/scr-ch30-abaqus-scripting-interface-documentation-style.md) | C++ 文档约定 | Access/Path/Prototype |
| [scr-ch31](chapters/scr-ch31-object-model-for-the-output-database.md) | ODB 对象模型（C++） | abaqus make、ABQmain |
| [scr-ch32](chapters/scr-ch32-accessing-the-c-interface-from-an-existing-application.md) | C++ 环境配置 | initializeAPI、库路径 |
| [scr-ch33](chapters/scr-ch33-the-abaqus-c-api-architecture.md) | C++ API 架构 | odb_ 前缀、构造器约定 |
| [scr-ch34](chapters/scr-ch34-utility-interface.md) | C++ 工具类 | String/Sequence/Repository |
| [scr-ch35](chapters/scr-ch35-reading-from-an-output-database.md) | 读 ODB（C++） | bulk data 提速 |
| [scr-ch36](chapters/scr-ch36-writing-to-an-output-database.md) | 写 ODB（C++） | 全流程 |
| [scr-ch37](chapters/scr-ch37-computations-with-abaqus-results.md) | 结果运算（C++） | 运算/包络/变换 |
| [scr-ch38](chapters/scr-ch38-improving-the-efficiency-of-your-scripts.md) | C++ 提速法则 | 缓存、引用避免拷贝 |
| [scr-ch39](chapters/scr-ch39-example-programs-that-access-data-from-an-output-database.md) | C++ 示例目录 | 官方示例程序 |

### GUI Toolkit User's Guide（gui，31 章）

| # | 章节 | 内容 |
|---|---|---|
| [gui-ch01](chapters/gui-ch01-introduction.md) | 概述 | 定位、四种定制方式、能力边界 |
| [gui-ch02](chapters/gui-ch02-getting-started.md) | 入门 | kernel/GUI 分工、plug-in vs 应用 |
| [gui-ch03](chapters/gui-ch03-labels-buttons.md) | 标签与按钮 | FX 按钮族、菜单体系、popup |
| [gui-ch04](chapters/gui-ch04-text-widgets.md) | 文本控件 | AFXTextField、FXText |
| [gui-ch05](chapters/gui-ch05-lists-combo-boxes.md) | 列表与组合框 | AFXList/ComboBox/ListBox 选型 |
| [gui-ch06](chapters/gui-ch06-range-widgets.md) | 范围控件 | Slider、Spinner |
| [gui-ch07](chapters/gui-ch07-tree-widgets.md) | 树控件 | FXTreeList、OptionTreeList |
| [gui-ch08](chapters/gui-ch08-table-widget.md) | 表格控件 | AFXTable 全解 |
| [gui-ch09](chapters/gui-ch09-misc-widgets.md) | 杂项控件 | Note、ProgressBar、create() 规则 |
| [gui-ch10](chapters/gui-ch10-layout-managers.md) | 布局管理器 | 全部布局器、hints、padding |
| [gui-ch11](chapters/gui-ch11-dialog-boxes.md) | 对话框概述 | 四类、modal、show/hide |
| [gui-ch12](chapters/gui-ch12-message-dialog-boxes.md) | 消息对话框 | error/warning/info 及变体 |
| [gui-ch13](chapters/gui-ch13-custom-dialog-boxes.md) | 自定义对话框 | AFXDialog 派生、action 按钮 |
| [gui-ch14](chapters/gui-ch14-data-dialog-boxes.md) | 数据对话框 | AFXDataDialog、bailout、transitions |
| [gui-ch15](chapters/gui-ch15-common-dialog-boxes.md) | 通用对话框 | 文件/打印/颜色选择器 |
| [gui-ch16](chapters/gui-ch16-commands.md) | 命令 | kernel vs GUI 命令、journal 规则 |
| [gui-ch17](chapters/gui-ch17-gui-commands.md) | GUI 命令 | AFXGuiCommand/AFXKeyword 体系 |
| [gui-ch18](chapters/gui-ch18-kernel-data-notification.md) | 内核数据通知 | registerQuery、kernelAccess 陷阱 |
| [gui-ch19](chapters/gui-ch19-modes.md) | 模式概述 | form vs procedure 选择 |
| [gui-ch20](chapters/gui-ch20-mode-processing.md) | 模式处理 | activate/issueCommands 等钩子 |
| [gui-ch21](chapters/gui-ch21-form-modes.md) | form 模式 | AFXForm、对话框序列 |
| [gui-ch22](chapters/gui-ch22-procedure-modes.md) | procedure 模式 | AFXProcedure、step 序列 |
| [gui-ch23](chapters/gui-ch23-picking-in-procedures.md) | 拾取 | AFXPickStep、refinement、限制 |
| [gui-ch24](chapters/gui-ch24-gui-module-example.md) | GUI 模块示例 | AFXModuleGui 完整示例 |
| [gui-ch25](chapters/gui-ch25-gui-toolset.md) | GUI 工具集 | AFXToolsetGui、注册方式 |
| [gui-ch26](chapters/gui-ch26-cae-modules-toolsets.md) | 定制 CAE 模块/工具集 | 派生定制点对照表 |
| [gui-ch27](chapters/gui-ch27-creating-an-application.md) | 创建应用 | startup 脚本、cae/viewer token |
| [gui-ch28](chapters/gui-ch28-application-object.md) | 应用对象 | AFXApp、getAFXApp 等 |
| [gui-ch29](chapters/gui-ch29-main-window.md) | 主窗口 | 九大组件及访问 |
| [gui-ch30](chapters/gui-ch30-customizing-main-window.md) | 主窗口定制原则 | module vs toolset 组织 |
| [gui-ch31](chapters/gui-ch31-cae-main-window.md) | CAE 主窗口示例 | CaeMainWindow、图标、颜色 |

## 主题索引（高频）

- **ODB 读取** → scr-ch23/24/25/35；**ODB 写入** → scr-ch26/36
- **场输出/历史输出运算、包络** → scr-ch27/37；**后处理效率** → scr-ch38
- **提交/监控作业、消息回调** → scr-ch16；**PDE 调试** → scr-ch17~19
- **建模脚本入门** → scr-ch02/20；**云图批量出图** → scr-ch21
- **对象模型导航、Repository、SymbolicConstant** → scr-ch08/09/13
- **插件开发路线** → gui-ch01/02 + gui-ch19~25；**keyword/widget 连接** → gui-ch17
- **数据对话框** → gui-ch14；**布局** → gui-ch10；**表格** → gui-ch08
- **拾取交互** → gui-ch22/23；**定制 CAE 模块** → gui-ch26
- **内核数据变化通知** → gui-ch18；**命令与 journal 记录** → gui-ch16

## 配套文件

- [glossary.md](glossary.md) — 术语表（FX/AFX 类、ASI 概念）
- [patterns.md](patterns.md) — 常用代码模式（ODB 读法、对话框骨架、mode 骨架等）
- [cheatsheet.md](cheatsheet.md) — 决策速查（形态选择、mode 选择、ODB 路线选择）

## 范围与限制

本 skill 只覆盖上述两本官方用户指南，内容为提炼总结而非原文；精确签名/keyword 语法以原文档（`D:\Program Files\Dassault Systemes\SIMULIA2026doc\English\`）为准。Abaqus Keywords Reference、单元参考、分析指南等其他分册未纳入本册。已知提取缺口见上文第 5 节。另注意：官方指南中的部分示例脚本为 Python 2 旧语法（`execfile`、`print` 语句、`has_key` 等），章节文件按原文保留；Abaqus 2026 内核为 Python 3，实际写脚本时需自行改写为 Python 3 语法。
