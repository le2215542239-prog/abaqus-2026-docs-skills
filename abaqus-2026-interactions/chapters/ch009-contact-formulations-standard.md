# Chapter 009: Contact Formulations and Numerical Methods / Contact Formulations, Numerical Methods, and Controls in Abaqus/Standard

> 来源：Abaqus Interactions Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Contact Formulations in Abaqus/Standard、Contact Constraint Enforcement Methods in Abaqus/Standard、Smoothing Contact Surfaces in Abaqus/Standard、Initial Contact Stresses in Abaqus/Standard、Generally Applicable Contact Controls in Abaqus/Standard、Contact Controls Specific to General Contact in Abaqus/Standard

## 核心要点
本章是 Standard 接触数值方法的深层参考：离散化（node-to-surface vs surface-to-surface）、跟踪（finite vs small sliding、path-based vs state-based）、main/secondary 角色规则、约束执行（direct / penalty / augmented Lagrange）、曲面平滑、初始接触应力与 contact controls。收敛困难或需要精度调优时查本章。

## 关键概念
- **Node-to-surface (NTS)**：每个 secondary 节点对 main 面投影点建约束；main 节点原则上可穿透 secondary；接触方向取 main 法向；secondary 可为 node-based 面。
- **Surface-to-surface (STS)**：在 secondary 节点附近区域平均意义上强制接触；方向取 secondary 平均法向；应力/压力更准（均匀压力例：NTS 误差 13–31%，STS ~1%）；不能用 node-based 面；约束节点更多、成本更高。
- **跟踪**：finite-sliding 任意相对运动（约束连通性随滑动变化）；small-sliding 假设相对滑动小、约束节点组全程固定（更省、更稳健）。
- **跟踪算法**：path-based（默认，仅 finite-sliding STS + element-based main；支持双面 main；适合自接触/大增量运动）；state-based（NTS 与 analytical rigid main 的唯一选择；要求 single-sided 面；增量相对运动超过 main 面尺寸或切过角点时可能漏检——限制增量大小）。
- **Main/secondary 规则**：analytical rigid 与 rigid-element 面恒为 main；node-based 面只能作 secondary；secondary 必须属于可变形体（含 deformable-made-rigid）；不能两刚面配对。
- **执行方法**：direct（严格；hard 恒用 Lagrange 乘子；softened 仅 direct 可用，斜率>1000×单元刚度时加 LM）；penalty（线性默认=10×代表单元刚度；非线性四段：c0 间隙、k0=1×单元刚度默认 1% 特征长、k1=100×默认 3% 特征长）；augmented Lagrange（penalty+增广迭代压穿透；默认穿透容差=0.1% 特征界面长，finite-sliding STS 为 5%；默认刚度 1000×；仅 hard；NTS 3D 自接触默认）。默认：general contact 与 finite-sliding STS 用 penalty，3D 自接触 NTS 用 augmented，其余 direct。
- **Moment equilibrium**：STS 恒自平衡；NTS 在两面参考面法向有 offset（softened、壳厚度、特殊接触单元）且含摩擦时会产生净力矩，通常无大碍。

## 命令与控制
- 执行方法在 `*SURFACE BEHAVIOR` 中指定；penalty 刚度可指定/缩放（建议量级调整；超过阈值默认引入 LM）；可逐步缩放；可在第一增量早期迭代用减小的 penalty。
- 平滑：finite-sliding NTS 自动平滑 main 法向（f=0.2 默认）；通用曲面平滑（circumferential/spherical/toroidal）适用于 general contact（`*SURFACE PROPERTY ASSIGNMENT, PROPERTY=GEOMETRIC CORRECTION`）与 STS 接触对（smoothing 定义）；小变形/粗网格曲面收益最大，压力偏差可从 ~100% 降下来。要保留角点：把 main 面拆成多面建多对。
- 初始接触应力：由接触面下单元 initial stress 估算（均匀/线性分布时精确），利于初始平衡步收敛；可在零增量帧查看，可开关。
- Contact controls：可全局或按接触对逐步指定；接触对级覆盖全局。自动稳定化（仅所在步有效，步内线性 ramp 到 0）：默认系数自动计算、法切向相同、作用范围=特征 facet 尺寸；用 ALLSD/ALLSE 能量比与 CDSTRESS(CDPRESS/CDSHEAR) vs CSTRESS 检查阻尼是否过大。
- 线性摄动步：tangential penalty 刚度可逐步缩放；压力相关约束执行（低于 plo 去约束、高于 phi 全约束，仅摄动步，LCP 除外）；频率类步骤需保持前后一致。
- 二阶单元：serendipity（C3D20→C3D27、C3D15→C3D15V、S8R5→S9R5、M3D8→M3D9）在 NTS secondary 下自动加 midface 节点（tied 对与热/电/孔压耦合单元不转换）；C3D10M 是 C3D10 的接触友好替代；supplementary constraints 默认对 6/8 节点 secondary 面启用（严格 hard 除外）。
- General contact 专控：main/secondary 自动指派（低 component 号对高号作 main；beam/truss 组件在 edge-to-surface 中按半径 vs facet 尺寸定；XFEM 裂纹面单独最高号组件、默认作 secondary）；体内自接触默认 balanced；可改 pure/balanced（模型级、不可跨步改；禁用内部组件面名）；指定 pure 角色自动生成反向 exclusion 并排除重叠区自接触。small-sliding 可对局部域指定（edge/vertex 失活，自动从 finite-sliding 排除）。

## 常见误区
- **直接 hard + 重叠约束**：3D 自接触 NTS 不提供 direct hard；symmetric main-secondary 默认 direct hard 但建议换方法或 softened。
- **penalty/augmented 的限制**：不能用于 debonded 面；子结构 surface 元素下单元刚度被视为 0，默认 penalty 刚度难求。
- **过分收紧穿透容差/降低 penalty 刚度**：augmented 迭代次数爆炸。
- **期望 NTS 计壳厚**：finite-sliding NTS 不计 shell/membrane 厚度。
- **STS 成本坑**：大面积接触、main 比 secondary 细、多层壳叠合时成本显著。
- **法向不近似相对的特征边/角接触**：STS 不适用，改 NTS。

## 要点速记
1. 精度优先用 STS；特征边/角接触或 node-based 面用 NTS。
2. 大增量相对运动分析留意 state-based 漏检，必要时限增量或换 path-based。
3. 收敛差先查过约束，再考虑 penalty/augmented；改动按数量级试。
4. 曲面接触压力噪声大时先加 circumferential/spherical 平滑，再细化网格。
5. 接触稳定化用完查 ALLSD 与 CDSTRESS，确认数值阻尼未污染结果。
6. general contact 改 main/secondary 或 small-sliding 时用自建面名，不要用 General_Contact_Faces_k。

## 关联
- **ch003 / ch004**：formulation 选择在两种接口中的指定方式。
- **ch007**：p-h 关系与执行方法的配合（softened 仅 direct）。
- **ch011**：诊断（过约束检查、收敛问题）。
- **ch010**：Explicit 对照（kinematic/penalty、不同设计）。
- **外部概念**：Lagrange multiplier 自由度、serendipity vs full-integration 二阶单元。
