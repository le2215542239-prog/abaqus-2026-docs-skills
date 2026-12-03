# Chapter gui-18: Issuing Commands / Receiving notification of kernel data changes

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Automatically registering a query on kernel objects；Manually registering a query on kernel objects；Using registerQuery on kernelAccess proxy objects；Recognizing when custom kernel data change

## 核心要点
本章讲 query（查询）机制：让 GUI 进程在内核数据变化时得到通知并刷新界面。两种方式——在 `AFXGuiCommand` 构造时用 `registerQuery=True` 自动注册，或对仓库等对象手动调用 `registerQuery(callback)`；同时说明在 kernelAccess 代理上注册查询的 KeyError 陷阱及规避方法。

## 关键概念
- **query（查询）**：GUI 进程注册在内核对象上的监听；对象变化时基础设施自动回调或更新关键字。
- **自动注册**：`AFXGuiCommand(mode, method, objectName, registerQuery)` 的第四个参数；默认 `False`。置 True 后，对象变化时 GUI 关键字自动更新为内核最新值。
- **手动注册**：对不直接属于命令的对象（如仓库），调用 `obj.registerQuery(callback[, callOnRegister])`。
- **callOnRegister（第二参数）**：默认 `True`，注册时立即回调一次；置 `False` 可避免注册瞬间的时序错误。
- **unregisterQuery**：注销查询，参数必须与注册时完全一致。
- **customKernel 模块**：自定义内核对象要向 GUI 发变更通知，必须使用 `customKernel` 提供的特殊类（详见"Extending the Abaqus Scripting Interface"）。

## 命令与 API
| API | 说明 |
| --- | --- |
| `AFXGuiCommand(mode, 'setValues', 'mdb.models[%s].parts[%s]', True)` | 自动注册 query；用户切换当前 part 时命令路径自动更新 |
| `obj.registerQuery(callback)` | 手动注册；对象（含仓库）创建/删除/改名/编辑均触发 callback |
| `obj.registerQuery(callback, False)` | 注册时不立即回调，避免时序错误 |
| `obj.unregisterQuery(callback)` | 注销；参数须与注册一致 |
| `customKernel` 特殊类 | 自定义内核数据要支持 GUI 通知的必备基类 |

**惯例**：在自定义对话框的 `show()` 方法里注册查询，在 `hide()` 里注销。

## 代码示例
```python
class MyDialog(AFXDataDialog):
    # ...
    def onPartsChanged(self):
        # 更新对话框中的 part 列表
        pass

    def show(self):
        from kernelAccess import mdb
        mdb.models['Model-1'].parts.registerQuery(
            self.onPartsChanged)
        AFXDataDialog.show(self)

    def hide(self):
        from kernelAccess import mdb
        mdb.models['Model-1'].parts.unregisterQuery(
            self.onPartsChanged)
        AFXDataDialog.hide(self)
```
- **说明**：在 show/hide 中成对注册/注销查询；用户创建、删除、改名或编辑 part 时 `onPartsChanged` 被调用并刷新对话框。

## 常见误区
- **只注册不注销**：query 造成内核↔GUI 进程间流量；若对话框关闭后 query 触发而回调又操作已销毁的控件，应用可能直接退出。必须在 `hide()` 中 `unregisterQuery`。
- **在 kernelAccess 代理上注册查询**：虽然允许调用，但 query 实际总是注册在 `abaqusGui` 代理上。两类代理并不总是同步——若回调在内核命令（如 `changeKey`）完成前执行，`abaqusGui` 代理尚未看到新名称，用新 key 去注册会抛 `KeyError: 'ROD'`，甚至导致 Abaqus/CAE 停止响应。规避：把 `registerQuery` 第二参数设为 `False`。
- **自定义内核对象期待自动通知**：普通自定义类不会通知 GUI，必须基于 `customKernel` 模块的类实现。

## 要点速记
1. 编辑对象的命令用 `AFXGuiCommand(..., True)` 自动保持关键字最新。
2. 监听仓库用 `repo.registerQuery(callback)`，并在对话框 `hide()` 中对称注销。
3. 在 kernelAccess 代理链上注册时传第二参数 `False`，防 KeyError 时序陷阱。
4. 注销参数必须与注册参数完全相同。
5. 自定义内核数据要支持通知，继承 `customKernel` 模块的类。

## 关联
- **gui-ch17**：`registerQuery` 参数及 abaqusGui/kernelAccess 代理的差异。
- **gui-ch14**：AFXDataDialog 的 show/hide 生命周期，query 注册挂载点。
- **外部概念**：观察者模式（内核为 subject，GUI 回调为 observer）。
