# Chapter 035: Special-Purpose Elements / Line Spring Elements

> 来源：Abaqus Elements Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Line Spring Elements for Modeling Part-through Cracks in Shells、Line Spring Element Library

## 核心要点
Line spring 单元（Abaqus/Standard）与二阶壳单元配合，廉价评估壳体中的部分穿透裂纹（part-through crack）：沿裂纹线引入附加自由度，其柔度把裂尖奇异解嵌入无裂纹壳模型的整体响应，并输出 J 积分与应力强度因子。做含表面裂纹壳体断裂评估时查本章。

## 关键概念
- **LS6**：6 节点通用二阶 line spring 单元，用于一般裂纹。
- **LS3S**：3 节点二阶 line spring 单元，用于裂纹位于对称面、只建一半模型的情况。
- **配套单元**：仅与二阶壳单元 S8R、S8R5、S9R5 配合使用。
- **工作原理**：在未开裂壳几何上沿裂纹线布置 line spring，其相对位移/转角的柔度代表裂纹局部解；由此计算 J-integral，线弹性时还给应力强度因子 K。
- **裂纹定义**：用 `*SURFACE FLAW, SIDE=POSITIVE or NEGATIVE` 在裂纹前沿各节点指定裂纹深度，并指明裂纹起自壳正面还是负面；sign(crack)=+1（正面）/−1（负面）。

## 单元库速查
| 项目 | 内容 |
|---|---|
| 单元 | LS6（6 节点通用）、LS3S（3 节点对称面） |
| 自由度 | 1–6 |
| 求解器 | Abaqus/Standard |
| 积分点 | 3 个（位于节点处）；裂纹面压力载荷用 3 个 Gauss 点 |
| 节点编号 | 节点 1–3 为 side B，4–6 为 side A；t 向量按 1→3 切向与法向叉积确定：LS3S 必须指向模型内部，LS6 必须由 side A 指向 side B |
| 附加解变量 | 无 |
| 单元属性 | 仅厚度（积分点数被忽略，按截面属性工作） |

## 材料与截面
- 必须给 line spring 关联 shell section 与材料；仅支持各向同性弹性或弹塑性（等向强化、Mises 屈服）。
- 塑性只计入 Mode I（张开型）响应，仅当 Mode I 占主导时弹塑性分析才准确。
- 截面材料必须单一，不能定义层合截面；不含热应变（大部分热应变在壳中，通常影响不大）。
- 可定义连续变厚度：在节点上给厚度则忽略常截面厚度，厚度由节点插值；所有相连节点都必须定义厚度。

## 输出
- 线弹性：J-integral + 应力强度因子 K（对应弹性部分 Jel）。
- 弹塑性：输出 Jel、Jpl 及其和 J；仅当 Jpl ≫ Jel 时 J 值才有可接受精度。
- "strain" 输出（仅 LS6 有）与共轭的 "stress"（力/力矩）输出；J 在每个积分点给出。

## 常见误区
- **裂纹深度超限**：深度小于壳厚 2% 或大于 95% 时无有效结果；表面裂纹深度过小时程序内部强制最小 2%（避免小柔度求逆的数值问题）。
- **裂尖端部精度**：裂纹端部或深度沿位置剧变处为三维效应区，结果不准确。
- **大转动/摄动步**：仅小位移分析，不含大转动；线性摄动步中不可用。
- **弹塑性压力载荷**：裂纹面分布压力的等效节点力基于叠加法，仅线弹性有效，不应用于弹塑性 line spring。
- **精度预期**：弹塑性情形近似相当粗糙，需谨慎使用。

## 要点速记
1. LS6 一般裂纹、LS3S 对称面裂纹；只能配 S8R/S8R5/S9R5。
2. 用 *SURFACE FLAW 给各节点裂纹深度并标明正/负面。
3. 结果可信区间：裂纹深度 2%–95% 壳厚。
4. 线弹性读 K；弹塑性读 J 且要求 Jpl 远大于 Jel。
5. 需要零深度处两节点随动时用 linear constraint equation 或 MPC 绑定（通常不必）。

## 关联
- **ch011 Shell Elements**：配套的二阶壳单元（S8R 等）。
- **外部概念**：J-integral、应力强度因子、断裂力学部分穿透裂纹评估、*SHELL SECTION、*SURFACE FLAW。
