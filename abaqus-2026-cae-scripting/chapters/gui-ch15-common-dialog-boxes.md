# Chapter gui-15: Building Dialog Boxes / Common dialog boxes

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：File/Directory selector · Print dialog box · Color selector dialog box

## 核心要点
本章介绍三个标准通用对话框：文件/目录选择器、Print 对话框、颜色选择器——都是现成组件，重点是它们与 keyword/form 的连接方式。

## 关键概念
- **AFXFileSelectorDialog**：收集文件或目录名。两个构造原型：第一个参数为 `form` 时对话框关联发命令的 form（如 Open 菜单）；为 `parent` 时只收集输入供另一对话框使用（不发命令）。
- **keyword 参数**：`fileNameKw` 必须用 `AFXStringKeyword` 创建，`readOnlyKw` 必须用 `AFXBoolKeyword` 创建；用户点 OK 后对话框自动更新这两个 keyword。
- **目录记忆**：post 时按 `fileNameKw` 的路径设置当前目录，下次 post 记住上次访问目录。
- **patterns**：文件类型过滤串，`\n` 分隔；`patternIndexTgt` 的 target 值决定初始显示哪个 pattern；`setReadOnlyPatterns('*.odb')` 限定只读 pattern。
- **AFXColorSelector**：预定义调色板选色；由 `AFXColorButton` 自动 post，无需直接调用。
- **Print 对话框**：通过 `FileToolsetGui().getPrintForm()` 取 print form，按钮连 `AFXMode.ID_ACTIVATE` 即可 post；**必须构造并注册 file toolset，且 plug-in 中无法访问 print form——仅自定义应用可用**。

## 命令与 API
- `AFXFileSelectorDialog(form|parent, title, fileNameKw, readOnlyKw, opts, patterns, patternIndexTgt)`
- opts flags：`AFXSELECTFILE_EXISTING`（选已存在文件）、`AFXSELECTFILE_DIRECTORY`（选目录）等
- `db.setReadOnlyPatterns('*.odb')`
- `FileToolsetGui`（from `sessionGui`）：`getPrintForm()`；`registerToolset(fileToolset, GUI_IN_MENUBAR|GUI_IN_TOOLBAR)`

## 代码示例
```python
# 从 form post 文件选择框（发命令场景）
def getFirstDialog(self):
    patterns = 'Output Database (*.odb)\nAll Files (*.*)'
    db = AFXFileSelectorDialog(self, 'Open ODB',
        self.nameKw, self.readOnlyKw, AFXSELECTFILE_EXISTING,
        patterns, self.patternIndexTgt)
    db.setReadOnlyPatterns('*.odb')
    self.setModal(True)
    return db

# 从另一对话框 post 目录选择框（不发命令）
def onCmdDirectory(self, sender, sel, ptr):
    if not self.dirDb:
        self.dirDb = AFXFileSelectorDialog(self,
            'Select a Directory', self.form.dirNameKw,
            None, AFXSELECTFILE_DIRECTORY)
        self.dirDb.create()
    self.dirDb.showModal()
    return 1

# 在主窗口挂接 Print 对话框
from sessionGui import FileToolsetGui
fileToolset = FileToolsetGui()
self.printForm = fileToolset.getPrintForm()
self.registerToolset(fileToolset, GUI_IN_MENUBAR|GUI_IN_TOOLBAR)
# 对话框中：
printForm = getAFXApp().getAFXMainWindow().printForm
FXButton(parent, 'Print...', None, printForm, AFXMode.ID_ACTIVATE)
```
- **说明**：前两段对比 file selector 的两种构造（form 关联 vs. 纯收集）；第三段演示 print form 的获取与按钮激活。

## 常见误区
- **plug-in 里用 print form**：做不到——只能在自定义应用中构造注册 file toolset 后访问。
- **keyword 类型不对**：`fileNameKw` 必须 `AFXStringKeyword`、`readOnlyKw` 必须 `AFXBoolKeyword`，否则自动更新失效。
- **手动 post 颜色选择器**：颜色选择由 `AFXColorButton` 负责，别自己 new `AFXColorSelector`。

## 要点速记
1. 选文件/目录用 `AFXFileSelectorDialog`，发命令场景传 form、纯收集传 parent。
2. 用 `AFXSELECTFILE_EXISTING`/`AFXSELECTFILE_DIRECTORY` 限定选择类型，patterns 用 `\n` 分隔。
3. 模态文件框配 `self.setModal(True)`；自管对话框记得 `create()` + `showModal()`。
4. 打印功能复用 `FileToolsetGui().getPrintForm()` + `AFXMode.ID_ACTIVATE`。
5. 颜色选择交给 `AFXColorButton`，它会自动 post `AFXColorSelector`。

## 关联
- **gui-ch03**：Color buttons——`AFXColorButton` 与 hex 颜色值。
- **gui-ch14**：Data dialog boxes——form/keyword 机制。
- **gui-ch21**：Form modes——`getFirstDialog` 的完整上下文。
- **外部概念**：通用对话框（common dialogs）复用模式。
