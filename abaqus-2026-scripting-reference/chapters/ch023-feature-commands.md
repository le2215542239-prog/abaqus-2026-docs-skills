# Chapter 023: Python commands / Feature commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Feature object / FeatureOptions object

## 核心要点
本章覆盖 Feature 对象（part/assembly 的全部几何特征创建方法：attachment points、datum、partition、wire、reference point）与 FeatureOptions（再生控制）。Feature 通过 `mdb.models[name].parts[name].features[name]` / `rootAssembly.features[name]` 访问。做参数化几何建模与特征管理时查本章。

## 关键概念
- **Feature**：几何特征对象；成员 `name`（仓库键）、`id`（Int）。访问 `features[name]` 或 `featuresById[i]`。
- **suppress/resume**：特征抑制相当于临时移除，再生时保持抑制；抑制父特征连带子特征；base feature 不可抑制。
- **backup/restore**：`restore()` 把特征参数恢复到 `backup` 时的值。
- **FeatureOptions**：`setValues(checkSelfIntersection=ON, autoCaching=ON, maxCachedStates=5)`，控制再生时自相交检查与几何状态缓存。

## 命令与 API

### Attachment Points（Path：parts[name]. / rootAssembly.）
- `AttachmentPoints(name, points, projectionMethod=PROJECT_BY_PROXIMITY, projectOnFaces=..., projectOnElementFaces=..., projectionDirStartPt=..., projectionDirEndPt=..., setName=...)`：points 为点元组（Vertex/Datum/ReferencePoint/AttachmentPoint/orphan mesh Node/InterestingPoint/坐标三元组）；projectionMethod 取 PROJECT_BY_PROXIMITY/PROJECT_BY_DIRECTION。
- `AttachmentPointsAlongDirection(name, startPoint, pointCreationMethod, endPoint=..., direction=..., spacing=..., numPtsAlongDir=..., numPtsBetweenPts=..., createPtAtStartPt=True, createPtAtEndPt=True, flipDirection=..., ...)`：pointCreationMethod 取 AUTO_FIT/NUM_PTS_ALONG_DIR/NUM_PTS_BETWEEN_PTS；direction 用直边或 datum axis。
- `AttachmentPointsOffsetFromEdges(name, edges, startPoint=..., flipDirection=..., pointCreationMethod=BY_NUMBER|BY_SPACING, numberOfPoints=..., spacingBetweenPoints=..., offsetFromStartPoint=0.0, offsetFromEndPoint=0.0, spacingMethod=AUTO_FIT_PTS|SPECIFY_NUM_PTS, patterningMethod=PATTERN_ORTHOGONALLY|PATTERN_ALONG_DIRECTION, referenceFace=..., offsetFromEdges=..., numberOfRows=1, spacingBetweenRows=..., ...)`：沿连接边链偏移布点，可成多行 pattern。

### Datum 创建（返回 Feature 对象，同时生成 DatumXxx）
| 方法 | 必需参数 | 说明 |
|---|---|---|
| `DatumAxisByCylFace(face)` | 圆柱/圆锥面 | 沿轴 |
| `DatumAxisByNormalToPlane(plane, point)` | 平面+点 | 法向过点 |
| `DatumAxisByParToEdge(edge, point)` | 边+点 | 平行边过点 |
| `DatumAxisByPrincipalAxis(principalAxis)` | XAXIS/YAXIS/ZAXIS | 主轴 |
| `DatumAxisByRotation(line, axis, angle)`（3D）/ `(line, point, angle)`（2D） | 线、轴/点、角度 | 旋转生成 |
| `DatumAxisByThreePoint(point1, point2, point3)` | 三点 | 过圆心法向 |
| `DatumAxisByThruEdge(edge)` | 直边 | 沿边 |
| `DatumAxisByTwoPlane(plane1, plane2)` | 两平面 | 交线 |
| `DatumAxisByTwoPoint(point1, point2)` | 两点 | 连线 |
| `DatumCsysByDefault(coordSysType, name=...)` | CARTESIAN/CYLINDRICAL/SPHERICAL | 原点默认坐标系 |
| `DatumCsysByOffset(coordSysType, datumCoordSys, vector 或 point, name=...)` | 类型+基准系+偏移（vector 与 point 互斥必选其一） | 平移原点 |
| `DatumCsysByThreePoints(coordSysType, origin, point1|line1, point2|line2, name=...)` | 原点 + X 轴点/线 + XY 面点/线（各互斥二选一） | 三点/线定系 |
| `DatumCsysByTwoLines(coordSysType, line1, line2, name=...)` | 两条正交线 | 交点为原点 |
| `DatumPlaneByPrincipalPlane(principalPlane, offset)` | XYPLANE/YZPLANE/XZPLANE + 偏移 | 主平面 |
| `DatumPlaneByOffset(plane, flip, offset)` 或 `(plane, point)` | 平面+翻转(SIDE1/SIDE2)+偏移 或 平面+点 | 偏移/过点 |
| `DatumPlaneByRotation(plane, axis, angle)` | 平面、轴、角 | 旋转 |
| `DatumPlaneByThreePoints(p1, p2, p3)` | 三点 | 三点定面 |
| `DatumPlaneByLinePoint(line, point)` | 线+线外点 | 线点定面 |
| `DatumPlaneByPointNormal(point, normal)` | 点+法向 | 点法式 |
| `DatumPlaneByTwoPoint(point1, point2)` | 两点 | 中垂面 |
| `DatumPointByCoordinate(coords)` | (x,y,z) | 坐标点 |
| `DatumPointByOffset(point, vector)` | 点+向量 | 偏移点 |
| `DatumPointByMidPoint(p1, p2)` | 两点 | 中点 |
| `DatumPointByOnFace(face, edge1, offset1, edge2, offset2)` | 面+两边偏移 | 面上点 |
| `DatumPointByEdgeParam(edge, parameter)` | 边+参数 0–1 | 边上参数点 |
| `DatumPointByProjOnEdge(point, edge)` | 点+边 | 投影到边 |
| `DatumPointByProjOnFace(point, face)` | 点+面（仅 Face/ datum plane） | 投影到面 |

### Partition（分割）
- Cell：`PartitionCellByDatumPlane(cells, datumPlane)`、`PartitionCellByExtendFace(cells, extendFace)`（平面/圆柱/圆锥/球面）、`PartitionCellByExtrudeEdge(cells, edges, line, sense=FORWARD|REVERSE)`（边须共面、连续链、同实例；line 垂直于边面）、`PartitionCellByPatchNCorners(cell, cornerPoints)`（3–5 角点）、`PartitionCellByPatchNEdges(cell, edges)`（闭环）、`PartitionCellByPlaneNormalToEdge(cells, edge, point)`、`PartitionCellByPlanePointNormal(cells, point, normal)`、`PartitionCellByPlaneThreePoints(cells, ...)`、`PartitionCellBySweepEdge(cells, edges, sweepPath)`。
- Edge：`PartitionEdgeByDatumPlane(edges, datumPlane)`、`PartitionEdgeByParam(edges, parameter)`（0–1）、`PartitionEdgeByPoint(edge, point)`。
- Face：`PartitionFaceByAuto(face)`（自动分为可结构网格区域）、`PartitionFaceByCurvedPathEdgeParams(face, edge1, parameter1, edge2, parameter2)`、`PartitionFaceByCurvedPathEdgePoints(face, edge1, point1, edge2, point2)`、`PartitionFaceByDatumPlane(faces, datumPlane)`、`PartitionFaceByExtendFace(faces, extendFace)`、`PartitionFaceByIntersectFace(faces, cuttingFaces)`、`PartitionFaceByProjectingEdges(faces, edges, extendEdges=False)`、`PartitionFaceByShortestPath(faces, ...)`、草图系：`PartitionFaceBySketch(faces, sketch, sketchUpEdge=..., sketchOrientation=RIGHT)`、`PartitionFaceBySketchDistance(faces, sketchPlane, sketchPlaneSide, sketchUpEdge, sketch, distance)`、`PartitionFaceBySketchRefPoint(..., point)`、`PartitionFaceBySketchThruAll(faces, sketchPlane, sketchPlaneSide, sketchUpEdge, sketch)`；sketchOrientation 取 RIGHT/LEFT/TOP/BOTTOM。

### 其他特征方法
- `ReferencePoint(point, instanceName=...)`：创建参考点。
- `WirePolyLine(points, mergeType=IMPRINT, meshable=ON)`：点对元组连线；mergeType 取 MERGE/IMPRINT/SEPARATE；装配层点不能用坐标；点可为 NONE 生成零长线（connector 用）。
- `RemoveWireEdges(wireEdgeList)`：删除 wire 边。
- `MakeSketchTransform(...)`：生成 sketch→part 的 4x3 Transform。
- 特征操作：`isSuppressed()`、`suppress()`、`resume()`、`restore()`、`setValues(parameter/parameter1/parameter2/sketch/distance)`（修改 partition 参数）。

## 代码示例
```python
p = mdb.models['Model-1'].parts['Part-1']
# 基准坐标系：三点定系
f = p.DatumCsysByThreePoints(CARTESIAN,
        origin=p.vertices[0],
        point1=p.vertices[1],
        point2=p.vertices[2], name='csys-1')
# 用 datum plane 分割 cell
p.PartitionCellByDatumPlane(cells=p.cells,
        datumPlane=p.datums[f.id])
# 抑制与恢复
p.features['Partition-1'].suppress()
p.features['Partition-1'].resume()
```
- **说明**：演示 datum 坐标系创建、按 datum plane 分割 cell，以及特征抑制/恢复。特征通过 `features[name]` 访问。

## 常见误区
- **suppress 父特征**：会连带抑制全部子特征；resume 子特征会自动 resume 其父特征。
- **装配层 WirePolyLine 用坐标**：装配层点只能是 Vertex/ReferencePoint/orphan mesh Node，不能用坐标元组。
- **互斥参数同时给**：DatumCsysByOffset 的 vector/point、DatumCsysByThreePoints 的 point1/line1、point2/line2 均互斥。
- **DatumPointByProjOnFace 用其他平面类型**：只支持 Face 或 datum plane。

## 要点速记
1. 特征创建方法返回 Feature 对象，datum 实体经 `datums[feature.id]` 获取。
2. partition 参数可用特征 `setValues` 事后修改。
3. suppress 是再生安全的临时移除，base feature 除外。
4. attachment points 支持投影到几何面或 orphan 单元面。
5. FeatureOptions 控制自相交检查与缓存，默认全开。

## 关联
- **ch017**：Datum 命令（DatumAxis/DatumCsys/DatumPlane/DatumPoint 对象）。
- **ch008**：Basic geometry（Cell/Edge/Face/Vertex/Transform）。
- **ch007**：Assembly 命令（装配层特征）。
- **外部概念**：参数化特征树、再生（regenerate）。
