# Chapter scr-15: Using the Abaqus Scripting Interface / Prompting the user for input

> 来源：Abaqus Scripting User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Requesting a single input from the user；Requesting multiple inputs from the user；Requesting a warning reply from the user

## 核心要点
在脚本中弹对话框向用户要输入的三个函数：`getInput`（单值）、`getInputs`（多字段）、`getWarningReply`（警告确认按钮），含返回值类型与取消行为。

## 关键概念
- **`getInput`**：主窗口中央弹单文本框对话框，回车/确认后把值以 **String** 返回脚本；可提供默认值；取消时返回 `None`；**不做任何错误检查**，脚本作者负责校验。
- **`getInputs`**：多字段对话框；`fields` 参数为字符串对的序列（(描述, 默认值)，无默认值给空串）；可选 `label`（对话框顶部标签）与 `dialogTitle`（标题栏）；返回字符串序列；取消时返回一序列 `None`。
- **`getWarningReply`**：警告对话框 + 标准回复按钮；返回被点击按钮的值。
- **宏改造**：Macro Manager 录制的宏（存于本地/家目录 `abaqusMacros.py`）可改为用 `getInput` 接受用户输入。

## 命令与 API
- `from abaqus import getInput` → `getInput(prompt[, default])` → String 或 `None`。
- `from abaqus import getInputs` → `getInputs(fields=..., label=..., dialogTitle=...)` → 字符串序列或全 `None` 序列。
- `from abaqus import getWarningReply, YES, NO` → `getWarningReply(message=..., buttons=(YES,NO))` → `YES`/`NO`。
- 类型转换：`float(getInput(...))`、`eval(getInput(prompt, '100,50'))` 拆成多个数。

## 代码示例
```python
from abaqus import *
from abaqus import getInputs, getWarningReply, YES, NO

def createViewport():
    name = getInput('Enter viewport name:')
    w, h = eval(getInput('Enter viewport width, height (mm):', '100,50'))
    vp = session.Viewport(name=name, width=w, height=h)
    vp.restore()
    vp.makeCurrent()

fields = (('Density',''), ('Youngs modulus', ''))
density, modulus = getInputs(fields, 'Material properties')
if density == None:
    print('User pressed Cancel')

reply = getWarningReply(message='Okay to continue?', buttons=(YES, NO))
if reply == YES:
    print('YES clicked')
```
- **说明**：组合演示单输入（带默认值并 `eval` 拆值）、多输入（取消检测）与警告确认。

## 常见误区
- **忘了转换返回类型**：`getInput` 返回字符串，数值运算前必须 `float()`/`eval()`。
- **不检查取消**：用户点取消返回 `None`（getInputs 为 None 序列），直接用会出错；检查序列首元素即可判取消。
- **指望 getInput 校验输入**：它不做错误检查，非法输入要脚本自己防。

## 要点速记
1. 单值输入用 `getInput(prompt, default)`，记得转类型。
2. 多字段表单用 `getInputs(fields=((标签,默认),...))`，查 `if first == None` 判取消。
3. 危险操作前用 `getWarningReply(message=..., buttons=(YES,NO))` 确认。
4. 录制宏后用 `getInput` 替换硬编码参数，宏立刻变成可交互工具。

## 关联
- **scr-ch07**：脚本执行方式（这些函数需要有 GUI 环境）。
- **scr-ch16**：`showStopButtonInGui` 等 GUI 交互命令。
- **外部概念**：模态对话框、输入校验职责。
