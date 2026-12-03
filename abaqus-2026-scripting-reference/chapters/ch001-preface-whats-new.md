# Chapter 001: 前言与更新说明

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：What's New、Abaqus Scripting Reference Guide

## 核心要点
本章汇总 Abaqus 2026 脚本参考指南的版本更新记录：各版本中新增/修订的 Python 命令对象。升级版本或写兼容性代码时查阅。

## 关键概念
- **Abaqus Scripting Reference Guide**：完整描述 Abaqus Scripting Interface 中每条命令的官方手册，可从各指南概览页下载 PDF 版本。
- **GA / FD 发布节奏**：GA（General Availability）大版本 + FD（Field Delivery）增量版本；2025 FD01 起 PDF 指南随每次 HTML 版本同步更新。
- **Python 3 迁移**：自 2024 GA 起，Abaqus Python 与 Abaqus/CAE 基于 Python 3.10（取代 Python 2.7）。旧版文档中的 Python 2 示例需自行转换。
- **新增对象 / 修订对象**：每个版本记录 New Python objects（新增类）与 Revisions（参数变更），用于判断脚本的可移植性。

## 命令与 API（按版本的重要变更）
- **2026 GA**（2025-11）：新增 Python 对象——Interaction: `GapDiffusivity`；Material: `Electrode`、`Electrode Particle`、`Electrode Particle Layer`、`Electrolyte`；Step: `CoupledThermalElectrochemicalStructuralStep`、`CoupledThermalElectrochemStructPorepressureStep`。修订：`StepControl` 增加可选参数 `tolerance`；`ContactProperty` 增加成员 `gapDiffusivity`。
- **2025 FD02**（2025-04）：新增对象——Boundary Condition: `ElectricPotentialElectrolyteBC/...State`、`IonConcentrationBC/...State`；Load: `DistIonConcBodyFlux`、`FluidSurfaceCurrent` 等；Predefined field: `FluidElectricPotential`、`IonConcentration`；Step: `CoupledThermalElectrochemicalStep`、`StepControl`。修订：`Coupling` 的 `couplingType` 可取 `UNIFORM` 并新增 `uniformConstraint`、`temperatureDOFType`；`Tie` 新增 `tieTemperature`、`tiePore`、`electricPotential`、`fluidElectricPotential`、`ionConcentration`；`FilmCondition` 新增 `dynamicSurfaceActivation`；`GapElectricalConductance` 新增 `Type`、`ionConcentrationDependencyC/P`；`GapHeatGeneration` 新增多项机械/电导耦合参数。
- **2025 FD01**：动画命令新增 `MP4Options`、`GIFOptions` 对象，支持 MP4（MPEG-4 / H.264，需 FFmpeg）与动画 GIF 格式。
- **2025 GA**：Interaction 新增 `FluidExchangeActivation/...State`、`FluidInflatorActivation/...State`、`WearProperty`、`WearSurfacePropertyAssignment`；`FluidInflator` 移除必填参数 `inflationTimeAmplitude`、`massFlowAmplitude`（移入 `FluidInflatorActivation`）；`RotationalBodyForce` 新增可选参数 `rotorDynamicloads`；`FreeBody` 新增方法 `getFreeBodyData()`。
- **2024 FD03**：`MeshNodeArray`、`MeshElementArray`、`MeshFaceArray`、`ODBMeshNodeArray`、`ODBMeshElementArray` 新增方法 `getMemberFromAll`，大序列批量取成员值远快于迭代。
- **2024 GA**：Python 3.10；Beam Section profile 新增 `ChannelProfile`、`HatProfile`；Constraint 新增 `Coupling`；`DiscreteFastener` 新增 `rotatonalCoupling`；Interaction 新增 `ContactMassScalingExp`；`OptimizationProcess` 新增 `licenseType`；`OdbAssembly` 新增 `getMassProperties`；`SingleTermDesignResponse` 移除 `stepOperation`；`BeamSection` 新增 `beamSectionOffset`；`StaticLinearPerturbationStep` 新增 `solutionTechnique`、`gapDistance`、`scaleFactor`；XY `Session` 新增 `useMaxStressValue`。

## 常见误区
- **用 Python 2 语法写 2026 脚本**：自 2024 GA 起 Abaqus 已是 Python 3.10，旧示例中的 `print` 语句、`has_key` 等必须改写。
- **假设参数从未变化**：跨版本脚本应核对 What's New 中的 Revisions 表（如 `FluidInflator` 参数迁移、`SingleTermDesignResponse` 参数删除）。

## 要点速记
1. 写版本相关脚本先查本章 Revisions 表，确认参数是否新增/删除。
2. Abaqus 2026 全部脚本以 Python 3.10 语法编写。
3. 电池/电化学相关对象（Electrode、Electrolyte、IonConcentrationBC 等）为 2025–2026 新增，旧版本不可用。
4. PDF 指南自 2025 FD01 起随每次发布更新，可从概览页下载。
5. 大网格序列批量取值用 `getMemberFromAll` 而非 Python 循环。

## 关联
- **ch005**：`MP4Options`、`GIFOptions` 所在 Animation 命令。
- **ch009**：`ChannelProfile`、`HatProfile` 所在 Beam Section profile 命令。
- **ch010/ch011**：`ElectricPotentialElectrolyteBC`、`IonConcentrationBC` 所在 Boundary Condition 命令。
- **ch015**：`Coupling`、`Tie` 参数变更所在 Constraint 命令。
