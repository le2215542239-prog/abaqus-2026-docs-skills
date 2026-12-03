# Chapter gui-12: Building Dialog Boxes / Message dialog boxes

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Error dialog boxes · Warning dialog boxes · Information dialog boxes · Specialized message dialog boxes

## 核心要点
本章讲三种即用型消息对话框——error（应用无法自行解决的失败）、warning（需要用户协助决断）、information（解释性提示），以及两个 warning 变体和自定义扩展路径。

## 关键概念
- **showAFXErrorDialog(owner, msg)**：应用无法解决的失败时弹出。
- **showAFXInformationDialog(owner, msg)**：提供解释性信息。
- **showAFXWarningDialog(owner, msg, buttons, tgt, sel)**：需要用户选择时弹出；要获知用户按了哪个按钮，必须传 target+selector 并在 form 中建消息映射，handler 里用 `getPressedButtonId()` 查询，与 `AFXDialog.ID_CLICKED_YES` / `AFXDialog.ID_CLICKED_NO` 比较。
- **showAFXDismissableWarningDialog**：带"不再提示"check button 的 warning；用 `getCheckButtonState()` 读状态。
- **showAFXItemsWarningDialog**：带滚动条目列表的 warning，长列表不会让对话框过高。
- **特殊需求**：标准消息对话框不够用时，从 `AFXDialog` 派生新对话框（见 gui-ch13）。

## 命令与 API
- `getAFXApp().getAFXMainWindow()`：取主窗口作 owner。
- `showAFXErrorDialog(mainWindow, 'An invalid value was supplied.')`
- `showAFXWarningDialog(dialog, 'Save changes?', AFXDialog.YES|AFXDialog.NO, self, self.ID_WARNING)`
- ID 定义惯用法：`[ID_WARNING,] = range(AFXForm.ID_LAST, AFXForm.ID_LAST+1)`
- `FXMAPFUNC(self, SEL_COMMAND, self.ID_WARNING, MyForm.onCmdWarning)`

## 代码示例
```python
class MyForm(AFXForm):
    [ID_WARNING,] = range(AFXForm.ID_LAST, AFXForm.ID_LAST+1)

    def __init__(self, owner):
        AFXForm.__init__(self, owner)
        FXMAPFUNC(self, SEL_COMMAND, self.ID_WARNING,
                  MyForm.onCmdWarning)

    def doCustomChecks(self):
        if <someCondition>:
            showAFXWarningDialog(self.getCurrentDialog(),
                'Save changes made in the dialog?',
                AFXDialog.YES|AFXDialog.NO, self, self.ID_WARNING)
            return False
        return True

    def onCmdWarning(self, sender, sel, ptr):
        if sender.getPressedButtonId() == AFXDialog.ID_CLICKED_YES:
            self.issueCommands()
        elif sender.getPressedButtonId() == AFXDialog.ID_CLICKED_NO:
            self.deactivate()
```
- **说明**：warning 对话框的完整回路——form 里定义消息 ID、映射、弹窗，再在 handler 中按所按按钮决定发命令或停用 mode。

## 常见误区
- **弹 warning 不传 target/selector**：那样无法获知用户按了哪个按钮，对话框形同摆设。
- **长列表直接塞进消息文本**：条目多时用 `showAFXItemsWarningDialog` 的滚动列表，避免对话框超高。
- **重复打扰用户**：重复性警告用 `showAFXDismissableWarningDialog` 并尊重 `getCheckButtonState()`。

## 要点速记
1. 失败用 `showAFXErrorDialog`，提示用 `showAFXInformationDialog`，需决断用 `showAFXWarningDialog`。
2. warning 要带按钮回执：传 target/selector + FXMAPFUNC + `getPressedButtonId()`。
3. owner 用 `getAFXApp().getAFXMainWindow()` 或 `self.getCurrentDialog()`。
4. 标准消息对话框不够用时从 `AFXDialog` 派生自定义对话框。

## 关联
- **gui-ch13**：Custom dialog boxes——AFXDialog 派生。
- **gui-ch14**：Data dialog boxes——form 与数据对话框。
- **gui-ch21**：Form modes——`doCustomChecks`、`issueCommands`、`deactivate` 的上下文。
- **外部概念**：消息对话框模式（confirmation/notification）。
