# Chapter 033: Python commands / Load and Load Case commands（1/4）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Load / LoadCase / LoadState / BodyCharge(+State) / BodyConcentrationFlux(+State) / BodyCurrent(+Density/State) / BodyForce(+State) / BodyHeatFlux(+State) / BoltLoad(+State) / ConcCharge / ConcConcFlux / ConcCurrent(+State) / ConcentratedChargeState / ConcentratedConcentrationFluxState / ConcentratedForce(+State) / ConcentratedHeatFlux

## 核心要点
本章是载荷命令第一块：Load 基类与 LoadCase、载荷状态对象，以及体力类（BodyForce、BodyHeatFlux、BodyCharge、BodyCurrent 等）和集中力类（ConcentratedForce、集中电荷/电流/热流）、BoltLoad。创建载荷与载荷工况时查本章。

## 关键概念
- **Load**：抽象基类；通用方法 `deactivate(stepName)`（及 move/reset/suppress/resume，模式同 Interaction）。
- **LoadState**：每步状态；成员 `amplitude`、`amplitudeState`（UNSET/SET/UNCHANGED/FREED）、`status`（NOT_YET_ACTIVE/CREATED/PROPAGATED/MODIFIED/DEACTIVATED/NO_LONGER_ACTIVE/TYPE_NOT_APPLICABLE/INSTANCE_NOT_APPLICABLE/BUILT_INTO_BASE_STATE）。
- **LoadCase**：`mdb.models[name].steps[name].LoadCase`，把 BC 与载荷按比例组合成工况。
- **amplitude=UNSET**：无幅值引用时的标准写法。

## 命令与 API

### LoadCase
`mdb.models[name].steps[name].LoadCase(name, boundaryConditions=(), loads=(), includeActiveBaseStateBC=ON)`
- boundaryConditions / loads：(名称, 非零缩放因子) 序列；includeActiveBaseStateBC 控制是否纳入基态传播的 BC。

### 体力类（Path 均为 `mdb.models[name].Xxx`）
| 载荷 | 必需参数 | 关键可选 |
|---|---|---|
| `BodyCharge(name, createStepName, region, magnitude)` | createStepName 须为第一个分析步 | amplitude=UNSET、distributionType=UNIFORM/FIELD、field='' |
| `BodyConcentrationFlux(name, createStepName, region, magnitude)` | 同上 | 同上 |
| `BodyCurrent(name, createStepName, region, magnitude)` | 同上 | 同上 |
| `BodyCurrentDensity(...)` | 体电流密度变体 | — |
| `BodyForce(name, createStepName, region)` | — | comp1/comp2/comp3（Float 或 Complex，至少一个非零，除非 USER_DEFINED）、distributionType=UNIFORM/USER_DEFINED/FIELD、field、amplitude |
| `BodyHeatFlux(name, createStepName, region, magnitude)` | — | amplitude、distributionType、field |

### BoltLoad
`mdb.models[name].BoltLoad(name, createStepName, region, magnitude, boltMethod=APPLY_FORCE, datumAxis=..., amplitude=UNSET, preTenSecPartLevel=False)`
- createStepName 须为第一个分析步；boltMethod：APPLY_FORCE / ADJUST_LENGTH。
- datumAxis 仅 Solid/Shell 区域（Wire 无意义）；preTenSecPartLevel 仅依赖实例可用（独立/模型实例不能在 part 级定义预紧截面）。

### 集中类
- `ConcCharge / ConcConcFlux / ConcCurrent(name, createStepName, region, magnitude, amplitude=UNSET, ...)`：集中电荷/浓度通量/电流；State 对应 ConcentratedChargeState / ConcentratedConcentrationFluxState / ConcCurrentState。
- `ConcentratedForce(name, createStepName, region, distributionType=UNIFORM, field='', cf1=..., cf2=..., cf3=..., amplitude=UNSET, follower=OFF, localCsys=None)`：cf1/2/3 至少一个非零；follower=ON 力方向随节点转动；localCsys 定义局部方向。
- `ConcentratedHeatFlux(name, createStepName, region, magnitude, ...)`：集中热流。

## 代码示例
```python
m = mdb.models['Model-1']
# 体力：Z 向重力式体积力
m.BodyForce(name='BF-1', createStepName='Step-1',
            region=reg, comp3=-9.81e3)
# 集中力：跟随力
m.ConcentratedForce(name='CF-1', createStepName='Step-1',
                    region=ptReg, cf2=-1000.0, follower=ON)
# 螺栓预紧
m.BoltLoad(name='Bolt-1', createStepName='Step-1',
           region=boltReg, magnitude=20.0e3,
           boltMethod=APPLY_FORCE, datumAxis=axis)
# 载荷工况
m.steps['Step-1'].LoadCase(name='LC-1',
    loads=(('CF-1', 1.0), ('BF-1', 0.5)))
```
- **说明**：演示体力、集中力、螺栓载荷与 LoadCase 组合的创建。

## 常见误区
- **BodyForce 三分量全零**：除非 distributionType=USER_DEFINED，否则 comp1/2/3 至少一个非零。
- **BoltLoad 建在非首步**：必须创建于第一个分析步。
- **amplitude 乱给字符串**：无幅值时用 UNSET，而不是空字符串；并确认该步类型支持幅值。
- **field 与 UNIFORM 混用**：field 仅 distributionType=FIELD 时生效。

## 要点速记
1. 载荷通用操作：deactivate(stepName) 等，模式与 Interaction 一致。
2. BodyCharge/BodyCurrent/BodyHeatFlux 必须建在第一个分析步。
3. 集中力用 cf1/cf2/cf3，follower 控制随动。
4. BoltLoad 两种方法：APPLY_FORCE 与 ADJUST_LENGTH。
5. LoadCase 用 (名称, 缩放因子) 组合 BC 与载荷。

## 关联
- **ch034–ch036**：Load 其余三块（连接器力、压力、表面载荷等）。
- **ch004**：Amplitude（幅值引用）。
- **ch024**：AnalyticalField（distributionType=FIELD）。
- **ch010/ch011**：Boundary Condition（LoadCase 的 BC 成分）。
- **外部概念**：载荷工况叠加、螺栓预紧截面。
