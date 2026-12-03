# Chapter gui-21: Issuing Commands / Form modes

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Form example；Form constructor；getFirstDialog；getNextDialog；Collecting input from the GUI

## 核心要点
本章讲 form mode 的写法：从 `AFXForm` 派生，构造器中定义命令与关键字（存为 mode 成员），实现 `getFirstDialog`（必写）与 `getNextDialog`（多对话框向导）返回对话框；对话框派生自 `AFXDataDialog`，以 mode 为构造参数，把控件 target 连到 mode 的关键字实现双向同步。

## 关键概念
- **AFXForm**：form mode 基类；派生类构造器先调 `AFXForm.__init__(self, owner)`，owner 是所属 module/toolset 的 GUI 对象。
- **关键字存于 mode**：dialog 通过 mode 指针访问关键字并设为控件 target，GUI↔关键字双向更新；内核变化时（registerQuery=True）也能反向刷新 GUI。
- **getFirstDialog(self)**：必写方法，返回 mode 的第一个对话框；要每次弹出都显示默认值，先调 `self.cmd.setKeywordValuesToDefaults()`。
- **getNextDialog(self, previousDb)**：根据传入的上一个对话框判断进度，返回序列中下一个对话框；返回 `None` 表示输入收集完毕。
- **modal 控制**：对话框默认以 modeless（非模态）弹出；调 `setModal(True)` 改模态；可在 `getFirstDialog`/`getNextDialog` 中随时切换。
- **registerDefaultsObject**：mode 方法，注册 defaults 对象；用户按对话框 Defaults 按钮时从其查询并恢复默认值。

## 命令与 API
| API | 说明 |
| --- | --- |
| `AFXForm.__init__(self, owner)` | 构造器首行必调 |
| `AFXGuiCommand(self, 'Plate', 'examples')` | 在 form 构造器中定义命令 |
| `AFXStringKeyword / AFXFloatKeyword(self.cmd, name, isRequired)` | 关键字定义为 mode 成员（`self.xxxKw`） |
| `getFirstDialog(self)` / `getNextDialog(self, previousDb)` | 对话框序列控制 |
| `AFXDataDialog.__init__(self, mode, 'Title', self.OK\|self.CANCEL, DIALOG_ACTIONS_SEPARATOR)` | 数据对话框构造；mode 参数用于访问关键字 |
| `AFXTextField(va, 15, 'Name:', mode.nameKw, 0)` | 控件 target=关键字、ID=0（value mode） |
| `AFXVerticalAligner(self)` | 垂直对齐容器 |
| `dialog.setModal(True)` | 模态弹出 |
| `mode.registerDefaultsObject(cmd, 'session.defaultXxx')` | Defaults 按钮恢复来源 |

## 代码示例
```python
from abaqusGui import *
from plateDB import PlateDB

class PlateForm(AFXForm):
    def __init__(self, owner):
        AFXForm.__init__(self, owner)
        self.cmd = AFXGuiCommand(self, 'Plate', 'examples')
        self.nameKw   = AFXStringKeyword(self.cmd, 'name', True)
        self.widthKw  = AFXFloatKeyword(self.cmd, 'width', True)
        self.heightKw = AFXFloatKeyword(self.cmd, 'height', True)

    def getFirstDialog(self):
        self.cmd.setKeywordValuesToDefaults()
        return PlateDB(self)

    # 多对话框向导（可选）
    def getNextDialog(self, previousDb):
        if previousDb == self.dialog1:
            self.dialog2 = PlateDB2(self)
            return self.dialog2
        elif previousDb == self.dialog2:
            self.dialog3 = PlateDB3(self)
            return self.dialog3
        else:
            return None

# 对话框：控件连接 mode 的关键字
class PlateDB(AFXDataDialog):
    def __init__(self, mode):
        AFXDataDialog.__init__(self, mode, 'Create Plate',
            self.OK|self.CANCEL, DIALOG_ACTIONS_SEPARATOR)
        va = AFXVerticalAligner(self)
        AFXTextField(va, 15, 'Name:',   mode.nameKw, 0)
        AFXTextField(va, 15, 'Width:',  mode.widthKw, 0)
        AFXTextField(va, 15, 'Height:', mode.heightKw, 0)
```
- **说明**：完整单对话框 form mode + 多对话框向导骨架；关键字在 mode 定义、在 dialog 连接，实现数据自动双向流动。

## 常见误区
- **忘记 setKeywordValuesToDefaults()**：希望每次弹出对话框都显示默认值时，必须在 `getFirstDialog` 返回前调用；否则残留上次输入。
- **构造命令时漏 registerQuery**：编辑已有内核对象时若未设 True，关键字不会用内核现值初始化；新建对象无内核对象可查询时才依赖构造器默认值。
- **getNextDialog 忘返回 None**：不返回 None 则 mode 永不结束输入收集。
- **在错误位置设 modal**：默认 modeless；要模态需显式 `setModal(True)`，一次设定长期有效，别假设自动复位。

## 要点速记
1. 从 `AFXForm` 派生，构造器先调基类并传 owner，再定义命令与 `self.xxxKw` 关键字。
2. 必写 `getFirstDialog`，返回前调 `setKeywordValuesToDefaults()`。
3. 多对话框序列用 `getNextDialog(previousDb)` 判进度，结束返回 `None`。
4. 对话框从 `AFXDataDialog` 派生，构造收 mode，控件 target 接 `mode.xxxKw`、ID 用 0。
5. 要模态对话框调 `setModal(True)`；要 Defaults 按钮用 `registerDefaultsObject`。

## 关联
- **gui-ch17**：AFXGuiCommand 与关键字的类型、ID 约定。
- **gui-ch20**：form 提交后的校验/发命令/取消处理钩子。
- **gui-ch14**：AFXDataDialog 的构造细节与 action area。
- **gui-ch22**：需要视口拾取时改用 procedure mode。
- **外部概念**：向导模式（wizard）由 getNextDialog 链实现。
