# Chapter 060: Python commands / Region commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Assembly object（region 相关）、Part object（region 相关）、Region、Set、Surface、Skin、Stringer object

## 核心要点
本章覆盖区域（region）对象的创建与操作：`Region`（临时类 set 区域，regionToolset）、`Set` 系列方法（Set/SetByBoolean/SetFromColor/SetFromElementLabels/SetFromNodeLabels/MapSetsFromOdb）、`Surface`（按侧面/端面/面号指定）、`Skin`/`Stringer`，以及 part/assembly 上的 `clashSets` 集合关系比较。几乎所有载荷、BC、场、section 指派都以 Region/Set/Surface 为输入，是脚本基础章。

## 关键概念
- **Region**：`regionToolset.Region(...)` 创建的无名类 set 区域，参数与 Set 相同（除 name 外），可直接传给 BC/载荷/场创建方法。
- **Set**：有名集合，挂 `parts[name].sets` 或 `rootAssembly.sets`；访问路径含 `allSets`/`allInternalSets`/`allInstances[name].sets` 等。
- **Surface**：有"侧"概念的集合，作用于 face 的 SIDE1/SIDE2、edge 的端部/环向、元素的 FACE1–6 等。
- **Skin/Stringer**：覆盖在几何面/边或网格面/边上的皮肤/桁条，供复合材料或加强结构用。
- **clashSets(arg1, arg2)**：part 与 assembly 上均有，打印两集合的关系（same/subset/superset/intersects/touches/disjoint）；只接受位置参数。

## 命令与 API
- `regionToolset.Region(elements=None, nodes=None, vertices=None, edges=None, faces=None, cells=None, referencePoints=(), xVertices=None, xEdges=None, xFaces=None, skinFaces=(), skinEdges=(), stringerEdges=())` → Region 对象；`x*` 用于排除低维实体（例：`Region(faces=f[3:4], xEdges=e[1:3])`）。
- `Set(name, nodes=None, elements=None, region=None, vertices=None, edges=None, faces=None, cells=None, xVertices=None, xEdges=None, xFaces=None, referencePoints=(), skinFaces=(), skinEdges=(), stringerEdges=())` → Set；至少给一个序列参数；异常 InvalidNameError。重载：`Set(name, objectToCopy)` 复制已有 set。
- `SetByBoolean(name, sets, operation=UNION)`：operation 取 UNION/INTERSECTION/DIFFERENCE；DIFFERENCE 时第一个 set 减去其后所有 set，顺序敏感。
- `SetFromColor(name, color)`：按 ACIS 导入的颜色属性建 face set，仅 part 上可用；color 为 (R,G,B) Ints 0–255，如黄色 `(255,255,0)`。
- `SetFromElementLabels(name, elementLabels)` / `SetFromNodeLabels(name, nodeLabels, unsorted=False)`：part 用 `(2,3,5,7)`，assembly 用 `(('Instance-1',(2,3)),('Instance-2',(1,2)))`。
- `MapSetsFromOdb(odbPath, odbSets, partSets=None, method=OVERWRITE)`（仅 part 路径）：按 ODB 中单元形心位置映射生成 set；method 取 OVERWRITE/APPEND/INTERSECT/REMOVE；返回一个 Set 或 Set 元组。
- `Surface(name='', side1Faces=None, side2Faces=None, side12Faces=None, side1Edges=None, side2Edges=None, end1Edges=None, end2Edges=None, circumEdges=None, side1Elements=None, side2Elements=None, side12Elements=None, end1Elements=None, end2Elements=None, circumElements=None, face1Elements=None, ..., face6Elements=None)`：参数按几何/元素类型选用——3D 实体面用 side1/2Faces；3D 壳面用 side1/2/12Faces；3D wire 边用 end1/end2/circumEdges；2D/轴对称边用 side1/2Edges；实体单元用 face1–6Elements；3D 壳单元用 side1/2/12Elements；2D/轴对称壳单元用 face1–4Elements；wire 单元用 end/circum/side*Elements。face*Elements 也可接 MeshFace 对象。
- `Skin(name='', faces=None, edges=None, elementFaces=None, elementEdges=None)`：faces/elementFaces 用于 3D/2D part，edges/elementEdges 用于轴对称 part；至少给一个可选参数。
- `Stringer(name='', edges=None, elementEdges=None)`：3D/2D part 的边或网格边。
- `mdb.models[name].parts[name].clashSets(arg1, arg2)` / `rootAssembly.clashSets(arg1, arg2)`：打印集合关系，无返回值。

## 代码示例
```python
from regionToolset import Region
a = mdb.models['Model-1'].rootAssembly
# 布尔运算建集
a.SetByBoolean(name='Free', sets=(a.sets['All'], a.sets['Fixed']),
               operation=DIFFERENCE)
# 按节点标签建集（assembly 级）
a.SetFromNodeLabels(name='N1',
    nodeLabels=(('Part-1-1', (101, 102, 205)), ))
# 曲面：壳面的 SIDE1
p = mdb.models['Model-1'].parts['Shell']
p.Surface(name='Top', side1Faces=p.faces[2:5])
# 临时 Region 直接传给载荷
reg = Region(faces=p.faces[3:4], xEdges=p.edges[0:1])
# 比较两集合
p.clashSets(p.sets['A'], p.sets['B'])
```
- **说明**：演示 Set 布尔、标签建集、Surface 侧面、Region 排除边、clashSets 比较。

## 常见误区
- **Set 不传任何序列**：elements/nodes/vertices/edges/faces/cells/referencePoints 至少给一个，否则无内容。
- **DIFFERENCE 不注意顺序**：SetByBoolean 中第一个 set 为被减集，顺序写反结果相反。
- **Surface 参数与几何类型错配**：如 3D 实体面用 side1Edges 之类；按文档表选对参数族。
- **SetFromColor 在 assembly 上调用**：该方法仅 part 路径可用（但生成的 set 可从 assembly 实例访问）。
- **clashSets 用关键字参数**：该命令只接受位置参数。

## 要点速记
1. 临时区域用 `regionToolset.Region(...)`，需要命名/复用才用 `Set(...)`。
2. 排除低维实体用 xVertices/xEdges/xFaces。
3. Surface 的"侧"参数（side1/side2/end/circum/faceN）必须匹配实体维度与类型。
4. SetByBoolean 是构造复杂集合的首选，支持 UNION/INTERSECTION/DIFFERENCE。
5. 从 ODB 映射集合用 part 上的 MapSetsFromOdb。
6. 调试集合关系用 clashSets，结果打印到消息区。

## 关联
- **ch008**：Basic geometry commands（Vertex/Edge/Face/Cell 对象）。
- **ch059**：SectionAssignment 等以 Set/Region 为输入。
- **ch028**：Interaction/Surface 在接触定义中的使用。
- **外部概念**：*NSET/*ELSET/*SURFACE keyword；skin 与 stringer 在复材建模中的角色。
