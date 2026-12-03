# Chapter 002: Loads

> 来源：Abaqus Prescribed Conditions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About Loads、Concentrated Loads、Distributed Loads、Surface Tension Loads、Fluid Pressure Penetration Loads、Thermal Loads、Electromagnetic Loads、Acoustic and Shock Loads、Pore Fluid Flow、Prescribed Assembly Loads、Predefined Fields

## 核心要点
本章是 Abaqus 载荷定义的总参考：集中/分布载荷的施加与逐步修改规则、体力/面力/边载荷类型标签、热/电磁/声学/孔压/预紧/预定义场各类载荷的要点与限制。选载荷类型标签或排查载荷传播行为时查本章。

## 关键概念
- **element-based vs surface-based 分布载荷**：element-based 直接给单元号/集 + 载荷类型标签（标签含面/边信息，最通用）；surface-based 给几何 surface/edge 名 + 类型，适合复杂模型。同一面上两类载荷同 step 内**相加**。
- **载荷传播规则**：未重定义的载荷在后续 general step 保持上 step 末值；total time 幅值继续跟随曲线；step time 幅值保持末值（UAMP/VUAMP 定义的载荷会被立即移除）。移除某类型任一载荷 → 该类型全部旧载荷不再传播，须全部重新指定。
- **修改载荷的同一性要求**：重定义必须给出完全相同的 node/element/set/surface 名与相同 load type；同一点同类型多份载荷无法修改，只能移除后重加。
- **linear perturbation step 中的载荷**：是基态的扰动量而非总值；每个摄动 step 从基态重新开始。
- **follower force**：集中力可随节点转动（仅大位移、有转动自由度的节点）；产生非对称 load stiffness。

## 命令与 API
| 载荷类 | keyword / 子程序 | 要点 |
| --- | --- | --- |
| 集中力/力矩 | `*CLOAD` | 任意节点自由度；勿在柱坐标原点施加力矩；可由前一分析 ODB 节点力定义（需 .prt，节点编号须一致） |
| 体力 | `*DLOAD` 标签 BX/BY/BZ、BXNU…（非均匀）、BR/BZ（轴对称径向/轴向）、GRAV、CENT/CENTRIF（离心，幅值为 ω² 量级输入）、CORIO（科氏）、ROTA（旋转加速度）、ROTDYNF（转子动力）、PDRAG（多孔阻力） | 标签见 About the Element Library |
| 面力/压力 | `*DLOAD`/`*DSLOAD`：P（压力）、PNU（非均匀）、HP 静水（仅 Standard）、VP 黏性（仅 Explicit）、SP 滞止（仅 Explicit）、TRVEC/TRSHR/TRNOR 牵引、边缘载荷/弯矩；PIPE 单元内外压力标签 | 非均匀用 DLOAD/VDLOAD（面载荷不可用）或 UTRACLOAD |
| 热 | `*CFLUX`（集中热通量，默认 DOF 11）、`*DFLUX`（分布）、对流 film（element/surface/node-based，sink 温度+膜系数 h）、辐射；非均匀：DFLUX/VDFLUX/UMDFLUX（移动热源）子程序 | film/radiation 可用 SINK/AMBIENT/RADIATION AMPLITUDE 与 TRANSITION 接触屏蔽参数 |
| 电磁 | 集中/分布电荷（压电）、集中/分布电流密度（热电耦合）；非均匀电流密度子程序 UDECURRENT/UDSECURRENT/DECURRENT（2025 FD03 新增） | 时谐涡流分析中全部载荷按谐变化 |
| 声学/冲击 | 阻抗边界（impedance property table）、非反射辐射边界（平面波改进型、几何型）、集中压力共轭载荷（DOF 8 正向=向内容积加速度）、入射波载荷（UNDEX、CONWEP 空爆） | 散射/全波格式按 procedure 支持不同 |
| 孔流 | 渗流系数+参考孔压（element/surface-based）、drainage-only flow、渗流速度/渗流量直接规定 | consolidation 分析用 |
| 预紧（assembly load） | pre-tension section + pre-tension node（控制节点，单自由度）；连续体用面定义，桁架/梁用节点；可规定预紧力或 tightening adjustment | 仅 Standard；大位移可选法向更新/固定 |
| 预定义场 | 温度、场变量 FVn、等效压力应力（仅质量扩散）、质量流率（仅强迫对流）、孔压场 | 温度/场变量可由前一分析 results file/ODB 读入；场变量可解相关 |
| 表面张力 | 面载荷标签 ST（Explicit 2025 FD03 起） | 配 surface property 给温度/场依赖系数；可定接触角 |

## 代码示例
```text
*STEP
*STATIC
*CLOAD
NSET_LOAD, 3, 100.
*END STEP
*STEP, AMP=STEP
*STATIC
*CLOAD, OP=NEW
** 以零值重新定义（可选），保证移载后外功计算准确
NSET_LOAD, 3, 0.
*END STEP
```
- **说明**：官方示例——Step 2 中 `OP=NEW` 移除全部旧集中载荷；以相同 node set、相同自由度、相同类型给零值可避免静力 step 移载时因忽略瞬态效应导致的外功（总能量）误差。

## 参考表
**分布载荷可施加区域（输入文件）：**

| 载荷类型 | 定义方式 | 区域 |
| --- | --- | --- |
| 体力 | element-based | element bodies |
| 面载荷 | element-based / surface-based | element surfaces / 几何 element-based surfaces |
| 边载荷（含梁线载荷） | element-based / surface-based | element edges / 几何 edge-based surfaces |

**Fluid pressure penetration 两种方法：**

| 方法 | 接触形式 | 可用求解器 |
| --- | --- | --- |
| Distributed surface pressure penetration | general contact | Standard & Explicit |
| Surface pairwise pressure penetration | contact pairs | 仅 Standard |

共同点：都可控制初始暴露区域、流体压力幅值、临界接触压力（低于此值开始渗透）、渗透时间；结果变量 PPRESS/PFORCE。典型应用：O 形圈密封。

## 常见误区
- **静力 step 中直接移除带 step 幅值的载荷还信能量平衡**：外功计算是近似的（不考瞬态）；改用零值重定义更准确。
- **线性摄动 step 中给载荷总值**：必须给相对基态的扰动量。
- **在 mode-based 线性动态中用子程序定义随时间变化载荷**：子程序只在 step 开头调一次取幅值，之后只能靠幅值曲线变化。
- **follower force 用于广义平面应变参考节点**：不允许；且 follower force 分量按参考构形给出。
- **表面张力用全积分/三棱柱/三角形/四面体单元**：体积锁死使行为过刚，歪曲表面张力效应；三维应用用 C3D8R，且不支持 C3D8I。
- **pre-tension section 用局部坐标系**：nodal transformation 不可用于预紧节点；截面法向需正确指定，跨截面的线单元可能导致 base element 分组错误。
- **纯热传导或绝热分析中再加预定义温度场**：不允许（自由度冲突）。

## 要点速记
1. 先决定 element-based 还是 surface-based：单元级控制用前者，复杂几何用后者；两者同面叠加。
2. 移除一类载荷会清掉该类全部旧载荷——保留的必须重写一遍。
3. 重定义载荷时 set 名与 load type 必须逐字一致，否则变成新增叠加。
4. general step 载荷给总值；linear perturbation step 给扰动量。
5. 非均匀分布载荷用子程序：DLOAD/VDLOAD（体力/单元面）、UTRACLOAD（面/边牵引）、DFLUX/VDFLUX/UMDFLUX（热通量）、UDECURRENT/UDSECURRENT/DECURRENT（电流密度）。
6. 密封类问题用 fluid pressure penetration：Standard+general contact、Explicit+general contact、Standard+contact pairs 三种实现结果相当。
7. Explicit 表面张力（ST）配 EOS 流体材料与接触角模拟润湿；注意接触角小=润湿好。

## 关联
- **ch001（本册）**：幅值曲线与规定条件通用规则（ramp/step、传播、移除时的幅值行为）。
- **外部概念**：About the Element Library（各单元载荷类型标签）；ALE Adaptive Mesh Domains（面载荷与自适应网格）；UNDEX charge property；Co-Simulation actuator 幅值。
