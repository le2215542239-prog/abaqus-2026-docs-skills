# Chapter 026: Material Tests / Plasticity and creep

> 来源：Abaqus Benchmarks Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：弹塑性板、ORNL 双轴、单向钢筋混凝土板、饱和黏土三轴、节理材料、蠕变积分、可压碎泡沫、循环试验、灰铸铁、泡沫压痕、缺口混凝土梁（Mode I 与混合模式）、滑移率相关摩擦、厚壁圆筒（塑性/蠕变/加压）、含孔板拉伸、地应力无限介质

## 核心要点
本章考核塑性与蠕变本构的积分精度及工程应用：率无关金属塑性、ORNL 硬化、Cam-clay、jointed material、Drucker-Prager/Cap、crushable foam、concrete damaged plasticity/brittle cracking、Hill 各向异性塑性、蠕变/松弛积分的显式-隐式自动切换。校核材料模型实现与参数标定时查阅。

## 关键概念
- **蠕变积分自动切换**：Abaqus 先用显式积分，若稳定性限制过严（连续 10 个增量小于剩余时间的 2%）或出现塑性，自动切换无条件稳定的 backward difference 隐式积分；精度由 quasi-static 步的蠕变应变增量容差控制（经验取值：可容忍应力误差/弹性模量）。
- **蠕变律**：$\dot{\varepsilon}^{cr}=Aq^nt^m$（time hardening）与应变硬化形式；Singh-Mitchell 律 $\dot{\varepsilon}^{cr}=Ae^{\alpha\sigma_u}(t_1 t)^m$（DP/Cap 仅凝聚力机制）；硬化曲线 $\sigma=\sigma_0(1+(\bar\varepsilon^{pl})^\mu)$。
- **ORNL 塑性**：Ziegler 随动硬化 + 循环屈服面放大（满足条件后屈服应力从 207 MPa 升至第 10 循环的 234 MPa）；参考解程序 ornlbiaxialload_exact.f 将每增量再分 1000 子增量积分。
- **tension stiffening**：混凝土开裂后钢筋-混凝土相互作用的间接建模（开裂后拉伸强度线性衰减）；对载荷-位移响应形状影响显著。
- **concrete damaged plasticity / smeared cracking / brittle cracking**：Standard/Explicit 三套混凝土开裂模型；后裂行为以 stress-displacement（或断裂能 $G_f$）定义以降低网格敏感性；拉伸损伤变量须保证换算后的"塑性"位移单调递增。
- **crushable foam**：volumetric hardening（参数 k=单轴/静水压缩屈服比、$k_t$=静水拉伸/压缩屈服比）与 isotropic hardening（需塑性 Poisson 比）；率相关版加 inverse viscosity D 与幂指数 p。

## 模型设置与对比结论
- **弹塑性板**：单平面应力单元，kinematic hardening 非比例加载（Foster Wheeler 精确解，Problems 8/9）；单轴（E=68.94 GPa、屈服 68.9 MPa）与双轴（E=207 GPa、硬化斜率 11 GPa，载荷由小程序 AMP 预生成 amplitude 文件）两工况；结果与精确解吻合非常好，双轴工况被认为是塑性实现的严苛考验。
- **单向 RC 板（Jain–Kennedy 实验）**：四点弯简支单向配筋板；Standard 用梁/壳/实体/连续壳四种模型互验（厚度方向 9 个积分点平滑开裂传播；减缩积分线性单元厚度至少 4 层）；Riks 法处理失稳段，终止条件取跨中位移 9 mm；**结论**：无 tension stiffening 时开裂即掉载荷，加入后与实验吻合；倒塌载荷（钢筋屈服控制）各模型均预测良好；Explicit 三种 tension stiffening 值（5/8/11×10⁻⁴）中 8×10⁻⁴ 最贴近实验，且响应后段几乎只由钢筋屈服决定；Explicit 用位移（速度线性升至 5 in/s）控制加载避免惯性效应；shear retention 取开裂位移 100 倍处耗尽，影响很小。
- **饱和黏土三轴（Cam-clay 扩展）**：屈服函数 $1/\beta^2(p/a-1)^2+(q/(Mga))^2-1=0$，β=0.5（湿侧盖帽）、K=0.75（第三不变量）、M=1.0、λ=0.174、κ=0.026、a₀=58.3 kN/m²；排水试验用纯位移单元；先 geostatic 步校验初始应力不违反屈服。
- **节理材料**：单 C3D8 单元，两组夹角 2φ 的弱面，方向变化构造破坏包络；节面 Coulomb 滑动（c=1000、φ=45°、关联流动），基体 Drucker-Prager（d=8000、β=45°）；节张开时对应方向弹性刚度为零（各向异性弹性）。
- **蠕变积分验证**：8 个独立单平面应力单元（数据行/用户子程序 CREEP × time/strain hardening × 蠕变/松弛全组合），常应力蠕变在增量内用精确积分；蠕变试验 2.57 s 后由显式切隐式，末期步长超 40000 s；与闭式解全部吻合；耦合蠕变+塑性（Mises 拉伸、DP 拉伸、DP/Cap 压缩 ramp 加载）与闭式解极好一致；DP/Cap 在低应力段 CE22/CEEQ 略偏离理论（蠕变势的固有缺点，阶跃加载下不出现）。
- **crushable foam 标定（Dytherm 2.5）**：E=3.0 MPa、ν=0.2、单轴屈服 0.22 MPa、静水压缩屈服 0.2 MPa、k=1.1、$k_t$=0.1（volumetric）、塑性 Poisson 比 0（isotropic，因实验观测无侧向应变）；缺拉伸数据时假设静水拉伸强度为压缩的 1/10；率相关 D/p 需多应变率数据（此处缺失）。
- **循环试验标定**：稳定循环标定随动硬化 C=33.55 GPa、γ=701.3（屈服 46.9 MPa 起）；各向同性硬化由拉压屈服差一半得弹性区间 96.2 MPa；首半循环弹性区间变化设为零以补偿首循环形状差异。
- **灰铸铁双轴（Coffin 数据）**：单轴拉/压吻合好；等双轴拉伸与纯剪在高应力（>70% 断裂应力）处偏刚约 20%（Rankine 准则近似所致，极高应力下屈服机制由 Rankine 转为 Mises）；单轴压缩下模型预测零永久体积变化。
- **泡沫压痕**：聚氨酯泡沫板 30 mm 厚，刚性圆柱/半球冲头（半径 82.5 mm）压入约 90% 厚度；CPE4/CAX4（Standard）、CPE4R/CAX4R（Explicit）；Coulomb 摩擦 0.2、最大剪牵引 0.115 MPa；非关联流动须开 unsymmetric storage and solution；冲头附近应力集中须用 solution controls 放宽收敛容差；含 Standard↔Explicit 双向 import 考核。
- **缺口混凝土梁三点弯（Petersson）**：CPS4R/C3D8R，三级网格（70/280/1120 单元）；E=30 GPa、开裂应力 3.33 MPa、$G_f$=124 N/m；Standard 用 Riks；Explicit 速度线性升至 0.06 m/s 保准静态（开裂后仍见惯性振荡）；应力-位移型后裂定义降低网格敏感性。
- **混合模式缺口梁（Arrea–Ingraffea）**：CPS4R，粗 210/细 840 单元；载荷经方程约束的刚性梁 AB 传递；D、B 点载荷分布于 30 mm 长度防局部 hourglassing；演示 Explicit 将断裂能数据转换为开裂应力-开裂应变数据的机制。
- **滑移率相关摩擦**：静摩擦系数指数衰减至动摩擦（$\mu_k$=0.1 @ 2.5 in/s），衰减系数由 Abaqus 按试验数据拟合；高速段默认比率 5%；粗糙界面用 Lagrange 摩擦+高摩擦系数。
- **厚壁圆筒大应变（Prager–Hodge 刚塑性精确解）**：CAX8/CPE8 全积分单元因不可压缩性导致平均压力应力严重振荡、结果差；hybrid（CAX8H）独立插值压力、4 节点单元 selective reduced integration，均与精确解极好吻合——**减缩积分 8 节点几乎总是优于全积分**。
- **厚壁筒蠕变**：60 MPa 内压突加（静态步纯弹性）→ quasi-static 步 50 小时；容差 5×10⁻⁶；第 44 增量（27,108 s）切换隐式，末段步长达 39,600 s；只关心稳态时放大容差最省。
- **厚壁筒加压（失稳）**：内径位移控制（压力加载会因失稳无法追踪）；径向速度 ramp 至 5、0.2 s（远低于波速两个量级）抑制动态效应；20 单元穿厚，加载超过极限载荷。
- **含孔板拉伸**：30×30 板孔半径 4，CPS4R+enhanced hourglass；各向同性 Mises 与 Hill 各向异性（屈服比 3:2、2:3，验证屈服面凸性）；Explicit 全程 vs Explicit→Standard import（更新/不更新参考构形两种，位移分别取 2.5 与 3.75 使终态一致）。
- **地应力无限介质**：extended Drucker-Prager（φ=40°、ψ=0°、K=0.9、理想塑性）；无限元维持初始地应力平衡（第一步 5 ms 内应无应力变化），第二步突加表面压力 8 ms；轴对称/平面应变/三维（单层约束 x 位移）无限元网格与扩展有限元网格内部解几乎相同。

## 常见误区
- **不可压缩主导问题用全积分 8 节点四边形**：压力振荡毁结果，用减缩积分或 hybrid。
- **失稳结构用载荷控制**：极限载荷后无法收敛，改用位移控制或 Riks。
- **混凝土后裂用应力-应变定义**：网格敏感；改用应力-开裂位移或断裂能 $G_f$。
- **Explicit 脆断分析加载过快**：惯性振荡污染载荷-位移曲线；监控动能。
- **拉伸损伤参数使塑性位移非单调**：违反换算要求导致错误。

## 要点速记
1. 蠕变容差 = 可容忍应力误差/E；只求稳态时放大容差。
2. 混凝土结构必加 tension stiffening 并与实验载荷-位移曲线校核。
3. 弯曲问题减缩积分线性单元厚度方向至少 4 层。
4. 非关联流动必须激活非对称求解器。
5. 标定循环塑性用稳定循环而非首循环。
6. 地应力分析第一步验证无限元维持平衡（应力不变）。

## 关联
- **ch016**：土力学固结与 Mohr-Coulomb/DP 参数匹配。
- **ch025**：crushable foam 的弹性对应（hyperfoam）与率相关参数。
- **ch033/034**：NAFEMS 蠕变基础测试系列。
- **外部概念**：Riks 弧长法、断裂能正则化、Bauschinger 效应。
