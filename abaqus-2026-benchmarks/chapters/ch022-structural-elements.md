# Chapter 022: Element Tests / Structural elements

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：barrel vault 屋顶、夹挤圆柱/球、壳单元歪斜敏感性、连续体与壳单元线性弯曲性能、Raasch 钩、扭转梁/飘带、三点支撑三角板、曲面壳热载、随动载荷、变厚度壳、球盖瞬态、螺旋桨旋转

## 核心要点
本章是壳/梁/膜单元的大型选型基准库：考核薄壳 Kirchhoff 与厚壳横向剪切公式、弯曲锁死、沙漏控制、网格畸变与歪斜敏感性、随动载荷与大转动。为具体结构选壳单元（S4R/S4/S8R5/S3R/STRI65/SC8R…）时必读。

## 关键概念
- **薄壳 vs 厚壳单元**：S4R5/S8R5/S9R5/STRI3/STRI65 为薄壳（Kirchhoff 假设，STRI3 代数施加、其余数值施加）；S4R/S4/S3R/SC6R/SC8R 用 assumed strain 处理横向剪切，薄厚通用；S8R 主打厚壳，用于薄壳时以 penalty 施加 Kirchhoff 约束。
- **弯曲锁死与对策**：全积分线性等参元弯曲过刚；对策为二阶等参元、incompatible mode（CPS4I/C3D8I 等）、减缩积分+enhanced hourglass control（与 incompatible mode 同属 assumed strain，线弹性位移解几乎相同）、continuum shell。
- **hourglassing**：减缩积分引入零能模式；enhanced hourglass control 基于 enhanced assumed strain，线弹性下位移精度好且对非线性材料抗沙漏更强。
- **三大经典壳测试**：barrel vault、pinched cylinder、点载半球壳（LE3）——三者全好的单元被认为对多数壳问题可靠，但三者都是规则几何，不能覆盖不规则几何情形。
- **子模型/壳-实体耦合**：shell-to-shell 与 shell-to-solid submodeling、shell-to-solid coupling 在夹挤圆柱算例中考核。

## 模型设置与对比结论
- **Barrel vault（自重屋顶）**：跨 15.24 m、厚 76.2 mm 薄壳，自由边中点竖向位移参考解 91.2 mm。规则网格：二阶薄壳 S8R5/S9R5 最有效（2×2 网格误差已 1.9%，9×9 为 0.6%）；S4 的 18×18 误差 0.77%；一阶三角形明显较差。不规则网格全面变差；S8R 粗不规则网格误差达 −38.8%，警示薄壳高应变梯度区 S8R 必须用规则网格。Explicit 用 S4、S4R（enhanced hourglass）、S3R、S3RS。
- **Pinched cylinder（端部刚性隔板圆柱夹挤）**：厚/径=1/100 薄壳；参考解（Lindberg，基于 Flügge 级数）径向位移 0.1825×10⁻⁴。S8R5/S9R5 最准，S8R 较差；一阶中 STRI3 最好；STRI65 等节点数对比下收敛慢（等单元数才公平）。子模型：全局 S4R 误差 40%/13% → 子模型 11%/2%；全局 S8R 6% → 子模型 0.7%。Explicit 开几何非线性结果不变但 CPU 增约 30%。
- **Pinched sphere**：半模型，SAX1（10/20 单元）、SAX2（5/10 单元）轴对称 + 6° 环向条带壳/连续壳模型；Explicit 用前 10% 时间 ramp 加载 + viscous pressure 阻尼获得准静态解。
- **Skew shell（歪斜敏感性）**：10 mm 厚、1 m 边长斜板（长厚比 100），均布压 1e-6 MPa、四边简支，斜角 90°/80°/60°/40°/30°，三级网格，对标 Morley (1963) 级数解与 Robinson (1985)。S3R/STRI3/STRI65 及 S4R5/S4R/S4 除最粗网格外各斜角均合理；二阶 S8R5/S9R5 更好。Explicit 弯矩取共享节点各单元积分点均值。
- **线性弯曲性能总论**：悬臂端载+圆环屈曲两问题；S4 的 assumed strain 膜公式消除面内弯曲寄生剪应力与 Poisson 效应人为刚化；减缩积分用 uniform strain formulation；薄壁弯曲推荐壳/梁单元（出平面弯曲）。
- **Raasch 钩**：双圆弧钩（半径 0.3556/1.1684 m），端部面内剪力经 distributing coupling 施加（等效 8.7563 N/m 均布）；S4 五级加密（1×9→20×144），S4R 与 SC8R 对照，参考解用 C3D20R 细网格。
- **Twisted beam（MacNeal–Harder）**：12 in 长悬臂扭转 90°，厚（0.32 in）/薄（0.05 in）两工况×面内/面外剪载；所有壳与梁（B31/B32/B33）模型收敛到解析解；面外载荷在固定端产生面内弯曲，一阶三角与减缩积分四边形需加密才准，S4 与二阶减缩单元直接准确；SC8R 厚度方向单层位移过大（drill 刚度处理差），≥2 层即良好；Explicit 测 S4R/S4RS/S4RSW。
- **Twisted ribbon / ribbon with moments（Batoz 1982）**：长宽比 2–10 变化；端部一对反向力（−1.0）或 y 向力矩 1.0；E=1e7、ν=0.25；S9R5 截面用 Gauss 积分。
- **三点支撑三角板**：粗（7 节点）/细（19 节点）网格；边界切向均布矩 300/length + 线性分布扭矩 194.85/length；节点等效矩与形心位移对标虚位移原理理论解；积分点外推致节点矩误差可观，形心位移偏大并随加密收敛。
- **曲面壳均匀热载**：1/8 球面带开孔，0.4 in 厚、半径 100 in，0→430°F；第一步 linear perturbation、第二步几何非线性 general 步（小变形下结果几乎相同）；最终节点力为零致残差与范数同量级，需用 solution controls 放宽平衡容差。
- **随动载荷壳弯曲**：双梁同 run——BEAM1 随动载荷、BEAM2 恒定方向载荷；400 mm 长、40 个 S4R；端部 12500 N/m 边界牵引。
- **变厚度壳/膜**：楔形板（厚 3→1，长 100、宽 20）与大半径锥形轴对称圆柱（半径 1e6 消除环向应力）；壳端部弯矩 3/长度、膜面内力 50/长度；continuum shell 厚度由节点几何定义。
- **球盖瞬态**：半径 22.27 in、厚 0.41 in 弹塑性球盖（屈服 240000 psi、硬化模量 0.21e6 psi），600 psi 阶跃压力；3D 用 75/147/243 个 S4R/S4RS、轴对称用 20/40/60 个 SAX1。
- **螺旋桨旋转**：刚性轮毂（C3D8R 离散刚体）+ 两片变形叶片（S4R/S4RS/C3D8R 六种组合），初速 314.16 rad/s 转 2 s（>5 整圈）；刚体圈数多须在 section controls 指定二阶精度单元公式（另跑一阶公式对照）；角动量守恒下叶片离心拉伸使惯量略增、平均转速略降。

## 参考表（Barrel vault 自由边中点位移误差节选）

| 单元 | 粗网格 | 细网格 |
|---|---|---|
| S8R5/S9R5 | 2×2: +1.9% | 9×9: +0.6% |
| S4 | 4×4: +4.7% | 18×18: +0.77% |
| S4R | 4×4: +19.7% | 18×18: +1.6% |
| STRI3 | 4×4: −25.8% | 18×18: −2.5% |
| S8R（不规则粗网格） | −38.8% | −1.7%（细） |

## 常见误区
- **薄壳高梯度区用 S8R+不规则网格**：误差可近 40%，必须规则网格。
- **continuum shell 厚度方向单层**：drill 刚度差致位移过大，至少 2 层。
- **一阶三角形用于大弯曲/膜梯度区**：仅用于四边形难以剖分处。
- **Explicit 准静态忘阻尼**：需 ramp 加载+viscous pressure 抑制动态效应。
- **残差范数近零问题硬卡默认容差**：热膨胀类零节点力问题须放宽平衡容差。

## 要点速记
1. 薄壳首选 S8R5/S9R5；通用薄厚兼顾选 S4R/S4。
2. 弯曲问题避开全积分线性单元，用 incompatible mode 或减缩积分+enhanced hourglass。
3. 网格尽量沿主曲率线；畸变必降精度。
4. 新单元组合先做收敛研究。
5. 夹挤类局部响应用 submodeling 显著提精度（40%→2%）。
6. 多圈大转动问题在 section controls 用二阶精度公式。

## 关联
- **ch020**：连续体单元弯曲性能（与壳对照）。
- **ch027–029**：NAFEMS 线弹性/自由振动壳测试（LE 系列）。
- **外部概念**：Kirchhoff/Mindlin 壳理论、MacNeal–Harder 单元测试集、drill 自由度。
