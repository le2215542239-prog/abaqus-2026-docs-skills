# Chapter gui-14: Building Dialog Boxes / Data dialog boxes

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About data dialog boxes · Constructors · Bailout · Constructor contents · Transitions · Updating your GUI · Action area

## 核心要点
`AFXDataDialog` 派生自 `AFXDialog`，是收集用户数据的对话框：与 mode/form 配合，用 keyword 连接 widget，自动处理 action 按钮、bailout 确认和 GUI 状态联动。需要发命令或对话框属于 module/非持久 toolset 时应使用它。

## 关键概念
- **AFXDataDialog 定位**：与 mode 配合收集数据交给命令处理；module 或非持久 toolset 中的对话框用它，GUI 基础设施才能在切换 module 时正确管理对话框。
- **构造器**：两个原型，差别在遮挡行为；构造体第一句调基类 `AFXDataDialog.__init__(self, form, 'Title', self.OK|self.CANCEL, opts)`。
- **delete vs destroy**：对话框 unpost 时默认 **delete**（GUI 资源与数据结构都删除）；加 `DIALOG_UNPOST_DESTROY` flag 则只 **destroy**（释放 GUI 资源、保留数据结构）——想保留 GUI 状态（如表格列宽）到下次 post 时用。
- **keyword 连接**：keyword 定义为 form 的成员，form 作为构造器参数传给对话框；widget 以 keyword 为 target，双向保持 GUI 与应用状态同步。
- **bailout**：构造器加 `DATADIALOG_BAILOUT`；用户改过值又按 Cancel 时自动弹标准警告框确认。
- **transitions**：`addTransition(keyword, operator, value, tgt, sel, ptr)`——keyword 值满足条件（如 `AFXTransition.EQ`）时向目标发消息，用于 stipple widget 或切换 FXSwitcher 区域。
- **action area 自动处理**：OK/Apply 向 form 发 `(ID_COMMIT, SEL_COMMAND)` + 按钮 ID；Continue 发 `ID_GET_NEXT`；Defaults 发 `ID_SET_DEFAULTS`；Cancel 检查 bailout 后发 `ID_DEACTIVATE`；标题栏 X 执行 Cancel 动作。多个 apply 类按钮可把各自消息路由到 form 的 apply handler，form 用 `getPressedButtonId()` 区分。
- **processUpdates**：简单 transition 表达不了的联动（如依赖两个按钮状态）用此方法；每更新周期都调用，禁止耗时操作。

## 命令与 API
- `AFXDataDialog.__init__(self, form, title, actionFlags, opts)`；opts 如 `DIALOG_ACTIONS_SEPARATOR|DATADIALOG_BAILOUT`、`DIALOG_UNPOST_DESTROY`
- `addTransition(keyword, AFXTransition.EQ, value, tgt, MKUINT(FXWindow.ID_DISABLE, SEL_COMMAND), None)`
- 路由自定义按钮到 apply：`FXMAPFUNC(self, SEL_COMMAND, self.ID_PLOT, AFXDataDialog.onCmdApply)`

## 代码示例
```python
# 对话框构造器：bailout + 分隔线
AFXDataDialog.__init__(self, form, 'Create Part',
    self.OK|self.CANCEL,
    DIALOG_ACTIONS_SEPARATOR|DATADIALOG_BAILOUT)

# transitions：renderStyle 为 Wireframe 时禁用/启用按钮
self.addTransition(form.renderStyleKw, AFXTransition.EQ,
    WIREFRAME.getId(), showDottedBtn,
    MKUINT(FXWindow.ID_DISABLE, SEL_COMMAND), None)
self.addTransition(form.renderStyleKw, AFXTransition.EQ,
    WIREFRAME.getId(), showSilhouetteBtn,
    MKUINT(FXWindow.ID_ENABLE, SEL_COMMAND), None)

# form 中区分多个 apply 按钮
def doCustomChecks(self):
    if self.getPressedButtonId() == self.getCurrentDialog().ID_PLOT:
        ...  # plot 分支
    return True
```
- **说明**：三段分别演示 bailout 开启、transition 声明式联动、以及多 apply 按钮在 form 侧的分派。

## 常见误区
- **想保留对话框状态却用默认 delete**：默认 unpost 即删除全部状态；用 `DIALOG_UNPOST_DESTROY` 只销毁 GUI 资源。
- **在 processUpdates 做耗时操作**（如扫 ODB）：应改到 commit 按钮的消息 handler 里按需执行。
- **module 对话框不用 AFXDataDialog**：切换 module 时基础设施无法正确管理，导致对话框残留或丢失。

## 要点速记
1. 收集数据并发命令的对话框一律派生自 `AFXDataDialog`。
2. 用 keyword（form 成员）连接 widget，保持 GUI 与状态双向同步。
3. 用 `DATADIALOG_BAILOUT` 获得"有改动按 Cancel 时确认"的标准行为。
4. 用 `addTransition` 声明式做 widget enable/disable 联动；复杂联动用 `processUpdates`。
5. 需要跨 post 保留状态时加 `DIALOG_UNPOST_DESTROY`。
6. 多个 apply 按钮路由到 `AFXDataDialog.onCmdApply`，form 里用 `getPressedButtonId()` 区分。

## 关联
- **gui-ch13**：Custom dialog boxes——基类 `AFXDialog` 的构造与 action area。
- **gui-ch17**：AFXKeywords——keyword 定义与连接细节。
- **gui-ch21**：Form modes——form 侧 `doCustomChecks`/`issueCommands`。
- **外部概念**：数据绑定、声明式状态机（transitions）。
