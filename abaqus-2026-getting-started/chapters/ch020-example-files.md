# Chapter 020: Example Files

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Overhead hoist frame / Connecting lug / Skew plate / Cargo crane / Cargo crane – dynamic loading / Nonlinear skew plate / Stress wave propagation in a bar / Connecting lug with plasticity / Blast loading on a stiffened plate / Axisymmetric mount / Vibration of a piping system / Forming a channel / Shearing of a lap joint / Circuit board drop test

## 核心要点
本章（附录）为全书每个教程算例提供可复现的 Python journal 脚本，脚本随 Abaqus 发行版打包，可用 `abaqus fetch` 提取。查本章的场景：教程步骤跟不上时用脚本重建模型核对，或作为写 CAE 自动化脚本的范本。

## 关键概念
- **abaqus fetch**：从压缩归档中提取示例脚本的命令行工具。
- **journal / replay 脚本**：脚本式记录 CAE 操作，可直接运行重建完整模型数据库（.cae）。
- **Getting Started plug-ins**：部分算例也可经 `Plug-ins → Abaqus → Getting Started` 在 CAE 内直接运行。

## 命令与 API
提取与运行脚本：

```bash
abaqus fetch job=file_name.py
```

在 Abaqus/CAE 中运行：主菜单 File → Run Script，在 Run Script 对话框中选择文件并 OK。

脚本通用骨架（各算例一致）：

```python
from abaqus import *
from abaqusConstants import *
session.viewports['Viewport: 1'].makeCurrent()
session.viewports['Viewport: 1'].maximize()
session.journalOptions.setValues(replayGeometry=COORDINATE,
    recoverGeometry=COORDINATE)
from caeModules import *
Mdb()
```
- **说明**：`replayGeometry=COORDINATE` 使回放按坐标而非拾取位置定位几何，保证脚本可重复执行。

## 参考表
算例脚本一览（文件名以 gsi_* 开头，如 gsi_channel_caemodel.py、gsi_lap_joint_caemodel.py）：

| 算例 | 对应章节 | 脚本演示的 API 要点 |
| --- | --- | --- |
| Overhead hoist frame | ch003–004 | 桁架建模全流程 |
| Connecting lug / plasticity lug | ch006–007, ch014 | 实体划分网格、Plastic(table=...) |
| Skew plate / nonlinear skew | ch008, ch011 | 壳单元、材料方向、Nlgeom |
| Cargo crane（静/动） | ch009, ch010 | 梁截面/profile、频率步 |
| Stress wave in a bar | ch012–013 | ExplicitDynamicsStep、波传播 |
| Blast on stiffened plate | ch014 | tabular amplitude、S4R |
| Axisymmetric mount | ch014–015 | 超弹性试验数据、CAX4H |
| Piping vibration + restart | ch016 | Frequency 步、restart job |
| Forming a channel | ch017, ch019 | SurfaceToSurfaceContactStd、SmoothStepAmplitude、massScaling、springback（独立脚本 gsi_channel_caemodel_spring.py：InitialState 传递 + VelocityBC） |
| Lap joint shear | ch017 | general contact（ContactStd + useAllstar=ON）、随附塑性数据文件 lap-joint-alum.txt / lap-joint-titanium.txt |
| Circuit board drop test | ch018 | General contact（Explicit）、tie、点质量、ANTIALIASING 滤波 |

## 代码示例
```python
# 成形算例中的典型调用（摘自 gsi_channel_caemodel.py，节选）
mdb.models['standard'].StaticStep(name='Holder force', previous='Initial',
    timePeriod=1, maxNumInc=100, initialInc=0.05, minInc=1e-05,
    amplitude=RAMP, extrapolation=LINEAR, nlgeom=ON)
mdb.models['standard'].SurfaceToSurfaceContactStd(name='Punch-Blank',
    createStepName='Initial', main=region1, secondary=region2,
    sliding=FINITE, interactionProperty='NoFric')
mdb.models['explicit'].SmoothStepAmplitude(name='smooth1', timeSpan=STEP,
    data=((0.0, 0.0), (0.0001, 1.0)))
mdb.models['explicit'].steps['Holder force'].setValues(massScaling=((
    SEMI_AUTOMATIC, regionDef, AT_BEGINNING, 5.0, 0.0, None, 0, 0, 0.0,
    0.0, 0, None), ))
```
- **说明**：脚本同时演示 Standard 接触对定义与 Explicit 准静态加速（smooth 幅值 + semi-automatic mass scaling）；回弹脚本用 `InitialState(fileName='expChannel', endStep=LAST_STEP, endIncrement=STEP_END, ...)` 导入成形末态。

## 常见误区
- **手工照抄脚本当通用模板**：journal 脚本含大量 findAt 坐标拾取与视口操作，是为复现特定模型录制的，通用化需重构。
- **忘记先 fetch**：脚本不在 CAE 默认目录，须先用 abaqus fetch 提取到当前目录。
- **Student/Learning Edition 差异**：个别脚本内含版本判断（检测 Student|Learning 时降低网格密度），直接运行需注意模型规模限制。

## 要点速记
1. 跟不上教程步骤时，fetch 对应脚本运行后立即得到基准模型。
2. 脚本是最好的 API 用法范本：查某操作怎么写，先查对应算例脚本。
3. 运行入口两个：命令行 `abaqus fetch` + CAE `File → Run Script`；或 Getting Started 插件。
4. 回弹/多阶段分析看 channel 的双脚本组织（成形 + springback 分离）。

## 关联
- **ch003–ch019**：各算例对应的教程正文章节。
- **abaqus-2026-cae-scripting skill**：深入 scripting API 时查阅。
- **外部概念**：Abaqus journal 文件（abaqus.rpy）、replay 机制。
