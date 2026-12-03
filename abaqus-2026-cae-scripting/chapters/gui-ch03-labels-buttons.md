# Chapter gui-03: Building Dialog Boxes / Labels and buttons

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About labels and buttons · Labels · Push buttons · Check buttons · Radio buttons · Menu buttons · Popup menus · Toolbar and toolbox buttons · Flyout buttons · Color buttons

## 核心要点
本章介绍最常用的标签与按钮类 widget：label、push/check/radio 按钮、菜单体系（menu title/pane/command/cascade）、popup 菜单、toolbar/toolbox 按钮、flyout 按钮和颜色按钮的构造与用法。

## 关键概念
- **标签文本三段式**：label/button 构造器的文本参数可由 `\t` 分隔为三部分（标签文本、图标相关、tooltip）。
- **快捷键 mnemonic**：文本中某字符前加 `&`，如 `'&Calculate'`，用户按 Alt+C 触发；菜单项还可用 `\t` 指定 accelerator，如 `'Graphics Options...\tCtrl+G'`。
- **AFXToolButton**：按钮内不显示文字，通常带 tooltip；用 `AFXToolbarGroup`（工具栏）或 `AFXToolboxGroup`（工具箱）分组。
- **AFXFlyoutButton**：按住鼠标左键一段时间弹出 flyout 窗口（含 `AFXFlyoutItem`），快速点击则等同普通按钮；显示当前目标图标加右下角三角。
- **AFXColorButton**：显示颜色的按钮，点击弹出颜色选择对话框；连接 `AFXStringKeyword` 时以 hex 格式（如 `"#FF0000"`）写入颜色值。

## 命令与 API

| 类 | 用途 |
|---|---|
| `FXLabel(parent, text)` | 只读字符串，可带图标 |
| `FXButton(parent, text)` | 点击立即触发动作 |
| `FXCheckButton(parent, text)` | On/Off 切换，支持第三态 Maybe（只能程序设置） |
| `FXRadioButton(parent, text)` | 组内多选一 |
| `AFXMenuTitle` / `AFXMenuPane` / `AFXMenuCommand` | 菜单标题 / 菜单面板 / 菜单命令 |
| `AFXMenuCascade` | 级联子菜单 |
| `AFXFlyoutButton(group, popup)` + `AFXFlyoutItem(popup, text, icon)` | flyout 按钮 |
| `AFXColorButton(parent, 'Color:')` | 颜色按钮 |

## 代码示例
```python
# 级联菜单
menu = AFXMenuPane(self)
AFXMenuTitle(self, '&Menu1', None, menu)
AFXMenuCommand(self, menu, '&Item 1', None, form1, AFXMode.ID_ACTIVATE)
subMenu = AFXMenuPane(self)
AFXMenuCascade(self, menu, '&Submenu', None, subMenu)
AFXMenuCommand(self, subMenu, '&Subitem 1', None, form2, AFXMode.ID_ACTIVATE)

# Flyout 按钮
group = AFXToolbarGroup(self)
popup = FXPopup(getAFXApp().getAFXMainWindow())
AFXFlyoutItem(popup, '\tFlyout Button 1', squareIcon)
AFXFlyoutButton(group, popup)
popup.create()
```
- **说明**：前者演示菜单面板+级联子菜单的组装；后者演示 flyout 按钮把 `FXPopup` 挂到 toolbar group。

Popup 菜单要点：在对话框构造器用 `FXMAPFUNC(self, SEL_RIGHTBUTTONPRESS, self.ID_TREE, MyDB.onCmdPopup)` 映射右键；处理函数里惰性创建 `FXMenuPane`、加 `FXMenuCommand`、`create()`，再用 `getCursorPosition()` + `translateCoordinatesTo(self.getRoot(), x, y)` 定位并 `popup(None, x, y)`。

## 常见误区
- **用水平框架+label+text field 拼标签**：应直接用 `AFXTextField`，它自带前置标签。
- **让用户切到 Maybe 态**：check button 的 Maybe（部分选中）态只能代码设置，用户无法切换。
- **给 AFXTable 用通用右键 popup 做法**：`AFXTable` 有自己的 popup menu 命令，应用其专用机制。
- **忘记 `popup.create()`**：flyout/popup 的 `FXPopup`/`FXMenuPane` 需调用 `create()` 才生效。

## 要点速记
1. 用 `&` 定义 mnemonic、`\t` 定义 accelerator 和 tooltip 分隔。
2. 需要前置标签的输入框用 `AFXTextField`，别手拼 `FXLabel`。
3. 用 `AFXToolbarGroup`/`AFXToolboxGroup` 分组 `AFXToolButton`。
4. 右键菜单用 `SEL_RIGHTBUTTONPRESS` 映射 + 惰性创建 `FXMenuPane`。
5. 颜色值存 kernel keyword 时用 `AFXColorButton` 接 `AFXStringKeyword`（hex 字符串）。

## 关联
- **gui-ch10**：Layout managers——按钮如何布局排列。
- **gui-ch17**：GUI commands——`AFXMode.ID_ACTIVATE`、keyword 与 widget 的连接。
- **外部概念**：GUI 快捷键（mnemonic vs. accelerator）、消息映射（SEL_* 与 FXMAPFUNC）。
