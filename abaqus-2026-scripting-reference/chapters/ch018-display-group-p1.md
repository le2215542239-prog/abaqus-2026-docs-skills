# Chapter 018: Python commands / Display Group commands（1/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：DisplayGroup、DisplayGroupInstance、DisplayGroupInstanceRepository、Leaf、LeafFromConstraintNames、LeafFromDatums、LeafFromDisplayGroup、LeafFromElementLabels、LeafFromElementSets、LeafFromElementVarRange、LeafFromGeometry、LeafFromInstance、LeafFromInstanceElementLabels、LeafFromInstanceNodeLabels、LeafFromMeshElementLabels、LeafFromMeshNodeLabels、LeafFromMeshSurfaceSets、LeafFromModelElemLabels、LeafFromModelNodeLabels、LeafFromNodeLabels、LeafFromNodeSets、LeafFromNodeVarRange、LeafFromOdbElementLayups、LeafFromOdbElementMaterials、LeafFromOdbElementPick

## 核心要点
显示组（DisplayGroup）控制视口中显示哪些实体；Leaf 对象定义组内容。脚本化后处理（只显示某零件/集合/取值区间）的核心 API：`leaf = LeafFromXxx(...)` + `vp.odbDisplay.displayGroup.replace(leaf=…)`。

## 关键概念
- **DisplayGroup**：显示组对象；成员 `name`、`module`（PART/ASSEMBLY/PART_ASSEMBLY/ODB/ALL）、`modelName`、`partName`、`canUndo/canRedo`。创建异常 InvalidNameError。
- **Leaf**：显示组内容的描述对象；基础构造 `Leaf(leafType)`，leafType ∈ EMPTY_LEAF / DEFAULT_MODEL / ALL_ELEMENTS / ALL_NODES / ALL_SURFACES；具体内容由 LeafFromXxx 系列创建。
- **DisplayGroupInstance**：把显示组绘入视口时由 CAE 自动创建（无构造器），存于 OdbDisplay 的 DisplayGroupInstanceRepository；存储显示实体的 ID。
- **标签表达式**：LeafFrom*Labels 接受 Int（1）、字符串（'7'）或区间串（'3:5'、'3:15:3' 即 起:止:步长）。

## 命令与 API

### DisplayGroup 方法（leaf 均为 Leaf 对象）
- `add(leaf)` 并集、`remove(leaf)` 差集、`intersect(leaf)` 交集、`either(leaf)` 对称差（仅保留双方不共享项）、`replace(leaf)` 替换全部内容
- `undoLast()` / `redoLast()`：撤销/重做上一次组操作

### DisplayGroupInstance / Repository
- `nodes()` / `elements()`：返回 dict（键=part instance 名，值=该实例包含的用户节点/单元标签列表）；仅 OdbDisplay 仓库成员可用
- `setValues(lockOptions=OFF)`：ON 时实例显示选项不再随视口选项同步
- `DisplayGroupInstanceRepository.syncOptions(name, updateInstances=ON)`：把 OdbDisplay 的显示选项同步给实例；updateInstances=ON 时同步所有 lockOptions=OFF 的实例
- 成员：`odbDisplayOptions`

### LeafFrom* 构造器速查（本章部分）
| 构造器 | 必填参数 | 内容来源 |
|---|---|---|
| LeafFromConstraintNames | name（名称元组序列）, type（TIE/SHELL_TO_SOLID_COUPLING/DISTRIBUTING_COUPLING/KINEMATIC_COUPLING/RIGID_BODY/MPC） | 约束对象 |
| LeafFromDatums | datumSeq | datum 对象序列 |
| LeafFromDisplayGroup | displayGroup（DisplayGroupArray） | 其他显示组 |
| LeafFromElementLabels | partInstanceName, elementLabels | 单实例单元标签表达式 |
| LeafFromNodeLabels | partInstanceName, nodeLabels | 单实例节点标签表达式 |
| LeafFromModelElemLabels / LeafFromModelNodeLabels | elementLabels/nodeLabels：((实例名, (标签表达式…),), …) 跨实例 | 多实例标签 |
| LeafFromInstanceElementLabels / …NodeLabels | elementLabels/nodeLabels：内层为 (PartInstance 对象, 标签串序列) | 多实例（对象式） |
| LeafFromElementSets / LeafFromNodeSets | elementSets/nodeSets（字符串或字符串序列） | 单元/节点集合 |
| LeafFromElementVarRange / LeafFromNodeVarRange | （全可选）minimumRange=−3.40282346639E38, maximumRange=3.40282346639e+038, insideRange=ON | 当前变量值在区间内（ON）/外（OFF）的实体 |
| LeafFromGeometry | edgeSeq / faceSeq / cellSeq（至少给一个，否则 "Cannot define empty leaf"） | 几何边/面/体 |
| LeafFromInstance | instances（单个或 PartInstance 序列；非法参数报 "Cannot define empty leaf"） | 整个实例 |
| LeafFromMeshElementLabels / LeafFromMeshNodeLabels | elementSeq / nodeSeq（MeshElement/MeshNode 对象序列） | 网格对象 |
| LeafFromMeshSurfaceSets | surfaceSets（Surface 对象序列） | 面集合 |
| LeafFromOdbElementLayups / …Materials | elementLayups / elementMaterials（名字字符串序列） | 按铺层/材料名 |
| LeafFromOdbElementPick | elementPick：[part 名, 实体数, 机器可读 pick 串] 元组序列 | 拾取串（journal 重放用） |

## 代码示例
```python
from abaqusConstants import *
vp = session.viewports['Viewport: 1']
dg = vp.odbDisplay.displayGroup
# 只显示某实例的单元子集
leaf = LeafFromElementLabels(partInstanceName='Part-1-1',
    elementLabels=('3:100:2',))
dg.replace(leaf=leaf)
# 再叠加一个集合
dg.add(leaf=LeafFromElementSets(elementSets=('SET-A',)))
# 只保留应力在区间内的单元（配合当前绘图变量）
dg.intersect(leaf=LeafFromElementVarRange(minimumRange=100.0,
    maximumRange=300.0))
dg.undoLast()
```
- **说明**：演示 replace/add/intersect 组合构建显示组及撤销；LeafFromXxx 为全局函数（from abaqus 或 displayGroupMdbToolset/displayGroupOdbToolset 环境提供）。

## 常见误区
- **LeafFromGeometry 不传任何序列**：空 leaf 抛 "Cannot define empty leaf"，edge/face/cell 至少给一个。
- **区间串写错格式**：'3:15:3' 是 起:止:步长；误写 '3-15' 不识别。
- **单实例与跨实例 API 混用**：LeafFromElementLabels 只服务一个 partInstanceName；跨实例用 LeafFromModelElemLabels 或 LeafFromInstanceElementLabels。
- **VarRange 忘记当前变量**：LeafFrom*VarRange 按视口当前主变量取值过滤，先确认云图变量再使用。

## 要点速记
1. 显示组操作 = LeafFromXxx 造 leaf + DisplayGroup 的 add/remove/intersect/either/replace。
2. 标签序列优先用区间表达式 '起:止:步长'，避免逐个枚举。
3. 集合类选取（LeafFromElementSets/NodeSets）可维护性最好，优先于标签枚举。
4. 变量值过滤用 LeafFromElementVarRange/NodeVarRange + insideRange 控制取内/取外。
5. 读回当前显示内容用 DisplayGroupInstance 的 nodes()/elements()。

## 关联
- **ch019**：其余 LeafFrom* 构造器（Plies/Sections/Types/Part 级等）。
- **ch013**：Viewport、OdbDisplay 与 setColor(leaf=…) 着色。
- **ch015**：LeafFromConstraintNames 的约束类型常量。
- **外部概念**：displayGroupMdbToolset / displayGroupOdbToolset 模块、journal 中的 pick 串。
