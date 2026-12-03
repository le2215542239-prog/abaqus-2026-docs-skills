# Chapter 004: Procedures（2/3）

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：Discretized equilibrium for porous medium、Constitutive behavior in porous medium、Continuity statement for wetting liquid、Solution strategy for coupled diffusion/deformation、Poroelastic acoustic medium、Coupled acoustic-structural medium、Piezoelectric analysis、Coupled thermal-electrical analysis、Uncoupled heat transfer、Shell heat conduction、Convection/diffusion、Cavity radiation、View factor calculation、Substructuring、Submodeling、J-integral、Stress intensity factor extraction、T-stress extraction、Crack propagation direction、XFEM、Stress linearization、Curvature correction、Local coordinate system、About DSA、DSA for static stress analysis

## 核心要点
本章覆盖耦合场与后处理类分析过程的理论：多孔介质耦合扩散-变形、声学/声-结构耦合、压电、热-电耦合（Joule heating）、传热（非耦合、壳导热、对流扩散、空腔辐射与角系数）、子结构与子模型、断裂力学量（J 积分、SIF、T-stress、裂纹扩展方向、XFEM）、应力线性化与 DSA（design sensitivity analysis）。公式符号在提取文本中大量丢失，保留方程结构与流程。

## 关键概念
- **多孔介质离散平衡**：虚功方程在 Lagrange 骨架坐标上离散，基本变量为节点位移与节点孔隙液压力；Jacobian 含质量阵、载荷刚度（含孔隙液自重项）、初应力项；有效应力分量随材料旋转更新。
- **凝胶捕获液（entrapped liquid）本构**：Tanaka-Fillmore 球形凝胶颗粒溶胀模型；非饱和时溶胀速率按饱和度折减，仅当介质饱和度超过凝胶有效饱和度才溶胀；颗粒堆积接触后捕获停止；凝胶流体用弹性体积关系。
- **孔隙液连续性**：润湿液质量守恒弱形式；非饱和介质中其余孔隙由另一流体填充。
- **耦合扩散/变形求解策略**：Abaqus/Standard 用直接（monolithic）求解而非 staggered；孔隙流方程用单步算子（取 θ=1 backward difference 保证无条件稳定）；系统一般非对称——几何变化、渗透率随孔隙比、非饱和、总孔压分析都会导致非对称；稳态或部分饱和耦合分析默认启用非对称求解器，其余情形用户可手动启用。
- **Poroelastic acoustic medium（频域）**：Biot (1956) 应力-应变关系，四个弹性系数 P、G、Q、R 由三个静态实验确定（纯剪切→G；不透液套袋静水压→骨架体积模量 Kb；全浸加压→骨架材料模量 Ks 与流体模量 Kf）。Abaqus 输入为骨架 Young's modulus 与 Poisson's ratio 间接给 G、Kb。稳态动力中 Kf 通常为复数且频率相关（Biot-Atalla 直接给或 Biot-Johnson 由其他参数计算）。
- **声-结构耦合**：声学单元模拟小压力变化的可压缩绝热流体（节点自由度 8 = 声压），含 volumetric drag（黏性/多孔基阻尼）。边界条件分六类：给定压力、给定压力法向导数（默认零→刚性壁 Neumann 条件）、阻抗（reactive）边界、辐射边界、声-结构耦合（法向位移连续、切向解耦）、不同流体间界面（法向力自动连续）。支持 cavitation：绝对压力不低于空化极限，用 pseudopressure 与 total wave 公式。无稳态流假设适用于流速至 Mach 0.1。耦合可用 surface-based 或 ASI 耦合单元。
- **压电分析**：全耦合，节点自由度含位移与电势。本构有 e-form（Abaqus 内部使用，压电应力系数 e）、d-form（可输入压电应变系数 d）、g-form 三种等价形式（Ikeda 1990）。系统方程：M·ü + K_uu·u + K_φu·φ = P；K_φu·u − K_φφ·φ = −Q（电学无惯性项）。
- **耦合热-电（Joule heating）**：Maxwell 电荷守恒（稳态直流）+ Ohm 定律 J=σᴱ·E（σᴱ 可各向同性/正交/各向异性，温度相关）+ 热传导方程；耦合源：电导率温度相关 + 内热 r=ηv·Pec（Joule 定律，ηv 能量转换系数）。界面含间隙导热、辐射、间隙导电 J=σg(φB−φ)，界面焦耳热按系数 f 分配到两侧。Jacobian 非对称，须用非对称求解器。
- **非耦合传热**：时间积分用 backward difference（无条件稳定、避免 early-time 振荡）；modified Newton 求解，潜热处理：固相线-液相线区间内比热项加 L/(θL−θS)，严重潜热时用割线项防失稳；导热随温度变化项非对称、默认略去（除非选非对称求解器）；一阶单元热容项用角点积分（对角阵，适合潜热问题），二阶单元用 Gauss 积分（适合光滑解）；自动步长按用户允许的最大温升调整。HEATCAP 单元模拟点集总热容。
- **壳热传导单元（DS3/DS4/DS6/DS8）**：厚度方向分段二次温度插值 + 参考面线性（DS3/DS4）或二次（DS6/DS8）插值；节点存沿厚度一组点的温度。
- **对流/扩散单元**：流体以已知速度流过网格的热平衡（含对流项 ρc·v·∇θ）；自然边界项只含传导通量以避免能量在穿越边界处虚假反射；一阶等参单元离散。
- **Cavity radiation**：灰体辐射（单色发射率与波长无关）、仅漫反射、不计介质衰减；facet 假设等温等发射率。空腔辐射单元耦合空腔表面所有节点温度自由度，Jacobian 非对称（自动启用非对称求解）。小空腔用 serial 法（直接求 C⁻¹ 得精确 Jacobian）；大空腔用并行分解 + Krylov 迭代（近似稀疏 Jacobian，收敛非二次，低发射率/稳态时迭代多，建议改用瞬态步）。开放空腔（ΣFij≠1）计入对环境温度辐射。发射率随温度/场变量变化按显式处理（增量初值）。
- **View factor 计算**：面积元角系数满足互易关系 Ai·Fij=Aj·Fji；小面积用集总公式；一大一少用 Hottel 公式；一般情形用 Mitalas-Stephenson 法（Stokes 定理 + 半解析围线积分）。支持遮挡（shadowing）、辐射对称、分析中自动重算（用户控制）。
- **子结构大转动**：用 2（二维）或 3（三维）个保留节点构造等效刚体旋转阵（自动选点：第一节点刚度最大，第二节点距其最远且刚度≥0.01%，第三节点离线最远）；应变位移 = 总位移减刚体运动；刚度阵与缩减质量阵先刚体旋转再参与虚功。
- **子模型（submodeling）**：node-based 为主。exterior tolerance 控制全局模型外推有效性；shell-to-solid 用 image node（壳中面最近点）+ 最大壳厚一半校验。center zone（默认最大壳厚的 10%）内驱动全部位移分量，区外仅驱动平行中面分量；大位移用有限旋转公式。子模型边界应放在全局模型横向剪应力低的区域。
- **J 积分**：准静态二维定义；弹塑性问题中 W = 弹性应变能密度+塑性耗散（"等效弹性材料"），故仅适合单调加载。按 Shih et al. (1986) 用权函数 q 转为域积分；域按裂尖周围单元环（contour）逐圈扩展定义。
- **应力强度因子提取**：interaction integral 法——叠加辅助纯 I/II/III 型裂尖场，解线性方程组得 KI、KII、KIII；用与 J 积分相同的域积分离散，沿裂纹前沿每个节点集输出。
- **T-stress**：裂尖渐近展开中的常数项（Williams 1957 推广到非零裂面载荷）；T<0 时直裂纹路径稳定，T>0 时不稳定（Cotterell-Rice）；影响塑性区大小形状。局部轴：1 轴在裂纹面内垂直前沿，2 轴垂直裂纹面，3 轴沿前沿。
- **裂纹扩展方向**：三个判据——maximum tangential stress（θ̂=cos⁻¹[(3KII²+√(KI⁴+8KI²KII²))/(KI²+9KII²)])、maximum energy release rate、KII=0；三者都隐含扩展时 KII=0；后两者预测角几乎一致，最大切应力判据给出较小角度；KIII 不考虑。
- **XFEM**：partition of unity 富集：裂尖渐近函数（各向同性弹性，Abaqus/Standard 仅支持其奇异富集；双材料界面/弹塑性硬化用其他渐近形式）+ 跨裂面间断跳函数。
- **应力线性化**：沿应力分类线（SCL）数值积分分解为 membrane/bending/peak 应力；端点应使截面垂直于内外表面。轴对称结构中性轴径向外移，分别给厚度/子午/环向公式；curvature correction 默认轴对称开、非轴对称关（CAE 可对 S22/S33/S12 开启）；局部坐标系：x 轴沿应力线，y/z 由叉积构造。
- **DSA**：direct differentiation method (DDM)。响应对设计参数的灵敏度 = 显式导数 + 经位移场的隐式导数；对平衡方程微分得 K·(∂u/∂h) = pseudoload，复用收敛后已分解的切线刚度做回代，代价低。

## 常见误区
- **弹塑性非单调加载下求 J**：J 基于 deformation plasticity 假设，只适用于单调加载。
- **并行空腔辐射收敛慢误以为失败**：近似 Jacobian 导致非二次收敛，低发射率稳态问题尤其明显——改瞬态步并放宽每增量迭代数。
- **子模型边界放在弯矩急变区**：横向剪应力大导致驱动节点局部应力失真。
- **声学分析用于大压力变化**：声学单元基于小压力线性假设；水下爆炸等强非线性须结合非线性动力过程。
- **耦合热-电问题强用对称求解器**：其 Jacobian 本性非对称。

## 要点速记
1. 耦合孔压-位移分析默认直接耦合求解；部分饱和/稳态默认非对称求解器。
2. 传热分析：潜热问题用一阶单元（对角热容），光滑问题用二阶单元。
3. 空腔辐射：小空腔 serial、大空腔并行分解。
4. 断裂输出三件套：J 积分（域积分）、SIF（interaction integral）、T-stress。
5. 壳-实体子模型的 center zone 必须至少含一层节点。
6. DSA 复用收敛后的分解刚度阵，每个设计参数一次回代。
7. XFEM 奇异富集仅限各向同性线弹性材料。

## 关联
- **ch003**：Newton 求解、直接稳态动力、模态过程是本章多场过程的基础；多孔介质有效应力原理在 ch003 末尾。
- **ch005**：DSA 的频率分析部分与有限差分步长选择。
- **ch010**：界面热/电/摩擦生热的相互作用定义。
- **外部概念**：Biot 多孔弹性理论、灰体辐射与角系数、断裂力学（Williams 展开、interaction integral）、DSA/DDM。
