# Chapter gui-22: Issuing Commands / Procedure modes

> 来源：Abaqus GUI Toolkit User’s Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Procedure example；Procedure constructor；getFirstStep；getNextStep；getLoopStep；AFXDialogStep

## 核心要点
本章讲 procedure mode 的写法：从 `AFXProcedure` 派生，定义命令与关键字，用 `getFirstStep`（必写）、`getNextStep`（返回 None 结束）、`getLoopStep`（循环）组织步骤序列；步骤类型含 `AFXDialogStep`（弹对话框）与 `AFXPickStep`（视口拾取，见 gui-ch23）。procedure 可回退上一步，故对话框必须只构造一次。

## 关键概念
- **AFXProcedure**：procedure mode 基类；构造器先调 `AFXProcedure.__init__(self, owner)`，可选传 procedure type。
- **NORMAL / SUBPROCEDURE**：procedure 类型决定新 procedure 激活时的行为——NORMAL 激活时取消当前执行的 procedure；SUBPROCEDURE 激活时挂起 NORMAL procedure 或取消另一 SUBPROCEDURE，被挂起者在 subprocedure 完成后恢复。view procedure（pan/rotate/zoom）不可挂起：被激活时挂起当前 procedure，其它 procedure 激活时总是被取消。
- **getFirstStep(self)**：必写，返回 mode 第一个步骤；弹对话框前调 `setKeywordValuesToDefaults()` 复位默认值。
- **getNextStep(self, previousStep)**：按上一步判断进度返回下一步；返回 `None` 结束输入收集。
- **getLoopStep(self)**：基类默认返回 `None`（单程执行）；重写返回某步骤对象即循环回该步骤。
- **AFXDialogStep(self, db[, prompt])**：在 procedure 中弹对话框的步骤；不给 prompt 时默认提示 "Fill out the dialog box title dialog"。
- **setModeName**：默认基础设施按类名识别 procedure；需要同类的多个实例同时执行时，用 `setModeName` 区分名称。
- **对话框一次性构造**：procedure 支持回退，故 `getFirstStep` 中把对话框成员初始化为 None，`getNextStep` 中 `if not self.xxxDB` 才构造，避免重复创建。

## 命令与 API
| API | 说明 |
| --- | --- |
| `AFXProcedure.__init__(self, owner)` | 构造器首行；可加 type 参数（默认 NORMAL） |
| `AFXDialogStep(procedure, dialog[, prompt])` | 对话框步骤 |
| `self.setModal(True)` | 对话框模态弹出（默认 modeless） |
| `mode.registerDefaultsObject(cmd, objName)` | Defaults 按钮恢复来源 |
| `mode.setModeName(name)` | 区分同类多实例 |
| `AFXGuiCommand(..., registerQuery=True)` | 激活时自动查询内核对象并设置关键字值 |

## 代码示例
```python
from abaqusGui import *
from plateDB import PlateDB

class PlateProcedure(AFXProcedure):
    def __init__(self, owner):
        AFXProcedure.__init__(self, owner)
        self.cmd = AFXGuiCommand(self, 'Plate', 'examples')
        self.nameKw   = AFXStringKeyword(self.cmd, 'name', True)
        self.widthKw  = AFXFloatKeyword(self.cmd, 'width', True)
        self.heightKw = AFXFloatKeyword(self.cmd, 'height', True)

    def getFirstStep(self):
        self.cmd.setKeywordValuesToDefaults()
        self.plateWidthDB = None
        self.plateHeightDB = None
        db = PlateNameDB(self)
        self.step1 = AFXDialogStep(self, db)
        return self.step1

    def getNextStep(self, previousStep):
        if previousStep == self.step1:
            if not self.plateWidthDB:
                self.plateWidthDB = PlateWidthDB(self)
            self.step2 = AFXDialogStep(self, self.plateWidthDB)
            return self.step2
        elif previousStep == self.step2:
            if not self.plateHeightDB:
                self.plateHeightDB = PlateHeightDB(self)
            self.step3 = AFXDialogStep(self, self.plateHeightDB)
            return self.step3
        else:
            return None

    # 需要循环执行时：
    # def getLoopStep(self):
    #     return self.step1
```
- **说明**：三步 procedure：getFirstStep 初始化对话框成员为 None 并建 step1；getNextStep 按惰性构造推进；返回 None 结束。带自定义 prompt 的写法：`AFXDialogStep(self, db, 'Enter plate dimensions in the dialog box')`。

## 常见误区
- **在 getNextStep 中无条件 new 对话框**：用户回退再前进时会重复构造对话框；必须先把成员置 None、构造前判空。
- **忘记 getFirstStep 是必写的**：缺少它 procedure 无法启动；想要每次默认值的，先在方法内调 `setKeywordValuesToDefaults()`。
- **同类多实例冲突**：默认按类名识别 procedure，同时运行多个实例时若不 `setModeName` 会被视为同一 mode。
- **误解 SUBPROCEDURE 语义**：subprocedure 只能挂起 NORMAL procedure、取消另一 subprocedure；view procedure（视图操作）永不被挂起。

## 要点速记
1. 从 `AFXProcedure` 派生，构造器先调基类传 owner，再定义命令与关键字。
2. 必写 `getFirstStep`；序列推进写 `getNextStep(previousStep)`，结束返回 `None`。
3. 对话框惰性构造：成员先置 None，用前判空，防回退重建。
4. 要循环写 `getLoopStep` 返回循环起点步骤。
5. 弹对话框用 `AFXDialogStep(self, db, prompt)`；要模态调 `self.setModal(True)`。
6. 同类多实例并存用 `setModeName` 区分。

## 关联
- **gui-ch21**：form mode 的对应机制（getFirstDialog/getNextDialog）。
- **gui-ch23**：AFXPickStep 视口拾取步骤及其细化选项。
- **gui-ch20**：procedure 的 cancel/checkCancel 与命令处理钩子。
- **外部概念**：向导状态机 + 命令模式的组合。
