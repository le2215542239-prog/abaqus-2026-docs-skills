# Chapter 014: Materials（1/2）

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Defining materials in Abaqus / Characteristics of plasticity in ductile metals / Stress and strain measures for finite deformations / Defining plasticity in Abaqus / Selecting elements for elastic-plastic problems / Connecting lug with plasticity analysis / Modifications to the model / Job monitor and diagnostics / Postprocessing the results / Adding hardening to the material model / Running the analysis with plastic hardening / Postprocessing the results / Blast loading on a stiffened plate analysis / Preprocessing / Postprocessing / Reviewing the analysis / Introduction / Compressibility / Strain energy potential / Defining hyperelastic behavior using test data / Axisymmetric mount analysis / Symmetry / Part definition / Material properties: hyperelastic model for the rubber / Completing the material and section definitions

## 核心要点
本章是 Materials 上半部分：金属塑性（true stress/strain 数据定义、单元选择、连接耳片塑性算例、爆炸载荷壳板算例）与超弹性（应变能势、试验数据拟合、橡胶支座算例前处理）。查本章的场景：定义塑性/超弹性材料、诊断塑性收敛困难、用试验数据拟合 hyperelastic 参数。

## 关键概念
- **yield stress / work hardening / necking**：金属过屈服点后产生永久塑性应变；卸载恢复弹性刚度；后续加载屈服应力升高为 work hardening；塑性变形近乎不可压；拉伸失效前出现颈缩（necking）。
- **true stress / true strain（logarithmic strain）**：有限变形必须用真实应力（力/当前面积）与对数应变；名义应力应变需换算后输入，换算关系仅在颈缩前有效。
- **classical metal plasticity**：Abaqus 用分段直线连接给定的（真实屈服应力, 真实塑性应变）数据点；第一点塑性应变必须为 0（初始屈服应力）；塑性应变 = 总应变 − 真实应力/Young's modulus。
- **data regularization（Abaqus/Explicit）**：表格材料数据自动规整为等间距点；默认最大误差容差 3%，需超过 200 个区间时在数据检查阶段报错停止；最小区间相对自变量范围过小时难以规整。
- **volumetric locking**：塑性不可压缩约束使某些单元过约束、响应过硬；表现为单元间静水压力剧烈波动。
- **hyperelasticity**：大应变下仍保持弹性（常超过 100%）；Abaqus/Standard 默认完全不可压，Abaqus/Explicit 默认近不可压（Poisson's ratio 0.475）。
- **strain energy potential U**：超弹性用应变能势代替 E/ν；可用 polynomial、Ogden、Arruda-Boyce、Marlow、van der Waals；N=1 且无压缩项即 Mooney-Rivlin，再令第二系数为零即 neo-Hookean。
- **PEEQ**：等效塑性应变标量，>0 表示已屈服。

## 命令与 API
- 塑性数据（CAE）：Material editor → Mechanical → Plasticity → Plastic，输入成对的 Yield Stress / Plastic Strain（真实值）。
- 材料阻尼：Mechanical → Damping，Alpha（mass proportional）、Beta（stiffness proportional）。
- 率相关塑性：Plastic 行为下 Suboptions → Rate Dependent，参数 Multiplier（例 40）与 Exponent（例 5），动力屈服应力比按幂律公式定义（公式符号在提取文本中缺失）。
- 超弹性：Material editor → Strain energy potential 列表选 Polynomial / Unknown；Test Data 菜单输入 Uniaxial / Biaxial / Planar / Volumetric 试验数据（**名义应力/名义应变**）；Model Tree 中右键材料 → Evaluate 执行单元标准试验并给出 Material Parameters and Stability Limit Information。
- 爆炸载荷算例：tabular amplitude 曲线 Blast（0→1 ms 升至 7.0E5 Pa，保持 9 ms，再 10 ms 降为 0），单位压力载荷 + amplitude；ENCASTRE 固支；S4R 壳单元。
- 输出诊断：Job Monitor / Job Diagnostics 查看 increment、cutback、residual；`Tools → Query → Probe values` 查询积分点 Mises/PEEQ。

## 代码示例
```text
*Plastic
380.E6, 0.0
```
- **说明**：定义经典金属塑性的数据行格式（真实屈服应力, 真实塑性应变）；硬化时追加行，如 `580.E6, 0.35`。该格式为 inp keyword 原文约定。

## 参考表
弹塑性问题的单元选择：

| 单元 | 是否适用 |
| --- | --- |
| Abaqus/Standard 全积分二阶实体 | 禁用（体积锁死严重），必须用则选 hybrid（H 后缀，如 C3D8H） |
| Abaqus/Standard 全积分一阶实体 | 可用（采用常体积应变） |
| 减缩积分实体 | 大多可用；Standard 二阶减缩积分在应变 >20–40% 时慎用（需细化网格） |
| 修正二阶三角形/四面体 | 剪切/体积锁死最小；是 Explicit 唯一的二阶实体单元 |

压缩性与 Poisson's ratio 对照（K/μ → ν）：10→0.452，20→0.475，50→0.490，100→0.495，1000→0.4995，10000→0.49995。

## 常见误区
- **直接输入名义应力应变定义塑性**：Abaqus 塑性数据必须是 true stress / true plastic strain；大应变时名义与真实差异巨大。
- **CAE 云图中 Mises 超过屈服应力即认为异常**：单元变量在积分点计算，云图节点值由外推+平均得到，外推可产生超屈服值；用 Probe values 查积分点值为准。C3D8S/C3D8HS/C3D10HS 表面积分单元无此问题。
- **Abaqus/Explicit 中假设完全不可压**：不可压意味着波速无限大、时间增量为零；必须提供压缩性，默认 ν=0.475。
- **忽视材料稳定性警告**：试验数据拟合的超弹性模型在某些应变下不稳定，.dat 文件与 Evaluate 对话框会给出稳定性限值；超限可能导致 Standard 不收敛。
- **线性视图误判**：几何线性分析中 CAE 自动缩放变形显示，需将 deformation scale factor 设为 1.0 看真实变形。

## 要点速记
1. 塑性数据第一行必须是初始屈服应力 + 塑性应变 0。
2. 试验数据给总应变时，先减弹性应变（σ/E）得塑性应变。
3. 连接耳片算例教训：perfectly plastic 在 60 kN 下塌缩（仅能施加 94% 载荷即因增量过小终止），加硬化（380→580 MPa）后收敛——真实硬化行为决定结构裕度。
4. 超弹性尽量提供多变形模式试验数据（uniaxial/biaxial/planar），且覆盖实际受力模式与应变范围。
5. 体积锁死判据：单元间静水压力快速波动；用 hybrid 或减缩积分单元规避。
6. ALLAE/ALLIE ≈ 2% 以下说明沙漏能正常；加质量比例阻尼（Alpha=50）模拟振动衰减。

## 关联
- **ch015**：Materials 下半部分——大畸变网格设计、体积锁死缓解技术、总结。
- **ch011**：非线性分析的增量/迭代与收敛概念，是塑性诊断的基础。
- **ch013**：bulk viscosity 与材料阻尼的背景。
- **外部概念**：Mooney-Rivlin / neo-Hookean / Ogden 模型、Rayleigh damping、volumetric locking。
