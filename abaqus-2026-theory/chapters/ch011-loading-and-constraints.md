# Chapter 011: Loading and Constraints

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Centrifugal/Coriolis/rotary acceleration forces、Baseline correction of accelerograms、Drag/inertia/buoyancy loading、Airy wave theory、Stokes wave theory、Incident dilatational wave field loading（UNDEX）、Pressure penetration loading、Pressure load stiffness（solids/beams/elbows）、Sliding constraint（SLIDER）、Shell to solid constraint、Revolute joint、Universal joint、Local velocity constraint（V LOCAL）、Kinematic coupling、References

## 核心要点
本章讲复杂载荷类型（旋转体力、波浪/水下爆炸、压力渗透、随动载荷刚度）与多点约束（MPC）的理论公式。查"这类载荷在方程中怎么进入/Jacobian 里有什么贡献"时读本章。

## 关键概念
- **旋转坐标系载荷（离心/Coriolis/旋转加速度，仅 Standard）**：模型在转动坐标系中描述，角速度 Ω、角加速度 Ω̇（含进动项）。d'Alembert 虚功展开得四项：一致质量阵项（对称）、Coriolis 项（反对称"载荷阻尼阵"，只要有转动系内速度即出现，含准静态初速度情形）、离心载荷项（对称载荷刚度阵）、旋转加速度项（反对称载荷刚度阵）。
- **加速度记录基线修正（baseline correction，Newmark 1973）**：时程加速度幅值积分可能产生过大残余位移。修正加速度 = 原始记录 + 抛物线修正 a_c（分段），使事件全程速度的均方最小化；系数 a1、a2、a3 由未修正速度记录的积分量解出；假设原始与修正加速度在每个时间步内线性变化（修正本身抛物线，要求步长足够小）。
- **Morison 拖曳/惯性/浮力载荷（梁/桁，Standard，海洋管线立管）**：分布载荷 FDD/WDD/FDT/FI：横向拖曳 F_D=½ρC_D·D·Δv_n|Δv_n|；切向拖曳 F_T=½ρC_T·πD·Δv_t|Δv_t|^{h−1}；惯性力 F_I=¼ρπD²[C_M(流体加速度横向分量)+C_A(结构加速度横向分量)]；相对速度 Δv=v_f−α_R·v_p。截面突变处有点拖曳/惯性载荷（仅在流体顶着露出端面流动时非零）。浮力按 closed-end 假设（load type PB）；open end 用 TSB 点载荷去除端部浮力；桁架浮力即 Archimedes 原理。部分浸没自动处理；风载只有横向拖曳。
- **Airy 波理论（Abaqus/Aqua）**：不可压缩无旋流的线性波。速度势满足 Laplace 方程；自由面动力学边界（水气压力相等）与运动学边界（法向速度连续）在平均水位处线性化；底部无垂向运动；平面周期波解得色散关系（波数 k=2π/λ 与频率关系）。总压力 = 大气压 + 静水压 + 动水压。
- **Stokes 波理论**：同一无黏不可压缩框架下不做线性化；Stokes 幂级数解，Skjelbreia-Hendrickson (1960) 五阶解——势函数、波面、压力对参数 ε 展开，18 个常数由自由面两边界条件同幂次匹配确定（注：原文中 β55 方程的 +2592 因子经 Nishimura et al. 1970 更正为 −2592）。
- **入射膨胀波载荷（UNDEX/散射问题）**：流体线性时总压力 = 已知入射波 + 未知散射波（叠加原理）；只需在流体/固体域边界上施加与入射波对应的载荷。固体位移由入射压力（边界牵引）与散射压力共同驱动；流体方程以散射压力为未知量求解（显式/隐式/稳态均可）。有阻抗边界时散射牵引关系含阻抗项。**可空化流体非线性，叠加无效**：Abaqus/Explicit 用 total wave 公式，入射波作为边界牵引直接施加。virtual mass 近似：流体波速远大于结构波速时对流体加不可压缩条件，消去流体方程中的时间导数/体积阻力/阻抗项。
- **压力渗透载荷（pressure penetration，Standard）**：流体从用户指定的暴露节点渗入接触面之间，直到接触压力超过用户给定的临界值（临界值越高越容易渗入；默认 0，即只有完全脱开才渗入）。暴露节点始终受压。渗透载荷按增量开始时的润湿区施加并在增量内保持恒定；二维可选在与润湿区相邻的面上线性卸载过渡，三维必须过渡。main 面上的载荷为 secondary 面压力分布的投影。
- **压力载荷刚度（load stiffness）**：压力是 follower force（随面法向转动），对 Jacobian 有贡献。三维实体面：由外法向对节点坐标的变分给出（提取文本仅存结构）。梁的分布压力（P1/P2）：一般情形载荷刚度非对称，Abaqus/Standard 只纳入其对称部分（平面固端梁/圆环时对称形式精确）；该刚度在特征值屈曲预测中尤其重要。elbow 单元上的压力载荷另有专节（公式在提取文本中缺失较多）。
- **MPC SLIDER**：保持节点 m 在两节点定义的直线上（可沿线滑动、线可变长）。约束 = m 到节点 1 的连线垂直于两个构造的正交法向；局部编号取使方向投影最大的全局方向以避免消元时除零；给出显式消元式与增量约束。常用于壳-实体网格连接（配合 SS 系列 MPC）。
- **Shell to solid MPC（SS LINEAR / SS BILINEAR / SSF BILINEAR）**：与 SLIDER 配合使壳-实体界面保持"过厚度直线保持直线"的壳理论一致性。位移约束：壳节点位移 = 实体各节点位移的加权平均（权重按 MPC 类型与节点位置；SLIDER 已保证共线时权重不影响解）。转动约束：实体节点列的方向向量在变形前后由有限旋转 φ 联系（Rodrigues 形式）；该约束只定两个分量（绕线旋转任意），线化后投影到两个局部正交方向得到两个约束方程。线性分析/线性扰动/Explicit 直接用线化约束；几何非线性另作处理。SS LINEAR 用于一阶单元、SS BILINEAR 用于二阶单元边、SSF BILINEAR 用于二阶单元中部。
- **Revolute joint（铰）MPC**：从动节点总旋转 = 主节点总旋转 后接 绕关节轴 e 的相对旋转 φ；轴随主节点转动。施加 3 个约束但引入 1 个相对旋转自由度（MPC 第三节点的自由度 6）⇒ 净 2 个约束（φ 被指定时 3 个）。关节力矩可作为集中载荷施加、相对旋转可用边界条件指定、可接弹簧/阻尼器到地。
- **Universal joint（万向节）MPC**：两个正交铰；从动节点旋转 = 主节点旋转 ∘ 绕轴 1 相对转动 ∘ 绕轴 2 相对转动；引入 2 个相对转动自由度（第三、四节点自由度 6）⇒ 净 1 个约束（均被指定时 3 个）。
- **V LOCAL MPC（仅 Standard）**：第一节点速度 = 第三节点速度在局部随转方向上的投影；局部方向随第二节点的转动旋转（初始第一方向由节点 2→3 定义，重合时用全局 z）。约束按增量近似积分（用第二节点转动增量之半）。可用于如汽车转向的复杂运动定义。
- **Kinematic coupling**：从动节点转动约束的组合对应已有 MPC 理论：约束 0 个转动自由度 = pin；1 个 = universal；2 个 = revolute；3 个 = beam。实现上每个从动节点内部创建附加节点。
- **References**：全册参考文献列表（仅书目，无理论内容）。

## 常见误区
- **Riks 静力分析中用率相关摩擦/速度相关载荷**：速度无定义（见 ch010）。
- **忽略 follower 压力的载荷刚度**：屈曲/极限载荷预测会偏差；Abaqus 对梁只取对称部分，强非对称情形须留意。
- **closed-end 浮力假设误用于开口管**：须用 TSB 去除端部浮力。
- **压力渗透临界压力设得过高**：流体轻易渗入接触区，可能不符合物理。
- **可空化流体中用 scattered wave 叠加**：空化使流体非线性，必须 total wave 公式（Explicit）。

## 要点速记
1. 旋转系载荷进载荷刚度阵：离心项对称、Coriolis 项反对称（载荷阻尼）。
2. 地震加速度时程先考虑 baseline correction 消除位移漂移。
3. 海洋结构载荷用 Morison 方程：拖曳与速度平方成正比、惯性与加速度成正比。
4. 波浪：浅水/小幅用 Airy（线性），有限波高用 Stokes 五阶。
5. 水下爆炸/声散射默认 scattered wave；可空化用 total wave；流体远快于结构用 virtual mass 近似。
6. MPC 关节的自由度账：revolute 净约束 2、universal 净约束 1，相对转动可作为加载/弹簧自由度。
7. 壳-实体连接：SLIDER + SS LINEAR/BILINEAR/SSF BILINEAR 组合使用。

## 关联
- **ch010**：接触压力与摩擦本构（压力渗透载荷作用于接触面）。
- **ch003**：Riks、动力积分（载荷刚度的对称化与 Newton 收敛）。
- **ch002**：有限旋转（MPC 转动约束的数学基础）。
- **ch007**：elbow 单元、分布耦合（distributing coupling）。
- **外部概念**：Morison 方程、Stokes 波、Newmark 基线修正、随动载荷几何刚度。
