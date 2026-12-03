# Chapter 015: Python commands / Constraint commands

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Constraint object、AdjustPoints、Coupling、DisplayBody、EmbeddedRegion、Equation、MultipointConstraint、RigidBody、ShellSolidCoupling、Tie

## 核心要点
本章定义模型级约束对象：Tie（绑定）、Coupling（耦合）、RigidBody（刚体）、MPC、Equation、嵌入区域、壳-实体耦合、显示体与 AdjustPoints。`import interaction`，对象存于 `mdb.models[name].constraints[name]`。

## 关键概念
- **Constraint**：抽象基类，无构造器；通用方法 `resume()`、`suppress()`、`delete(...)`。
- **创建路径**：各类型直接 `mdb.models[name].Xxx(...)` 创建（Xxx = Tie/Coupling/…）。
- **localCsys / csys**：约束自由度参照的 DatumCsys；None = 全局坐标系。

## 命令与 API

### Coupling(controlPoint, couplingType, influenceRadius, name, rotationalCouplingType, surface, …)
- `couplingType` ∈ KINEMATIC / DISTRIBUTING / STRUCTURAL / **UNIFORM**（2025 FD02 新增）
- `influenceRadius`：WHOLE_SURFACE 或 Float；`rotationalCouplingType` ∈ ROTATIONAL_CONTINUUM / ROTATIONAL_STRUCTURAL
- KINEMATIC 专用：`u1–ur3`（Boolean，默认 ON，选择耦合的自由度）、`alpha`（热膨胀系数，默认 0.0）
- DISTRIBUTING 专用：`weightingMethod` ∈ UNIFORM（默认）/LINEAR/QUADRATIC/CUBIC
- UNIFORM 专用：`uniformConstraint` ∈ WARP_AMPLITUDE / PORE_PRESSURE / ELECTRIC_POTENTIAL / CONNECTOR_MATERIAL_FLOW / DOF_TEMPERATURE / SLURRY_CONCENTRATION / ELECTROLYTE_ELECTRIC_POTENTIAL / ION_CONCENTRATION / SPECIES_CONCENTRATION；`temperatureDOFType`（1–20，uniformConstraint=DOF_TEMPERATURE 时）
- `adjust`=ON 时控制点沿表面法向移到表面上

### Tie（必填参数在提取文本中缺失——应为主/从表面与 name；可选参数如下）
- `adjust`=ON：把从节点初始位置调整到主表面上；`positionToleranceMethod` ∈ COMPUTED（默认）/SPECIFIED（配 `positionTolerance`）
- 自由度开关（均默认 ON）：`tieRotations`、`tieTemperature`、`tiePore`、`electricPotential`、`fluidElectricPotential`、`ionConcentration`（后五项为 2025 FD02 新增）
- `constraintRatioMethod` ∈ DEFAULT/SPECIFIED（配 `constraintRatio`：主参考面到从节点的分数距离处施加平动约束）
- `constraintEnforcement` ∈ SOLVER_DEFAULT（默认）/NODE_TO_SURFACE/SURFACE_TO_SURFACE；`thickness`=ON（计壳厚）

### RigidBody(name, refPointRegion, bodyRegion=None, tieRegion=None, pinRegion=None, surfaceRegion=None, refPointAtCOM=OFF, isothermal=OFF)
- 四类区域可任意组合：bodyRegion（单元）、tieRegion（tie 节点）、pinRegion（pin 节点）、surfaceRegion（解析面）
- `refPointAtCOM`=ON：重算参考点到质心；`isothermal`=ON：约束温度自由度

### MultipointConstraint(name, surface, controlPoint, mpcType, csys=None, userType=0, userMode=DOF_MODE_MPC)
- `mpcType` ∈ BEAM_MPC / ELBOW_MPC / PIN_MPC / LINK_MPC / TIE_MPC / USER_MPC
- USER_MPC 时 `userType`（区分用户约束类型）与 `userMode` ∈ DOF_MODE_MPC / NODE_MODE_MPC 生效

### Equation(name, terms)
- `terms`：(系数 Float, Set 名 String, 自由度 Int, [坐标系 ID Int]) 元组序列；**少于两项抛异常** "Equation must have two or more terms."

### EmbeddedRegion（必填参数缺失——应为嵌入/宿主区域；可选）
- `toleranceMethod` ∈ ABSOLUTE / FRACTIONAL / BOTH（默认）；`absoluteTolerance`（默认 0.0=用分数值）、`fractionalTolerance`（默认 0.05，基于宿主区平均单元尺寸；两者都给时取小者）；`weightFactorTolerance`（默认 1e-6，小于此的权重因子归零）

### ShellSolidCoupling（必填参数缺失；可选）
- `positionToleranceMethod` ∈ COMPUTED（默认）/SPECIFIED（配 `positionTolerance`；容差外的实体面节点不约束）
- `influenceDistanceMethod` ∈ DEFAULT/SPECIFIED（配 `influenceDistance`）

### DisplayBody(name, instance, controlPoints)
- `instance`：仅用于显示的 PartInstance；`controlPoints` 为 ModelDotArray（Vertex/ReferencePoint/MeshNode），**只能 1 个或 3 个**对象；空序列 = 分析中固定不动

### AdjustPoints(...)
把点（节点）调整到表面上的约束；构造器必填参数在提取文本中缺失；`setValues` 参数同构造器（除 name）。

## 代码示例
```python
a = mdb.models['Model-1'].rootAssembly
mdb.models['Model-1'].Coupling(name='Coup-1',
    controlPoint=a.sets['RP'], surface=a.surfaces['Surf-1'],
    couplingType=KINEMATIC, influenceRadius=WHOLE_SURFACE,
    rotationalCouplingType=ROTATIONAL_CONTINUUM,
    u1=ON, u2=ON, u3=ON, ur1=OFF, ur2=OFF, ur3=OFF)
mdb.models['Model-1'].RigidBody(name='Rigid-1',
    refPointRegion=a.sets['RP-Rigid'], bodyRegion=a.sets['RigidElems'])
```
- **说明**：运动耦合（仅平动自由度）与刚体约束的典型创建方式。

## 常见误区
- **Equation 只给一项**：少于两项直接抛错；单自由度约束应改用 BC。
- **DisplayBody 的 controlPoints 给 2 个**：只允许 1 个（六自由度随点）或 3 个（定义刚体运动），其他数量非法。
- **Coupling 的参数跨类型使用**：u1–ur3/alpha 仅 KINEMATIC，weightingMethod 仅 DISTRIBUTING，uniformConstraint 仅 UNIFORM，混用无效。
- **Tie 默认绑所有场**：2025 FD02 起 tieTemperature/tiePore/电位/离子浓度默认 ON，纯机械模型中如不需要应显式关闭。

## 要点速记
1. 刚性连接用 Tie 或 RigidBody；载荷分配用 Coupling(DISTRIBUTING)；铰/梁式连接用 MPC。
2. KINEMATIC 耦合务必确认耦合的自由度集合（默认全 ON）。
3. 从节点不在主面上时开 `adjust` 并核对 positionTolerance。
4. 嵌入增强/夹杂用 EmbeddedRegion，容差默认 BOTH 取小值。
5. 跨版本脚本注意 Coupling UNIFORM 与 Tie 新自由度开关为 2025 FD02 新增。

## 关联
- **ch001**：Coupling/Tie 的版本变更记录。
- **ch014**：连接器常替代 MPC 实现可变形连接。
- **ch017**：`localCsys`/`csys` 的 DatumCsys。
- **外部概念**：*TIE/*COUPLING/*MPC keyword、运动耦合 vs 分布耦合的力学差异。
