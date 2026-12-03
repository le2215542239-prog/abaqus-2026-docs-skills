# Chapter 051: Python commands / Optimization commands（2/3）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：SizingMemberSize、SizingPlanarSymmetry、SizingPointSymmetry、SizingRotationalSymmetry、SizingTask、SlideRegionControl、StampControl、StepOption、StopCondition、TopologyCyclicSymmetry、TopologyDemoldControl、TopologyMemberSize、TopologyOverhangControl、TopologyPlanarSymmetry、TopologyPointSymmetry、TopologyRibDesign、TopologyRotationalSymmetry、TopologyMillingControl、TopologyTask、TurnControl、BeadFilter、BeadFixedRegion、BeadGrowth、BeadPenetrationCheck、BeadPlanarSymmetry

## 核心要点
优化命令第 2 块：SizingTask 与 TopologyTask 的完整参数集、拓扑几何限制（TopologyDemoldControl/TopologyMemberSize/TopologyOverhangControl/TopologyPlanarSymmetry/TopologyPointSymmetry/TopologyRotationalSymmetry/TopologyCyclicSymmetry/TopologyRibDesign/TopologyMillingControl）、尺寸几何限制、通用控制（SlideRegionControl/StampControl/TurnControl/PenetrationCheck/StepOption/StopCondition）及 Bead 系限制开头。

## 关键概念
- **SizingTask(name, ...)**：尺寸（厚度）优化；`abaqusSensitivities`=True（默认，用 Abaqus 计算响应与灵敏度）；`thicknessMoveLimit` 每循环最大厚度变化（默认 0.25）；`thicknessUpdateStrategy`=NORMAL（默认）/CONSERVATIVE/AGGRESSIVE；停止准则 `elementThicknessDeltaStopCriteria`（默认 0.5×10⁻²）、`objectiveFunctionDeltaStopCriteria`（默认 0.001）、`stopCriteriaDesignCycle`（默认 4）、`numFulfilledStopCriteria`（默认 2）；冻结 `freezeBoundaryConditionRegions`（默认 OFF）、`freezeLoadRegions`（默认 ON）；模态跟踪 `modeTrackingRegion`=MODEL（默认）、`numTrackedModes`（默认 5）。
- **TopologyTask(name, ...)**：拓扑优化；路径 `mdb.models[name].TopologyTask`。密度法参数：`materialInterpolationTechnique`=DEFAULT（默认）/SIMP/RAMP、`materialInterpolationPenalty`（默认 3.0）、`initialDensity`=DEFAULT 或 Float、`minDensity`/`maxDensity`（默认 1.0）、`densityMoveLimit`（默认 0.25）、`densityUpdateStrategy`=NORMAL（默认）；网格无关性 `filterRadius`（None=不设）；首循环删除 `firstCycleDeletedVolume`（默认 5.0）+`firstCycleDeletedVolumeTechnique`=OFF（默认）/PERCENTAGE/ABSOLUTE；频率谱加权 `frequencySpectrumWeight`（默认 6.0）；其余停止/冻结/模态跟踪参数与 SizingTask 同构（elementDensityDeltaStopCriteria 默认 0.5×10⁻²）。
- **groupOperator**：设计响应分组求值算法开关（True 用基于 Abaqus 灵敏度的新算法，默认 False）。
- **拓扑几何限制**：`TopologyDemoldControl`（拔模方向）、`TopologyMillingControl`（铣削）、`TopologyOverhangControl`（增材悬垂角）、`TopologyMemberSize`（最小/最大构件尺寸）、`TopologyRibDesign`（加强筋设计）、`TopologyPlanarSymmetry`/`TopologyPointSymmetry`/`TopologyRotationalSymmetry`/`TopologyCyclicSymmetry`（对称）。
- **Sizing 几何限制**：`SizingMemberSize`、`SizingPlanarSymmetry`、`SizingPointSymmetry`、`SizingRotationalSymmetry`、`SizingClusterAreas`、`SizingCyclicSymmetry`、`SizingFrozenArea`。
- **通用控制**：`SlideRegionControl`（滑移区）、`StampControl`（冲压方向）、`TurnControl`（车削方向）、`PenetrationCheck`（防穿透）、`DrillControl`（钻孔方向）。
- **StepOption / StopCondition**：目标函数中各分析步的参与选项；全局停止条件对象。

## 代码示例
```python
m = mdb.models['Model-1']
task = m.TopologyTask(name='Topo-1',
    materialInterpolationTechnique=SIMP, materialInterpolationPenalty=3.0,
    densityMoveLimit=0.25, filterRadius=1.5,
    freezeLoadRegions=ON, objectiveFunctionDeltaStopCriteria=0.001)
task.TopologyDemoldControl(name='demold', ...)
task.TopologyMemberSize(name='minsize', ...)
```
- **说明**：演示拓扑任务创建（SIMP 插值、移动限、过滤半径、载荷区冻结、目标函数停止准则）及拔模/构件尺寸限制挂接（几何限制具体参数以官方页面为准）。

## 常见误区
- **freezeLoadRegions 默认 ON**：承载单元默认排除在优化外；要优化载荷区须显式 OFF。
- **filterRadius=None**：不做网格无关过滤时最小构件尺寸无保障，结果可能网格依赖。
- **SIMP vs RAMP**：材料插值技术不同默认行为不同；penalty 3.0 是 SIMP 常用值。
- **停止准则多重并行**：elementDensity/Thickness、objectiveFunction、numFulfilledStopCriteria 共同决定收敛，别只盯一个。

## 要点速记
1. 拓扑优化核心三参数：插值技术（SIMP/RAMP）、penalty、densityMoveLimit。
2. 制造约束按工艺选：铸造 Demold、铣削 Milling、增材 Overhang、车削 Turn、冲压 Stamp、钻孔 Drill。
3. 对称性限制按任务类型前缀选择（Topology*/Sizing*/Shape*/Bead*）。
4. 灵敏度计算默认交给 Abaqus（abaqusSensitivities=True）。
5. 首循环删除量由 firstCycleDeletedVolumeTechnique+firstCycleDeletedVolume 控制。

## 关联
- **ch050**：OptimizationTask 仓库结构与 DesignResponse/ObjectiveFunction。
- **ch052**：其余 Bead 系几何限制。
- **外部概念**：MMA（移动渐近线法）、SIMP/RAMP 插值、增材制造悬垂约束。
