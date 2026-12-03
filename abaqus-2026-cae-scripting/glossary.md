# 术语表（glossary）

> Abaqus 2026 CAE Scripting 知识库配套术语表。格式：**Term** — 定义（章节号）。
> 注：`registerGuiMenuButton` 在章节文件中未展开，来源标注为 SKILL.md。

## A

- **AFXApp** — 应用对象，每应用一个，startup 文件中创建；管理消息队列、定时器、chores 与 GUI 更新；任意代码处用 `getAFXApp()` 取句柄（gui-ch27/28）。
- **AFXDataDialog** — 数据对话框基类（派生自 AFXDialog），与 mode/form 配合收集用户数据并用 keyword 连接控件；module/非持久 toolset 中的对话框必须用它（gui-ch14）。
- **AFXDialog** — 所有对话框类的基类（扩展 FXDialog），负责 action area 按钮体系；对话框本身无 modal 属性（gui-ch13、gui-ch11）。
- **AFXDialogStep** — procedure mode 中弹对话框的步骤，构造 `AFXDialogStep(procedure, dialog[, prompt])`（gui-ch22）。
- **AFXForm** — form mode 基类；构造器中定义 AFXGuiCommand 与各 keyword 为成员，`getFirstDialog`/`getNextDialog` 返回对话框序列（gui-ch21）。
- **AFXGuiCommand** — GUI 命令对象，封装一条发往内核的命令；构造 `(mode, method, objectName, registerQuery)`，method/objectName 均为字符串（gui-ch17）。
- **AFXKeyword** — 关键字基类，派生自 data target，自动保持 GUI 与应用数据同步；8 种派生：AFXInt/Float/String/Bool/SymConst/Tuple/Table/ObjectKeyword（gui-ch17）。
- **AFXMenuCommand** — 菜单命令按钮，向 mode 发 `AFXMode.ID_ACTIVATE` 激活 mode（gui-ch24）。
- **AFXModuleGui** — GUI module 基类，管理模块的菜单、工具栏、工具箱并随模块切换换入换出；构造 `AFXModuleGui(moduleName, displayTypes)`（gui-ch24）。
- **AFXPickStep** — procedure 中的视口拾取步骤，最少参数 `(procedure, keyword, prompt, entitiesToPick)`；拾取关键字通常为 AFXObjectKeyword（gui-ch23）。
- **AFXProcedure** — procedure mode 基类；`getFirstStep`/`getNextStep`/`getLoopStep` 组织步骤序列；类型分 NORMAL 与 SUBPROCEDURE（gui-ch22）。
- **AFXTable** — 功能最强的表格控件；构造 `(parent, nvisRows, nvisCols, numRows, numCols, tgt, sel, opts)`；单元格类型 TEXT/INT/FLOAT/BOOL/ICON/COLOR/LIST（gui-ch08）。
- **AFXTextField** — 单行文本输入框，可带前置标签与 check button；连到 keyword 时自动按关键字类型校验输入（gui-ch04）。
- **AFXToolsetGui** — toolset 基类，构造仅传 toolsetName；toolset 内组件的 parent 必须是 toolset 本身（gui-ch25）。

## B

- **Boolean** — ASI 布尔成员打印为 ON/OFF 有歧义；必须用 `if (member):` 真假测试，不与 `== OFF/0` 比较（scr-ch09）。

## C

- **copy constructor** — 复制构造：`ObjectName(name='x', objectToCopy=obj)`；可跨模型复制；部分对象须用抽象基类型 constructor（scr-ch14）。
- **create()** — widget 两阶段创建的第二阶段：构造只建数据结构，`create()` 才创建窗口；应用 `create()` 之后新建的 widget 必须手动调（gui-ch09）。
- **customKernel** — 自定义内核模块，提供 `mdb.customData`/`session.customData`、CommandRegister、RepositorySupport 等可通知 GUI 的基类（scr-ch12、gui-ch18）。

## D

- **DATADIALOG_BAILOUT** — AFXDataDialog opts flag；用户改过值再按 Cancel 时自动弹警告框确认（gui-ch14）。
- **data target** — keyword 的父类机制，分 value mode（ID=0，关心实际值）与 option mode（ID>0，多选一）（gui-ch17）。
- **DIALOG_UNPOST_DESTROY** — 对话框 opts flag；unpost 时只 destroy（释放 GUI 资源、保留数据结构），默认是 delete（连数据结构一起删）（gui-ch14）。

## F

- **findAt** — 以任意点坐标定位几何实体的方法，如 `inst.faces.findAt(((-25,30,10),))`；初始容差 1E-6；用 `+` 可合并同实例实体组装 region（scr-ch14）。
- **fieldOutput** — frame 上的场输出仓库；FieldOutput 的 `.values` 为 FieldValue 序列，成员含 nodeLabel/elementLabel/data/magnitude/mises/maxPrincipal 等（scr-ch25）。
- **frame** — step 下的帧，每个写出输出的增量一帧；`frames[-1]` 为末帧；频率/屈曲分析每特征模态一帧（scr-ch24）。
- **FX / AFX 前缀** — FX 开头是标准 FOX 库类，AFX 开头是 Abaqus 扩展类；同名类并存时用 AFX 版本（gui-ch01）。

## G

- **getAFXApp()** — 获取全局 AFXApp 应用对象的函数（gui-ch28）。
- **getSubset()** — FieldOutput 方法，按 `region/position/elementType` 取数据子集；参与运算的各场必须按相同顺序施加相同 getSubset（scr-ch25/27）。

## H

- **historyOutput** — HistoryRegion 上的历史输出仓库；`historyOutputs['U2'].data` 为 `(frameValue, value)` 元组序列（scr-ch25）。
- **HistoryRegion** — step 下汇集同一位置全部历史请求的容器，可为 node/integration point/region/whole model（scr-ch24）。

## K

- **kernel / GUI 进程** — Abaqus/CAE 以 kernel（访问数据库、执行建模命令）与 GUI（收集输入、发命令串）两个独立进程运行，IPC 通信（gui-ch16、gui-ch02）。

## M

- **maxEnvelope / minEnvelope** — 对多个 FieldOutput 取包络，返回 `(env, lcIndex)` 两个 FieldOutput（极值与取到极值的场索引）（scr-ch27）。
- **mdb** — Mdb 根对象，含 Model、Job 等，存入 .cae 可跨会话恢复；由 `from abaqus import *` 导入（scr-ch13）。
- **mode** — 控制某界面显示并发出相关命令的 GUI 机制，分 form mode 与 procedure mode 两类（gui-ch19、gui-ch02）。
- **monitorManager** — 消息回调管理器；`addMessageCallback(jobName, messageType, callback, userData)` 注册求解器消息回调，回调签名 `(jobName, messageType, data, userData)`（scr-ch16）。

## O

- **odb** — Odb 根对象，输出数据库的模型+结果数据；ODB 只有一个模型、无 `models['name']` 层（scr-ch13/24）。
- **OdbError** — ODB 打开/写入失败时抛出的 ASI 异常，用 `try/except OdbError` 捕获（scr-ch26）。
- **openOdb()** — 打开 ODB 的函数：`from odbAccess import openOdb`（或 `import visualization` 后 `visualization.openOdb`）（scr-ch24/25、scr-ch03）。
- **OdbSet** — ODB 中的 region（node set / element set / surface），如 `odb.rootAssembly.nodeSets['ALL NODES']`（scr-ch25）。

## P

- **processUpdates()** — 每个 GUI 更新周期调用的钩子，用于 transition 表达不了的联动；禁止耗时操作（gui-ch11/14）。
- **prototype application** — 快速试验对话框的定制应用：`abaqus cae -custom prototypeApp -noStartup`，改代码后用重载图标即时生效（gui-ch02）。
- **prettyPrint()** — `from textRepr import *` 后 `prettyPrint(odb, 2)` 文本化打印 ODB 对象结构树（scr-ch24）。

## R

- **registerGuiMenuButton** — plug-in 注册函数，把自定义 mode 挂进主菜单栏 Plug-ins 菜单（SKILL.md；章节文件未展开该 API）。
- **registerPluginToolset()** — 主窗口注册插件 toolset 的方法；插件 toolset 不用 `registerToolset`（gui-ch26/31）。
- **registerQuery** — AFXGuiCommand 第四参数；置 True 时 mode 启动及内核值变化自动用内核值刷新关键字；对象级手动注册用 `obj.registerQuery(callback)`（gui-ch17/18）。
- **registerToolset** — 注册 toolset：`mainWindow.registerToolset(...)`（会话级持久）或 `module.registerToolset(ts, GUI_IN_* 标志)`（随模块显隐）（gui-ch24/25）。
- **Repository** — 存储同类型对象的容器，类似字典但只有 constructor 能加入；键访问 `repo['Name']`，方法 `keys()/values()/items()/changeKey()`；多数仓库无序，勿用 `keys()[i]` 按下标取键（scr-ch09、scr-ch12）。

## S

- **SEL_COMMAND / SEL_UPDATE** — 最常见两类消息类型：SEL_COMMAND 表示控件被提交，SEL_UPDATE 请求 target 更新控件状态（gui-ch17）。
- **session** — Session 根对象，含视口、远程队列、自定义视图等，会话间不保存（scr-ch13）。
- **step** — ODB 的 results data 顶层容器（OdbStep），含 frames 与 historyRegions 仓库；每个分析步一个（scr-ch24）。
- **SymbolicConstant** — ASI 定义的全大写常量（如 `ON/OFF`、`THREE_D`、`INTEGRATION_POINT`）；用前须 `from abaqusConstants import *`；可经 `SymbolicConstant(...)` constructor 自建（scr-ch09）。

## T

- **target / message 机制** — GUI 进程内通信机制：控件把消息（selector = ID+类型）发给 target 对象；`FXMAPFUNC(self, type, ID, class.method)` 建映射（gui-ch17）。

## V

- **viewport** — session 下的视口对象；`setValues(displayedObject=...)` 可显示 Part/Assembly/Sketch/Odb/XYPlot/None（scr-ch14、scr-ch13）。
