# Chapter 034: Python commands / Load and Load Case commands（2/4）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ConcentratedHeatFluxState / ConcentratedPoreFluidState / ConcPoreFluid / ConnectorForce(+State) / ConnectorMoment(+State) / CoriolisForce(+State) / DistIonConcBodyFlux(+State) / FluidPressurePenetration(+State) / FluidSurfaceCurrent(+State) / Gravity(+State) / HydrostaticFluidFlowState / InertiaRelief(+State) / InwardVolAccel(+State) / IonConcentrationFlux(+State) / LineLoad

## 核心要点
本章是载荷命令第二块：连接器力/力矩、科里奥利力、重力、惯性释放、流体压力穿透、离子浓度通量、集中孔隙流体等。多数签名遵循统一模式：`mdb.models[name].Xxx(name, createStepName, region, ...)` + amplitude/distributionType/field。

## 关键概念
- **统一可选参数**：`amplitude=UNSET`（无幅值）、`distributionType=UNIFORM/FIELD`（FIELD 配 `field` 场名）。
- **连接器载荷**：ConnectorForce/ConnectorMoment 作用于 wire region 或装配紧固件模板集。
- **自由方向载荷**：Gravity（comp1/2/3）、InertiaRelief（u1–ur3）。
- **首步限制**：CoriolisForce、ConcPoreFluid、InwardVolAccel、IonConcentrationFlux 必须建于第一个分析步。

## 命令与 API

### 连接器载荷
- `ConnectorForce(name, createStepName, region=..., fastenerName='', fastenerSetName='', f1=..., f2=..., f3=..., amplitude=UNSET)`：f1/2/3 为连接器局部 1/2/3 向分量，至少一个非零；region 与 (fastenerName+fastenerSetName) 互斥。
- `ConnectorMoment(name, createStepName, region=..., fastenerName='', fastenerSetName='', m1=..., m2=..., m3=..., amplitude=UNSET)`：m1/2/3 为局部 4/5/6 向（转动）分量。

### 惯性类
- `Gravity(name, createStepName, distributionType=UNIFORM, field='', region=..., comp1=..., comp2=..., comp3=..., amplitude=UNSET)`：comp 至少一个非零。
- `CoriolisForce(name, createStepName, region, magnitude, point1, point2, amplitude=UNSET, distributionType=UNIFORM, field='')`：point1/point2 定义转轴；首步创建。
- `InertiaRelief(name, createStepName, u1=..., u2=..., u3=..., ur1=..., ur2=..., ur3=..., referencePoint=..., localCoordinates=None)`：u/ur 至少指定一个自由方向；不能只给恰好两个转动自由度；某些组合需 referencePoint（固定转动点/轴上点/对称线上点）。
- `InwardVolAccel(name, createStepName, region, magnitude, distributionType=UNIFORM, field='', amplitude=UNSET)`：向心体积加速度，首步创建。

### 流体/电化学类
- `FluidPressurePenetration(name, createStepName, region, magnitude, amplitude=UNSET, criticalPressure=0.0, timePeriod=0.001, evolutionRegionMethod=LOCAL, wettedRegion=...)`：criticalPressure 为开始穿透的接触压力阈值；timePeriod 仅 Standard 且线性摄动忽略；evolutionRegionMethod 取 LOCAL/WETTING_ADVANCE（后者仅 Explicit，需 wettedRegion）。
- `FluidSurfaceCurrent(...)` / `HydrostaticFluidFlowState`：流体表面电流载荷与其状态。
- `ConcPoreFluid(name, createStepName, region, magnitude, distributionType=UNIFORM, field='', amplitude=UNSET)`：集中孔隙流体，首步创建。
- `IonConcentrationFlux(name, createStepName, region, magnitude, distributionType=UNIFORM, field='', amplitude=UNSET)`：离子浓度通量，首步创建。
- `DistIonConcBodyFlux(...)`：分布式离子浓度体通量（含 State）。

### LineLoad
`mdb.models[name].LineLoad(name, createStepName, region, ...)`：线载荷（边/线上的分布力），分量与幅值模式同其他载荷（详见 ch035 LineLoadState）。

## 代码示例
```python
m = mdb.models['Model-1']
# 重力
m.Gravity(name='Grav', createStepName='Step-1',
          region=wholeModel, comp3=-9810.0)
# 惯性释放：三个平动自由
m.InertiaRelief(name='IR-1', createStepName='Step-1',
                u1=ON, u2=ON, u3=ON)
# 连接器力
m.ConnectorForce(name='CnF-1', createStepName='Step-1',
                 region=wireReg, f1=500.0)
# 流体压力穿透（Explicit 湿区推进）
m.FluidPressurePenetration(
    name='FPP-1', createStepName='Step-1', region=reg,
    magnitude=1.0e6, criticalPressure=0.0,
    evolutionRegionMethod=WETTING_ADVANCE,
    wettedRegion=wetNodes)
```
- **说明**：演示重力、惯性释放、连接器力与压力穿透四类载荷的创建。

## 常见误区
- **ConnectorForce 同时给 region 与 fastenerName**：互斥；用紧固件时 fastenerName 与 fastenerSetName 必须成对。
- **InertiaRelief 只给两个转动自由度**：不允许；且至少需一个自由方向。
- **WETTING_ADVANCE 用于 Standard**：仅 Abaqus/Explicit 支持，且必须给 wettedRegion。
- **首步限制载荷建错步**：CoriolisForce、ConcPoreFluid、InwardVolAccel、IonConcentrationFlux 只能在第一个分析步创建。

## 要点速记
1. 载荷签名高度统一：name/createStepName/region + amplitude/distributionType/field。
2. 连接器载荷方向用局部 1/2/3（力）与 4/5/6（力矩）。
3. Gravity 与 BodyForce 都用 comp1/2/3，至少一个非零。
4. InertiaRelief 的自由方向组合有约束，必要时给 referencePoint。
5. 压力穿透的 LOCAL/WETTING_ADVANCE 决定暴露区域演化算法。

## 关联
- **ch033**：Load 基类、LoadCase、体力与集中力。
- **ch035/ch036**：压力、表面载荷等其余载荷。
- **ch014**：Connector 行为（连接器载荷的作用对象）。
- **ch030**：PressurePenetration 相互作用（Standard 接触侧版本）。
- **外部概念**：惯性释放分析、湿区推进算法。
