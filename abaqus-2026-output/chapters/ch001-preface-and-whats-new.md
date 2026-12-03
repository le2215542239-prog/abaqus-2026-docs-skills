# Chapter 001: 前言与更新说明

> 来源：Abaqus Output Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Output Guide（概览）、What's New、About Output、Output to the Data and Results Files

## 核心要点
本章介绍 Abaqus 分析可生成的全部输出文件类型（.dat/.odb/.sim/.sel/.fil/.msg/.sta）、2026 版本新增输出变量，以及向 data 文件和 results 文件请求打印输出的规则。需要理解"结果写到哪个文件、用什么格式、如何控制频率"时查本章。

## 关键概念
- **data file（job-name.dat）**：文本文件，含输入文件处理器生成的模型/历程定义信息；Abaqus/Standard 中还可含表格化结果输出。
- **output database（job-name.odb）**：中性二进制文件，可跨平台直接拷贝；供 Abaqus/CAE（Abaqus/Viewer）可视化后处理与诊断信息查看。
- **SIM database（job-name.sim）**：供 3DEXPERIENCE 平台 Physics Results Explorer app 高性能后处理；只有 SIM 格式可导入 3DEXPERIENCE。
- **selected results file（job-name.sel）**：Abaqus/Explicit 专有，存用户选定结果，再转换为 .fil。
- **results file（job-name.fil）**：供外部后处理程序读取的结果文件；Abaqus/Standard 直接写，Abaqus/Explicit 由 .sel 转换生成。
- **message file（job-name.msg）**：求解过程诊断消息文本文件，自动写出。
- **status file（job-name.sta）**：分析进度状态文件；Abaqus/Standard 每增量一条 80 字符记录；Abaqus/Explicit 还含稳定时间增量诊断。
- **field output / history output**：ODB 中两类输出——field 面向大模型范围、低频（云图、变形图）；history 面向小范围、高频（X–Y 曲线）。

## 命令与 API
本章以概念为主，涉及的控制入口（详细语法见后续章节）：

| 控制项 | 说明 |
| --- | --- |
| 输入文件 echo | 默认不回显到 .dat；assembly 模型回显为 flattened input file |
| `average_by_section` | 环境参数，设为 `ON` 时节平均分区考虑属性值（性能差），默认 `OFF` |
| `EL FILE` / `NODE FILE` 等 | Abaqus/Standard 请求 .fil 输出的 keyword（.fil 中每个 element 请求行前置 element header 记录） |
| `SECTION PRINT, NAME=..., SURFACE=...` | Abaqus/Standard 截面（自由体图）输出到 .dat |
| ascfil | 执行程序设施，将二进制 .fil 转 ASCII（job-name.fin） |
| `oldjob` 参数 | 提交后处理重启动分析时指定原作业名 |
| UVARM / SDVn | Abaqus/Standard 用户自定义输出变量（子程序 UVARM）与解相关状态变量 |

## 代码示例
```text
*HEADING
Section print example
...
*SURFACE, NAME=surface_name
（数据行：定义构成截面的单元及面）
...
*STEP
...
*SECTION PRINT, NAME=section_name, SURFACE=surface_name, ...
...
*END STEP
```
- **说明**：演示 Abaqus/Standard 中用 element-based surface 定义截面并请求截面输出（自由体图 SOF/SOM/SOCF 等）的典型 keyword 序列；重启动分析中也可用 `*RESTART, READ` 后补定义 surface 仅用于 section output。

## 参考表
What's New（2026 GA，2025 年 11 月）新增输出变量（均为 Field/History 可用，不写 .fil/.dat，除注明外）：

| 变量 | 含义 | 产品 |
| --- | --- | --- |
| CEEQNET / CEEQNETk | 全部/第 k 个网络的等效蠕变应变（parallel rheological framework） | Standard & Explicit |
| CEEQSSNET(k) | 使用 modified Darveaux 蠕变律网络的稳态等效蠕变应变 | Standard & Explicit |
| SDEFRESNET(k) | 使用 Anand 蠕变律网络的变形抗力 | Standard & Explicit |
| ALLERPWR | 面板等效辐射声功率（仅 History） | Standard |
| ERPAC / ERPWR / ERPWRDEN | 结构表面复声压 / 等效辐射功率 / 功率密度 | Standard |
| SOC_i / SOC | 粒子 i 的荷电状态 / 区域当前荷电状态 | Standard |
| UVARPT(n) / UVARE(n) | 单元用户自定义输出变量 | Standard |

PDF 指南自 2025 FD01 起随每个 HTML 版本更新，可从各指南概览页下载。

## 常见误区
- **以为 ODB 默认双精度**：ODB 浮点数据默认单精度；节点 field 输出可选双精度。SIM 中仅节点坐标为双精度。
- **在含 SIM 不支持选项的分析中写 SIM 格式**：会导致分析报错终止或结果受限（具体选项清单在提取文本中缺失）。
- **用旧版 Abaqus/CAE 打开新版 ODB**：不行；旧版 ODB 可在新版 CAE 中打开（自动转换）。
- **对 collapsed side/face 的二阶单元外推节点值**：不应外推，精度不可靠。
- **在带随时间转动的 concentrated follower force 的分析中信任 ALLWK**：Abaqus/Standard 外功计算可能不准，进而 ETOTAL 不准。
- **期望能量平衡严格守恒**：各项积分精度不一（梯形二阶 vs 后差一阶），接触冲击等间断下总能量可能漂移。

## 要点速记
1. 记住七个输出文件的分工：.dat 打印、.odb 可视化、.sim 3DEXPERIENCE、.sel→.fil 外部后处理、.msg 诊断、.sta 进度。
2. 默认浮点精度：ODB/SIM 单精度（SIM 坐标例外）；.fil 精度跟随求解器（Standard 恒双精度）。
3. 输出请求默认延续到后续 step；general 与 linear perturbation step 的输出请求相互独立、不跨界传播。
4. Abaqus/CAE 提交的分析不产生 results file，且 .dat 内容不可在 CAE 内控制。
5. 减小 .fil 体积：同类型单元变量尽量合并到同一请求行（避免多余 type 1/type 85 记录）。
6. 零增量（step 起点）结果文件输出须显式请求；驱动 submodel 时强烈建议请求。
7. 用重启动后处理提取额外输出时频率设置无效，需逐增量（或 iteration/cycle）指定。

## 关联
- **ch002**：ODB 输出的具体请求方式（频率、精度、filter、integrated output 等）。
- **ch003 / ch004**：Abaqus/Standard 与 Abaqus/Explicit 可用输出变量标识符全集。
- **ch005 / ch006**：results file 的记录格式与访问例程。
- **外部概念**：Restarting an Analysis；Node-Based Submodeling；3DEXPERIENCE Physics Results Explorer。
