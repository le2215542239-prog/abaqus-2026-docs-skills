# Chapter 066: Python commands / Step commands (step)（2/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：StaticRiksStep、StaticStep、SteadyStateDirectStep、SteadyStateModalStep、SteadyStateSubspaceStep、SubspaceDynamicsStep、SubstructureGenerateStep、TempDisplacementDynamicsStep、ViscoStep object

## 核心要点
本章为分析步创建方法后半部分：通用静力（StaticStep）、弧长法（StaticRiksStep）、三种稳态动力（Direct/Modal/Subspace）、子空间动力、子结构生成、显式热-力耦合、准静态粘弹（ViscoStep）。创建模式同 ch065：`mdb.models[name].XxxStep(name, previous, ...)`。

## 关键概念
- **StaticStep**：*STATIC 通用静力；增量族 + 稳定化族 + noStop/fullyPlastic/useLongTermSolution。
- **StaticRiksStep**：*STATIC, RIKS 弧长法；以"载荷比例因子（LPF）"弧长参数替代时间增量，用 initialArcInc/minArcInc/maxArcInc/totalArcLength 控制；可监控节点位移终止（nodeOn+dof+region+maximumDisplacement）。
- **SteadyState 三步**：直接法（Direct）、模态叠加（Modal）、子空间投影（Subspace）；共同参数 `frequencyRange`、`scale`、`subdivideUsingEigenfrequencies`。
- **SubstructureGenerateStep**：子结构（superelement）生成，特有 substructureIdentifier、retainedEigenmodesMethod、recoveryMatrix/recoveryRegion、各类矩阵计算开关。
- **TempDisplacementDynamicsStep**：显式动态温度-位移耦合（*DYNAMIC TEMPERATURE-DISPLACEMENT, EXPLICIT），参数族与 ExplicitDynamicsStep 相同。

## 命令与 API
- `StaticStep(name, previous, timePeriod=1.0, nlgeom=OFF, adiabatic=OFF, stabilizationMethod=NONE, stabilizationMagnitude=None, adaptiveDampingRatio=None, continueDampingFactors=OFF, timeIncrementationMethod=AUTOMATIC, maxNumInc=100, initialInc=None, minInc=None, maxInc=None, matrixSolver=None, matrixStorage=SOLVER_DEFAULT, solutionTechnique=FULL_NEWTON, reformKernel=None, amplitude=STEP, extrapolation=LINEAR, fullyPlastic='', noStop=OFF, maintainAttributes=False, useLongTermSolution=OFF, convertSDI=PROPAGATED, description='')`。
- `StaticRiksStep(name, previous, nlgeom=OFF, adiabatic=OFF, maxLPF=None, nodeOn=OFF, maximumDisplacement=0.0, dof=0, region=None, timeIncrementationMethod=AUTOMATIC, maxNumInc=100, totalArcLength=1.0, initialArcInc=None, minArcInc=None, maxArcInc=None, matrixStorage=SOLVER_DEFAULT, extrapolation=LINEAR, fullyPlastic='', noStop=OFF, maintainAttributes=False, useLongTermSolution=OFF, convertSDI=PROPAGATED, description='')`：nodeOn=ON 时 maximumDisplacement/dof/region 必填；initialArcInc 默认=总 LPF；minArcInc 默认 min(建议初值, 1e-5×总 LPF)。警告：noStop=ON 仅在充分理解结果解释时使用。
- `SteadyStateDirectStep(name, previous, frequencyRange=..., factorization=None, frictionDamping=OFF, scale=None, subdivideUsingEigenfrequencies=None, matrixStorage=SOLVER_DEFAULT, ...)`。
- `SteadyStateModalStep(name, previous, frequencyRange=..., scale=None, subdivideUsingEigenfrequencies=None, rayleighDamping=None, rayleighDampingByFrequency=None, directDamping=None, directDampingByFrequency=None, structuralDamping=None, structuralDampingByFrequency=None, compositeDamping=None, ...)`：阻尼对象参数全套。
- `SteadyStateSubspaceStep(name, previous, frequencyRange=..., factorization=None, projection=None, frictionDamping=OFF, scale=None, subdivideUsingEigenfrequencies=None, maxDampingChange=None, maxStiffnessChange=None, matrixStorage=SOLVER_DEFAULT, ...)`。
- `SubspaceDynamicsStep(name, previous, timePeriod=..., incSize=None, maxNumInc=None, nlgeom=OFF, vectors=None, amplitude=None, ...)`：vectors 控制子空间向量数。
- `SubstructureGenerateStep(name, previous, substructureIdentifier=None, retainedEigenmodesMethod=None, frequencyRange=None, frequency=None, modeRange=None, recoveryMatrix=None, recoveryRegion=None, computeGravityLoadVectors=None, computeReducedMassMatrix=None, computeReducedStructuralDampingMatrix=None, computeReducedViscousDampingMatrix=None, evaluateFrequencyDependentProperties=None, structuralDampingRatio=None, structuralDampingControl=None, viscousDampingControl=None, alphaDampingRatio=None, betaDampingRatio=None, globalDampingField=None, ...)`。
- `TempDisplacementDynamicsStep(name, previous, timePeriod=..., nlgeom=OFF, timeIncrementationMethod=None, massScaling=None, linearBulkViscosity=None, quadBulkViscosity=None, userDefinedInc=None, maxIncrement=None, scaleFactor=None, improvedDtMethod=None, ...)`。
- `ViscoStep(name, previous, timePeriod=..., integration=None, cetol=None, nlgeom=OFF, stabilizationMethod=NONE, stabilizationMagnitude=None, adaptiveDampingRatio=None, continueDampingFactors=OFF, timeIncrementationMethod=None, initialInc=None, minInc=None, maxInc=None, maxNumInc=None, matrixSolver=None, matrixStorage=SOLVER_DEFAULT, solutionTechnique=None, reformKernel=None, amplitude=None, extrapolation=None, convertSDI=None, ...)`：integration 控制粘弹积分方式，cetol 为蠕变应变增量容差。

## 代码示例
```python
m = mdb.models['Model-1']
# 通用静力，几何非线性 + 自动稳定
m.StaticStep(name='Load', previous='Initial', timePeriod=1.0, nlgeom=ON,
             stabilizationMethod=DISSIPATED_ENERGY_FRACTION,
             initialInc=0.01, maxNumInc=1000)
# 弧长法：监控节点位移 5.0 终止
from regionToolset import Region
reg = Region(vertices=m.rootAssembly.instances['P-1'].vertices[0:1])
m.StaticRiksStep(name='Riks', previous='Load', nlgeom=ON,
                 nodeOn=ON, dof=2, region=reg, maximumDisplacement=5.0,
                 maxNumInc=200, totalArcLength=1.0)
# 直接稳态动力
m.SteadyStateDirectStep(name='SSD', previous='Freq',
                        frequencyRange=((1.0, 100.0, 20, 3.0),))
```
- **说明**：演示 StaticStep、StaticRiksStep（含位移监控）、SteadyStateDirectStep 的创建；frequencyRange 内部结构（下限、上限、点数、偏置）以该页 Frequency 对象定义为准。

## 常见误区
- **Riks 步当普通静力配时间增量**：Riks 用弧长参数（*ArcInc/totalArcLength），不是 initialInc 族。
- **nodeOn=ON 缺配套参数**：maximumDisplacement、dof、region 三个都必须给。
- **noStop=ON 掩盖不收敛**：文档明确警告仅特殊情况下使用。
- **稳态动力忘给 frequencyRange**：三个 SteadyState 步都围绕频率区间工作。
- **子结构步后忘 recovery**：需要结果恢复时用 recoveryMatrix/recoveryRegion。

## 要点速记
1. 静力首选 StaticStep；失稳/后屈曲用 StaticRiksStep 弧长法。
2. 稳态动力按求解器选：Direct（全自由度）、Modal（模态叠加）、Subspace（投影）。
3. 显式热-力耦合用 TempDisplacementDynamicsStep，参数同 ExplicitDynamicsStep。
4. 长期粘弹解设 useLongTermSolution=ON（Static/StaticRiks）。
5. 子结构生成关注 substructureIdentifier 与保留模态方法。
6. ViscoStep 的 cetol 控制蠕变积分精度。

## 关联
- **ch065**：Step（1/2）其余步类型与公共参数族。
- **ch067**：阻尼对象（RayleighDamping 等，本章 *Damping 参数的来源）。
- **ch003**：Adaptive mesh（步内自适应网格域）。
- **外部概念**：弧长法（modified Riks）、稳态动力学（steady-state dynamics）、子结构/superelement。
