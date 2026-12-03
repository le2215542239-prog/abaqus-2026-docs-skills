# Chapter gui-05: Building Dialog Boxes / Lists and combo boxes

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Lists · Combo boxes · List boxes

## 核心要点
本章讲三种列表类选择 widget：`AFXList`（可多选）、`AFXComboBox`（下拉单选）、`AFXListBox`（带图标下拉单选），以及列表的选择策略、双击自动提交和边框/滚动条处理。

## 关键概念
- **AFXList**：允许从条目中选一个或多个；支持多种 selection policy；自身不画边框，要边框需放进 frame 类容器。
- **AFXComboBox**：只读文本框 + 下拉列表，多选一；构造器 parent 之后三个参数依次为文本框宽度、下拉可见行数、标签；宽度设 0 则自适应最宽条目。
- **AFXListBox**：与 `AFXComboBox` 的区别是条目可带图标。
- **双击自动提交**：`AFXDialog` 基类内置处理列表双击——双击列表条目时对话框尝试调用默认按钮（如 OK）的消息处理器；无需脚本干预。用 `AFXLIST_NO_AUTOCOMMIT` 可关闭，此时必须自己捕获 `SEL_DOUBLECLICKED` 消息。
- **HSCROLLING_OFF**：关闭水平滚动条，强制列表宽度适配最宽条目。

## 命令与 API
- `AFXList(parent, nvis, tgt, sel, opts)`：`AFXList(vf, 3, tgt, sel, LIST_BROWSESELECT|HSCROLLING_OFF)`
- `AFXComboBox(parent, width, nvis, label, ...)`：width=0 自适应
- `AFXListBox(parent, nvis, 'Label:', keyword)`
- `appendItem(text)` / `appendItem(text, icon)`：添加条目
- 选择策略 flag：`LIST_BROWSESELECT`（单选浏览）等
- option flag：`AFXLIST_NO_AUTOCOMMIT`、`HSCROLLING_OFF`

## 代码示例
```python
# 带边框的列表：把 AFXList 放进 sunken 竖直框架
vf = FXVerticalFrame(parent, FRAME_THICK|FRAME_SUNKEN,
                     0, 0, 0, 0, 0, 0, 0, 0)
list = AFXList(vf, 3, tgt, sel, LIST_BROWSESELECT|HSCROLLING_OFF)
list.appendItem('Thin')
list.appendItem('Medium')
list.appendItem('Thick')

# 带图标的下拉列表框，连接到 keyword
listBox = AFXListBox(parent, 3, 'AFXListBox:', keyword)
listBox.appendItem('Item 1', thinIcon)
listBox.appendItem('Item 2', mediumIcon)
```
- **说明**：第一段演示列表边框与宽度自适应的惯用法；第二段演示 `AFXListBox` 带图标条目并直连 keyword。

## 参考表
**三种 widget 选择**：

| Widget | 选择方式 | 图标 | 形态 |
|---|---|---|---|
| `AFXList` | 一个或多个 | 否 | 常驻列表 |
| `AFXComboBox` | 单选 | 否 | 只读文本框+下拉 |
| `AFXListBox` | 单选 | 可带图标 | 下拉 |

## 常见误区
- **期待列表自带边框**：`AFXList` 不画边框，要边框须包进 `FXVerticalFrame(..., FRAME_THICK|FRAME_SUNKEN, ...)` 之类容器。
- **设了 `AFXLIST_NO_AUTOCOMMIT` 又不处理双击**：关闭自动提交后必须自己捕获 `SEL_DOUBLECLICKED`，否则双击无响应。
- **combo box 宽度写死**：传 0 让其按最宽条目自适应，避免条目被截断。

## 要点速记
1. 多选用 `AFXList`，单选下拉用 `AFXComboBox`，要带图标用 `AFXListBox`。
2. 要边框就把 `AFXList` 放进 `FRAME_SUNKEN` 框架。
3. 不想要水平滚动条就加 `HSCROLLING_OFF`。
4. 默认双击列表条目会触发对话框默认按钮；需自定义时设 `AFXLIST_NO_AUTOCOMMIT` 并捕获 `SEL_DOUBLECLICKED`。
5. `AFXComboBox` 宽度传 0 实现自适应。

## 关联
- **gui-ch03**：Labels and buttons——标签与 mnemonic 约定同样适用。
- **gui-ch08**：Table widget——更复杂的二维选择/编辑控件。
- **gui-ch11**：Dialog boxes——`AFXDialog` 的双击处理机制。
- **外部概念**：选择策略（browse-select vs. multi-select）。
