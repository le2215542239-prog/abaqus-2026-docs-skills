# Chapter 028: Python commands / Interaction commands（1/4）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Interaction / AcousticImpedance(+Prop/State) / ActuatorSensor(+Prop/State) / CavityRadiation(+Prop/State) / CohesiveBehavior / ConcentratedFilmCondition(+State) / ConcentratedRadiationToAmbient(+State) / ContactControl / ContactDamage / ContactDamping / ContactExp / ContactInitialization / ContactMassScalingExp / ContactProperty / ContactPropertyAssignment / ContactStabilization / ContactStd

## 核心要点
本章是 Interaction 命令的第一块：Interaction 基类的通用方法、声学阻抗、作动器/传感器（UEL）、空腔辐射、热相互作用（集中膜/辐射），以及通用接触域（ContactExp/ContactStd）与接触属性（Damage、Damping、Property、Assignment）。创建相互作用和接触属性时查本章。

## 关键概念
- **Interaction**：抽象基类，无构造器；通用方法 `deactivate(stepName)`、`move(fromStepName, toStepName)`、`reset(stepName)`、`suppress()`、`resume()`、`delete(indices)`。
- **State 对象**：每个相互作用有对应 State（如 AcousticImpedanceState），成员值带传播状态 UNSET/SET/UNCHANGED/FREED；`status` 取 NOT_YET_ACTIVE/CREATED/PROPAGATED/MODIFIED 等。
- **interactionProperty**：相互作用与属性对象分离；相互作用经 `interactionProperty` 字符串引用属性。
- **ContactExp / ContactStd**：Explicit / Standard 通用接触域，配对与属性靠 Assignment 对象注入。

## 命令与 API

### AcousticImpedance 族
- `mdb.models[name].AcousticImpedanceProp(name, tableType, table, frequencyDependency=OFF)`：tableType 取 IMPEDANCE/ADMITTANCE；表行为 (实部, 虚部, [频率])。
- `mdb.models[name].AcousticImpedance(name, createStepName, surface, definition=TABULAR, interactionProperty=..., nonreflectingType=PLANE, radius=1.0, semimajorAxis=1.0, eccentricity=0.0, centerCoordinates=(0,0,0), directionCosine=(0,0,1))`：definition 取 TABULAR（引用 Prop）或 NONREFLECTING；nonreflectingType 取 PLANE/IMPROVED/CIRCULAR/SPHERICAL/ELLIPTICAL/PROLATE，几何参数仅对相应类型有效。

### ActuatorSensor 族（用户单元 UEL）
- `ActuatorSensorProp(name, realProperties=(), integerProperties=())`：对应 UEL 的 PROPS/JPROPS 数组。
- `ActuatorSensor(name, createStepName, point, interactionProperty, noCoordComponents, unsymm=OFF, noSolutionDepVar=0, userSubUel=..., dof=..., solutionDepVars=...)`：createStepName 必须为 'Initial'。

### CavityRadiation
`mdb.models[name].CavityRadiation(name, createStepName, surfaces, surfaceEmissivities=..., ambientTemp=None, blocking=BLOCKING_ALL, blockingSurfaces=..., rangeOfView=None, surfaceReflection=ON, viewfactorAccurTol=0.05, minInfinitesimalRatio=64.0, numPointsPerEdge=3, minLumpedAreaDS=5.0, cyclicSymmetry=OFF, cyclicImages=2, cyclicRotPt=..., cyclicRotEndPt=..., cyclicSymPt=..., periodicSymmetries=0, periodicImages_1/2/3=2, periodicSymAxis/Plane_*, ...)`
- ambientTemp 非 None 表示开口空腔；blocking 取 BLOCKING_ALL/NO_BLOCKING/PARTIAL_BLOCKING（后者需 blockingSurfaces）。
- CavityRadiationProp：发射率属性；CavityRadiationState：步内状态。

### 热相互作用
- `ConcentratedFilmCondition(name, createStepName, region, definition, nodalArea=1.0, explicitRegionType=LAGRANGIAN, interactionProperty='', field='', sinkTemperature=0.0, sinkAmplitude='', filmCoeff=0.0, filmCoeffAmplitude=...)`：definition 取 EMBEDDED_COEFF/PROPERTY_REF/USER_SUB/FIELD；interactionProperty 仅 PROPERTY_REF；field 仅 FIELD；explicitRegionType 取 LAGRANGIAN/SLIDING/EULERIAN（仅 Explicit）。
- `ConcentratedRadiationToAmbient(name, createStepName, region, ambientTemperature, ambientTemperatureAmp, emissivity, nodalArea=1.0, explicitRegionType=LAGRANGIAN, field='', distributionType=UNIFORM)`：distributionType 取 UNIFORM/ANALYTICAL_FIELD。

### CohesiveBehavior（interactionProperty 子选项）
`mdb.models[name].interactionProperties[name].CohesiveBehavior(repeatedContacts=OFF, eligibility=ALL_NODES, defaultPenalties=ON, coupling=UNCOUPLED, temperatureDependency=OFF, dependencies=0, table=...)`
- eligibility 取 ALL_NODES/INITIAL_NODES/SPECIFIED；coupling 取 UNCOUPLED/COUPLED（COUPLED 时表数据多 3 个耦合刚度项）；表仅在 defaultPenalties=OFF 时有效。

### 通用接触域
- `ContactExp(name, createStepName, useAllstar=..., globalSmoothing=ON, includedPairs=..., excludedPairs=..., contactPropertyAssignments=..., surfaceThicknessAssignments=..., surfaceOffsetAssignments=..., surfaceFeatureAssignments=..., smoothingAssignments=..., surfaceCrushTriggerAssignments=..., surfaceFrictionAssignments=..., mainSecondaryAssignments=..., PolarityAssignments=...)`。
- `ContactStd(name, createStepName, useAllstar=..., globalSmoothing=ON, includedPairs/excludedPairs=..., contactPropertyAssignments=..., surfaceThicknessAssignments/Offset/Feature/BeamSmoothing/VertexCriteria...=...)`（Standard 版替换部分 assignment 类型）。
- `ContactMassScalingExp(name, createStepName, location, surfaces=...)`：location 取 ELEMENT MASS SCALING（默认）/NONE/ALL CONTACT SURFACES/SPECIFIED SURFACES（后者需 surfaces 元组）。

### 接触属性与 Assignment
- `ContactProperty(name)`：空接触属性容器，后续在其上添加 Elasticity/Friction 等行为。
- `ContactPropertyAssignment.changeValuesInStep(stepName, index, value)`：修改指定步内某 domain pair 的接触属性引用。
- `ContactInitialization` / `ContactStabilization` / `ContactControl`：抽象基类（`mdb.models[name].contactInitializations[name]` / `contactStabilizations[name]` 访问），无显式构造器。

### ContactDamage（Path：interactionProperties[name].Damage）
`Damage(initTable, criterion=MAX_STRESS, initTempDep=OFF, initDependencies=0, useEvolution=OFF, evolutionType=DISPLACEMENT, softening=LINEAR, useMixedMode=OFF, mixedModeType=TABULAR, modeMixRatio=ENERGY, exponent=None, evolTempDep=OFF, evolDependencies=0, evolTable=..., useStabilization=OFF, viscosityCoef=None)`
- criterion 取 MAX_STRESS/MAX_SEPARATION/QUAD_TRACTION/QUAD_SEPARATION。
- evolutionType 取 DISPLACEMENT/ENERGY；softening 取 LINEAR/EXPONENTIAL/TABULAR（TABULAR 仅 DISPLACEMENT）。
- mixedModeType 取 TABULAR/POWER_LAW/BK（后两者仅 ENERGY）；modeMixRatio 取 ENERGY/TRACTION。

### ContactDamping（Path：interactionProperties[name].Damping）
`Damping(definition=DAMPING_COEFFICIENT, tangentFraction=DEFAULT, clearanceDependence=STEP, table=...)`
- definition 取 DAMPING_COEFFICIENT/CRITICAL_DAMPING_FRACTION（后者 clearanceDependence 只能 STEP）。
- clearanceDependence 取 STEP/LINEAR/BILINEAR：LINEAR 需 2 对 (系数, 间隙)，BILINEAR 需 3 对；首对 clearance=0，末对系数=0。

## 代码示例
```python
m = mdb.models['Model-1']
m.ContactProperty(name='IntProp-1')
m.interactionProperties['IntProp-1'].CohesiveBehavior(
    defaultPenalties=OFF, coupling=UNCOUPLED,
    table=((1.0e6, 5.0e5, 5.0e5),))
m.interactionProperties['IntProp-1'].Damage(
    criterion=MAX_STRESS,
    initTable=((30.0, 20.0, 20.0),),
    useEvolution=ON, evolutionType=ENERGY,
    softening=LINEAR, evolTable=((2.0e3,),))
m.ContactExp(name='GC', createStepName='Step-1',
             useAllstar=ON)
```
- **说明**：建立接触属性并挂 cohesive 行为与损伤准则，再创建全外表面通用接触域。

## 常见误区
- **ActuatorSensor 建错步**：createStepName 必须为 'Initial'。
- **CohesiveBehavior 表给了但 defaultPenalties=ON**：自定义表仅在 defaultPenalties=OFF 时生效。
- **Damage 参数组合越界**：POWER_LAW/BK 只能配 ENERGY；TABULAR softening 只能配 DISPLACEMENT；TRACTION 只能配 mixedModeType=TABULAR。
- **NONREFLECTING 几何参数误用**：radius/semimajorAxis/eccentricity 等仅对对应 nonreflectingType 有效。

## 要点速记
1. 相互作用通用操作：deactivate/move/reset/suppress/resume/delete。
2. 相互作用与属性分离，属性挂在 `interactionProperties[name]` 下。
3. 通用接触用 ContactExp/ContactStd + 各类 Assignment 对象。
4. 接触损伤先 initTable 后 evolTable，注意准则与演化类型组合限制。
5. 空腔辐射 ambientTemp 决定开/闭口。

## 关联
- **ch029–ch031**：Interaction 其余三块（FilmCondition、FluidCavity、SurfaceToSurface 等）。
- **ch030**：RegionPairs、MainSecondaryAssignment 等 assignment 对象。
- **ch014**：Connector 行为（另一种相互作用建模）。
- **外部概念**：通用接触 vs 接触对、cohesive 损伤模型、空腔辐射 viewfactor。
