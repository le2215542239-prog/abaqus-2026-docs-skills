# Chapter 35: NAFEMS Benchmarks / Composite tests

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：R0031(1) 层合条三点弯曲、R0031(2) 缠绕厚壁筒压力+热载、R0031(3) 三层夹芯壳法向压力（NAFEMS R0031 "Composites Benchmarks", 1995/Issue 2 2001）

## 核心要点
本章是 NAFEMS R0031 复合材料基准三题，对比**复合截面壳（composite shell）、叠层实体（stacked solid）、continuum shell（SC 单元）**三种层合建模路线的精度。为复合材料结构选择建模策略时查阅。

## 关键概念
- **三种建模路线**：(1) composite section——单层单元+复合截面定义各层；(2) stacked——每层一个单元沿厚度堆叠；(3) stacked-composite——蒙皮用复合单元、芯层用单层单元混合堆叠。
- **continuum shell 约束**：SC6R/SC8R 网格用 equation constraint 在中面提供等效简支运动约束。
- **材料（正交各向异性，分量符号在提取文本中缺失）**：R0031(1) E₁=100 GPa、E₂=E₃=5 GPa、ν≈0.3–0.4、G≈2–3 GPa；R0031(2) 内筒各向同性 E=2.1×10⁵ MPa、α=2.0×10⁻⁵/°C，外缠绕筒 E₁=130 GPa、E₂=E₃=5 GPa、G≈5–10 GPa、α₁=3.0×10⁻⁶/°C；R0031(3) 面板 E₁=1.0×10⁷ psi、E₂=4.0×10⁶ psi，芯层极软（E=10 psi，G 10 psi–3.0×10⁴ psi），continuum shell 的厚度模量取得足够高以避免解析解中忽略的 pinching 效应。

## 各测试考核对象与结论

### R0031(1) 层合条三点弯曲（C3D8R/C3D20/CSS8/S4R/S8R/SC6R/SC8R）
- 1/4 模型；线性单元 10×2、二次单元 5×1；C 点线载荷 10 N/mm，A、B 简支。
- 参考解：E 点挠度 −684（单位提取文本缺失）、D 点应力 −4.1、E 点横向剪应力 −1.06。
- 结论：
  - **Composite S8R 最准**：−0.4%/+0.5%/0%。
  - 挠度：continuum shell 系（SC6R/SC8R/CSS8）系统性偏低 −7% ~ −8%；stacked C3D20 +3.4%。
  - 横向剪应力是难点：composite C3D20 的 D 点应力 −73%；composite/stacked-composite 截面内力在 section point 处偏差可达 +86% ~ +111%。
  - Explicit：composite S4R 挠度 −8.8%；stacked C3D8R −12.7%、D 点应力 +41.7%。

### R0031(2) 缠绕厚壁筒压力+热载（C3D8R/C3D20/CSS8/S4R/S8R/SC8R）
- 1/4 截面 × 半长；continuum 单元 Standard 厚度向 2 层、Explicit 4 层堆叠。
- 载荷 Case 1：内压 200 MPa；Case 2（仅 Standard）：内压 + 升温 130°C。
- 考核：内/外筒在 r = 23/25/27 处的应力（参考解 1565/1430/875/759 MPa；Case 2 为 1381/1260/1096/936）。
- 结论：
  - **Stacked C3D20 最准**：Case 1/2 全部 ≤0.6%（仅 −3.1% 一处）。
  - Composite 壳/SC8R 对单层只能给一个厚度平均应力，r=27 处误差 12.8%–18.6%——**厚度方向应力梯度大时复合截面单层模型不足**。
  - Stacked SC8R 与 stacked CSS8 居中（多数 ≤5%）；Explicit S4R 与 stacked C3D8R ≤3.8%（除 r=27 的 15.8%）。
  - enhanced hourglass control（*）对 SC8R 结果几乎无影响。

### R0031(3) 三层夹芯壳法向压力（S4R/S8R/SC6R/SC8R）
- 1/4 模型：S8R 4×4（Standard）、S4R 8×8（Explicit）、SC 8×8；SC 分 composite 单层与三层堆叠两种。
- 四边简支，100 psi 均布法向压力；参考解：C 点挠度 −0.123、C 点应力 34449/13350、E 点 −5068。
- 结论：S8R 全部 ≤3.4%；composite SC8R ≤3.3%；**stacked SC6R/SC8R 位移误差反而更大（4.8%/6.5%）**；Explicit S4R 位移 9.8%、E 点应力 12.3%。stacked continuum shell 报告的位移为上、下蒙皮的平均值。

## 常见误区
- **厚度方向应力梯度大时用单层复合截面**：R0031(2) 显示 r=27 处误差达 18.6%，须 stacked 建模。
- **相信 stacked 必优于 composite**：R0031(3) 中 stacked SC 位移误差大于 composite——夹芯结构复合截面已足够。
- **截面内点应力直接当精确值**：R0031(1) 中 section point 横向应力偏差可达 +100%，横向剪应力建议用 stacked 实体逐层提取。
- **continuum shell 忘加中面约束**：简支边界需 equation constraint 提供等效约束。

## 要点速记
1. 一般层合板壳首选 composite shell（S8R/S4R）：精度 1%–3%，成本最低。
2. 厚度方向应力梯度显著或需逐层应力时，用 stacked solid（C3D20 最优）。
3. continuum shell 的 stacked-composite 混合建模适合"蒙皮+芯层"结构。
4. 横向剪应力是最难考核量，误差可达 30%–110%，须 stacked 实体建模。
5. 软芯夹芯结构中 continuum shell 厚度模量要取大以避免 pinching。
6. Explicit 算复合材料静态题时误差普遍比 Standard 大 2–5 个百分点。

## 关联
- **ch002**：Composite shells in cylindrical bending、厚复合筒内压等复合材料静力算例。
- **ch024**：Delamination analysis of laminated composites（层合复合材料分层）。
- **ch022**：壳单元性能测试（SC 单元约束方法一致）。
