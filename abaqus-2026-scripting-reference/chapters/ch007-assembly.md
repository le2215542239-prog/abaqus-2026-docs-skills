# Chapter 007: Python commands / Assembly commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Assembly object、ConnectorOrientation object、Feature object、PartInstance object、ModelInstance object、Model object

## 核心要点
本章覆盖装配级操作：rootAssembly 的实例创建/定位/布尔运算、特征管理、质量属性查询、CAD 导入导出，以及 ConnectorOrientation 的创建。编写自动装配、实例阵列、装配级质量检查脚本时查阅。

## 关键概念
- **Assembly**：Part 实例的容器，无构造器；Model 创建时自动生成 `mdb.models[name].rootAssembly`。`import assembly`。
- **PartInstance**：`rootAssembly.instances[name]` / `allInstances[name]`；`dependent`=OFF（默认）为独立实例（网格在实例级），ON 为非独立实例（网格在 part 级）。
- **ModelInstance**：把一个 Model 实例化进另一 Model 的 rootAssembly（`Instance(name, model, autoOffset=OFF)`）。
- **位置约束特征（Position constraint）**：Coaxial、FaceToFace 等移动实例并生成 Feature；`ConvertConstraints()` 可转成绝对位置。
- **ConnectorOrientation**：为连接器的两个连接点分别指定局部坐标系与附加旋转。

## 命令与 API

### Assembly（mdb.models[name].rootAssembly）常用方法
- 实例管理：`Instance(...)`（见下）、`makeDependent(...)`、`makeIndependent(...)`、`unlinkInstances(...)`（链接子实例转普通实例）、`excludeFromSimulation(...)`
- 定位：`translate(...)`、`rotate(...)`
- 特征：`deleteFeatures(...)`/`deleteAllFeatures()`、`suppressFeatures(...)`、`resumeFeatures(...)`/`resumeAllFeatures()`/`resumeLastSetFeatures()`、`featurelistInfo()`、`regenerate()`、`backup()`/`restore()`、`lock()`/`unlock()`、`queryCachedStates()`、`regenerationWarnings()`
- 查询：`getMassProperties(...)`、`getAngle(...)`、`getCoordinates(...)`、`getDistance(...)`、`getFacesAndVerticesOfAttachmentLines(...)`、`getSurfaceSections(...)`
- CAD 导入：`importEafFile`、`importParasolidFile`、`importCatiaV5File`、`importEnfFile`、`importIdeasFile`、`importProEFile`（均可选导入指定实例及其 part）；导出 `writeAcisFile(...)`（SAT/ASAT）、`writeCADParameters(...)`
- 缓存：`clearGeometryCache()`、`saveGeometryCache()`；其他：`setMeshNumberingControl(...)`、`copyMeshPattern(...)`、`smoothNodes(...)`、`printAssignedSections()`、`printConnectorOrientations()`、`projectReferencesOntoSketch(...)`
（多数方法的必填/可选参数细节在提取文本中缺失，用时回查原页面。）

### getMassProperties 返回值（Dictionary 键）
`area`、`areaCentroid`、`volume`、`volumeCentroid`、`massFromMassPerUnitSurfaceArea`、`mass`（总质量）、`centerOfMass`、`momentOfInertia`（六元组，绕质心或指定点）、`warnings`。仅支持 beams、trusses、shells、solids、point mass、nonstructural mass 与 rotary inertia 单元。常见 warnings：UNSUPPORTED_ENTITIES、MISSING_THICKNESS/ZERO_THICKNESS、MISSING_DENSITY/ZERO_DENSITY/UNSUPPORTED_DENSITY、MISSING_MATERIAL_DEFINITION、SHELL_OFFSETS（不计壳偏置）、SMEARED_PROPERTIES（复合材料铺层密度沿厚度平均，质心/惯量略不准）、MISSING_SECTION_DEFINITION、MISSING_BEAM_ORIENTATIONS、UNSUPPORTED_BEAM_PROFILES（仅支持 Box/Pipe/Circular/Rectangular/Hexagonal/Trapezoidal/I/L/T/Arbitrary/Tapered）、TAPERED_BEAM_MI 等。

### 实例创建与阵列
- `Instance(name, part, autoOffset=OFF, dependent=OFF)`；Model 实例化用 `Instance(name, model, autoOffset=OFF)`
- `InstanceFromBooleanMerge(name, instances, keepIntersections=False, originalInstances=SUPPRESS, domain=GEOMETRY, mergeNodes=BOUNDARY_ONLY, nodeMergingTolerance=1e-6, removeDuplicateElements=True)`；domain ∈ GEOMETRY/MESH/BOTH；mergeNodes ∈ BOUNDARY_ONLY/ALL/NONE（仅 MESH）；`originalInstances` ∈ SUPPRESS/DELETE
- `InstanceFromBooleanCut(name, instanceToBeCut, cuttingInstances, originalInstances=SUPPRESS)`
- `LinearInstancePattern(instanceList, number1, spacing1, number2, spacing2, direction1=(1,0,0), direction2=(0,1,0))`：number 含原始实例；返回 PartInstance 序列
- `RadialInstancePattern(instanceList, number, totalAngle, point=(0,0,0), axis=(0,0,1))`：totalAngle −360°…360°；±360° 时末位置不放副本（与原始重叠）；正角为逆时针

### 位置约束 Feature（rootAssembly 方法，均返回 Feature）
- `Coaxial(movableAxis, fixedAxis, flip)`：柱/锥面同轴
- `FaceToFace(movablePlane, fixedPlane, flip, clearance)`；`ParallelFace`、`ParallelEdge`、`EdgeToEdge(movableAxis, fixedAxis, flip, clearance)`、`CoincidentPoint(movablePoint, fixedPoint)`、`ParallelCsys(movableCsys, fixedCsys)`
- `AttachmentLines(name, points, sourceFaces, sourceElementFaces, targetFaces, targetElementFaces, projectionMethod=PROJECT_BY_PROXIMITY, …, sourceToTargetProjMethod=PROJECT_BY_NUMBER, numProjections, projectionDistance, flipSourceToTargetDirection, setName)`：在源/目标面间生成附着线
- `Contact(...)`/`translateTo(movableList, fixedList, direction, clearance, vector=…)`：沿方向平移到接触；给 vector 则直接平移不求解

### PartInstance 其他方法与成员
- `checkGeometry(detailed=OFF, level=20)`：level 20–70，越大报告的错误越不重要；**dependent 实例不能以默认 level 调用**（应对 Part 调用）
- `replace(instanceOf, applyConstraints=True)`；`ConvertConstraints()`；`getPosition()`、`getRotation()`（旋转点、轴、角度）、`getTranslation()`；`rotateAboutAxis(axisPoint, axisDirection, angle)`；`translate(vector)`
- 成员：`analysisType`（DEFORMABLE_BODY/EULERIAN/DISCRETE_RIGID_SURFACE/ANALYTIC_RIGID_SURFACE）、`cells/edges/faces/vertices`（*Array）、`elements/nodes/elementFaces/elementEdges`、`sets/surfaces/skins/stringers/referencePoints/datums`、`dependent`、`excludedFromSimulation`、`geometryValidity`（可强制设 ON 对无效几何做特征/网格操作，但不保证成功）、`referenceNode`（仅刚体类型）、`part/partName/name`
- `elemEdges`/`elemFaces` 仓库键：elemFaces 键 = i*8+j（i 元素、j 面，零基）；elemEdges 键 = i*32+j*4+k

### ConnectorOrientation(region, localCsys1=None, axis1=AXIS_1, angle1=0.0, orient2sameAs1=ON, localCsys2=None, axis2=AXIS_1, angle2=0.0)
路径：`mdb.models[name].rootAssembly.ConnectorOrientation` / `session.odbs[name].rootAssembly.ConnectorOrientation`；localCsys 为 DatumCsys 或 None（全局系）；orient2sameAs1=ON 时第二连接点沿用第一点设置。

### Model 级（simaker-c-modelasmpyc）
- `linkInstances(instancesMap)`：把 PartInstance 链接到指定模型的对应实例；全部实例被链接时 Part 一并链接，否则新建 linked child Part。返回警告/错误字符串列表
- `convertReversedSketches` 所在的转换方法（把 Abaqus 6.5 及更早草图转为 ConstrainedSketch）：`regenerate=True`、`convertReversedSketches=True`，返回警告/错误列表（方法名在提取文本中缺失）

## 常见误区
- **对 dependent 实例直接 checkGeometry**：会抛异常；dependent 实例几何不可改，应对其 Part 检查。
- **忘记 regenerate**：修改 part 后装配不会自动更新，需 `rootAssembly.regenerate()`；regenerate 失败用 `restore()` 回滚再修。
- **布尔合并后期望保留原实例**：`originalInstances` 默认 SUPPRESS，要删除须显式 DELETE。
- **阵列 number 理解错误**：Linear/RadialInstancePattern 的 number 包含原始实例本身。

## 要点速记
1. 装配操作都挂在 `mdb.models[name].rootAssembly` 下。
2. 网格放实例级用 dependent=OFF；多实例共享网格用 dependent=ON。
3. 质量查询用 `getMassProperties`，务必检查返回的 `warnings`。
4. 大批量复制实例用 Linear/RadialInstancePattern，不要循环 Instance+translate。
5. 连接器方向用 ConnectorOrientation；同向时保持 orient2sameAs1=ON。
6. 长装配脚本用 `lock()`/`unlock()` 暂缓再生成提升性能。

## 关联
- **ch008**：Face/Edge/Cell/Vertex 等几何实体对象。
- **ch014**：Connector 行为对象；ConnectorOrientation 作用于连接器。
- **ch017**：`localCsys` 引用的 DatumCsys。
- **外部概念**：dependent vs independent 实例、linked instance（模型间链接）。
