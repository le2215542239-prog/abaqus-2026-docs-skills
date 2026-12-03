# Chapter 069: Python commands / Step commands (output)

> 来源：Abaqus Scripting Reference Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：DiagnosticPrint、FieldOutputRequest、FieldOutputRequestState、HistoryOutputRequest、HistoryOutputRequestState、IntegratedOutputSection、Monitor、Restart、TimePoint object

## 核心要点
本章覆盖分析步的输出控制对象：场/历史输出请求（FieldOutputRequest/HistoryOutputRequest 及其 State）、诊断打印（DiagnosticPrint）、自由度监控（Monitor）、重启写盘（Restart）、时间点集合（TimePoint）、积分输出截面（IntegratedOutputSection）。控制 ODB 写出内容时必查。

## 关键概念
- **FieldOutputRequest**：`mdb.models[name].FieldOutputRequest(name, createStepName, ...)`；对应 *OUTPUT, FIELD；默认模型级 repository `fieldOutputRequests` 自带 'F-Output-1'。
- **HistoryOutputRequest**：对应 *OUTPUT, HISTORY；region 为 surface 时该面必须在 general contact 面域内。
- **State 对象**：每个请求成员有对应 `xxxState`（UNSET/SET/UNCHANGED）传播状态；`status` 取 NOT_YET_ACTIVE/CREATED/PROPAGATED/MODIFIED/DEACTIVATED/NO_LONGER_ACTIVE/TYPE_NOT_APPLICABLE/INSTANCE_NOT_APPLICABLE；`frequencyType`（只读）取 FREQUENCY/NUMBER_INTERVALS/TIME_INTERVAL/TIME_POINT/MODES。
- **输出频率四种互斥方式**：frequency（按增量，Int 或 LAST_INCREMENT）、numIntervals（默认 20）、timeInterval（Float 或 EVERY_TIME_INCREMENT）、timePoint（TimePoint 对象名）。
- **DiagnosticPrint**：`mdb.models[name].steps[name].DiagnosticPrint(...)`，对应 *DIAGNOSTICS；Explicit 列（allke/criticalElement/dmass/etotal/mass）与 Standard 项（contact/modelChange/plasticity/residual/solve）分开。
- **Monitor**：监控单点自由度（.sta 文件）；dof 取 U1–U3、UR1–UR3、WARP、FLUID_PRESSURE、ELECTRICAL_POTENTIAL、NT11–NT30（传热，mass diffusion 不可用）、NN11–NN30（仅 mass diffusion）。
- **Restart**：numberIntervals（Standard 默认 0 / Explicit 默认 1）、timeMarks、overlay（Standard 默认 OFF / Explicit 默认 ON）、frequency（仅 Standard）。
- **IntegratedOutputSection**：*INTEGRATED OUTPUT SECTION，对某 surface 上内力积分输出。

## 命令与 API
- `FieldOutputRequest(name, createStepName, region=MODEL, variables=PRESELECT, frequency=1, modes=ALL, timeInterval=EVERY_TIME_INCREMENT, numIntervals=20, timeMarks=OFF, boltLoad='', sectionPoints=DEFAULT, interactions=None, rebar=EXCLUDE, filter=None, directions=ON, fasteners='', assembledFastener='', assembledFastenerSet='', exteriorOnly=OFF, layupNames=None, layupLocationMethod=SPECIFIED, outputAtPlyTop=False, outputAtPlyMid=True, outputAtPlyBottom=False, position=INTEGRATION_POINTS)`：variables 为变量名序列或 PRESELECT/ALL；rebar 取 EXCLUDE/INCLUDE/ONLY；filter 取 ANTIALIASING 或过滤器名；position 取 INTEGRATION_POINTS/AVERAGED_AT_NODES/CENTROIDAL/NODES；layupLocationMethod 取 ALL_LOCATIONS/SPECIFIED/TYPED_IN；exteriorOnly 仅 region=MODEL 有效。
- `HistoryOutputRequest(name, createStepName, region=MODEL, variables=PRESELECT, frequency=1, modes=ALL, timeInterval=EVERY_TIME_INCREMENT, numIntervals=20, boltLoad='', sectionPoints=DEFAULT, stepName='', interactions=None, contourIntegral=None, numberOfContours=0, stressInitializationStep=None, contourType=J_INTEGRAL, kFactorDirection=MTS, rebar=EXCLUDE, integratedOutputSection='', springs=None, filter=None, fasteners='', assembledFastener='', assembledFastenerSet='', sensor=OFF, useGlobal=True)`：contourType 取 J_INTEGRAL/C_INTEGRAL/T_STRESS/K_FACTORS；kFactorDirection（MTS/MERR/K110）仅 K_FACTORS 有效；springs/interactions 序列只能含一个 String。
- `DiagnosticPrint(allke=ON, criticalElement=ON, dmass=OFF, etotal=OFF, contact=ON, modelChange=OFF, plasticity=OFF, residual=ON, frequency=1, solve=ON, mass=OFF)`：dmass 默认 OFF 但模型含质量缩放时默认 ON。
- `Monitor(node, dof, frequency)`（全必填，frequency 仅 Standard）。
- `Restart(numberIntervals=0, timeMarks=OFF, overlay=OFF, frequency=0)`。
- `TimePoint(name, points)`：points 为 Floats 序列的序列；异常 InvalidNameError/RangeError。
- `IntegratedOutputSection(name, surface=None, refPoint=None, refPointAtCenter=OFF, refPointMotion=INDEPENDENT, localCsys=None, projectOrientation=OFF)`：refPoint 为 Region 或 None（全局原点）；refPointMotion 取 INDEPENDENT/AVERAGE_TRANSLATION/AVERAGE；projectOrientation 把坐标系 1 轴投影为面法向（非平面用最小二乘拟合面）。

## 代码示例
```python
m = mdb.models['Model-1']
# 场输出：S、U，每 10 增量，只写外表面
m.FieldOutputRequest(name='F-Out', createStepName='Load',
    variables=('S', 'U'), frequency=10, exteriorOnly=ON)
# 历史输出：某点反力
m.HistoryOutputRequest(name='H-RF', createStepName='Load',
    region=m.rootAssembly.sets['Support'], variables=('RF1', 'RF2'),
    numIntervals=50)
# 诊断：Standard 步打开塑性失败输出
m.steps['Load'].DiagnosticPrint(plasticity=ON, residual=ON, frequency=1)
# 重启：每 5 增量写一次
m.steps['Load'].Restart(frequency=5, overlay=ON)
# 时间点输出
m.TimePoint(name='TP1', points=((0.1,), (0.5,), (0.9,), (1.0,)))
```
- **说明**：演示场/历史输出请求、诊断打印、重启请求、时间点对象的典型创建。

## 常见误区
- **frequency 与 numIntervals 混用**：四种频率方式互斥，最后设置的生效（看 frequencyType）。
- **timeMarks 误解**：OFF 时在间隔后最近增量写出，ON 时才在精确时刻写出。
- **Restart 参数跨求解器误用**：frequency 仅 Standard；numberIntervals/overlay 两者默认值不同。
- **springs/interactions 给多项**：这两个参数序列只能含一个 String。
- **kFactorDirection 在非 K_FACTORS 下设置**：仅 contourType=K_FACTORS 有效。

## 要点速记
1. 场输出默认 PRESELECT、每增量写；数值大时用 numIntervals 控制文件大小。
2. State 对象的 status 反映请求在步间的传播状态；改请求用 setValues 或 deactivate。
3. Explicit 诊断看 allke/etotal/质量缩放列；Standard 诊断看 residual/contact/plasticity。
4. 监控单自由度用 Monitor，输出到 .sta。
5. 精确定点输出用 TimePoint + timePoint 参数。
6. 截面合力/合力矩用 IntegratedOutputSection + HistoryOutputRequest.integratedOutputSection。

## 关联
- **ch065/ch066**：步创建（createStepName 引用）。
- **ch067**：Step miscellaneous（sensor 与 StepControl 配合 HistoryOutputRequest.sensor）。
- **ch026**：Filter commands（filter 参数引用的输出过滤器）。
- **外部概念**：*OUTPUT, FIELD/HISTORY、*RESTART, WRITE、*MONITOR keyword。
