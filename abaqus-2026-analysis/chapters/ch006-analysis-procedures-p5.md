# Chapter 006: Analysis Procedures（5/5）

> 来源：Abaqus Analysis Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：ABQ_EChemPET/SET 剩余属性表、Coupled Pore Fluid Diffusion and Stress、Undrained Pore Fluid Flow and Stress、Geostatic Stress State、Mass Diffusion、Coupled Acoustic-Structural、Abaqus/Aqua、Annealing、One-Step Inverse Analysis

## 核心要点
本章收尾分析过程篇：电解液剩余属性表，以及岩土（孔压扩散/不排水/地应力）、质量扩散、声-固耦合、海洋工程（Aqua）、退火、钣金一步逆成形。做渗流固结、声学、海洋结构或冲压可行性分析时查阅。

## 关键概念
- **有效应力原理**：多孔介质按多相材料处理，网格附着在固相骨架上，孔隙流体可穿流。
- **孔隙压力自由度（dof 8）**：孔压扩散-应力分析的基本变量，共轭量为节点体积流率；孔压为负即部分饱和。
- **不排水条件（undrained）**：加载速率远快于排水速率时忽略流体扩散项；Abaqus/Explicit 可高效模拟打桩、液化等。
- **归一化浓度（activity）**：质量扩散的求解变量 φ = c/s（浓度/溶解度），不同材料界面处 φ 连续。
- **Geostatic step**：岩土分析第一步，验证/迭代初始地应力场与载荷边界的平衡。

## 命令与 API
**剩余电池属性表**：
- `ABQ_EChemPET_Electrolyte_MolarActivityCoeff_fPM`（1×1）：电解液摩尔活度系数。
- `ABQ_EChemPET_Electrolyte_Transference`（1×1）：迁移数。
- `ABQ_EChemPET_LogScale_Tabular`（1×1）：微观粒子扩散系数的对数值。
- `ABQ_EChemSET_CurrXchgDens_Tabular`（1×2）：固态电池 BV 交换电流密度（2 自变量，table definition）。
- `ABQ_EChemSET_dUdTEntropy_Tabular`（1×1）：OCP 随温度变化。
- `ABQ_EChemSET_OCPTabular`（1×1）：固态电极 OCP。
- `ABQ_EChemSET_Electrode_ElecCond_Tabular`（1×1）：固态电极固相电导率。

**岩土/渗流过程**：
- Coupled pore fluid diffusion/stress：单相部分或完全饱和流；可选总孔压或超孔压（含/不含流体重量）；用 coupled temperature–pore pressure displacement 单元可加传热（骨架/流体传导 + 流体对流）。典型问题：固结、隧道开挖、灌溉、土坝渗流（自由面）、生物组织水分迁移、埋置热源。
- Undrained pore fluid flow and stress（Abaqus/Explicit）：全饱和介质不排水条件；需孔液密度与多孔体积模量；适用动态分析。
- Geostatic：通常施加重力；初始应力应接近平衡，否则迭代可能失败；增强过程（enhanced procedure）可在初始应力未知时自动求平衡（限少量单元/材料，默认小位移容差，限值在提取文本中缺失）。

**其余过程**：
- Mass diffusion：扩展 Fick 方程，扩散由化学势梯度驱动（含 Soret 效应温度梯度项与压力应力梯度项）；D、s 或 κ 依赖浓度即非线性。
- Coupled acoustic-structural：声学单元仅在动态过程中激活；耦合用 tie 约束或（Standard）声学界面单元；可选 scattered wave（流体线性时）或 total wave 公式（空化等非线性时）；Explicit 支持空化与 CONWEP 空爆载荷；冲击分析建议双精度。
- Abaqus/Aqua：稳态流 + 重力波 + 风载作用于浸没结构；drag/inertia/buoyancy 按流体粒子速度加速度计算；露出水面/海底以下部分自动忽略载荷；特征值提取可加附加质量；载荷刚度本质非对称，几何非线性时用非对称求解器；三维时 z 轴必须竖直。
- Annealing（Explicit）：瞬时将应力、背应力、塑性应变、速度（多孔塑性含孔隙率）置零；无时间尺度，无需数据。
- One-step inverse：由最终构形反算毛坯初始形状（Hencky 形变理论，比例加载假设，忽略摩擦）；仅壳单元；需最终网格、初始板厚/材料、毛坯面网格、初始猜测（几何投影）、防刚体边界。

## 代码示例
```text
*STEP
*GEOSTATIC
...
*CLOAD / *DLOAD     ! 重力载荷在此步施加
...
*STEP
*SOILS              ! 耦合孔压扩散/应力（consolidation）
1.0, 100., 1e-5, 100.
```
- **说明**：岩土分析典型步序：`*GEOSTATIC` 建立初始地应力平衡，随后 `*SOILS`（孔压扩散固结）或 `*STATIC`。孔压单元自由度为 dof 8。

## 参考表
**渗流问题类型选型**：

| 问题 | 过程 |
|---|---|
| 饱和固结/开挖 | Coupled pore fluid diffusion/stress |
| 部分饱和（毛细吸排） | 同上（孔压为负） |
| 快速加载不排水（打桩、液化） | Undrained（Explicit） |
| 初始地应力平衡 | Geostatic（首步） |

## 常见误区
- **初始地应力远离平衡**：geostatic 迭代会失败或产生过大位移；应先确保初始应力接近平衡。
- **在不排水分析中期望孔压扩散结果**：undrained 忽略扩散项，只反映孔压对刚度的影响。
- **Aqua 分析坐标轴方向错误**：三维必须 z 竖直、二维 y 竖直，否则波面/浮力定义错误。
- **几何非线性 Aqua 用对称求解器**：Aqua 载荷刚度非对称，柔性结构必须用非对称方案。
- **质量扩散界面处检查浓度连续性**：连续的是归一化浓度 φ=c/s，不是质量浓度 c。

## 要点速记
1. 岩土分析第一步用 geostatic，随后接 `*SOILS` 或 `*STATIC`。
2. 排水慢于加载就用 undrained（Explicit），否则用 fully coupled pore pressure。
3. 声学耦合：线性流体的散射场用 scattered formulation，有空化用 total wave。
4. 退火步骤用于清零应力/塑性历史，模拟中间热处理。
5. 冲压早期评估 blank/trim line 用 one-step inverse，正式成形仿真仍用显式 incremental forming。

## 关联
- **ch003**：热-电化学过程及 `-Pore Pressure` 变体与本章孔压框架共享自由度概念。
- **ch004/ch005**：其余电池参数表与属性表。
- **ch009**：fluid cavity（气囊）与声学/流体相关技术。
- **外部概念**：Biot 固结理论、Morison 方程（Aqua drag/inertia）、Sievert 定律。
