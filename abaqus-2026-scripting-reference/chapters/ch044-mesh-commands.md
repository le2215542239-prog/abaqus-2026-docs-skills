# Chapter 044: Python commands / Mesh commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Assembly、Part、ElemType、MeshEdge、MeshEdgeArray、MeshElement、MeshElementArray、MesherOptions、MeshFace、MeshFaceArray、MeshNode、MeshNodeArray、MeshStats

## 核心要点
本章覆盖网格对象模型：ElemType 单元类型定义，以及 Part/Assembly 上访问原生网格与孤立网格的 MeshNode/MeshElement/MeshEdge/MeshFace 对象、统计信息 MeshStats 与网格器选项 MesherOptions。遍历/修改网格、指定单元类型、读取网格统计时查阅本章。

## 关键概念
- **ElemType(elemCode, elemLibrary=, ...)**：单元类型对象；`elemCode` 为单元代号（如 C3D8R：8 节点线性六面体减缩积分带沙漏控制）或形状占位（UNKNOWN_TRI/UNKNOWN_QUAD/UNKNOWN_HEX/UNKNOWN_WEDGE/UNKNOWN_TET）；`elemLibrary`=STANDARD（默认）/EXPLICIT。
- **ElemType 单元控制参数**：Standard 侧有 `hourglassStiffness`、`bendingHourglass`、`drillingHourglass`、`viscosity`、`initialGapOpening`；Explicit 侧有 `kinematicSplit`（AVERAGE_STRAIN/ORTHOGONAL/CENTROID）、`distortionControl`+`lengthRatio`、`secondOrderAccuracy`、`hourglassControl`（RELAX_STIFFNESS/STIFFNESS/VISCOUS/ENHANCED/COMBINED，默认 ENHANCED）+`weightFactor`、体粘度 `linearBulkViscosity`/`quadraticBulkViscosity`。
- **elemDeletion / maxDegradation**：单元删除开关（DEFAULT/ON/OFF）与损伤最大退化度（默认 −1.0）。
- **particleConversion**：SPH 粒子转换（DEFAULT/OFF/TIME/STRAIN/STRESS），配 `particleConversionThreshold`、`particleConversionPPD`（每向粒子数，默认 1）、`particleConversionKernel`（CUBIC/QUADRATIC/QUINTIC）。
- **MeshNode / MeshElement**：节点/单元对象，经 part 或 part instance 以内部仓库索引访问（**索引不是 label**）；成员 `label`、`instanceName`、`coordinates`（节点）；`type`、`connectivity`（单元，connectivity 为内部节点索引——与 ODB 的 OdbMeshElement 用节点 label 不同）。
- **MeshStats**：网格统计，成员 numPointElems、numLineElems、numQuadElems、numTriElems、numHexElems、numWedgeElems、numTetElems、numPyramidElems、numNodes、numMeshedRegions。

## 命令与 API
- `ElemType(elemCode=..., elemLibrary=STANDARD, ...)` → ElemType 对象（配合 `setElementType` 使用）。
- MeshNode/MeshElement/MeshEdge/MeshFace 通用方法：
  - `getElementsByFeatureEdge(angle)` / `getNodesByFeatureEdge(angle)`：沿特征边（面角 ≤ angle 度）递归收集相邻单元/节点，返回对应 Array。
  - `getNodes()`：单元返回节点元组；`getElements()`：相邻单元 MeshElementArray。
  - `setValues(label=...)`：仅孤立网格（orphan mesh）部件可改 label，label 须非负且不与同部件其他节点/单元重复。
- MeshNodeArray/MeshElementArray/MeshEdgeArray/MeshFaceArray：序列容器，支持按索引/标签访问。
- `MesherOptions`：网格器选项（单元大小、算法等默认值控制）。
- Assembly/Part 的网格访问成员：`nodes`、`elements`、`elemType` 仓库等。

## 代码示例
```python
from mesh import ElemType
p = mdb.models['Model-1'].parts['Part-1']
elemType1 = ElemType(elemCode=C3D8R, elemLibrary=STANDARD)
elemType2 = ElemType(elemCode=C3D4, elemLibrary=STANDARD)
p.setElementType(regions=(p.cells, ), elemTypes=(elemType1, ))
# 遍历网格
for n in p.nodes:
    print(n.label, n.coordinates)
stats = p.getMeshStats()  # MeshStats：numNodes/numHexElems 等
print(stats.numTetElems)
# 沿特征边找相邻单元
e = p.elements[10]
neighbors = e.getElementsByFeatureEdge(angle=30.0)
```
- **说明**：演示 ElemType 创建与赋型、节点遍历、网格统计读取、按特征角查找相邻单元。

## 常见误区
- **索引 ≠ label**：MeshNode/MeshElement 通过仓库内部索引访问，与节点/单元 label 是两个体系；改 label 只限孤立网格。
- **connectivity 语义差异**：Part 网格的 connectivity 是内部节点索引；ODB 的 OdbMeshElement.connectivity 是节点 label。
- **单元控制参数适用范围**：沙漏/体粘度等参数各只适用于部分 Standard 或 Explicit 单元，乱设无效。

## 要点速记
1. 赋单元类型：ElemType + `setElementType(regions, elemTypes)`。
2. 遍历网格用 part.nodes / part.elements 序列。
3. 网格统计用 MeshStats 的 num*Elems/numNodes 成员。
4. 特征边展开查找：`getElementsByFeatureEdge(angle)`。
5. 孤立网格（orphan mesh）才能改 label；原生网格只读。

## 关联
- **ch047/ch048**：Odb 命令（OdbMeshNode/OdbMeshElement 的 label 语义对照）。
- **ch053**：Part 命令（setElementType、generateMesh 所在对象）。
- **外部概念**：单元库（STANDARD/EXPLICIT）、沙漏控制、SPH 粒子转换。
