# Chapter 008: Using Shell Elements

> 来源：Getting Started with Abaqus/CAE（Abaqus 2026 官方文档）· 本章节覆盖页面：Shell thickness and section points、Shell normals and shell surfaces、Initial shell curvature、Reference surface offsets、Shell formulation – thick or thin、Default/Alternative material directions、Selecting shell elements、Skew plate analysis 算例各页、Element normals、Symbol plots、Material directions、Evaluating results based on tabular data、Related examples、Suggested reading、Summary

## 核心要点
本章讲壳单元的关键建模决策：厚/薄壳 formulation、section points、法向与 SPOS/SNEG 面、参考面偏置、局部材料方向，并用 skew plate（斜板）算例演示局部坐标系边界条件与结果解读。建壳模型或解读壳输出（SNEG/SPOS、材料方向应力）时查阅。

## 关键概念
- **厚/薄壳判据**：厚度/跨度比 > 1/15 为"厚"（横向剪切柔度重要），< 1/15 为"薄"（可忽略）；复合材料（尤其夹层）横向剪切刚度低，阈值应更小。thin-only 单元强制 Kirchhoff 约束（中面法线保持法向）；thick-only 为二次四边形；general-purpose 单元厚薄皆宜。
- **Section points**：壳厚度方向积分点。分析中积分截面刚度时可指定任意奇数个点；均质壳默认 5 个，反向塑性弯曲建议 9 个，线性问题 3 个即精确。线性弹性壳宜在分析开始时一次算好截面刚度（更快，以合力/合力矩计算；默认输出底面、中面、顶面应力应变）。
- **SPOS / SNEG**：壳正法向一侧为顶面 SPOS、负法向为底面 SNEG，用于接触定义与厚度方向输出定位。三维壳法向由节点顺序按右手定则；轴对称壳为节点 1→2 方向逆时针转 90°。**相邻单元法向应一致**；正压强载荷沿正法向（element-based 约定与 continuum 相反，surface-based 一致）。
- **Initial shell curvature**：Abaqus 自动由节点法向估计初始曲率；同一节点相邻单元法向夹角 <20° 时做平均平滑，否则视为 fold line（折线）。无法平滑时在 .dat 发警告；可在 input file 节点坐标后给法向分量或用 NORMAL option（Keywords Editor）强制折线。
- **Reference surface offsets**：参考面（节点所在面）可偏离中面，偏置值以厚度分数表示：0.5/SPOS=顶面、−0.5/SNEG=底面、默认 0=中面。大偏置对曲面壳产生面积分误差，Explicit 会自动增大转动惯量（约偏置平方量级）影响动力学——大偏置改用 MPC 或刚体约束。
- **默认局部材料方向**：局部 1 向=全局 1 轴在壳面的投影（若全局 1 轴垂直壳面则用全局 3 轴投影）；局部 2 向与 1 向、正法向成右手系。圆柱壳上会出现局部 1 向在环向与轴向之间跳变的问题，需自定义方向。

## 单元选择建议
- **S4R**：线性、有限膜应变、减积分四边形，健壮、适用面广（默认首选）。
- **S4**：全积分线性四边形，需要更高精度、抗膜/弯曲 hourglass 或面内弯曲时用。
- **S3/S3R**：三角形通用单元，常应变近似，弯曲/高应变梯度需细网格。
- **二次壳**（S8R 等）：小应变薄壳极有效，无 shear/membrane locking；接触中避免二次三角形 STRI65，改用 9 节点 **S9R5**。
- **S4R5**：几何线性大模型更省。
- **小膜应变壳**（S4RS、S4RSW、S3RS）：Explicit 中小膜应变+大转动问题高效。
- 复合材料层合壳要计及剪切柔度：用适合厚壳的单元（S4、S4R、S3/S3R、S8R）并检查平面假设。

## Skew plate 算例要点
- 问题：板相对全局 1 轴斜 30°，一端固支，另一端沿平行板轴的滑轨约束；20 kPa 均布压强求跨中挠度，并评估线性分析是否有效（Abaqus/Standard）。
- 建模：三维 deformable planar shell part `Plate`（approx size 4.0）；材料 Metal（E=30×10⁹ Pa，ν=0.3）；**局部材料方向**：建 datum 坐标系（rectangular/cylindrical/spherical 皆可），指定最接近壳法向的局部轴，Abaqus 把其后的轴投影到壳面作为材料 1 向，2 向=法向×1 向；可附加绕轴旋转。滑轨端 BC 方向不沿全局轴，须用该局部坐标系施加。
- 网格：厚跨比 0.02（0.8 cm / 40 cm）+ 预估小应变 → 选二次壳 **S8R5**（薄壳小应变准确）；全局种子 0.1；模型改名 `Linear`，存 `SkewPlate.cae`。
- 后处理：
  - 单元法向显示：Options→Common→Normals 标签，Show normals。
  - **Symbol plots**：Field Output 工具栏选 Symbol，画 U（选 U3 分量）或 S 的 ALL_PRINCIPAL_COMPONENTS（主应力矢量：压箭头指向积分点、拉箭头指出；Options→Symbol 调箭头长度；Result→Section Points 切换厚度方向截面点；Feature edges 隐藏单元边）。
  - 材料方向可视化：Plot→Material Orientations→On Undeformed Shape，验证方向赋值。
  - 表格报告：Loc 1=section point 1（SNEG 面）、Loc 2=section point 3（SPOS 面）；应力相对局部材料系。
- 结果判读：峰值轴向应变 0.008（<4–5% 即小应变，S8R5 适用）；反力 RF3 Total=8.0E3 与压强载荷（20 kPa×1.0 m×0.4 m）平衡，伴随自平衡反力矩；跨中挠度约 5.4 cm ≈ 板长 5%——线性假设存疑，需 Nonlinearity 章的几何非线性分析复核。

## 常见误区
- **默认材料方向误读结果**：斜置/曲面结构中默认方向使 σ₁₁ 混合轴向与横向应力；应建局部坐标系对齐结构轴线。
- **壳法向不一致**：导致压强方向与 SPOS/SNEG 输出混乱；网格生成后检查法向。
- **大偏置当捷径**：大 reference offset 引起积分误差与 Explicit 动力学误差，应改用约束。
- **线性分析不验证假设**：挠度达板长 5% 时应做几何非线性复核。

## 要点速记
1. 一般壳模型先用 S4R；薄壳小应变追求效率用二次壳（S8R5/S8R）。
2. 非线性壳设 5–9 个 section points；纯线性弹性用"开始时一次算刚度"。
3. 接触与压强方向依赖 SPOS/SNEG，先统一法向。
4. 曲面/斜置结构自定义局部材料方向，再用 Plot→Material Orientations 验证。
5. 表格报告中 Loc 1/Loc 2 对应 SNEG/SPOS 截面点，别与全局系混淆。

## 关联
- **ch011**：skew plate 的几何非线性重分析。
- **ch005**：壳单元三类 formulation 汇总表。
- **ch017**：SPOS/SNEG 在接触定义中的作用。
- **外部概念**：Kirchhoff/Mindlin 板壳理论、横向剪切、主应力符号图。
