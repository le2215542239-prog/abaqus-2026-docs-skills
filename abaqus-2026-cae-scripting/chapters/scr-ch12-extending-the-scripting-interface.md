# Chapter scr-12: Using the Abaqus Scripting Interface / Extending the Abaqus Scripting Interface

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Storing custom data in the model database or in other objects；Interaction with the GUI；CommandRegister class；Repositories；Repository methods；RepositorySupport；Registered dictionaries；Registered lists；Registered tuples；Session data；Saving application data in a model database；Checking a model database when it is opened

## 核心要点
用 `customKernel` 模块扩展内核：在 `mdb.customData`/`session.customData` 上存自定义数据，用 CommandRegister/RepositorySupport 派生可被 GUI 查询和通知的类，用 Registered* 容器，并用 appData + verifyMdb/initializeMdb 做应用级版本管理。

## 关键概念
- **`mdb.customData`**：`customKernel` 模块给 `mdb` 增加的成员；保存模型数据库时其下数据一并保存（内部用 Python `pickle`，故不能存文件对象等不可 pickle 的对象）；重新打开 `.cae` 后仍可访问。
- **`session.customData`**：同样 API，但数据只存活于当前会话，关闭即丢；适合存当前模型/ODB 等会话相关数据。
- **CommandRegister**：派生出自 GUI 可查询、内容变化可通知 GUI 的通用类；不建仓库就派生自它。
- **RepositorySupport**：派生出可含子仓库的类，用其 `Repository` 方法建仓库层级；`mdb.customData` 本身就是 RepositorySupport 实例。仓库内对象的 constructor 第一参数必须是 `name`（基础设施自动赋给 `name` 成员）；可用 `repr(self)` 在 constructor 中取对象路径。
- **Registered\* 容器**：`RegisteredDictionary`（键限 String/Int，带 `changeKey`）、`RegisteredList`、`RegisteredTuple`（成员须派生自 CommandRegister）——GUI 可查询、变化可通知；容器内值须同类型。
- **appData**：`customKernel.AbaqusAppData()` 实例，存应用版本等；`setAppData(name, appData)` 每个应用名只能调一次；存库时从 `session.customData.appData` 复制到 `mdb.customData.appData`。
- **打开时校验**：`customKernel.setVerifyMdb(appName, verifyMdb)` / `setInitializeMdb(appName, initializeMdb)` / `processInitialMdb(appName)`；启动脚本（`startup` 选项）在初始化完成后执行，初始 MDB 无本应用 customData 时调 `initializeMdb`，有则调 `verifyMdb`；`setVerifyMdb`/`setInitializeMdb` 每应用名也只能调一次。

## 命令与 API
- `mdb.customData.Repository('blocks', Block)` — 建仓库（参数：仓库名 + constructor 或 constructor 序列，可多个 constructor 共用一仓库，如 sections）。
- 仓库方法：`keys()`、`has_key()`、`values()`、`items()`、`changeKey(fromName, toName)`（同时改实例的 `name` 成员）、`len(repo)`。
- `mdb.customData.Block(name='Block-1')` — 建对象入仓库，`mdb.customData.blocks['Block-1']` 访问。
- `customKernel.setAppData('My App', myAppData)`、`setVerifyMdb`、`setInitializeMdb`、`processInitialMdb`。

## 代码示例
```python
from abaqus import *
from customKernel import CommandRegister, RepositorySupport

class Block(CommandRegister):
    def __init__(self, name):
        CommandRegister.__init__(self)

class Model(RepositorySupport):
    def __init__(self, name):
        RepositorySupport.__init__(self)
        self.Repository('blocks', Block)     # 子仓库

mdb.customData.Repository('models', Model)
mdb.customData.Model('Model-1')
mdb.customData.models['Model-1'].Block('Block-1')

import customKernel
myAppData = customKernel.AbaqusAppData()
myAppData.majorVersion = 1
customKernel.setAppData('My App', myAppData)
```
- **说明**：演示双层仓库层级（models → blocks）与应用数据注册。

## 常见误区
- **存不可 pickle 的对象**：customData 经 pickle 存入 `.cae`，文件对象等无法保存；自定义类实例要求打开库时对应模块可用（传给别人时要带上自定义模块）。
- **以为改 customData 会触发保存提示**：CAE 不跟踪 customData 变化，只改了 customData 时退出不会提示保存。
- **派生错基类**：不建仓库应派生 `CommandRegister`，需要子仓库才派生 `RepositorySupport`。
- **容器中混类型**：Registered* 容器值必须同类型，否则 GUI 访问报错。

## 要点速记
1. 自定义内核数据挂到 `mdb.customData` 下，随 `.cae` 一起保存。
2. 会话级临时数据放 `session.customData`，别指望持久化。
3. 用 `RepositorySupport.Repository(name, Constructor)` 建仓库层级。
4. 仓库内对象派生 `CommandRegister`/`RepositorySupport` 以获得 GUI 通知能力。
5. 用 `AbaqusAppData` + `setAppData` 记录应用版本，`verifyMdb`/`initializeMdb` 在打开库时升级或初始化数据。
6. 分发含自定义数据的 `.cae` 时同时分发定义自定义类的模块。

## 关联
- **scr-ch09**：内置仓库的行为约定（keys、changeKey）。
- **scr-ch13**：对象模型中 `mdb`/`session` 的位置。
- **外部概念**：Python pickle 序列化限制、观察者模式（GUI 通知）。
