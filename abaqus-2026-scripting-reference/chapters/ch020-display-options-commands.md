# Chapter 020: Python commands / Display Options commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：AssemblyDisplayOptions / BCDisplayOptions / ConstraintDisplayOptions / EngineeringFeatureDisplayOptions / PredefinedFieldDisplayOptions / GeometryDisplayOptions / GeometricRestrictionDisplayOptions / GraphicsInfo / GraphicsOptions / InteractionDisplayOptions / Light / LightOptions / LoadDisplayOptions / MeshDisplayOptions / OptimizationTaskDisplayOptions / PartDisplayOptions / StopConditionDisplayOptions / SymbolDisplayOptions / ViewportAnnotationOptions

## 核心要点
本章覆盖 Abaqus/CAE 视口与符号显示的全部 options 对象：装配/部件渲染、BC/载荷/约束/相互作用符号开关、网格显示、图形硬件选项、光照以及视口标注。每个对象都通过 `setValues(...)` 修改。写后处理或截图脚本、调显示细节时查本章。

## 关键概念
- **DisplayOptions 对象族**：挂在 `session.viewports[name]` 下的只读属性（如 `assemblyDisplay`、`partDisplay`、`viewportAnnotationOptions`），只能通过其 `setValues` 修改。
- **renderStyle**：WIREFRAME / HIDDEN / SHADED（装配另有 FILLED）控制渲染模式。
- **GraphicsOptions**：全局图形硬件配置（驱动、双缓冲、显示列表、背景等），部分项只能在启动 CAE 时生效。
- **GraphicsInfo**：只读对象，报告 OpenGL/GLX 版本、vendor、renderer。
- **Light / LightOptions**：光照模型与单灯光源配置。
- **ViewportAnnotationOptions**：triad、legend、title、state 四类标注的位置/字体/颜色。

## 命令与 API

所有对象统一接口：`obj.setValues(...)`，无必需参数，全部关键字可选，返回 None。

### AssemblyDisplayOptions.setValues 主要参数
| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| visibleInstances | 字符串序列 | 空 | 视口中可见的 part instance 名 |
| step | String | "Initial" | 显示哪个分析步的对象 |
| renderStyle | SymbolicConstant | WIREFRAME | WIREFRAME/HIDDEN/SHADED/FILLED |
| mesh / loads / bcs / interactions / constraints / connectors | Boolean | OFF | 各类实体显隐开关 |
| cnxEndPoints / cnxLocalAxes / cnxTypeLabels / cnxTagDisplay | Boolean | ON/ON/ON/OFF | connector 子项（需 connectors=ON） |
| predefinedFields / engineeringFeatures / optimizationTasks / geometricRestrictions / stopConditions | Boolean | OFF | 其余实体开关 |
| visibleDisplayGroups | DisplayGroup 序列 | 空 | 最多 1 个 DisplayGroup |
| renderBeamProfiles | Boolean | OFF | 渲染梁截面 |
| beamScaleFactor | Float | 1.0 | 梁截面缩放（>0） |

### PartDisplayOptions.setValues
`renderStyle`（WIREFRAME/HIDDEN/SHADED）、`visibleDisplayGroups`、`engineeringFeatures`、`renderBeamProfiles`、`beamScaleFactor`。

### BCDisplayOptions.setValues（全部 Boolean，默认 ON）
`displacement, velocity, acceleration, symmetry, antiSymmetry, temperature, porePressure, fluidCavityPressure, acousticPressure, electricPotential, concentration, encastre, pinned`。

### LoadDisplayOptions.setValues（全部 Boolean，默认 ON）
`concentratedForce, moment, pressure, pipePressure, bodyForce, lineLoad, gravity, boltLoad, pegLoad, connectorForce, connectorMoment, inertiaRelief, rotationalIntertiaLoad, coriolisForce, bodyHeatFlux, surfaceHeatFlux, concentratedHeatFlux, concentratedPoreFluid, surfacePoreFluid, hydroFluidFlow, concentratedCharge` 等。

### ConstraintDisplayOptions / InteractionDisplayOptions / EngineeringFeatureDisplayOptions / PredefinedFieldDisplayOptions
- 约束：`constraintEquation, tieConstraint, rigidBodyConstraint, displayBodyConstraint, couplingConstrain`。
- 相互作用：`surfaceContact, selfContact, elasticFoundation, actuatorSensor, radiationAmbient, filmCondition, concentratedRadiationToAmbient, concentratedFilmCondition`。
- 工程特征：`pointMassInertia, nonstructuralMass, heatCapacitance, contourIntegral, springToGround, twoPointSpring`。
- 预定义场：`temperatureField, velocityField, generalField, stressField, hardeningField`。

### GeometryDisplayOptions.setValues
`geometryEdgesInShaded (ON)`、`geometryHiddenEdges (OFF)`、`geometrySilhouetteEdges (ON)`、`datumAxes / datumCoordSystems / datumPlanes (ON)`、`referencePointLabels / referencePointSymbols (ON)`、`referenceRepresentation (OFF)`、`referenceRepTranslucency (ON)`。

### MeshDisplayOptions.setValues
- `nodeLabels / elementLabels`：Boolean，默认 OFF。
- `meshVisibleEdges`：ALL / EXTERIOR / FEATURE / FREE / NONE，默认 EXTERIOR。
- `featureAngle`：Float 0–90，默认 20.0（配合 FEATURE）。
- `meshEdgesInShaded (ON)`、`meshTechnique (OFF)`、`seeds` 等。

### GraphicsOptions.setValues（节选关键项）
- `graphicsDriver=OPEN_GL`（唯一值）；`doubleBuffering=ON`；`displayLists=ON`。
- `highlightMethodHint`：序列，可取 HARDWARE_OVERLAY / XOR / SOFTWARE_OVERLAY / BLEND，默认按序尝试。
- `dragMode`：FAST（拖动时线框）/ AS_IS（默认）。
- `antiAlias=ON`、`autoFitAfterRotate=OFF`。
- `polygonOffsetConstant / polygonOffsetSlope`（显示）与 `printPolygonOffsetConstant / printPolygonOffsetSlope`（打印）：Float 0–100，默认平台相关（0–2）。
- `viewManipDisplayListThreshold`：Int 0–20000，默认 40；displayLists=OFF 时视为 0。
- `directRendering / hardwareAcceleration / hardwareOverlay`：仅启动 CAE 时生效，会话中不可改。
- `backgroundStyle`：SOLID / GRADIENT；`backgroundColor` / `backgroundBottomColor`；`backgroundOverride`。
- `backfaceCulling=ON`、`accelerateOffScreen`、`backingStore=ON`、`textureMapping=ON`、`translucencyMode`（Int 1–6，默认 4）。
- `options`：可从另一个 GraphicsOptions 复制，显式参数覆盖之。
- `contourRangeTexturePrecision`：Float，默认 0.5×10⁻⁵。

### GraphicsInfo 只读成员
`glVersion`、`glxServerVersion`、`glxClientVersion`（(Int, Int, String) 三元组）、`glVendor`、`glRenderer`、`glxServerVendor`、`glxClientVendor`。

### LightOptions / Light
- LightOptions：`shading`=GOURAUD/PHONG（PHONG 需 `shadersAvailable`）；`viewpoint`=INFINITE/LOCAL；`ambientColor`；`materialShininess`（0–128，默认 105）。
- Light：`enabled=OFF`；`type`=DIRECTIONAL/POINT；`latitude / longitude`（-90–90，默认 0）；`diffuseColor` 等。

### SymbolDisplayOptions.setValues
`otherSymbolSize (1–30, 12)`、`arrowSymbolSize (1–30, 12)`、`faceSymbolDensity (1–10, 5)`、`edgeSymbolDensity (1–10, 5)`、`meshSymbolFraction (0–1, 1.0)`、`showFields (ON)`。

### ViewportAnnotationOptions.setValues（节选）
- triad：`triad (ON)`、`triadPosition ((6,12))`、`triadColor ("White")`、`triadLabels`=NUMBERS/LETTERS、`triadFont`、`triadSize (1–50, 4)`。
- legend：`legend (ON)`、`legendMinMax (OFF)`、`legendBox (ON)`、`legendDecimalPlaces (0–9, 3)`、`legendPosition ((2,98))`、`legendFont`、`legendTextColor`、`legendBackgroundStyle`=MATCH/TRANSPARENT/OTHER、`legendBackgroundColor`。
- title / state：`title (ON)`、`titleBox (OFF)`、`titlePosition ((13,20))`、`titleFont`、`titleTextColor`、`titleBackgroundStyle`、`state (ON)`、`stateBox (OFF)`、`statePosition ((13,12))` 等。

### 其余小对象
- GeometricRestrictionDisplayOptions：`drillControl, fixedRegion, frozenArea, growth, penetrationCheck, shapeDemoldControl, designDirection, shapeMemberSize, shapePlanarSymmetry, shapePointSymmetry, shapeRotationalSymmetry, stampControl, slideRegionControl, topologyCyclicSymmetry, topologyDemoldControl, topologyMemberSize, topologyPlanarSymmetry` 等，均默认 ON。
- OptimizationTaskDisplayOptions：`topologyTask`、`shapeTask`，默认 ON。
- StopConditionDisplayOptions：`localStopCondition`，默认 ON。

## 代码示例
```python
vp = session.viewports['Viewport: 1']
vp.assemblyDisplay.setValues(
    renderStyle=SHADED, mesh=ON, loads=OFF,
    visibleInstances=('PART-1-1',))
vp.meshDisplayOptions.setValues(nodeLabels=ON, elementLabels=ON)
vp.viewportAnnotationOptions.setValues(legend=OFF, triad=ON)
session.graphicsOptions.setValues(backgroundStyle=GRADIENT)
```
- **说明**：演示从视口取出各类 DisplayOptions 对象后用 `setValues` 修改渲染模式、网格标签、图例与背景。

## 常见误区
- **直接给属性赋值**：`vp.assemblyDisplay = ...` 非法；DisplayOptions 是只读属性，必须用 `setValues`。
- **启动期参数在会话中改**：`directRendering`、`hardwareAcceleration`、`hardwareOverlay` 只在启动 CAE 时读取，会话中调用无效。
- **visibleDisplayGroups 放多个**：当前最多接受一个 DisplayGroup 对象。
- **PHONG 光照不可用**：仅当 `GraphicsOptions.shadersAvailable` 为 True 时才能设 `shading=PHONG`。

## 要点速记
1. 所有 DisplayOptions 对象都只通过 `setValues` 修改。
2. 装配层开关（mesh/loads/bcs…）默认全 OFF，逐类打开。
3. `renderStyle` 装配有 FILLED，part 只有 WIREFRAME/HIDDEN/SHADED。
4. 硬件相关 GraphicsOptions 项必须启动前配置。
5. 网格标签默认关闭，用 `meshDisplayOptions` 打开。
6. 图例/标题/状态块位置用视口百分比坐标 (0–100)。

## 关联
- **ch013**：Canvas 命令（Viewport、Layer、ImageOptions）。
- **ch018/ch019**：Display Group 与 visibleDisplayGroups 配合。
- **ch005**：Animation/ImageAnimation 输出依赖显示设置。
- **外部概念**：OpenGL 渲染管线、Abaqus/CAE 视口架构。
