# Chapter 006: Elastic Mechanical Properties / Stress Softening in Elastomers

> 来源：Abaqus Materials Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Stress Softening in Rubberlike Materials（Mullins 效应）、Stress Softening in Elastomeric Foams

## 核心要点
填充橡胶再加载时的应力软化（Mullins 效应）、幅值相关动态软化（Payne/Fletcher-Gent 效应）以及弹性泡沫的能量耗散模型。循环加载橡胶/泡沫结构（悬置、密封、缓冲件）刚度退化建模时查阅。

## 关键概念
- **Mullins 效应**：填充橡胶加载-卸载-再加载时，不超过历史最大应变前的再加载应力低于初始加载；微观上为填料颗粒与橡胶分子链间键的断裂，能量不可恢复。
- **Ogden-Roxburgh 模型**：增广能量函数 U(λ̂ᵢ, Jᵉˡ, η)，损伤变量 η∈[0,1] 缩放偏量应力；主加载路径上 η=1（恒走未损伤超弹性曲线）；卸载-再加载沿过原点的单一软化曲线；不能预测永久变形；纯体积变形无损伤。
- **exponential / slow decay 形式**（2025 FD02 新增）：基于连续介质损伤力学，单调加载时损伤变量即演化、偏离未损伤超弹性响应；卸载-再加载在达到历史最大伸长前保持超弹性（η 不变）；可模拟幅值相关软化（储能模量随动应变下降——Payne 效应）与一般材料损伤；η_min 对应最大损伤 d_max。
- **泡沫能量耗散**：与 Mullins 形式相同但增广作用于**总**应变能（含体积部分），因此可预测纯静水加载下的能量吸收；应力整体按 η 缩放；面向变形率远高于泡沫特征松弛时间的动态吸能场景，可认为泡沫永久损伤。
- **参数**：r（无量纲，控制损伤量，r 大损伤小）、β（无量纲，控制趋近渐近线快慢）、m（能量密度量纲，控制低应变是否发生损伤；m=0 低应变即显著损伤）；约束 r≥1、β≥0、m≥0，β 与 m 不能同时为 0。
- **黏弹性组合**：软化施加于长期（long-term）行为；若底层超弹性用瞬时模量定义，则 η 和 Û_dev^max 按瞬时解释。

## 命令与 API
- 定义方式：直接给 r、m、β（可随温度/场变量变化）；或给 uniaxial/biaxial/planar 至多三类卸载-再加载试验数据做非线性最小二乘标定；或用户子程序 `UMULLINS`（Standard）/ `VUMULLINS`（Explicit，需给 η 及其导数 dη/dÛ，后者进入 Jacobian 保证收敛）。
- UMULLINS/VUMULLINS 可与所有超弹性势组合，含 UHYPER、UANISOHYPER_INV/STRAIN、VUANISOHYPER_INV/STRAIN 定义的自定义势。
- β 默认值：Standard 为 0，Explicit 为 0.1；β=0 即原始 Ogden-Roxburgh 模型。
- 试验数据约定：名义应力/名义应变，压缩为负；每张表最大应变点标识卸载起点；不同应变水平的数据须分表给出。

## 常见误区
- **β=0 且 m≪Û_dev^max**：大应变卸载起始斜率极高、响应可能不连续——Standard 收敛困难、Explicit 稳定时间增量骤降；选小的 β>0 避免。
- **exponential/slow decay 出现应变软化时仍用 Standard**：此类参数（如模拟损伤失效）引起失稳与应变局部化，Standard 严重收敛困难，应改用 Explicit。
- **exponential/slow decay 形式施加应力初始条件**：不支持。
- **期望模型复现迟滞/永久变形/逐循环渐进损伤**：标定只捕捉整体刚度特征；永久变形需另配 Permanent Set（ch012），迟滞用 hysteresis 模型（ch008）。
- **单一 Û_dev^max 数据拟合全部三参数**：m 与 β 不能独立确定，须固定其一；都不给时 Abaqus 假定 β=0。

## 要点速记
1. 准静态循环软化用 Ogden-Roxburgh；幅值相关动态软化（Payne 效应）用 exponential/slow decay。
2. 泡沫吸能模型增广总应变能——可预测静水压缩耗能，橡胶 Mullins 只影响偏量。
3. 主曲线拟合质量决定软化标定质量：先拟好超弹性。
4. 用单元试验（single-element test）或 data check 输出的模型响应与试验数据比对验收。
5. 循环加载构件宜用各应变水平的稳定循环标定；近单调加载构件用首次卸载曲线。

## 关联
- **ch005**：primary 超弹性/hyperfoam 行为定义。
- **ch008**：hysteresis（率相关迟滞）、PRF 框架。
- **ch012**：Permanent Set in Rubberlike Materials（残余变形）。
- **外部概念**：Payne / Fletcher-Gent 效应、连续介质损伤力学、Savitzky-Golay 平滑。
