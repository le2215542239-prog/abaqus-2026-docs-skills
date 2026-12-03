# Chapter gui-17: Issuing Commands / GUI commands

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Constructing GUI commands；GUI commands and current objects；Keeping the GUI and commands up-to-date；Targets and messages；Automatic GUI updating；Data targets；Option versus value mode；AFXKeywords；Expression evaluation；Connecting keywords to widgets；Boolean, integer, float, and string keyword examples；Symbolic constant keyword examples；Tuple keyword examples；Table keyword example；Object keyword example；Defaults objects；AFXTargets；Accessing kernel data from the GUI

## 核心要点
本章讲 GUI 命令体系：用 `AFXGuiCommand` 封装一条发往内核的命令，用 AFXKeyword 派生类收集参数并自动与对话框控件同步；同时讲解 target/message 消息机制、data target 的 push/pull 同步、以及 GUI 侧访问内核数据的两种模块。写插件菜单/对话框发命令时必读。

## 关键概念
- **AFXGuiCommand**：GUI 命令对象，构造参数为 `(mode, method, objectName, registerQuery)`；`method` 与 `objectName` 均为字符串。
- **AFXKeyword**：关键字基类，派生自 data target，自动保持 GUI 与应用数据同步；持有名称、默认值、previous value，供命令拼参数。
- **value mode / option mode**：data target 的两种工作模式。value mode 关心数据实际值（ID=0）；option mode 关心"多选一"（ID>0，用控件自身消息 ID 作选项值）。
- **push state / pull state**：控件双向同步的两种状态——push 时控件把用户输入推给 target；pull 时（GUI 空闲发起 SEL_UPDATE）控件向 target 拉取最新状态。
- **SEL_COMMAND / SEL_UPDATE**：两类最常见消息类型；SEL_COMMAND 表示控件被提交（如点击按钮），SEL_UPDATE 请求 target 更新控件状态。
- **FXMAPFUNC**：消息映射宏，参数为 `(self, message type, message ID, className.methodName)`；范围映射用 `FXMAPFUNCS`（多一个 end ID 参数）。
- **registerQuery**：`AFXGuiCommand` 的布尔参数，置 True 时 mode 启动及内核值变化时自动用内核值刷新关键字。
- **defaults object**：通过 `registerDefaultsObject(cmd, 'session.defaultGraphicsOptions')` 注册，对话框 Defaults 按钮按下时把关键字恢复为该对象的默认值。

## 命令与 API

| API | 说明 |
| --- | --- |
| `AFXGuiCommand(mode, method, objectName, registerQuery)` | 例：`AFXGuiCommand(self, 'setValues', 'session.graphicsOptions', True)` |
| `AFXIntKeyword / AFXFloatKeyword / AFXStringKeyword / AFXBoolKeyword / AFXSymConstKeyword / AFXTupleKeyword / AFXTableKeyword / AFXObjectKeyword` | 8 种关键字类型；前两个参数均为 `(cmd, name)`，第三参数 `isRequired` |
| `keyword.setDefaultValue(...)` / `setValueToDefault()` / `setValue(...)` | 改默认值不影响当前值；只改当前值用 setValue |
| `AFXGuiCommand.setKeywordValuesToDefaults()` | 一般在 mode 的 `getFirstDialog` 中调用，每次弹出对话框前初始化全部关键字 |
| `widget.setTarget(self)` / `setSelector(self.ID_x)` | 构造函数未接收 target/ID 时事后设置 |
| `object.handle(sender, MKUINT(ID, SEL_COMMAND), None)` | 手动向对象发消息 |
| `SELID(sel)` / `SELTYPE(sel)` | 从 selector 提取消息 ID 与类型 |
| `from abaqusGui import mdb, session` | 快速代理对象（进程内调用，可能滞后，脚本运行期间不更新；不允许任意方法调用，仅 `keys()/values()/items()` 等仓库方法） |
| `from kernelAccess import mdb, session` | 同步 IPC 访问内核，永远最新但慢；startup 脚本完成前不得查询 |

**当前对象特殊语法**（objectName 中 `%s` 由 mode 替换为当前名，切勿硬编码名称）：

| 对象指定 | 解释 |
| --- | --- |
| `mdb.models[%s]` | 当前模型 |
| `mdb.models[%s].parts[%s]` | 当前部件 |
| `mdb.models[%s].sketches[%s]` | 当前草图 |
| `session.odbs[%s]` | 当前输出数据库 |
| `session.viewports[%s]` | 当前视口（mode 自动对 session 注册 query，切视口后命令保持最新） |

**关键字与控件连接时的 ID（option vs value mode）**：

| 关键字 | ID | 含义 |
| --- | --- | --- |
| AFXIntKeyword | 0 | value mode，接 text field/list/combo/spinner |
| AFXIntKeyword | >0 | option mode，接 radio button |
| AFXSymConstKeyword | 0 | value mode（list/combo，项的 user data 存符号常量 ID） |
| AFXSymConstKeyword | 符号常量 `.getId()` | option mode，接 radio button；**不可**接 FXCheckButton |
| AFXBoolKeyword | 0 | value mode，仅接布尔控件（FXCheckButton） |
| AFXTupleKeyword | 0 | 单控件收集整个元组 |
| AFXTupleKeyword | 1,2,3... | 每个控件收集元组第 n 个元素（1-based） |
| AFXTableKeyword / AFXObjectKeyword | 0 | value mode |

## 代码示例
```python
# 消息映射 + 消息处理
class MyClass(BaseClass):
    [ID_1, ID_2, ID_LAST] = range(BaseClass.ID_LAST, BaseClass.ID_LAST+3)

    def __init__(self):
        BaseClass.__init__(self)
        FXMAPFUNC(self, SEL_COMMAND, self.ID_1, MyClass.onCmdPrintMsg)
        FXMAPFUNC(self, SEL_COMMAND, self.ID_2, MyClass.onCmdPrintMsg)
        FXButton(self, 'Button 1', None, self, self.ID_1)
        FXButton(self, 'Button 2', None, self, self.ID_2)

    def onCmdPrintMsg(self, sender, sel, ptr):
        if SELID(sel) == self.ID_1:
            print 'Button 1 was pressed.'
        return 1   # 返回 1 表示已处理，触发 GUI 更新

# 关键字定义（存于 mode，命令参数按创建顺序排列）
self.rKw    = AFXIntKeyword(self.cmd, 'r', True)
self.nameKw = AFXStringKeyword(cmd, 'name', True, 'Part-1')
self.typeKw = AFXSymConstKeyword(cmd, 'type', True, SHADED.getId())
self.imageSizeKw = AFXTupleKeyword(cmd, 'imageSize', False, 1, 2,
                                   AFXTUPLE_TYPE_FLOAT)
self.cmd = AFXGuiCommand(self, 'setValues', 'session.viewports[%s]')
self.doKw = AFXObjectKeyword(self.cmd, 'displayedObject', True, 'p')

# 符号常量 combo box（项的 user data 为符号常量 ID）
combo = AFXComboBox(hwGb, 18, 4, 'Highlight method:',
                    mode.highlightMethodHintKw, 0)
combo.appendItem('Hardware Overlay', HARDWARE_OVERLAY.getId())

# Int 关键字接 combo 且选项非数值语义时禁用表达式求值
self.orderKw = AFXIntKeyword(cmd=cmd, name='order', isRequired=False,
                             defaultValue=1, evalExpression=False)
```
- **说明**：演示消息映射/处理返回值约定、各类型关键字定义、对象关键字配合前置命令（`p = mdb.models[...]`）、符号常量 combo 连接方式。消息处理返回 0 表示未处理、不触发 GUI 更新。

## 常见误区
- **硬编码对象名**：必须写 `session.viewports[%s]` 而非 `'Viewport: 1'`，否则切换当前对象后命令错误。
- **忘记 registerQuery=True**：编辑对象的命令若不注册 query，mode 启动时关键字不会用内核现值初始化。
- **ID_LAST 被控件占用**：`ID_LAST` 只用于派生类自动编号，不能分配给任何控件；派生类应从基类 `ID_LAST` 起编。
- **符号常量接 check button**：`AFXSymConstKeyword` 禁止与 `FXCheckButton` 连用。
- **Int 关键字接非数值选项时不关表达式求值**：文本表达式求值对 `AFXFloatKeyword` 总开启，对 `AFXIntKeyword` 默认开启（`evalExpression=True`）；接 list/combo 且选项非数值时必须 `evalExpression=False`。
- **滥用 kernelAccess**：每次访问都产生 IPC，性能敏感场景改用 `abaqusGui` 代理。
- **隐藏控件仍会发值**：关键字连接的控件若被隐藏，无论 required/optional 都不会随命令发出（这是行为规则，需注意）。

## 要点速记
1. 用 `AFXGuiCommand(mode, method, objectName, True)` 建命令，`objectName` 一律用 `%s` 引用当前对象。
2. 每个参数建一个 AFXKeyword 派生对象，命名约定 `self.xxxKw`。
3. 控件构造时传 `(target=关键字, ID)`：value mode 用 0，radio button 用选项 ID/符号常量 `getId()`。
4. 在 `getFirstDialog` 里调 `setKeywordValuesToDefaults()` 复位关键字。
5. 消息处理函数固定签名 `(self, sender, sel, ptr)`，处理了就 `return 1`。
6. 派生类 ID 从 `BaseClass.ID_LAST` 起编，并定义自己的 `ID_LAST`。
7. GUI 读内核数据：要快用 `abaqusGui` 代理，要调内核方法才用 `kernelAccess`。

## 关联
- **gui-ch16**：kernel/GUI 进程划分与命令执行总览，是本章的前置。
- **gui-ch18**：registerQuery 背后的内核变更通知机制。
- **gui-ch19 / gui-ch20**：AFXGuiCommand 归属的 mode 体系与处理顺序。
- **gui-ch21 / gui-ch22**：form mode / procedure mode 中关键字的实际用法。
- **外部概念**：观察者模式（data target 双向同步）、MVC 中的双向绑定。
