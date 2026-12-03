# Chapter gui-13: Building Dialog Boxes / Custom dialog boxes

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About custom dialog boxes · Constructors · Sizing and location · Action area · Custom action area button names · Action button handling

## 核心要点
`AFXDialog` 是所有对话框类的基类。当其他对话框类不满足需求时，从它派生并自建处理逻辑。本章讲构造器、尺寸/位置规则、action area 按钮体系与消息处理。

## 关键概念
- **AFXDialog**：扩展 `FXDialog`，是 toolkit 中其他对话框类的基类；派生后构造器第一件事是调基类构造器，再添加 widget。构造器有三个原型，差别在对话框的遮挡（occluding）行为。
- **尺寸与位置**：绝不在构造器指定对话框大小和位置——toolkit 自动确定。默认不可调整大小；含可伸展文本框/列表时用 `DECOR_RESIZE` 允许 resizing。`AFXDialog` 对话框不支持最小化/最大化，相关 flag 被忽略。
- **action area**：对话框底部的按钮区，用构造器 bit flags 自动生成标准按钮；可配置 action area 位置，用 `DIALOG_ACTIONS_SEPARATOR` 在按钮区与内容间加分隔线。
- **appendActionButton**：两种原型——`appendActionButton(buttonId)` 加标准按钮；`appendActionButton(text, tgt, sel)` 加自定义标签按钮（构造器不指定按钮 flag 时使用）。
- **消息处理**：`AFXDialog`/`AFXDataDialog` 自动处理 action 按钮的标准消息；需要额外行为时自己捕获 `(ID_CLICKED_*|SEL_COMMAND)` 消息写 handler。

## 命令与 API
**标准 action 按钮（构造器 flag → 消息 ID → 语义）**：

| 按钮 | 消息 ID | 语义 |
|---|---|---|
| OK | `AFXDialog.ID_CLICKED_OK` | 提交、处理、隐藏 |
| Continue… | `AFXDialog.ID_CLICKED_CONTINUE` | 提交、隐藏、继续收集输入 |
| Apply | `AFXDialog.ID_CLICKED_APPLY` | 同 OK 但不隐藏 |
| Defaults | `AFXDialog.ID_CLICKED_DEFAULTS` | 重置默认值 |
| Yes / No | `AFXDialog.ID_CLICKED_YES` / `ID_CLICKED_NO` | 肯定/否定回答 |
| Cancel | `AFXDialog.ID_CLICKED_CANCEL` | 不提交只隐藏；`AFXDataDialog` 有改动时可弹 bailout |
| Dismiss | `AFXDialog.ID_CLICKED_DISMISS` | 只隐藏 |

## 代码示例
```python
class MyDB(AFXDialog):
    def __init__(self):
        # 先调基类构造器
        AFXDialog.__init__(self, 'My Dialog', self.DISMISS)
        # 然后添加 widget ...

class ActionAreaDB(AFXDialog):
    def __init__(self):
        AFXDialog.__init__(self, 'Action Area Example 2',
            0, DIALOG_ACTIONS_SEPARATOR)
        FXLabel(self, 'Custom action area example dialog.')
        # 自定义标签，但复用 APPLY 的消息 ID
        self.appendActionButton('Highlight', self, self.ID_CLICKED_APPLY)
        self.appendActionButton(self.CANCEL)
```
- **说明**：前者是派生对话框的最小骨架（基类构造器先行）；后者演示自定义按钮名——不在构造器传按钮 flag，改用 `appendActionButton`。

## 常见误区
- **在构造器指定对话框尺寸/位置**：toolkit 负责摆放和定尺寸，硬编码会破坏布局。
- **企图最小化/最大化 AFXDialog**：不支持，flag 被忽略。
- **标准按钮语义够用还自造 flag**：Table 1 的八个按钮覆盖全部语义；只需改标签时用 `appendActionButton(text, tgt, sel)`。
- **忘记基类构造器先行**：构造体第一句必须是 `AFXDialog.__init__(...)`。

## 要点速记
1. 其他对话框类都不合适时才从 `AFXDialog` 派生。
2. 构造器第一件事调基类构造器，再加 widget。
3. 用按钮 flag（如 `self.DISMISS`、`self.OK|self.CANCEL`）自动生成 action area。
4. 要改按钮标签用 `appendActionButton('Label', tgt, sel)`，别造新语义。
5. 默认行为之外的按钮动作，捕获 `ID_CLICKED_*|SEL_COMMAND` 自写 handler。
6. 含可伸展内容时加 `DECOR_RESIZE`，但永不指定对话框尺寸位置。

## 关联
- **gui-ch11**：Dialog boxes——show/hide、modal 行为。
- **gui-ch14**：Data dialog boxes——`AFXDataDialog` 在此基础上加数据提交。
- **gui-ch17**：Targets and messages——消息捕获机制。
- **外部概念**：模板方法模式（基类自动处理 + 子类扩展点）。
