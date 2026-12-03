# Chapter 001: 前言与更新说明（Abaqus Verification Guide / What's New）

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Verification Guide、What's New

## 核心要点

本章说明 Verification Guide 的定位、与其他算例集的关系、输入文件获取方式，以及 Abaqus 2026 新增的验证算例。开始任何分析前应先查本章，确认将要使用的功能已被验证到何种程度。

## 关键概念

- **Verification Guide**：大量小型测试算例，证明数值实现对一个或数个明确定义的选项产生预期结果；算例小到可高效运行，结果可与独立解析解或实验结果对比。
- **Abaqus Benchmarks Guide**：外部机构（如 NAFEMS）定义的基准题，证明软件能复现外部基准结果；验证精度与收敛性。
- **Abaqus Example Problems Guide**：含复杂物理问题的完整求解示例，用于学习非平凡仿真的建模方法。
- **发布质量流程**：每个 Abaqus 新版本发布前，会运行并验证 Verification、Example Problems、Benchmarks 三份指南中的全部算例。
- **abaqus fetch**：从发行版压缩包中提取算例输入文件的实用程序。
- **findkeyword**：在输入文件数据库中检索包含指定 keyword 输入的算例文件。

## 命令与 API

- `abaqus fetch job=<文件名>` — 提取指定输入文件，如 `abaqus fetch job=ec12afe1.inp`（提取"无约束单元特征值提取"算例）。
- `abaqus fetch job=<文件名（去掉扩展名）>` — 一次提取某算例的全部文件。
- 支持提取的参数化脚本与用户子程序：`.psf`（parametric study script）、`.f`（user subroutine）。
- `findkeyword` 实用程序 — 按用户指定输入检索算例数据库，详见 "Querying the Keyword/Problem Database"。

## 使用规则

- 输入文件随 Abaqus 发行版以压缩归档形式附带，不直接可见，必须用 `abaqus fetch` 提取。
- 复现文档中的图形结果可能需要修改选项：step time、display options、output requests、solver precision、output frequency 等。
- 用户在做分析前应熟悉三份指南，判断拟用功能已被验证的程度，再决定是否需要自行补充验证。

## 2026 版新增验证算例（What's New 摘要）

2026 GA（2025 年 11 月）新增验证算例覆盖以下功能：

- **Mullins effect with hyperfoam + large-strain viscoelasticity**：Abaqus/Standard 中用 Ogden-Roxburgh Mullins 模型捕捉循环加载下聚合物的滞后与卸载应力软化。
- **VUTRSNETWORK**：验证传入用户子程序的变量，结果与 Abaqus/Explicit 原生 temperature-time shift 一致。
- **Anand creep model（parallel rheological framework）**：四个粘弹性网络之一用 Anand 律，Standard 与 Explicit 结果吻合良好。
- **Kamal cure model**：固化建模，参数随场变量变化。
- **结构阻尼**：常数及频率相关 structural damping 的稳态动力学单单元验证，与等效粘弹性结果一致。
- **Paperboard material model**、**Hencky strain energy hyperelasticity（Explicit）**、**band-limited damping**。
- **接触与耦合**：general contact 的 contact wear、step cycling controls；distributing coupling 共线 cloud nodes 带转动自由度的约束形成；SLIPRING 更新接触角。
- **单元与子程序**：B21/B31/B32OSH/B33H 用户指定节点法向；UMAT/UHYPER/UHYPER_STRETCH/VUHYPER 网络标识传参；UVAREL 与 getElMPtVar、*ELEMENT USER OUTPUT VARIABLES；UEXPAN 场膨胀。
- **其他**：C3D8R→PC3D（SPH）单轴拉伸转换精度；undrained pore fluid flow；tangent/secant thermal expansion；bending stabilization；piezoresistive effect 一维电流；结果多次传递（Standard↔Explicit）；adjoint fatigue（Abaqus + fe-safe）。
- **文档**：自 2025 FD01 起 PDF 指南随每版 HTML 更新，可从各指南概览页下载。

## 常见误区

- **直接修改默认输出设置期待与文档图一致**：文档图的复现常需调整 step time / 输出频率等，属正常现象。
- **把 Verification 算例当作建模范例**：本指南算例为"小而准"，复杂物理建模应查 Example Problems Guide。
- **跳过三指南直接分析**：文档明确要求先做验证程度评估，否则无法判断所用功能的可信度边界。

## 要点速记

1. 分析前用 Verification Guide 核对拟用功能是否已被验证。
2. 用 `abaqus fetch job=xxx.inp` 提取算例，去扩展名可取全套文件。
3. 用 `findkeyword` 按 keyword 反查相关算例。
4. 外部权威基准（NAFEMS 等）查 Benchmarks Guide，学习复杂建模查 Example Problems Guide。
5. 每版 What's New 列出新增验证算例，升级后应复查所用功能的验证状态。

## 关联

- **ch003**：`ec12afe1.inp` 即"无约束单元特征值提取"算例的输入文件。
- **ch011**：Mullins effect、Anand creep、paperboard 等新增验证对应材料力学性能章节。
- **外部概念**：NAFEMS 基准、软件质量认证（qualification process）。
