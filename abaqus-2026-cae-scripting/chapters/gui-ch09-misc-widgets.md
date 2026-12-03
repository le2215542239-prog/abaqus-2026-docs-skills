# Chapter gui-09: Building Dialog Boxes / Miscellaneous widgets

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Separators · Notes and warnings · Progress bar · The create method · Widgets and fonts

## 核心要点
本章涵盖分隔符、提示/警告条、进度条三个辅助 widget，以及两个全局性主题：widget 的两阶段创建（构造 + `create()`）与字体控制。

## 关键概念
- **两阶段创建**：构造器只建数据结构；`create()` 才创建窗口使 widget 可见。启动脚本通常构造全部 widget 后调用应用对象的 `create()`，递归遍历整个 widget 树。
- **晚期创建必须手动 create**：在应用 `create()` 之后新建的 widget（含图标）必须自己调 `create()`；自己 post 的对话框须先 `create()` 再 `show()`；由 form/procedure post 的对话框基础设施会自动 `create()`。
- **AFXNote**：对话框中显示 Note 或 Warning（粗体字样），多行消息自动对齐；`AFXNote(parent, text)` 或 `AFXNote(parent, text, NOTE_WARNING)`。
- **AFXProgressBar**：长任务反馈；模式有 percentage、iterator、scanner（`AFXPROGRESSBAR_SCANNER` / `AFXPROGRESSBAR_ITERATOR`）；`setTotal()` + `setProgress(i)` 驱动；`setProgress` 对 scanner 模式无效。
- **字体**：默认字体 Windows 取桌面设置，Linux 为 Helvetica；`getAFXApp().setNormalFont(getAFXFont(FONT_BOLD))` 改后续创建的所有 widget；单个 widget 用 `setFont()`；`getAFXFont()` 取当前字体。

## 命令与 API
- `FXHorizontalSeparator(parent)` / `FXVerticalSeparator(parent)` / `FXMenuSeparator`（菜单项分隔）
- `AFXNote(parent, text[, NOTE_WARNING])`
- `AFXProgressBar(parent, keyword, tgt, opts, x, y, w, h)`；`setTotal(n)`、`setProgress(i)`；opts 含 `AFXPROGRESSBAR_SCANNER`、`AFXPROGRESSBAR_ITERATOR`
- `getAFXApp().getNormalFont()` / `setNormalFont(getAFXFont(FONT_BOLD))`；widget 级 `setFont(getAFXFont(FONT_MONOSPACE))`

## 代码示例
```python
# 进度条对话框：iterator 模式
class ScannerDB(AFXDialog):
    def __init__(self, owner):
        AFXDialog.__init__(self, owner, 'Work in Progress',
            0, 0, DIALOG_ACTIONS_NONE)
        self.scanner = AFXProgressBar(self, None, 0,
            LAYOUT_FIX_WIDTH|LAYOUT_FIX_HEIGHT|
            FRAME_SUNKEN|FRAME_THICK|AFXPROGRESSBAR_ITERATOR,
            0, 0, 200, 22)
    def setTotal(self, total):  self.scanner.setTotal(total)
    def setProgress(self, p):   self.scanner.setProgress(p)

# 调用方（AFXDataDialog 内）：
def onDoSomething(self, sender, sel, ptr):
    self.scannerDB.create()          # 手动 post：先 create
    self.scannerDB.showModal(self)
    getAFXApp().repaint()
    self.scannerDB.setTotal(len(files))
    for i in range(1, len(files)+1):
        self.scannerDB.setProgress(i)
        # ... 处理 files[i-1]
    self.scannerDB.hide()
```
- **说明**：演示手动 post 对话框的 `create()`→`showModal()` 顺序、iterator 进度条的 setTotal/setProgress 用法，以及长循环前 `repaint()` 刷新界面。

## 常见误区
- **新建 widget 忘记 create()**：启动脚本 `create()` 之后创建的 widget/图标不调用 `create()` 不会显示。
- **对 scanner 模式进度条调 setProgress**：无效；scanner 是不确定进度模式。
- **长任务循环不刷新 GUI**：循环前调 `getAFXApp().repaint()`，否则界面冻结无反馈。

## 要点速记
1. 记住两阶段创建：constructor 建数据、`create()` 建窗口；晚期创建的 widget 必须手动 `create()`。
2. 自己 post 对话框的顺序是 `create()` → `show()`/`showModal()`。
3. 用 `AFXNote(parent, text, NOTE_WARNING)` 显示警告提示条。
4. 已知总量用 iterator/percentage 进度条配 `setTotal`+`setProgress`；不确定进度用 scanner 模式。
5. 全局改字体用 `getAFXApp().setNormalFont(...)`，单个 widget 用 `setFont(...)`，改完记得恢复原默认字体。

## 关联
- **gui-ch13**：Custom dialog boxes——`AFXDialog` 构造器与 action 区域 flag。
- **gui-ch27**：Startup script——应用级 `create()` 调用时机。
- **外部概念**：惰性初始化/两阶段构造、模态对话框。
