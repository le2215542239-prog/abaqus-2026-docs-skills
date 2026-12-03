# Chapter 007: Using Continuum Elements（2/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Rerunning the analysis using Abaqus/Explicit、Postprocessing the dynamic analysis results、Mesh convergence、Related Abaqus examples、Suggested reading、Summary

## 核心要点
本章把 connecting lug 算例改用 Abaqus/Explicit 重跑（突加载荷动态响应），讲动态结果的 X–Y 时程后处理与能量检查，并系统讨论 mesh convergence（网格收敛性研究）与应力奇异问题。做动态后处理或评估网格是否收敛时查阅。

## 关键概念
- **Explicit 重跑改造清单**：材料补密度 `7800` kg/m³；Replace 静态步为 **Dynamic, Explicit**（time period `0.005` s）；field output 改为 **Evenly spaced time intervals**、间隔 `125`；单元库切 Explicit，选 Linear 3D Stress，Hex 配 **enhanced hourglass control**——即 **C3D8R**。
- **Explicit 默认大变形理论**：deformation scale factor 自动为 1；位移太小看不清时手动放大（本例 50）。
- **能量时程**：**ALLIE**（内能/应变能）、**ALLKE**（动能）、**ETOTAL**（总能量，本例线性弹性下约等于零——动能与内能相互转换、总能量守恒）。能量平衡详见 Nonlinear Explicit Dynamics。
- **Mesh convergence**：加密网格直到结果变化可忽略即收敛；Standard 与 Explicit 都需要做收敛性研究。应力应变由位移梯度算出，**应力收敛比位移慢得多**。
- **应力奇异（stress singularity）**：尖角（如耳片与母体连接处的理想化直角+刚性母体）理论上应力无穷大，加密不会收敛。需准确建模 fillet 半径并考虑母体变形才能得到该处真实应力；尖角对整体响应影响通常可忽略，但奇异点附近应力不可信。

## 网格收敛研究结果（connecting lug）

| 网格 | 孔底位移 | 孔底应力 | 连接处应力 | 相对 CPU |
| --- | --- | --- | --- | --- |
| Coarse | 3.07E−4 | 256.E6 | 312.E6 | 0.83 |
| Normal | 3.13E−4 | 311.E6 | 365.E6 | 1.0 |
| Fine | 3.14E−4 | 332.E6 | 426.E6 | 3.2 |
| Very fine | 3.15E−4 | 345.E6 | 496.E6 | 13.3 |

- 位移在 normal 网格即收敛；孔底应力缓慢收敛；连接处应力持续增大——那里是应力奇异点。
- 局部加密与全细网格对比：孔底位移 3.14E−4 vs 3.15E−4、应力 346.E6 vs 345.E6，CPU 3.44 vs 22.5——**局部加密用远少成本达到 very fine 精度**。
- 实践策略：先粗网格跑一遍找高应力区，再局部加密；或凭经验/手算预判。Abaqus 还提供 **submodeling**：用整体粗网格解驱动局部细网格详细分析。

## X–Y 时程后处理操作
1. **画历史输出**：Results Tree 展开 odb 下 History Output 容器，双击变量（ALLIE、ALLKE、ETOTAL）即出图——只能画已写入历史输出的变量。
2. **从 field output 建 X–Y 数据**：Results Tree 双击 **XY Data** → 选 **ODB field output** → position 选 Unique Nodal（位移 U2）或 Integration Point（应力 Mises）→ Elements/Nodes 标签 Pick from viewport 拾取节点/单元 → Plot。
3. 动态分析应检查的问题：能量是否守恒？大变形理论是否必要？（本例位移很小，小变形理论即可，省成本）峰值应力是否合理？材料会不会屈服？（本例孔边峰值 Mises 约 550 MPa，超过典型钢屈服强度——需材料非线性，见 Materials 章）

## Summary 要点（官方结论）
- formulation 与积分阶次显著影响精度与成本。
- 全积分一阶单元有 shear locking，一般不应使用。
- 一阶减积分单元易 hourglass，靠足够网格加密抑制；受弯时厚度方向至少 4 个单元。
- Standard 二次减积分单元几乎无 hourglass 问题，无接触的一般分析优先考虑。
- incompatible mode 单元精度强烈受单元畸变影响。
- 理想做法是做网格收敛研究；但**收敛的网格不保证结果符合物理真实**——还取决于模型中其他近似与理想化。
- 在需要准确结果的区域加密；准确应力比准确位移需要更细网格。
- submodeling 等高级功能可在复杂模拟中获取局部精细结果。

## 相关示例与推荐阅读
- 相关算例：Geometrically nonlinear analysis of a cantilever beam；Spherical cavity in an infinite medium；Performance of continuum and shell elements for linear analysis of bending problems。
- 有限元教材：NAFEMS《A Finite Element Primer》(1986)、Cook 等《Concepts and Applications of Finite Element Analysis》(1989)、Hughes (1987)、Zienkiewicz & Taylor (2000) 等。
- 专题文献：Prathap (1985) 四节点平面应力单元弯曲缺陷；Flanagan & Belytschko (1981)、Belytschko 等 (1984)、Puso (2000) hourglass 控制；Simo & Rifai (1990) incompatible mode。

## 常见误区
- **用 Explicit 跑静态结果**：突加载荷引起振动，静力结论不能直接套用；需看能量与应力时程。
- **以为加密能解决一切**：奇异点处加密无效，应改几何（加 fillet）或接受局部应力不可信。
- **全程均匀细网格**：浪费 CPU；只在高应力梯度区加密。
- **忘改 field output 频率**：动态分析默认输出间隔可能太稀，Evenly spaced time intervals 按需设定（本例 125）。

## 要点速记
1. Standard→Explicit 转换四件事：密度、Dynamic Explicit 步、Explicit 单元库（C3D8R + enhanced hourglass control）、输出频率。
2. 动态分析必看 ALLIE/ALLKE/ETOTAL，能量不守恒必有建模问题。
3. 位移先收敛、应力后收敛；评估网格以应力为准。
4. 尖角=应力奇异；要该处应力就建模 fillet。
5. 粗网格找热点 → 局部加密 → 必要时 submodeling。

## 关联
- **ch006**：formulation/积分与 lug 静力建模。
- **ch011**：几何非线性是否需要（本例判断为小变形）。
- **ch012 / ch013**：能量平衡与显式动力学细节。
- **ch014**：峰值应力超屈服后的塑性材料建模。
