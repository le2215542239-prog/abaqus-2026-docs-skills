# Chapter 055: Python commands / Plot Options commands（1/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：BasicOptions object、DGCommonOptions object、DGContourOptions object、DisplayOptions object、DGDisplayBodyOptions object、FreeBodyOptions object、HistoryVariable object、OdbData object 系列、Coupling/RigidBody/Tie/MpcConstraint object、OdbDiagnosticData/OdbAnalysisError/OdbAnalysisWarning/OdbJobTime object

## 核心要点
本章覆盖可视化模块中"普通绘图选项"的核心对象：`BasicOptions`（相机、平均化、镜像/阵列、截面结果位置等通用设置）、各 `DG*Options`（显示组渲染样式/边线/标签/等值线）、`FreeBodyOptions`（自由体矢量图），以及 `session.odbData` 下用于访问 ODB 数据（实例、集合、帧、诊断信息）的一组只读对象。写视口绘图或后处理脚本时查。

## 关键概念
- **BasicOptions**：`session.viewports[name].viewportDisplayOptions.basicOptions`，通过 `setValues` 修改；控制绘制数量、复数形式、平均化、镜像/阵列/扫掠等。
- **DGCommonOptions**：显示组公共绘图选项（renderStyle、visibleEdges、边线样式、标签、节点符号、elementShrink、translucency）。
- **DGContourOptions**：等值线选项（contourMethod、contourStyle、tickmarkPlots、区间线属性）。
- **DisplayOptions.plotState**：绘制状态序列（UNDEFORMED、DEFORMED、CONTOURS_ON_UNDEF 等）。
- **OdbData**：`session.odbData[name]`，用 `setValues(activeFrames=...)` 激活帧；其下 repository 含 instances、elementSets、nodeSets、sections、materials、surfaceSets、ties、rigidbodies、multiPointConstraints、diagnosticData。
- **constraintData()**：CouplingConstraint/RigidBodyConstraint/TieConstraint/MpcConstraint 上的方法，返回约束关联节点数据。
- **OdbDiagnosticData**：`session.odbData[name].diagnosticData`，汇总 analysisErrors、analysisWarnings、steps、jobTime、numericalProblemSummary。

## 命令与 API
- `BasicOptions.setValues(...)`（无返回值，全部可选参数）：`options`、`cameraCsysName`、`averagingThreshold`（0–100，默认 75.0）、`quantityToPlot`（FIELD_OUTPUT/DISCONTINUITIES）、`curveRefinementLevel`（EXTRA_COARSE…EXTRA_FINE）、`featureAngle`（0–90）、`renderBeamProfiles`、`beamScaleFactor`、`renderShellThickness`、`shellScaleFactor`、各 `bcDisplay/connectorDisplay/...` 布尔开关、`numericForm`（COMPLEX_MAGNITUDE/PHASE/REAL/IMAGINARY/MAG_AT_ANGLE/ENVELOPE_*）、`complexAngle`、`sectionResults`（USE_BOTTOM/TOP/BOTTOM_AND_TOP/ENVELOPE）、`envelopeCriteria`、`envelopeDataPosition`、`plyResultLocation`、`sweepSectors`/`sectorSelectionType`、`extrudeArs/extrudeElem`、镜像（`mirrorAboutXyPlane` 等 + `mirrorPatternOrder`）、矩形/圆形阵列（`patternNumX/Y/Z`、`patternOffsetX/Y/Z`、`patternRotationAxis`、`patternTotalAngle`、`patternNumCircular`）、`transformationType`（DEFAULT/NODAL/USER_SPECIFIED/ANGULAR/LAYUP_ORIENTATION）、`datumCsys`、`averageElementOutput`、`computeOutput`（EXTRAPOLATE_AVERAGE_COMPUTE 等）、`regionBoundaries`（NONE/ODB_REGIONS/ELEMENT_SET/DISPLAY_GROUPS）、`useRegionBoundaries`、`userRegions`、`includeFeatureBoundaries`。异常：`featureAngle` 越界抛 `RangeError`。
- `DGCommonOptions` 成员（只列关键）：`renderStyle`（WIREFRAME/FILLED/HIDDEN/SHADED）、`visibleEdges`（ALL/EXTERIOR/FEATURE/FREE/NONE，NONE 仅 SHADED）、`edgeLineStyle/edgeLineThickness`、`colorCodeOverride`、`elemLabels/faceLabels/nodeLabels/nodeSymbols`、`nodeSymbolType`（FILLED_CIRCLE…CROSS/XMARKER）、`elementShrink/elementShrinkFactor`（0–90%）、`translucency/translucencyFactor`（0–1）、各类颜色字符串（`edgeColorWireHide`、`edgeColorFillShade`、`fillColor`、`labelFont`、`beamN1Color` 等）、`coordinateScaleFactors`。
- `DGContourOptions` 成员：`contourMethod`（TEXTURE_MAPPED/TESSELLATED）、`tickmarkPlots`、`contourStyle`（CONTINUOUS/UNIFORM）、`contourEdges/contourEdgeStyle/contourEdgeThickness`、`intervalLineAttributes`（外层长度=numIntervals-1 的 `(lineStyle, thickness)` 元组序列）、`tickmarkBaseValue`、`tickmarkOrientation`（N1/N2）。
- `DisplayOptions.setValues(options=None, plotState=(UNDEFORMED,))`。
- `FreeBodyOptions.setValues(...)`：`comp1-3ColorF/M`、`resultantColorF/M`、`numberFormatF/M`（SCIENTIFIC/FIXED/ENGINEERING）、`scaleModeF/M`（MODEL_SIZE/SCREEN_SIZE）、`vectorDisplay`（RESULTANT/COMPONENT）、`sizePercentageF/M`、`thresholdF/M`（默认 1e-6）、`showComp1-3F/M`、`showForce/showMoment`、`constantLengthArrow`。
- `OdbData.setValues(activeFrames=..., stepPeriods=...)`：`activeFrames` 为 `(stepName, 帧表达式序列)` 元组或 `ALL`；帧表达式可是 Int、`'7'`、`'3:5'`、`'3:15:3'`，负数反向计数（-1 为末帧），帧号从 0 起。
- `OdbDataFrame.setValues(activateFrame, update=ON)`；`OdbDataStep.setValues(activateFrames, update=ON)`。
- OdbData 子对象（均只读）：`OdbDataInstance.name`、`OdbDataElementSet.elements`（String→tuple-of-Ints 字典）、`OdbDataNodeSet.nodes`、`OdbDataSection.elements`、`OdbDataMaterial.elements`、`OdbDataSurfaceSet.elements/facets`、`OdbDataDatumCsys`（name/type/xAxis/yAxis/zAxis/origin）。
- `CouplingConstraint.constraintData()` → 控制面节点号字典；`RigidBodyConstraint.constraintData()` → 字符串（无数据时 `"NONE"`）；`Tie/MpcConstraint.constraintData()` → 约束节点坐标元组。
- `OdbDiagnosticData` 成员：`analysisErrors`（OdbAnalysisError repository）、`analysisWarnings`、`steps`（OdbDiagnosticStep）、`jobTime`、`numericalProblemSummary`、`isXplDoublePrecision`、`jobStatus`、`numDomains`、`numberOfAnalysisErrors/Warnings/Steps`。
- `OdbAnalysisError` 成员（只读）：`incrementNumber`、`iterationNumber`、`attemptNumber`、`category`、`data`（OdbAuxiliaryData）、`description`、`detailStrings`、`knowledgeItem`、`numberOfVariations`、`stepNumber`；`OdbAnalysisWarning` 成员与之类似。
- `OdbJobTime` 成员（只读）：`systemTime`、`userTime`、`wallclockTime`。
- `HistoryVariable` 成员（只读）：`name`、`legendLabel`、`steps`（`(stepLabel, stepNumber, procedureDomain)` 元组序列，procedureDomain 为 "TIME"/"FREQUENCY"/"MODAL"）。

## 代码示例
```python
import visualization
vp = session.viewports['Viewport: 1']
# 修改通用绘图选项：渲染梁截面轮廓并缩放
vp.viewportDisplayOptions.basicOptions.setValues(
    renderBeamProfiles=ON, beamScaleFactor=2.0,
    averagingThreshold=80.0)
# 激活 ODB 指定步的若干帧
session.odbData['Job-1.odb'].setValues(
    activeFrames=(('Step-1', ('0', '3:10:2', -1)), ))
# 读取分析错误数
dd = session.odbData['Job-1.odb'].diagnosticData
print(dd.numberOfAnalysisErrors, dd.jobTime.wallclockTime)
```
- **说明**：演示 `setValues` 修改 basicOptions、激活 ODB 帧（混合单帧、区间与负索引）、读取诊断数据。访问路径形如 `session.odbData[name].elementSets[i]`。

## 参考表
| 设置族 | 对象 | 关键 SymbolicConstant 取值 |
| --- | --- | --- |
| 渲染样式 | DGCommonOptions.renderStyle | WIREFRAME / FILLED / HIDDEN / SHADED |
| 可见边 | DGCommonOptions.visibleEdges | ALL / EXTERIOR / FEATURE / FREE / NONE（NONE 仅 SHADED） |
| 复数结果 | BasicOptions.numericForm | COMPLEX_MAGNITUDE / COMPLEX_PHASE / REAL / IMAGINARY / COMPLEX_MAG_AT_ANGLE / COMPLEX_ENVELOPE_MAX_ABS/MAX/MIN |
| 计算顺序 | BasicOptions.computeOutput | EXTRAPOLATE_AVERAGE_COMPUTE / EXTRAPOLATE_COMPUTE_AVERAGE / EXTRAPOLATE_COMPUTE / EXTRAPOLATE_COMPUTE_DISCONTINUITIES / RAW_DATA |
| 平均区域边界 | BasicOptions.regionBoundaries | NONE / ODB_REGIONS / ELEMENT_SET / DISPLAY_GROUPS |
| 绘制状态 | DisplayOptions.plotState | UNDEFORMED / DEFORMED / CONTOURS_ON_UNDEF / CONTOURS_ON_DEF / SYMBOLS_ON_UNDEF / SYMBOLS_ON_DEF / ORIENT_ON_UNDEF / ORIENT_ON_DEF |

## 常见误区
- **visibleEdges=NONE 用在非 SHADED 渲染下**：文档明确 NONE 只能配 renderStyle=SHADED。
- **忽略平均化区域边界**：默认 useRegionBoundaries=ON 且 regionBoundaries=ODB_REGIONS，跨 section/material 边界不会平均；需要连续云图时要显式改 NONE。
- **transformationType=LAYUP_ORIENTATION 但 ODB 无 SORIENT**：该选项要求 ODB 含 SORIENT 场，否则无效。
- **帧号从 1 开始数**：activeFrames 帧号从 0 起，-1 才是末帧。
- **referencePoints/massElements 等开关单独打开无效**：它们仅在 pointElements=ON 时生效。

## 要点速记
1. 所有选项对象一律用 `setValues(...)` 修改，可用 `options=` 从另一对象复制再覆盖。
2. 访问 ODB 数据统一走 `session.odbData[odbName]` 下的 repository。
3. 等值线区间线属性 `intervalLineAttributes` 外层长度必须等于 numIntervals-1。
4. featureAngle 合法范围 0–90，越界抛 RangeError。
5. 诊断信息（错误/警告/耗时）从 `diagnosticData` 读，全部只读。
6. 自由体图默认阈值 1e-6，分量/合力颜色与数字格式分力(F)、力矩(M)两套参数。

## 关联
- **ch056**：Plot Options（2/2），其余诊断/视图剖切/层合板堆叠选项对象。
- **ch063**：Session object 与 session.odbData 的注册。
- **ch020**：Display Options commands（前处理显示选项，与本章后处理绘图选项互补）。
- **外部概念**：Abaqus/Viewer 等值线平均化（extrapolation → averaging → computation）。
