# Chapter gui-04: Building Dialog Boxes / Text widgets

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Single line text field widget · Multi-line text widget

## 核心要点
本章介绍文本输入 widget：单行输入用 `AFXTextField`（FOX `FXTextField` 的增强版），多行输入用 `FXText`；重点是与 keyword 的类型联动、check button 切换、只读/禁编辑状态。

## 关键概念
- **AFXTextField**：单行文本输入框，扩展 `FXTextField`：可选前置标签、toggled（带 check button）版本、read-only 状态、额外数值类型 complex、水平/垂直布局。
- **keyword 类型校验**：文本框通常连接到 keyword；keyword 类型决定允许的输入（如连到 integer keyword 时自动校验整数输入），无需设置任何 option flag。
- **AFXTEXTFIELD_CHECKBUTTON**：提供此 flag 时 widget 自带 check button，取消勾选则文本框禁用。
- **setEditable(False)**：使文本框不可编辑（视觉仍是输入框）。
- **setReadOnlyState**：只读态，外观变成 label，明确告知用户不可改（如 Load module 中后续 step 不可改的载荷值）。
- **FXText**：多行文本输入区。

## 命令与 API
- `AFXTextField(parent, ncols, label, ...)`：`AFXTextField(parent, 8, 'String AFXTextField')`
- complex 输入：需指定相应 bit flag 以显示收集复数输入的额外字段（文档图示给出具体 flag）。
- `AFXTextField.setEditable(False)`：禁编辑。
- `AFXTextField.setReadOnlyState(...)`：只读标签化显示。
- `FXText(parent, target, selector, opts, x, y, w, h)` + `setText(str)`

## 代码示例
```python
# 单行带标签文本框
AFXTextField(parent, 8, 'String AFXTextField')

# 多行文本区：固定宽高 300x100
text = FXText(parent, None, 0, LAYOUT_FIX_WIDTH|LAYOUT_FIX_HEIGHT,
              0, 0, 300, 100)
text.setText('This is an FXText widget')
```
- **说明**：`AFXTextField` 第三个参数即前置标签；`FXText` 用 `LAYOUT_FIX_WIDTH|LAYOUT_FIX_HEIGHT` 固定尺寸，否则由布局管理器决定。

## 参考表
**禁编辑方式选择**：

| 需求 | 方法 | 外观 |
|---|---|---|
| 临时禁编辑（如 check button 未勾选） | `setEditable(False)` | 仍是输入框样式 |
| 永久只读、明确告知用户 | `setReadOnlyState(...)` | 显示为 label |

## 常见误区
- **手动校验输入类型**：不要自己写校验代码——把文本框连到对应类型的 keyword，由 keyword 自动校验。
- **complex 输入忘记设 flag**：复数输入框必须显式指定相应 bit flag，否则不会出现第二个输入字段。
- **混淆 setEditable(False) 与 read-only**：前者可恢复编辑且视觉不变；后者变成 label 外观，语义不同。

## 要点速记
1. 单行输入用 `AFXTextField(parent, ncols, 'Label')`，不要拼 `FXLabel` + `FXTextField`。
2. 把文本框连到 keyword，让 keyword 负责类型校验。
3. 需要开关启用/禁用输入时，用 `AFXTEXTFIELD_CHECKBUTTON` flag 自动生成 check button。
4. 多行输入用 `FXText`，用 `LAYOUT_FIX_WIDTH|LAYOUT_FIX_HEIGHT` 固定大小。
5. 用 `setReadOnlyState` 表达"永远不可改"，用 `setEditable(False)` 表达"暂时不可改"。

## 关联
- **gui-ch03**：Labels and buttons——标签文本三段式与 mnemonic。
- **gui-ch17**：GUI commands——keyword 与 widget 连接（AFXStringKeyword 等）。
- **外部概念**：数据绑定（widget ↔ keyword 双向更新）。
