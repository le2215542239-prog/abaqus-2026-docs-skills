# Chapter gui-10: Building Dialog Boxes / Layout managers

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About layout managers · Padding and spacing · Horizontal and vertical frames · Vertical alignment for composite children · General-purpose layout managers · Row and column layout manager · Resizable regions · Rotating regions · Tab books · Layout hints · Layout examples · Tips for specifying layout hints

## 核心要点
布局管理器负责在对话框内排列 widget。本章盘点全部布局管理器、layout hints 规则与 padding/spacing 机制，以及官方推荐的布局实践。

## 关键概念
- **FXHorizontalFrame / FXVerticalFrame**：子 widget 水平成行 / 垂直成列，最常用。
- **FXPacker / AFXDialog / FXGroupBox**：三个通用布局管理器，能力相近，接受子 widget 的 layout hints。`AFXDialog` 本身可当顶层布局，不必再放布局管理器作第一个孩子；`FXGroupBox` 额外提供带标题边框（CAE 用 `FRAME_GROOVE` 画细边框）。
- **AFXVerticalAligner**：垂直对齐"组合型"子 widget（如带标签的 `AFXTextField`），对齐每个孩子的第一个子件，使标签列整齐。
- **FXMatrix**：行列网格；`MATRIX_BY_ROWS`（默认，定行数）或 `MATRIX_BY_COLUMNS`（定列数）。
- **FXSplitter**：垂直/水平分割区域，用户可拖拽调整大小（`SPLITTER_VERTICAL`）。
- **FXSwitcher**：子件叠放、一次显示一个；用 `setCurrent(index)`（0 起）或发消息 `FXSwitcher.ID_OPEN_FIRST + n` 切换。
- **FXTabBook**：奇数孩子必须是 `FXTabItem`、偶数孩子是布局管理器（页面）；页面框架常用 `FRAME_RAISED|FRAME_THICK`；可嵌套 tab book（`TABBOOK_LEFTTABS` / `TAB_LEFT` 做左侧标签）。
- **layout hints**：`FXPacker`/`FXTopWindow`/`FXGroupBox` 的孩子可用；每个孩子只能指定一个 `LAYOUT_SIDE_*`；top/bottom hint 压缩剩余高度，left/right 压缩剩余宽度；`FXPacker` 等必须把 `LAYOUT_LEFT/RIGHT` 与 `LAYOUT_SIDE_TOP/BOTTOM` 联用；无意义的 hint 被忽略（如 `FXHorizontalFrame` 忽略 `LAYOUT_TOP/BOTTOM`）。
- **固定尺寸**：构造器的 width/height 参数默认 0（自动确定）；要生效必须传 `LAYOUT_FIX_WIDTH`/`LAYOUT_FIX_HEIGHT`，否则数值被忽略。

## 命令与 API
- `FXMatrix(parent, n)`：n 为行数（BY_ROWS）或列数（BY_COLUMNS）
- `FXSwitcher.setCurrent(index)`；消息 ID：`FXSwitcher.ID_OPEN_FIRST + i`
- `FXTabItem(tabBook, 'Label')` 与页面 frame 交替创建
- padding：构造器尾部 `pl, pr, pt, pb`；spacing：尾部 `hs, vs`，一般接受默认
- 组合 widget（`AFXTextField`、`AFXComboBox`、`AFXSpinner`）有两套 padding：内部文本框的经构造器设置，整 widget 的用 `setPadLeft` 等方法设置

## 代码示例
```python
# Tab book：TabItem 与页面 frame 交替
tabBook1 = FXTabBook(self, None, 0, LAYOUT_FILL_X)
FXTabItem(tabBook1, 'Tab Item 1')
tab1Frame = FXHorizontalFrame(tabBook1, FRAME_RAISED|FRAME_SUNKEN)
FXLabel(tab1Frame, 'This is the region controlled by Tab Item 1.')
FXTabItem(tabBook1, 'Tab Item 2')
tab2Frame = FXHorizontalFrame(tabBook1, FRAME_RAISED|FRAME_SUNKEN)

# Switcher：单选按钮切换叠放区域
sw = FXSwitcher(parent)
FXRadioButton(hf, 'Option 1', sw, FXSwitcher.ID_OPEN_FIRST)
FXRadioButton(hf, 'Option 2', sw, FXSwitcher.ID_OPEN_FIRST+1)
hf1 = FXHorizontalFrame(sw); FXButton(hf1, 'Button 1')
hf2 = FXHorizontalFrame(sw); FXButton(hf2, 'Button 3')

# 标签列对齐
va = AFXVerticalAligner(parent)
AFXTextField(va, 16, 'Name:')
AFXTextField(va, 16, 'Phone Number:')
```
- **说明**：三段分别演示 tab 页结构约定、switcher 的消息 ID 递增规则、以及组合 widget 的垂直对齐。

## 常见误区
- **过度指定 hints**：多数情况默认值就是所需；优先用简单的水平/垂直 frame 思维。
- **嵌套布局 padding 累积**：嵌套布局管理器里把 padding 清零，避免间距越套越大。
- **设了宽高却没加 FIX flag**：`LAYOUT_FIX_WIDTH|LAYOUT_FIX_HEIGHT` 缺失时宽高值被忽略。
- **tab book 孩子顺序错**：必须 TabItem、页面 frame 交替，否则显示错乱。

## 要点速记
1. 优先用 `FXHorizontalFrame`/`FXVerticalFrame` 按简单行列思维布局。
2. 需要 hints 时用 `FXPacker`/`AFXDialog`/`FXGroupBox`，且一个孩子只给一个 `LAYOUT_SIDE_*`。
3. 带标签的输入控件列用 `AFXVerticalAligner` 对齐。
4. 固定宽高必须配 `LAYOUT_FIX_WIDTH|LAYOUT_FIX_HEIGHT`。
5. 嵌套布局时清零 padding，spacing 接受默认。
6. 可拖分区用 `FXSplitter`，叠放切换用 `FXSwitcher`，分页用 `FXTabBook`。

## 关联
- **gui-ch11**：Dialog boxes——`AFXDialog` 自身即通用布局管理器。
- **gui-ch13**：Custom dialog boxes——对话框内容区的布局实践。
- **外部概念**：布局管理器模式（类似 Qt layout / Java LayoutManager）、layout hint 约束求解。
