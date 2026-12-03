# Chapter 016: Analysis Tests / Soils analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Terzaghi 固结、三轴试样固结（Cam-clay）、二维有限应变固结、粒状材料极限载荷、弹塑性粒状材料有限变形、一维热固结、圆柱热源周围固结

## 核心要点
本章考核 Abaqus/Standard 的土力学能力：耦合孔压-应力（soils consolidation）瞬态分析、有效应力原理、热固结耦合，以及 Mohr-Coulomb / Drucker-Prager / Cam-clay 土体塑性模型。岩土固结、孔隙流体扩散与土体极限分析时查阅。

## 关键概念
- **soils consolidation 步**：瞬态耦合应力-扩散分析；时间积分用 backward difference（无条件稳定但非精确），精度由"每步最大孔压变化"（$\Delta u_{max}$）与"最大温度变化"控制。
- **effective stress principle**：总应力 = 土骨架有效应力 + 孔压；渗流服从 Darcy 定律。
- **孔流体单元**：CPE4P/CPE8P（平面应变）、CPE8RP/CAX8RP、C3D8RPT/C3D10MPT（耦合温度-孔压三维/修改四面体）；Abaqus 无一维单元，一维问题用单排二维单元模拟。
- **effective permeability**：Abaqus 用的渗透率 = 渗透率 / 孔流体比重（specific weight）。
- **初始时间步准则（Vermeer–Verruijt）**：$\Delta t_0 \gtrsim h^2\gamma_w/(6Ek)$ 量级（h 为排水面附近特征单元尺寸）；过小初始步长会加剧"skin effect"振荡（准则公式符号在提取文本中缺失，数值见下）。
- **geostatic step**：含初始应力状态的分析第一步应为 geostatic 步，Abaqus 会校验初始应力与外载平衡，不平衡则迭代建立平衡应力场。
- **Cam-clay**：临界状态塑性；零应力下无刚度，必须先定义初始（静水）应力；弹性部分可用 linear elastic 或 porous elastic 模型。

## 模型设置要点与对比结论
- **Terzaghi 固结**：2.54 m 土柱，顶面突加 689.5 GPa 荷载并完全排水；CPE8P（小应变）/CPE4P（有限应变）；渗透率随孔隙比线性变化（e=1.5 时 8.47e-8 m/s，e=1.0 时小一个量级）。第一步单增量建立均匀孔压场，第二步自动步长固结；初始步 0.06 s（按 Vermeer–Verruijt 准则算出 ≈0.05 s 下限），稳态判据为孔压变化率 <11.5 kN/m²/s。结果与 Terzaghi–Peck 解析解符合良好（后期因容差宽松略失精度）；固结度-归一化时间曲线对比；20 增量达稳态，末步增量约为初始的 8000 倍——凸显自动步长价值。有限应变下渗透率"plugging"效应使孔压消散变慢；小应变分析过高估计最终位移，说明大荷载下几何非线性不可忽略。
- **三轴固结（Cam-clay）**：长径比 3 轴对称试样，0.1 MPa 初始静水围压，400 天压至 40% 初始高（忽略几何非线性以专考材料非线性）；光滑/粗糙压板两工况；$\Delta u_{max}$=0.16 kPa；p–q 平面应力轨迹显示屈服后软化直至临界状态线（perfectly plastic）；粗糙压板导致非均匀应力场，需用 solution controls 覆盖默认平均力幅值（取典型节点力 100 N），否则过度迭代。
- **二维有限应变固结**：35 个 CPE8RP（附 CPE4P 验证），荷载/E=1:2，ν=0，e₀=1.5，排水顶面。
- **粒状材料极限载荷**：Mohr-Coulomb（φ=20°，c=0.069 MPa）与 linear Drucker-Prager 在平面应变下参数匹配（associated：β≈30.16°、d=0.137 MPa；nondilatant：β≈30.64°、d=0.140 MPa，具体转换参数符号部分缺失）；hyperbolic 与 exponent 屈服面通过参数退化（exponent 形式须 $a=1.0$ 等）约化为等价线性形式交叉验证；Drucker-Prager/Cap 模型 cap eccentricity 0.1、transition surface 参数 0.01。
- **一维热固结**：Terzaghi 问题的热对应版（Aboustit 参数）；孔压稳定极限给出最小时间增量 0.1；$\Delta u_{max}$=1.1、ΔT_max=3；自动步长，21.1 时刻与参考解对比。
- **圆柱热源固结**（Booker–Savvidou 放射性废物罐理想化）：半径 0.1604 m 热源埋于 10 m 土柱，C3D8RPT 等单元；热扩散与渗流两个时间尺度比 ≈2；与点源积分解析解对比，粗网格（2718 单元）早期吻合好、细网格（9816）全程更好；须用 solution controls 指定非默认初始 time average pore fluid flux 及较大残差比，否则连续性方程被当作线性而漏掉孔压迭代修正。

## 常见误区
- **初始步长过小**：扩散问题初始"skin effect"解在粗网格下无法分辨，过小步长只增加振荡与成本，遵循 Vermeer–Verruijt 下限。
- **忘做 geostatic 步**：初始应力与外载不平衡时后续结果不可信。
- **通量很小时用默认收敛控制**：孔压增量可能被判"线性收敛"而不迭代，必须用 solution controls 调整。
- **Cam-clay 零初始应力**：材料无刚度会失败，须先给初始静水应力。
- **Mohr-Coulomb/DP 顶点处流动方向**：光滑化模型不能复现顶点效应引起的局部化；模拟真实材料须用非关联流动避免过度剪胀。

## 要点速记
1. 一维固结用单排 CPE4P/CPE8P 二维单元模拟。
2. 固结精度由每步最大孔压/温度变化控制，而非只看增量数。
3. 渗透率随孔隙比变化会显著改变瞬态响应（plugging）。
4. 自动时间步 + 无条件稳定积分是扩散问题的标准做法。
5. Abaqus 渗透率输入值 = 渗透率/孔流体比重，注意换算。
6. 粗糙接触引起非均匀场时调整 solution controls 的平均力幅值。

## 关联
- **ch010**：孔隙流体-应力耦合的其他基准（非饱和渗流、wicking）。
- **ch026**：塑性模型考核（含黏土三轴试验）。
- **外部概念**：Darcy 定律、临界状态土力学、Biot 固结理论。
