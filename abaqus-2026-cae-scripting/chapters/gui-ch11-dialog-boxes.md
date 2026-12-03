# Chapter gui-11: Building Dialog Boxes / Dialog boxes

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About dialog boxes · Modal versus modeless · Showing and hiding dialog boxes

## 核心要点
本章是对话框总览：四类对话框的定位、modal/modeless 行为如何获得、show/hide 的重写约定，以及 `processUpdates` 动态更新 GUI 的机制。

## 关键概念
- **四类对话框**：
  - **Message dialog boxes**：弹出 error/warning/information 消息。
  - **Custom dialog boxes**：任意自定义界面，但行为基础设施要自己提供。
  - **Data dialog boxes**：为 form 收集用户输入、form 自动发命令（见 Form modes）。
  - **Common dialog boxes**：标准功能对话框，如 File Selection。
- **modal 不是对话框属性**：对话框本身不定义 modal/modeless——行为取决于 post 方式。form post 时用 `form.setModal(True|False)`（同一 form 内可多次调用以切换不同对话框的模态）；自己 post 时用 `showModal()` 代替 `show()`。
- **show/hide 重写**：通常 mode 基础设施自动调用，无需手动；重写可加入特殊处理（如在 show 中 register query、hide 中 unregister），**必须调用基类版本**否则行为异常。
- **processUpdates**：每个 GUI 更新周期都会调用，用于简单 transition 表达不了的行为（如根据两个按钮状态 stipple 第三个）；只能做 enable/disable、show/hide 这类轻量操作。

## 命令与 API
- `form.setModal(True|False)`：控制 form post 的下一个对话框的模态。
- `dialog.showModal(owner)` vs `dialog.show()`：自 post 对话框的模态/非模态。
- `AFXDataDialog.show(self)` / `AFXDataDialog.hide(self)`：重写时必须调的基类版本。
- `processUpdates(self)`：GUI 更新周期钩子。

## 代码示例
```python
def show(self):
    # 特殊处理，如注册 query
    ...
    AFXDataDialog.show(self)   # 必须调基类

def hide(self):
    ...
    AFXDataDialog.hide(self)

def processUpdates(self):
    if self.form.kw1.getValue() == 1 and \
       self.form.kw2.getValue() == 2:
        self.btn1.disable()
    else:
        self.btn1.enable()
```
- **说明**：`show`/`hide` 重写模板强调基类调用；`processUpdates` 演示按 keyword 值联动按钮可用性。

## 常见误区
- **在 processUpdates 里做耗时操作**：如扫描 ODB——会拖慢每个更新周期。耗时任务应绑定到具体用户动作（如给 commit 按钮发消息触发自写 handler，只在提交时扫描）。
- **重写 show/hide 不调基类**：对话框行为会异常。
- **把 modal 当作对话框类的属性**：模态由 post 方式决定，同一对话框可被 modal 或 modeless 地 post。

## 要点速记
1. 按用途选对话框类别：消息用 message dialog，收集数据用 data dialog，标准功能用 common dialog，完全自由才用 custom dialog。
2. 用 `form.setModal(True)` 控制 form 对话框模态；自 post 用 `showModal()`。
3. 重写 `show`/`hide` 时先写特殊处理、最后调基类版本。
4. 用 `processUpdates` 做轻量的 widget 状态联动，别放耗时逻辑。

## 关联
- **gui-ch12/13/14/15**：四类对话框各自的细节。
- **gui-ch21**：Form modes——data dialog 与 form 的协作。
- **gui-ch17**：Targets and messages——自写消息处理器。
- **外部概念**：模态 vs 非模态对话框、观察者模式（query 注册）。
