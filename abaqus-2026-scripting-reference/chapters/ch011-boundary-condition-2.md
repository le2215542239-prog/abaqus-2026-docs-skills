# Chapter 011: Python commands / Boundary Condition commands（2/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：EulerianBCState、EulerianMotionBC/…State、FluidCavityPressureBC/…State、IonConcentrationBC/…State、MagneticVectorPotentialBC、MaterialFlowBC/…State、PorePressureBC/…State、RetainedNodalDofsBC、SecondaryBaseBC/…State、SubmodelBC/…State、TemperatureBC/…State、TypeBC/…State、VelocityBaseMotionBC/…State、VelocityBC/…State

## 核心要点
本章（下半）覆盖其余 BC：速度、Eulerian 网格运动、子模型驱动、温度/孔压/材料流/离子浓度等标量场 BC、对称/固支预定义类型（TypeBC）、多基础（SecondaryBase）与 retained nodal dofs。基类方法与 State 语义同第 10 章。

## 关键概念
- **TypeBC**：预定义类型边界条件——EncastreBC（固支）、PinnedBC（铰支）、XsymmBC/YsymmBC/ZsymmBC（对称）、XasymmBC/YasymmBC/ZasymmBC（反对称）。参数仅 name/createStepName/region + 可选 `buckleCase`、`localCsys`。**`setValuesInStep` 对 TypeBC 恒抛 ValueError**：对称/反对称/固支 BC 不能在传播步中编辑。
- **SubmodelBC**：子模型驱动边界，从全局模型 ODB 读取驱动变量。
- **SecondaryBaseBC**：多基础激励中定义次级基础（RegionArray + dofs），供 *BaseMotionBC 的 `secondaryBase` 引用；注意其 `regions` 参数忽略常规 region（默认 MODEL）。
- **RetainedNodalDofsBC**：子结构/部件实例中指定保留的节点自由度，u1–ur3 各为 Boolean（默认 OFF 不保留）。
- **EulerianMotionBC**：控制 Eulerian 网格边界运动/缩放，作用于 Eulerian part instance。

## 命令与 API

### VelocityBC / VelocityBaseMotionBC
- VelocityBC：与 DisplacementBC 同构，分量 `v1–v3/vr1–vr3`（Float 或 UNSET/SET，至少一个），无 fixed/buckleCase。
- VelocityBaseMotionBC：与 DisplacementBaseMotionBC 同构（dof、amplitudeScaleFactor、centerOfRotation、correlation、secondaryBase、useComplex、amplitude）。

### SubmodelBC(name, createStepName, region, dof, globalStep, timeScale=OFF, shellThickness=0.0, globalDrivingRegion="", absoluteExteriorTolerance=None, exteriorTolerance=0.05, localCsys=None, globalIncrement=0, centerZoneSize=None, intersectionOnly=OFF)
- `dof`：Ints 序列；`globalStep`：全局模型步序号字符串（如 '1'）
- `timeScale`：把驱动节点幅值的时间缩放到子模型步时间；`shellThickness`：shell-to-solid 子模型必填
- `globalDrivingRegion`：全局模型中搜索的单元集（空串=全模型）；`exteriorTolerance` 0.05（全局平均单元尺寸的分数）或 `absoluteExteriorTolerance`（绝对值）；`globalIncrement` 仅线性摄动步（0=最后增量）；`intersectionOnly`=ON 忽略容差外驱动节点；`centerZoneSize` 壳中面中心区厚度

### EulerianMotionBC(name, createStepName, instanceName, followRegion=ON, region=…, materialName=…, ctrPosition1..3=FREE, posPosition1..3=FREE, negPosition1..3=FREE, expansionRatio1..3=None, contractRatio1..3=0.0, allowContraction=ON, aspectLimit=10.0, vmaxFactor=1.01, volThreshold=0.5, bufferSize=2.0)
- `instanceName`：Eulerian part instance 名；followRegion=False 时跟随 `materialName` 指定的 Eulerian 材料表面（此时 volThreshold 适用）
- 每方向三个约束：网格中心 ctrPosition、正/负边界 posPosition/negPosition ∈ FREE/FIXED；expansionRatio=None 表示缩放无上限；contractRatio 为缩放下限
- `aspectLimit`：三个网格长宽比（1-2/2-3/3-1）允许变化上限；`vmaxFactor`：网格节点速度限乘子；`bufferSize`：表面包围盒与 Eulerian 网格包围盒间缓冲

### 标量场 BC（同构模式：name, createStepName, region, fieldName="", magnitude=0, distributionType=UNIFORM, amplitude=UNSET, fixed=OFF）
- **TemperatureBC**：另有 `dof=(11,)`（Ints 序列，默认自由度 11）
- **PorePressureBC**（孔隙压力）、**MaterialFlowBC**（材料流）
- **FluidCavityPressureBC**：用 `fluidCavity`（Fluid Cavity Interaction 名）替代 region；参数 magnitude/amplitude/fixed
- **MagneticVectorPotentialBC**：分量 `component1/2/3`（Complex 或 UNSET/SET），distributionType 仅 UNIFORM/USER_DEFINED，有 localCsys，无 fixed
- **IonConcentrationBC**（2025 FD02 新增，签名特殊）：(name, region, distributionType=UNIFORM, field="", value=…)；distributionType ∈ UNIFORM/FIELD/DISCRETE_FIELD，`value` 为初始离子浓度

## 代码示例
```python
m = mdb.models['Model-1']
# 子模型驱动边界
m.SubmodelBC(name='Sub', createStepName='Step-1',
    region=m.rootAssembly.sets['CutBoundary'], dof=(1, 2, 3),
    globalStep='1', exteriorTolerance=0.05)
# 固支与对称
m.EncastreBC(name='Enc', createStepName='Initial', region=fixRegion)
m.ZsymmBC(name='SymZ', createStepName='Initial', region=symRegion)
# Eulerian 网格中心固定
m.EulerianMotionBC(name='EM', createStepName='Step-1',
    instanceName='EulerianInst-1', ctrPosition1=FIXED)
```
- **说明**：演示子模型边界、预定义 TypeBC 与 Eulerian 网格运动约束的创建。

## 常见误区
- **在传播步改 TypeBC**：`setValuesInStep` 对 Symmetry/Antisymmetry/Encastre BC 恒抛 ValueError；要改只能 deactivate 后重建。
- **SubmodelBC 的 globalStep 写步名**：它是步序号字符串（'1'、'2'…），不是步名。
- **shell-to-solid 忘给 shellThickness**：该参数对壳-实体子模型必填。
- **RetainedNodalDofsBC 全 OFF**：等于不保留任何自由度，与意图相反——按需显式置 ON。
- **TemperatureBC 默认只约束 dof 11**：多温度自由度模型需自行扩展 `dof` 序列。

## 要点速记
1. 固支/铰支/对称首选 TypeBC 系列，比 DisplacementBC 全 SET 更简洁。
2. 子模型边界务必核对 exteriorTolerance 与全局单元尺寸的匹配。
3. Eulerian 网格控制用 EulerianMotionBC；材料进出用第 10 章 EulerianBC。
4. 标量场 BC 共用一套签名模式：magnitude + distributionType + amplitude + fixed。
5. SecondaryBaseBC 只配合 *BaseMotionBC 的多基础激励使用。

## 关联
- **ch010**：BC 基类方法、State 语义、基座运动系列。
- **ch003**：Eulerian/自适应网格相关命令。
- **ch001**：IonConcentrationBC 为 2025 FD02 新增。
- **外部概念**：子建模（submodeling）流程、多基础激励、Eulerian-Lagrangian 耦合。
