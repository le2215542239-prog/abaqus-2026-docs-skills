# Chapter 083: C++ commands / Odb commands（1/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Odb object、AnalyticSurface、AnalyticSurfaceSegment、BeamOrientation、FieldBulkData、FieldLocation、FieldOutput、FieldValue、HistoryOutput、HistoryPoint、HistoryRegion、JobData、OdbAssembly、OdbDatumCsys、OdbFrame、OdbInstance、OdbLoadCase、OdbMeshElement、OdbMeshNode、OdbPart、OdbPretensionSection、OdbRigidBody、OdbSequenceAnalyticSurfaceSegment、OdbSet、OdbStep

## 核心要点
ODB C++ 命令第 1/2 部分：输出数据库的对象模型——Odb → Step → Frame → FieldOutput/HistoryRegion 的结果层级，以及装配、实例、集、网格节点/单元等模型数据对象。写 C++ 后处理程序遍历或创建 ODB 时查阅。

## 关键概念
- **结果层级**：`odb.steps()[name].frames(i).fieldOutputs()[name].values(i)`；历史量 `odb.steps()[name].historyRegions()[name].historyOutputs()[name]`。
- **FieldOutput**：`FieldOutput(name, description, type, componentLabels, validInvariants, isEngineeringTensor)`；type 为 odb_Enum::SCALAR/VECTOR/TENSOR_3D_FULL/TENSOR_3D_PLANAR/TENSOR_3D_SURFACE/TENSOR_2D_PLANAR/TENSOR_2D_SURFACE；description 中禁止用冒号。
- **FieldValue**：单点结果，成员含 data/dataDouble、conjugateData（复数）、localCoordSystem、mises/tresca/press/maxPrincipal 等不变量只读成员。
- **位置枚举** `odb_Enum::odb_ResultPositionEnum`：NODAL、INTEGRATION_POINT、ELEMENT_NODAL、ELEMENT_FACE、CENTROID。
- **FieldBulkData**：批量数据块（elementLabels/nodeLabels/faces + data 数组），高效写大场。
- **OdbStep**：`Step(name, description, domain, timePeriod, previousStepName, procedure, totalTime)`；domain=TIME/FREQUENCY/ARC_LENGTH/MODAL；domain=TIME 时 timePeriod 必需；previousStepName='Initial' 插到最前。
- **OdbFrame**：`Frame(incrementNumber, frameValue, description)`；frameValue 含义随 domain（时间/频率/模态）。
- **Odb.getFrame(frameValue, match=CLOSEST/BEFORE/AFTER/EXACT)**：按值取帧，不插值；EXACT 无匹配则抛异常；混合 domain 或含 load case 的 Odb 不适用。

## 命令与 API

| 对象 | 创建路径/原型要点 |
| --- | --- |
| OdbPart | `odb.Part(name, embeddedSpace=THREE_D/TWO_D_PLANAR/AXISYMMETRIC, type=DEFORMABLE_BODY/ANALYTIC_RIGID_SURFACE)`；`addNodes(labels, coordinates, nodeSetName)`；`addElements(labels, connectivity, type, elementSetName, sectionCategory)` |
| OdbInstance | `odb.rootAssembly().Instance(name, object, localCoordSystem)`；localCoordSystem 前 3 行为局部轴上点、第 4 行为平移 |
| OdbAssembly | 无构造函数，随 Odb 自动创建；含 ConnectorOrientation 等方法 |
| OdbSet | 成员 name/instanceNames/nodes/elements/faces；装配级集用 instanceNames 命名空间 |
| OdbDatumCsys | `odb.rootAssembly().DatumCsysByThreePoints(name, type=CARTESIAN/CYLINDRICAL/SPHERICAL, origin, point1, point2)` |
| HistoryRegion | `odb.steps()[name].HistoryRegion(name, description, point, loadCase)` |
| HistoryPoint | 节点版 `HistoryPoint(node)`；单元版 `HistoryPoint(element, ipNumber=0, sectionPoint, face, node)` |
| HistoryOutput | 挂 historyRegions()[name] 下；目前仅支持 SCALAR |
| OdbLoadCase | `odb.steps()[name].LoadCase(name)` |
| OdbMeshNode | 成员 label、coordinates（float 指针） |
| OdbMeshElement | `getNormal(faceIndex, stepName=..., frameValue=..., match=...)`：壳 faceIndex=0，实体 0–5 |
| OdbRigidBody | 成员 position=INPUT/CENTER_OF_MASS、isothermal、referenceNode、elements、tieNodes、pinNodes、analyticSurface |
| OdbPretensionSection | 成员 node/element/surface/normal |
| AnalyticSurface | 成员 name、type=SEGMENTS/CYLINDER/REVOLUTION、filletRadius、segments、localCoordData |
| AnalyticSurfaceSegment | type=START/LINE/CIRCLE/PARABOLA；CIRCLE 两行=终点+圆心，PARABOLA=中点+终点 |
| BeamOrientation | method=N1_COSINES/CSYS/VECT；region + vector（方向余弦） |
| JobData | 只读：analysisCode=ABAQUS_STANDARD/ABAQUS_EXPLICIT、precision（当前仅 SINGLE_PRECISION）、version、productAddOns（AQUA/DESIGN/BIORID/CEL/SOLITER/CAVPARALLEL）等 |

## 代码示例
```cpp
// 新建 ODB：step → frame → fieldOutput
odb_Odb& odb = /* 由 Odb 构造函数创建 */;
odb_Step& step = odb.Step("Step-1", "static", odb_Enum::TIME, 1.0);
odb_Frame& frame = step.Frame(0, 0.0, "base frame");
odb_FieldOutput& fo = frame.FieldOutput("S", "Stress",
        odb_Enum::TENSOR_3D_FULL);
// 按时间取帧（不插值）
odb_Frame f = odb.getFrame(0.5, odb_Enum::CLOSEST);
```
- **说明**：演示 ODB 结果对象的创建链与 getFrame 的 match 语义。

## 常见误区
- **getFrame 指望插值**：它只返回已有帧，帧间不插值；半值时取后一帧。
- **FieldOutput 的 description 含冒号**：文档明确禁止。
- **componentLabels 长度与 type 不符**：序列长度必须匹配分量数。
- **OdbMeshElement.getNormal 不给 stepName/frameValue**：二者须同时提供，否则 OdbError。
- **previousStepName 误用**：给非末步名会重排既有步骤的 previousStepName 链。

## 要点速记
1. 背下结果路径：`steps → frames → fieldOutputs → values`。
2. 建 ODB 的顺序：Part → addNodes/addElements → Instance → Step → Frame → FieldOutput。
3. 大批量场数据优先用 FieldBulkData 而非逐值 FieldValue。
4. 帧查找用 match=CLOSEST，严格匹配用 EXACT 并捕获异常。
5. 张量类型分清 TENSOR_3D_FULL 与 PLANAR/SURFACE 变体。

## 关联
- **ch084（Odb commands 2/2）**：openOdb 等顶层命令与 UserData/XYData。
- **ch087（Infrastructure commands）**：odb_Sequence*、odb_Enum 基础类型。
- **外部概念**：Abaqus ODB 文件结构、场输出/历史输出概念。
