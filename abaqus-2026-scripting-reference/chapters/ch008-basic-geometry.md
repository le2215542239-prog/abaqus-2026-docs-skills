# Chapter 008: Python commands / Basic geometry commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Cell/CellArray、Edge/EdgeArray、Face/FaceArray、IgnoredEdge/…Array、IgnoredVertex/…Array、InterestingPoint、ModelDot、ReferencePoint、Transform、Vertex/VertexArray

## 核心要点
本章是几何实体的底层 API：Cell（体）、Face（面）、Edge（边）、Vertex（顶点）及其 Array 序列对象，加上虚拟拓扑产生的 Ignored* 实体与辅助对象。所有几何选取（建 Set、分区、网格种子）都依赖本章对象——尤其是 `findAt` 坐标拾取。

## 关键概念
- **Cell / Face / Edge / Vertex**：三维/二维/一维/零维几何区域；经 part 或 assembly 实例访问（如 `mdb.models[name].parts[name].faces[i]`）。
- **CellArray / FaceArray / EdgeArray / VertexArray**：对应实体的序列对象，提供 `findAt`、包围盒查询等。构造器如 `part.FaceArray(faces)` 接收实体列表。**part 修改后 Array 必须重新获取**。
- **IgnoredEdge / IgnoredVertex**：被虚拟拓扑（virtual topology）特征抽象掉的几何实体，访问路径 `parts[name].ignoredEdges[i]` 等。
- **InterestingPoint**：边上的临时点对象（`parts[name].InterestingPoint(edge, rule)`，rule ∈ MIDDLE / CENTER），常用于选取辅助。
- **ReferencePoint**：无直接构造器，由 Feature 创建；常用于耦合约束、载荷施加点。
- **Transform**：4×3 变换矩阵（`MakeSketchTransform` 创建），`matrix()` 返回 12 个 Float 元组，表示草图坐标→装配/零件坐标的变换。
- **ModelDot**：无成员的访问器对象，用于取得实际的 MeshNode、ReferencePoint 或 Vertex。

## 命令与 API

### Array 对象通用方法（CellArray/FaceArray/EdgeArray/VertexArray）
- `findAt(coordinates, printWarning=True)`：坐标拾取。ACIS 容差 1E-6；查不到时改用 imprecise geometry 容差。**点不得被两个实体共享**（相交/重合时返回遇到的第一个，结果不可靠）；且 findAt 总是在整个 part/实例全集中查找，不限于 Array 子集。省略 coordinates 关键字时可传多点序列 `findAt(((x,y,z),), …)` 批量查询。
- `getByBoundingBox/Cylinder/Sphere(...)`：按包围盒/圆柱/球选实体子集。
- `getBoundingBox()`：返回 dict `{low:(x,y,z), high:(x,y,z)}`。
- `getSequenceFromMask(mask)` / `getMask()`：大对象集高效索引（JournalOptions=COMPRESSEDINDEX 时生成）。
- `getClosest(...)`（FaceArray/EdgeArray/VertexArray）：返回 dict，键为输入点序号，值为 (最近实体, 最近点坐标)。
- 特有：`CellArray.getExteriorFaces()`、`FaceArray.getExteriorEdges()`（仅被一个实体引用的外部面/边）。

### Edge 方法/成员
- 查询：`getSize(printResults=True)`（长度）、`getCurvature(parameter=…|point=…)`（二选一互斥；返回 dict：`evaluationPoint/curvature/radius/tangent`；直边抛异常）、`getFaces()`（共享面 id 元组）、`getAdjacentEdges()`、`getEdgesByEdgeAngle(angle)`（递归取夹角 ≤ angle 的邻接边）、`getVertices()`（参数 0.0/1.0 端点索引，闭合边只一个）、`getNodes()`、`getRadius()`（IgnoredEdge 圆形边，非圆抛异常）
- 方向：`isTangentFlipped()`（是否被 Part.flipTangent 翻转）
- 成员：`index`、`pointOn`（边上点坐标）、`featureName`、`instanceName`、`isReferenceRep`

### Face 方法/成员
- 查询：`getSize()`（面积）、`getCentroid()`、`getNormal(point=…)`（默认在 pointOn 处；point 无法投影到面上时抛异常）、`getCurvature(...)`（dict：`evaluationPoint/principalAxis1/principalAxis2/curvature1/curvature2/gaussianCurvature`）
- 拓扑：`getEdges()`、`getVertices()`、`getCells()`、`getAdjacentFaces()`、`getFacesByFaceAngle(...)`、`getFacesByCurvature()`
- 网格：`getElements()`、`getElementFaces(...)`（MeshFaceArray，含单元标签与侧面）、`getNodes(...)`
- 其他：`isNormalFlipped()`、`getCADAttributes(...)`（CAD 属性字符串）

### Cell / Vertex
- `Cell.getSize(printResults=True)`：体积。
- `Vertex.getEdges()`、`getNodes()`、`getElements()`；成员含坐标（IgnoredVertex：`index`、`pointOn`）。

## 代码示例
```python
p = mdb.models['Model-1'].parts['Part-1']
# 坐标拾取一个面并建集合
f = p.faces.findAt(((10.0, 0.0, 5.0),))
p.Set(name='LoadFace', faces=f)
# 批量拾取多条边
e = p.edges.findAt(((0., 0., 0.),), ((5., 5., 0.),))
# 包围盒选 cells
sub = p.cells.getByBoundingBox(xMin=0, xMax=10, yMin=0, yMax=10)
print(p.faces.getBoundingBox())
```
- **说明**：演示 findAt 单点/批量拾取、包围盒过滤与整体包围盒查询（getByBoundingBox 的参数名细节以原页面为准）。

## 常见误区
- **缓存旧 Array 引用**：part 几何修改后旧的 FaceArray/EdgeArray 失效，必须重新取 `p.faces` 再 findAt。
- **findAt 选在实体交界处**：两个实体共享的点返回结果不确定，拾取点应落在目标实体内部。
- **以为 findAt 限定子集**：它对整个 part/实例查找；要限定范围先用 getByBounding* 或 Set 的 cells/faces。
- **直边/非圆边调曲率接口**：`getCurvature` 对直边、`getRadius` 对非圆 IgnoredEdge 抛异常，先判断几何类型。

## 要点速记
1. 一切几何选取从 `findAt(((x, y, z),))` 开始；坐标务必落在实体内部。
2. 大批量操作用 getByBoundingBox/Sphere/Cylinder 预过滤。
3. part 一旦修改，重新获取所有 Array。
4. 用 `pointOn`、`index`、`getSize()` 做实体身份与度量校验。
5. 网格关联用 `getNodes()/getElements()`；拓扑面网格用 `Face.getElementFaces()`。
6. 虚拟拓扑产生的 IgnoredEdge/IgnoredVertex 不参与常规集合，路径在 `ignoredEdges/ignoredVertices`。

## 关联
- **ch007**：instances[name].faces 等装配级访问路径。
- **ch017**：Datum 与 InterestingPoint、ReferencePoint 同为定位辅助对象。
- **外部概念**：Region 命令（Set/Surface）、ACIS 容差 1E-6、虚拟拓扑。
