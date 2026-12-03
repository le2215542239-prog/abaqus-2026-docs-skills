# 常用代码模式（patterns）

> Abaqus 2026 CAE Scripting 知识库配套模式集。每条注明来源章节；代码为骨架，精确签名以原文档为准。

## openOdb 读场输出模式
**何时用**：从结果库读应力、位移等大范围场数据做云图子集提取或二次计算。
**怎么做**：
```python
from odbAccess import *
from abaqusConstants import *
odb = openOdb(path='job.odb')
lastFrame = odb.steps['Step-1'].frames[-1]          # -1 为末帧
field = lastFrame.fieldOutputs['S']                  # FieldOutput
region = odb.rootAssembly.instances['PART-1-1'].elementSets['ES']
sub = field.getSubset(region=region, position=INTEGRATION_POINT)
for v in sub.values:
    print(v.elementLabel, v.mises, v.data)
odb.close()
```
（scr-ch25）
**注意**：`from abaqusConstants import *` 不可省；`getSubset` 可再按 `elementType` 过滤；field 只能请求完整变量组，不能单请求分量（scr-ch24）。

## openOdb 读历史输出模式
**何时用**：读单点/区域的高频输出，如某节点 U2 随时间曲线、能量等标量。
**怎么做**：
```python
from odbAccess import *
odb = openOdb('job.odb')
step = odb.steps['Step-1']
hr = step.historyRegions['Node PART-1-1.1000']       # HistoryRegion
data = hr.historyOutputs['U2'].data                  # [(stepTime, value), ...]
odb.close()
```
（scr-ch25/24）
**注意**：history 才能请求单个变量；data 元组含义随 domain 变——时域 (stepTime, value)、频域 (frequency, value)、模态 (mode, value)。

## 写 ODB 模式
**何时用**：把派生结果（如包络、应力范围）写成新 ODB，或外部数据转 ODB。
**怎么做**：
```python
odb = Odb(name='myData', analysisTitle='derived', description='...', path='out.odb')
part = odb.Part(name='part-1', embeddedSpace=THREE_D, type=DEFORMABLE_BODY)
part.addNodes(nodeData=nodeData, nodeSetName='nset-1')
part.addElements(elementData=elementData, type='S4', elementSetName='eset-1', sectionCategory=sCat)
inst = odb.rootAssembly.Instance(name='part-1-1', object=part)
step = odb.Step(name='step-1', description='', domain=TIME, timePeriod=1.0)
frame = step.Frame(incrementNumber=1, frameValue=0.1, description='')
uField = frame.FieldOutput(name='U', description='Displacements', type=VECTOR)
uField.addData(position=NODAL, instance=inst, labels=labels, data=dispData)
step.setDefaultDeformedField(uField)
odb.save()
```
（scr-ch26）
**注意**：节点/单元只能加到 Part，**先建网格再实例化**；ODB 中 part 只含离散数据无 CAE 几何；打开/写入失败抛 `OdbError`，用 try/except 捕获。

## 提交作业并等待模式
**何时用**：脚本驱动批量分析，提交后继续后处理。
**怎么做**：
```python
myJob = mdb.Job(name='Job-1', model='Model-1', description='...')
myJob.submit()
myJob.waitForCompletion()
# 之后必须检查作业状态确认成功
```
事件驱动替代：`monitorManager.addMessageCallback(jobName, messageType, callback, userData)`，回调签名 `def cb(jobName, messageType, data, userData)`，在 `JOB_COMPLETED` 时自动 openOdb 出图。（scr-ch16）
**注意**：`waitForCompletion` 只保证"结束"不保证"成功"，继续前查作业状态；多作业按调用顺序等待；不再需要的回调用 `removeMessageCallback` 移除，且参数必须与注册时完全一致。

## AFXForm + AFXDataDialog 骨架
**何时用**：无拾取、纯对话框收集输入的插件功能（可含多对话框向导）。
**怎么做**：
```python
from abaqusGui import *
class PlateForm(AFXForm):
    def __init__(self, owner):
        AFXForm.__init__(self, owner)
        self.cmd = AFXGuiCommand(self, 'Plate', 'examples')
        self.nameKw = AFXStringKeyword(self.cmd, 'name', True)
        self.widthKw = AFXFloatKeyword(self.cmd, 'width', True)
    def getFirstDialog(self):
        self.cmd.setKeywordValuesToDefaults()
        return PlateDB(self)

class PlateDB(AFXDataDialog):
    def __init__(self, form):
        AFXDataDialog.__init__(self, form, 'Create Plate',
            self.OK|self.CANCEL, DIALOG_ACTIONS_SEPARATOR|DATADIALOG_BAILOUT)
        va = AFXVerticalAligner(self)
        AFXTextField(va, 15, 'Name:', form.nameKw, 0)   # target=keyword, ID=0
```
（gui-ch21/14）
**注意**：对话框构造器绝不要指定尺寸/位置；控件 ID=0 为 value mode；要每次弹出显示默认值，`getFirstDialog` 先调 `setKeywordValuesToDefaults()`；多对话框向导实现 `getNextDialog(previousDb)`，返回 None 结束。

## AFXProcedure + AFXPickStep 骨架
**何时用**：需要在当前视口拾取节点/边/面或高亮模型的交互。
**怎么做**：
```python
class MyProcedure(AFXProcedure):
    def __init__(self, owner):
        AFXProcedure.__init__(self, owner)
        self.cmd = AFXGuiCommand(self, 'myMethod', 'myObject')
        self.nodeKw = AFXObjectKeyword(self.cmd, 'node', True)
    def getFirstStep(self):
        self.cmd.setKeywordValuesToDefaults()
        self.dialog = None
        return AFXPickStep(self, self.nodeKw, 'Select a node', AFXPickStep.NODES)
    def getNextStep(self, previousStep):
        if previousStep == self.step1:
            if not self.dialog:
                self.dialog = MyDB(self)
            return AFXDialogStep(self, self.dialog)
        return None
```
（gui-ch22/23）
**注意**：对话框只构造一次（procedure 可回退），`getFirstStep` 中先把成员置 None、`getNextStep` 中 `if not self.dialog` 才建；多个 pick step 的关键字必须按步骤顺序创建；细化可选实体用 `setEdgeRefinements(AFXPickStep.STRAIGHT)` 等；`setSelectionOptions` 必须在首个 pick step 创建之前调用。

## addTransition 联动模式
**何时用**：根据某 keyword 值启用/禁用控件或切换 FXSwitcher 区域（声明式简单联动）。
**怎么做**：
```python
self.addTransition(form.renderStyleKw, AFXTransition.EQ,
    WIREFRAME.getId(), showDottedBtn,
    MKUINT(FXWindow.ID_DISABLE, SEL_COMMAND), None)
self.addTransition(form.renderStyleKw, AFXTransition.EQ,
    WIREFRAME.getId(), showSilhouetteBtn,
    MKUINT(FXWindow.ID_ENABLE, SEL_COMMAND), None)
```
（gui-ch14）
**注意**：复杂联动（依赖两个以上控件状态）改用 `processUpdates()`，但其中禁止耗时操作（如扫 ODB）——耗时逻辑放到 commit 按钮 handler。

## 插件注册模式
**何时用**：把做好的 mode/对话框挂进 Abaqus/CAE 界面。
**怎么做**：
- plug-in 形态：用 `registerGuiMenuButton` 把 mode 挂进主菜单栏 Plug-ins 菜单（SKILL.md；章节文件未展开该 API，签名以原文档为准）。
- 自定义应用主窗口中：插件 toolset 用 `registerPluginToolset()`（不是 `registerToolset`），持久 toolset 用 `self.registerToolset(XxxGui(), GUI_IN_* 标志)`，模块用 `registerModule(displayedName=..., moduleImportName=...)`（gui-ch24/25/26/31）。
- mode 入口控件一律向 mode 发激活消息：`AFXMenuCommand(self, menu, '&Item', None, mode_1, AFXMode.ID_ACTIVATE)`（gui-ch24）。
**注意**：`registerToolset` 的位置标志必须与实际建的组件对应，缺 `GUI_IN_*` 标志组件不显示；toolset 组件的 parent 必须是 toolset 本身。

## copy constructor 复制对象模式
**何时用**：以现有对象为模板建新对象，或跨模型搬运 part/section。
**怎么做**：
```python
secondBolt = mdb.models['SAE'].Part(name='boltPattern', objectToCopy=firstBolt)
impactModel.Section(name='s2', objectToCopy=firstSection)   # 用基类型复制
```
（scr-ch14）
**注意**：格式统一为 `ObjectName(name='x', objectToCopy=obj)`，文档大多不列出该用法；部分对象须用抽象基类型 constructor（如用 `Section` 复制 `HomogeneousSolidSection`）；复制连带其所有下级对象；复制后旧变量若因改名失效须重建（stale）。

## findAt 区域组装模式
**何时用**：施加载荷/边界条件/网格种子时选几何区域。
**怎么做**：
```python
topFace = inst.faces.findAt(((-25, 30, 10),))
bottomFace = inst.faces.findAt(((-25, 0, 10),))
myModel.Pressure(name='p', createStepName='Step-1',
    region=((topFace + bottomFace, SIDE1),), magnitude=10E4)
```
（scr-ch14）
**注意**：绝不用整数 id（`faces[3]`）选几何——增删 feature 或版本升级会变；findAt 初始容差 1E-6，找不到自动放宽；任意点被两个实体共享时返回先遇到的实体，结果不可依赖；同名同实例实体用 `+` 合并。
