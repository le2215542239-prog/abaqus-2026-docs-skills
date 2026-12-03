# Chapter 022: Analysis Procedures and Techniques / Acoustic and shock analyses

> 来源：Abaqus Verification Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Volumetric drag / Impedance boundary conditions / Perfectly matched layers / Transient acoustic wave propagation / Adaptive meshing applied to coupled structural-acoustic problems / CONWEP blast loading pressures / Blast loading of a circular plate using the CONWEP model

## 核心要点

本章验证声学分析（体积阻力、阻抗边界、perfectly matched layer、瞬态波传播、结构-声学耦合自适应网格）与 CONWEP 爆炸冲击载荷。用于确认声学单元精度基准与爆炸压力计算的正确性。

## 关键概念

- **Volumetric drag**：体积阻力（Ns/m⁴），耗散介质的声学阻尼；高不连续阻力测试跨介质界面的处理。
- **Impedance boundary condition**：阻抗边界；设为目标特性阻抗即得非反射边界（nonreflecting boundary）。
- **Perfectly matched layer (PML)**：在 direct-solution steady-state dynamic 分析中截断声学无限域的 PML 单元。
- **ASI elements**：声学-结构界面单元（ASI1/2/3/2A/3A/4/8），连接声学区与结构区。
- **CONWEP blast loading**：爆炸载荷模型，总压力 = f(入射压力, 反射压力, 入射角)；入射角 180° 时总压力=入射压力，0° 时=反射压力。
- **Adaptive mesh smoothing**：耦合结构-声学问题中，结构变形后重算声学网格。

## 命令与 API

- 声学单元：AC1D2/3、AC2D3/4/4R/6/8、AC3D4/5/6/8/8R/10/15/20、ACAX3/4/4R/6/8；声学无限元 ACIN2D2/2D3/3D3/3D4/3D6/3D8/AX2/AX3；PML 单元 AC1D2/1D3/2D4/3D8/3D20。
- CONWEP 单元测试：C3D4/6/8/10M、S3R、S4RS（Abaqus/Explicit）；壳单元可在 SPOS 与 SNEG 两面加载。
- 空气典型参数：体积模量 1.424×10⁵ N/m²，密度 1.21 kg/m³，声速 c = 343 m/s。
- 声源激励两种方式：体积加速度（"afav" 文件）与 ASI 节点边界加速度（"afas" 文件）。

## 参考表

精度基准（与解析解的最大误差）：

| 算例 | 一阶单元 | 二阶单元 |
|---|---|---|
| 体积阻力（1100 Hz 最高频，稳态） | 7% | 0.1% |
| 阻抗边界（非反射，稳态 0–100 Hz） | 8% | 2% |
| 瞬态波传播 Standard afav | <0.7%（线性四面体 3%） | — |
| 瞬态波传播 Standard afas | <4.2%（线性四面体 5.9%） | — |
| 瞬态波传播 Explicit | <0.2%（线性四面体 3.2%） | — |

1100 Hz 时波长 0.312 m，网格节点间距 0.01 m：一阶 30 单元/波长，二阶 15 单元/波长。二阶单元在相同自由度数下显著优于一阶。

PML 算例：域 −1 到 ∞，PML 区 0–0.2，PML 系数 250，波数 k=12（频率 19.0986），密度 1、体积模量 100；源等效为实部 0.843853958、虚部 −0.536572918 的声压边界；PML 末端实虚部均零压力；结果与解析解吻合良好。

## 验证结论

- 高阻力（1400 Ns/m⁴）算例结果在解析解 1% 以内，压力幅值指数衰减、相位线性变化；复密度与复阻抗常数必须非零。
- 斜出射边界（wedge 模型 brick45.inp 等）：声波保持一维方向性，斜边界无反射（看 POR 云图）。
- ASI 界面算例（声学+桁架混合管）：结果在解析解 1% 以内。
- 声学无限元半无限侧加 tabular 阻抗（材料阻抗一半）：声压幅值明显降低。
- CONWEP：range tests 与 Randers-Pehrson & Bannister (1997) Appendix A 经验公式的独立计算完全一致；单位换算测试（ton-mm-sec-MPa、lb-ft-sec-psf）换算回 SI 后与 SI 算例相同；双面加载测试中 90°/270° 入射角总压力为零（SPOS/SNEG 面压力等大反向）。
- 圆板爆炸：50 kg TNT 在板中心上方 0.5 m 起爆；板半径 1 m、厚 0.05 m；钢（E=210 GPa, ν=0.28, ρ=7850，双线性硬化屈服 1000 MPa、硬化模量 2 GPa）；S3R/S4R 中心挠度历程与 Neuberger et al. (2007) 吻合，SNEG 处 Mises 应力历程一致。
- 轮胎泄气自适应网格：耦合系统特征值与无 smoothing 的参考解（网格定义在变形位形）吻合；mode-based / direct / subspace 三种稳态动力结果一致。

## 常见误区

- **阻抗边界常数取错**：高阻力介质必须用复阻抗计算边界常数，否则结果偏差大。
- **忽略对称面法线问题**：自适应网格在对称面上不能正确计算声学-结构界面法线，需用替代法线定义或对称边界条件。
- **声学单元体积变负**：大变形使声学单元体积变负、产生角点，应将结构位移分 sub-increment 传递并在每个子增量后做 adaptive meshing，或用 adaptive mesh controls。

## 要点速记

1. 声学精度以每波长单元数衡量：二阶 15 个/波长即可达 0.1%。
2. 非反射边界用流体特性阻抗（ρc）设置。
3. CONWEP 总压力由入射/反射压力与入射角合成，验证时用反力总和除以面积。
4. 爆炸算例以文献实验挠度历程为基准。
5. PML 只用于 direct-solution steady-state dynamic 截断无限域。
6. 结构-声学耦合自适应网格需验证特征值而非只看变形图。

## 关联

- **ch021**：声学子模型（acoustic submodeling）。
- **ch031**：自适应网格（adaptive remeshing）的误差指示器。
- **外部概念**：CONWEP（Army TM 5-855-1）、声固耦合（FSI）、Helmholtz 方程。
