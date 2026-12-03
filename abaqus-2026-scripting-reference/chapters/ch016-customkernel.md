# Chapter 016: Python commands / CustomKernel module

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：CommandRegister object、RepositorySupport object、RegisteredDictionary object、RegisteredList object、RegisteredTuple object

## 核心要点
`customKernel` 模块为自定义内核对象提供基础设施：可被 GUI 查询、内容变化时通知 GUI 刷新。开发 Abaqus/CAE 自定义应用（AFXApp 派生类）并把数据挂到 `mdb.customData`、`session.customData`、`session.odbs[name].customData` 时使用。

## 关键概念
- **CommandRegister**：基类。派生类可被 GUI 查询并在内容变化时通知 GUI；`customKernel.CommandRegister()`。
- **RepositorySupport**：派生自 CommandRegister 的基类，用于派生"包含自定义仓库"的类。访问路径：`import customKernel`；`mdb.customData`、`session.customData`、`session.odbs[name].customData`。
- **RegisteredDictionary**：派生自 CommandRegister 的字典；键必须是字符串或整数；支持 Python dict 全部方法 + `changeKey(...)`（改键名）。
- **RegisteredList**：支持 Python list 全部方法的注册列表。
- **RegisteredTuple**：`customKernel.RegisteredTuple(tuple)`；元素必须是 CommandRegister 派生对象。

## 命令与 API

| 类 | 路径 | 说明 |
|---|---|---|
| CommandRegister() | customKernel.CommandRegister | 通用可注册基类 |
| RepositorySupport() | customKernel.RepositorySupport | 仓库容器基类；方法 `Repository(...)` 在类上安装仓库（RegisteredDictionary 实例） |
| RegisteredDictionary() | customKernel.RegisteredDictionary | dict + changeKey |
| RegisteredList() | customKernel.RegisteredList | 与 Python list 同方法 |
| RegisteredTuple(tuple) | customKernel.RegisteredTuple | 元素须为 CommandRegister 派生 |

### RepositorySupport.Repository(...)
- 仓库是 RegisteredDictionary 实例；存入对象**假定有 `name` 属性**作为仓库键；`changeKey` 会同步修改该 name 属性（必填参数细节在提取文本中缺失）。

## 代码示例
```python
import customKernel

class MyAppData(customKernel.RepositorySupport):
    def __init__(self):
        self.Repository('parts', customKernel.RegisteredDictionary())

mdb.customData = MyAppData()
```
- **说明**：派生 RepositorySupport 并在类中安装名为 'parts' 的注册仓库，挂到 mdb.customData 供 GUI 查询（结构示意；实际自定义应用按 customKernel 指南组织）。

## 常见误区
- **仓库中存无 name 属性的对象**：Repository 约定对象有 `name` 属性作键，changeKey 依赖它，缺失会导致键/数据不同步。
- **用普通 dict/list 存自定义 GUI 数据**：普通容器不通知 GUI，界面不会随数据变化刷新——必须用 Registered* 版本。
- **RegisteredDictionary 用非 str/int 键**：键类型仅限字符串或整数。

## 要点速记
1. 自定义内核数据都要 `import customKernel` 并派生其基类。
2. 需要仓库容器派生 RepositorySupport，类内调 `self.Repository(name, RegisteredDictionary())`。
3. 挂点三选一：mdb.customData / session.customData / session.odbs[name].customData。
4. 容器元素若需 GUI 通知，必须用 RegisteredDictionary/List/Tuple。

## 关联
- **ch002**：caePrefsAccess 修改 CAE 首选项，常与自定义应用配合。
- **外部概念**：Abaqus GUI Toolkit（AFX/FX）自定义应用开发、mdb/session 的 customData 机制。
