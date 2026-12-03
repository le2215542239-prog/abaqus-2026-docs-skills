# Chapter 33: NAFEMS Benchmarks / Fundamental tests of creep behavior（1/2）

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Test 1A–7、8A–12A（NAFEMS R0027 "NAFEMS Fundamental Tests of Creep Behaviour", 1993）· Test 12B/12C 见 ch034

## 核心要点
本章为 NAFEMS R0027 蠕变基础测试前半：考核 Abaqus/Standard 蠕变积分在 secondary creep（稳态，幂律 n=5）、primary creep（带时间项 m=0.5）及 primary-secondary 组合下，载荷控制（应变增长）与位移控制（应力松弛）两类问题的精度。设置蠕变模型或校核 *CREEP 积分时查阅。

## 关键概念
- **统一材料**：E = 200×10³ N/mm²、ν = 0.3。
- **蠕变律（提取文本中公式符号缺失，按参数还原）**：secondary creep ε̇ᶜʳ = Aσⁿ，A = 3.125×10⁻¹⁴ /h，n = 5；primary creep 增加时间硬化项（m = 0.5）；Test 12 系列为 primary-secondary 组合（A₁ = 10⁻¹⁶、A₂ = 10⁻¹⁴、n = 5.0、m = 0.5），**用 user subroutine CREEP 定义**。
- **CETOL**：自动时间步的蠕变应变容差，各题不同（5×10⁻³ ~ 5×10⁻⁷ 不等，见下表）；表中时间点由自动步长算法给出。
- **Time hardening vs Strain hardening**：primary creep 位移控制/阶梯载荷题中两种硬化假设分别给出结果。
- **总蠕变时间**：多数 1000 h；阶梯载荷题 200 h；Test 12C 为 20000 h。
- **参考解来源**：载荷控制题有封闭解；位移控制题用 R0027 附录 A/B 的 time marching 程序。

## 各测试设置与误差水平（单元主要为 CPS8R；5A/5B 用 CPE8R；6A/6B/11 用 C3D20R；7 用 CAX8R/CCL24R；1A 另测 CPS6/CPS6M）

| 测试 | 类型 | 加载/约束 | CETOL | 误差水平 |
| --- | --- | --- | --- | --- |
| 1A 单轴载荷，secondary | 载荷控制 | σ=200 N/mm² @BC | 5×10⁻³ | 全 0.00% |
| 1B 单轴位移，secondary | 位移控制（松弛） | — | 5×10⁻⁶ | +1.4% ~ +3.75%（随时间略升） |
| 2A 双轴载荷，secondary | 载荷控制 | 200+200 N/mm² | 5×10⁻³ | 全 0.00% |
| 2B 双轴位移，secondary | 位移控制 | — | 1×10⁻⁵ | +1.3% ~ −2.6% |
| 3A 双轴(负)载荷，secondary | 载荷控制 | 200/−200 N/mm² | 5×10⁻⁴ | 0.00% ~ −0.01% |
| 3B 双轴(负)位移，secondary | 位移控制 | — | 1×10⁻⁵ | −2% ~ −7%（峰值 −6.99%） |
| 4A 双轴(2:1)载荷，secondary | 载荷控制 | 200+100 N/mm² | 5×10⁻⁴ | ≤0.02% |
| 4B 双轴(2:1)位移，secondary | 位移控制 | — | 1×10⁻⁶ | ≤0.94% |
| 4C 剪切载荷，secondary | 载荷控制 | 四边剪力 | 5×10⁻⁴ | ≤0.29% |
| 5A 平面应变双轴载荷，secondary | 载荷控制 | 200+100 N/mm² | 5×10⁻⁴ | ≤1.04% |
| 5B 平面应变双轴位移，secondary | 位移控制 | — | 1×10⁻⁵ | ≤0.54% |
| 6A 3D 三轴载荷，secondary | 载荷控制 | 300/200/100 N/mm² | 5×10⁻⁵ | ≤0.03% |
| 6B 3D 三轴位移，secondary | 位移控制 | — | 1×10⁻⁴ | ≤0.31% |
| 7 轴对称受压筒，secondary | 内压 P=200 N/mm² | CAX8R 4 单元；CCL24R 径向 4×环向 8=32 单元 | — | 稳态径向应力 −1.0% ~ −1.9%，环向 0.1%–1.0% |
| 8A–8C 单轴，primary | 载荷/位移/阶梯(200→250 N/mm²) | time/strain hardening 并列 | 5×10⁻³ / 5×10⁻⁶ | 载荷控制 ≤0.16%；位移控制 ±4.6%；阶梯载荷 ≤0.14% |
| 9A–9C 双轴，primary | 同 8 系列双轴版 | 同上 | 5×10⁻³ | 载荷控制 ≤0.11%；位移控制 +1.5% ~ +7.1%；阶梯 ≤0.53% |
| 10A–10C 双轴(负)，primary | 200/−200 N/mm² 系列 | 同上 | 5×10⁻³ | 载荷/阶梯 ≤0.2%；位移控制 −1.3% ~ +7.0% |
| 11 3D 三轴载荷，primary | 载荷控制 | 300/200/100 N/mm² | 5×10⁻⁷ | ≤0.03% |
| 12A 单轴载荷，primary-secondary | 载荷控制 | 200 N/mm²；**CREEP 子程序** | 1×10⁻⁵ | 早期 −14.4%，末期 −2.0% |

## 对比结论
- **载荷控制（蠕变应变增长）精度极高**：多数测试全程 ≤0.2%，secondary 题甚至全 0.00%——幂律蠕变在恒定应力下的积分几乎精确。
- **位移控制（应力松弛）误差最大**：secondary 题 +1%~−7%（3B 达 −6.99%），primary 题达 ±7%（9B time hardening 536.87 h 时 +7.12%）；strain hardening 一般略优于 time hardening。
- **阶梯载荷**下 time hardening 与 strain hardening 都保持 ≤0.5%。
- **Test 12A（CREEP 子程序，primary-secondary）**早期误差 −14.35%，随时间收敛到 −2%。
- Test 7 证明 CAX8R 与 CCL24R 的厚壁筒稳态蠕变应力分布一致（差异 <0.01% 量级）。

## 常见误区
- **用载荷控制题的 0% 误差推断位移控制题精度**：应力松弛类问题误差大一个数量级，需单独验证。
- **CETOL 一刀切**：各题 CETOL 从 5×10⁻³ 到 5×10⁻⁷ 不等；太松导致早期时间点误差（如 12A），太紧浪费步数。
- **primary-secondary 蠕变忘用 CREEP 子程序**：Test 12 系列的组合律不在内置模型中，须 user subroutine CREEP。
- **混用 time/strain hardening**：阶梯与松弛问题两者结果不同（如 8C 末态 0.2264 vs 0.3211），建模时须明确选择。

## 要点速记
1. 蠕变验证先做载荷控制题（期望 ≤0.2%），再做位移控制题（容差放宽到 ±7%）。
2. 按文档给定 CETOL 设置，时间点由自动步长生成，直接对表比对。
3. 位移控制题区分 time hardening 与 strain hardening 两组参考值。
4. primary-secondary 组合蠕变律用 user subroutine CREEP。
5. Test 7 是厚壁筒稳态蠕变应力分布的标准校核（CAX8R/CCL24R 均可）。

## 关联
- **ch034**：本基准的 2/2（Test 12B/12C）。
- **ch026**：Plasticity and creep（creep integration 验证、厚壁筒蠕变等）。
- **外部概念**：*CREEP keyword 的 TIME HARDENING/STRAIN HARDENING 选项、CETOL 容差。
