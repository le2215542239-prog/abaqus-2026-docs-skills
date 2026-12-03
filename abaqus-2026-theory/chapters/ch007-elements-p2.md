# Chapter 007: Elements（2/2）

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Finite-strain shell element formulation、Small-strain shells in Abaqus/Explicit、Axisymmetric shell with asymmetric loading、Transverse shear stiffness in composite shells、Rotary inertia for 5-DOF shells、Rebar modeling（2D/3D/shell）、Elbow elements、Frame elements with lumped plasticity、Buckling strut response、Tube support elements、Line spring elements、Flexible joint element、Rotary inertia element、Distributing coupling constraints、Hydrostatic fluid calculations

## 核心要点
本章覆盖有限应变壳（S4R/S3R/S3/S4）、Explicit 小应变壳（S4RS/S4RSW/S3RS）、rebar、elbow、frame、line spring、JOINTC、转动惯量单元、分布耦合与液静流体腔。公式符号在提取文本中大量丢失，保留公式结构与算法流程。

## 关键概念
- **有限应变壳（S4R/S3R/S3/S4）**：壳内点位置 = 参考面位置 + 厚度方向坐标×法向×厚度增加因子 λ（λ 与面内坐标无关）。定义参考面变形梯度与法向梯度；当前构形法向梯度不再由节点法线微分得到，而是按增量旋转独立更新。面内局部坐标做成 corotational：先按标准约定取正切向量，再加面内转动使变形张量对称化。壳法线更新用 quaternion 代数（增量旋转向量 → 旋转 quaternion → 法线旋转），曲率变化由增量旋转梯度经 quaternion 微分得到。
- **Explicit 小应变壳**：Mindlin-Reissner 弯曲理论（含横向剪切）+ Belytschko corotational velocity-strain 公式（每个单元嵌入随转局部坐标，计算量大幅减少）。S4RS 用单元中心 1 点积分；剪切因子 κ 在壳变薄时作为罚参数强制 Kirchhoff 法向性。用户看到的应力/应变仍按有限应变壳的坐标系输出（corotational 系对用户透明）。
- **轴对称壳（非对称载荷）**：参考构形轴对称；位移/转动沿周向 Fourier 展开且保持 φ=0 对称面——只允许面内弯曲，排除绕对称轴扭转。director 场方向用旋转向量定义并按增量更新。
- **复合壳横向剪切刚度与中面偏置**：复合/夹层壳横向剪切刚度须单独估算（提取文本公式缺失）；壳参考面可偏离中面，偏置量进入运动学。
- **5 自由度壳的转动惯量**：绕法线的第 6 自由度不存在，对小转动惯量做专门处理（提取文本细节有限）。
- **Rebar 建模**：2D——加强面恒垂直单元面，rebar 在 1 或 2 个点积分；3D——以 rebar 截面积、间距在 Gauss 点积分，忽略变形引起的截面积与间距变化（参考构形量）；壳/膜/面单元中 rebar 作成等效 smeared 正交各向异性层，平行于中面（壳可偏置至半厚度内）；几何线性分析中层属性不变，非线性中随有限应变更新；rebar 方向由与等参方向的夹角定义，变形由底层单元的变形梯度驱动（rebar 伸长 = F 作用于纤维方向）。
- **Elbow 单元**：弯头柔度来自截面 ovalization（壳式行为），弹性柔度可达同尺寸直管的 5–20 倍、应力应变 3–12 倍。线性分析可用柔度系数/应力强度系数（Dodge & Moore 1972）；非线性必须显式模拟 ovalization 与 warping：位移沿管周 Fourier 展开、沿管轴分段多项式；典型弯头需 4–6 个 Fourier 模态收敛，Abaqus 公式需 32–48 个本构计算站绕管一周。对用户表现为梁单元，但公式复杂、比梁贵。
- **Frame 单元（集中塑性）**：弹性响应为 Euler-Bernoulli；横向挠度用 4 阶多项式（曲率二次变化，含端部力/矩与均布载荷精确解），轴向 2 阶、扭转线性；广义应变 = 轴向应变+两曲率+扭转；15 个插值常数由两端 12 个自由度+内部节点 3 个力确定；弹性刚度 15×15 数值积分；温度沿轴线线性、截面内恒定；初始广义应变由用户给的初始广义力经弹性矩阵折算。
- **Buckling strut response**：frame 单元的可选响应——只承轴力且沿单元恒定。受压按 ISO 方程判屈曲起始（特征压应力、弯曲应力、Euler 屈曲应力、折减系数组合；另加强度方程防止大弯矩小轴力误切换）；受拉为等向硬化塑性。后屈曲用 Marshall strut envelope（现象学损伤弹性+滞回环，7 个常数，括号内有默认值；仅限 pipe 截面）。
- **Tube support 单元（ITS 类）**：管-支座间歇接触建模（圆孔或 egg-crate 支座）。单元 = 弹簧-摩擦链 + dashpot（环形空间流体效应，忽略流体剪切力）；关键简化：撞击不传递瞬时动量、无瞬时能量损失（局部压扁由等效弹簧模拟），故不需 Abaqus/Standard 标准冲击算法；该近似不合理时改用 gap 单元。
- **Line spring 单元（LS6/LS3S）**：Rice (1972) 概念——板壳部分穿透裂纹的廉价模型。裂纹两侧相对运动定义 6 个广义应变（I 型张开位移/转角、II 型面内剪切、III 型反平面剪切）；本构来自单边缺口平面应变试样的弹性与全塑性（极限分析）解，弹塑性模型仅 Mode I（混合模式无理论）；二次插值，与二阶壳（S8R/S8R5/S9R5/STRI65）兼容；输出 KI/KII/KIII（Tada 等近似式）与组合 J 积分。仅几何线性。LS3S 用于对称面上 Mode I 裂纹的半模型。
- **JOINTC（柔性连接单元）**：两节点各 6 自由度；局部系随第一节点转动；相对位移与相对转角（小转角度量，180° 内单调）定义三个方向的平动/转动弹簧-阻尼行为。
- **MASS/ROTARYI 单元**：在节点引入刚体质量与转动惯量；节点须为质心；转动惯量张量按主轴系；隐式积分时须含其 Jacobian 贡献。
- **Distributing coupling**：参考点载荷/力矩在耦合节点间按静力容许分配；分配权重使参考节点的线化运动与耦合节点组在"平均意义"上相容（权重视作质量时参考节点如同与其质心重合、同线动量/角动量的刚体上一点）。
- **液静流体腔（hydrostatic fluid）**：耦合结构变形与腔内流体压力。Abaqus/Standard：流体体积 V̄(p,θ,m) 应等于实际腔体积 V，以约束方程增广虚功（mixed 公式，位移与压力为一次变量）；分 hydraulic（默认不可压，V̄ 只随温度）与 pneumatic（可压，含体积模量 K）；密度按参考密度+平均（割线）热膨胀系数随 p、θ 更新；流体可按增量加入/排出。Abaqus/Explicit：流体必须可压，压力由腔体积直接算。

## 常见误区
- **把 S4RS 的 corotational 输出与全局坐标混淆**：用户输出仍在标准壳局部系，但理解内部计算须知道 corotational 框架存在。
- **3D rebar 期望截面积/间距随变形更新**：它们恒取参考构形值，大应变下须注意。
- **用 tube support 单元模拟真正冲击**：其忽略瞬时动量传递，真正的冲击应改用 gap 单元+标准冲击算法。
- **buckling strut 用于非 pipe 截面**：包络含管径/壁厚，只允许 pipe 截面。
- **line spring 用于几何非线性或混合模式弹塑性**：均不支持（几何线性；弹塑性仅 Mode I）。

## 要点速记
1. 有限应变壳法线用 quaternion 增量更新；当前法向梯度独立更新而非由节点法线微分。
2. 弯头非线性分析用 elbow 单元；线性可用柔度系数。
3. 管件屈曲滞回用 frame 的 buckling strut（ISO 方程+Marshall 包络）。
4. 部分穿透裂纹快速评估用 line spring（LS6/LS3S）。
5. 液静腔：Standard 支持不可压/可压与热膨胀，Explicit 仅可压。
6. Rebar 以 smeared 层进入壳/膜/实体，方向由夹角定义。
7. JOINTC 的转角度量只在 180° 内单调可靠。

## 关联
- **ch006**：壳库总览、小应变剪切壳、梁公式（本章 elbow/frame 的上游）。
- **ch003**：冲击/间歇接触算法（tube support 单元正是为绕开它而简化）。
- **ch010**：Coulomb 摩擦模型（tube support 摩擦链引用）。
- **外部概念**：Mindlin-Reissner 板壳理论、corotational 公式、Marshall strut 包络（海洋工程）、Rice 线弹簧模型。
