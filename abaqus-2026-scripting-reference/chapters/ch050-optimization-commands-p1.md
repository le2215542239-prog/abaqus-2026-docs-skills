# Chapter 050: Python commands / Optimization commands（1/3）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：OptimizationTask、BeadTask、CombinedTermDesignResponse、DesignDirection、DesignResponse、DrillControl、FixedRegion、FrozenArea、GeometricRestriction、Growth、LocalStopCondition、ObjectiveFunction、OptimizationConstraint、OptimizationObjective、PenetrationCheck、ShapeDemoldControl、ShapeMemberSize、ShapePlanarSymmetry、ShapePointSymmetry、ShapeRotationalSymmetry、ShapeTask、SingleTermDesignResponse、SizingClusterAreas、SizingCyclicSymmetry、SizingFrozenArea

## 核心要点
优化命令第 1 块：优化任务顶层对象 OptimizationTask 及其仓库结构、四类任务（Bead/Shape/Sizing/Topology）中前三个的创建参数、设计响应（DesignResponse）、目标函数（ObjectiveFunction）、约束（OptimizationConstraint）、几何限制（GeometricRestriction 各子类）与停止条件。构建 Tosca 风格优化模型时查阅本章。

## 关键概念
- **OptimizationTask**：任务基对象；成员 `region`（SymbolicConstant MODEL 或 Region，默认 MODEL）、仓库 `designResponses`、`objectiveFunctions`、`optimizationConstraints`、`geometricRestrictions`、`stopConditions`。
- **四类任务**：`BeadTask`（加强筋/焊道）、`ShapeTask`（形状）、`SizingTask`（尺寸/厚度）、`TopologyTask`（拓扑），路径均为 `mdb.models[name].optimizationTasks[name].<Task>`。
- **algorithm**：GENERAL_OPTIMIZATION 或 CONDITION_BASED_OPTIMIZATION；BeadTask/TopologyTask 默认 GENERAL_OPTIMIZATION，ShapeTask 默认 CONDITION_BASED_OPTIMIZATION。
- **DesignResponse**：`SingleTermDesignResponse(name, identifier, ...)`——identifier 为变量标识名；`operation`=SUM（默认）/MAXIMUM/MINIMUM；`region`=MODEL 或 Region；`shellLayer`=BOTTOM/MAXIMUM（默认）/MIDDLE/MINIMUM/TOP；`csys`（None=全局）、`drivingRegion`、`stepOptions`。`CombinedTermDesignResponse` 用已有响应经运算组合。
- **ObjectiveFunction(name, objectives, target=)**：objectives 为 OptimizationObjectiveArray（一组 OptimizationObjective，各自指向设计响应并可加权）；`target`=MINIMIZE（默认）/MAXIMIZE/MINIMIZE_MAXIMUM。
- **GeometricRestriction 子类**：Shape 系——ShapeDemoldControl（拔模）、ShapeMemberSize（厚度）、ShapePlanarSymmetry/ShapePointSymmetry/ShapeRotationalSymmetry（对称）；Sizing 系——SizingClusterAreas、SizingCyclicSymmetry、SizingFrozenArea、SizingMemberSize、SizingPlanarSymmetry、SizingPointSymmetry、SizingRotationalSymmetry；另有 DrillControl、PenetrationCheck、SlideRegionControl、StampControl、TurnControl、TopologyOverhangControl 等。
- **StopCondition / LocalStopCondition**：全局/局部停止条件（目标函数变化、密度变化等阈值）。
- **BeadTask 专有参数**：`beadWidth`（DEFAULT 或 Float）、`beadPerturbation`、`beadMinStress`、`beadMaxMembraneStress`、`beadIter`、`filterRadiusBy`=VALUE（默认）/REFERENCE、`nodeSmooth`、`curveSmooth`、`flipNormalDir`、`isSensCalcOnlyOnDesignNodes`、`areBCRegionsFrozen`。
- **ShapeTask 专有参数**：`absoluteStepSizeControl`=MINIMUM（默认）/AVERAGE、`constrainedLaplacianConvergenceLevel`=NORMAL（默认）/CONSERVATIVE/AGGRESSIVE、`firstCycleDeletedVolumeTechnique`=OFF（默认）/PERCENTAGE/ABSOLUTE、`geometricRestrictionEvaluationFrequency`=LOW（默认）/MEDIUM/HIGH、`haltUponViolation`、durability 相关（activateDurability、durabilityInputfile、durabilitySolver、additionalDurabilityFiles）。

## 代码示例
```python
task = mdb.models['Model-1'].optimizationTasks['Task-1']  # ShapeTask(...)
dr = task.SingleTermDesignResponse(name='stress', identifier='MISES',
                                   operation=MAXIMUM, region=MODEL)
obj = task.ObjectiveFunction(name='minStress',
    objectives=((OFF, 1.0, dr.name), ))  # OptimizationObjectiveArray 形式
task.GeometricRestriction(name='planar', ...)  # ShapePlanarSymmetry 等
```
- **说明**：演示在设计响应→目标函数→几何限制的挂接顺序（各仓库方法由 OptimizationTask 提供；实际参数以官方页面为准）。

## 常见误区
- **algorithm 默认值因任务而异**：Shape 默认条件化算法，Bead/Topology 默认通用算法，别混。
- **operation 默认 SUM**：要取区域峰值须显式 MAXIMUM/MINIMUM。
- **csys 查询返回 Int**：DatumCsys 成员被查询时返回其内部 id，不是对象。
- **firstCycleDeletedVolumeTechnique**：默认 OFF；用 PERCENTAGE/ABSOLUTE 时配相应体积量参数。

## 要点速记
1. 优化模型四件套：DesignResponse → ObjectiveFunction → OptimizationConstraint → GeometricRestriction。
2. region 参数接受 SymbolicConstant MODEL 或 Region 对象。
3. 目标方向三选：MINIMIZE/MAXIMIZE/MINIMIZE_MAXIMUM（最小化最大响应，常用于峰值应力）。
4. 冻结区用 FrozenArea / SizingFrozenArea，边界条件区冻结用 freezeBoundaryConditionRegions。
5. 停止条件含全局 StopCondition 与局部 LocalStopCondition 两级。

## 关联
- **ch051**：SizingTask、TopologyTask 与其余几何限制。
- **ch052**：Bead 几何限制子类。
- **外部概念**：Tosca 优化、SIMP/RAMP 材料插值、条件化形状优化算法。
