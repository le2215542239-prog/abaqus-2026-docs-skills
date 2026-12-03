# Chapter 047: Python commands / Odb commands（1/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Odb、AnalyticSurface、AnalyticSurfaceSegment、BeamOrientation、FieldBulkData、FieldLocation、FieldOutput、FieldValue、HistoryOutput、HistoryPoint、HistoryRegion、JobData、OdbAssembly、OdbDatumCsys、OdbFrame、OdbInstance、OdbLoadCase、OdbMeshElementArray、OdbMeshElement、OdbMeshNodeArray、OdbMeshNode、OdbPart、OdbPretensionSection、OdbRigidBody、OdbSequenceAnalyticSurfaceSegment

## 核心要点
Odb 命令第 1 块，覆盖输出数据库对象模型核心：Odb 顶层对象、场输出（FieldOutput/FieldValue/FieldBulkData/FieldLocation）、历史输出（HistoryRegion/HistoryOutput）、装配与实例（OdbAssembly/OdbInstance/OdbPart）、网格实体（OdbMeshNode/OdbMeshElement）。读写 .odb、提取场/历史数据时查阅本章。

## 关键概念
- **Odb**：输出数据库对象；`session.odbs[name]`。成员 `isReadOnly`（只读标志）、`steps`、`rootAssembly`、`materials`、`sectionCategories`、`userData`、`jobData` 等。
- **Odb.getFrame(frameValue, match=)**：按总时间/频率取帧；`match`=CLOSEST（默认，恰好居中时取后一帧）/BEFORE/AFTER/EXACT（不存在则抛异常）。不插值；不适用于混合域 step 或载荷工况数据。
- **Odb.update()**：分析进行中把新写入的 step/frame 补进内存 Odb；返回 Boolean 表示是否有新增。
- **FieldOutput(name, description, type, ...)**：场输出；`type`=SCALAR/VECTOR/TENSOR_3D_FULL/TENSOR_3D_PLANAR/TENSOR_3D_SURFACE/TENSOR_2D_PLANAR/TENSOR_2D_SURFACE；`componentLabels`（默认张量加 '11'..'23' 后缀、矢量加 '1'..'3'）；`validInvariants`（MAGNITUDE/MISES/TRESCA/PRESS/INV3/MAX_PRINCIPAL/MID_PRINCIPAL/MIN_PRINCIPAL/MAX_INPLANE_PRINCIPAL/MIN_INPLANE_PRINCIPAL/OUTOFPLANE_PRINCIPAL）；`isEngineeringTensor=ON` 时按应变类量处理（不变量计算中非对角分量减半）。成员：`values`（FieldValueArray）、`locations`、`dim`/`dim2`、`isComplex`。
- **FieldOutput.addData(position, instance, labels, data, sectionPoint=, localCoordSystem=)**：写场数据；`position`=NODAL/INTEGRATION_POINT/ELEMENT_NODAL/CENTROID/ELEMENT_FACE_INTEGRATION_POINT/SURFACE_INTEGRATION_POINT；也有按 OdbSet 的变体（set 内实体必须来自单一实例，否则 odbException）。壳/梁不写 sectionPoint 会导致可视化模块无法选截面点。localCoordSystem 为 3×3 方向余弦矩阵（仅 TENSOR/VECTOR），存库前会转置。
- **getSubset(region/position/elementType/localCoordSystem)**：提取子集场；ELEMENT_NODAL/CENTROID 缺数据时从 INTEGRATION_POINT 外推，`readOnly` 控制外推结果是否写库（默认 OFF）。
- **getScalarField(invariant= 或 componentLabel=)**：取不变量/分量生成标量场（只处理实部，忽略共轭数据）。
- **getTransformedField / getConnectorFieldXformedToNodeA**：按 DatumCsys 变换矢量/张量场；连接器场变换到节点 A 坐标系（Axial/Link/SlipRing/RadialThrust 等需 deformationField）。
- **FieldBulkData**：块数据对象；成员 position（含 ELEMENT_FACE）、type、instance、sectionPoint、elementLabels、nodeLabels、componentLabels、integrationPoints、data/conjugateData（双精度数据会抛异常）、mises（validInvariants 含 MISES 时有效）、localCoordSystem（四元数，顺序与 Rotation variables 相反；连接器输出为局部→全局）。
- **HistoryOutput(name, description, type)**：历史输出，目前仅 SCALAR；位于 `session.odbs[name].steps[name].historyRegions[name]`。
- **OdbInstance.assignMaterialOrientation / assignRebarOrientation**：给实例区域赋材料/钢筋方向（OdbDatumCsys 或 None=全局；axis=AXIS_1/2/3；angle；stackDirection=STACK_1/2/3/STACK_ORIENTATION）。
- **OdbAssembly**：含质量属性查询方法（仅梁/桁架/壳等；不处理壳偏移、加强筋、非结构质量实体、部分梁截面）。

## 代码示例
```python
from odbAccess import openOdb
odb = openOdb(path='Job-1.odb')
frame = odb.steps['Step-1'].frames[-1]
s = frame.fieldOutputs['S']
mises = s.getScalarField(invariant=MISES)
sub = s.getSubset(region=odb.rootAssembly.instances['PART-1-1'])
for v in sub.values:
    print(v.elementLabel, v.mises)
odb.close()
```
- **说明**：演示打开 Odb、取末帧应力场、提取 Mises 不变量、按实例子集化并遍历 FieldValue。

## 常见误区
- **addData 顺序**：labels 与 data 必须同序，且建议升序；单元节点/积分点/截面点顺序遵循 Abaqus Elements Guide 约定。
- **复数场**：写复数场必须同时提供 conjugateData（虚部）；不变量与变换只作用实部。
- **update() 范围**：只补新 step（以及新 frame）；不刷新已有数据。
- **save() 只读异常**：只读打开的库调 save 报 `OdbError: Database save failed...read-only`。

## 要点速记
1. 读 Odb 标准路径：steps → frames → fieldOutputs → values。
2. 帧定位用 getFrame(frameValue, match=...)，不做帧间插值。
3. 分析中尾随读取用 update() 增量刷新。
4. 写壳/梁场数据务必给 sectionPoint，否则可视化无法选点。
5. connectivity：OdbMeshElement 用节点 label（与 ch044 Part 网格的内部索引相反）。

## 关联
- **ch048**：Odb 命令第 2 块（OdbSet、OdbStep、SectionPoint、UserData、ScratchOdb 及 Odb 读写命令）。
- **ch049**：Odb Display 命令（可视化侧）。
- **外部概念**：.sim 数据库、场输出位置语义（积分点/外推）、工程应变约定。
