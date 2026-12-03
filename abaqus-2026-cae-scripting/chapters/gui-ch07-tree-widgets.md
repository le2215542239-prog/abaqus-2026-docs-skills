# Chapter gui-07: Building Dialog Boxes / Tree widgets

> 来源：Abaqus GUI Toolkit User's Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Tree list · Option tree list

## 核心要点
本章介绍两种树形 widget：`FXTreeList`（可展开/收起的层级树）与 `AFXOptionTreeList`（叶子和分支可勾选切换的选项树），涵盖条目添加、图标、选中检测与消息处理。

## 关键概念
- **FXTreeList**：树结构，子项可展开/收起；构造原型 `FXTreeList(p, nvis, tgt=None, sel=0, opts=TREELIST_NORMAL, x=0, y=0, w=0, h=0)`。
- **addItemLast(parent, text)**：最便捷的加条目方法；根条目 parent 传 `None`，返回的 item 可作为子条目的 parent。
- **open/closed 图标**：选中（open）与未选中（closed）各配一个图标；与分支展开/收起状态无关（类似 Windows Explorer 文件夹图标）。
- **AFXOptionTreeList**：叶子和整支都可 toggle on/off；切换分支会联动其全部子项；部分选中时分支呈 Maybe 态（参见 check button 三态）。
- **SEL_COMMAND**：用户点击条目时树向其 target 发此消息；处理器里遍历树用 `isItemSelected` 找选中项。

## 命令与 API
- `FXTreeList.addItemLast(parent, text)` → item
- `isItemSelected(item)`：查询选中
- 遍历：`getFirstItem()`，item 的 `getFirst()` / `getNext()` / `getParent()`
- 常用 opts：`TREELIST_SHOWS_BOXES`、`TREELIST_ROOT_BOXES`、`TREELIST_SHOWS_LINES`、`TREELIST_BROWSESELECT`

## 代码示例
```python
vf = FXVerticalFrame(gb, FRAME_SUNKEN|FRAME_THICK, 0,0,0,0, 0,0,0,0)
self.tree = FXTreeList(vf, 5, None, 0,
    LAYOUT_FILL_X|LAYOUT_FILL_Y|
    TREELIST_SHOWS_BOXES|TREELIST_ROOT_BOXES|
    TREELIST_SHOWS_LINES|TREELIST_BROWSESELECT)
option1 = self.tree.addItemLast(None, 'Option 1')
self.tree.addItemLast(option1, 'Option 1a')
option2b = self.tree.addItemLast(option2, 'Option 2b')
self.tree.addItemLast(option2b, 'Option 2bi')

# 选中项遍历（browse-select 单选假设）
def onCmdTree(self, sender, sel, ptr):
    w = self.tree.getFirstItem()
    while(w):
        if self.tree.isItemSelected(w):
            # 对选中项 w 处理
            break
        if w.getFirst():
            w=w.getFirst(); continue
        while not w.getNext() and w.getParent():
            w=w.getParent()
        w=w.getNext()
```
- **说明**：上半段建树（根条目 parent=None，返回值作父引用）；下半段是深度优先遍历找选中项的标准消息处理器写法。

## 常见误区
- **混淆 open/closed 图标与展开/收起**：这两个图标表示选中状态，不是分支开合状态。
- **忘记边框**：树列表同样需放进 `FRAME_SUNKEN|FRAME_THICK` 框架才有凹陷边框。
- **在 `AFXOptionTreeList` 上手动逐个子项同步状态**：分支 toggle 自动联动子项，不要重复手动处理。

## 要点速记
1. 建树用 `addItemLast(None, 'Root')` 起根，再用返回 item 挂载子项。
2. 用 `TREELIST_BROWSESELECT` 实现单选树，配 `SEL_COMMAND` 处理器遍历找 `isItemSelected`。
3. 需要"勾选一组选项"语义时用 `AFXOptionTreeList` 而非 `FXTreeList`。
4. 遍历树用 `getFirst/getNext/getParent` 三件套做深度优先遍历。

## 关联
- **gui-ch03**：Labels and buttons——check button 的 Maybe 态被 `AFXOptionTreeList` 使用；树的右键 popup 菜单。
- **gui-ch05**：Lists——单选/多选策略与边框处理相通。
- **外部概念**：树遍历（DFS）、三态复选框。
