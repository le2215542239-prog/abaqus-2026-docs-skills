# Chapter 015: Analysis Tests / Underwater shock analysis

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：一维水下冲击、潜没球/无限圆柱、一维空化、板/柱壳/球壳对平面/球面阶跃与指数衰减波的响应、耦合双结构、梁单元入射波载荷

## 核心要点
本章考核水下爆炸冲击（UNDEX）流固耦合：incident wave loading、声学介质空化、散射/总波公式（scattered/total wave formulation）、无反射边界与 acoustic-to-structure submodeling。做水下爆炸对舰船/结构响应分析时查阅。

## 关键概念
- **incident wave loading**：在流固界面历史数据中施加冲击波载荷；指定药包位置（charge location，平面波时仅用于定来波方向）与 standoff point（取结构上距药包最近点，使仿真从前沿刚到结构开始），压力时程由 amplitude 曲线给出。
- **scattered wave vs total wave formulation**：默认散射波公式；空化问题必须用 total wave formulation。
- **cavitation**：声学介质设 cavitation pressure limit（例中为零），绝对压力（入射+散射+静压）变负即空化。
- **nonreflecting boundary**：流体网格外表面用 surface impedance 施加平面/圆形/球面辐射边界（一维吸收边界对一维声波是精确的）。
- **tie constraint 耦合**：结构与流体耦合用 tie constraint，不要求网格协调。
- **acoustic-to-structure submodeling**：全局分析输出结构位移 U 与声压 POR，后续纯结构子模型由声压驱动，省去流体网格、显著降本。
- **POR**：声压自由度；结果中 POR 在数个单元长度内剧变即提示需加密网格。

## 典型模型设置
- **一维冲击**：单个 C3D8R + 单个声学单元（AC3D8/AC3D8R）tie 耦合，结构固有频率 1 Hz，流体密度与声速均 1.0；声学单元厚度 0.01 与 0.1 两种；Abaqus/Standard 与 Explicit 均与梯形积分参考解（Fortran 程序 u1d_shock_ref.f）**精确一致**；另做 restart 考核。Explicit 用 bulk viscosity（线性 0.02、二次 0.5）引入阻尼。
- **潜没球**：273 个 S4R + 3250 个 AC3D8R；流体单元径向 0.03、极向/方位向各跨 10°；预定义球面辐射边界。
- **无限圆柱**：半模型 36 个 S4R，粗（径向 0.035、10°）/细（0.02、5°）两种流体网格；Abaqus/Explicit 双精度、直接用户控制时间步；与 USA-STAGS 程序结果吻合良好；散射波与总波公式各做一组。
- **一维空化（Bleich–Sandler / Sprague–Geers）**：AC2D4R 流体柱 + 点质量+弹簧模拟浮动结构；质量比 $m_2/m_1$ = 0/1/5/25 四种；弹簧使 $m_1$ 固基频率恒为 5 Hz；比较固定时间步 $\Delta t=\Delta t_{CFL}/2$（$\Delta t_{CFL}=h/c$）与 Explicit 自动步长；与 CAFE 程序结果对比。大位移情形改用 CPE4R + 线性状态方程材料 + tensile failure 模拟空化 + CINPE4 无限元 + adaptive meshing。
- **壳体系列**：S4R/AC3D8R（圆柱，半对称薄轴向切片代表无限长）与 SAX1/ACAX4R（球，轴对称半圆截面）；线性 bulk viscosity 0.2–0.25、二次 1.2–10.0；耦合双板/双柱/双球考核流体传力与背衬（air-backed/water-backed）差异。
- **梁单元入射波**：8 个不同湿截面（0.3–35 m）梁阵列受 90° 平面波，验证 Hicks 公式（刚体加速度与裹挟流体质量相关，公式符号在提取文本中缺失）；Standard 与 Explicit 均测。

## 对比结论
- 一维问题与直接积分参考解精确一致（Standard/Explicit 皆然）。
- 无限圆柱与 USA-STAGS 吻合良好；空化算例与 Bleich–Sandler（1970）及 Sprague–Geers（2001）CAFE 结果对比；壳体系列与 Taylor、Huang、Schechter–Bort、Zhang–Geers 经典解对照（但改用工程材料参数，故非逐点重合）。提取文本未给出数值误差百分比表。

## 常见误区
- **流体网格太粗**：POR 峰值须在数个单元上可分辨，否则结果不可靠。
- **空化用默认散射波公式**：必须用 total wave formulation 并设 cavitation pressure limit。
- **漏设初始声静压**：空化判定依赖绝对压力，需指定 initial acoustic static pressure（自由面=大气压+浮体吃水压力，柱底线性增大）。
- **Explicit 不加 bulk viscosity**：冲击捕捉需要适当线性/二次体积粘度阻尼。

## 要点速记
1. standoff point 取结构距药包最近点，使波前沿恰在 t=0 到达结构。
2. 流固耦合用 tie constraint，网格无需协调。
3. 流体外边界用 surface impedance 加平面/圆/球面无反射条件。
4. 空化 = total wave + cavitation pressure limit + 初始静压。
5. 结构响应为主时用 acoustic-to-structure submodeling 降本。
6. Explicit 冲击分析选双精度并用直接时间步控制优化效率。

## 关联
- **ch012**：声学分析基准（声-结构耦合、辐射阻抗）。
- **ch021**：无限元（CINPE4）考核。
- **外部概念**：Taylor 板自由场解、USA-STAGS、CFL 条件、几何刚度与裹挟质量。
