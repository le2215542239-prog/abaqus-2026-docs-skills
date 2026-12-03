# Chapter 006: Elements（1/2）

> 来源：Abaqus Theory Guide（Abaqus 2026 官方文档）· 本章节覆盖页面：About the Abaqus element library、Solid element library、Solid element formulation、Hybrid incompressible solid、Solid isoparametric quadrilaterals/hexahedra、Incompatible modes、Triangular/tetrahedral/wedge elements、Generalized plane strain、Axisymmetric elements（CAX/CGAX）、Axisymmetric nonlinear bending、Solid infinite elements、Acoustic infinite elements、Membrane elements、Truss elements、Axisymmetric membranes、Beam library、Beam formulation、Euler-Bernoulli beams、Hybrid beams、Timoshenko beam mass/inertia、Meshed beam cross-sections、Shell library、Axisymmetric shells、Shear flexible small-strain shells、Triangular facet shells

## 核心要点
本章讲单元公式的总框架与实体/膜/桁/梁单元、壳库总览与小应变壳。查"某单元用了什么插值、积分、应变度量、有什么限制"时读本章。

## 关键概念
- **总体框架**：全部单元数值积分；等参（isoparametric）插值保证精确表示刚体与均匀变形模式（网格加密收敛的必要条件）。轴对称单元用 r–z 坐标，其余用全局 Cartesian。壳/梁可用 general section behavior 或对截面数值积分（复合材料分层截面）。
- **Full vs reduced integration**：全积分精确积分虚功表达式；减缩积分只精确积分低一阶应变项——优点是应力在最优点（Barlow points）计算、省 CPU，缺点是引入零能模式（hourglassing），一阶四边形/六面体最严重，需 hourglass control（对零能模式加小人工刚度）。近似不可压缩问题：全积分低阶单元会"锁"，Abaqus 用 selectively reduced integration（体积应变减缩、偏应变全积分）；完全不可压缩须用 hybrid（mixed）公式——位移场+静水压力场（Lagrange 乘子），矩阵中只出现 1/K。
- **一阶减缩积分实体单元**：uniform strain formulation（Flanagan-Belytschko 1981，应变取单元体积解析平均，保证通过 patch test 且单元歪斜时仍有精度）；Abaqus/Explicit 的 8 节点砖亦可用 centroidal strain formulation（中心 1 点 Gauss，梯度阵有反对称性、更快，但单元歪斜时精度较低；平面/平行六面体两者等价）。二阶减缩积分的沙漏模式一般不传播，不加控制。
- **Incompatible mode 单元**（Simo，Hu-Washizu 变分原理）：位移梯度附加单元内部的不兼容梯度场，须与常规梯度场独立且与任意常梯度场正交（否则不过 patch test）；消除弯曲中的 parasitic shear 与 Poisson 锁；矩形单元可精确表示线性弯曲应变场。近不可压缩时附加额外模式消除静水压力双线性振荡（CPS4I 除外）。
- **三角形/四面体/楔形单元**：全部全积分。一阶三角形/四面体为常应力单元（应力用 1 积分点、lumped mass；传热用 3/4 点）。二阶四面体刚度 4 点、一致质量 15 点；二阶楔形刚度 9 点、一致质量 18 点。**二阶四面体不适合接触**：面力在角节点产生零等效载荷，接触条件不定，gap chatter 易致失败（楔形三角面同理）。断裂奇异性用 quarter-point 技术（midside 节点移到 1/4 边长处）。
- **Generalized plane strain**：模型位于两刚性界平面之间，厚度方向纤维应变由参考节点的自由度 3（伸长）与 4、5（转动/曲率）决定；同一连通区域须共用同一参考节点。
- **轴对称实体**：CAX（无扭转）与 CGAX（广义，支持扭转/周向载荷、一般各向异性）。自由度 ur、uz、扭转角 φ，均与周向坐标无关。注意 Abaqus 轴对称分量顺序为 (r, z, θ)，z 是第二坐标——与三维单元的 (x,y,z) 顺序及常见柱坐标 (r,θ,z) 都不同。
- **轴对称非线性弯曲单元**：初始几何轴对称，位移对周向做 Fourier 展开（弯曲仅限一个平面 φ=0）；刚度在 Fourier 投影前非常数，正交性不可用，故比纯轴对称单元贵得多；周向最高 P=4，更高阶不如直接三维建模；周向积分用梯形规则（2P+1 点）。
- **无限元**：远场假设线性。位移按 1/r、1/r² 衰减（应力类变量如孔压再含 1/r³——位移 1/r 意味着应变 1/r²、孔压为兼容取三次插值）。实现靠映射坐标 s（s→1 时 r→∞）+ 标准二次/三次插值。静力分析要求 pole 放置合理：无限方向节点到对应界面节点的延长线过 pole 且等距。
- **声学无限元**：无限域由凸包面上的有限元网格 facet 外推为"无限单元"；加权余量弱形式与有限声学区相同，但权/试函数选择不同（含 volumetric drag 参数）。
- **膜单元**：法向恒沿主方向（无横向剪切），厚度变化由不可压缩或材料行为定；增量对数应变与平均材料转动由增量变形梯度 ΔF 的极分解（2×2 特征问题）得到。
- **桁架单元**：2 节点线性、3 节点二次（后者主要为与 S8R5 等二次单元兼容）。一维等参；应变取对数应变；虚功以当前面积×Cauchy 应力表示，并假设不可压缩（a·l = A·L）。Abaqus/Standard 有 hybrid 桁架（轴力为独立变量）。
- **梁单元库**：Euler-Bernoulli（B23/B33 等三次插值，截面保持平面且垂直轴线，大转动小应变）；Timoshenko 类（B21/B22/B31/B32/PIPE21–32 等线性/二次插值，允许横向剪切，适合厚梁，同时对薄梁高效，是库中最有效的梁）；开口截面翘曲梁 B31OS/B32OS（翘曲幅值假设处处不大，仅三维）；PIPE 单元考虑内压引起的截面均匀径向膨胀（环向应力影响轴向拉压屈服）；极度细长且几何非线性（L/t ≥ O(100)，如管线）收敛差时用 hybrid 梁（轴力/横向力为独立自由度，Lagrange 乘子施加约束，积分点处独立变量在单元位移自由度后消元）。梁公式含 warping function、曲率、扭转与 bicurvature；法向性用罚函数压横向剪切实现。
- **Timoshenko 梁质量/惯量**：可选 isotropic 近似（忽略节点与截面质心偏置）或 exact rotary inertia（偏置产生平动-转动耦合）；2 节点梁平动用 lumped、3 节点用一致质量；3 节点梁 Jacobian 中转动及耦合项用 lumped。
- **壳单元库三类**：general-purpose（S4R、S3R、S4、S3、S4RS/S3RS/S4RSW、SAX1/SAX2/SAX2T——厚薄通用、无剪切锁死、无 unconstrained 沙漏模式、允许厚度变化，除小应变 Explicit 单元外都考虑有限膜应变；首选）；thin（STRI3、STRI65、S4R5、S8R5、S9R5、SAXA，仅 Standard；离散 Kirchhoff 约束——STRI3 解析施加，其余以横向剪切刚度作罚；只适合薄壁、弱非线性、不需要转动输出、曲面光滑）；thick（S8R，仅 Standard；须有显著横向剪切柔度，适合复合/夹层壳；不规则网格因剪切锁死收敛差）。弯曲应变均为 Koiter-Sanders 理论近似。
- **小应变剪切壳公式**：参考面位置与近似法向量独立插值；节点法线由相邻单元法线平均（夹角 <20° 判为光滑，否则分支各设法线）；局部输出方向按标准约定（全局 X 投影，近法向时改用 Z）。

## 常见误区
- **接触问题用二阶四面体/楔形三角面**：角节点等效接触力为零，解易失败。
- **薄壁弯曲用一阶全积分实体单元**：shear locking 使刚度过大数个量级；用二阶、减缩积分+沙漏控制或不兼容模式单元。
- **S8R 用于不规则网格**：横向剪切锁死导致收敛很差，只适合规则网格厚壳。
- **薄壳问题滥用厚壳/通用壳**：thin 单元（5 自由度）在大模型中可省自由度，但前提是真正薄且光滑。
- **全积分低阶单元算不可压缩材料**：会体积锁死；近不可压缩用减缩/选择减缩，完全不可压缩用 hybrid。

## 要点速记
1. 实体单元首选等参四边形/六面体；三角形/四面体/楔形只用于填充难划分区域。
2. 弯曲主导问题：二阶单元一层穿厚即可；或矩形不兼容模式单元。
3. 减缩积分一阶单元必须配 hourglass control。
4. 不可压缩材料 → hybrid 单元；近不可压缩 → selectively reduced。
5. 梁：薄/中等用 B31/B32 类 Timoshenko 单元；极细长非线性用 hybrid 梁；开口截面翘曲用 B31OS/B32OS；弯头用 elbow 单元（见 ch007）。
6. 壳：先用 general-purpose（S4R）；薄而光滑用 thin；复合厚壳规则网格用 S8R。
7. 无限元的 pole 与无限方向节点布置决定远场精度。

## 关联
- **ch007**：有限应变壳、Explicit 小应变壳、rebar、elbow、frame、line spring、连接与耦合单元。
- **ch002**：变形梯度、极分解、对数应变是上述应变度量的基础。
- **ch004**：多孔/压电/热电等多场单元的耦合在积分点发生。
- **外部概念**：Hu-Washizu 变分原理、Barlow points、Koiter-Sanders 壳理论、Timoshenko 梁理论。
