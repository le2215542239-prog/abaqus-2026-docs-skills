# Chapter 019: Python commands / Display Group commands（2/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：LeafFromOdbElementPlies / LeafFromOdbElementSections / LeafFromOdbElementTypes / LeafFromOdbNodePick / LeafFromOdbEdgePick / LeafFromPartElementLabels / LeafFromPartInstance / LeafFromPartNodeLabels / LeafFromReferencePoint / LeafFromSets / LeafFromSurfaceSets / LeafFromSurfaceVarRange

## 核心要点
本章是 Display Group 命令的下半部分，覆盖剩余 12 个 Leaf 构造器：从 ODB 单元的 ply/section/类型名、拾取串，part 级标签，参考点，Set 对象，表面集合，以及表面变量范围创建 Leaf。查“如何把某类几何/结果实体转为 display group 成员”时用本章。

## 关键概念
- **Leaf**：display group 成员的占位对象；临时构造后作为 `DisplayGroup` 命令的实参传入。
- **LeafFromOdbElementPlies / Sections / Types**：按 ODB 单元的 ply 名、section 名、单元类型名生成 Leaf。
- **LeafFromOdbNodePick / OdbEdgePick**：按拾取串（机器可读紧凑字符串）在 ODB 上指定节点/边。
- **LeafFromPartElementLabels / PartNodeLabels**：按 part 级单元/节点标签生成 Leaf。
- **LeafFromSets / SurfaceSets**：按 Set 对象序列或 surface set 名生成 Leaf。
- **LeafFromSurfaceVarRange**：按表面变量取值范围筛选。

## 命令与 API

| 构造器 | 必需参数 | 说明 |
|---|---|---|
| `LeafFromOdbElementPlies(elementPlies)` | elementPlies: 字符串序列（ply 名） | 从 ply 名创建 Leaf |
| `LeafFromOdbElementSections(elementSections)` | elementSections: 字符串序列（section 名） | 从 section 名创建 Leaf |
| `LeafFromOdbElementTypes(elementTypes)` | elementTypes: 字符串序列（单元类型名） | 从单元类型名创建 Leaf |
| `LeafFromOdbNodePick(nodePick)` | nodePick: 元组序列 `[part name, entity count, machine readable pick strings]` | 从拾取串创建节点 Leaf |
| `LeafFromOdbEdgePick(edgePick)` | edgePick: 元组序列，格式同 nodePick | 从拾取串创建边 Leaf |
| `LeafFromPartElementLabels(part, elementLabels)` | part: Part 对象；elementLabels: 字符串序列 | 从 part 单元标签创建 Leaf |
| `LeafFromPartInstance(partInstanceName)` | partInstanceName: 字符串序列（实例名） | 从 part instance 名创建 Leaf |
| `LeafFromPartNodeLabels(part, nodeLabels)` | part: Part 对象；nodeLabels: 字符串序列 | 从 part 节点标签创建 Leaf |
| `LeafFromReferencePoint(refPtSeq)` | refPtSeq: ReferencePoint 对象序列 | 从参考点创建 Leaf |
| `LeafFromSets(sets)` | sets: Set 对象序列 | 从 Set 对象创建 Leaf |
| `LeafFromSurfaceSets(surfaceSets)` | surfaceSets: 字符串序列或单个字符串 | 从表面集合名创建 Leaf |
| `LeafFromSurfaceVarRange(minimumRange=..., maximumRange=..., insideRange=ON)` | 无必需参数 | 按表面变量范围创建 Leaf |

`LeafFromSurfaceVarRange` 可选参数：
- `minimumRange`：Float，最小值，默认 −3.40282346639E38。
- `maximumRange`：Float，最大值，默认 3.40282346639e+038。
- `insideRange`：Boolean，ON 表示取 [min, max] 内，默认 ON。

## 代码示例
```python
import displayGroupOdbToolset as dgo
# 按 ply 与单元类型生成 Leaf
leaf1 = dgo.LeafFromOdbElementPlies(elementPlies=('Ply-1', 'Ply-2'))
leaf2 = dgo.LeafFromOdbElementTypes(elementTypes=('C3D8R',))
# 按 part instance 名生成 Leaf
leaf3 = dgo.LeafFromPartInstance(partInstanceName=('PART-1-1',))
```
- **说明**：演示三类典型 Leaf 构造方式：ODB 结果分类（ply/type）与装配实例名。Leaf 生成后可传给 `session.viewports[...].odbDisplay.displayGroup.replace(leaf=...)` 等命令。

## 常见误区
- **把 part 标签与 ODB 标签混用**：`LeafFromPartElementLabels`/`LeafFromPartNodeLabels` 需要 `part` 对象且使用 part 级标签；ODB 侧应用 `LeafFromOdbElementPick`/标签类 Leaf（见 ch018）。
- **leaf 持久化误解**：Leaf 是临时对象，只在调用 DisplayGroup 命令时生效；保存 Leaf 变量不会保存 display group 状态。
- **insideRange 语义**：`LeafFromSurfaceVarRange` 默认 `insideRange=ON`，想要范围外筛选需显式设为 OFF。

## 要点速记
1. Leaf 只在 DisplayGroup 命令调用瞬间生效，用后即弃。
2. ODB 侧筛选用 `LeafFromOdb*` 系列，part 级标签筛选用 `LeafFromPart*` 系列。
3. 拾取串 Leaf 的参数是 `[part name, entity count, pick strings]` 三元组序列。
4. `LeafFromSurfaceVarRange` 用数值范围筛选表面变量，默认取范围内。
5. `LeafFromSets` 接受 Set 对象，`LeafFromSurfaceSets` 接受名字符串。

## 关联
- **ch018**：Display Group 命令上半部分，含 DisplayGroup 对象与其余 Leaf 构造器。
- **ch008**：Basic geometry（ReferencePoint、Set 等基础对象）。
- **外部概念**：displayGroupOdbToolset / displayGroupMdbToolset 模块。
