# Chapter 013: Nonlinear Explicit Dynamics（2/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：How the material affects the stable time increment and CPU time / Bulk viscosity / Viscous pressure / Material damping / Discrete dashpots / Statement of energy balance / Output of the energy balance / Summary

## 核心要点
本章是 Abaqus/Explicit 显式动力学的下半部分：数值阻尼（bulk viscosity、viscous pressure、材料阻尼、离散 dashpot）与能量平衡输出。查本章的场景：理解显式分析中的虚假振荡、沙漏/冲击压垮单元问题，以及如何用能量历史变量判断结果可信度。

## 关键概念
- **bulk viscosity（体积粘性）**：与体积应变率相关的数值阻尼，用于高速动力学建模；其压力不计入材料点应力，纯属数值效应。
- **linear bulk viscosity**：默认始终启用，抑制最高单元频率的"ringing"振荡；压力与体积应变率线性相关，阻尼系数默认 0.06。
- **quadratic bulk viscosity**：仅用于连续体单元（plane stress 单元 CPS4R 除外），且仅在体积应变率为压缩时施加；阻尼系数默认 1.2，用于把冲击波前沿抹开数个单元、防止单元在极高速度梯度下塌缩到零体积。
- **viscous pressure（粘性压力载荷）**：作为分布载荷施加，阻尼低频动态效应，使结构/准静态问题尽快达到静平衡（常用于准静态显式分析）。
- **mass proportional damping（质量比例阻尼）**：阻尼力正比于节点绝对速度，类似模型在粘性流体中运动；合理取值不会显著降低稳定时间增量。
- **stiffness proportional damping（刚度比例阻尼）**：引入与总应变率成正比的阻尼应力（加到积分点应力上但不计入应力输出）；对线性分析等价于 Rayleigh 阻尼；会显著降低稳定极限，阻尼系数应小于或同量级于无阻尼时的初始稳定时间增量。
- **discrete dashpot（离散阻尼器单元）**：单个 dashpot 单元提供与两节点相对速度成正比的阻尼力；应与弹簧/桁架等单元并联使用，避免显著降低稳定极限。
- **artificial strain energy（伪应变能）**：包含沙漏抗力和壳/梁横向剪切存储的能量；数值过大表示需要细化网格。

## 命令与 API
能量输出变量（history output，整模型或单元集）：

| 变量 | 含义 |
| --- | --- |
| ALLIE | 内能 = ALLSE + ALLPD + ALLCD + ALLAE + ALLDMD + ALLDC + ALLFC |
| ALLKE | 动能 |
| ALLVD | 粘性耗散能 |
| ALLFD | 摩擦耗散能 |
| ALLCD | 粘弹性耗散能 |
| ALLWK | 外力功 |
| ALLPW | 接触罚功 |
| ALLCW | 约束罚功 |
| ALLMW | 质量缩放（added mass）做功 |
| ALLSE | 弹性应变能 |
| ALLPD | 非弹性（塑性）耗散能 |
| ALLAE | 伪应变能 |
| ALLIHE / ALLHF | 内热能 / 外部热流通量 |
| ALLDMD | 损伤耗散能 |
| ALLDC | 畸变控制耗散能 |
| ETOTAL | 能量平衡（总能量） |

单元级能量输出：ELSE（弹性应变能）、ELPD（塑性耗散）、ELCD（蠕变耗散）、ELVD（粘性耗散）、ELASE（伪能 = drill + hourglass）、EKEDEN / ESEDEN / EPDDEN / EASEDEN / ECDDEN / EVDDEN（各类能量密度）、ELDMD（单元损伤耗散能）。

## 常见误区
- **把 bulk viscosity 压力当材料响应**：它只是数值效应，不出现在材料点应力中，也不属于本构响应。
- **随意加大 stiffness proportional damping**：它会明显压低稳定时间增量；系数应与无阻尼初始稳定增量同量级或更小。
- **dashpot 单独使用**：应与弹簧/桁架并联，否则显著降低稳定极限。
- **忽略 ALLAE 偏大**：伪应变能过大是沙漏/网格问题的信号，需要细化网格或改网格。

## 要点速记
1. 材料波速决定稳定时间增量：刚度↑则稳定极限↓，密度↑则稳定极限↑；单一材料网格的稳定极限约正比于最小单元尺寸（如铅的稳定增量约为钢的 5 倍）。
2. 显式法用中心差分显式积分，无需解联立方程，模型越大越省时。
3. 低频振荡用 mass proportional damping，高频振荡用 stiffness proportional damping。
4. 用 ETOTAL/ALLIE/ALLKE/ALLAE 等能量历史判断分析质量：动能相对内能的占比是准静态判定依据。
5. 公式中的符号（阻尼系数、波速、特征长度、应变率）在提取文本中缺失，仅保留默认值 0.06（线性）与 1.2（二次）。

## 关联
- **ch012**：本章的上半部分——稳定极限定义、质量缩放、网格/材料对稳定增量的影响。
- **ch019**：准静态显式分析中能量平衡的具体应用（动能 < 内能的 5–10% 判据）。
- **外部概念**：Rayleigh damping、沙漏控制（hourglass control）。
