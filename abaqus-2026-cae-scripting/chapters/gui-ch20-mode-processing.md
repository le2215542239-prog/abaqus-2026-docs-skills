# Chapter gui-20: Issuing Commands / Mode processing

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：The mode processing sequence；Activating a mode；Step and dialog box processing；Command processing；Work in progress；Command error handling

## 核心要点
本章讲 mode 的完整处理流水线及可重写的钩子：`activate` → 逐步骤/对话框校验（`verifyCurrentKeywordValues` → `doCustomChecks`）→ 提交时 `verifyKeywordValues` → `doCustomChecks` → `issueCommands`（`getCommandString`）→ `deactivate`；另有 `cancel`/`checkCancel`/`okToCancel`、`handleException`、`milestone` 进度反馈。

## 关键概念
- **ID_ACTIVATE 消息**：以 `SEL_COMMAND` 类型 + `ID_ACTIVATE` 发给 mode 即调用其 `activate` 方法。
- **verifyCurrentKeywordValues**：每步/对话框提交后逐个关键字调 `verify`，出错弹错误框并返回 False 终止后续处理。
- **doCustomChecks**：基类空实现；重写做范围检查/值间依赖检查；在步骤、对话框与命令处理阶段都会被调用；返回 False 终止处理。
- **verifyKeywordValues**：mode 全部命令的所有关键字的统一校验。
- **issueCommands**：拼命令串、发往内核、处理异常、必要时 deactivate；默认以 `writeToReplay=True, writeToJournal=False` 被基础设施调用。
- **getCommandString**：返回命令字符串；required 关键字总是发送，optional 关键字仅值变化时发送；命令按 mode 中创建顺序发出；可重写以生成非标准命令串。
- **handleException**：内核命令抛异常时被调，默认弹出含异常信息的错误对话框；可重写。
- **milestone**：内核侧 work-in-progress 命令，长命令（>约 1 秒）时给 GUI 提供进度反馈。

## 命令与 API
| 方法 | 作用 / 要点 |
| --- | --- |
| `activate(self)` | 前置处理（如检查视口是否显示 part）；无错误时必须调基类版本 |
| `deactivate(self)` | 清理；重写必须调基类（如 `AFXForm.deactivate(self)`）；OK 提交后或 cancel 时调用；Apply/循环 mode 则返回等待输入 |
| `cancel(...)` | 编程方式取消 mode（取默认参数）；会触发 deactivate 清理 |
| `checkCancel(self)` | procedure mode 用；返回 `AFXProcedure.BAILOUT_OK`（不询问）或 `AFXProcedure.BAILOUT_NOTOK`（取消前询问确认） |
| `okToCancel(self)` | 返回 False 可阻止上下文变化（打开新数据库、切换模型）时 form 被自动取消 |
| `doCustomChecks(self)` | 自定义校验；配合 `dialog.onKeywordError(kw)` 选中出错控件内容并置焦点 |
| `issueCommands(self, writeToReplay, writeToJournal)` | 重写时两个参数都必须显式给出，且必须调基类方法 |
| `sendCommand(cmd)` | 不走 form 基础设施、直接向内核发命令串 |
| `handleException(self, exception)` | `exception[0]` 为类型，`exception[1]` 为值 |
| `milestone(message, topic, current, total)` | 内核代码中报告进度 |

## 代码示例
```python
def doCustomChecks(self):
    if self.lengthKw.getValue() >= 1000:
        showAFXErrorDialog(self.getCurrentDialog(),
            'Length must be less than 1000.')
        self.getCurrentDialog().onKeywordError(self.lengthKw)
        return False
    return True

# 命令前向用户确认：拦截 doCustomChecks，YES 后手动续发命令
class MyForm(AFXForm):
    ID_OVERWRITE = AFXForm.ID_LAST
    def __init__(self, owner):
        AFXForm.__init__(self, owner)
        FXMAPFUNC(self, SEL_COMMAND,
            self.ID_OVERWRITE, MyForm.onCmdOverwrite)
        # ...
    def doCustomChecks(self):
        import os
        if os.path.exists(self.fileNameKw.getValue()):
            showAFXWarningDialog(self.getCurrentDialog(),
                'File already exists.\n\nOK to overwrite?',
                AFXDialog.YES|AFXDialog.NO, self, self.ID_OVERWRITE)
            return False
        return True
    def onCmdOverwrite(self, sender, sel, ptr):
        if sender.getPressedButtonId() == AFXDialog.ID_CLICKED_YES:
            self.issueCommands(writeToReplay=True, writeToJournal=True)
        return 1

# 内核侧进度反馈
for i in range(numObjects+1):
    milestone('Computing total volume', 'parts', i, numObjects)
    # ... compute volume here ...
```
- **说明**：三段示例分别演示自定义校验并定位出错控件、在 doCustomChecks 中中断流程弹警告框、用户确认后手动调 issueCommands 续发命令、以及内核长命令用 milestone 报告进度。

## 常见误区
- **重写 activate/deactivate 不调基类**：基类方法承担 mode 正常运作的必要处理，漏调会导致 mode 行为异常。
- **重写 issueCommands 少给参数**：重写时必须同时显式指定 `writeToReplay` 与 `writeToJournal`，且必须调用基类实现。
- **重写方法改签名**：重写 mode 方法必须使用与基类完全一致的原型（含默认参数值），原型查《Abaqus GUI Toolkit Reference Guide》。
- **中断流程后忘记续发**：在 doCustomChecks 返回 False 中断处理后，若用户确认继续，必须自己调用 `issueCommands` 完成命令处理。
- **form mode 误写 checkCancel**：确认取消对话框——form mode 用对话框构造的 bailout 标志，`checkCancel` 是给 procedure mode 写的。

## 要点速记
1. 用 `activate` 做进入 mode 前的环境检查，出错弹 `showAFXErrorDialog` 且不调基类。
2. 用 `doCustomChecks` 做范围/依赖校验，配合 `onKeywordError(kw)` 聚焦出错控件。
3. 用 `getCommandString` 重写非标准命令串；命令按 mode 中创建顺序发出。
4. 用 `issueCommands(writeToReplay=..., writeToJournal=...)` 控制 replay/journal 写入，重写必须调基类。
5. 用 `checkCancel` 控制 procedure 取消确认；用 `okToCancel` 返回 False 保住 form 不被上下文变化取消。
6. 用 `handleException` 自定义内核异常处理。
7. 内核长命令用 `milestone` 给 GUI 报进度。

## 关联
- **gui-ch19**：form/procedure mode 的选择。
- **gui-ch21 / gui-ch22**：AFXForm、AFXProcedure 的具体实现。
- **gui-ch14**：数据对话框的 bailout 标志。
- **外部概念**：模板方法模式（处理流水线中的钩子方法重写）。
