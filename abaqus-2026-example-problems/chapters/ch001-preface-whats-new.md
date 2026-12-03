# Chapter 001: 前言与更新说明

> 来源：Abaqus Example Problems Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Example Problems Guide（总览）、What's New

## 核心要点

本章说明 Example Problems Guide 的定位（面向非平凡物理问题的已求解例题集）、如何用 `abaqus fetch` 取出随发行版附带的输入文件复现例题，以及 2024–2026 各发行版新增/更新的例题清单。当需要找一个"同类问题怎么建模"的官方范例、或想知道某版本新增了哪些例题时查本章。

## 关键概念

- **Example Problems Guide**：例题集，每个例题说明"为什么收录"并带领读者走标准分析流程——单元与网格选择、材料模型、结果讨论；很多例题给出多种单元类型/网格密度的变体。
- **abaqus fetch**：从 Abaqus 发行版自带的压缩档案中提取输入文件的实用工具。
- **findkeyword**：在例题输入文件库中按用户指定内容（keyword）检索输入文件的工具，见 "Querying the Keyword/Problem Database"。
- **Abaqus Benchmarks Guide**：基准题集（如 NAFEMS 外部基准），用于证明精度与收敛性。
- **Abaqus Verification Guide**：验证题集，验证数值模型实现是否对各选项产生预期结果；新版本发布前对三本指南全部例题做回归验证。
- **.psf / .f 文件**：参数化研究脚本（parametric study script）与用户子程序（user subroutine），可用与 .inp 相同的方式 fetch。

## 命令与 API

- `abaqus fetch job=<文件名>`：提取指定输入文件，例如：

```text
abaqus fetch job=boltpipeflange_3d_cyclsym.inp
```

- 省略扩展名可一次取出某个问题的全部文件：`abaqus fetch job=<问题名>`。
- `.psf`、`.f` 文件同样用 `abaqus fetch job=xxx.psf` / `abaqus fetch job=xxx.f` 提取。
- 复现文档图形结果时，可能需要调整 step time、display options、output requests、solver precision、output frequency 等选项。

## 代码示例

本指南例题不提供脚本代码片段，例题主体为 Abaqus 输入文件（.inp），按上面的 `abaqus fetch` 命令取得。

- **说明**：本章无代码示例；例题复现入口是输入文件而非 Python 脚本。

## 参考表

What's New：近期版本新增/更新例题一览（2024 GA 起）：

| 版本 | 时间 | 新增/更新例题 | 说明 |
| --- | --- | --- | --- |
| 2026 GA | 2025-11 | 无 | 无增强 |
| 2025 FD04 | 2025-08 | 无 | 无增强 |
| 2025 FD03 | 2025-06 | Fully Coupled Thermal-Electrochemical-Structural Analysis in Batteries | 锂电池在机械约束下的全耦合热-电化学-结构多物理/多尺度例题（Abaqus/Standard） |
| 2025 FD03 | 2025-06 | Tread Wear Simulation in Abaqus/Standard（更新） | 在 steady-state transport 步中用更简方法算胎面磨损：接触面上照常指定磨损属性，磨损由内部计算，**不再需用户子程序**，且可输出磨损距离可视化 |
| 2025 FD02 | 2025-04 | Steady-State Dynamic Analysis of a Vehicle Body-in-White Model | 频变结构阻尼（<50 Hz 时 s=0.01，>100 Hz 时 s=0.1，中间线性过渡）的稳态动力学例题 |
| 2025 FD02 | 2025-04 | Modeling of a Silicon Piezoresistive Pressure Sensor | 压阻材料模型模拟硅压阻压力传感器 |
| 2025 FD01 | 2025-01 | Particle Cluster Drop | DEM 中用颗粒 cluster 描述石灰石骨料非球形、重力落至刚性地面 |
| 2025 FD01 | 2025-01 | PDF Guides Available | 自 2025 FD01 起 PDF 指南随每次 HTML 发行更新，可从各指南总览页下载 |
| 2024 FD04 | 2024-08 | Modeling the Watts Test of Adhesives | Watts 试验测聚合收缩：圆盘试样夹在两玻璃板间，演示胶粘剂固化过程建模 |
| 2024 FD03 | 2024-06 | Prediction of Cure-Induced Spring-In of an Angle Bracket | 多尺度技术 + 固化建模预测角撑板固化回弹（spring-in） |
| 2024 FD01 | 2024-02 | Failure of Blunt Notched Fiber Metal Laminates | 钝缺口纤维金属层合板准静态失效，多尺度建模 |

## 常见误区

- **以为例题必须从零建模**：所有输入文件随发行版附带，直接 `abaqus fetch` 取得再改，比手写快且参数有据可查。
- **期望 fetch 出的 .inp 直接复现文档图片**：文档图形结果可能依赖输出频率、步长等显示选项，需自行调整输出请求才能重现。
- **混淆三本指南**：Example（怎么建模）≠ Benchmarks（对外部基准的精度证据）≠ Verification（数值实现正确性）；选错指南会找不到想要的东西。

## 要点速记

1. 找同类问题的官方范例，先用 `findkeyword` 按 keyword 检索输入文件库。
2. 复现例题先 `abaqus fetch job=<问题名>`（不带扩展名取全部文件）。
3. 每个例题先读"为什么收录"段落，再对照单元/材料/结果讨论建立建模思路。
4. 版本升级后查 What's New，确认相关例题是否被更新（如胎面磨损 2025 FD03 改为免子程序方案）。
5. 需要 PDF 离线版时，从指南总览页直接下载。

## 关联

- **ch015**：2025 FD03 新增的电池全耦合热-电化学-结构例题即在本章 What's New 中列出。
- **ch011**：胎面磨损例题的新建模方法源自本章 2025 FD03 更新。
- **ch009**：白车身稳态动力学频变阻尼例题源自 2025 FD02 更新。
- **外部概念**：Abaqus Benchmarks Guide、Abaqus Verification Guide、NAFEMS 基准。
