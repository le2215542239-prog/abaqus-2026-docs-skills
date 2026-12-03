# Chapter gui-08: Building Dialog Boxes / Table widget

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Table widget layout · Table constructor · Rows and columns · Spanning · Justification · Editing · Types · List type · Boolean type · Icon type · Color type · Popup menu · Colors · Sorting

## 核心要点
`AFXTable` 是功能最强的 widget：支持 leading 行列作表头、七种单元格类型、可编辑性控制、跨行跨列、对齐、颜色、内置右键菜单和表头点击排序。本章汇总其构造参数与全部配置方法。

## 关键概念
- **构造原型**：`AFXTable(parent, nvisRows, nvisCols, numRows, numCols, tgt, sel, opts)`；行列总数包含 leading 行列；动态表格先建 1 行 1 列（加表头）再由用户增删。
- **无边框**：table 不自画边框，须用 `FXVerticalFrame(gb, FRAME_SUNKEN|FRAME_THICK, 0,0,0,0, 0,0,0,0)`（padding 清零）包裹。
- **leading 行/列**：粗体按钮样式的表头，须构造后用 `setLeadingRows(n)`/`setLeadingColumns(n)` 设置；`setLeadingRowLabels('X\tY')` 用 `\t` 一次设多个标签，不设则自动编号。
- **target/selector**：一般连 `AFXTableKeyword`（selector 0）；有 kernel 不需要的列时把 dialog 设为 target 自行处理；`AFXColumnItems` 可自动管理某列选择。
- **编辑**：默认全部不可编辑；`AFXTABLE_EDITABLE` 全开；`setColumnEditable(col, True|False)`、`setItemEditable(row, col, True|False)` 细调。
- **排序**：`setColumnSortable(col, True)` 只给表头画排序箭头，实际排序代码必须自己写（捕获 `SEL_CLICKED`，用 `getColumnAtX/getRowAtY` 定位表头点击，按 `getColumnSortOrder` == `AFXTable.SORT_ASCENDING` 决定方向）。

## 命令与 API
**单元格类型**（`setColumnType(col, type)` / `setItemType`）：默认全部 TEXT。

| 类型 | 行为 |
|---|---|
| `TEXT` | 文本，文本框编辑 |
| `INT` / `FLOAT` | 文本显示，文本框编辑（不限制录入，支持表达式求值） |
| `BOOL` | 图标，点击切换 true/false 图标；`setDefaultBoolIcons(t, f)` 自定义 |
| `ICON` | 图标，不可编辑；`setItemIcon(r, c, icon)` |
| `COLOR` | 颜色按钮（flyout），flags：`COLOR_INCLUDE_COLOR_ONLY` / `COLOR_INCLUDE_AS_IS` / `COLOR_INCLUDE_DEFAULT` / `COLOR_INCLUDE_ALL` |
| `LIST` | 组合框编辑；`listId = table.addList('Small\tMedium\tLarge')`，`setColumnListId(col, listId)`，`appendListItem(listId, text, icon)` 可加图标项 |

**对齐**：`setColumnJustify(col, AFXTable.LEFT|CENTER|RIGHT|TOP|MIDDLE|BOTTOM)`；col 传 -1 作用于所有列。默认左对齐。
**尺寸**：行高默认随字体，列宽默认 100 像素；`setColumnWidth(col, w)`。
**网格线**：默认不画；`showHorizontalGrid(True)` / `showVerticalGrid(True)`。
**跨格**：`setItemSpan(row, col, nrows, ncols)`（仅表头行列）。
**颜色**：`setItemTextColor` / `setSelTextColor` / `setItemBackColor` / `setSelBackColor`；可用颜色名或 `FXRGB(r,g,b)`；不想要选中变色就把选中色设成普通色。

**右键菜单**：`setPopupOptions(flags)`，flags 组合：

| flag | 效果 |
|---|---|
| `POPUP_CUT/COPY/PASTE`（合称 `POPUP_EDIT`） | 剪贴 |
| `POPUP_INSERT_ROW/INSERT_COLUMN/DELETE_ROW/DELETE_COLUMN/CLEAR_CONTENTS`（合称 `POPUP_MODIFY`） | 增删行列 |
| `POPUP_READ_FROM_FILE` / `POPUP_WRITE_TO_FILE` | 文件读写（读文件需配 `POPUP_INSERT_ROW` 以自动扩行） |
| `POPUP_ALL` | 全部 |

自定义菜单项：`table.appendClientPopupItem('My Button', None, self, self.ID_MY_BUTTON)` + `FXMAPFUNC(self, SEL_COMMAND, ...)`。

## 代码示例
```python
vf = FXVerticalFrame(gb, FRAME_SUNKEN|FRAME_THICK, 0,0,0,0, 0,0,0,0)
table = AFXTable(vf, 4, 2, 4, 2, None, 0, AFXTABLE_NORMAL|AFXTABLE_EDITABLE)
table.setLeadingRows(1)
table.setLeadingRowLabels('State\tLayer')
table.showHorizontalGrid(True); table.showVerticalGrid(True)
table.setColumnType(0, table.BOOL)
table.setColumnWidth(0, 50)
table.setColumnJustify(-1, AFXTable.CENTER)   # -1 = 所有列

# LIST 列
listId = table.addList('Small\tMedium\tLarge')
table.setColumnType(1, AFXTable.LIST)
table.setColumnListId(1, listId)
```
- **说明**：演示可编辑表格的完整初始化套路：框架包裹、表头、网格线、列类型、列宽、对齐，以及 LIST 列的两步配置。

## 常见误区
- **以为 INT/FLOAT 列会限制输入**：不限制录入（为支持表达式求值）；用 `getItemIntValue/getItemFloatValue` 读取前必须确认项类型正确，否则返回错误值；推荐用 `AFXTableKeyword` 并设好列类型让其自动求值（`AFXTABLE_TYPE_STRING` 取文本、`AFXTABLE_TYPE_INT` 取列表索引）。
- **期待 `setColumnSortable` 自动排序**：它只画表头箭头，排序逻辑全靠自己实现。
- **忘记包框架或没清零 padding**：表格外没有凹陷边框或边框留白。
- **用通用右键菜单做法**：table 有自己的 `setPopupOptions` 机制，不要用 ch03 的 FXMenuPane popup 方案。

## 要点速记
1. 构造器行列数是含表头的总数；动态表先建 1×1 再加表头。
2. 总是把 table 包进 padding 清零的 `FRAME_SUNKEN|FRAME_THICK` 框架。
3. 用 `setColumnType` 配 BOOL/ICON/COLOR/LIST 丰富单元格；LIST 列要 `addList` + `setColumnListId`。
4. 用 `setColumnJustify(-1, ...)` 一次设置全表对齐。
5. 用 `setPopupOptions(POPUP_...)` 开右键菜单，`appendClientPopupItem` 加自定义项。
6. 排序只设 `setColumnSortable`，再捕获 `SEL_CLICKED` 自己排。

## 关联
- **gui-ch05**：Lists——LIST 列内嵌的 combo box 行为。
- **gui-ch17**：GUI commands——`AFXTableKeyword` 与 `AFXColumnItems`。
- **外部概念**：表格模型（model/view）、表达式求值。
