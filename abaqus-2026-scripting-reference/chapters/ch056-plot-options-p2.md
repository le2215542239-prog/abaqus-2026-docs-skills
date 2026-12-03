# Chapter 056: Python commands / Plot Options commands（2/2）

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：OdbNumericalProblemSummary、OdbDiagnosticStep、OdbAuxiliaryData、OdbDiagnosticIncrement、OdbDiagnosticAttempt、OdbContactDiagnostics、OdbDisplayOptions、OptionArg、DGOrientationOptions、StreamOptions、DGSuperimposeOptions、DGSymbolOptions、ViewCutOptions、DetailPlotOptions、PlyStackPlotOptions、MdbData 系列、Plug-in registration commands

## 核心要点
本章为 Plot Options 后半部分：ODB 诊断数据对象（step/increment/attempt/contact/numerical problem）、`OdbDisplayOptions` 对六个 DG 选项对象的聚合、`ViewCutOptions`（视图剖切与自由体切）、`PlyStackPlotOptions`（层合板堆叠图）、`session.mdbData` 系列只读对象，以及插件注册命令的指引。写收敛诊断解析或复合材料后处理脚本时查。

## 关键概念
- **OdbDisplayOptions**：`session.viewports[name].odbDisplayOptions`，聚合 `commonOptions`(DGCommonOptions)、`superimposeOptions`、`contourOptions`、`symbolOptions`、`materialOrientationOptions`、`displayBodyOptions` 六个成员。
- **诊断层级**：`OdbDiagnosticData.steps[i]`（OdbDiagnosticStep）→ `increments[i]`（OdbDiagnosticIncrement）→ `attempts[i]`（OdbDiagnosticAttempt），层层只读。
- **OptionArg**：`visualization.OptionArg(...)` 构造的独立选项参数对象，供 `ViewCutOptions` 的 below/on/aboveOptions 使用。
- **ViewCutOptions**：控制剖切面下方/面上/上方三段的渲染及自由体切（free body cut）行为。
- **MdbData**：`session.mdbData[name]`，对应 CAE 模型数据的只读镜像（steps、instances，每个 step 只有一个 frame）。
- **PlyStackPlotOptions**：`session.viewports[name].detailPlotOptions.plyStackPlotOptions`，控制层合板堆叠（ply stack）图。

## 命令与 API
- `OdbNumericalProblemSummary` 成员（只读）：`convergedNegativeEigenValues`、`convergedNumericalSingularities`、`convergedZeroPivots`（布尔）、`numberOfZeroPivots`、`numberOfNumericalSingularities`、`numberOfNegativeEigenValues`。
- `OdbDiagnosticStep` 成员（只读，摘选）：`name`、`number`、`timePeriod`、`stepTimeCompleted`、`isNlgeom`、`isPerturbation`、`isStabilized`、`isRiks`、`isUnsymm`、`matrixSolver`（"Direct"/"Iterative"）、`incrementationScheme`（Auto/fixed）、`initialTimeIncrement`、`minimumTimeIncrement`、`maximumTimeIncrement`、`maximumNumberOfIncrements`、`numberOfIncrements`、`incrementsCompleted`、`characteristicElementLength`、`stabilizeFactor`、`extrapolation`（Linear/logarithmic）、`explicitIncrementStatus`、`activeXplStatus`、`numberOfXplStatus`、`contactDiagnostics`（repository）、`numberOfContactDiagnostics`、`increments`（repository）。
- `OdbDiagnosticIncrement` 成员：`attempts`（repository）、`initialSize`、`size`、`isConverged`、`numberOfAttempts`、`numberOfElementDiagnostics`、`stepTimeCompleted`。
- `OdbDiagnosticAttempt` 成员：`autoStabilize`、`isConverged`、`isCutBack`、`needsReordering`、`numberOfCutbackDiagnostics`、`numberOfIterations`、`numberOfSevereDiscontinuityIterations`、`size`。
- `OdbContactDiagnostics` 成员：`data`（OdbAuxiliaryData repository）、`description`（opening/overclosure 状态）、`detailStrings`、`type`、`defaultFormats`、`elementDescriptions`、`nodeDescriptions`。
- `OdbAuxiliaryData` 成员：`elementInstanceNames`、`elementLabels`、`nodeInstanceNames`、`nodeLables`（注意原文拼写如此）、`hasValues`。
- `OptionArg(...)`（path：`visualization.OptionArg`）：`renderStyle`（默认 WIREFRAME）、`visibleEdges`（默认 FEATURE；NONE 仅 SHADED）、`edgeColorWireHide`（"Green"）、`edgeColorFillShade`、`edgeLineStyle`、`edgeLineThickness`、`colorCodeOverride`、`fillColor`（"Green"）、`translucency/translucencyFactor`。返回 OptionArg 对象；异常 RangeError。
- `DGOrientationOptions` 成员：`showAxis1/2/3`、`symbolSize`（6.0）、`lineThickness`、`orientation`（PLY/LAYUP）、`arrowheadStyle`（NONE/FILLED/WIRE）、`scaleMode`（MODEL_SIZE/SCREEN_SIZE）、`axis1Color`（"Cyan"）/`axis2Color`（"Yellow"）/`axis3Color`（"Red"）。
- `StreamOptions.setValues(colorMethod=UNIFORM|SPECTRUM|CONTINUOUS, uniformColor="#FFFF00", lineThickness=6.0, showArrow=OFF, numArrows=10)`。
- `DGSuperimposeOptions` 成员：与 DGCommonOptions 同族（renderStyle 默认 WIREFRAME、visibleEdges 默认 FEATURE、fillColor/edgeColorWireHide 默认 "Green"），含标签、法向箭头、coordinateScale 等全套成员。
- `DGSymbolOptions` 成员（矢量/张量符号图）：`vectorColorMethod`/`tensorColorMethod`（UNIFORM/SPECTRUM）、`vectorLineThickness`/`tensorLineThickness`、`vectorArrowheadStyle`/`tensorArrowheadStyle`、`arrowSymbolSize`(6)、`vectorIntervalNumber`/`tensorIntervalNumber`(12)、`symbolDensity`、`constantLengthArrows`、`numberFormatV/T`（SCIENTIFIC/FIXED/ENGINEERING）、`arrowScaleMode`、`drawLabelV/T`、`numDigitsV/T`(2)、`vectorColor`("Red")、`vectorColorSpectrum`/`tensorColorSpectrum`("Rainbow")、`tensorMaxPrinColor`("Red")/`tensorMinPrinColor`("Cyan")/`tensorMidPrinColor`("Yellow")/`tensorSelectedPrinColor`。
- `ViewCutOptions.setValues(...)`：`belowOptions/onOptions/aboveOptions`（OptionArg 或 None）+ 对应 `useBelowOptions/useOnOptions/useAboveOptions`；自由体切：`freeBodyCutThru`（CURRENT_DISPLAY_GROUP/WHOLE_MODEL）、`freeBodyStepThru`（ACTIVE_CUT_RANGE/PREDEFINED_PATH）、`numCutFreeBody`(1)、`displaySlicing`、`slicingAtPathNodes`、`freeBodySumOnPath`(ON)、`cutFreeBodyMin/Max`、`showHeatFlowRate`、`summationLoc`（CENTROID/SPECIFY）、`componentResolution`（NORMAL_TANGENTIAL/CSYS）、`csysName`、`pathName`、`summationPoint`、`yAxis`。异常 RangeError。
- `PlyStackPlotOptions.setValues(...)`：`renderStyle`（WIRE_FRAME/FILLED/SHADED，注意此处是 WIRE_FRAME 带下划线）、`showEdges/edgeStyle/edgeThickness`、`plyDisplay`（UNSYMMETRIC/SYMMETRIC 阶梯）、`startLayer`(1)、`numLayers`(30)、`evenNumPlyColor`("#A2B3FF")/`oddNumPlyColor`("#ECC9AD")、`showFibers/fiberColor/fiberStyle/fiberThickness/fiberSpacing`(0.1)、`showReferencePlane/showReferenceOutline` 系列、`showMaterialNames/showOrientationNames/showStateBlock/showPlyNames/showThicknessLabels/showIntPoints` 及各颜色、`translucency/translucencyFactor/translucencySort`、`sizeX`(1.5)/`sizeY`(1.0)/`sizeZ`(0.8)。
- `DetailPlotOptions` 成员：仅 `plyStackPlotOptions`（无构造函数，随 Viewport 创建）。
- `MdbData` 成员：`stepPeriods`、`steps`（MdbDataStep repository，只读）、`instances`（MdbDataInstance repository，只读）；`MdbDataStep.frames`（MdbDataFrameArray，每步一帧）；`MdbDataFrame` 无成员；`MdbDataInstance.name`。
- Plug-in 注册命令：用于在 Plug-ins 菜单或 toolbox 注册 kernel/GUI 插件；具体命令见《Abaqus GUI Toolkit Reference Guide》。

## 代码示例
```python
import visualization
# 聚合访问 ODB 显示选项：改张量符号颜色区间数
vp = session.viewports['Viewport: 1']
vp.odbDisplayOptions.symbolOptions.setValues(tensorIntervalNumber=16)
# 剖切面三段渲染：面上用独立 OptionArg
arg = visualization.OptionArg(renderStyle=SHADED, fillColor='Grey')
vp.odbDisplayOptions.viewCutOptions.setValues(
    onOptions=arg, useOnOptions=ON)
# 读诊断：检查数值奇异是否收敛
nps = session.odbData['Job-1.odb'].diagnosticData.numericalProblemSummary
if not nps.convergedZeroPivots:
    print('zero pivots:', nps.numberOfZeroPivots)
```
- **说明**：演示 OdbDisplayOptions 聚合访问、OptionArg 配合 ViewCutOptions、数值问题摘要读取（示例中 viewCutOptions 的挂接路径以文档成员体系为准）。

## 常见误区
- **把 OptionArg 与 setValues 混淆**：OptionArg 用构造函数 `visualization.OptionArg(...)` 创建，不是 setValues 修改。
- **PlyStackPlotOptions.renderStyle 取值写错**：该对象用 `WIRE_FRAME`（带下划线），与 DGCommonOptions 的 `WIREFRAME` 不同。
- **even/odd ply 颜色按真实铺层号理解**：文档注明编号基于"显示的 ply"而非 layup 中实际 ply 号。
- **期望 MdbDataStep 有多帧**：MDB 数据每个 step 只有一个 frame，多帧只在 ODB 数据中。
- **OdbAuxiliaryData.nodeLables 拼写**：原文即 `nodeLables`（非 nodeLabels），访问时按文档拼写核对。

## 要点速记
1. 视口 ODB 绘图选项统一从 `session.viewports[name].odbDisplayOptions` 六个聚合成员进入。
2. 诊断数据按 step → increment → attempt 三层只读层级读取。
3. 剖切三段渲染用 OptionArg + use*Options 开关成对设置。
4. 检查数值问题先看 `numericalProblemSummary` 的三个 converged* 布尔。
5. 层合板堆叠图默认显示 30 层、从第 1 层起、纤维显示开。
6. 插件注册命令在 GUI Toolkit 参考指南，不在本手册展开。

## 关联
- **ch055**：Plot Options（1/2），BasicOptions、OdbData 与诊断数据入口。
- **ch059**：CompositeLayup/CompositePly，与 PlyStackPlot 对应的模型侧对象。
- **ch063**：Session object（session.mdbData/odbData 的挂载点）。
- **外部概念**：Abaqus/Viewer 视图剖切（view cut）与自由体切（free body cut）。
