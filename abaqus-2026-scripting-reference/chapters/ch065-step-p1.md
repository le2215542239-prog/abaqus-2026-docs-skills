# Chapter 065: Python commands / Step commands (step)（1/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Step、AnalysisStep、AnnealStep、BuckleStep、ComplexFrequencyStep、CoupledTempDisplacementStep、CoupledThermalElectricalStructuralStep、CoupledThermalElectricStep、CoupledThermalElectrochemicalStep、CoupledThermalElectrochemicalStructuralStep、CoupledThermalElectrochemStructPorepressureStep、DirectCyclicStep、EmagTimeHarmonicStep、ExplicitDynamicsStep、FrequencyStep、GeostaticStep、HeatTransferStep、ImplicitDynamicsStep、InitialStep、MassDiffusionStep、ModalDynamicsStep、RandomResponseStep、ResponseSpectrumStep、SoilsStep、StaticLinearPerturbationStep object

## 核心要点
本章覆盖分析步对象的创建方法（前半部分）。所有步创建在 `mdb.models[name]` 下，必填参数均为 `name`（repository 键）与 `previous`（前一步名，Initial 步除外）；访问 `mdb.models[name].steps[name]`。多数可选参数为 RangeError 保护。

## 关键概念
- **Step 基类**：无显式构造器；公共方法 `suppress()` / `resume()`；成员 `suppressed`（默认 OFF）。
- **AnalysisStep 成员**：`explicit`（ANNEAL/DYNAMIC_EXPLICIT/DYNAMIC_TEMP_DISPLACEMENT 时为真）、`perturbation`、`nonmechanical`、`procedureType`（ANNEAL/BUCKLE/COMPLEX_FREQUENCY/COUPLED_TEMP_DISPLACEMENT/COUPLED_THERMAL_ELECTRIC/DIRECT_CYCLIC/DYNAMIC_IMPLICIT/DYNAMIC_EXPLICIT/DYNAMIC_SUBSPACE/DYNAMIC_TEMP_DISPLACEMENT/COUPLED_THERMAL_ELECTRICAL_STRUCTURAL/FREQUENCY/GEOSTATIC/HEAT_TRANSFER/MASS_DIFFUSION/MODAL_DYNAMICS/RANDOM_RESPONSE/RESPONSE_SPECTRUM/SOILS/STATIC_GENERAL/STATIC_LINEAR_PERTURBATION/STATIC_RIKS/STEADY_STATE_DIRECT/STEADY_STATE_MODAL/STEADY_STATE_SUBSPACE/VISCO），以及状态 repository：`fieldOutputRequestState`、`historyOutputRequestState`、`boundaryConditionStates`、`interactionStates`、`loadStates`、`loadCases`、`predefinedFieldStates`、`adaptiveMeshConstraintStates`、`adaptiveMeshDomains`；还有 `diagnosticPrint`、`monitor`、`restart`、`control`、`solverControl`。
- **InitialStep**：模型自带的初始步，成员同 AnalysisStep（无创建方法）。
- **maintainAttributes**：所有步创建方法的可选参数，同名步已存在时保留其属性（默认 False）。
- **时间增量公共族**：`timeIncrementationMethod`（FIXED/AUTOMATIC）、`initialInc`、`minInc`、`maxInc`、`maxNumInc`（默认 100）。

## 命令与 API
各步构造函数（`mdb.models[name].XxxStep(...)`；共同必填 name、previous；共同可选 description=''、maintainAttributes=False）：

- `AnnealStep(name, previous, description='', refTemp=None, maintainAttributes=False)`：refTemp 为退火后参考温度，默认取退火完成时所有节点当前温度。
- `BuckleStep(name, previous, numEigen, eigensolver=SUBSPACE, minEigen=None, maxEigen=None, vectors=None, maxIterations=30, blockSize=DEFAULT, maxBlocks=DEFAULT, matrixStorage=SOLVER_DEFAULT, ...)`：numEigen 必填；eigensolver=LANCZOS 时 minEigen/blockSize/maxBlocks 才有效；vectors 默认 min(2n, n+8)。
- `ComplexFrequencyStep(name, previous, numEigen=ALL, shift=None, frictionDamping=OFF, matrixStorage=SOLVER_DEFAULT, minEigen=None, maxEigen=None, propertyEvaluationFrequency=None, ...)`：频率单位为 cycles/time；propertyEvaluationFrequency 为 None 时频变弹簧/阻尼器在零频取值且不考虑频域粘弹刚度。
- `CoupledTempDisplacementStep(name, previous, response=TRANSIENT, timePeriod=1.0, nlgeom=OFF, stabilizationMethod=NONE, stabilizationMagnitude=2e-4, timeIncrementationMethod=AUTOMATIC, maxNumInc=100, initialInc=None, minInc=None, maxInc=None, deltmx=0.0, cetol=0.0, creepIntegration=IMPLICIT, solutionTechnique=FULL_NEWTON, matrixStorage=SOLVER_DEFAULT, amplitude=STEP, extrapolation=LINEAR, convertSDI=PROPAGATED, adaptiveDampingRatio=0.05, continueDampingFactors=OFF, ...)`：response 取 STEADY_STATE/TRANSIENT；solutionTechnique 取 FULL_NEWTON/SEPARATED；minInc 默认 min(建议初增量, 1e-5×timePeriod)。
- `CoupledThermalElectricalStructuralStep(...)`：参数同 CoupledTempDisplacementStep（含 nlgeom、稳定化、cetol/creepIntegration 全套）。
- `CoupledThermalElectricStep(...)`：特有 `end`、`mxdem`（电学相关容差）、deltmx；无 nlgeom/稳定化族；solutionTechnique 同。
- `CoupledThermalElectrochemicalStep(...)`：deltmx + solutionTechnique 族。
- `CoupledThermalElectrochemicalStructuralStep(...)`：同热-电-结构全套（nlgeom/稳定化/cetol/creepIntegration）。
- `CoupledThermalElectrochemStructPorepressureStep(...)`：在上者基础上加 `advection`、`ambientIonConcentration`、`poreptol`。
- `DirectCyclicStep(...)`：特有 `maxNumCycles`、`fatigue`、`continueAnalysis`、`maxNumIterations`、`initialTerms`、`maxTerms`、`termsIncrement`、`timePoints`、`minCycleInc`、`maxCycleInc`、`damageExtrapolationTolerance`，外加 cetol/deltmx 族。
- `EmagTimeHarmonicStep(name, previous, frequencyRange, factorization=None, ...)`：时谐电磁；frequencyRange 为频率区间定义，factorization 控制分解方式。
- `ExplicitDynamicsStep(name, previous, timePeriod=..., nlgeom=OFF, adiabatic=OFF, timeIncrementationMethod=None, massScaling=None, linearBulkViscosity=None, quadBulkViscosity=None, userDefinedInc=None, maxIncrement=None, scaleFactor=None, improvedDtMethod=None, ...)`：显式动力；massScaling 为 MassScaling 数组。
- `FrequencyStep(name, previous, numEigen=..., eigensolver=None, shift=None, minEigen=None, maxEigen=None, vectors=None, maxIterations=None, blockSize=None, maxBlocks=None, normalization=None, acousticCoupling=None, acousticRangeFactor=None, frictionDamping=OFF, projectDamping=None, residualModes=None, residualModeRegion=None, residualModeDof=None, simLinearDynamics=None, propertyEvaluationFrequency=None, firstCutoffMultiplier=None, secondCutoffMultiplier=None, substructureCutoffMultiplier=None, limitSavedEigenvectorRegion=None, matrixStorage=SOLVER_DEFAULT, ...)`：特征频率提取，支持 Lanczos 参数族、残差模态、声学耦合、SIM 线性动力。
- `GeostaticStep(name, previous, timePeriod=..., nlgeom=OFF, timeIncrementationMethod=None, initialInc=None, minInc=None, maxInc=None, maxNumInc=None, utol=None, matrixSolver=None, matrixStorage=SOLVER_DEFAULT, solutionTechnique=None, reformKernel=None, convertSDI=None, ...)`：地应力步，utol 为位移容差。
- `HeatTransferStep(...)`：response、deltmx、`end`、`mxdem`、matrixSolver、reformKernel、amplitude 族；无力学 nlgeom。
- `ImplicitDynamicsStep(...)`：特有 `application`、`alpha`（HHT 数值阻尼）、`haftol`、`hafTolMethod`、`halfIncScaleFactor`、`nohaf`、`initialConditions`、`noStop`、`adiabatic`，加标准增量族与 amplitude/extrapolation/convertSDI。
- `MassDiffusionStep(...)`：特有 `dcmax`（每增量最大浓度变化）、`end`、response、amplitude 族。
- `ModalDynamicsStep(name, previous, timePeriod=..., incSize=None, amplitude=None, continueAnalysis=None, rayleighDamping=None, rayleighDampingByFrequency=None, directDamping=None, directDampingByFrequency=None, compositeDamping=None, ...)`：基于模态叠加；阻尼用 damping 对象参数。
- `RandomResponseStep(...)`：特有 `freq`、`scale`，阻尼族同 ModalDynamics，另有 structuralDamping/structuralDampingByFrequency。
- `ResponseSpectrumStep(...)`：特有 `comp`、`components`、`sum`（组合方式），阻尼族同上。
- `SoilsStep(...)`：特有 `creep`、`utol`、`end`、matrixSolver/reformKernel、稳定化族（stabilizationMethod/Magnitude、adaptiveDampingRatio、continueDampingFactors）。
- `StaticLinearPerturbationStep(...)`：特有 `gapDistance`、`scaleFactor`、matrixSolver/solutionTechnique；线性摄动静态。

## 代码示例
```python
m = mdb.models['Model-1']
# 频率提取：Lanczos，前 10 阶
m.FrequencyStep(name='Freq', previous='Initial', numEigen=10,
                eigensolver=LANCZOS)
# 显式动力步
m.ExplicitDynamicsStep(name='Crash', previous='Freq', timePeriod=0.05,
                       nlgeom=ON)
# 隐式动力，HHT 阻尼
m.ImplicitDynamicsStep(name='Dyn', previous='Initial', timePeriod=1.0,
                       alpha=-0.05, application=MODERATE_DISSIPATION,
                       initialInc=0.01, maxNumInc=1000)
# 抑制与恢复
m.steps['Crash'].suppress()
m.steps['Crash'].resume()
```
- **说明**：演示三类常用步创建与 suppress/resume；ImplicitDynamicsStep.application 取值请以该页为准（如 QUASI_STATIC/MODERATE_DISSIPATION 族）。

## 常见误区
- **previous 写错**：步按 previous 链排序，写错导致步顺序混乱；第一步用 'Initial'。
- **LANCZOS 参数用于 SUBSPACE**：BuckleStep 的 minEigen/blockSize/maxBlocks 仅 eigensolver=LANCZOS 有效。
- **耦合温度位移步忘开 nlgeom**：大变形热-力耦合需显式 nlgeom=ON。
- **同名步重建丢属性**：需要保留既有设置时设 maintainAttributes=True。
- **在步上直接改输出请求**：输出请求是步的成员 repository（fieldOutputRequestState 等），应通过 FieldOutputRequest 对象（见 ch069）操作。

## 要点速记
1. 所有步构造都是 `mdb.models[name].XxxStep(name, previous, ...)`。
2. 通用增量控制：timeIncrementationMethod + initialInc/minInc/maxInc/maxNumInc。
3. 稳定化三件套：stabilizationMethod、stabilizationMagnitude（2e-4）、adaptiveDampingRatio（0.05）。
4. 线性动力步（Modal/Random/Spectrum/SteadyState）的阻尼通过 *Damping 对象参数传入。
5. 特征值步区分 eigensolver（SUBSPACE/LANCZOS）并留意各自专属参数。
6. suppress/resume 控制步是否参与分析，不删除步。

## 关联
- **ch066**：Step（2/2）Static/StaticRiks/SteadyState*/Substructure/Visco 等。
- **ch067/ch068**：Step miscellaneous（阻尼对象、Control、MassScaling 等步参数对象）。
- **ch069**：Step output（FieldOutputRequest、DiagnosticPrint 等步成员对象）。
- **外部概念**：*STEP keyword 与 procedureType 对应关系。
