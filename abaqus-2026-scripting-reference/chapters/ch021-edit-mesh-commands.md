# Chapter 021: Python commands / Edit mesh commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Assembly object（edit mesh 方法）/ Part object（edit mesh 方法）/ MeshEditOptions object

## 核心要点
本章列出 Part 与 Assembly 对象上的网格编辑方法：单元塌边/合并/切分/交换、节点编辑/投影/合并、网格偏移生成、重编号、撤销重做，以及 MeshEditOptions 的撤销缓存配置。做 orphan mesh 修补或 bottom-up 网格后处理时查本章。

## 关键概念
- **orphan mesh**：脱离几何的网格部件；绝大多数编辑方法只适用于 orphan mesh 或 bottom-up 网格。
- **bottom-up meshing**：自底向上网格；`deleteElement`、`mergeNodes` 等仅限此类网格。
- **MeshEdge / MeshElement / MeshNode**：网格实体对象，作为各方法的实参。
- **MeshEditOptions**：全局撤销/重做缓存开关。

## 命令与 API

### Assembly 对象 edit mesh 方法
| 方法 | 必需参数 | 关键可选参数 | 说明 |
|---|---|---|---|
| `collapseMeshEdge(edge, collapseMethod)` | edge: MeshEdge；collapseMethod: FORWARD/REVERSE/AVERAGE | — | 塌缩四边形/三角形单元的一条边 |
| `combineElement(elements)` | 两个三角形 MeshElement | — | 合并两个三角形单元 |
| `deleteElement(elements)` | MeshElement 序列或 Set | deleteUnreferencedNodes=OFF | 删除 bottom-up 网格单元 |
| `projectNode(nodes)` | MeshNode 序列或 Set | coordinate1/2/3、coordinates、offset1/2/3、localCsys、projectToGeometry=ON | 投影/移动实例节点 |
| `mergeNodes(nodes)` | MeshNode 序列 | tolerance=1e-6、removeDuplicateElements=True | 合并节点（bottom-up） |
| `mergeNodes(node1, node2)` | 两个 MeshNode | removeDuplicateElements=True | 合并两个节点 |
| `splitElement(elements)` | 四边形 MeshElement 序列 | — | 沿短对角线切成两个三角形 |
| `splitMeshEdge(edge)` | MeshEdge | parameter=0.5（0<p<1） | 在边上插入分割点 |
| `swapMeshEdge(edge)` | MeshEdge | — | 交换两个相邻三角形对角线 |
| `generateMeshByOffset(region, meshType, totalThickness, distanceBetweenLayers, numLayers)` | 见左 | offsetDirection=OUTWARD/INWARD/BOTH、initialOffset=0、shareNodes=False、deleteBaseElements=False、constantThicknessCorners=False、extendElementSets=False | 由表面网格沿法向生成实体/壳层 |
| `undoMeshEdit()` / `redoMeshEdit()` | 无 | — | 撤销/重做最近一次网格编辑 |

### Part 对象 edit mesh 方法（在 Assembly 方法基础上增加）
- `adjustMidsideNode(cornerNodes, parameter=0.5)`：调整二阶单元中边节点位置（0.0 为角点）。
- `cleanMesh(mergeTolerance, growEdges=False, elements=..., refEdge=..., thicknessDir=..., moveLayers=False)`：塌缩或生长短边（仅线性单元 orphan mesh）。
- `collapseMeshEdge` / `combineElement` / `deleteElement`：同 Assembly，作用域为 orphan part。
- `convertSolidMeshToShell()`：删除实体单元并沿外表面生成壳单元。
- `deleteNode(nodes, deleteUnreferencedNodes=OFF)`：删除节点。
- `editNode(nodes, ...)`：同 `projectNode` 的参数集，直接改节点坐标（`projectToGeometry=ON`）。
- `generateMesh(elemShape=TRI/TET)`：基于旧网格重新划分。
- `mergeElement(edge, elements)`：把多层单元合并为一层（沿拓扑方向）。
- `mergeNodes(..., keepHighLabels=False)`：part 版支持保留高/低标签。
- `orientElements(pickedElements, referenceRegion)`：调整连续壳/垫圈单元的堆叠方向。
- `removeElementSize()` / `setElementSize(size)`：全局单元尺寸。
- `renumberElement / renumberNode(elements/nodes, startLabel, increment)` 或 `(offset=...)` 或 `(labels=[...])`：重编号（仅 orphan mesh；三种方式必选其一）。
- `subdivideElement(elements, divisionNumber=2, face=..., edge=...)`：单元细分（face/edge 二选一指定方向）。
- `wrapMesh(radius)`：把平面 orphan mesh 绕 Z 轴卷成圆柱面。

### MeshEditOptions.setValues
| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| maxUndoCacheElements | Float | 0.0 | 撤销缓存上限（百万单元）；≥部件单元数时保证至少一级 undo/redo |
| enableUndo | Boolean | OFF | 启用网格编辑 undo/redo；OFF 时清空全部缓存 |
| _suspendUndo | Boolean | OFF | 暂停 undo/redo（内部参数）；enableUndo=True 时自动重置为 False |

## 代码示例
```python
p = mdb.models['Model-1'].parts['orphan-part']
# 合并节点并清理重复单元
p.mergeNodes(nodes=pickedNodes, tolerance=1.0e-5,
             removeDuplicateElements=True, keepHighLabels=False)
# 四边形切三角形
p.splitElement(elements=quadElems)
# 重编号
p.renumberNode(nodes=p.nodes, startLabel=1, increment=1)
# 开启撤销
session.meshEditOptions.setValues(enableUndo=True,
                                  maxUndoCacheElements=2.0)
```
- **说明**：演示典型的 orphan mesh 修补流程：合并节点 → 切分单元 → 重编号，并启用编辑撤销。

## 常见误区
- **在 native（几何关联）网格上直接编辑**：`renumberNode/renumberElement` 仅限 orphan mesh，否则报错“Renumbering can be applied to orphan mesh parts only”。
- **bottom-up 限制**：`deleteElement`、`mergeNodes` 在 Abaqus native mesh 上只接受 bottom-up 生成的单元/节点。
- **undo 未开启**：默认 `enableUndo=OFF`，直接调 `undoMeshEdit` 无效；还需足够 `maxUndoCacheElements`。
- **coordinate 与 offset 同用**：同一坐标分量同时给 `coordinateN` 与 `offsetN` 抛异常。

## 要点速记
1. 先 `enableUndo=True` 再编辑，才能 undo/redo。
2. 重编号只能用于 orphan mesh part。
3. `splitElement` 沿短对角线切分四边形。
4. `mergeNodes` 默认容差 1e-6，位置取平均。
5. `generateMeshByOffset` 需要 region、meshType、层数与厚度/层距。
6. 编辑方法接受的集合参数可以是 MeshElementArray、列表或 Set。

## 关联
- **ch044**：Mesh 命令（MeshNode/MeshElement/MeshEdge 等对象定义）。
- **ch008**：Basic geometry（Set、Region 等）。
- **ch020**：MeshDisplayOptions 控制编辑后显示。
- **外部概念**：orphan mesh vs. native mesh、bottom-up meshing。
