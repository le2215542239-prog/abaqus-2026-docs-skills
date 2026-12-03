# Chapter 001: 前言与更新说明

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Abaqus Analysis Guide、What's New

## 核心要点
本章介绍 Abaqus Analysis Guide 的定位（说明可用分析类型与各种分析技术），并按功能递送（FD）版本梳理 Abaqus 2024 GA 至 2025 FD04 的重要新特性。查阅时机：确认某功能在当前版本是否可用、了解版本行为差异。

## 关键概念
- **Abaqus Analysis Guide**：描述静态应力分析、动力学、特征值提取等分析类型，以及子模型、单元删除、结果导入等分析技术；属 Abaqus 文档集的一部分，可下载 PDF。
- **FD（Functional Delivery）版本**：SIMULIA 按 FD 节奏递送新功能（如 2025 FD03 = 2025 年 6 月）。
- **HMP（Hybrid-Memory-Parallel）模式**：MPI + 线程混合并行，跨多计算节点扩展。
- **PRX-Fatigue criterion**：循环载荷下分层扩展的判据，收敛性优于传统 VCCT。

## 命令与 API / 新功能要点
按版本逆序的更新（均来自 What's New 页）：

**2025 FD04（2025-08）**
- 基于四面体自适应重网格的线弹性疲劳裂纹扩展半自动化流程（Paris Law 驱动）。
- 通用子模型接口支持 shell-to-shell 与 shell-to-solid 子模型（内部自动生成分布耦合）。
- 增材制造模拟自动生成内置 parameter/property table types 与 event series types 定义（SIM 格式输出时仍需显式定义）。

**2025 FD03（2025-06）**
- subspace iteration 特征值求解器 MPI 并行（频率提取与屈曲），Lanczos 屈曲分析 MPI 并行；Linux ≥32 核时自动切换 HMP。
- GPU AMG 迭代求解器支持多 NVIDIA GPU（对称/非对称系统，无 Lagrange 乘子约束）；峰值显存估算：`(ɑ × 80 × 12 × DOF × 1E-9 + β) GB`（ɑ≈2.5–4）。
- 支持从前一分析导入全部带 section 定义的 element sets（默认方式，见 `*IMPORT`）。

**2025 FD02（2025-04）**
- 伴随疲劳设计响应与灵敏度（Abaqus + fe-safe 联合流程）。
- 新电池参数表类型：`ABQ_EChemPET_Electrode_FluidVF_BrugExp`、`ABQ_EChemPET_Electrode_SolidVF_BrugExp`（Bruggeman 指数）。
- 特征值提取后处理：可用 restart 分析提取节点/单元变量（不支持能量类变量）。

**2025 FD01（2025-01）**
- PRX-Fatigue 分层扩展判据；稳态动力学全系列支持等效辐射功率输出（`ERPWR`/`ERPWRDEN`/`ALLERPWR`/`ERPAC`，配 `*EQUIVALENT RADIATED SURFACE PROPERTIES`）。
- 任意 Standard/Explicit 导入组合中导入 fluid cavity 状态。
- Lanczos 特征值求解器对耦合声-固分析的 MPI 并行；SPH 粒子并行接触输出；AMS 全恢复性能改进（多 MPC 模型）。
- 增材制造 scan pattern 可按 element set 指派；DEM 粒子聚类（cluster）表示任意颗粒形状（仅 DMP）；柔性体生成性能大幅提升。

**2024 系列**
- 瞬态伴随灵敏度支持应力/塑性应变单元设计响应与用户子程序 `UELEMDRESP`。
- 结构-结构协同仿真关键词接口变更：`*CO-SIMULATION, PROGRAM=ABAQUS` 与 `*CO-SIMULATION CONTROLS` 被弃用（推荐增强子循环法）。
- 导入分析支持 full-model 输入格式；tie 约束按原始构形重建。
- 显式不排水孔压-应力分析；迭代求解器新区域分解算法提升收敛。
- `*REDUCED BASIS GENERATE`：为 Simpack 非线性柔性多体系统生成缩减基（写 `.sim`/`.fbi`）。
- 随机响应分析性能改进与频率分割（frequency split）技术；AMS 求解器 GPU 加速。
- 模态稳态动力学可扩展 spectral solver（特定黏性阻尼情形）。
- beam-to-shell 子模型；**2024 GA 起 Abaqus Python 基于 Python 3.10**（不再为 Python 2.7）。
- 直接稳态动力学伴随灵敏度支持 sizing 优化（beam radii、shell thicknesses）。

## 参考表
用户自定义电化学界面电流密度子程序（What's New 表）：

| 参数表类型 | 用户子程序 |
|---|---|
| `ABQ_EChemPET_Electrode_Particle_IBVUser` | `UECHEMECDBV`（Butler-Volmer） |
| `ABQ_EChemPET_Electrode_Particle_IDissUser` | `UECHEMECDDISS`（电极溶解） |
| `ABQ_EChemPET_Electrode_Particle_ILPLUser` | `UECHEMECDLPL`（析锂） |
| `ABQ_EChemPET_Electrode_Particle_ISEIUser` | `UECHEMECDSEIREFORM`（SEI） |

## 常见误区
- **用 SIM 格式输出增材制造模型时省略表类型定义**：内部自动生成机制不覆盖 SIM 输出，仍需在输入文件显式提供定义。
- **在单 GPU 上跑大模型 GPU 迭代求解器**：显存需求随矩阵非零元数增长，多 GPU 版本才是去限方案。

## 要点速记
1. 查新功能先看 What's New 的 FD 版本号，再核对正文相关章节。
2. 2024 GA 起脚本为 Python 3.10，旧 Python 2 脚本需迁移。
3. 大特征值问题优先考虑 Lanczos/subspace 的 HMP 并行执行。
4. `PROGRAM=ABAQUS` 协同仿真接口已弃用，改用显式场交换配置。
5. 特征值提取后处理可用 restart 定向输出，省磁盘。

## 关联
- **ch002**：分析过程总览与求解器选择，承接前言的分析类型介绍。
- **ch008**：结果导入/导出、子模型，对应 What's New 中 import 与 submodeling 增强。
- **外部概念**：SIMULIA FD 发布节奏、HPC 混合并行（MPI+OpenMP）。
